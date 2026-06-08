# Bienvenido a la Wiki de MindBalance

¡Bienvenido/a a la documentación oficial de **MindBalance**! 

MindBalance es un prototipo funcional de una aplicación web progresiva (PWA) orientada a promover el bienestar emocional y facilitar el seguimiento de micro-hábitos saludables en estudiantes universitarios. El proyecto busca dotar a los estudiantes de herramientas de autogestión emocional, visualización del progreso y alertas preventivas.

---

## Tabla de Contenidos de la Wiki

Para facilitar la navegación, la documentación se divide en las siguientes secciones:

1. [[Instalación y Despliegue]]
   *Aprende cómo poner en marcha el proyecto localmente utilizando Docker Compose o ejecutándolo de forma manual paso a paso.*
2. [[Arquitectura y Base de Datos]]
   *Conoce la estructura del sistema en capas limpia (Clean Architecture) del backend, el diseño modular del frontend en React y el modelo de datos relacional de la base de datos PostgreSQL.*
3. [[Módulos y Requisitos Funcionales]]
   *Consulta el mapa de módulos implementados en esta versión y la cobertura de los requerimientos de la entrega del MVP.*
4. [[Protocolo de Pruebas de Usabilidad]]
   *Revisa el diseño experimental y la plantilla para realizar las pruebas de usabilidad obligatorias con estudiantes reales.*

---

## Stack Tecnológico

El proyecto está diseñado bajo un esquema moderno de desacoplamiento de servicios:

* **Frontend**: React, Vite, TypeScript, Chart.js (para reportes analíticos) y soporte PWA (Service Workers y Manifest).
* **Backend**: Node.js, Express, pg (PostgreSQL Client), JWT para autenticación segura y bcrypt para hashing de contraseñas.
* **Base de Datos**: PostgreSQL 16 (Relacional).
* **Entorno de Contenedores**: Docker y Docker Compose para orquestar y automatizar el despliegue de las capas del sistema.

---

## Credenciales Demo para Pruebas

Para acceder rápidamente al prototipo funcional en la interfaz de inicio de sesión:
* **Correo**: `valentina@ibero.edu.co`
* **Contraseña**: `mindbalance123`
