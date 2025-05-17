# ⚙️ Instalación

## Requisitos
- Java 17
- Maven
- MySQL
- PHP (servidor web como XAMPP o Apache)
- Android Studio (opcional)
- Docker (para despliegue local)
- Postman

## Backend (API Spring Boot)
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/rungod95/sanvalero-2dam-secondeval
   ```
2. Configurar conexión a MySQL (`application.properties`).
3. Ejecutar con:
   ```bash
   ./mvnw spring-boot:run
   ```

## Frontend Web (PHP)
1. Copiar los archivos PHP a un servidor local (ej. XAMPP).
2. Configurar la URL base de la API si es necesaria.

## App JavaFX
1. Importar el proyecto JavaFX.
2. Asegurarse de que la API esté levantada.
3. Ejecutar la aplicación desde el IDE.

## Enlace AWS Elastic IP
 1. http://ec2-44-218-249-120.compute-1.amazonaws.com

## Android (opcional)
1. Abrir en Android Studio.
2. Configurar permisos de Internet.
3. Ejecutar en emulador o dispositivo real.