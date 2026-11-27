# Capstone Mid Term

I reuse Lucky's parser and AST to translate the exercise into x86-64 assembly. Lucky keeps its own `num` and `wap` keywords. The shared `Transpiler` interface receives a `Program` and returns generated source text.

The code for this page is in [merge request !1](https://gitlab.com/jala-university1/cohort-3/ES.CSPR-366.GA.T2.26.M3/SC/cristian.galeano/capstone/-/merge_requests/1).

```mermaid
flowchart LR
    source["Lucky source"] --> parser["Lexer and parser"] --> ast["Program AST"]
    ast --> contract["Transpiler contract"]
    contract --> c["CTranspiler"]
    contract --> asm["AssemblerTranspiler"]
    asm --> intermediate["Intermediate C"] --> gcc["GCC -S"] --> assembly["x86-64 assembly"]
    assembly --> link["GCC assembler and linker"] --> executable["Executable"]
```

`AssemblerTranspiler` reuses the C backend and calls GCC to produce GNU assembler source in Intel syntax. GCC is therefore required. This is a two-stage translation, not a direct AST-to-assembly emitter.

## 1. Language definition

This is the grammar accepted by Lucky's parser. Conditions are parenthesized and blocks use braces. The midterm program does not use `if`.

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

`num`, `bark`, `if`, and `wap` are reserved words. Values are signed 32-bit integers with overflow checks, and a number literal cannot exceed `2147483647`. Lucky does not support functions, arrays, decimals, text, comments, division, `else`, the comparisons `>=`, `<=`, and `!=`, or parentheses for grouping arithmetic expressions. Variables share one program-wide scope. A loop whose condition never becomes false can run indefinitely.

## 2. Translation to assembly

I adapted the exercise without changing Lucky's syntax. I added `bark c;` to observe the final value:

```lucky
num a = 3;
num b = 5;
num c = a + b;
wap (c > 0) {
    c = c - 1;
}
bark c;
```

The C backend maps `a`, `b`, and `c` to slots 0, 1, and 2. GCC translates the intermediate C into assembly. The excerpts below come from the Windows x86-64 output of GCC 16.2.0 for `examples/midterm.lky`. Labels and instructions can vary with other GCC versions or platforms.

### Memory and initialization

The assembly reserves 12 bytes for the values of the three variables (4 bytes each) and 12 bytes to record which slots are declared:

```asm
.lcomm "lucky_values",12,8
.lcomm "lucky_defined",12,8
```

`main` passes the slot number in `ecx` and the value in `edx`. Inside `lucky_declare`, the value is written to its slot:

```asm
    lea rcx, 0[0+rax*4]              ; offset = slot * 4
    lea rdx, "lucky_values"[rip]     ; start of the array
    mov eax, DWORD PTR 24[rbp]       ; value received in edx
    mov DWORD PTR [rcx+rdx], eax     ; store it in memory
```

`lucky_assign` uses the same kind of store when the loop updates `c`.

### Arithmetic

Addition happens inside `lucky_add`:

```asm
    add rax, rdx
    mov rcx, rax
    call "lucky_checked"
```

Subtraction happens inside `lucky_sub`:

```asm
    sub rax, rdx
    mov rcx, rax
    call "lucky_checked"
```

Both operations use 64-bit registers. `lucky_checked` then verifies that the result fits a signed 32-bit integer.

### Control flow

This is `main` from the first declaration to the end of the loop:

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

I added the comments to explain the generated instructions. `jmp` goes to the first condition check, and `jg` returns to the loop body while `c` is greater than zero.

### Execution evidence

These screenshots come from runs on Windows with x86-64 GCC 16.2.0, at commit `cb73b92`. Java and GCC must be available on `PATH`.

The full test suite passed, including the assembly integration test:

![Test suite output](midterm-01-tests.png)

I generated the assembly, linked it, and ran the executable. It printed `0`, the final value of `c`:

![Assembly generation and execution](midterm-02-run.png)

The generated file contains the reserved memory, the addition, the subtraction, and the jumps explained above:

![Selected lines of the generated assembly](midterm-03-assembly.png)

The interpreter trace of the same program shows `c` going from 8 to 0, ending with `wap false`:

![Interpreter trace of the midterm program](midterm-05-trace.png)

## 3. Compiler phases and execution strategies

| Phase | Role for this example |
| --- | --- |
| Lexical analysis | Recognize names, numbers, keywords, and operators as tokens. |
| Syntax analysis | Check their structure and construct the AST. |
| Semantic analysis | Check meaning, such as whether a variable exists. Lucky currently performs declaration and variable checks during execution rather than in a separate semantic-analysis pass. |
| Optimization | Improve the program while preserving its behavior. Lucky offers optional constant folding, which does not change this example. |
| Code generation | Produce a target representation. Here the AST becomes C and GCC generates assembly. |

Lucky's constant folding only calculates arithmetic made of literals, such as `7 * 2`. The midterm program has no expression of that kind: `a + b` and `c - 1` use variables, and the optimizer does not propagate their values. The assembly generated with and without `--optimize` is identical. The assembly backend also calls GCC with `-O0`, so GCC optimizations are not enabled.

![Comparison of the assembly with and without optimization](midterm-04-constant-folding.png)

An ahead-of-time (**AOT**) compiler generates machine code before the program is run. In this example, GCC assembles and links the generated file before I execute it. A just-in-time (**JIT**) compiler generates machine code during execution, potentially using runtime information; it adds compilation work during that run and is useful when repeated execution can benefit from runtime-specific decisions. Lucky does not implement its own JIT.

## 4. Functional comparison

An imperative version updates `c` repeatedly. A functional version can pass the next value to a recursive function instead of mutating the same variable:

```haskell
countDown c
  | c > 0     = countDown (c - 1)
  | otherwise = c

main = print (countDown (3 + 5))
```

The recursive call represents the next iteration. Starting from 8, it returns zero when the condition becomes false. `print` performs the output. I have not executed the Haskell example.

| Aspect | Lucky (imperative) | Recursive (functional) |
| --- | --- | --- |
| State | `c` is reassigned in the same slot. | Each call receives a new value. |
| Repetition | `wap` jumps back to the loop body. | The function calls itself. |
| End | The condition becomes false. | The `otherwise` case returns the value. |
| Main concern | The result depends on the order of updates. | The recursion needs a reachable end case. |

## 5. Changes after the midterm presentation

The interpreter used `while (true)` with a `break`. Now the `while` condition shows when the loop ends:

```java
boolean shouldRepeat = checkLoopCondition(loop);

while (shouldRepeat) {
    loop.body().forEach(this::executeStatement);
    shouldRepeat = checkLoopCondition(loop);
}
```

`checkLoopCondition` evaluates the Lucky condition and records it in the trace, including the final `false`. The output and the trace did not change.

In `ConstantFolder`, I replaced short names with descriptive ones: `left` and `right` became `optimizedLeft` and `optimizedRight`, and `a` and `b` became `leftNumber` and `rightNumber`. The behavior did not change.
