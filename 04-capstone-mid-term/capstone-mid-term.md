# Capstone Mid Term

For the midterm I translate a Lucky program to x86-64 assembly. I keep Lucky's own words, `num` and `wap`, and reuse the same lexer, parser, and AST.

Code: [merge request !1](https://gitlab.com/jala-university1/cohort-3/ES.CSPR-366.GA.T2.26.M3/SC/cristian.galeano/capstone/-/merge_requests/1)

## How it works

```mermaid
flowchart LR
    source["Lucky source"] --> parser["Lexer and parser"] --> ast["AST"]
    ast --> contract["Transpiler interface"]
    contract --> c["CTranspiler: C code"]
    contract --> asm["AssemblerTranspiler: x86-64 assembly"]
    asm --> gcc["GCC assembles and links"] --> executable["Executable"]
```

`AssemblerTranspiler` writes the assembly directly from the AST. It does not use the C transpiler. GCC only turns the assembly file into an executable.

Every target implements the same contract:

```java
public interface Transpiler {
    String targetName();
    String generate(Program program);
}
```

The command picks a target from a map, so adding another transpiler means implementing the interface and adding one entry:

```java
private static final Map<String, Transpiler> TARGETS = Map.of(
    "c", new CTranspiler(),
    "asm", new AssemblerTranspiler());
```

This is the code at commit `8f74d11`, the midterm delivery. The [WebAssembly](../05-webassembly/webassembly) stage later added a `bytes` method to the interface for binary output, and the `wat` and `wasm` targets to the map.

## 1. Grammar

```text
program       = { statement } ;
statement     = "num" identifier "=" expression ";"
              | identifier "=" expression ";"
              | "bark" expression ";"
              | "if" "(" condition ")" block
              | "wap" "(" condition ")" block ;
block         = "{" { statement } "}" ;
condition     = expression ( ">" | "<" | "==" ) expression ;
expression    = product { ( "+" | "-" ) product } ;
product       = primary { "*" primary } ;
primary       = number | identifier | "-" primary ;
identifier    = ( letter | "_" ) { letter | digit | "_" } ;
number        = digit { digit } ;
```

`num`, `bark`, `if`, and `wap` are reserved words. The midterm program does not use `if`.

### Limits of the language

- Only signed 32-bit integers. Overflow is an error, and a literal cannot be larger than `2147483647`.
- No functions, arrays, decimals, text, comments, division, or `else`.
- No `>=`, `<=`, or `!=`.
- No parentheses to group arithmetic.
- All variables share one scope.
- A loop runs forever if its condition never becomes false.

### Limits of the assembly translation

- Only x86-64 Windows (GNU assembler, Intel syntax). Other systems pass arguments in other registers.
- GCC is needed to assemble and link the file.
- It uses `printf`, `_write`, and `exit` from the C runtime.
- The code is not optimized: every operation goes through the stack, and some variable checks are repeated.
- `--target` must be written before `--optimize`.

## 2. The program and its assembly

This is the exercise written in Lucky. I added `bark c;` to see the final value.

```lucky
num a = 3;
num b = 5;
num c = a + b;
wap (c > 0) {
    c = c - 1;
}
bark c;
```

The fragments below are copied from the generated file, including its comments.

| Lucky | Assembly |
| --- | --- |
| Variable | A 4-byte space in `.data`, plus 1 byte that says if it was declared. |
| Expression | The result stays in `eax`. The stack keeps the left side while the right side is calculated. |
| `+`, `-`, `*` | `add`, `sub`, `imul`, followed by `jo` to detect overflow. |
| `if` | `cmp` and a jump that skips the block when the condition is false. |
| `wap` | A jump to the condition, and a conditional jump back to the body. |
| `bark` | A call to `printf`. |

### Memory and initialization

Each variable gets its space in memory, starting at zero:

```asm
lucky_var0: .long 0    # a
lucky_var1: .long 0    # b
lucky_var2: .long 0    # c
lucky_defined0: .byte 0
lucky_defined1: .byte 0
lucky_defined2: .byte 0
```

`num a = 3;` stores the value and marks the variable as declared. The first two lines stop the program if `a` already exists:

```asm
    # num a
    cmp byte ptr [rip + lucky_defined0], 0
    jne lucky_redeclared
    mov eax, 3
    mov dword ptr [rip + lucky_var0], eax
    mov byte ptr [rip + lucky_defined0], 1
```

### Arithmetic

`num c = a + b;` loads `a`, keeps it on the stack, loads `b`, and adds them:

```asm
    mov eax, dword ptr [rip + lucky_var0]
    push rax
    cmp byte ptr [rip + lucky_defined1], 0
    je lucky_undefined
    mov eax, dword ptr [rip + lucky_var1]
    mov ecx, eax
    pop rax
    add eax, ecx
    jo lucky_overflow
    mov dword ptr [rip + lucky_var2], eax
```

### Loop and jumps

```asm
    # wap
    jmp .Lwap_check0
.Lwap_body0:
    # c = ...
    cmp byte ptr [rip + lucky_defined2], 0
    je lucky_undefined
    cmp byte ptr [rip + lucky_defined2], 0
    je lucky_undefined
    mov eax, dword ptr [rip + lucky_var2]
    push rax
    mov eax, 1
    mov ecx, eax
    pop rax
    sub eax, ecx
    jo lucky_overflow
    mov dword ptr [rip + lucky_var2], eax
.Lwap_check0:
    cmp byte ptr [rip + lucky_defined2], 0
    je lucky_undefined
    mov eax, dword ptr [rip + lucky_var2]
    push rax
    mov eax, 0
    mov ecx, eax
    pop rax
    cmp eax, ecx
    jg .Lwap_body0
```

`jmp` goes to the condition before the first iteration. `cmp` compares `c` with zero, and `jg` goes back to the body while `c` is greater. The two checks at the start of the body are one for the variable being assigned and one for the variable being read.

### Errors

The assembly stops with the same errors as the C target: integer overflow, undefined variable, and variable already declared.

## 3. Run and results

From the repository root, with Java and GCC on `PATH`:

```powershell
powershell -NoProfile -File scripts/test.ps1
java -cp build/classes lucky.Transpile --target=asm examples/midterm.lky build/midterm.s
gcc build/midterm.s -o build/midterm.exe
./build/midterm.exe
```

The screenshots were taken on Windows with GCC 16.2.0, at commit `8f74d11`.

All tests pass:

![Test suite output](midterm-01-tests.png)

The program is translated, linked, and executed. It prints `0`, the final value of `c`:

![Assembly generation and execution](midterm-02-run.png)

Memory, addition, subtraction, and jumps in the generated file:

![Selected lines of the generated assembly](midterm-03-assembly.png)

The interpreter trace shows `c` going from 8 to 0 and ending with `wap false`:

![Interpreter trace of the midterm program](midterm-05-trace.png)

## 4. Compiler phases

| Phase | In this example |
| --- | --- |
| Lexical analysis | Splits the text into tokens: names, numbers, keywords, and symbols. |
| Syntax analysis | Checks the order of the tokens and builds the AST. |
| Semantic analysis | Checks meaning, for example if a variable exists. Lucky does these checks while the program runs, not in a separate pass. |
| Optimization | Improves the program without changing what it does. Lucky has optional constant folding. |
| Code generation | Produces the target code. Here the AST becomes assembly, and GCC assembles and links it. |

### Why constant folding changes nothing here

Constant folding only calculates operations between literals, such as `7 * 2`. Here `a + b` and `c - 1` use variables, and the optimizer does not follow their values. The assembly with and without `--optimize` is identical. GCC only assembles the file, so it does not optimize it.

![Comparison of the assembly with and without optimization](midterm-04-constant-folding.png)

### JIT and AOT

An ahead-of-time (AOT) compiler creates machine code before the program runs. That is what happens here: the assembly is generated and assembled first. It starts fast, but the build is made for one target.

A just-in-time (JIT) compiler creates machine code while the program runs. It can use information from that run to optimize code that repeats, but compiling takes time during execution. Lucky does not have a JIT.

## 5. Functional comparison

The same countdown written with recursion in Haskell:

```haskell
countDown c
  | c > 0     = countDown (c - 1)
  | otherwise = c

main = print (countDown (3 + 5))
```

Instead of changing `c`, each call receives a new value. It returns zero at the end. This version is only for comparison; it has not been executed.

| Aspect | Lucky (imperative) | Recursion (functional) |
| --- | --- | --- |
| State | `c` changes in the same slot. | Each call gets a new value. |
| Repetition | `wap` jumps back to the body. | The function calls itself. |
| End | The condition becomes false. | The `otherwise` case returns. |
| Risk | The order of the updates matters. | It needs an end case it can reach. |

## 6. Changes after the presentation

### The loop in the interpreter

It used `while (true)` with a `break`. Now the Java condition shows when the loop ends:

```java
boolean shouldRepeat = checkLoopCondition(loop);

while (shouldRepeat) {
    loop.body().forEach(this::executeStatement);
    shouldRepeat = checkLoopCondition(loop);
}
```

`checkLoopCondition` evaluates the Lucky condition and writes it in the trace, including the last `false`. The output and the trace are the same as before.

### Names in constant folding

`left` and `right` are now `optimizedLeft` and `optimizedRight`. `a` and `b` are now `leftNumber` and `rightNumber`.

## What I would improve

Use registers instead of pushing every left operand to the stack, remove the repeated checks, and support Linux. In the Java code, I would remove the repeated `instanceof` checks and treat multiplication like the other binary operations.
