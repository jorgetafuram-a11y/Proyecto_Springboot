# Semana 4.0 - Spring Boot (Java 17)

Proyecto Spring Boot corriendo (Java 17)

Paquetes por capas creados: `controller`, `service`, `repository`, `dto` (contienen clases marcador).

Endpoint implementado:

- GET /health -> devuelve JSON con el estado de la aplicación.

Ejecutar:

Windows (wrapper):

```cmd
gradlew.bat bootRun
```

Probar /health (ejemplo de respuesta):

GET http://localhost:8080/health

Respuesta esperada (ejemplo):

{
  "status": "UP",
  "javaVersion": "17.0.x"
}

Tests:

```cmd
gradlew.bat test
```

