# Operación del Entorno

## Entorno objetivo
- VPS única para desarrollo y producción.
- Política de acceso: solo clave SSH, sin contraseña.
- Toda la información concreta de host, usuario y acceso se define en `docker/.env`.

Variables requeridas en `docker/.env`:
- `SERVER_HOST`
- `SERVER_SSH_USER`
- `SERVER_SSH_PORT`
- `SERVER_SSH_ALIAS`
- `SERVER_PLATFORM`

## Acceso al servidor
```bash
ssh "${SERVER_SSH_USER}@${SERVER_HOST}"
```

Opcional (si usas alias local):

```bash
ssh "${SERVER_SSH_ALIAS}"
```

## Operación básica del stack
Ejecutar desde la raíz del repositorio.

```bash
docker compose -f docker/docker-compose.yml config
docker compose -f docker/docker-compose.yml up -d
docker compose -f docker/docker-compose.yml ps
docker compose -f docker/docker-compose.yml logs -f <servicio>
docker compose -f docker/docker-compose.yml down
```

## Backup y restauración
- Copias diarias: base de datos MariaDB + volúmenes de WordPress.
- Retención: 7 días con borrado automático de copias antiguas.
- Los scripts de backup/restore vivirán en `scripts/` y deberán ser idempotentes.

## Comprobaciones tras despliegue
- Todos los contenedores en estado `healthy` o `running` estable.
- Acceso HTTPS válido en dominios de producción y desarrollo.
- Redis operativo para caché de objetos.
- Logs sin errores recurrentes en SWAG, WordPress y MariaDB.

## Resolución inicial de incidencias
- Ver estado de servicios: `docker compose -f docker/docker-compose.yml ps`
- Ver logs del servicio afectado: `docker compose -f docker/docker-compose.yml logs -f <servicio>`
- Validar configuración: `docker compose -f docker/docker-compose.yml config`
