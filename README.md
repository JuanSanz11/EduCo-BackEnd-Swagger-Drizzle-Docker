# EduCo BackEnd Swagger Drizzle Docker

Este proyecto es una API backend para la gestión de cursos, desarrollada con Node.js, TypeScript, Drizzle ORM y Docker. Incluye endpoints para crear y consultar cursos, y está preparada para documentación Swagger.

## Características
- Node.js + TypeScript
- Drizzle ORM para manejo de base de datos
- Docker para despliegue y desarrollo
- Endpoints REST para cursos
- Configuración Swagger para documentación de API

## Estructura del proyecto
```
docker-compose.yml         # Configuración de contenedores Docker
drizzle.config.ts          # Configuración de Drizzle ORM
package.json               # Dependencias y scripts
server.ts                  # Entrada principal del servidor
routes/                    # Endpoints de la API
src/db/                    # Cliente y esquema de base de datos
```

## Instalación
1. Clona el repositorio:
   ```zsh
   git clone <url-del-repo>
   cd BackEnd_Swagger_Drizzle_Docker
   ```
2. Instala dependencias:
   ```zsh
   npm install
   ```
3. Inicia el proyecto con Docker:
   ```zsh
   docker-compose up --build
   ```

## Uso
- Accede a los endpoints definidos en `routes/` para gestionar cursos.
- La configuración de Swagger permite explorar y probar la API.

## Scripts útiles
- `npm run dev` — Inicia el servidor en modo desarrollo
- `docker-compose up` — Levanta el entorno completo con Docker

## Contribución
Las contribuciones son bienvenidas. Por favor, abre un issue o un pull request para sugerencias o mejoras.

## Licencia
MIT
