# Lucky Capstone

Author: Cristian Stiven Galeano Barbosa

I named Lucky after my old dog. `bark` is inspired by his bark and `wap` by the way he wags his tail. I built the language toolchain in Java.

```mermaid
flowchart LR
    source["Lucky program"] --> ast["Lexer + parser + AST"]
    ast --> interpret["Java interpreter"]
    ast --> optimize["Optional constant folding"]
    ast --> contract["Transpiler interface"]
    optimize --> contract
    contract --> c["CTranspiler: C code"] --> compile["C compiler"] --> run["Program output"]
    contract --> asm["AssemblerTranspiler: x86-64 assembly"] --> assemble["GCC assembles and links"] --> run
    contract --> wasm["WatTranspiler and WasmTranspiler: WebAssembly"] --> browser["Browser"] --> run
    build["npm run build"] -.-> interpret
    build -.-> contract
    build -.-> dist["dist/ folder"]
```

The [Architecture](architecture/architecture) page shows the same toolchain with C4 diagrams: context, containers, and components.

| Stage | Status | Documentation |
|-------|--------|---------------|
| Language design | Implemented | [Lucky language](01-language/language) |
| Interpreter and trace | Implemented | [Interpreter](02-interpreter/interpreter) |
| C transpiler and optimization | Implemented | [C transpiler and optimization](03-transpiler/design) |
| Midterm assembly translation | Implemented | [Capstone Mid Term](04-capstone-mid-term/capstone-mid-term) |
| WebAssembly | Implemented and merged | [WebAssembly](05-webassembly/webassembly) |
| Build tool | Implemented and merged | [Build tool](06-build-tool/build-tool) |
| Part 7: Final reflection | Written | [Final reflection](07-final-reflection/final-reflection) |

## Course topics in Lucky

| Topic | Where it appears in Lucky |
|-------|---------------------------|
| Object-oriented programming | `Expression`, `Statement`, and `Transpiler` are interfaces. Each target implements `Transpiler` in its own way, and `lucky.Transpile` uses them without knowing which one it has. |
| Compilers | The lexer turns text into tokens, the parser builds the AST, and each target generates code from it. See the phases in the [Mid Term](04-capstone-mid-term/capstone-mid-term). |
| Interpreters | `Interpreter` executes the AST directly and records a trace. It produces no file. |
| Transpilers | `CTranspiler` turns the same AST into C source code, which GCC then compiles. |
| Optimization | `ConstantFolder` replaces `7 * 2` with `14` before code generation. |
| Babel | Babel parses JavaScript into an AST, transforms it, and generates code. Lucky follows the same three steps: parser, `ConstantFolder`, and a `Transpiler`. |
| WebAssembly | `WasmModule` writes WAT and a `.wasm` file that runs in the browser. |
| Build tools and bundlers | `npm run build` runs every stage and organizes the result in `dist/`. |

## Interpreting, transpiling, and compiling in Lucky

| Approach | What Lucky produces | When the program runs |
|----------|---------------------|-----------------------|
| Interpreting | Nothing; the output and the trace appear directly | While the interpreter walks the AST |
| Transpiling | C source code | After GCC compiles the C file |
| Compiling to a low-level target | x86-64 assembly or a WebAssembly module | After GCC assembles it, or when the browser loads the module |

I keep the code in the [Lucky repository](https://gitlab.com/jala-university1/cohort-3/ES.CSPR-366.GA.T2.26.M3/SC/cristian.galeano/capstone). All stages are merged into `main`: the midterm in [merge request !1](https://gitlab.com/jala-university1/cohort-3/ES.CSPR-366.GA.T2.26.M3/SC/cristian.galeano/capstone/-/merge_requests/1), and WebAssembly with the build tool in [merge request !2](https://gitlab.com/jala-university1/cohort-3/ES.CSPR-366.GA.T2.26.M3/SC/cristian.galeano/capstone/-/merge_requests/2).