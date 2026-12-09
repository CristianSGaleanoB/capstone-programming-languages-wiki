# 1. Lucky language design

I named this language after my old dog Lucky. `bark` represents his bark, and `wap` represents the movement of his tail. I chose Java to build the toolchain.

## Java and documentation conventions

I write wiki pages and Java comments in English. A short Javadoc before each public production type explains its purpose; additional comments describe non-obvious rules or contracts.

| Element | Convention | Example |
| --- | --- | --- |
| Package | lowercase | `lucky.parser` |
| Class, record, interface, enum | PascalCase | `NumberExpression` |
| Method, variable, record component | camelCase | `luckyAge` |
| Enum value or constant | UPPER_SNAKE_CASE | `EQUAL_EQUAL` |
| Test class | concept followed by `Test` | `ParserTest` |

I name interfaces by their role, such as `Statement`, without requiring an `I` prefix.

| Feature | Lucky syntax |
| --- | --- |
| Integer declaration | `num luckyAge = 7 * 2;` |
| Assignment | `countdown = countdown - 1;` |
| Arithmetic | `+`, `-`, `*` |
| Comparison | `>`, `<`, `==` |
| Conditional | `if (condition) { ... }` |
| Loop | `wap (condition) { ... }` |
| Output | `bark value;` |

## Example program

Lucky is 14 years old. I keep his age in `luckyAge` and use `countdown` for the loop so the original age stays unchanged.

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

The interpreter prints the numbers from 14 to 1. The loop checks its condition before each iteration.

## Internal representation

The parser builds an abstract syntax tree (AST). For the first declaration, the tree contains the operation, not its calculated result:

```mermaid
flowchart TD
    declaration["Declaration: luckyAge"] --> multiply["Multiply"]
    multiply --> left["Number: 7"]
    multiply --> right["Number: 2"]
```

The whole example becomes a `Program` with four statements. The `if` and the `wap` keep their condition and a list of statements as their body:

```mermaid
flowchart TD
    program["Program"] --> d1["Declaration: luckyAge"]
    program --> d2["Declaration: countdown"]
    program --> d3["Declaration: finish"]
    program --> ifNode["IfStatement"]
    d1 --> mul["MultiplyExpression: 7 * 2"]
    d2 --> var1["VariableExpression: luckyAge"]
    d3 --> zero["NumberExpression: 0"]
    ifNode --> cond1["BinaryExpression: countdown > finish"]
    ifNode --> wap["Wap"]
    wap --> cond2["BinaryExpression: countdown > finish"]
    wap --> bark["Bark: countdown"]
    wap --> assign["Assignment: countdown"]
    assign --> minus["BinaryExpression: countdown - 1"]
```

Each node is a Java `record` in `lucky.ast`. This is the parser output for the first statement, printed with the record's `toString`:

```text
Declaration[name=luckyAge, initializer=MultiplyExpression[left=NumberExpression[value=7], right=NumberExpression[value=2]]]
```

Every tool reads this same tree. The interpreter executes it, `ConstantFolder` rewrites it, and the C, assembly, and WebAssembly generators each turn it into their own output. None of them reads the source text again, so the program is parsed once.

## Rules and limits

Variables hold signed 32-bit integers and share one program-wide environment, including inside blocks. A variable must be declared before use. Duplicate declarations and arithmetic overflow produce errors. Integer literals cannot exceed `2147483647`, including the magnitude following a unary minus. Multiplication takes precedence over addition and subtraction. Conditions require parentheses; simple statements end with `;`. The body of `if` and `wap` is a block between `{` and `}`, and it can contain any statement, including another `wap`.

This version has no decimals, strings, comments, functions, arrays, `else`, division, or grouping parentheses in arithmetic expressions. It has no interactive input statement. A `wap` loop can run forever if its condition never becomes false.
