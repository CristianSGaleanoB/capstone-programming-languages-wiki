# 3. C transpiler and optimization

I chose C as the target because the course guide accepts C. The later WebAssembly stage does not use this C code: it is generated directly from the AST. The transpiler is implemented in Java and reuses the same lexer, parser, and AST as the interpreter.

`CTranspiler` implements the `Transpiler` interface: it receives a `Program` and returns source text. The [assembly](../04-capstone-mid-term/capstone-mid-term) and [WebAssembly](../05-webassembly/webassembly) targets implement the same contract and generate their code directly from the AST, without going through C.

```mermaid
flowchart LR
    input["Lucky source file"] --> parser["Lexer + parser"]
    parser --> ast["Lucky AST"]
    ast --> normal["C generator"]
    ast --> folding["Optional constant folding"]
    folding --> optimized["C generator"]
    normal --> c["C source"]
    optimized --> copt["Optimized C source"]
    c --> compiler["GCC"]
    copt --> compiler
    compiler --> result["Executable output"]
```

## Run the example

The input is `examples/lucky.lky`. Lucky does not yet have a statement for interactive input.

```powershell
powershell -NoProfile -File scripts/test.ps1
java -cp build/classes lucky.Transpile examples/lucky.lky build/lucky.c
gcc -std=c11 -Wall -Wextra -Werror build/lucky.c -o build/lucky.exe
./build/lucky.exe
```

For the optimized version:

```powershell
java -cp build/classes lucky.Transpile --optimize examples/lucky.lky build/lucky-optimized.c
gcc -std=c11 -Wall -Wextra -Werror build/lucky-optimized.c -o build/lucky-optimized.exe
./build/lucky-optimized.exe
```

I compiled and executed both versions locally and compared their output with the interpreter. All three produced the same 14 lines, from `14` to `1`. GCC must be available on `PATH`.

The test suite also covers undefined variables, duplicate declarations, arithmetic overflow, the minimum 32-bit value, and output filenames beginning with `--`.

![Generating, compiling, and running the C code, with and without optimization](transpiler-c-run.png)

## What the transpiler generates

The input includes:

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

The generated C includes helper functions for checked arithmetic and the variable table. This is the actual `main` generated for the example:

```c
int main(void) {
    lucky_declare(0, lucky_mul(7, 2));
    lucky_declare(1, lucky_get(0));
    lucky_declare(2, 0);
    if (lucky_get(1) > lucky_get(2)) {
        while (lucky_get(1) > lucky_get(2)) {
            printf("%" PRId32 "\n", lucky_get(1));
            lucky_assign(1, lucky_sub(lucky_get(1), 1));
        }
    }
    return 0;
}
```

The numbered slots represent Lucky variables: 0 is `luckyAge`, 1 is `countdown`, and 2 is `finish`. This also avoids conflicts between Lucky variable names and C keywords.

| Lucky | Generated C |
| --- | --- |
| `num` | `lucky_declare` initializes a variable slot. |
| Assignment | `lucky_assign` updates an existing slot. |
| Arithmetic | Checked helper functions such as `lucky_mul`. |
| `if` and `wap` | C `if` and `while`. |
| `bark` | `printf` with an integer format. |

## Optimization: constant folding

The optimizer receives the AST before C generation. It builds a new tree and replaces literal arithmetic only when the result fits.

```mermaid
flowchart LR
    subgraph before["Original AST"]
        decl1["Declaration: luckyAge"] --> mul["MultiplyExpression"]
        mul --> seven["Number: 7"]
        mul --> two["Number: 2"]
    end
    subgraph after["Optimized AST"]
        decl2["Declaration: luckyAge"] --> result["Number: 14"]
    end
    before --> fold["ConstantFolder"] --> after
```

The first declaration in generated C changes from:

```c
lucky_declare(0, lucky_mul(7, 2));
```

to:

```c
lucky_declare(0, 14);
```

Both produce the same value. I fold only arithmetic expressions made entirely of integer literals when the result fits a signed 32-bit integer. If the result would overflow, I leave the operation unchanged so it still fails during execution. The optimization does not change the original Lucky file.

## Limits

The C generator follows the current Lucky language subset and uses checked 32-bit arithmetic. It does not generate the interpreter's step-by-step trace. Its error messages are shorter. If several errors are possible, reporting order can differ: C does not guarantee the order of operand evaluation, and the generated code evaluates an assignment value before checking its target. WebAssembly is generated directly from the AST, not from this C code. Lucky has no interactive input statement; the source file is the input used for this demonstration.
