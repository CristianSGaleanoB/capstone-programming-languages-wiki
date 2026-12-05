# 5. WebAssembly

Part 5 asks for a WAT representation or a `.wasm` file of a Lucky program, run in the browser. The program needs integer variables, initial values, a multiplication, a loop, and a subtraction. I use `examples/lucky.lky`, the same program as the earlier parts:

```lucky
num luckyAge = 7 * 2;
num countdown = luckyAge;
num finish = 0;

if (countdown > finish) {
    wap (countdown > finish) {
        bark countdown;
        countdown = countdown - 1;
    }
}
```

## What WebAssembly is

A browser only ran JavaScript. WebAssembly is a binary format for a virtual machine that every modern browser includes. It is not tied to one processor: the browser translates it to the code of the real CPU. That is the difference from my midterm assembly, which only runs on x86-64 Windows.

WAT is the text form of the same module. I use it to read and explain the code. The browser runs the binary `.wasm` file.

WebAssembly is a stack machine. An instruction takes its operands from the stack and pushes the result. `i32.const 7` pushes 7, and `i64.mul` takes two values and pushes their product. My assembly target did something similar with `push rax` and `pop rax`; here the stack is the normal way to work.

## How it works

The course allows an intermediate language, for example C compiled with emscripten. I generate WebAssembly directly from the Lucky AST instead. My C code uses `printf` and `exit`, so compiling it to WebAssembly needs a C library for WebAssembly, and that adds setup I would have to explain without having written it.

```mermaid
flowchart LR
    source["lucky.lky"] --> ast["Lexer + parser + AST"]
    ast --> module["WasmModule"]
    module --> wat["WatTranspiler: lucky.wat"]
    module --> wasm["WasmTranspiler: lucky.wasm"]
    wasm --> host["lucky-host.js"]
    host --> browser["Browser page"]
    host --> node["Node.js runner for tests"]
```

Both targets use the same `Transpiler` contract as C and assembly. I added one method with a default to the contract, because a `.wasm` file is bytes, not text:

```java
public interface Transpiler {
    String targetName();

    /** Readable code for the target. */
    String generate(Program program);

    /** Bytes written to the output file. Text targets write their code as UTF-8; binary targets override this. */
    default byte[] bytes(Program program) {
        return generate(program).getBytes(StandardCharsets.UTF_8);
    }
}
```

`WasmTranspiler` only overrides `bytes`. Its `generate` returns the same WAT as `WatTranspiler`, so both describe the same module.

`WasmModule` walks the AST once. Each instruction is written to the WAT text and to the binary code at the same time:

```java
void i32Const(int value) {
    line("i32.const " + value);
    code.raw(0x41);
    code.s32(value);
}
```

`0x41` is the opcode of `i32.const`, and the number is written in LEB128, a variable-length format that uses 7 bits per byte. The binary starts with `00 61 73 6D` (`\0asm`) and the version `01 00 00 00`, followed by sections: types, imports, functions, exports, and code.

WebAssembly cannot print by itself. The module imports two functions from JavaScript, and `web/lucky-host.js` provides them:

```javascript
const { instance } = await WebAssembly.instantiate(bytes, {
  lucky: {
    bark: (value) => bark(String(value)),
    error: (code) => {
      throw new LuckyError(`Error: ${ERRORS[code]}`);
    },
  },
});
instance.exports.main();
```

This is the order of the calls when the page runs the module:

```mermaid
sequenceDiagram
    participant Page as index.html
    participant Host as lucky-host.js
    participant Module as program.wasm
    Page->>Page: fetch program.wasm as bytes
    Page->>Host: runLucky(bytes, bark)
    Host->>Module: WebAssembly.instantiate(bytes, { lucky: { bark, error } })
    Host->>Module: instance.exports.main()
    loop every bark statement
        Module->>Host: call $bark(value)
        Host->>Page: bark(String(value)) adds a line to the output
    end
    opt a runtime error
        Module->>Host: call $error(code)
        Host-->>Page: throws LuckyError("Error: ...")
        Page->>Page: shows the error, keeps the lines printed before it
    end
```

The module never touches the page. It only calls the two imported functions, and the host decides what to do with each value.

## How the program is represented

These excerpts come from `build/lucky.wat`, generated with `--target=wat`. I shortened some parts with `...` and added comments after some instructions.

### Variables and initialization

Each Lucky variable is a local of the `main` function, plus a second local that records whether it was declared. WebAssembly sets every local to 0 when the function starts, so the program does not need to clear them.

```wat
(func $main (export "main")
  (local $lucky.wide i64)  ;; 64-bit result before the overflow check
  (local $luckyAge i32)
  (local $luckyAge.declared i32)
  (local $countdown i32)
  (local $countdown.declared i32)
  (local $finish i32)
  (local $finish.declared i32)
```

Lucky names cannot contain a dot, so `.declared` and `lucky.wide` never collide with a Lucky variable. A name WAT does not accept, such as `año`, gets a numbered name like `$var.0`.

### Multiplication

`i32` arithmetic in WebAssembly wraps around without an error, but Lucky must stop on overflow. So the operation runs on 64 bits, where two 32-bit values always fit. The result fits in 32 bits only if cutting it to 32 bits and extending it back gives the same number:

```wat
;; num luckyAge
local.get $luckyAge.declared
i32.eqz
i32.const 3
call $require            ;; error 3 if luckyAge already exists
i32.const 7
i64.extend_i32_s
i32.const 2
i64.extend_i32_s
i64.mul
local.set $lucky.wide
local.get $lucky.wide
local.get $lucky.wide
i32.wrap_i64
i64.extend_i32_s
i64.eq
i32.const 1
call $require            ;; error 1 if the result does not fit in 32 bits
local.get $lucky.wide
i32.wrap_i64
local.set $luckyAge
i32.const 1
local.set $luckyAge.declared
```

This is the stack after each instruction of the multiplication. The first box is the bottom of the stack:

```mermaid
flowchart TD
    s1["i32.const 7<br/>stack: 7 (i32)"] --> s2["i64.extend_i32_s<br/>stack: 7 (i64)"]
    s2 --> s3["i32.const 2<br/>stack: 7 (i64), 2 (i32)"]
    s3 --> s4["i64.extend_i32_s<br/>stack: 7 (i64), 2 (i64)"]
    s4 --> s5["i64.mul<br/>stack: 14 (i64)"]
    s5 --> s6["local.set $lucky.wide<br/>stack: empty, $lucky.wide = 14"]
    s6 --> s7["local.get twice, then i32.wrap_i64 and i64.extend_i32_s on the top copy<br/>stack: 14 (i64), 14 (i64)"]
    s7 --> s8["i64.eq<br/>stack: 1 (i32), the result fits"]
    s8 --> s9["i32.const 1, call $require<br/>stack: empty, no error"]
    s9 --> s10["local.get $lucky.wide, i32.wrap_i64, local.set $luckyAge<br/>stack: empty, $luckyAge = 14"]
```

No instruction names its operands. Each one takes what the previous instructions left on the stack.

`$require` is a small function in the module. It receives a condition and an error code, and calls the imported `error` when the condition is 0. With `--optimize`, constant folding replaces the whole multiplication with `i32.const 14`.

### Loop and subtraction

WebAssembly has no free jumps to a label. It has structured blocks: `br` to a `block` jumps to its end, and `br` to a `loop` jumps back to its start. A `wap` becomes a `block` with a `loop` inside:

```wat
block $wap_end0
  loop $wap_check0
    ;; countdown > finish
    ...
    i32.gt_s
    i32.eqz
    br_if $wap_end0       ;; leave when the condition is false
    ;; bark countdown
    ...
    call $bark
    ;; countdown = countdown - 1
    ...
    i64.sub
    ...
    local.set $countdown
    br $wap_check0        ;; check the condition again
  end
end
```

In the binary, `br` does not use the name. It uses how many blocks out the target is: `br_if $wap_end0` is `br_if 1`, and `br $wap_check0` is `br 0`. `WasmModule` keeps a stack of open blocks to compute that number.

| Lucky | WebAssembly |
| --- | --- |
| `num x = ...;` | Check the declared flag, evaluate, `local.set $x`, set the flag to 1 |
| `x = ...;` | Check the declared flag, evaluate, `local.set $x` |
| `+`, `-`, `*` | `i64.add`, `i64.sub`, `i64.mul`, then the 32-bit check |
| `>`, `<`, `==` | `i32.gt_s`, `i32.lt_s`, `i32.eq` |
| `if` | `if ... end` |
| `wap` | `block` + `loop` + `br_if` + `br` |
| `bark` | `call $bark`, imported from JavaScript |

## Run and results

```powershell
powershell -NoProfile -File scripts/test.ps1
java -cp build/classes lucky.Transpile --target=wat examples/lucky.lky build/lucky.wat
java -cp build/classes lucky.Transpile --target=wasm examples/lucky.lky build/lucky.wasm
node scripts/run-wasm.mjs build/lucky.wasm
```

![Generating the WAT and the .wasm, then running it with Node.js](webassembly-01-generate.png)

The generated `lucky.wasm` has 261 bytes. To run it in the browser, the project folder must be served over HTTP, because browsers block modules and `fetch` from `file://`. `jwebserver`, which comes with the JDK, serves `.html` and `.wasm` files correctly. It sends `.mjs` files as `application/octet-stream`, and Chrome refuses to run a module with that type, so the host file uses the `.js` extension:

```powershell
jwebserver -d "$PWD" -p 8000
```

Then open `http://localhost:8000/web/?wasm=../build/lucky.wasm`. The `wasm` parameter tells the page which file to load. It runs `main` and shows each `bark` value. The [build tool](../06-build-tool/build-tool) does these steps with one command.

![Lucky running as WebAssembly in Chrome](webassembly-02-browser.png)

The output is the same 14 lines as the interpreter and the C program, from `14` to `1`.

![Test suite output](webassembly-03-tests.png)

`WebAssemblyTest` runs the `.wasm` with Node.js, which uses V8, the same WebAssembly engine as Chrome. It checks that:

- several programs print the same lines as the interpreter, including nested loops and the minimum 32-bit value;
- overflow, undefined variables, and duplicate declarations stop with the same message, and when two errors are possible, the same one as the interpreter wins;
- `--target=wat`, `--target=wasm`, and `--optimize` work, and the C and assembly targets still work.

As a one-off check outside the tests, the generated WAT of four programs was compiled with `wat2wasm` from wabt 1.0.36. In all four cases its binary was byte for byte the same as the one `WasmTranspiler` writes. This shows the WAT really describes the `.wasm`.

## Limits

- The module uses only locals and function calls. It does not use WebAssembly linear memory, because Lucky has no text, arrays, or input.
- Output goes through JavaScript. The module does not run alone, without a host that provides `bark` and `error`.
- The page needs a local server. Opening `index.html` directly does not work.
- Error messages do not include the variable name, the same as the C and assembly targets.
- The [build tool](../06-build-tool/build-tool) automates these steps.
