# Requisitos
Docker y Docker Compose
Node.js 22+
Git


# Despliegue
Frontend: https://mind-balance-f.vercel.app/
API Docs: https://mind-balance-f.vercel.app/api-docs

--------------------------------------------------------------------

# Instalación

git clone https://github.com/demondcn/MindBalanceF.git
cd MindBalance
cp .env.example .env
docker-compose up -d
cd frontend
npm install
npm run dev
--------------------------------------------------------------------

# Arquitectura
Frontend (React + Vite + TypeScript) → localhost:5173
  └── Proxy /api → localhost:3000
Backend (Node.js + Express) → localhost:3000
  └── PostgreSQL → localhost:5432
--------------------------------------------------------------------

# API REST
<html>
<body>
<!--StartFragment-->
Método | Ruta | Descripción
-- | -- | --
POST | /api/auth/register | Registrar usuario
POST | /api/auth/login | Iniciar sesión
POST | /api/auth/reset-password | Recuperar contraseña
GET | /api/emotion-logs | Listar registros emocionales
POST | /api/emotion-logs | Guardar check-in
DELETE | /api/emotion-logs/:id | Eliminar registro
GET | /api/habits | Listar hábitos
POST | /api/habits | Crear hábito
PUT | /api/habits/:id | Actualizar hábito
DELETE | /api/habits/:id | Eliminar hábito
GET | /api/habit-logs | Listar seguimiento
POST | /api/habit-logs | Marcar/desmarcar hábito
GET | /api/recommendations | Recomendaciones
GET | /api/dashboard | Datos del dashboard
GET | /api/profile/me | Obtener perfil
PUT | /api/profile/me | Actualizar perfil
PUT | /api/profile/me/reminders | Actualizar recordatorios
PUT | /api/profile/me/dismiss-alert | Posponer alerta

<!--EndFragment-->
</body>
</html>













