# Discografía

API REST Spring para administración de discografías favoritas de empleados de IPLACEX

La aplicación registra artistas y discos en `discografica-db`. La consulta `GET /api/artistas` devuelve el catálogo de artistas y `GET /api/discos` devuelve los discos.

## Despliegue

La compilación usa Java 21 y el wrapper de Gradle 8.5. Con `./gradlew bootWar` se genera `build/libs/discografia-1.war`. En Windows se usa `gradlew.bat bootWar`.

Render ejecuta el Dockerfile de la raíz. La primera etapa compila el WAR y la segunda lo inicia con OpenJDK 21 de Eclipse Temurin. La variable de entorno `MONGODB_URI` contiene la conexión privada a MongoDB Atlas. Spring toma el puerto de `PORT`, con 8080 como valor local.
