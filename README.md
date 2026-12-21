# Ejercicio EB-07: base documental de una oferta de bombeo

Ejercicio de **LUMINA** para el curso *Ingeniería asistida por IA* (COIIAOC), sesión S5
«Base documental consultable». Es un *vault*: una carpeta de notas Markdown que abres con
[Tolaria](https://github.com/refactoringhq/tolaria) y en la que trabajas con tu agente de IA.

> Prototipo. Caso ficticio: empresas, personas, equipos y cifras son inventados.

## Cómo empezar (menos de 15 minutos, sin saber git)

1. Instala Tolaria (gratuito) desde su web.
2. En Tolaria, elige clonar un vault desde una URL y pega la dirección de este repositorio.
3. Abre la vista **Empieza aquí** en la barra lateral y sigue los pasos en orden.

Si eres docente y quieres una copia por alumno, usa el botón **Use this template** de GitHub.

## Qué hay dentro

| Ruta | Qué es |
|------|--------|
| `empieza-aqui.md` | La ruta del ejercicio: empieza aquí |
| `enunciado.md` | Qué tienes que hacer y qué entregas |
| `pasos/` | Los tres pasos del ejercicio |
| `sources/` | Las fuentes de partida (acta, correo del cliente, hoja de datos PDF). No se modifican |
| `entregable/` | Donde trabajas tú: inventario, requisitos, decisión y respuestas de control |
| `AGENTS.md` | Las reglas que sigue tu agente (Claude Code, Antigravity, Codex u otro). `CLAUDE.md` y `GEMINI.md` remiten a él |
| `ejercicio.md`, `paso.md`, `fuente.md`, `requisito.md`, `decision.md`, `entregable.md` | Definiciones de los tipos de nota |
| `views/` | Vistas guardadas: Empieza aquí, Fuentes, Requisitos, Mi entregable |

## Reglas del ejercicio

- **Tú decides, el agente propone.** Cada cambio del agente lo revisas antes de guardarlo en el historial.
- **Cada dato lleva su fuente**, y si algo no está en las fuentes, la respuesta es «no consta».
- **Trabaja con el agente en modo Vault Safe**, que le impide ejecutar comandos en tu equipo.
- Las soluciones de referencia no están en este repositorio: las tiene el docente.

Este repositorio se genera desde `prototype/exercise-vault/` del proyecto LUMINA; los cambios se hacen allí.
