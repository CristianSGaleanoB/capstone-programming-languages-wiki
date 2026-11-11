# 1. Diseño del lenguaje Lucky

## Propósito de esta entrega

En este Capstone voy a defender **Lucky**, el cual va a ser un mini lenguaje tipado para trabajar con valores enteros y estructuras de control sencillas. Para desarrollar Lucky escogí Java porque con este lenguaje puedo construir el intérprete y avanzar con los demás puntos del Capstone.

Este lenguaje está inspirado en mi viejito, un perro llamado Lucky. Para la salida escogí `bark`, inspirado en su ladrido. Para el ciclo escogí `wap`, inspirado en cómo mueve la cola; lo usaré para repetir instrucciones mientras se cumpla una condición.

Quiero que Lucky tome una estructura familiar de los lenguajes con llaves, pero que utilice palabras clave propias para expresar su intención de manera directa:

- `num` declara un valor entero.
- `bark` muestra un valor en consola.
- `wap` repite un bloque mientras una condición sea verdadera.

Con estas decisiones busco que el lenguaje sea fácil de leer, pero que se distinga de Java, C o Python sin introducir reglas difíciles de interpretar.

## Decisiones de diseño actuales

Para Lucky voy a trabajar inicialmente con las siguientes capacidades:

| Capacidad | Forma en Lucky |
| --- | --- |
| Variables enteras | `num lives = 4;` |
| Asignaciones | `lives = lives - 1;` |
| Operaciones aritméticas | `+`, `-`, `*` |
| Comparaciones | `>`, `<`, `==` |
| Bloques | `{ ... }` |
| Condicional | `if (condition) { ... }` |
| Ciclo | `wap (condition) { ... }` |
| Salida | `bark value;` |

## Sintaxis que estoy proponiendo

### Declaraciones y asignaciones

Todas las variables de la primera versión serán de tipo `num`. Este tipo representará números enteros con signo.

```lucky
num lives = 4;
num bonus = 2;
num total = lives * bonus;

total = total - 1;
```

La regla propuesta es declarar una variable antes de usarla. La asignación posterior no vuelve a escribir `num`.

### Expresiones y condiciones

Las expresiones aritméticas usarán valores enteros o variables previamente declaradas. Las condiciones compararán dos expresiones simples.

```lucky
total = lives + bonus;

if (total == 6) {
    bark total;
}
```

### Bloques y ciclo

Los bloques se delimitarán con llaves. `wap` volverá a evaluar su condición antes de iniciar cada iteración.

```lucky
wap (total > 0) {
    bark total;
    total = total - 1;
}
```

## Programa que usaré como referencia

Este programa reúne tres variables, una operación aritmética, una comparación, un ciclo y una salida en consola. Lo usaré como referencia para implementar y probar el intérprete durante la Semana 3.

```lucky
num lives = 4;
num bonus = 2;
num total = lives * bonus;

if (total > 0) {
    wap (total > 0) {
        bark total;
        total = total - 1;
    }
}
```

## Límites definidos para esta versión

Para mantener el lenguaje pequeño y poder explicar cada etapa del Capstone, por ahora no incluiré decimales, cadenas de texto, funciones, arreglos, `else`, división ni expresiones anidadas con paréntesis. Cada sentencia terminará con `;` y los bloques usarán `{` y `}`.

Estas restricciones no son errores: delimitan el alcance inicial del prototipo. Si más adelante agrego una capacidad, documentaré el cambio correspondiente en el intérprete y el transpiler.

## Propuesta de representación interna

El intérprete no ejecutará el texto directamente. Primero planeo representarlo mediante objetos que describan cada instrucción. La siguiente estructura muestra el pseudo-AST que usaré como base:

```text
Program(
    statements = [
        Declare(name = "lives", value = Number(4)),
        Declare(name = "bonus", value = Number(2)),
        Declare(
            name = "total",
            value = Multiply(Variable("lives"), Variable("bonus"))
        ),
        If(
            condition = GreaterThan(Variable("total"), Number(0)),
            body = [
                Wap(
                    condition = GreaterThan(Variable("total"), Number(0)),
                    body = [
                        Bark(Variable("total")),
                        Assign(
                            name = "total",
                            value = Subtract(Variable("total"), Number(1))
                        )
                    ]
                )
            ]
        )
    ]
)
```

En Java, planeo convertir cada elemento de esta representación en una clase o `record`. El intérprete recorrerá la lista de sentencias y mantendrá un entorno con los valores de las variables. El mismo pseudo-AST también servirá como punto de partida para el transpiler y la representación WebAssembly de las semanas posteriores.

## Próximo paso

En la Semana 3 implementaré el intérprete de Lucky en Java. Cuando esté listo, ejecutaré el programa de referencia y agregaré una traza real de los cambios de las variables en cada paso.

Continúo con el [diseño del intérprete](../02-interprete/diseno).
