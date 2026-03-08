# ESPECIFICACIÓN DEL PROYECTO
## Infraestructura Automatizada para Blog SEO (WordPress + Docker)

---

## 1. Objetivo

Desplegar una infraestructura de blog WordPress lista para producción con:

- Docker Compose
- Compatibilidad ARM (Oracle Cloud Free Tier)
- Proxy inverso mediante SWAG (linuxserver)
- MariaDB
- Caché de objetos con Redis
- SSL automático mediante Let's Encrypt
- Copias de seguridad diarias automatizadas
- Entornos Dev y Prod en la misma VPS
- Configuración de seguridad endurecida
- Sin servicios de pago
- DNS gestionado con Cloudflare (solo DNS, sin proxy)

La infraestructura debe ser:
- Mantenible a largo plazo
- Con operaciones manuales mínimas
- Segura por defecto
- Preparada para una estrategia de contenido orientada a SEO

---

## 2. Restricciones de Infraestructura

- Host: Oracle Cloud ARM Free Tier
- Servidor objetivo único para Dev y Prod (misma VPS)
- Acceso administrativo por SSH con clave (sin contraseña)
- Puertos expuestos: 80 y 443
- Docker + plugin Docker Compose
- Sin Kubernetes
- Sin servicios externos de pago
- Sin servicios de IA ejecutándose en el servidor

La operación diaria del servidor y sus comandos se documentan en `docs/operacion.md`.
Los valores concretos de host, usuario y credenciales se definen exclusivamente en `docker/.env`.

---

## 3. Arquitectura

Cloudflare DNS
    ↓
VPS Oracle (entorno único Dev + Prod)
    ↓
SWAG (proxy inverso + SSL)
    ↓
WordPress (php-fpm)
    ↓
MariaDB
    ↓
Redis

Entorno de desarrollo:
- Dev y Prod comparten la misma VPS
- Subdominio de desarrollo dedicado (ejemplo: `dev.blog.domain`)
- Base de datos separada
- Volumen separado

---

## 4. Entregables Requeridos

Codex / Claude debe poder:

1. Generar `docker-compose.yml`
2. Generar fichero `.env`
3. Generar configuración de proxy nginx para SWAG
4. Generar configuración de hardening de WordPress
5. Generar configuración de Redis
6. Generar script de backup automatizado
7. Generar instrucciones de configuración de cron
8. Generar script de configuración de firewall
9. Generar duplicación del entorno de desarrollo
10. Validar sintaxis de docker-compose

---

## 5. Requisitos de Seguridad

- Deshabilitar XML-RPC
- Deshabilitar edición de ficheros en WordPress
- Exigir credenciales fuertes de base de datos
- Configuración de firewall UFW
- Configuración de Fail2ban
- Limitación de tasa en nginx
- Cabeceras: X-Frame-Options, X-Content-Type-Options, etc.
- Mantener autenticación SSH por clave; no habilitar acceso por contraseña

---

## 6. Requisitos de Backup

Diario:
- Dump de MariaDB
- Volumen de WordPress
- Ficheros con marca temporal

Retención:
- Conservar los últimos 7 días
- Eliminar automáticamente los anteriores

El script debe:
- Ser idempotente
- Finalizar ante error
- Registrar salida (logs)

---

## 7. Requisitos de Rendimiento

- Caché de objetos Redis
- Gzip habilitado
- Ajuste de PHP-FPM
- Ajuste de MariaDB para instancia ARM de baja memoria

---

## 8. Flujo de Trabajo de Desarrollo

Todos los cambios de infraestructura deben:
- Ser reproducibles
- Estar versionados
- No requerir edición manual dentro de contenedores
- No romper producción

---

## 9. Restricciones para Generación de Código

Al generar ficheros:

- Usar rutas explícitas
- No usar placeholders como `<tu-dominio>`
- Usar variables de entorno en `.env`
- Seguir sintaxis docker compose v3.9
- Usar solo imágenes compatibles con ARM
- Evitar funcionalidades de Docker obsoletas

---

## 10. Modo de Interacción

Cuando se pida implementar un paso:

- Devolver el fichero completo
- Incluir comentarios explicando decisiones
- Evitar fragmentos parciales
- Validar consistencia interna
- Asumir entorno de producción

---

## 11. Protocolo de Ejecución para Codex

Cuando se pida implementar una tarea:

- Generar contenido completo del fichero, nunca fragmentos parciales.
- Asumir configuración lista para producción.
- Usar variables de entorno para secretos.
- Validar dependencias entre servicios.
- Garantizar compatibilidad ARM.
- Garantizar políticas de reinicio definidas.
- Evitar servicios innecesarios.
- Mantener configuración mínima pero segura.
- Incluir comentarios inline para decisiones importantes.
- Si se requieren supuestos, indicarlos explícitamente.

Al modificar un fichero existente:
- Regenerar el fichero completo.
- Mantener compatibilidad hacia atrás salvo instrucción explícita.

Fin de la especificación.
