# 1. Diseño del lenguaje Lucky

## Propósito de esta entrega

En este Capstone voy a defender **Lucky**, un mini lenguaje que trabaja con valores enteros y estructuras de control sencillas. Escogí Java para construir el intérprete y avanzar con los demás puntos del Capstone.

Este lenguaje está inspirado en mi viejito, un perro llamado Lucky. Para la salida escogí `bark`, inspirado en su ladrido. Para el ciclo escogí `wap`, inspirado en cómo mueve la cola; lo usaré para repetir instrucciones mientras se cumpla una condición.

Quiero que Lucky tome una estructura familiar de los lenguajes con llaves, pero que utilice palabras clave propias para expresar su intención de manera directa:

- `num` declara un valor entero.
- `bark` muestra un valor en consola.
- `wap` repite un bloque mientras una condición sea verdadera.

Con estas decisiones busco que el lenguaje sea fácil de leer, pero que se distinga de Java, C o Python sin introducir reglas difíciles de interpretar.

## Decisiones de diseño actuales

La primera versión del intérprete admite las siguientes capacidades:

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

## Sintaxis implementada

### Declaraciones y asignaciones

Todas las variables de esta versión son de tipo `num` y representan números enteros con signo.

```lucky
num lives = 4;
num bonus = 2;
num total = lives * bonus;

total = total - 1;
```

Debo declarar una variable antes de usarla. La asignación posterior no vuelve a escribir `num`.

### Expresiones y condiciones

Las expresiones aritméticas usan valores enteros o variables previamente declaradas. La multiplicación tiene prioridad sobre la suma y la resta. Las condiciones comparan dos expresiones aritméticas y requieren paréntesis.

```lucky
total = lives + bonus;

if (total == 6) {
    bark total;
}
```

### Bloques y ciclo

Los bloques se delimitan con llaves. `wap` vuelve a evaluar su condición antes de iniciar cada iteración.

```lucky
wap (total > 0) {
    bark total;
    total = total - 1;
}
```

## Programa de referencia

Este programa reúne tres variables, una operación aritmética, una comparación, un ciclo y una salida en consola. `luckyAge` representa los 14 años de Lucky mediante `7 * 2`; uso una variable separada para la cuenta regresiva y así conservo su edad.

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

## Límites definidos para esta versión

Esta versión no incluye decimales, cadenas de texto, funciones, arreglos, `else`, división ni paréntesis para agrupar expresiones aritméticas. Las sentencias simples terminan con `;` y los bloques usan `{` y `}`. Un ciclo cuya condición nunca sea falsa no terminará por sí solo.

Estas restricciones no son errores: delimitan el alcance inicial del prototipo. Si más adelante agrego una capacidad, documentaré el cambio correspondiente en el intérprete y el transpiler.

## Representación interna

El intérprete no ejecuta el texto directamente. El parser lo representa mediante objetos que describen cada instrucción. La siguiente estructura muestra un pseudo-AST del programa de referencia:

```text
Program(
    statements = [
        Declare(name = "luckyAge", value = Multiply(Number(7), Number(2))),
        Declare(name = "countdown", value = Variable("luckyAge")),
        Declare(name = "finish", value = Number(0)),
        If(
            condition = GreaterThan(Variable("countdown"), Variable("finish")),
            body = [
                Wap(
                    condition = GreaterThan(Variable("countdown"), Variable("finish")),
                    body = [
                        Bark(Variable("countdown")),
                        Assign(
                            name = "countdown",
                            value = Subtract(Variable("countdown"), Number(1))
                        )
                    ]
                )
            ]
        )
    ]
)
```

En Java representé los elementos del AST con clases y `record`. El intérprete recorre las sentencias y mantiene un entorno con los valores de las variables. El AST podrá servir como punto de partida para estudiar la transpilación y WebAssembly en las siguientes semanas.

## Próximo paso

La primera versión del intérprete en Java ejecuta este programa y produce una traza. Documento la ejecución y sus límites en la siguiente página.

Continúo con el [diseño del intérprete](../02-interprete/diseno).
