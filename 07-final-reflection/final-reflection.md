# Part 7: Final reflection

## What was the hardest part: interpreting, transpiling, or compiling?

Compiling was the hardest part for me. The generated code has to be optimized, and the quality and speed of a language depend on that work.

## What are the advantages and disadvantages of each approach?

| Approach | Advantage | Disadvantage |
|----------|-----------|--------------|
| Interpreting | Everything happens at run time, so I can change the Lucky program and run it again without compiling. This is the approach I find most interesting. | It may run more slowly. I did not measure it. |
| Transpiling to C | The result is very efficient. | It always needs GCC to compile the C code. |
| Compiling | It is effective. | I have to compile again after every change. |

## Which part of Lucky is most similar to Babel?

All three steps are similar:

1. **Read:** the lexer and the parser turn the text into an AST.
2. **Transform:** the optimizer, `ConstantFolder`, changes the AST.
3. **Generate:** the transpilers write the final code. They all follow the `Transpiler` contract.

## What is the role of the build tool?

The build tool puts everything together and updates all the compiled and generated code. I only need one command: `npm run build`.

## What would I improve?

I would like to support more types of variables, arrays, and other features. I would also like to find an efficient way to optimize them, beyond a single variable.
