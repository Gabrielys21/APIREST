# Foro Hub API REST

Este proyecto es una API REST desarrollada con Spring Boot para gestionar tópicos en un foro, como parte del desafío final de Alura Latam.

## Funcionalidades principales
- Crear un nuevo tópico
- Listar todos los tópicos
- Consultar un tópico específico
- Actualizar un tópico
- Eliminar un tópico

## Tecnologías utilizadas
- Java 17
- Spring Boot
- Spring Data JPA
- Spring Security
- Base de datos H2 (en memoria)
- Gradle

## Estructura del proyecto
```
├── build.gradle
├── src
│   └── main
│       ├── java
│       │   ├── com.forohub
│       │   │   ├── ForoHubApplication.java
│       │   │   ├── controller
│       │   │   ├── model
│       │   │   ├── repository
│       │   │   └── config
│       └── resources
│           └── application.properties
```

## Cómo ejecutar
1. Clona el repositorio.
2. Ejecuta el proyecto con Gradle:
   ```
   ./gradlew bootRun
   ```
3. Accede a los endpoints en `http://localhost:8080/topics`.

## Notas
- La base de datos H2 es volátil y se reinicia con cada ejecución.
- La seguridad está deshabilitada para facilitar pruebas iniciales.

## Mejoras futuras
- Validaciones y manejo de errores.
- Autenticación y autorización.
- Documentación con Swagger.
- Pruebas unitarias e integración.