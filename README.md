# Proyecto de Microservicios

Este es un proyecto de microservicios orquestado con Docker Compose.

## Requisitos

- Docker
- Docker Compose (generalmente incluido con Docker Desktop)

## Pasos para la Instalación y Ejecución

1.  **Clonar el Repositorio**
    ```bash
    git clone <URL_DEL_REPOSITORIO>
    cd <NOMBRE_DEL_DIRECTORIO>
    ```

2.  **Configurar las Variables de Entorno**
    El proyecto utiliza un archivo `.env` para gestionar las variables de entorno. Hemos proporcionado una plantilla para que puedas empezar.

    Copia el archivo de ejemplo:
    ```bash
    cp .env.example .env
    ```
    *Para un entorno de desarrollo local, los valores por defecto en el archivo `.env` deberían funcionar sin necesidad de cambios. Para producción, asegúrate de cambiar `JWT_SECRET` y las credenciales de la base de datos por valores seguros.*

3.  **Construir y Levantar los Contenedores**
    Este comando construirá las imágenes de cada microservicio (si no existen) y levantará todos los servicios en segundo plano (`-d`).
    ```bash
    docker compose up --build -d
    ```

4.  **Verificar que todo esté funcionando**
    Puedes ver el estado de los contenedores con:
    ```bash
    docker compose ps
    ```
    Todos los servicios deberían aparecer con el estado `Up` o `healthy`.

5.  **Detener los Servicios**
    Para detener todos los contenedores, ejecuta:
    ```bash
    docker compose down
    ```

## Sobre el front

Al acceder al puerto 80, tendras la opcion de acceder y registrarse. Credenciales por defecto del admin

**Nombre de usuario**: admin
**Contraseña**: password0109*

El admin puede gestionar todo desde su perfil: aceptar usuarios o desactivarlos

## Puertos de los Servicios

- **Frontend**: `http://localhost:80`
- **Servicio de Usuarios**: `http://localhost:3001`
- **Servicio de Productos**: `http://localhost:3002`
- **Servicio de Contratos**: `http://localhost:3003`
- **Servicio de Pagos**: `http://localhost:3004`
- **Servicio de Entregas**: `http://localhost:3005`
- **Base de Datos (MySQL)**: accesible en el puerto `3306`
