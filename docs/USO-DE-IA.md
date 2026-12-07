# Uso de IA

En Pardalis se puede usar cualquier herramienta de inteligencia artificial (Claude, Gemini, DeepSeek, Grok, Copilot
u otra) o ninguna. Las reglas son las mismas para todas: **quien manda un cambio responde por él como si lo hubiera
escrito sola o solo.**

## En los commits

- **El autor del commit siempre es una persona.** Una IA nunca aparece como autora.
- **Si la IA escribió parte del código o del texto de un commit**, el mensaje termina con una línea que dice cuál:

  ```
  Assisted-by: <herramienta>:<modelo>
  ```

  Por ejemplo, `Assisted-by: Claude:claude-opus-5-5`. Con otra herramienta solo cambia el nombre. Es el mismo
  formato que usa el [kernel de Linux](https://docs.kernel.org/7.0/process/coding-assistants.html).
- **Si la IA solo explicó algo, ayudó a revisar o dio ideas, no se pone nada.** Es como consultar documentación.
- **`Co-Authored-By` es solo para personas.** Si tu herramienta lo agrega sola para la IA, quítalo o configúrala
  para que no lo ponga: cada herramienta lo escribe distinto y GitHub muestra a la IA como si fuera una persona.
- **Nunca pongas la URL de una sesión** ni enlaces privados de ninguna herramienta. Nadie más puede abrirlos.

Así, con `git log` se puede contar qué parte del trabajo tuvo ayuda y de qué herramienta, sin depender de una marca.

## Antes de mandar un cambio

- **No mandes nada que no puedas explicar línea por línea** en la revisión. Si la IA escribió algo que no entiendes,
  pregúntale, búscalo o reescríbelo hasta entenderlo.
- **Pruébalo como si lo hubieras escrito tú:** la IA no sustituye `bun test` ni jugarlo en el navegador.
- **En el pull request**, la plantilla pregunta si usaste IA, cuál y para qué. Basta una línea.

## Privacidad y licencia

- **No le des a una IA nada privado:** contraseñas, llaves, correos de personas ni datos de niñas y niños que hayan
  probado un juego.
- **Revisa si tu herramienta usa lo que le escribes para entrenarse** y apágalo si puedes.
- **Lo que produce la IA entra con la licencia del repositorio** (MPL-2.0 en el código). Revisa que no sea una copia
  de código con otra licencia.

## Arte y voces

Por ahora **no se aceptan dibujos ni voces generados por IA**. Son lo que más se nota como «hecho por IA» en un
juego para niñas y niños, y es justo donde personas que no programan pueden sumarse. Se puede usar IA para pensar
ideas o bocetos que luego dibuja una persona.

## Archivos de reglas para agentes

Cada repositorio tiene **un solo archivo de reglas para cualquier agente de IA: `AGENTS.md`**, un formato abierto
que leen la mayoría de las herramientas. Tiene la arquitectura y las reglas propias del repositorio, y enlaza a las
guías de esta carpeta. Así las personas y las IA leen las mismas reglas.

- No se crean `CLAUDE.md`, `GEMINI.md` ni parecidos con reglas propias.
- Si una herramienta no lee `AGENTS.md`, se agrega su archivo con una sola línea que importe o enlace `AGENTS.md`.
  Por ejemplo, un `CLAUDE.md` que solo dice `@AGENTS.md`.

## El prototipo del motor

[`escenario-engine`](https://github.com/PardalisEdu/escenario-engine) es un prototipo hecho en su mayoría con IA
para probar la idea, antes de estas reglas; por eso su historial tiene otra forma. El motor formal se escribe desde
cero siguiendo esta guía.
