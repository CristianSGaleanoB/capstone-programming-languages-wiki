---
title: Diseño
---
# 2. Diseño del intérprete de Lucky

Quiero construir el intérprete de Lucky en Java por etapas. Este documento describe una propuesta de trabajo; las interfaces, carpetas y reglas pendientes pueden cambiar antes de implementarlas.

## Qué quiero ejecutar

Empezaré con una declaración, una multiplicación y una salida:

```lucky
num luckyAge = 2 * 7;
bark luckyAge;
```

El resultado esperado es `14`. Después ampliaré el intérprete para ejecutar el programa de referencia del [diseño del lenguaje](../01-diseno/lenguaje), con tres variables, comparación, `if`, `wap` y salida. La entrega también necesita una traza real de los cambios de variables.

## Flujo propuesto

```mermaid
flowchart LR
    A[Archivo Lucky] --> B[Lectura como texto]
    B --> C[Lexer: texto a tokens]
    C --> D[Parser: tokens a AST]
    D --> E[Intérprete: ejecuta el AST]
    E --> F[Salida de bark]
    E --> G[Traza de ejecución]
    E --> H[Estado de variables]
```

Un token identifica una pieza del texto, como `num`, un nombre o `*`. El parser comprueba su orden y construye el AST: objetos que representan declaraciones, operaciones, comparaciones y bloques. El intérprete recorre esos objetos y mantiene el estado de las variables.

## AST de una multiplicación

Para entender cómo representaría una declaración, uso este fragmento de Lucky:

```lucky
num luckyAge = 2 * 7;
```

El AST es un árbol que muestra la estructura de la instrucción y la relación entre sus partes. No es una lista de pasos ejecutados ni contiene todavía el resultado de la operación.

```mermaid
flowchart TD
    A[Declaración num] --> B[Nombre: luckyAge]
    A --> C[Multiplicación]
    C --> D[Número: 2]
    C --> E[Número: 7]
```

Cuando construya el intérprete, este recorrerá el árbol: evaluará los números, calculará `2 * 7` y guardará el resultado `14` en `luckyAge`. Es el comportamiento esperado del diseño, no una ejecución observada. La traza registrará los pasos que realmente ocurran durante la ejecución.

## Reglas del lenguaje

- `num` declara una variable entera con signo; debo declararla antes de usarla.
- Una asignación actualiza una variable existente. Las expresiones aritméticas previstas usan `+`, `-` y `*`.
- Una condición compara dos expresiones con `>`, `<` o `==`. `if` ejecuta su bloque cuando la condición es verdadera.
- `wap` vuelve a evaluar su condición antes de cada iteración y ejecuta su bloque mientras sea verdadera.
- `bark` muestra un valor en consola. Las sentencias terminan en `;` y los bloques usan llaves.
- No incluiré por ahora decimales, cadenas, funciones, arreglos, `else`, división ni expresiones aritméticas anidadas con paréntesis.

Antes de implementar debo precisar el rango de los enteros, qué ocurre si una operación lo supera, las reglas de nombres y los errores de declaración. Tampoco he decidido todavía el alcance de una variable declarada dentro de un bloque.

## Interfaces propuestas

Estas son responsabilidades y datos de entrada y salida, no código ya implementado. Decidiré durante la construcción si cada responsabilidad necesita una interfaz Java o si una clase sencilla es suficiente.

| Responsabilidad | Recibe | Entrega o efecto |
|-----------------|--------|------------------|
| Lector | Ruta del archivo | Texto del programa o error de lectura |
| Lexer | Texto | Tokens o error léxico |
| Parser | Tokens | Programa representado como AST o error de sintaxis |
| Intérprete | AST | Ejecuta sentencias y evalúa expresiones y condiciones |
| Entorno | Nombres y valores enteros | Guarda y consulta el estado de las variables |
| Salida | Valor de `bark` | Escribe el valor en el destino elegido |
| Traza | Evento y estado de variables | Registra un paso de ejecución |

En el AST propongo distinguir expresiones de sentencias. Una comparación reúne dos expresiones y un operador; `if` y `wap` contienen una condición y un bloque de sentencias. El intérprete evalúa la condición de `wap` de nuevo en cada vuelta, no solo al entrar al ciclo.

## Traza propuesta

La traza debe mostrar los cambios reales del entorno. Para cada declaración o asignación, el intérprete puede emitir un evento con el paso, la operación y una copia del estado después del cambio. Para entender el ciclo también puede registrar el resultado de sus condiciones; la salida de `bark` se puede identificar como un evento separado.

Para el ejemplo inicial, una traza esperada, que todavía no es una ejecución real, sería:

```text
Paso 1: declarar luckyAge = 14  Estado: {luckyAge: 14}
Paso 2: bark luckyAge            Salida: 14
```

Separar la traza de la salida permite revisar los pasos sin confundirlos con los valores que imprime el programa. Definiré el formato final cuando construya esa parte.

## Organización propuesta

```text
src/
  main/java/        código del intérprete
  test/java/        pruebas automatizadas
examples/           programas Lucky de prueba
```

Dentro del código podré separar lectura, análisis, AST y ejecución en paquetes cuando lo necesite. El comando de ejecución y la herramienta de pruebas se decidirán antes de implementarlos; no están disponibles todavía.

## Pruebas previstas

Comenzaré con una prueba que compruebe el resultado del programa inicial y casos de error como un carácter desconocido, una declaración incompleta y una variable no declarada. Al agregar comparación y `wap`, probaré condiciones verdaderas y falsas, y un ciclo que termine. Para la traza comprobaré los cambios de estado y su orden. Registraré solo resultados observados al ejecutar las pruebas.

## Punto pendiente de la guía

La guía menciona un puente a un intérprete como Python o JavaScript para las asignaciones. Mi propuesta es evaluarlas en Java, pero necesito confirmar con la profesora si exige ese puente. No asumiré que la duda está resuelta.
