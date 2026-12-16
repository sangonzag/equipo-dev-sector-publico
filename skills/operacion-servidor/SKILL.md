---
name: operacion-servidor
description: Convenciones para preparar trabajo de servidor, despliegue, respaldos, restauración, monitoreo, redes privadas, unidades systemd, GitHub Actions y scripts de operación que el Project Manager ejecuta en el servidor. Úsala cuando una tarea toque la carpeta de despliegue del proyecto, `.github/` o cualquier paso que se haga fuera de la app.
---

# Operación del servidor

El equipo no tiene acceso al servidor. Lo que debe hacerse allí se entrega como script o guía que
ejecuta el Project Manager, quien puede tener poca experiencia en servidores. Por eso cada entrega
tiene que poder seguirse sin adivinar y sin poner en riesgo los datos.

Lee primero la guía de despliegue del proyecto, si existe. El servidor puede ser un equipo propio,
infraestructura institucional o una nube, siempre que la entidad la haya autorizado.

## Scripts

- Bash con `set -euo pipefail`: se detienen en el primer error en vez de seguir con un estado a medias,
  y dicen en español qué falló y qué hacer.
- Antes de cualquier paso que toque datos, un respaldo. Un paso destructivo pide confirmación y
  explica cómo deshacerlo.

## Guías

- Un comando por bloque, qué debe verse si salió bien y qué hacer si no.
- En qué orden se ejecuta, cómo se verifica y cómo se vuelve atrás.
- Toda guía nueva o cambiada se refleja en la guía de despliegue del proyecto, para que haya una sola
  fuente.

## Secretos y datos del entorno

Secretos, IPs del servidor y rutas del equipo personal del usuario no van al repositorio: quedan en
un archivo de entorno fuera de git, con un `.ejemplo` sin valores reales. El repositorio puede llegar
a ser público o compartirse con auditores.

## Qué se entrega

- Los archivos de la tarea (scripts, unidades systemd, flujos de GitHub Actions, guías).
- Las instrucciones para el Project Manager.
- La evidencia que debe quedar en el tablero (por ejemplo, la salida de una restauración de prueba).
