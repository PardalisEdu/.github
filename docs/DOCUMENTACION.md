# Documentación

Cómo se escriben los README, las guías y el registro de cambios en los repositorios de Pardalis. Para los
comentarios dentro del código, ver [`ESTILO-DE-CODIGO.md`](ESTILO-DE-CODIGO.md#comentarios).

## Tono

- **En español, con acentos, frases cortas y palabras sencillas.** Quien lee puede ser una maestra, un estudiante o
  alguien que nunca ha usado GitHub.
- **Se dice lo que hay, no lo que se espera:** «prototipo», «sin probar con niñas y niños todavía», «falta grabar
  las voces».
- **Sin palabras de anuncio** («increíble», «de concurso», «revolucionario») y sin emojis en los documentos.
- **Lenguaje incluyente sin desdoblar en cada frase:** «niñas y niños» al presentar; después, «quien juega» o
  «la persona».
- **Datos concretos en lugar de adjetivos:** «tres niveles y seis minijuegos», no «muchísimo contenido».

## El README de cada repositorio

Todos llevan las mismas secciones, en este orden. Una sección que no aplica se omite.

1. **Título y una frase** que diga qué es, para quién y en qué estado está.
2. **Una imagen o un GIF corto** de cómo se ve.
3. **Estado:** qué funciona, qué falta y qué no se ha probado.
4. **Cómo probarlo:** los comandos exactos, desde `bun install`.
5. **Cómo está organizado:** las carpetas principales y dónde leer más.
6. **Cómo contribuir:** un enlace a la [guía para contribuir](../CONTRIBUTING.md) y lo propio del repositorio.
7. **Licencia.**

## Las guías de `docs/`

- Van en la carpeta `docs/` de cada repositorio, con nombres en mayúsculas: `ARTE.md`, `GUION.md`, `NIVELES.md`.
- Cada una empieza con una o dos frases que dicen para qué sirve y quién debería leerla.
- **Si un cambio modifica el formato de un nivel, la API o una regla, la guía cambia en el mismo pull request.**

## El registro de cambios

Cada repositorio que publica versiones tiene un `CHANGELOG.md`, escrito para personas y no generado de los commits.

```markdown
# Registro de cambios

## [Sin publicar]

### Nuevo
- El puesto de las flores en el mercado.

### Arreglado
- Enter ya no repite la última línea de un diálogo.

## [1.0.0] - 2027-03-01

### Nuevo
- Primera versión formal.
```

- Las secciones posibles son **Nuevo**, **Cambiado**, **Arreglado** y **Quitado**.
- Lo nuevo se anota en «Sin publicar» en el mismo pull request que lo agrega.
- Las versiones siguen [SemVer](https://semver.org/lang/es/). Cada una lleva su etiqueta de git (`v1.0.0`) y un
  release en GitHub con las mismas notas.
