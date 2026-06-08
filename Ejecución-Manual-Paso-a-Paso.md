## Método 2: Ejecución Manual Paso a Paso
Si prefieres ejecutar el software sin Docker, sigue estas instrucciones:

# Requisitos previos:
[Node.js](https://nodejs.org/) (versión 18 o superior).
[PostgreSQL](https://www.postgresql.org/) (servicio activo localmente en tu sistema).
Paso 1: Configurar la Base de Datos
Inicia sesión en tu servidor local de PostgreSQL.
Crea una base de datos vacía llamada mindbalance.
Ejecuta las sentencias contenidas en el script SQL para inicializar las tablas:
Ubicación del script: Backend/database/init.sql
Paso 2: Ejecutar el Backend (Servidor de API)