# Guía de Instalación y Despliegue

Esta sección detalla cómo configurar y ejecutar el entorno de MindBalance localmente. Existen dos formas de inicializar el sistema: utilizando Docker Compose (recomendado para un despliegue unificado) o de forma manual por componentes.

---

## Método 1: Despliegue Unificado con Docker 

Docker Compose levantará automáticamente el Frontend, el Backend y la base de datos PostgreSQL, realizando la configuración de red y la inicialización de las tablas necesarias.

### Requisitos previos:
* Tener instalado [Docker](https://www.docker.com/) y [Docker Compose](https://docs.docker.com/compose/).

### Pasos para iniciar:
1. Asegúrate de tener los archivos `.env` configurados en la raíz del proyecto (puedes tomar como referencia el archivo `.env.example`).
2. Abre una terminal en la raíz del proyecto y ejecuta:
   ```bash
   docker-compose up --build