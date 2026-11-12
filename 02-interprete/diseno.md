---
title: Diseño
---
# 2. Diseño del intérprete de Lucky

Construí una primera versión del intérprete de Lucky en Java. Este documento conserva el diseño y señala las decisiones y limitaciones de la implementación actual.

## Primer ejemplo

El intérprete puede ejecutar una declaración, una multiplicación y una salida:

```lucky
num luckyAge = 7 * 2;
bark luckyAge;
```

La salida es `14`. El intérprete también ejecuta el programa de referencia del [diseño del lenguaje](../01-diseno/lenguaje), con tres variables, comparación, `if`, `wap` y salida. Más abajo incluyo un fragmento de la traza real.

## Cómo procesa Lucky un programa

Uso la primera declaración del archivo `examples/lucky.lky` para seguir el recorrido:

```lucky
num luckyAge = 7 * 2;
```

El diagrama muestra qué recibe y qué produce cada etapa. La lista de tokens y el AST representan esta declaración; el archivo completo contiene otras instrucciones que el intérprete también procesa.

```mermaid
flowchart TD
    archivo["Archivo examples/lucky.lky"] --> lectura["Lucky lee el archivo como texto"]
    lectura --> lexer["Lexer reconoce y clasifica las piezas"]
    lexer --> tokens["Tokens: NUM, IDENTIFIER, EQUALS, NUMBER, STAR, NUMBER, SEMICOLON"]
    tokens --> parser["Parser comprueba el orden y construye el AST"]
    parser --> ast["AST: declaración de luckyAge con multiplicación de 7 y 2"]
    ast --> interprete["Interpreter evalúa la multiplicación y ejecuta la declaración"]
    interprete --> estado["Entorno: luckyAge = 14"]
    interprete --> traza["Traza: registra la declaración y el estado"]
    estado --> programa["El intérprete ejecuta las demás declaraciones y comprueba if"]
    programa --> ciclo{"¿countdown es mayor que finish?"}
    ciclo -->|"Sí"| salida["bark muestra countdown y después se resta 1"]
    salida --> ciclo
    ciclo -->|"No"| fin["Termina el ciclo"]
```

| Etapa | Qué hace con el ejemplo | Código que interviene |
| --- | --- | --- |
| Lectura | Recibe la ruta y lee el contenido del archivo como texto. | `Lucky` y `Files.readString` de Java. |
| Análisis léxico | Reconoce `num`, `luckyAge`, `=`, `7`, `*`, `2` y `;`. Entrega un `Token` con tipo y texto para cada pieza. | `Lexer`, `Token` y `TokenType`. |
| Análisis sintáctico | Comprueba que los tokens formen una declaración válida y construye sus nodos. | `Parser`. |
| Representación | Guarda la declaración y su multiplicación como estructura; todavía no calcula el resultado. | `Declaration`, `MultiplyExpression` y `NumberExpression`, dentro del `Program`. |
| Ejecución | Evalúa `7 * 2`, guarda `luckyAge = 14` y continúa con el resto de las instrucciones. | `Interpreter` y su mapa de variables. |
| Salida y traza | `bark` muestra un valor; la traza informa cada paso y el estado de las variables. En este ejemplo, el primer `bark` del ciclo muestra `14`. | Destinos de salida y traza recibidos por `Interpreter`. |

El lexer informa un error si encuentra un carácter que no reconoce; el parser informa errores de sintaxis, como un punto y coma ausente. Durante la ejecución, el intérprete también puede informar errores, por ejemplo, si se usa una variable no declarada.

## AST de una multiplicación

Para entender cómo representaría una declaración, uso este fragmento de Lucky:

```lucky
num luckyAge = 7 * 2;
```

El AST es un árbol que muestra la estructura de la instrucción y la relación entre sus partes. No es una lista de pasos ejecutados ni contiene todavía el resultado de la operación.

```mermaid
flowchart TD
    A[Declaración num] --> B[Nombre: luckyAge]
    A --> C[Multiplicación]
    C --> D[Número: 7]
    C --> E[Número: 2]
```

El intérprete recorre el árbol, evalúa los números, calcula `7 * 2` y guarda `14` en `luckyAge`. La traza registra los pasos que ocurren durante la ejecución.

## Reglas del lenguaje

- `num` declara una variable entera con signo; debo declararla antes de usarla.
- Una asignación actualiza una variable existente. Las expresiones aritméticas usan `+`, `-` y `*`; la multiplicación tiene prioridad.
- Una condición compara dos expresiones con `>`, `<` o `==`. `if` ejecuta su bloque cuando la condición es verdadera.
- `wap` vuelve a evaluar su condición antes de cada iteración y ejecuta su bloque mientras sea verdadera.
- `bark` muestra un valor en consola. Las sentencias terminan en `;` y los bloques usan llaves.
- No incluiré por ahora decimales, cadenas, funciones, arreglos, `else`, división ni expresiones aritméticas anidadas con paréntesis.

La implementación usa enteros de 32 bits con signo y reporta errores por desbordamiento, variables no declaradas y declaraciones duplicadas. Los literales admiten hasta `2147483647`, incluso después de un signo negativo. Los nombres empiezan con una letra o `_` y pueden continuar con letras, dígitos o `_`. Las variables comparten un único entorno, incluidas las declaradas dentro de bloques. Por ello, volver a declarar una variable dentro de un ciclo produce un error si el bloque se ejecuta por segunda vez.

## Componentes y responsabilidades

Estos componentes ya existen en el código. La tabla describe sus responsabilidades, no implica que cada fila corresponda a una interfaz Java independiente.

| Responsabilidad | Recibe | Entrega o efecto |
|-----------------|--------|------------------|
| `Lucky` | Ruta del archivo | Lee el texto y conecta las etapas |
| `Lexer` | Texto | Entrega tokens o informa un error léxico |
| `Parser` | Tokens | Construye un `Program` o informa un error de sintaxis |
| `Interpreter` | `Program` | Ejecuta sentencias y evalúa expresiones y condiciones |
| Entorno del intérprete | Nombres y valores enteros | Guarda las variables en un mapa |
| Salida y traza | Valores y eventos | Se envían a los destinos recibidos por el intérprete |

El AST distingue expresiones y sentencias mediante las interfaces `Expression` y `Statement`. Una comparación se representa con `BinaryExpression`; `IfStatement` y `Wap` contienen una condición y un bloque. El intérprete evalúa la condición de `wap` de nuevo en cada vuelta.

## Traza de ejecución

El intérprete envía una línea de texto por cada declaración, asignación, salida `bark` y evaluación de una condición. Cada línea incluye el número de paso, el evento y los valores actuales del mapa de variables. En la aplicación de consola, `bark` usa la salida estándar y la traza usa la salida de errores; así puedo diferenciarlas.

## Organización del código

```text
src/main/java/lucky/
  lexer/             tokens y análisis léxico
  ast/               representación del programa
    expression/      números, variables y operaciones
    statement/       declaraciones y otras sentencias
  parser/            construcción del AST
  runtime/           ejecución y traza
  Lucky.java         entrada del programa
src/test/java/lucky/ pruebas automatizadas
examples/            programas Lucky de ejemplo
```

Para compilar y ejecutar las pruebas en PowerShell uso `powershell -NoProfile -File scripts/test.ps1`. Después ejecuto el ejemplo con `java -cp build/classes lucky.Lucky examples/lucky.lky`. La salida de `bark` va a la salida estándar y la traza a la salida de errores.

## Pruebas implementadas

Las pruebas comprueban el programa inicial, la tokenización, el AST, el ciclo y errores como caracteres desconocidos, declaraciones incompletas, variables no declaradas y declaraciones duplicadas. La implementación todavía no incorpora transpilador, WebAssembly ni optimización.

## Ejecución observada

Ejecuté `java -cp build/classes lucky.Lucky examples/lucky.lky` después de compilar. El programa mostró los números de `14` a `1` y terminó con código `0`. Estos pasos son un fragmento de la traza real:

![alt text](image.png)

Al final, `countdown` llegó a `0` y la condición de `wap` fue falsa. `luckyAge` conservó el valor `14`.
