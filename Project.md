# 🧱 Estructura del Proyecto

El proyecto sigue una arquitectura multicapa organizada en paquetes:

```
└── com.svalero.films
    ├── controller
    ├── domain
    ├── repository
    ├── service
    ├── exception
```

## 📂 Descripción de paquetes

- **controller**: Gestiona las peticiones REST.
- **domain**: Contiene las entidades `Film` y `Director`.
- **repository**: Interfaces JPA para acceso a datos.
- **service**: Lógica de negocio.
- **exception**: Excepciones personalizadas como `ResourceNotFoundException`.