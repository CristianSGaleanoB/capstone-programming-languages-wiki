# Architecture

Lucky has a core that only works with data in memory, and a few adapters around it that read files, start processes, and talk to the browser. I drew it with the first three levels of the C4 model: context, containers, and components.

## Level 1: System context

```mermaid
flowchart TB
    me["Author<br/>writes a .lky program and runs the build"]
    evaluator["Evaluator<br/>runs one command and checks the result"]

    lucky["Lucky<br/>toolchain for a small language<br/>interprets, transpiles, and compiles .lky programs"]

    jdk["JDK<br/>javac compiles, java runs"]
    node["Node.js and npm<br/>run the build tool and the local server"]
    browser["Browser<br/>its engine runs the .wasm module"]
    gcc["GCC<br/>compiles the generated C and assembly"]

    me -->|"npm run build"| lucky
    evaluator -->|"npm run build, npm run serve"| lucky
    lucky -->|"uses"| jdk
    lucky -->|"uses"| node
    lucky -->|"gives program.wasm to"| browser
    lucky -.->|"only in npm test"| gcc
```

The build needs only Java and Node.js. GCC appears only in the tests, which compile and run the generated C and assembly. Lucky does not use Emscripten or Docker: the WebAssembly module is written directly from the AST.

## Level 2: Containers

A container here is a part that runs on its own, not a Docker container.

```mermaid
flowchart TB
    user["Author or evaluator, in a terminal"]

    subgraph lucky["Lucky"]
        pkg["package.json<br/>names of the npm commands"]
        build["Build tool<br/>scripts/build.mjs, Node.js<br/>runs the five steps in order"]
        java["Java toolchain<br/>lucky.Lucky and lucky.Transpile<br/>classes in build/classes"]
        serve["Local server<br/>scripts/serve.mjs, Node.js<br/>port 8000"]
        page["Page and host<br/>index.html and lucky-host.js<br/>run in the browser"]
        tests["Tests<br/>scripts/test.ps1 and src/test<br/>PowerShell and Java"]
        source[("examples/lucky.lky<br/>source program")]
        dist[("dist/<br/>every generated file")]
    end

    browser["Browser"]

    user -->|"npm run build"| pkg
    user -->|"npm run serve"| pkg
    user -->|"npm test"| pkg
    pkg --> build
    pkg --> serve
    pkg --> tests
    build -->|"starts javac and java"| java
    java -->|"reads"| source
    java -->|"prints or writes files"| build
    build -->|"writes"| dist
    serve -->|"reads dist/web"| dist
    browser -->|"HTTP GET to localhost:8000"| serve
    serve -->|"index.html, lucky-host.js, program.wasm"| page
    page -->|"runs inside"| browser
    tests -.->|"check"| java
    tests -.->|"check"| build
    tests -.->|"check"| serve
```

| Container | Files | Technology | Responsibility |
| --- | --- | --- | --- |
| Commands | `package.json` | npm scripts | Give each command a short name |
| Build tool | `scripts/build.mjs` | Node.js | Run the steps in order and organize `dist/` |
| Java toolchain | `src/main/java/lucky/` | Java | Understand Lucky and generate every output |
| Local server | `scripts/serve.mjs` | Node.js | Send the files in `dist/web` over HTTP |
| Page and host | `web/index.html`, `web/lucky-host.js` | HTML and JavaScript | Load the `.wasm` module and give it `bark` and `error` |
| Tests | `scripts/test.ps1`, `src/test/java/lucky/` | PowerShell and Java | Check every stage |

The build tool knows nothing about the language. It only starts Java and stores what comes out. The server generates nothing. It only sends files.

## Level 3: Components of the Java toolchain

```mermaid
flowchart LR
    subgraph adapters["Adapters: read and write files"]
        lucky["Lucky.java<br/>interpret a program"]
        transpile["Transpile.java<br/>generate one target<br/>TARGETS map"]
    end

    subgraph front["Core, front end: the same for every tool"]
        lexer["Lexer<br/>text to tokens"]
        parser["Parser<br/>tokens to AST"]
        ast["AST<br/>Program, Statement, Expression<br/>Java records"]
    end

    subgraph back["Core, back end: what happens to the AST"]
        interpreter["Interpreter<br/>runs the AST and records the trace"]
        folder["ConstantFolder<br/>7 * 2 becomes 14<br/>only with --optimize"]
        contract{{"Transpiler interface<br/>targetName, generate, bytes"}}
        c["CTranspiler<br/>c"]
        asm["AssemblerTranspiler<br/>asm"]
        wat["WatTranspiler<br/>wat"]
        wasm["WasmTranspiler<br/>wasm"]
        module["WasmModule<br/>text and binary"]
    end

    lucky --> lexer
    transpile --> lexer
    lexer --> parser --> ast
    lucky --> interpreter
    ast --> interpreter
    transpile -.->|"with --optimize"| folder
    ast -.-> folder
    transpile -->|"picks one with --target"| contract
    contract --- c
    contract --- asm
    contract --- wat
    contract --- wasm
    wat -->|"text"| module
    wasm -->|"binary"| module
```

The packages `lexer`, `parser`, `ast`, `runtime`, `optimizer`, and `transpiler` are the core. They never read a file or start a process: they receive text or an AST and return tokens, an AST, a string, or bytes. Only the two commands touch the disk. `Lucky.java` reads the `.lky` file and gives the interpreter two functions, one for the output and one for the trace. `Transpile.java` reads the `.lky` file and writes the bytes that the chosen target returns.

`Transpile.java` does not know how any target works. It looks up the name in the `TARGETS` map and calls `bytes(program)` on whatever it finds. A new target implements `Transpiler` and is added to the map.

## Level 3: Components in the browser

```mermaid
flowchart LR
    subgraph browser["Browser"]
        html["index.html<br/>module script"]
        host["lucky-host.js<br/>runLucky"]
        engine["WebAssembly engine"]
        module["program.wasm<br/>261 bytes"]
        output["Page output<br/>bark lines and status"]
    end

    html -->|"fetch program.wasm"| module
    html -->|"runLucky with the bytes"| host
    host -->|"WebAssembly.instantiate"| engine
    engine -->|"validates and compiles"| module
    host -->|"calls the exported main"| module
    module -->|"imported bark, one i32"| host
    module -->|"imported error, code 1, 2, or 3"| host
    host -->|"each line"| html
    html --> output
```

The module cannot print or change the page. It exports `main` and imports two functions from JavaScript: `bark` receives each printed value, and `error` receives an error code and stops the program. Only numbers cross that boundary, so the module needs no memory section. The same `lucky-host.js` runs the module in the build, in the tests, and in the page.
