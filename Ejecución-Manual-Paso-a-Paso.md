# Método 2: Ejecución Manual Paso a Paso
Si prefieres ejecutar el software sin Docker, sigue estas instrucciones:

## Requisitos previos:

* [Node.js](https://nodejs.org/) (versión 18 o superior).
* [PostgreSQL](https://www.postgresql.org/) (servicio activo localmente en tu sistema).

## Paso 1: Configurar la Base de Datos

* Inicia sesión en tu servidor local de PostgreSQL.
* Crea una base de datos vacía llamada mindbalance.
* Ejecuta las sentencias contenidas en el script SQL para inicializar las tablas:
* Ubicación del script: Backend/database/init.sql

## Paso 2: Ejecutar el Backend (Servidor de API)
Navega al directorio del backend:
cd Backend

Instala las dependencias necesarias:
npm install

Configura las variables de entorno creando un archivo .env en la carpeta Backend/:
env


* PORT=3000
* DATABASE_URL=postgres://tu_usuario:tu_contraseña@localhost:5432/mindbalance
* JWT_SECRET=tu_clave_secreta_super_segura
* JWT_EXPIRES_IN=7d

Ejecuta el servidor en modo desarrollo:
npm start

El servidor estará escuchando en http://localhost:3000.


## Paso 3: Ejecutar el Frontend (Aplicación Cliente React)
Abre una nueva terminal y navega al directorio del frontend:
cd frontend


Instala las dependencias:
npm install

Inicializa el servidor de desarrollo local:
npm run dev

La aplicación se abrirá en http://localhost:5173.