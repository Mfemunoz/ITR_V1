
# Changelog – ITR_V1

Registro cronológico de cambios, mejoras y funcionalidades
del proyecto ITR_V1.

El historial se organiza de acuerdo con los hitos técnicos
implementados y sus respectivos commits en GitHub.

## [Unreleased]

### Pendiente
- Consolidación del informe técnico de la Entrega 3.
- Documentación comparativa de Jenkins, GitHub Actions y CircleCI.
- Consolidación de evidencias y solución de problemas.
- Preparación de la sustentación.

## [Cloud CI/CD] - 2026-12-01

### Added
- Integración continua mediante GitHub Actions.
- Pipeline de construcción de imágenes Docker y pruebas de integración.
- Integración de CircleCI para ejecutar pruebas de integración.
- Publicación automática de imágenes Docker en GitHub Container Registry (GHCR).
- Etiquetas de imagen `latest` y SHA del commit.

### Fixed
- Actualización de actions/checkout para utilizar Node.js 24.
- Corrección de la interpolación del nombre del proyecto Docker en CircleCI.

### Commits de referencia
- 0991551 – Add CI workflow for Docker integration tests.
- f0acf3e – fix: update checkout action to Node 24.
- fd4f9fc – feat: add CircleCI integration pipeline.
- a26f9aa – fix: resolve CircleCI Docker project name interpolation.
- 80bece7 – feat: publish Docker image to GHCR from CircleCI.

## [Jenkins CI] - 2026-11-16

### Added
- Integración de Jenkins para automatizar la construcción y validación.
- Infraestructura Jenkins con Docker-in-Docker.
- Pipeline de integración con pruebas de conexión a PostgreSQL.
- Ejecución automática mediante Poll SCM.

### Fixed
- Corrección de codificación UTF-8 del Jenkinsfile.
- Validación del disparador automático de Jenkins.

### Commits de referencia
- 0971a63 – Add Jenkins CI infrastructure with Docker-in-Docker.
- 439031a – Implement Jenkins CI pipeline with Docker integration tests.
- d347f26 – Fix Jenkinsfile UTF-8 encoding.
- 360dd08 – Test automatic Jenkins Poll SCM trigger.

## [Docker Integration] - 2026-11-08

### Added
- Contenerización de la aplicación mediante Docker.
- Orquestación de servicios mediante Docker Compose.
- Configuración de PostgreSQL.
- Script de pruebas de integración de base de datos.
- Configuración de inicialización de base de datos.
- Documentación técnica de Docker.

### Commits de referencia
- 4cbb1c9 – Add Docker Week 3 setup: Dockerfile.
- eb418bd – Add Docker Week 3 setup: docker-compose.yml.
- cdb1dca – Add Docker Week 3 setup: docker/init.sql.
- 6476d0f – Add Docker Week 3 setup: .dockerignore.
- 439c4c9 – Add Docker Week 3 setup: ITR_V1/check_db.py.
- 9de365c – Add Docker Week 3 setup: docker/README-DOCKER.md.

## [Initial Project] - 2026-05-20

### Added
- Creación inicial del repositorio ITR_V1.
- Incorporación de la estructura base del proyecto.

### Commit de referencia
- be54d0a – Initial commit.
