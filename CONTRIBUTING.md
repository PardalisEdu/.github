# Cómo contribuir a Pardalis

¡Gracias por querer ayudar! Pardalis hace juegos libres para que niñas y niños de primaria se familiaricen con el
inglés. Hoy lo mantiene una persona y buscamos a quien quiera sumarse, así que cualquier ayuda cuenta, por pequeña
que sea.

Esta guía aplica a todos los repositorios de la organización. Si un repositorio tiene su propio `CONTRIBUTING.md`,
ese manda.

## Antes de empezar

- Lee el `README.md` del repositorio en el que quieres trabajar: ahí está cómo instalarlo y probarlo.
- Para un cambio grande o una idea nueva, **abre primero un issue** y cuéntanos qué quieres hacer. Así evitamos que
  dos personas hagan lo mismo o que trabajes en algo que no encaja con el proyecto.
- Para algo pequeño (una errata, un enlace roto, una aclaración en la documentación) puedes mandar el pull request
  directo.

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

1. Haz un *fork* del repositorio (o, si tienes permiso, una rama en él) con un nombre que diga qué haces:
   `tipo/descripcion-corta`, en minúsculas y con guiones. Por ejemplo, `feat/puesto-de-flores` o
   `fix/enter-repite-linea`.
2. Haz tu cambio siguiendo el [estilo de código](docs/ESTILO-DE-CODIGO.md) y, si usas IA, la
   [guía de uso de IA](docs/USO-DE-IA.md).
3. Revisa que esté [terminado](docs/ESTILO-DE-CODIGO.md#cuándo-un-cambio-está-terminado): casi siempre
   `bun run check`, `bun test` y, si tocaste algo que se ve o se oye, **probarlo en el navegador**.
4. Abre un pull request con un título que siga las reglas de los commits (abajo) y llena la plantilla: qué cambia,
   por qué, cómo lo probaste y si usaste IA.

### Cómo se revisa y se fusiona

- **Todo cambio entra por un pull request con la revisión automática en verde**, también los de quien mantiene el
  proyecto. `main` está protegida: nadie empuja directo ni reescribe su historia.
- **Se fusiona con squash:** el pull request se vuelve un solo commit en `main` y su título es el mensaje. Por eso
  el título importa.
- **Pull requests pequeños:** de preferencia menos de unas 400 líneas cambiadas, sin contar dibujos. Uno grande se
  parte en varios.
- **Mientras el proyecto lo mantenga una sola persona**, puede fusionar sus propios pull requests después de
  leerlos. Cuando haya más personas, cada uno necesita la aprobación de alguien que no lo escribió.
- **Respondemos en menos de una semana**, aunque sea para decir cuándo lo revisaremos. Si pasa más, deja un
  comentario.

## Mensajes de commit

Seguimos [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/): el tipo en inglés y todo lo demás
en español.

```
tipo(alcance opcional): qué hace, en infinitivo y minúsculas

Por qué hacía falta, si no es obvio. Líneas de hasta 72 columnas.

Closes #12
Assisted-by: Claude:claude-opus-5-5
```

| Tipo | Para | Ejemplo |
| --- | --- | --- |
| `feat` | Algo nuevo | `feat(mercado): añadir el puesto de las flores` |
| `fix` | Un arreglo | `fix(dialogos): evitar que Enter repita la última línea` |
| `docs` | Solo documentación | `docs: explicar cómo grabar una voz` |
| `refactor` | Reorganizar sin cambiar lo que hace | `refactor(estado): separar las condiciones en su archivo` |
| `test` | Pruebas | `test: cubrir el cambio de nivel sin partida` |
| `arte` | Dibujos, sonidos y voces | `arte: redibujar a Bobby con los brazos nuevos` |
| `chore` | Mantenimiento: dependencias, revisión automática, configuración | `chore: actualizar Three.js` |

- **La descripción va en infinitivo** («añadir», «corregir», «quitar»), corta y sin punto final.
- **Un commit, un cambio.** Si el mensaje necesita «y además», son dos.
- **`Closes #12` va en inglés** porque GitHub solo reconoce esas palabras (`Closes`, `Fixes`, `Resolves`) para
  cerrar el issue al fusionar.
- **`Assisted-by`** solo si una IA escribió parte del cambio. Las reglas completas están en
  [`docs/USO-DE-IA.md`](docs/USO-DE-IA.md). Nunca pongas la URL de una sesión.

## Las guías

| Guía | Qué tiene |
| --- | --- |
| [`docs/ESTILO-DE-CODIGO.md`](docs/ESTILO-DE-CODIGO.md) | Nombres, archivos, funciones, TypeScript, errores, formato, pruebas y cuándo un cambio está terminado. |
| [`docs/USO-DE-IA.md`](docs/USO-DE-IA.md) | Cómo se usa y se declara la IA, con cualquier herramienta. |
| [`docs/DOCUMENTACION.md`](docs/DOCUMENTACION.md) | Tono, secciones del README, guías y registro de cambios. |

Lo esencial del estilo: **todo en español** (identificadores solo con ASCII: `tamano`, no `tamaño`), nombres
completos, funciones cortas, sin `any`, y **lo fácil de entender gana a lo corto o ingenioso**. Usamos **Bun para
todo** y no agregamos dependencias sin platicarlo antes en un issue.

## Licencia

Al contribuir aceptas que tu aportación se publique bajo la licencia del repositorio
([Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/) en el motor y los escenarios).

## Convivencia

Todas las personas que participan siguen nuestro [código de conducta](CODE_OF_CONDUCT.md).
