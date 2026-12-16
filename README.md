# Equipo de desarrollo para el sector público

Plugin de Claude Code con un flujo de trabajo y tres agentes para desarrollar aplicaciones web
(Next.js y bases de datos relacionales) en entidades públicas, con revisión independiente de calidad
y seguridad antes de cada cambio.

## Qué trae

| Componente | Tipo | Función |
|---|---|---|
| `flujo-de-tareas` | Habilidad | Recorrido de cada tarea: plan, rama, implementación, revisión, pull request, merge del Project Manager, despliegue y verificación |
| `operacion-servidor` | Habilidad | Convenciones para scripts, guías del servidor, respaldos y CI que ejecuta el Project Manager |
| Mateo · QA y Seguridad | Agente `qa-seguridad` | Revisa cada cambio terminado sin haberlo escrito; aprueba o pide cambios |
| Tomás · Tech Lead | Agente `tech-lead` | Planea tareas grandes o delicadas y revisa decisiones de arquitectura |
| Valeria · Desarrollo | Agente `desarrollo` | Implementa una tarea cuando conviene delegarla: app, CI, scripts y guías |

## Principios

- **Controles fijos, el resto con criterio.** La revisión independiente de QA y el merge del Project
  Manager se hacen siempre: son separación de funciones. El plan detallado y la delegación en
  subagentes se usan cuando la tarea lo amerita, porque cada subagente arranca sin contexto y cuesta.
- **Objetivos y razones antes que pasos.** Los agentes reciben el objetivo, el criterio de terminado y
  el porqué de cada regla, no un guion.
- **Una sola fuente.** Las reglas del proyecto viven en su `CLAUDE.md`; el plugin no las repite.

Estos principios siguen la guía de Anthropic sobre harnesses de agentes ("Unhobbling agent
harnesses", diciembre de 2026).

## Instalación

```
/plugin marketplace add sangonzag/equipo-dev-sector-publico
/plugin install equipo-dev-sector-publico@sangonzag
```

Para actualizar una instalación existente: `/plugin marketplace update sangonzag`.

## Cómo se usa en un proyecto

El plugin no guarda nada de los proyectos. Cada repositorio describe su contexto técnico en su propio
`CLAUDE.md`: stack, dónde están los permisos y la bitácora, comandos de lint, build y pruebas, y reglas
del código. Los agentes lo leen al empezar.

## Cambios

- **0.2.0**: un solo agente de implementación (`desarrollo`) en lugar de `fullstack` y `devops`; las
  convenciones de operación pasan a la habilidad `operacion-servidor`. `tech-lead` se usa solo en
  tareas grandes o delicadas. Instrucciones por objetivo y con el porqué de cada regla.
- **0.1.0**: primera versión (cuatro perfiles fijos).
