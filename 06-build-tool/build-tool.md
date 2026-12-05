# 6. Build tool

Part 6 asks for a simple build mechanism. It has to run the interpreter, generate the transpiled code, generate the `.wasm` file, organize the files for distribution, and make clear which command the evaluator runs.

The command is:

```powershell
npm run build
npm run serve
```

Then open `http://localhost:8000/`.

## Why npm scripts

The WebAssembly part already needs Node.js to run the `.wasm` outside the browser. Using npm scripts adds no new tool, and it works the same on Windows, Linux, and macOS. `make` is not installed on Windows by default. The build uses no npm packages: only Node.js and Java.

`package.json` lists one script per stage:

```json
"scripts": {
  "compile": "node scripts/build.mjs compile",
  "interpret": "node scripts/build.mjs interpret",
  "transpile": "node scripts/build.mjs transpile",
  "wasm": "node scripts/build.mjs wasm",
  "web": "node scripts/build.mjs web",
  "build": "node scripts/build.mjs all",
  "serve": "node scripts/serve.mjs",
  "test": "powershell -NoProfile -File scripts/test.ps1"
}
```

I put the steps in `scripts/build.mjs` instead of chaining commands in `package.json`, because `javac` needs the list of every `.java` file, and the shell syntax to build that list is different on Windows and Linux.

## The flow

```mermaid
flowchart LR
    clean["Clean dist/"] --> compile["compile: javac"]
    compile --> interpret["interpret: lucky.Lucky"]
    interpret --> transpile["transpile: C, optimized C, assembly"]
    transpile --> wasm["wasm: WAT and .wasm, run with Node.js"]
    wasm --> web["web: copy the page"]
    web --> dist["dist/"]
```

Each stage calls the same commands the earlier parts document, so the build does not duplicate the compiler. For example, the `transpile` stage runs `lucky.Transpile` once per target:

```javascript
function transpile({ program, out, name }) {
  title('Generate the transpiled code');
  transpileTo('c', [], program, out, `c/${name}.c`);
  transpileTo('c', ['--optimize'], program, out, `c/${name}-optimized.c`);
  transpileTo('asm', [], program, out, `assembly/${name}.s`);
}
```

The `wasm` stage runs the module with the same `web/lucky-host.js` the browser uses, and compares the result with the interpreter output from the earlier stage. If they differ, the build fails:

```text
WebAssembly output matches the interpreter.
```

The input is `examples/lucky.lky` by default. Another program can be built with:

```powershell
npm run build -- --program=examples/midterm.lky
```

## Files for distribution

Every result goes to `dist/`, grouped by stage. The `web` folder holds only what a browser needs, so it can be copied to any static server as it is.

```text
dist/
  interpreter/   output.txt, trace.txt
  c/             lucky.c, lucky-optimized.c
  assembly/      lucky.s
  web/           index.html, lucky-host.js, program.wasm, program.wat
```

A new build deletes the previous `dist/`, so old files do not stay mixed with new ones. Because deleting a folder is dangerous, the build writes a marker file `.lucky-build` in `dist/` and only deletes a folder that has it. If `--out` points to another folder with files, the build stops:

```text
Error: ... was not created by the Lucky build, so it will not be deleted.
```

## Serving the page

`npm run serve` starts `scripts/serve.mjs`, a small server with no dependencies. It sends `.wasm` as `application/wasm` and `.js` as `text/javascript`. The type matters: during the WebAssembly part, `jwebserver` sent `.mjs` files as `application/octet-stream`, and Chrome refused to run the module. The server only reads files inside `dist/web` and only listens on `localhost`.

## Results

![npm run build output](build-01-npm.png)

The build compiled 26 Java files, printed the 14 lines of the interpreter, generated the five files, ran the `.wasm`, confirmed that its output matches the interpreter, and listed the content of `dist/`.

![The built page served by npm run serve in Chrome](build-02-browser.png)

`BuildTest` runs the build as the evaluator would, in a temporary folder. It checks:

- every file in `dist/` and its content;
- that a second build removes files left by the first;
- that the server sends the page and the right types, and does not return files outside its folder;
- that it refuses to delete a folder it did not create;
- that a program with an error stops the build with the interpreter's message.

## Relation to bundlers

A bundler such as webpack starts from an entry file, follows the imports to build a dependency graph, and produces optimized files for the browser: it can minify, remove unused code (tree shaking), and transpile with Babel. My build tool does a smaller part of that job: it runs the stages in order, reduces manual steps to one command, and organizes the result for distribution. It does not minify or analyze dependencies, because the page has only one JavaScript module and one `.wasm` file.

## Limits

- Every build compiles all the Java code again; there is no incremental or watch mode.
- Java and Node.js must be on `PATH`. The C and assembly files are generated but not compiled, so the build does not need GCC.
- `npm test` uses PowerShell, so the test script only runs on Windows as it is.
