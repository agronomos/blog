# Guía del Repositorio

## Estructura del Proyecto y Organización de Módulos
Este repositorio define la infraestructura de un stack de blog SEO listo para producción (WordPress + Docker en ARM).

- `PROJECT_SPEC.md`: fuente de verdad de requisitos y alcance.
- `docker/`: configuración de ejecución (`docker-compose.yml`, `.env` y ficheros de servicios relacionados).
- `scripts/`: automatización operativa (backup, restore, firewall, bootstrap).
- `docs/`: runbooks, notas de despliegue y guías de resolución de incidencias.
- `README.md`: inicio rápido y visión general para operadores.

Mantén los ficheros de infraestructura reproducibles y basados en variables de entorno. Prioriza nueva configuración en `docker/` y automatizaciones en `scripts/`.

## Fuente de Verdad por Tipo de Documentación
- Requisitos y arquitectura: `PROJECT_SPEC.md`.
- Operación del entorno real (acceso, despliegue, backup, incidencias): `docs/operacion.md`.
- Esta guía (`AGENTS.md`) cubre normas de contribución y calidad, no datos operativos cambiantes.

## Comandos de Build, Test y Desarrollo
Usa comandos del plugin Docker Compose v2 desde la raíz del repositorio.

- `docker compose -f docker/docker-compose.yml config`
Valida la sintaxis de Compose y la configuración final combinada.
- `docker compose -f docker/docker-compose.yml up -d`
Arranca el stack en segundo plano.
- `docker compose -f docker/docker-compose.yml ps`
Comprueba el estado y la salud de los servicios.
- `docker compose -f docker/docker-compose.yml logs -f <servicio>`
Muestra logs en tiempo real para depuración.
- `bash -n scripts/*.sh`
Valida la sintaxis de scripts de automatización.

## Estilo de Código y Convenciones de Nombres
- YAML: indentación de 2 espacios, claves en minúsculas y nombres de servicio explícitos.
- Scripts de shell: `#!/usr/bin/env bash` + `set -euo pipefail`.
- Nombres de fichero: kebab-case (p. ej. `backup-daily.sh`, `nginx-prod.conf`).
- Variables de entorno: SNAKE_CASE en mayúsculas (p. ej. `WP_DB_PASSWORD`, `LETSENCRYPT_EMAIL`).
- No hardcodees secretos; guárdalos en `docker/.env`.

## Guía de Pruebas
Aún no existe una suite de tests formal. Validación mínima en cada cambio:

1. `docker compose ... config` pasa sin errores.
2. Los servicios arrancan limpios y se mantienen saludables.
3. Los scripts de backup/restore se ejecutan sin edición manual.
4. Los cambios de seguridad quedan documentados en `docs/`.

Al añadir tests o scripts, usa nombres descriptivos (ejemplo: `scripts/test-backup-restore.sh`).

## Guía de Commits y Pull Requests
No hay histórico Git estable todavía; desde ahora usa Conventional Commits:

- `feat: añadir servicio de caché de objetos redis`
- `fix: endurecer limitación de tasa en nginx`
- `docs: documentar configuración DNS en cloudflare`

Cada PR debe incluir:
- resumen breve del impacto en la infraestructura,
- issue/tarea enlazada (si existe),
- evidencia de validación (comandos ejecutados + salida clave),
- notas de rollback para cambios con riesgo.

## Consejos de Seguridad y Configuración
Expón solo los puertos `80/443`, mantén Cloudflare en modo solo DNS y aplica mínimos privilegios por defecto. Rota credenciales periódicamente y evita versionar valores reales en `.env`.
