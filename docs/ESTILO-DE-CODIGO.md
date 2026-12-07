# Estilo de código

Las reglas para escribir código en cualquier repositorio de Pardalis. Cada repositorio puede agregar las suyas en su
`AGENTS.md` (por ejemplo, su arquitectura), pero no contradecir estas.

> **La regla que manda sobre todas las demás:**
> el código se escribe para que **una persona lo entienda sin ayuda de IA**.
> **Entendible >>> rendimiento.** Entendible >>> corto. Entendible >>> ingenioso.

Pardalis lo mantienen personas que llegan sin contexto y, muchas veces, sin herramientas de IA. Por eso la
legibilidad no es un gusto: es lo que permite que el proyecto siga vivo.

## Legibilidad antes que todo

- **No optimices sin medir.** Si un cambio hace el código más difícil de leer para ganar velocidad, solo se acepta
  con una medición que muestre el problema, y con un comentario que explique por qué quedó así.
- **Nada ingenioso.** Si una línea te hace sentir listo, reescríbela en tres líneas simples.
- **Lo explícito gana.** Un `for` con una variable bien nombrada gana a una cadena de `map().filter().reduce()`.
- **Menos piezas.** No agregues una abstracción (clase base, genérico, fábrica) hasta que haya **dos** usos reales.
- **Sin magia.** Prohibido `Proxy`, decoradores, modificar prototipos, `eval`, y propiedades armadas con texto
  para llamar funciones (`objeto['hacer' + nombre]()`).
- **Composición, no herencia.** `extends` solo cuando una librería lo exige (por ejemplo, una clase de Three.js).

## Idioma y nombres

- **Todo en español:** identificadores, comentarios, mensajes de error, nombres de pruebas y la API pública.
  En inglés solo queda lo que viene de afuera (APIs de Three.js y del navegador, campos del formato de Tiled).
- **Solo ASCII en identificadores:** `tamanoDeLetra`, no `tamañoDeLetra`. Los acentos sí van en comentarios y textos.
- **Nombres completos que digan qué guardan.** Nada de una o dos letras, salvo `i` en un `for` corto y `x`, `y`, `z`
  de coordenadas. Sin abreviaturas: `personaje`, no `pers`; `cinematica`, no `cine`.

| Qué | Cómo | Ejemplos |
| --- | --- | --- |
| Booleanos | Pregunta o afirmación | `esCaminable`, `yaSeVio`, `hayVozGrabada` |
| Funciones | Verbo + objeto | `cargarNivel`, `ajustarAlPiso`, `leerPartida` |
| Funciones que avisan (callbacks) | `al` + evento | `alTerminar`, `alCargar`, `alElegir` |
| Constantes | `MAYUSCULAS_CON_GUION_BAJO` | `FPS_POR_DEFECTO`, `TOLERANCIA_DE_LLEGADA` |
| Unidades | En el nombre | `esperaEnSegundos`, `distanciaEnMetros`, `anchoEnPixeles` |
| Tipos e interfaces | `PascalCase`, sustantivo | `Nivel`, `PasoDeCamara`, `Partida` |
| Interfaces | El papel que cumplen, sin prefijos | `Escenario`, `Audio` (no `IEscenario`) |
| Implementaciones | Interfaz + tecnología | `EscenarioDeThree`, `AudioDelNavegador`, `EscenarioDeMemoria` |
| Archivos | `minusculas-con-guiones.ts` | `cargar-nivel.ts`, `paso-de-camara.ts` |

```ts
// ✗
const c = this.d.nivel.cont;
const it = this.items.find((i) => dentro(p, i.e.h));

// ✓
const contenido = this.datos.nivel.contenido;
const tocado = this.interactuables.find((interactuable) => puntoDentroDeForma(punto, interactuable.zonaDeToque));
```

## Archivos

- **Una responsabilidad por archivo.** Si para describirlo necesitas un «y además», son dos archivos.
- **Cada archivo empieza con un comentario** que dice qué hace y, si no es obvio, cómo se usa.
  Es lo primero que lee quien llega.
- **Archivos de hasta ~250 líneas.** Uno más largo casi siempre esconde dos ideas.
- **Sin archivos «cajón»:** nada de `utils.ts`, `helpers.ts` ni `comun.ts`. Cada función vive en un archivo
  con el nombre de lo que hace (`geometria.ts`, `texto-con-variables.ts`).
- **Sin archivos `index.ts` que solo reexportan** dentro de `src/`. Se importa del archivo real, para que
  «ir a la definición» lleve al código. La única excepción es la entrada pública del paquete.

## Funciones y control de flujo

- **Funciones cortas con nombre** (hasta ~40 líneas) antes que una función larga con comentarios de sección.
- **Hasta 3 parámetros.** Si hacen falta más, recibe un objeto con campos con nombre.
- **Sin parámetros booleanos sueltos:** `mostrar(globo, true)` no dice nada; usa `mostrar(globo, { conAnimacion: true })`.
- **Retornos tempranos** para descartar casos, en vez de `if` anidados. Máximo 3 niveles de sangría.
- **Un `if` claro antes que un ternario anidado.** Un ternario simple está bien; dos anidados, no.
- **`switch (paso.tipo)`** sobre uniones con campo `tipo`, con un caso por variante.
- **Una función hace una cosa o la coordina, no las dos.**
- **Pasos con nombre en los cálculos:**

```ts
// ✗
if (a.y > p.y !== b.y > p.y && p.x < ((b.x - a.x) * (p.y - a.y)) / (b.y - a.y) + a.x) dentro = !dentro;

// ✓
const elBordeCruzaLaAlturaDelPunto = a.y > punto.y !== b.y > punto.y;
if (!elBordeCruzaLaAlturaDelPunto) continue;
const xDelCruce = a.x + ((punto.y - a.y) * (b.x - a.x)) / (b.y - a.y);
if (punto.x < xDelCruce) dentro = !dentro;
```

#### Trucos prohibidos

| No | Sí |
| --- | --- |
| `[a, b] = [x, y]` para asignar varias cosas | Una asignación por línea |
| `+(valor)`, `!!valor`, `~~numero` | `Number(valor)`, `Boolean(valor)`, `Math.trunc(numero)` |
| `reduce` para armar un texto o un objeto | Un `for` con una variable acumuladora |
| `condicion && hacerAlgo()` como si fuera un `if` | Un `if` |
| `a ??= b`, `a ||= b` encadenados | Un `if` |
| Encadenar más de 3 llamadas en una línea | Variables intermedias con nombre |
| Números mágicos (`0.92`, `140`, `9e5`) | Constantes con nombre y unidad |
| Operaciones de bits sin explicar | Una constante con nombre y un comentario |
| Expresiones regulares sin explicar | Una constante con nombre y un comentario con un ejemplo de lo que acepta |

Si un algoritmo es inevitablemente difícil (por ejemplo, un generador de números al azar), aíslalo en **una**
función con nombre claro y di en un comentario qué es y que no hace falta entenderlo para usarlo.

## TypeScript: siempre tipado

El proyecto usa TypeScript en modo estricto. Los tipos son documentación que la computadora revisa.

- **Prohibido `any`**, `as any`, `as unknown as`, `@ts-ignore` y `@ts-expect-error`.
- **Lo que viene de afuera es `unknown`** (JSON, respuestas de red, datos del host) hasta que una función lo revise
  y lo convierta en un tipo del proyecto.
- **Tipo de retorno escrito en toda función exportada** y en todo método de un puerto. Dentro de un archivo,
  TypeScript puede deducir los tipos de las variables locales.
- **Uniones con campo `tipo`** en vez de adivinar la forma de un objeto por sus campos:

```ts
type Paso =
  | { tipo: 'linea'; hablante: string; texto: string }
  | { tipo: 'espera'; esperaEnSegundos: number }
  | { tipo: 'camara'; plano: string; duracionEnSegundos: number };
```

- **Texto literal en vez de `enum`:** `type Idioma = 'es' | 'en'`.
- **`interface` para objetos y puertos; `type` para uniones.**
- **`readonly`** en los datos que no deben cambiar después de crearse (un nivel ya validado, una partida leída).
- **`as` solo después de comprobar**, y con un comentario que diga qué lo garantiza.
  **`!` (no nulo) igual:** `puntos[destino]! // la validación garantiza que existe`.
- **Tipos fáciles de leer.** Evita tipos condicionales, tipos calculados y genéricos anidados. Si un tipo necesita
  más de un momento para entenderse, escribe los casos a mano aunque quede más largo. Un genérico (`<T>`) solo
  cuando de verdad hay varios tipos que lo usan.
- **`import type`** cuando algo solo se usa como tipo.
- **JSDoc en todo lo exportado** y en los campos no evidentes: unidades, valor por defecto, qué significa `undefined`.

```ts
/** Un plano de cámara para cinemáticas. Las distancias están en metros del escenario. */
export interface Plano {
  /** Id de un personaje, objeto o punto del mapa al que apunta la cámara. */
  readonly mira: string;
  readonly distanciaEnMetros: number;
  readonly alturaEnMetros: number;
  /** Giro alrededor de lo que mira, en grados. 0 = de frente. */
  readonly giroEnGrados: number;
}
```

## Datos externos

Todo lo que viene de archivos (mapa, contenido, manifiesto, partida) es **no confiable**:

- **Diccionarios con `Object.hasOwn`**, nunca `dic[clave]` ni `clave in dic` para saber si algo existe.
  Un id como `"constructor"` existe en todo objeto de JavaScript.
- Ignora la clave `__proto__` al copiar datos externos.
- Una partida corrupta se ignora con una advertencia; **nunca impide jugar**.

## Errores y mensajes

- **En español, con ubicación y con qué hacer.** Usa la ruta del JSON o el objeto del mapa:

```
✗ error en el diálogo
✓ secuencia "aun_no_item" usada en npcs.tortu.alVolver.siNo pero no existe en "secuencias"
```

- **Error** = el nivel no puede arrancar. **Advertencia** = funciona, pero hay algo que revisar.
- **No tragues errores.** Un `catch` vacío está prohibido: o se maneja, o se convierte en un aviso con contexto.
- Los avisos a consola llevan el nombre del paquete como prefijo, por ejemplo `[escenario-uno]`.
- Lo que la validación ya garantiza no se revisa otra vez al jugar; lo que no garantiza, no se asume.

## Asincronía y limpieza

- Cada acción larga (una línea, una caminata, un video) es una **promesa que termina cuando la acción terminó**
  y recibe una **`AbortSignal`** para cancelarse.
- **`async`/`await`**, no cadenas de `.then()`.
- **Ninguna promesa queda colgada:** si la acción se cancela, la promesa termina.
- **Todo se limpia:** cada oyente se quita, cada temporizador se cancela, cada textura y sonido se libera.
  Usa `try`/`finally` cuando haya varios caminos de salida.
- **El tiempo pasa por un reloj del proyecto**, no por `setTimeout` directo. Así las pruebas no esperan de verdad
  y las cinemáticas se pueden saltar.

## Comentarios

- Explican **por qué**, no **qué**. El qué lo dicen los nombres.

```ts
// ✗ suma 1 al contador
cuadroActual++;

// ✓ El navegador no deja sonar nada antes del primer toque,
//   por eso la música empieza aquí y no al cargar el nivel.
```

- **Limitaciones conocidas en prosa, con su salida:**
  `Limitación conocida: no rodea obstáculos grandes. Si hace falta, usar búsqueda de caminos sobre el piso.`
- No dejes código comentado. Un `TODO` lleva el número de su issue: `// TODO(#34): rodear obstáculos grandes`.
- El comentario al inicio de cada archivo y el JSDoc de lo exportado se explican en
  [Archivos](#archivos) y en [TypeScript](#typescript-siempre-tipado). Cómo se escribe la documentación fuera del
  código está en [`DOCUMENTACION.md`](DOCUMENTACION.md).

## Formato

El formato no se discute en una revisión: lo pone una herramienta.

- Cada repositorio de código tiene un [`biome.json`](https://biomejs.dev/) igual en todos y un `.editorconfig`.
  `bun run formato` acomoda el código y el CI avisa si algo quedó sin formato.
- Lo que la herramienta aplica: 2 espacios, comillas simples, punto y coma, coma final en listas de varias líneas
  y líneas de hasta 120 columnas.
- Números grandes con separador: `10_000`.
- Las reglas de esta guía que una herramienta puede revisar (sin `any`, sin `@ts-ignore`) las revisa la
  herramienta; las demás se revisan al leer el pull request.

## Dependencias

- **No agregues una dependencia sin acordarlo antes.** Cada una es código que alguien tendrá que entender y actualizar.
- Si hace falta algo pequeño, se escribe en el proyecto, con su prueba.

## Pruebas

- **`bun test`.** Cada archivo de prueba vive junto a lo que prueba: `condiciones.ts` → `condiciones.test.ts`.
- **El nombre de cada prueba es una frase en español que describe el comportamiento:**
  `'al saltar una cinemática, cada personaje queda en su posición final'`.
- **Todo arreglo de un error trae la prueba que lo habría atrapado.**
- **La lógica del juego** (estado, condiciones, pasos) se prueba sin navegador.
- **Lo que se ve y se oye** se prueba jugándolo, y el pull request dice en qué dispositivo y qué no se pudo probar.
- Una prueba debe poder leerse sola: prepara, actúa, comprueba. Sin ayudantes escondidos en otros archivos.
- No se exige un porcentaje de cobertura: ese número se infla fácil y no dice si lo importante está probado.

## Cuándo un cambio está terminado

1. `bun run check` sin errores de tipos.
2. `bun test` en verde.
3. `bun run formato` sin cambios pendientes (en los repositorios que ya lo tienen).
4. Si cambia algo que se ve o se oye, se jugó en un navegador.
5. La documentación y el `CHANGELOG.md` están al día.
6. Respeta los principios de Pardalis: no castiga, no requiere leer y el inglés no es requisito para avanzar.
7. Lo releíste preguntándote: **¿alguien que llega hoy lo entiende sin preguntarle a nadie?**
