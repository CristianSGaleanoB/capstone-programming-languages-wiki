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

`Expression` and `Statement` are Java interfaces used as common types for AST nodes. The host language is Java, and the Java Virtual Machine is the bridge to the computer. A Lucky variable is an entry in a Java `Map<String, Integer>`, and `bark` sends its value to the console through Java output. Its trace records declarations, assignments, output, condition results, and the current state.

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

The AST represents the operation so the interpreter, the optimizer, and every transpiler (C, assembly, WAT, and `.wasm`) can process the same program structure. Building the tree does not execute the multiplication.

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

The first command compiles the code and runs the tests. If Node.js or GCC is unavailable, it reports which tests were skipped. The second command interprets the example. `bark` writes to standard output; the trace is written to standard error.

## Observed execution

The example was executed with `luckyAge = 7 * 2`. It printed 14 down to 1 and exited successfully. Each trace line shows the step, the action, and the state of every variable after it. These are the first and last lines of the 47-step trace:

```text
[trace] Step 1: declare luckyAge = 14 | State: {luckyAge=14}
[trace] Step 2: declare countdown = 14 | State: {luckyAge=14, countdown=14}
[trace] Step 3: declare finish = 0 | State: {luckyAge=14, countdown=14, finish=0}
[trace] Step 4: if true | State: {luckyAge=14, countdown=14, finish=0}
[trace] Step 5: wap true | State: {luckyAge=14, countdown=14, finish=0}
[trace] Step 6: bark 14 | State: {luckyAge=14, countdown=14, finish=0}
...
[trace] Step 44: wap true | State: {luckyAge=14, countdown=1, finish=0}
[trace] Step 45: bark 1 | State: {luckyAge=14, countdown=1, finish=0}
[trace] Step 46: assign countdown = 0 | State: {luckyAge=14, countdown=0, finish=0}
[trace] Step 47: wap false | State: {luckyAge=14, countdown=0, finish=0}
```

The loop ends at step 47, when `wap` checks `countdown > finish` and gets `false`. `luckyAge` stays 14 the whole time.

The screenshot sends the trace (standard error) to a file and shows it after the `bark` output (standard output), so the two streams do not mix on screen:

![Interpreter output, then the full trace](interpreter-trace.png)

## Code organization

```text
src/main/java/lucky/
  lexer/              tokens and lexical analysis
  ast/expression/     expressions
  ast/statement/      statements
  parser/             AST construction
  runtime/            interpretation and trace
  optimizer/          constant folding
  transpiler/         C, assembly, WAT, and .wasm generation
  Lucky.java          interpreter entry point
  Transpile.java      transpiler entry point (--target=c|asm|wat|wasm)
src/test/java/lucky/  one test class per stage
examples/             Lucky input programs
web/                  browser page and JavaScript host
scripts/              test script, build tool, server, .wasm runner
package.json          npm scripts of the build
```
