# Lucky Capstone

I named Lucky after my old dog. `bark` is inspired by his bark and `wap` by the way he wags his tail. I built the language toolchain in Java.

```mermaid
flowchart LR
    source["Lucky program"] --> ast["Lexer + parser + AST"]
    ast --> interpret["Java interpreter"]
    ast --> optimize["Optional constant folding"]
    ast --> transpile["C transpiler"]
    optimize --> transpile
    transpile --> compile["C compiler"]
    compile --> run["Program output"]
```

| Stage | Status | Documentation |
| --- | --- | --- |
| Language design | Implemented | [Lucky language](01-language/language) |
| Interpreter and trace | Implemented | [Interpreter](02-interpreter/interpreter) |
| C transpiler and optimization | Implemented locally | [C transpiler and optimization](03-transpiler/design) |
| WebAssembly and full build | Future stages | See the course guide |

I keep the code in the [Lucky repository](https://gitlab.com/jala-university1/cohort-3/ES.CSPR-366.GA.T2.26.M3/SC/cristian.galeano/capstone). This wiki describes the local working version; the newest changes need to be published separately.
