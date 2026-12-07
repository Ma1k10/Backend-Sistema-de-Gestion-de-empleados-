# Backend - Sistema de Gestión de Horarios

API REST del sistema de gestión de horarios de empleados. Construida con **Node.js + Express 5** y **Sequelize ORM** sobre **MySQL**. Gestiona usuarios, empleados, horarios, solicitudes de cambio de horario, solicitudes de empleo y notificaciones.

## Tecnologías

- **Node.js** + **Express 5** — servidor HTTP
- **Sequelize 6** — ORM / capa de acceso a datos
- **MySQL** (`mysql2`) — base de datos
- **JWT** (`jsonwebtoken`) + **bcryptjs** — autenticación y contraseñas
- **helmet**, **cors**, **express-rate-limit**, **express-validator** — seguridad
- **nodemailer** / **@sendgrid/mail** — envío de correos (recuperación de contraseña, notificaciones)
- **multer** — subida de archivos

## Requisitos previos

- Node.js >= 16
- npm
- MySQL 8.0+ (o acceso a un MySQL remoto, ej. Railway)

## Instalación

```bash
cd backend
npm install
```

## Configuración

Crear el archivo `.env` en esta carpeta (`backend/`). Ejemplo:

```env
# Servidor
NODE_ENV=development
PORT=3001

# Base de datos MySQL
DB_HOST=localhost
DB_PORT=3306
DB_NAME=sistema_horarios
DB_USER=tu_usuario
DB_PASSWORD=tu_password

# O bien una URL completa de conexión (Railway, etc.)
# MYSQL_URL=mysql://user:pass@host:port/database

# JWT
JWT_SECRET=tu_secreto_largo_y_seguro
JWT_EXPIRES_IN=7d

# Email (recuperación de contraseña / notificaciones)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=tu_email@gmail.com
EMAIL_PASS=tu_app_password

# SendGrid (alternativa / principal en producción)
SENDGRID_API_KEY=SG.xxxxx
SENDGRID_FROM_EMAIL=tu_email@gmail.com

# URLs de la aplicación
BACKEND_URL=http://localhost:3001
FRONTEND_URL=http://localhost:3000

# Seguridad
BCRYPT_ROUNDS=10
```

> **Importante:** nunca subas `.env` al repositorio.

### Base de datos

Al arrancar, el servidor:

1. Espera a que MySQL esté disponible (`wait-for-db.js`).
2. Intenta importar `sistema_horarios.sql` (`scripts/init-database.js`).
3. Ejecuta `sequelize.sync({ alter: true })` como respaldo.
4. Crea el usuario administrador por defecto si no existe.

También puedes importar el script manualmente:

```bash
mysql -u tu_usuario -p sistema_horarios < ../sistema_horarios.sql
```

## Ejecución

```bash
# Desarrollo (con recarga automática)
npm run dev

# Producción
npm start
```

El servidor queda en `http://localhost:3001`.

- API: `http://localhost:3001/api`
- Health check: `http://localhost:3001/health`
- Info de endpoints: `http://localhost:3001/api`

### Credenciales de administrador por defecto

Si la base de datos está vacía se crea automáticamente:

- **Email:** `adminexample@admin.com`
- **Password:** `admin123`

## Scripts npm

| Script | Descripción |
|---|---|
| `npm start` | Inicia el servidor (`node server.js`) |
| `npm run dev` | Inicia con `nodemon` |
| `npm run db:sync` | Sincroniza modelos con la BD |
| `npm run db:reset` | Sincroniza forzando recreación de tablas |
| `npm run db:seed` | Ejecuta el seed (`scripts/seed.js`) |

## Estructura del proyecto

```
backend/
├── server.js              # Punto de entrada: middlewares, rutas, arranque
├── config/
│   ├── database.js        # Configuración de Sequelize (MySQL)
│   ├── email.js           # Configuración de envío de correos
│   └── email_debug.js     # Utilidades de debug de email
├── middleware/
│   ├── auth.js            # JWT: authenticateToken, requireAdmin, etc.
│   ├── security.js        # helmet, CORS, rate limit, sanitización, logger
│   └── validation.js      # Validaciones con express-validator
├── models/                # Modelos Sequelize
│   ├── index.js           # Conexión y asociaciones
│   ├── User.js
│   ├── Employee.js
│   ├── Schedule.js
│   ├── ScheduleRequest.js
│   ├── EmployeeRequest.js
│   └── Notification.js
├── routes/                # Controladores de rutas
│   ├── auth.js
│   ├── employees.js
│   ├── schedules.js
│   ├── scheduleRequests.js
│   ├── employeeRequests.js
│   ├── notifications.js
│   └── users.js
├── services/
│   ├── emailService.js
│   └── emailServiceFallback.js
├── scripts/
│   ├── init-database.js   # Importa sistema_horarios.sql
│   └── seed.js
├── storage.js             # Almacenamiento de archivos (multer)
├── wait-for-db.js         # Reintenta conexión a MySQL al arrancar
└── test-connection.js     # Prueba de conexión a la BD
```

## Roles y autenticación

| Rol | Descripción |
|---|---|
| `admin` | Gestiona empleados, horarios y aprueba/rechaza solicitudes |
| `empleado` | Ve sus horarios, crea solicitudes de cambio y solicitudes de empleo |
| `solicitante` | Usuario registrado que espera aprobación para ser empleado |

La autenticación usa **JWT** enviado en el header `Authorization: Bearer <token>`. Las rutas protegidas verifican el token con `authenticateToken` y las de administración con `requireAdmin`.

## API Endpoints

### Autenticación (`/api/auth`)

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| POST | `/api/auth/register` | Registrar usuario (crea solicitante) | Público |
| POST | `/api/auth/login` | Iniciar sesión | Público |
| POST | `/api/auth/logout` | Cerrar sesión | Público |
| GET | `/api/auth/profile` | Obtener perfil | Auth |
| PUT | `/api/auth/profile` | Actualizar perfil | Auth |
| PUT | `/api/auth/change-password` | Cambiar contraseña | Auth |
| POST | `/api/auth/refresh` | Refrescar token | Público |
| POST | `/api/auth/forgot-password` | Solicitar recuperación (envía email al admin) | Público |
| POST | `/api/auth/reset-password` | Restablecer contraseña con token | Público |
| GET | `/api/auth/approve-reset/:token` | Aprobar restablecimiento | Público |
| GET | `/api/auth/reject-reset/:token` | Rechazar restablecimiento | Público |

### Empleados (`/api/employees`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/employees` | Listar empleados (admin) |
| GET | `/api/employees/:id` | Ver empleado por ID (admin) |
| POST | `/api/employees` | Crear empleado (admin) |
| PUT | `/api/employees/:id` | Actualizar empleado (admin) |
| DELETE | `/api/employees/:id` | Eliminar empleado (admin) |

### Horarios (`/api/schedules`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/schedules` | Listar horarios (admin) |
| POST | `/api/schedules` | Crear horario (admin) |
| PUT | `/api/schedules/:id` | Actualizar horario (admin) |
| DELETE | `/api/schedules/:id` | Eliminar horario (admin) |
| GET | `/api/my-schedules` | Ver mis horarios asignados (empleado) |

### Solicitudes de cambio de horario (`/api/schedule-requests`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/schedule-requests` | Listar solicitudes (admin) |
| POST | `/api/schedule-requests` | Crear solicitud (empleado) |
| PUT | `/api/schedule-requests/:id` | Aprobar/rechazar (admin) |

### Solicitudes de empleo (`/api/employee-requests`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/employee-requests` | Listar solicitudes (admin) |
| GET | `/api/employee-requests/my` | Mis solicitudes (empleado) |
| GET | `/api/employee-requests/:id` | Ver solicitud por ID (admin) |
| PUT | `/api/employee-requests/:id/approve` | Aprobar solicitud (admin) |
| PUT | `/api/employee-requests/:id/reject` | Rechazar solicitud (admin) |

### Notificaciones (`/api/notifications`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/notifications` | Mis notificaciones |
| GET | `/api/notifications/admin` | Todas las notificaciones (admin) |
| PUT | `/api/notifications/:id/read` | Marcar como leída |
| PUT | `/api/notifications/read-all` | Marcar todas como leídas |
| DELETE | `/api/notifications/:id` | Eliminar notificación |

### Utilidad

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/health` | Estado del servidor |
| GET | `/api` | Documentación de endpoints |
| GET | `/api/*` (404) | Rutas no encontradas |

## Base de datos

Tablas principales (ver `../sistema_horarios.sql`):

- **users** — usuarios del sistema (`admin`, `empleado`, `solicitante`)
- **employees** — datos de empleados vinculados a `users`
- **schedules** — horarios asignados a empleados
- **schedule_requests** — solicitudes de cambio de horario
- **employee_requests** — solicitudes de empleo / registro
- **notifications** — notificaciones internas

## Seguridad

- Helmet para headers HTTP seguros
- CORS configurable (`corsOptions`)
- Rate limiting en producción (`generalLimiter`, `authLimiter`)
- Sanitización de inputs y logger de peticiones
- Contraseñas con bcrypt (rounds configurables)
- Tokens JWT con expiración configurable
- Verificación de conexión a BD en cada request (`checkDatabaseConnection`)

## Despliegue (Railway)

El proyecto incluye `Procfile`, `railway.json` y soporte para variables de Railway (`MYSQL_URL`, `RAILWAY_PRIVATE_MYSQL_*`) en la raíz del repositorio. En producción:

```bash
npm start
```

Configurar en Railway las variables de `.env` y un servicio MySQL.

## Integración con el frontend

El frontend (Next.js, en `../../sistema-gestion-horarios/frontend`) consume esta API en `http://localhost:3001/api` mediante la variable:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

## Licencia

ISC
