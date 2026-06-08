 # Arquitectura del Sistema
Esta sección describe la estructura organizativa de MindBalance y la distribución lógica de sus módulos. El software está diseñado bajo un modelo de desacoplamiento de responsabilidades cliente-servidor.

## Arquitectura del Backend

El backend se organiza bajo una Arquitectura en Capas Limpias (Layered Architecture), asegurando que cada componente tenga una única responsabilidad bien delimitada:

Capa de Rutas (`src/routes/`): Captura las peticiones HTTP y las mapea a sus correspondientes controladores.
Capa de Controladores (`src/controllers/`): Procesa y valida los parámetros de entrada de las peticiones HTTP, delega la lógica de negocio a los servicios y retorna la respuesta HTTP estructurada.
Capa de Servicios (`src/services/`): Lógica de negocio, cálculos e indicadores, y seguridad (generación de tokens JWT, hashing con bcrypt).
Capa de Repositorios (`src/repositories/`): Acceso directo a base de datos con consultas SQL utilizando el pool de PostgreSQL.

```mermaid
flowchart TD
    client[Cliente Frontend] -->|Petición HTTP /api| router[Rutas /routes]
    router -->|Delegación| controller[Controlador /controllers]
    controller -->|Ejecución lógica de negocio| service[Servicios /services]
    service -->|Consulta de datos| repository[Repositorio /repositories]
    repository -->|pg Pool / SQL| database[(PostgreSQL)]
```




2. Arquitectura del Frontend
El frontend está estructurado como una Single Page Application (SPA) con capacidades PWA construida en React con Vite.

* Vistas y Componentes (App.tsx): Gestiona la interfaz del usuario interactiva, incluyendo gráficos y componentes dinámicos de Chart.js para el historial.
* Manejo de Estado (AuthContext.tsx): Proporciona un estado de sesión global que almacena el token JWT de forma persistente.
* Capa de Comunicación (lib/api.ts): Módulo de servicio HTTP que encapsula las peticiones fetch hacia el backend.
* Lógica Analítica (lib/insights.ts): Ejecuta operaciones locales en el cliente para calcular tendencias de riesgo y recomendaciones.


