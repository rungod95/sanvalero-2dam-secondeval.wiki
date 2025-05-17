# 🌐 Endpoints de la API

Todos los endpoints devuelven respuestas en JSON y usan `/films` y `/directors` como recursos principales.

## 🎞️ Películas (`/films`)
| Método | Endpoint         | Descripción                |
|--------|------------------|----------------------------|
| GET    | /films           | Obtener todas las películas |
| GET    | /films/{id}      | Obtener película por ID     |
| POST   | /films           | Crear una nueva película    |
| PUT    | /films/{id}      | Actualizar película completa |
| PATCH  | /films/{id}      | Actualización parcial       |
| DELETE | /films/{id}      | Eliminar película           |

## 🎬 Directores (`/directors`)
| Método | Endpoint           | Descripción                  |
|--------|--------------------|------------------------------|
| GET    | /directors         | Obtener todos los directores |
| GET    | /directors/{id}    | Obtener director por ID      |
| POST   | /directors         | Crear un nuevo director      |
| PUT    | /directors/{id}    | Actualizar director completo |
| PATCH  | /directors/{id}    | Actualización parcial        |
| DELETE | /directors/{id}    | Eliminar director            |