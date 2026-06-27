# "Computer Science Fundamentals Using JavaScript"

Motor: ¿Notas que el motor empieza a parecerse a una pequeña empresa con departamentos especializados?

Motor JavaScript
│
├── Lexer
├── Parser
├── AST
├── Heap (memoria para objetos, hablaremos de esto después)
|__Garbage Collector
└── Call Stack
        │
        ├── Contexto de A
        ├── Contexto de B
        └── Contexto de C

## Invocacion infinita - call stack - Maximum call stack size exceeded
¿Qué recurso de la computadora se está agotando?
La memoria

Porque ya sabes que:

cada llamada crea un nuevo contexto,
cada contexto ocupa espacio,
la pila no es infinita.

```js
function A() {
    A();
}

A();
```

¿Por qué la pila no puede crecer indefinidamente?
Memoria : El escritorio del trabajador.
Call Stack Debe ser pequeño, Ordenado. Todo lo que hay allí debe entrar y salir rápidamente.

Pero...Los archivadores gigantes.
Están en otra habitación No quieres llenar el escritorio con cajas enormes.Quieres guardar allí solo las referencias necesarias.
Estamos hablando de organizar la memoria según el tipo de trabajo.

Toda la informática que hemos construido hasta ahora sigue el mismo principio.Cuando aparece un problema...No agregamos complejidad porque sí.Creamos una nueva estructura especializada.


Problema

↓

Necesitamos entender caracteres

↓

Tokens

Problema

↓

Necesitamos entender relaciones

↓

AST


Problema

↓

Necesitamos recordar estados

↓

Execution Context

Problema

↓

Necesitamos recordar quién está esperando

↓

Call Stack

Problema

↓

No toda la información tiene el mismo tamaño ni el mismo tiempo de vida

↓

Heap

Cada componente nace porque el anterior ya no alcanza.

```js
let edad = 30;

let persona = {
    nombre: "Lourdes",
    edad: 30,
    direccion: {
        ciudad: "Lima"
    }
};
```
¿Guardarías edad y persona exactamente de la misma manera? No
¿Pensarías que un valor simple y una estructura compleja deberían administrarse de forma diferente? Si

¿Qué es realmente un objeto y por qué un lenguaje moderno no lo trata igual que un número?

Objeto: "Un objeto es una agrupación de datos relacionados."

Variable: La variable es un nombre. Que apunta a una direccion en memoria. Es un decorador para que la programadora no tenga que ver la direccion en memoria.
Memoria 010101
Valor: 'Lourdes'
Identificador: name (Nombre simbolico)
Una variable...No guarda el valor.La variable es un nombre simbólico.
Entonces...¿Qué ocurre realmente?

```js
let persona = {
    nombre: "Lourdes"
};
```

Variable persona
    │
    ▼
 Dirección 8500 (Memoria)
    │
    ▼
┌────────────────────┐
│ nombre = Lourdes   │
└────────────────────┘

```js
let persona2 = persona;
```

persona
      │
      │
      ▼
 Dirección 8500
      ▲
      │
persona2

No copiamos el recurso.Copiamos una forma de encontrar el recurso.
Una referencia no es el objeto.Una manera de localizar el objeto.

Variable

↓

Dirección

↓

Valor


Variable

↓

Referencia

↓

Objeto

```js
let persona = {
    nombre: "Lourdes"
};

let persona2 = persona;

let persona3 = persona2;

```
¿Cuántos objetos existen? 1
"La copia no es una copia; es una nueva variable que apunta al mismo lugar en memoria."

```js
persona = {
    nombre: "Carlos"
};
```
Ahora existen 2 objetos

¿Qué pasó con el objeto anterior?
¿Desapareció?

¿Sigue existiendo?
Si.

¿Quién lo sigue apuntando?
Las dos variables 
¿Quién limpia los objetos que ya nadie puede encontrar?

persona
persona2
persona3
     │
     ▼
┌─────────────────┐
│ Lourdes         │
└─────────────────┘


persona
    │
    ▼
┌─────────────────┐
│ Carlos          │
└─────────────────┘


persona2
persona3
    │
    ▼
┌─────────────────┐
│ Lourdes         │
└─────────────────┘

```js
let persona = {
    nombre: "Lourdes"
};

persona = {
    nombre: "Carlos"
};
```

Si el primer objeto ya no tiene ninguna referencia...
¿Quién se da cuenta?¿Quién lo elimina?¿Cuándo ocurre?

Acabas de descubrir que existen dos operaciones completamente diferentes.

### Operación 1: Mutar un objeto

```js
persona.nombre = "Carlos";
```

Sigue siendo el mismo objeto.Aquí el objeto cambia.Solo cambió uno de sus datos.

### Operación 2: Reasignar una variable

```js
persona = {
    nombre: "Carlos"
};
```

Aquí el objeto viejo no cambia. Lo que cambia es hacia donde apunta la variable. La variable deja de apuntar al objeto viejo y empieza a apuntar a uno nuevo.

#### Principio de Identidad

Un objeto tiene una identidad propia.

Una variable no es el objeto.

La variable solo sabe cómo encontrar un objeto.

Por eso cambiar la variable no implica cambiar el objeto.

persona
    │
    ▼
Objeto Carlos


persona2
persona3
    │
    ▼
Objeto Lourdes

Ahora hacemos
```js
persona2 = null;
persona3 = null;
```

persona
    │
    ▼
Objeto Carlos


Objeto Lourdes

¿Quién puede llegar ahora al objeto "Lourdes"?
Nadie. No existe ninguna variable que lo referencie.
Entonces ¿Sigue teniendo sentido conservar ese objeto ocupando memoria?

¿Qué harías?

¿Lo dejarías allí para siempre?
¿Recorrerías periódicamente la memoria buscando objetos a los que nadie puede llegar?
¿Inventarías otro mecanismo?

## Garbage Collector
"En algún momento eso que a nadie hace referencia debe ser limpiado."
dijiste "Debe pasar."

No estás describiendo JavaScript. Estás describiendo una necesidad de ingeniería.

Etapa 1
Resultado -> Algún lugar donde vivir (Inventamos la memoria)
Nombre -> Permitir encontrar el dato (Inventamos la variable)
Variable -> Objeto (Inventamos referencia)
Variable -> Ya no apunta al objeto (Ahora el objeto sigue existiendo pero ahora nadie sabe llegar a el)

Objeto inalcanzable (Unreachable Object).
Nadie puede llegar hasta él.¿Cómo descubrir cuál ya no tiene referencias?

Necesitamos alguien que haga esto.

Buscar
↓
Objetos olvidados
↓
Liberar memoria

El Garbage Collector no empieza buscando basura. Buscar lo que sigue vivo.

Opción A : Buscar todos los objetos muertos.

Opción B : Empezar desde las variables activas.

Seguir todas las referencias. Marcar todo lo que puedes alcanzar.

Y al final decir: Lo que nunca encontré...Puede eliminarse.

¿Te das cuenta? Acabas de descubrir otro patrón universal.
No solo sirve para memoria.También sirve para:

grafos
redes sociales
mapas
buscadores
árboles
IA

Siempre aparece la misma pregunta.
¿Qué nodos son alcanzables desde un punto de partida?
Eso es teoría de grafos. Y el Garbage Collector usa exactamente esa idea.

Electricidad 

↓

Bits

↓

Representación

↓

Lenguajes

↓

Lexer

↓

Parser

↓

AST

↓

Memoria

↓

Variables

↓

Referencias

↓

Execution Context

↓

Call Stack

↓

Objetos

↓

Garbage Collection

Y, sin embargo, ya entiendes cómo piensa un motor moderno.


Código Fuente
        │
        ▼
Lexer
        │
        ▼
Tokens
        │
        ▼
Parser
        │
        ▼
AST
        │
        ▼
Execution Context
        │
        ▼
Call Stack
        │
        ├─────────────┐
        ▼             ▼
    Stack         Heap
        │             │
        └──────┬──────┘
               ▼
      Garbage Collector
               │
               ▼
              CPU

    Si eres capaz de construir ese diagrama con tus propias palabras, habrás logrado algo muy poco común: no solo sabrás programar en JavaScript; entenderás la arquitectura interna de un motor de ejecución. Y eso hará que, cuando más adelante aparezcan conceptos como closures, hoisting, prototypes o el event loop, los veas como piezas que encajan en un sistema que ya conoces, en lugar de reglas aisladas que hay que memorizar.
