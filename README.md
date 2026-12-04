# Equipo de desarrollo para el sector público

Plugin de Claude Code con un equipo de cuatro perfiles y un flujo de trabajo para desarrollar
aplicaciones web (Next.js y bases de datos relacionales) en entidades públicas, con revisión
independiente de calidad y seguridad antes de cada cambio.

## Qué trae

| Perfil | Agente | Función |
|---|---|---|
| Tomás · Tech Lead | `tech-lead` | Convierte requerimientos en planes técnicos con criterios de aceptación |
| Valeria · Fullstack | `fullstack` | Implementa backend y frontend, incluida la vista en celular |
| Mateo · QA y Seguridad | `qa-seguridad` | Revisa cada cambio sin haberlo escrito; aprueba o pide cambios |
| Lucía · DevOps | `devops` | Despliegue, respaldos, CI y guías para el servidor |

La habilidad `flujo-de-tareas` describe el recorrido de cada tarea: plan, rama, implementación,
revisión, pull request, merge del Project Manager, despliegue y verificación.

## Instalación

En Claude Code, una vez publicado el repositorio `sangonzag/equipo-dev-sector-publico` en GitHub:

```
/plugin marketplace add sangonzag/equipo-dev-sector-publico
/plugin install equipo-dev-sector-publico@sangonzag
```

## Cómo se usa en un proyecto

El plugin no guarda nada de los proyectos. Cada repositorio describe su contexto técnico en su propio
`CLAUDE.md`: stack, dónde están los permisos y la bitácora, comandos de lint, build y pruebas, y reglas
del código. Los agentes lo leen al empezar.

## Crecimiento

Perfiles previstos para cuando un proyecto lo requiera: AppSec y Datos (separado de QA cuando haya
usuarios externos o volumen de datos), Frontend y móvil, y Backend y datos.
