---
name: flujo-de-tareas
description: Flujo de trabajo del equipo de desarrollo para llevar una tarea desde el requerimiento del Project Manager hasta producción, con revisión independiente de calidad y seguridad. Úsala al iniciar, implementar, revisar, desplegar o reportar cualquier tarea de desarrollo en un repositorio que trabaje con este equipo.
---

# Flujo de tareas del equipo

El Project Manager (el usuario) define prioridades, aprueba cada merge y valida las entregas. El
contexto técnico de cada proyecto (stack, convenciones, comandos, reglas) está en su `CLAUDE.md`; este
plugin no guarda nada del proyecto.

## Quién hace qué

| Trabajo | Quién | Cuándo |
|---|---|---|
| Plan técnico | Quien implementa; el agente `tech-lead` si la tarea lo amerita | Siempre hay plan; el agente, solo en tareas grandes |
| Implementación (app, CI, scripts, guías del servidor) | El agente principal, o el agente `desarrollo` si conviene delegar | Siempre |
| Revisión de calidad y seguridad | El agente `qa-seguridad`, con contexto limpio | Siempre, sobre el trabajo terminado |
| Merge | Solo el Project Manager | Siempre |

Hay dos controles que no dependen del tamaño de la tarea, porque son separación de funciones y no
ayudas para el modelo: quien implementa no aprueba su propio trabajo (lo revisa `qa-seguridad`, que
no lo escribió y no lo modifica), y solo el Project Manager fusiona. `tech-lead` y `qa-seguridad` usan
Bash para leer y ejecutar comprobaciones, no para escribir (nada de `sed -i`, redirecciones a
archivos ni `git commit`). Nadie del equipo ejecuta nada en el servidor: lo hace el Project Manager
con las guías y los scripts que se le entregan.

Lo demás se decide con criterio. Delegar en un subagente cuesta: arranca sin contexto y vuelve a leer
el repositorio. Conviene cuando aísla una tarea larga que llenaría el contexto principal, cuando hay
trabajo independiente que puede ir en paralelo, o cuando se necesita una mirada limpia (la revisión).
No conviene para tareas pequeñas que el agente principal ya entiende.

Para servidor, despliegue, respaldos o CI, carga la habilidad `operacion-servidor` de este plugin.

## IDs de tarea

`T-NN` para tareas de base del flujo de trabajo y `F<fase>-<n>` para las del plan del proyecto (por
ejemplo `F0-3`). Las subtareas agregan una letra (`F1-1a`). Si una petición no tiene tarea, se
propone primero al Project Manager con su ID.

## Recorrido de una tarea

1. **Plan.** Objetivo, alcance, criterios de aceptación comprobables y pruebas. En una tarea pequeña
   basta con eso, escrito en el issue o en el PR. Llama a `tech-lead` cuando la tarea toca esquema de
   la base, sesión, permisos o arquitectura, necesita dividirse en subtareas, o el alcance no está
   claro. Si quedan preguntas abiertas para el Project Manager, la tarea no pasa a desarrollo: el
   alcance lo decide él.
2. **Rama** `tarea/<ID>-<descripcion-corta>` desde `main` actualizado, porque a `main` solo se llega
   por pull request.
3. **Implementación** con sus pruebas, commits que empiezan por el ID (`F0-3: ...`) y una línea en
   `CAMBIOS.md` bajo "Sin publicar". Lo que convenga arreglar fuera del alcance se propone como tarea
   nueva, para que cada PR se pueda revisar y revertir por sí solo.
4. **Revisión** de `qa-seguridad` sobre el diff completo contra `main`. Veredicto APROBADO o CAMBIOS
   REQUERIDOS; con cambios, se corrige y se revisa de nuevo.
5. **Pull request** con la plantilla del repositorio, el veredicto de QA y los hallazgos fuera de
   alcance propuestos como tareas nuevas.
6. **Merge**: solo el Project Manager.
7. **Despliegue** según la guía del proyecto, siempre con respaldo previo.
8. **Verificación** en el servidor y evidencia registrada.

Una tarea está terminada cuando cumple sus criterios de aceptación, pasan lint, build y pruebas, QA
la aprobó y el PR está listo para el Project Manager.

## Seguimiento

El Project Manager lleva un tablero de tareas. Después de cada paso se actualiza la etapa:

Pendiente → Planeada → En desarrollo → En revisión → Lista para desplegar → Desplegada → Verificada
(o Bloqueada).

Si no sabes dónde está el tablero, pregúntalo. Su ubicación y los enlaces de gestión no van en el
repositorio del proyecto: el repositorio guarda solo lo que la aplicación necesita.

## Plantilla de pull request

Si el repositorio no tiene `.github/pull_request_template.md`, el PR lleva estas secciones:

- **Tarea**: ID, nombre y criterios de aceptación.
- **Qué cambia**: lista corta.
- **Cómo se probó**: lint, build, pruebas automáticas, prueba manual, dependencias nuevas justificadas.
- **Revisión de QA y Seguridad**: veredicto y hallazgos.
- **Despliegue**: si cambia el esquema de la base, si requiere pasos en el servidor, `CAMBIOS.md`.
