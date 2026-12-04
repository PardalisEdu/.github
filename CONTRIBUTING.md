# Cómo contribuir a Pardalis

¡Gracias por querer ayudar! Pardalis hace juegos libres para que niñas y niños de 1.º a 3.º de primaria se
familiaricen con el inglés. Lo mantienen voluntarias y voluntarios, así que cualquier ayuda cuenta, por pequeña que sea.

Esta guía aplica a todos los repositorios de la organización. Si un repositorio tiene su propio `CONTRIBUTING.md`,
ese manda.

## Antes de empezar

- Lee el `README.md` del repositorio en el que quieres trabajar: ahí está cómo instalarlo y probarlo.
- Para un cambio grande o una idea nueva, **abre primero un issue** y cuéntanos qué quieres hacer. Así evitamos que
  dos personas hagan lo mismo o que trabajes en algo que no encaja con el proyecto.
- Para algo pequeño (una errata, un enlace roto, una aclaración en la documentación) puedes mandar el pull request directo.

## Formas de ayudar

| Si te gusta… | Puedes… |
| --- | --- |
| Programar | Mejorar el motor, crear minijuegos, arreglar errores. Usamos TypeScript, Bun y Three.js. |
| Dibujar | Hacer personajes, puestos y objetos siguiendo la guía de arte del escenario (`docs/ARTE.md`). |
| Actuar con la voz | Grabar los diálogos en español o en inglés; hoy se oye una voz sintetizada. |
| Enseñar | Revisar que el vocabulario y las actividades sean adecuados para la edad. |
| Jugar con peques | Probar los escenarios con niñas y niños y contarnos qué funcionó y qué no. |

Para arte, voz o docencia no hace falta saber Git: abre un issue con tu propuesta o escríbenos a
[soporte@pardalis.mx](mailto:soporte@pardalis.mx) y te ayudamos a subirla.

## Los principios de Pardalis

Toda contribución tiene que respetarlos. No se negocian:

1. **Nunca se castiga.** Sin vidas, sin tiempo que se acaba, sin «perdiste» ni «incorrecto». Un error tiene una
   reacción amable y se puede reintentar sin límite.
2. **Nada requiere leer.** En pantalla van dibujos y números; todo lo demás se dice con voz.
3. **El inglés nunca es requisito para avanzar.** Entra poco a poco, una o dos palabras a la vez y en contexto.
4. **Hecho en México.** Lugares, comida, personajes y humor que niñas y niños reconocen.

## Flujo para mandar un cambio

1. Haz un *fork* del repositorio y crea una rama con un nombre que diga qué haces: `fix/globo-cortado`,
   `feat/minijuego-loteria`.
2. Haz tu cambio siguiendo las reglas de abajo.
3. Antes de mandarlo, corre las revisiones del repositorio (casi siempre `bun run check` y `bun test`) y, si tocaste
   algo que se ve o se oye, **pruébalo en el navegador**: ninguna prueba automática cubre eso.
4. Abre un pull request. Explica qué cambia, por qué, y qué probaste a mano.

Revisamos los pull requests en cuanto podemos. Si pasa una semana sin respuesta, deja un comentario: no es que no nos
importe, es que somos pocas personas.

## Reglas de código

El objetivo es que **alguien que llega hoy entienda el código sin preguntarle a nadie**. Lo entendible gana a lo
corto o ingenioso. Lo esencial:

- **Todo en español:** nombres de variables y funciones (solo ASCII: `tamano`, no `tamaño`), comentarios, mensajes y
  commits. En inglés solo queda lo que viene de afuera, como las APIs de Three.js o del navegador.
- **Nombres completos** que digan qué guardan: `personaje`, no `pers`. Constantes en `MAYUSCULAS_CON_GUION_BAJO` y
  con su unidad: `PAUSA_EN_MILISEGUNDOS`.
- **Cada archivo empieza con un comentario** que dice qué hace. Los comentarios explican el **porqué**.
- **Funciones cortas y retornos tempranos.** Sin ternarios anidados ni `any`.
- **Bun para todo:** `bun install`, `bun test`, `bunx`. No npm, yarn ni vitest.
- **Sin dependencias nuevas** sin platicarlo antes en un issue.

El motor tiene la guía completa en
[`AGENTS.md`](https://github.com/PardalisEdu/escenario-engine/blob/main/AGENTS.md), sección 4.

## Mensajes de commit

En español, con un prefijo que diga el tipo de cambio:

| Prefijo | Para |
| --- | --- |
| `feat:` | Algo nuevo |
| `fix:` | Un arreglo |
| `docs:` | Solo documentación |
| `refactor:` | Reorganizar código sin cambiar lo que hace |
| `test:` | Pruebas |

Ejemplo: `feat: añadir el minijuego de la lotería`.

## Licencia

Al contribuir aceptas que tu aportación se publique bajo la licencia del repositorio
([Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/) en el motor y los escenarios).

## Convivencia

Todas las personas que participan siguen nuestro [código de conducta](CODE_OF_CONDUCT.md).
