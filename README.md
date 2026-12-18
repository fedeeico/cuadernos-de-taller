# Cuadernos de Taller

Una colección de pequeños manuales técnicos nacida de la curiosidad cotidiana: entender cómo funcionan las herramientas, los materiales y los procesos que usamos al crear, reparar o aprender algo nuevo.

La idea es transformar una pregunta de taller en un cuaderno ilustrado que se pueda imprimir, encuadernar a mano y conservar como referencia. El proyecto no busca sustituir los manuales de los fabricantes ni la experiencia práctica, sino acompañarlos con explicaciones claras, ejemplos y fuentes verificables.

Este repositorio contiene el método para generar los cuadernos, no los manuales resultantes.

## El skill

[Cuadernos de Taller (SKILL.md)](skills/cuadernos-de-taller/SKILL.md) define un flujo de trabajo reutilizable para agentes de IA, siguiendo el formato Agent Skills. Está pensado para Claude Code y Codex.

- Investigación técnica y bibliografía verificable.
- Diagramas originales, fotografías reales con atribución y ejemplos de aplicación.
- Consejos de uso, mantenimiento y diagnóstico cuando corresponda.
- Diseño editorial en A5, con márgenes de seguridad para impresión y recorte.
- Imposición opcional en A4 para cuadernillos plegados y cosidos.
- Revisión del PDF antes de imprimir.

## Cómo usarlo

Cloná o descargá este repositorio y copiá la carpeta `skills/cuadernos-de-taller` al directorio de skills de tu herramienta:

| Herramienta | Carpeta de instalación personal |
| --- | --- |
| Claude Code | `~/.claude/skills/cuadernos-de-taller/` |
| Codex | `~/.agents/skills/cuadernos-de-taller/` |

Dentro de la carpeta debe quedar el archivo `SKILL.md`. Después, solicitá por ejemplo:

> Hagamos un Cuaderno de Taller sobre los adhesivos para encuadernación. Quiero entender cómo funcionan, cuándo conviene usarlos y cómo elegirlos.

También podés adaptar las medidas y las preferencias editoriales a tu impresora y a tu método de encuadernación.

## Estado del proyecto

Primera versión del flujo editorial. El skill contiene instrucciones; todavía no incluye scripts propios de maquetación o imposición ni se ha probado su instalación en ambos agentes. Los PDF resultantes deben verificarse antes de imprimirse.
