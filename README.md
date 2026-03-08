# blog-infra

Infraestructura automatizada para un blog SEO con WordPress + Docker en ARM.

## Idioma del proyecto
Toda la documentación, cambios y comunicación técnica de este repositorio se gestionan en español de España.

## Qué contiene este repositorio
- Stack objetivo: WordPress + MariaDB + Redis + SWAG (reverse proxy + SSL).
- Enfoque: despliegue reproducible con Docker Compose en Oracle Cloud ARM.
- Entornos: desarrollo y producción en la misma VPS con aislamiento lógico.

## Estructura rápida
- `PROJECT_SPEC.md`: requisitos funcionales y restricciones de arquitectura.
- `AGENTS.md`: guía de contribución, estilo y validaciones.
- `docs/operacion.md`: operación del entorno real (acceso, despliegue, backup, incidencias).
- `docker/`: definición de servicios y variables de entorno.
- `scripts/`: automatizaciones operativas.

## Política de datos sensibles
- Toda la información de host, usuario y credenciales se configura en `docker/.env`.
- El repositorio solo versiona `docker/.env.example` como plantilla sin secretos.

## Inicio rápido (operador)
```bash
docker compose -f docker/docker-compose.yml config
docker compose -f docker/docker-compose.yml up -d
docker compose -f docker/docker-compose.yml ps
```

## Documentación clave
- Especificación: `PROJECT_SPEC.md`
- Guía de contribución: `AGENTS.md`
- Operación: `docs/operacion.md`

## Versionado y publicación en GitHub
Este proyecto está preparado para versionarse sin exponer secretos.

1. Inicializa Git y establece la rama principal:
```bash
git init
git branch -M main
```
2. Crea tu configuración local desde la plantilla:
```bash
cp docker/.env.example docker/.env
```
3. Revisa qué se va a versionar:
```bash
git add . --dry-run
```
4. Crea el primer commit:
```bash
git add .
git commit -m "chore: inicializar repositorio base para github"
```

Notas:
- `docker/.env` está ignorado en `.gitignore` y no debe subirse.
- La configuración pública de ejemplo vive en `docker/.env.example`.
