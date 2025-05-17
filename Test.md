# ✅ Tests

## ⚙️ Unitarios
- Implementados con **JUnit 5** y **Mockito**.
- Se testean los métodos de los servicios (`FilmService`, `DirectorService`).

## 🌐 Tests de integración
- Realizados con `@SpringBootTest` y base de datos H2.
- Casos probados:
  - 200 OK
  - 400 Bad Request
  - 404 Not Found

## 🧪 Postman
- Colección completa con pruebas para todos los endpoints.
- Incluye:
  - Tests de status, content-type, estructura de respuesta.
  - Casos KO y OK.
- Compatible con Collection Runner y Newman.