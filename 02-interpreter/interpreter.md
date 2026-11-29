---
title: Interpreter
---
# 2. Interpreter and trace

I implemented the interpreter in Java. It reads a Lucky file, builds an AST, and executes its statements.

```mermaid
flowchart LR
    file["Lucky file"] --> read["Read as text"]
    read --> lexer["Lexer: text to tokens"]
    lexer --> parser["Parser: tokens to AST"]
    parser --> interpreter["Interpreter: execute AST"]
    interpreter --> output["bark output"]
    interpreter --> trace["Execution trace"]
```

| Component | Responsibility |
| --- | --- |
| `Lucky` | Reads the source file and connects the stages. |
| `Lexer` | Recognizes tokens such as `num`, names, numbers, and operators. |
| `Parser` | Checks syntax and builds a `Program` AST. |
| `Program` | Holds the ordered list of statements. |
| `Interpreter` | Evaluates expressions and executes declarations, assignments, `if`, `wap`, and `bark`. |

`Expression` and `Statement` are Java interfaces used as common types for AST nodes. The interpreter stores variables in a map. Its trace records declarations, assignments, output, condition results, and the current state.

## Follow one declaration

For `num luckyAge = 7 * 2;`, I use each stage for a different purpose:

```mermaid
flowchart TD
    source["Source: num luckyAge = 7 * 2;"] --> lexer["Lexer recognizes words, numbers and symbols"]
    lexer --> tokens["NUM, IDENTIFIER, EQUALS, NUMBER, STAR, NUMBER, SEMICOLON"]
    tokens --> parser["Parser checks the structure and builds the AST"]
    parser --> declaration["Declaration: luckyAge"]
    declaration --> multiply["MultiplyExpression"]
    multiply --> seven["NumberExpression: 7"]
    multiply --> two["NumberExpression: 2"]
    declaration -.-> interpreter["Interpreter evaluates 7 * 2 and stores luckyAge = 14"]
```

The AST represents the operation so the interpreter, optimizer, and C generator can process the same program structure. Building the tree does not execute the multiplication.

## How a loop ends

The interpreter checks the `wap` condition before the first iteration and again after each one. The Java `while` ends when that check returns `false`:

```java
boolean shouldRepeat = checkLoopCondition(loop);

while (shouldRepeat) {
    loop.body().forEach(this::executeStatement);
    shouldRepeat = checkLoopCondition(loop);
}
```

If the Lucky condition never becomes false, the program keeps running.

## Run and test

From the repository root in PowerShell:

```powershell
powershell -NoProfile -File scripts/test.ps1
java -cp build/classes lucky.Lucky examples/lucky.lky
```

The first command compiles the code and runs the tests. C integration tests are reported as skipped if GCC is unavailable. The second command interprets the example. `bark` writes to standard output; the trace is written to standard error.

## Observed execution

The example was executed with `luckyAge = 7 * 2`. It printed 14 down to 1 and exited successfully. The trace ended with `countdown=0`, while `luckyAge` remained 14.

![Screenshot of the interpreter execution](image.png)

The screenshot above is the existing evidence from the interpreter work. It is not evidence of a C or WebAssembly execution.

## Code organization

```text
src/main/java/lucky/
  lexer/              tokens and lexical analysis
  ast/expression/     expressions
  ast/statement/      statements
  parser/             AST construction
  runtime/            interpretation and trace
  optimizer/          constant folding
  transpiler/         C and assembly generation
  Lucky.java          interpreter entry point
  Transpile.java      transpiler entry point
src/test/java/lucky/  tests
examples/             Lucky input programs
```
