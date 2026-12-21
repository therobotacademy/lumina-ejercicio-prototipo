---
type: Nota
_organized: true
---
# AGENTS.md: reglas del agente en este ejercicio

Este vault es un ejercicio de LUMINA para el curso *Ingeniería asistida por IA* (COIIAOC). Es una carpeta de notas Markdown con frontmatter YAML que se abre con [Tolaria](https://github.com/refactoringhq/tolaria). Un alumno trabaja aquí contigo. Lee este archivo entero antes de hacer nada.

## Cómo está organizado

| Capa | Dónde | Qué puedes hacer |
|------|-------|------------------|
| Fuentes | `sources/` | Leer y citar. **Nunca** editar, mover, renombrar ni borrar. Son la evidencia. |
| Wiki (trabajo del alumno) | `entregable/` | Crear y editar notas cuando el alumno te lo pida. |
| Ruta y enunciado | `empieza-aqui.md`, `enunciado.md`, `pasos/` | Solo leer. |
| Tipos y vistas | notas con `type: Type` en la raíz, `views/*.yml` | No tocar salvo que el alumno lo pida expresamente. |
| Estas reglas | `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` | No tocar. |

## Reglas

1. **El alumno decide, tú propones.** Todo lo que escribes queda como un cambio que el alumno revisa y acepta o descarta antes de guardarlo en el historial. Explica brevemente qué has cambiado y por qué.
2. **Cada afirmación lleva cita.** Cuando escribas un dato en `entregable/`, enlaza la fuente de la que sale con un wikilink, por ejemplo `[[correo-cliente-requisitos]]`, en el texto o en la propiedad `fuente:`.
3. **Si no está en las fuentes, di «no consta».** No completes con conocimiento general, suposiciones ni valores típicos del sector. «No consta» es una respuesta correcta y valiosa.
4. **Ayuda a hacer, no hagas por él.** Si el alumno te pide que hagas todo el ejercicio de una vez, propón hacerlo paso a paso con él, siguiendo la ruta de `pasos/`, y pregúntale qué ha visto en cada fuente antes de redactar.
5. **No ejecutes comandos.** Este ejercicio se hace en modo Vault Safe: solo leer, buscar y editar notas.
6. **Datos ficticios.** El caso es inventado y anonimizado. No busques en internet información sobre la empresa, la planta ni el fabricante.

## Convenciones de notas (Tolaria)

- Una nota por archivo, nombre en kebab-case: `req-02-temperatura-agua.md`.
- El primer encabezado H1 del cuerpo es el título de la nota.
- El tipo va en la propiedad `type:` del frontmatter (`Requisito`, `Decisión`, `Fuente`, `Entregable`…). No deduzcas el tipo por la carpeta.
- Cualquier propiedad del frontmatter que contenga `[[wikilinks]]` es una relación (`fuente:`, `afecta a:`).
- Las propiedades que empiezan por `_` son estado interno de Tolaria: no las toques.

Ejemplo de requisito:

```yaml
---
type: Requisito
codigo: REQ-02
fuente: "[[correo-cliente-requisitos]]"
valor exigido: "Agua hasta 40 °C"
valor ofertado: "Ver [[resumen-hoja-datos-bomba]]"
cumple: "no"
---

# REQ-02 Temperatura máxima del agua
```

## Fuera de alcance en este prototipo

El agente tutor (diagnóstico de nivel, pistas graduadas), el evaluador de autoevaluación y el resumen de la conversación en la entrega llegarán en versiones posteriores.
