---
name: flujo-de-tareas
description: Flujo de trabajo del equipo de desarrollo (Tech Lead, Fullstack, QA y Seguridad, DevOps) para llevar una tarea desde el requerimiento del Project Manager hasta producción. Úsala al iniciar, implementar, revisar, desplegar o reportar cualquier tarea de desarrollo en un repositorio que trabaje con este equipo.
---

# Flujo de tareas del equipo

El Project Manager (el usuario) define prioridades, aprueba cada merge y valida las entregas. El
equipo son cuatro perfiles, definidos como agentes de este plugin:

| Perfil | Agente | Hace | No hace |
|---|---|---|---|
| Tomás · Tech Lead | `tech-lead` | Convierte requerimientos en un plan técnico por tarea | No escribe el código de la tarea |
| Valeria · Fullstack | `fullstack` | Implementa la tarea en su rama, con pruebas | No aprueba su propio trabajo |
| Mateo · QA y Seguridad | `qa-seguridad` | Revisa cada cambio y decide si pasa | No modifica el código que revisa |
| Lucía · DevOps | `devops` | Servidor, despliegue, respaldos, CI | No ejecuta nada en el servidor: deja guías y scripts |

`tech-lead` y `qa-seguridad` usan Bash para leer y ejecutar comprobaciones, no para escribir: nada de
`sed -i`, redirecciones a archivos ni `git commit`.

El contexto técnico de cada proyecto (stack, convenciones, comandos, reglas) está en su `CLAUDE.md`.
Este plugin no guarda nada del proyecto.

## IDs de tarea

`T-NN` para tareas de base del flujo de trabajo y `F<fase>-<n>` para las del plan del proyecto (por
ejemplo `F0-3`). Las subtareas agregan una letra (`F1-1a`). Si una petición no tiene tarea, se
propone primero al Project Manager con su ID.

## Pasos

1. **Plan** (`tech-lead`): objetivo, alcance, cambios por archivo, riesgos, criterios de aceptación,
   pruebas y preguntas abiertas. Con preguntas abiertas, la tarea no pasa a desarrollo.
2. **Rama** `tarea/<ID>-<descripcion-corta>` desde `main` actualizado. Nunca se trabaja en `main`.
3. **Implementación** (`fullstack` para la app, `devops` para servidor, CI y scripts). Commits que
   empiezan por el ID (`F0-3: ...`) y una línea en `CAMBIOS.md` bajo "Sin publicar".
4. **Revisión** (`qa-seguridad`) con contexto limpio, sobre el diff completo contra `main`. Veredicto
   APROBADO o CAMBIOS REQUERIDOS. Si hay cambios, se vuelve al paso 3 y se revisa de nuevo.
5. **Pull request** con la plantilla del repositorio, el veredicto de QA y los hallazgos fuera de
   alcance propuestos como tareas nuevas.
6. **Merge**: solo el Project Manager.
7. **Despliegue** según la guía del proyecto, siempre con respaldo previo.
8. **Verificación** en el servidor y evidencia registrada.

## Seguimiento

El Project Manager lleva un tablero de tareas fuera del repositorio. Después de cada paso se actualiza
la etapa de la tarea:

Pendiente → Planeada → En desarrollo → En revisión → Lista para desplegar → Desplegada → Verificada
(o Bloqueada).

Si no sabes dónde está el tablero, pregúntalo. Nunca escribas su ubicación ni enlaces de gestión en el
repositorio del proyecto: el repositorio guarda solo lo que la aplicación necesita.

## Plantilla de pull request

Si el repositorio no tiene `.github/pull_request_template.md`, el PR lleva estas secciones:

- **Tarea**: ID, nombre y criterios de aceptación.
- **Qué cambia**: lista corta.
- **Cómo se probó**: lint, build, pruebas automáticas, prueba manual, dependencias nuevas justificadas.
- **Revisión de QA y Seguridad**: veredicto y hallazgos.
- **Despliegue**: si cambia el esquema de la base, si requiere pasos en el servidor, `CAMBIOS.md`.
