# Capstone Mid Term

For the midterm I translate a Lucky program to x86-64 assembly. I keep Lucky's own words, `num` and `wap`, and reuse the same lexer, parser, and AST.

Code: [merge request !1](https://gitlab.com/jala-university1/cohort-3/ES.CSPR-366.GA.T2.26.M3/SC/cristian.galeano/capstone/-/merge_requests/1)

## How it works

```mermaid
flowchart LR
    source["Lucky source"] --> parser["Lexer and parser"] --> ast["AST"]
    ast --> asm["AssemblerTranspiler"]
    asm --> c["C code"] --> gcc["gcc -S"] --> assembly["x86-64 assembly"]
    assembly --> executable["Executable"]
```

`AssemblerTranspiler` does not write assembly by itself. It first uses `CTranspiler` to create C, and then asks GCC to turn that C into assembly (Intel syntax). Both transpilers share the `Transpiler` interface: they receive a `Program` and return text.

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

- It needs GCC for x86-64.
- I only tried it on Windows. Registers and calls are different on other systems.
- The generated code can change with the GCC version.
- `--target=asm` must be written before `--optimize`.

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

The variables `a`, `b`, and `c` are stored in slots 0, 1, and 2. The fragments below come from GCC 16.2.0 on Windows. The comments are not part of the generated file; they explain each line.

### Memory

12 bytes are reserved for the three values (4 bytes each), and 12 more to remember which variables were declared:

```asm
.lcomm "lucky_values",12,8
.lcomm "lucky_defined",12,8
```

`main` sends the slot in `ecx` and the value in `edx`. Inside `lucky_declare` the value is saved:

```asm
    lea rcx, 0[0+rax*4]              ; offset = slot * 4
    lea rdx, "lucky_values"[rip]     ; start of the array
    mov eax, DWORD PTR 24[rbp]       ; value that came in edx
    mov DWORD PTR [rcx+rdx], eax     ; save it
```

`lucky_assign` saves the new value of `c` in the same way.

### Arithmetic

Inside `lucky_add`:

```asm
    add rax, rdx
    mov rcx, rax
    call "lucky_checked"
```

Inside `lucky_sub`:

```asm
    sub rax, rdx
    mov rcx, rax
    call "lucky_checked"
```

The operation uses 64 bits, and then `lucky_checked` verifies that the result fits in 32 bits.

### Loop and jumps

```asm
    mov edx, 3
    mov ecx, 0
    call "lucky_declare"             ; a = 3
    mov edx, 5
    mov ecx, 1
    call "lucky_declare"             ; b = 5
    mov ecx, 1
    call "lucky_get"                 ; read b
    mov ebx, eax
    mov ecx, 0
    call "lucky_get"                 ; read a
    mov edx, ebx
    mov ecx, eax
    call "lucky_add"                 ; a + b
    mov edx, eax
    mov ecx, 2
    call "lucky_declare"             ; c = a + b
    jmp .L20                         ; check the condition first
.L21:                                ; loop body
    mov ecx, 2
    call "lucky_get"
    mov edx, 1
    mov ecx, eax
    call "lucky_sub"                 ; c - 1
    mov edx, eax
    mov ecx, 2
    call "lucky_assign"              ; c = c - 1
.L20:                                ; loop condition
    mov ecx, 2
    call "lucky_get"
    test eax, eax                    ; compare c with zero
    jg .L21                          ; repeat while c > 0
```

`jmp` goes to the condition before the first iteration. `jg` goes back to the body while `c` is greater than zero.

## 3. Run and results

From the repository root, with Java and GCC on `PATH`:

```powershell
powershell -NoProfile -File scripts/test.ps1
java -cp build/classes lucky.Transpile --target=asm examples/midterm.lky build/midterm.s
gcc build/midterm.s -o build/midterm.exe
./build/midterm.exe
```

The screenshots were taken on Windows with GCC 16.2.0, at commit `1a8edfe`.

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
| Code generation | Produces the target code: first C, then assembly with GCC. |

### Why constant folding changes nothing here

Constant folding only calculates operations between literals, such as `7 * 2`. Here `a + b` and `c - 1` use variables, and the optimizer does not follow their values. The assembly with and without `--optimize` is identical. GCC also runs with `-O0`, so it does not optimize either.

![Comparison of the assembly with and without optimization](midterm-04-constant-folding.png)

### JIT and AOT

An ahead-of-time (AOT) compiler creates machine code before the program runs. That is what happens here: GCC builds the executable first. It starts fast, but the build is made for one target.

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

### Small fixes

- If GCC cannot run, the error now says why.
- The assembler test removes its temporary files even when it fails.

## What I would improve

Generate the assembly directly from the AST, without going through C. I would also remove the repeated `instanceof` checks and treat multiplication like the other binary operations.
