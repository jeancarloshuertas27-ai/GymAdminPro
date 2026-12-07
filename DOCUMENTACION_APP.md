# GymAdminPro — Documentación Técnica Integral de la Aplicación

Este documento describe el funcionamiento real y actual de **GymAdminPro** a partir del código fuente, esquema SQL, rutas, servicios, componentes React y configuración de despliegue presentes en el repositorio.

---

## Índice

1. [Arquitectura General](#1-arquitectura-general)
2. [Base de Datos (Esquema SQL Real y Relaciones)](#2-base-de-datos-esquema-sql-real-y-relaciones)
3. [Mapa Completo de Endpoints de la API](#3-mapa-completo-de-endpoints-de-la-api)
4. [Explicación Función por Función por Portal](#4-explicación-función-por-función-por-portal)
   - [4.1 Sitio Administrador (`/admin`)](#41-sitio-administrador-admin)
   - [4.2 Sitio Recepción (`/recepcion`)](#42-sitio-recepción-recepcion)
   - [4.3 Sitio Miembro (`/miembro`)](#43-sitio-miembro-miembro)
5. [Seguridad, Variables de Entorno y Despliegue en Cloudflare](#5-seguridad-variables-de-entorno-y-despliegue-en-cloudflare)

---

## 1. Arquitectura General

### 1.1 Propósito y Modelo Multi-Portal
**GymAdminPro** es un sistema integral de gestión operativa, financiera y deportiva para gimnasios, diseñado para el contexto de Perú (moneda en Soles `S/`, DNI numérico exacto de 8 dígitos y zona horaria `America/Lima` UTC-5).

La plataforma divide la operación en **3 portales independientes por rol** que consumen una única fuente de verdad:
- **Sitio Administrador (`/admin`)**: Web de escritorio y móvil para supervisión financiera, inventario con costos/márgenes, tarifas y promociones, auditoría de pagos/transferencias, padrón maestro, reportes PDF/Excel, creación de rutinas semanales y alta de personal.
- **Sitio Recepción (`/recepcion`)**: Terminal web de escritorio para mostrador: control de acceso por DNI con semáforo, punto de venta rápido (POS) sin exposición de costos, renovación de membresías, asignación/consulta de rutinas y atención en vivo de alertas de *"Llamar Coach"*.
- **Sitio Miembro (`/miembro`)**: Aplicación web móvil para socios: carnet digital de vigencia y fidelidad, promociones personalizadas, visualización y ajuste de rutina asignada, creación de rutinas privadas, botón *"Llamar Coach"* y asistente de entrenamiento *"Ayuda con IA"*.

### 1.2 Stack Tecnológico Exacto

| Capa | Tecnología / Librería | Versión (`package.json`) | Uso Real en el Proyecto |
| :--- | :--- | :--- | :--- |
| **Frontend UI** | React + React DOM | `^18.3.1` | Construcción de los 3 portales y enrutador SPA propio (`src/App.jsx`). |
| **Bundler / Dev** | Vite + `@vitejs/plugin-react` | `^5.4.14` | Servidor local (`:5173`), proxy a `:3001` y compilación multi-sitio (`--mode`). |
| **Estilos e Íconos** | Tailwind CSS + Lucide React + Material Symbols | `^3.4.17` / `^0.475.0` | Sistema de diseño oscuro táctico, íconos vectoriales y tipografías (`Barlow Condensed`, `Chivo`, `JetBrains Mono`). |
| **Reportes Cliente** | `jspdf` + `jspdf-autotable` / `exceljs` | `^4.2.1` / `^4.4.0` | Generación en navegador del reporte diario PDF (A4) y exportación Excel `.xlsx` estilizada. |
| **Backend Local** | Node.js + Express + `cors` + `multer` | `^4.21.2` / `^1.4.5-lts.1` | API REST local (`server/server.js` en `:3001`) y carga de imágenes/vouchers en `uploads/`. |
| **BD Local** | `node:sqlite` (`DatabaseSync`) | Nativo de Node.js | Base de datos relacional local `gymcore.db` con `WAL`, `foreign_keys = ON` y `:memory:` en tests. |
| **Backend Producción** | Cloudflare Workers + Hono | `^4.13.19` | API serverless en el borde (`worker/index.js`) con soporte JSON y `multipart/form-data`. |
| **BD Producción** | Cloudflare D1 (`gymadminpro-db`) | SQLite Serverless (Free Tier) | Persistencia relacional compartida en producción mediante el binding `env.DB`. |
| **Criptografía** | `bcryptjs` | `^2.4.3` | Hash y verificación de contraseñas (`saltRounds = 10`) en Express y Cloudflare Workers. |
| **IA Generativa** | Google Gemini REST API (`v1beta`) | Modelos `gemini-*-flash` | Asistente deportivo contextualizado para socios en el Sitio Miembro. |
| **Testing** | Vitest | `^2.1.8` | 25 suites de pruebas unitarias y de integración (`vitest run --fileParallelism=false`). |

### 1.3 Estructura Real de Carpetas

```text
gymcore/
├── public/
│   └── favicon.svg                 # Logotipo vectorial común a los 3 portales
├── scripts/
│   └── export_d1.js                # Exporta schema.sql + datos de gymcore.db hacia server/d1_seed.sql
├── server/                         # Backend local Express + SQLite
│   ├── routes/                     # 11 routers Express montados en /api/*
│   │   ├── alertasCoach.js
│   │   ├── aprobaciones.js
│   │   ├── asistenteIa.js          # Expone router /api/asistente-ia y miembroAyudaIaRouter (/api/miembro)
│   │   ├── auth.js
│   │   ├── checkin.js
│   │   ├── membresias.js
│   │   ├── productos.js
│   │   ├── promociones.js
│   │   ├── reportes.js
│   │   ├── rutinas.js
│   │   └── users.js
│   ├── services/                   # Lógica de negocio y consultas SQL locales
│   │   ├── alertaCoachService.js
│   │   ├── aprobacionService.js
│   │   ├── asistenteIaService.js
│   │   ├── checkinService.js
│   │   ├── membresiaService.js
│   │   ├── productoService.js
│   │   ├── promocionService.js
│   │   ├── reporteService.js
│   │   ├── rutinaService.js
│   │   ├── userCreationService.js
│   │   └── userService.js
│   ├── utils/
│   │   ├── authMiddleware.js       # Extracción de Bearer token y guards requireAuth / requireRole
│   │   ├── fidelity.js             # Motor compartido de fidelidad, vigencia y semáforo Check-In
│   │   └── upload.js               # Configuración Multer (5 MB máx, JPG/JPEG/PNG/WEBP/PDF)
│   ├── db.js                       # Conexión DatabaseSync (gymcore.db o :memory: en test) y seed de 25 máquinas
│   ├── schema.sql                  # Definición DDL de las 16 tablas e índices
│   ├── seed.js                     # Reinicio limpio de producción (25 máquinas + 6 usuarios reales)
│   ├── d1_seed.sql                 # Script SQL generado para inicializar/reiniciar Cloudflare D1
│   └── server.js                   # Punto de entrada Express (:3001)
├── src/                            # Código fuente Frontend React
│   ├── components/
│   │   ├── admin/                  # AdminDashboard, ApprovalsList, MemberForm, ReceptionForm, PromoForm, PromoGrid, ProductMasterGrid, ReportPdfModal, RoutineBuilder, RoutineAssigner, RoutineViewer
│   │   ├── checkin/                # Numpad, SemaphoreCard, LiveFeed
│   │   ├── coach/                  # CoachAlertsBanner (sondeo en vivo cada 2s)
│   │   ├── common/                 # AdminLayout, ReceptionLayout, MemberLayout, Header, MobileHeader, Sidebar, ReceptionSidebar
│   │   ├── member/                 # MemberNav, PromoPopupModal, CallCoachModal
│   │   ├── modals/                 # AddProductModal, EditProductModal, SellProductModal, AddTimeModal, TacIdModal, EditUserModal, VoucherModal
│   │   └── reception/              # MembershipLookup
│   ├── context/
│   │   └── AuthContext.jsx         # Sesiones independientes por portal y helper authFetch
│   ├── pages/
│   │   ├── admin/                  # AdminLogin, DashboardPage, ApprovalsPage, UserRoster, MembershipPromos, ProductInventory, AddUser, RoutinesManagement
│   │   ├── reception/              # ReceptionLogin, CheckIn, MembershipOps, QuickSales, AthletesList, ReceptionRoutines
│   │   ├── member/                 # MemberLogin, MemberCard, MemberRoutine, MemberCreateRoutine, MemberAiChat
│   │   ├── PortalSelect.jsx        # Selector táctico de portales en desarrollo local (/)
│   │   └── Login.jsx               # Vista de login general de respaldo
│   ├── utils/
│   │   ├── api.js                  # Resolución dinámica de VITE_API_URL (getApiUrl)
│   │   ├── excelExport.js          # Construcción y descarga del archivo .xlsx con ExcelJS
│   │   ├── formatTime.js           # Conversión horaria estricta a America/Lima (UTC-5)
│   │   └── generateReportPdf.js    # Compilación del PDF diario A4 con jsPDF + autoTable
│   ├── App.jsx                     # Enrutador principal multi-portal basado en History API y VITE_PORTAL_MODE
│   ├── index.css                   # Tokens visuales y utilidades Tailwind
│   └── main.jsx                    # Montaje raíz de React
├── uploads/                        # Almacenamiento local de archivos en Express (ignorado en Git salvo .gitkeep)
│   ├── banners/
│   ├── photos/
│   ├── productos/
│   └── vouchers/
├── worker/
│   └── index.js                    # API completa Hono para Cloudflare Workers + D1 + fallback SPA ASSETS
├── tests/                          # Suites unitarias (tests/unit/) y de integración (tests/ y tests/integration/)
├── .env.example                    # Plantilla documentada de variables de entorno
├── index.html                      # HTML base con favicon.svg y título dinámico %VITE_APP_TITLE%
├── vite.config.js                  # Proxy local y variables por modo (admin, recepcion, miembro)
└── wrangler.toml                   # Configuración de gymcore-api, D1 y entornos de los 3 sitios en Cloudflare
```

### 1.4 Conexión entre los 3 Sitios, el Backend/Worker y la Base de Datos

El proyecto opera bajo dos topologías equivalentes sin cambiar una sola línea de los componentes:

```mermaid
flowchart LR
    subgraph Frontends["3 Sitios Independientes (React + Vite)"]
        A["Sitio Administrador<br/>(/admin | VITE_PORTAL_MODE=admin)"]
        R["Sitio Recepción<br/>(/recepcion | VITE_PORTAL_MODE=recepcion)"]
        M["Sitio Miembro<br/>(/miembro | VITE_PORTAL_MODE=miembro)"]
    end

    subgraph Local["Modo Local (npm run dev)"]
        V["Proxy Vite (:5173)<br/>/api y /uploads"] --> E["Express API (:3001)<br/>server/server.js"]
        E --> S[("SQLite Local<br/>gymcore.db (WAL)")]
        E --> U[("Disco Local<br/>uploads/*")]
    end

    subgraph Prod["Modo Producción Cloudflare (Free Tier)"]
        W["Cloudflare Worker API<br/>gymcore-api (worker/index.js)"] --> D1[("Cloudflare D1<br/>gymadminpro-db")]
    end

    A & R & M -->|"VITE_API_URL vacío (ruta relativa)"| V
    A & R & M -->|"HTTPS + CORS + Bearer Token"| W
```

1. **En entorno local (`npm run dev`)**:
   - `concurrently` levanta `node --watch server/server.js` en `http://localhost:3001` y `vite` en `http://localhost:5173`.
   - `VITE_API_URL` está vacío, por lo que `getApiUrl('/api/...')` en `src/utils/api.js` devuelve rutas relativas (`/api/...`) que el proxy de `vite.config.js` redirige a `http://localhost:3001`.
   - Al abrir `http://localhost:5173/` sin `VITE_PORTAL_MODE`, `src/App.jsx` muestra `PortalSelect.jsx` para entrar a `/admin`, `/recepcion` o `/miembro`.
   - Las imágenes subidas se guardan con `multer` en `uploads/` y Express las sirve estáticamente en `/uploads/*`.
2. **En producción en Cloudflare (`npm run build:all` + `wrangler deploy`)**:
   - `vite.config.js` compila 3 directorios aislados (`dist-admin`, `dist-recepcion`, `dist-miembro`) inyectando en cada uno su `VITE_PORTAL_MODE` (`admin`, `recepcion` o `miembro`), su `<title>` (`VITE_APP_TITLE`) y `VITE_API_URL = "https://gymcore-api.j34n.workers.dev"`.
   - Al entrar a la raíz `/` de cada dominio independiente (`gymcore-admin`, `gymcore-recepcion`, `gymcore-miembro`), `App.jsx` lee `import.meta.env.VITE_PORTAL_MODE` y renderiza directamente el login o panel exclusivo de ese rol (nunca muestra el selector multipropósito).
   - `authFetch` envía todas las peticiones HTTPS con `Authorization: Bearer uid_<id>_<timestamp>` hacia `gymcore-api`, que valida CORS multi-origen y consulta `gymadminpro-db` en Cloudflare D1.
   - En el Worker serverless (donde no existe sistema de archivos local), `parseRequestPayload(c)` en `worker/index.js` convierte archivos subidos vía `multipart/form-data` en cadenas Base64 Data URL (`data:<mime>;base64,...`) almacenadas directamente en las columnas `TEXT` de D1.
   - `worker/index.js` importa directamente `calculateFidelity`, `calculateRemainingTime` y `evaluateCheckIn` desde `server/utils/fidelity.js`, garantizando cálculos matemáticos idénticos en local y en la nube.

---

## 2. Base de Datos (Esquema SQL Real y Relaciones)

El esquema relacional definido en `server/schema.sql` consta de **16 tablas** con integridad referencial activa (`PRAGMA foreign_keys = ON;`).

### 2.1 Diagrama Entidad-Relación

```mermaid
erDiagram
    usuarios ||--o{ membresias : "tiene (CASCADE)"
    usuarios ||--o| fidelidad : "progresa (CASCADE)"
    usuarios ||--o{ checkins : "ingresa / opera (SET NULL)"
    usuarios ||--o{ solicitudes_membresia : "solicita / opera / aprueba"
    usuarios ||--o{ ventas_productos : "vende / aprueba"
    promociones ||--o{ solicitudes_membresia : "aplica (SET NULL)"
    productos ||--o{ ventas_productos : "se vende en"
    usuarios ||--o{ rutinas_plantillas : "crea (SET NULL)"
    rutinas_plantillas ||--o{ rutinas_dias : "contiene 6 días (CASCADE)"
    rutinas_dias ||--o{ rutinas_ejercicios : "incluye (CASCADE)"
    maquinas_ejercicios ||--o{ rutinas_ejercicios : "se usa en (CASCADE)"
    usuarios ||--o| miembro_rutinas_asignadas : "recibe rutina (CASCADE)"
    rutinas_plantillas ||--o{ miembro_rutinas_asignadas : "asignada en (CASCADE)"
    usuarios ||--o{ miembro_rutina_ajustes : "personaliza (CASCADE)"
    rutinas_ejercicios ||--o{ miembro_rutina_ajustes : "ajustado en (CASCADE)"
    usuarios ||--o{ miembro_rutinas_privadas : "crea privada (CASCADE)"
    usuarios ||--o{ alertas_coach : "solicita / atiende"
```

### 2.2 Catálogo Detallado de las 16 Tablas

#### 1. `usuarios`
Almacena las cuentas de los tres roles del sistema.
- **Columnas principales**:
  - `id` (`INTEGER PRIMARY KEY AUTOINCREMENT`)
  - `rol` (`TEXT NOT NULL`, `CHECK(rol IN ('ADMINISTRADOR', 'RECEPCIONISTA', 'MIEMBRO'))`)
  - `username` (`TEXT NOT NULL UNIQUE`, almacenado con prefijo `@`)
  - `password_hash` (`TEXT NOT NULL`, hash `bcrypt`)
  - `password_plain` (`TEXT`, visible únicamente para soporte desde el rol `ADMINISTRADOR`)
  - `nombres`, `apellidos` (`TEXT NOT NULL`)
  - `dni` (`TEXT NOT NULL UNIQUE`, `CHECK` exacto de 8 dígitos numéricos `[0-9]{8}`)
  - `celular` (`TEXT NOT NULL`), `celular_respaldo` (`TEXT`), `domicilio` (`TEXT`), `foto_url` (`TEXT`)
  - `created_at`, `updated_at` (`DATETIME DEFAULT CURRENT_TIMESTAMP`)
- **Índices**: `idx_usuarios_dni`, `idx_usuarios_username`, `idx_usuarios_apellidos` (`COLLATE NOCASE`).

#### 2. `membresias`
Vigencia contractual y plan activo de cada miembro.
- **Columnas principales**: `id`, `usuario_id` (`NOT NULL`), `fecha_inicio` (`DATE`), `fecha_vencimiento` (`DATE`), `anios` (`INTEGER DEFAULT 0`), `meses` (`INTEGER DEFAULT 0`), `estado` (`CHECK IN ('ACTIVO', 'POR_VENCER', 'VENCIDO')`), `tipo_pago` (`CHECK IN ('EFECTIVO', 'TRANSFERENCIA')`), `comprobante_url`, `numero_operacion`, `plan_tag` (`DEFAULT 'MEMBRESÍA ESTÁNDAR'`), `rutina_asignada` (`DEFAULT 'SIN RUTINA ASIGNADA'`), `created_at`.
- **Relación**: `usuario_id -> usuarios(id) ON DELETE CASCADE`.

#### 3. `fidelidad`
Registro 1 a 1 de antigüedad e índice de gamificación del socio.
- **Columnas principales**: `id`, `usuario_id` (`UNIQUE NOT NULL`), `fecha_inscripcion_original` (`DATE NOT NULL`), `meses_continuos` (`INTEGER DEFAULT 0`), `nivel_actual` (`CHECK IN ('NOVATO', 'PRINCIPIANTE', 'PROMEDIO', 'EN_PROGRESO', 'MUTANDO', 'MAMADO', 'DIOS_GRIEGO', 'ANIMAL')`), `ultimo_reinicio` (`DATE`), `updated_at`.
- **Relación**: `usuario_id -> usuarios(id) ON DELETE CASCADE`.

#### 4. `checkins`
Bitácora de auditoría de validaciones de ingreso en puerta/torniquete.
- **Columnas principales**: `id`, `usuario_id`, `dni_ingresado` (`TEXT NOT NULL`), `timestamp` (`DATETIME DEFAULT CURRENT_TIMESTAMP`), `resultado` (`CHECK IN ('VERDE_AUTORIZADO', 'NARANJA_AVISO', 'ROJO_DENEGADO', 'MANUAL_FORZADO')`), `operador_id`, `motivo`.
- **Relaciones**: `usuario_id -> usuarios(id) ON DELETE SET NULL`, `operador_id -> usuarios(id) ON DELETE SET NULL` (preserva historial aunque se purgue un socio).

#### 5. `promociones`
Catálogo comercial de tarifas fijas y campañas promocionales.
- **Columnas principales**: `id`, `tipo` (`CHECK IN ('TARIFA_FIJA', 'PROMOCION_VOLATIL') DEFAULT 'TARIFA_FIJA'`), `nombre` (`TEXT NOT NULL`), `duracion_valor` (`INTEGER > 0`), `duracion_unidad` (`CHECK IN ('MESES', 'DIAS')`), `precio` (`REAL >= 0`), `fecha_limite` (`DATE` opcional), `publico_objetivo` (`DEFAULT 'TODOS'`, restringido a `'TODOS'` o uno de los 8 niveles de fidelidad), `banner_url`, `activo` (`0` o `1`), `created_at`.

#### 6. `productos`
Inventario maestro de suplementos, bebidas, snacks y accesorios.
- **Columnas principales**: `id`, `sku` (`TEXT UNIQUE`), `nombre` (`TEXT NOT NULL`), `descripcion`, `precio_venta` (`REAL >= 0`), `precio_costo` (`REAL >= 0`), `stock` (`INTEGER >= 0`), `categoria` (`DEFAULT 'GENERAL'`), `imagen_url`, `activo` (`0` o `1`, para baja lógica), `created_at`, `updated_at`.

#### 7. `ventas_productos`
Transacciones de venta en mostrador o administración y su estado de conciliación.
- **Columnas principales**: `id`, `producto_id` (`NOT NULL`), `cantidad` (`INTEGER > 0`), `precio_unitario` (`REAL >= 0`), `total` (`REAL >= 0`), `metodo_pago` (`'EFECTIVO' | 'TRANSFERENCIA'`), `comprobante_url`, `operador_id`, `operador_nombre_historico` (`TEXT`), `estado` (`'PENDIENTE_APROBACION' | 'APROBADO' | 'RECHAZADO'`), `notas_rechazo`, `created_at`, `resolved_at`, `resolved_by`.
- **Relaciones**: `producto_id -> productos(id)`, `operador_id -> usuarios(id) ON DELETE SET NULL`, `resolved_by -> usuarios(id)`.

#### 8. `solicitudes_membresia`
Solicitudes de renovación/extensión de membresía sujetas a auditoría financiera.
- **Columnas principales**: `id`, `usuario_id`, `atleta_nombre_historico` (`TEXT`), `atleta_dni_historico` (`TEXT`), `promocion_id`, `dias_agregados` (`INTEGER > 0`), `monto` (`REAL >= 0`), `metodo_pago` (`'EFECTIVO' | 'TRANSFERENCIA'`), `comprobante_url`, `operador_id` (`NOT NULL`), `estado` (`'PENDIENTE_APROBACION' | 'APROBADO' | 'RECHAZADO'`), `notas_rechazo`, `created_at`, `resolved_at`, `resolved_by`.
- **Relaciones**: `usuario_id -> usuarios(id) ON DELETE SET NULL` (permite conservar la contabilidad histórica tras eliminar usuarios con >30 días de inactividad), `promocion_id -> promociones(id) ON DELETE SET NULL`, `operador_id -> usuarios(id)`, `resolved_by -> usuarios(id)`.

#### 9. `maquinas_ejercicios`
Catálogo físico numerado de las 25 estaciones/máquinas del gimnasio (`#01` a `#25`).
- **Columnas principales**: `id`, `numero_maquina` (`INTEGER UNIQUE NOT NULL`), `codigo_etiqueta` (`'#01'`..`'#25'`), `nombre`, `grupo_muscular`, `descripcion_corta`.
- **Inicialización**: `server/db.js` y `server/seed.js` garantizan de forma idempotente la existencia de las 25 máquinas oficiales.

#### 10. `rutinas_plantillas`
Cabecera de plantillas semanales oficiales creadas por el Administrador.
- **Columnas principales**: `id`, `nombre` (`TEXT NOT NULL`), `descripcion`, `created_by`, `activo` (`0` o `1`), `created_at`.
- **Relación**: `created_by -> usuarios(id) ON DELETE SET NULL`.

#### 11. `rutinas_dias`
Estructura de los 6 días entrenables por plantilla oficial.
- **Columnas principales**: `id`, `rutina_id` (`NOT NULL`), `dia_semana` (`CHECK IN ('LUNES', 'MARTES', 'MIERCOLES', 'JUEVES', 'VIERNES', 'SABADO')`), `enfoque_muscular` (`DEFAULT 'GENERAL'`, o `'REST'` si no tiene ejercicios), `orden_dia` (`1` a `6`). Restricción `UNIQUE(rutina_id, dia_semana)`.
- **Relación**: `rutina_id -> rutinas_plantillas(id) ON DELETE CASCADE`.

#### 12. `rutinas_ejercicios`
Ejercicios ordenados dentro de cada día de una plantilla oficial.
- **Columnas principales**: `id`, `rutina_dia_id` (`NOT NULL`), `maquina_id` (`NOT NULL`), `orden_secuencial` (`INTEGER > 0`), `series` (`DEFAULT 4`), `repeticiones` (`TEXT DEFAULT '8-12'`), `tiempo_descanso_segundos` (`DEFAULT 90`).
- **Relaciones**: `rutina_dia_id -> rutinas_dias(id) ON DELETE CASCADE`, `maquina_id -> maquinas_ejercicios(id) ON DELETE CASCADE`.

#### 13. `miembro_rutinas_asignadas`
Vínculo único entre un miembro y su plantilla oficial activa.
- **Columnas principales**: `id`, `usuario_id` (`INTEGER UNIQUE NOT NULL`), `rutina_id` (`NOT NULL`), `asignado_por`, `fecha_asignacion`.
- **Relaciones**: `usuario_id -> usuarios(id) ON DELETE CASCADE`, `rutina_id -> rutinas_plantillas(id) ON DELETE CASCADE`, `asignado_por -> usuarios(id) ON DELETE SET NULL`.

#### 14. `miembro_rutina_ajustes`
Sobrescrituras individuales que un miembro aplica sobre ejercicios de su rutina oficial sin afectar a otros socios.
- **Columnas principales**: `id`, `usuario_id` (`NOT NULL`), `rutina_ejercicio_id` (`NOT NULL`), `series_custom` (`INTEGER > 0`), `descanso_custom_segundos` (`INTEGER >= 0`), `updated_at`. Restricción `UNIQUE(usuario_id, rutina_ejercicio_id)`.
- **Relaciones**: `usuario_id -> usuarios(id) ON DELETE CASCADE`, `rutina_ejercicio_id -> rutinas_ejercicios(id) ON DELETE CASCADE`.

#### 15. `miembro_rutinas_privadas`
Rutinas personales creadas por el propio miembro desde su móvil (invisibles para Admin y Recepción).
- **Columnas principales**: `id`, `usuario_id` (`NOT NULL`), `nombre` (`TEXT NOT NULL`), `contenido_json` (`TEXT NOT NULL`, arreglo JSON serializado de los 6 días y sus ejercicios), `created_at`, `updated_at`.
- **Relación**: `usuario_id -> usuarios(id) ON DELETE CASCADE`.

#### 16. `alertas_coach`
Cola en tiempo real de llamados a entrenador en sala.
- **Columnas principales**: `id`, `usuario_id` (`NOT NULL`), `maquina_numero` (`TEXT NOT NULL`), `motivo` (`DEFAULT 'Asistencia en sala'`), `estado` (`CHECK IN ('PENDIENTE', 'ATENDIDA', 'CANCELADA') DEFAULT 'PENDIENTE'`), `created_at`, `atendido_por`, `atendido_at`.
- **Relaciones**: `usuario_id -> usuarios(id) ON DELETE CASCADE`, `atendido_por -> usuarios(id) ON DELETE SET NULL`.

---

## 3. Mapa Completo de Endpoints de la API

Todos los endpoints viven bajo el prefijo `/api` tanto en `server/server.js` (Express) como en `worker/index.js` (Cloudflare Worker).

> **Nota sobre permisos**: En la tabla siguiente se indica el control de acceso efectivo del sistema. En `worker/index.js` (producción) todos los endpoints operativos exigen token válido y rol explícito; en Express algunos endpoints de lectura/mostrador delegan la sanitización según `req.user?.rol`.

### 3.1 Salud y Autenticación

| Método | Ruta | Rol Permitido | Descripción Exacta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Público | Devuelve `status: "ONLINE"`, nombre del sistema, `timestamp` ISO y `uptime` (Express) o `region` Cloudflare (`cf-ipcountry`). |
| `POST` | `/api/auth/login` | Público | Autentica buscando coincidencia por `@username` (`COLLATE NOCASE`), `username` sin `@` o `dni` exacto; compara `password` con `bcrypt.compareSync`. Si se envía `portal` en el body, aplica validación de rol. Devuelve `{ token: "uid_<id>_<ts>", user }`. |
| `POST` | `/api/auth/login/admin` | Solo `ADMINISTRADOR` | Igual que `/login`, pero rechaza con `HTTP 403` cualquier cuenta cuyo rol no sea `ADMINISTRADOR`. |
| `POST` | `/api/auth/login/recepcion` | Solo `RECEPCIONISTA` | Rechaza con `HTTP 403` cualquier cuenta cuyo rol no sea `RECEPCIONISTA`. |
| `POST` | `/api/auth/login/miembro` | Solo `MIEMBRO` | Rechaza con `HTTP 403` cualquier cuenta cuyo rol no sea `MIEMBRO`. |
| `POST` | `/api/auth/logout` | Autenticado / Público | Endpoint de cierre de sesión en Express (devuelve confirmación JSON; la limpieza real del token ocurre en `AuthContext`). |
| `GET` | `/api/auth/me` | Autenticado (`Bearer`) | Valida el token portador actual y devuelve los datos básicos de `usuarios` del usuario autenticado (`HTTP 401` si no es válido). |

### 3.2 Control de Acceso (Check-In)

| Método | Ruta | Rol Permitido | Descripción Exacta |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/checkin` | `ADMINISTRADOR`, `RECEPCIONISTA` | Recibe `{ dni }` (8 dígitos). Busca socio con `rol = 'MIEMBRO'`, evalúa `evaluateCheckIn()`, inserta auditoría en `checkins`, calcula fidelidad, vigencia, asistencias del mes en curso (hora Perú) y hasta los ejercicios que le tocan hoy según su plantilla asignada. Devuelve resultado del semáforo, bloque `membresia` y objeto `atleta`. |
| `GET` | `/api/checkin/recent` | `ADMINISTRADOR`, `RECEPCIONISTA` | Devuelve los últimos 10 registros de `checkins` en orden descendente con hora, DNI, nombre del socio y resultado. |
| `POST` | `/api/checkin/force` | `ADMINISTRADOR`, `RECEPCIONISTA` | Recibe `{ dni, motivo }`. Registra en `checkins` una apertura manual con `resultado = 'MANUAL_FORZADO'` vinculada al `operador_id`. |

### 3.3 Gestión de Usuarios y Padrón

| Método | Ruta | Rol Permitido | Descripción Exacta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/users` | `ADMINISTRADOR`, `RECEPCIONISTA` | Lista paginada (`search`, `status`, `page`, `limit`) de todos los `MIEMBRO` en orden alfabético estricto `apellidos ASC`, enriquecida con días restantes, color de semáforo, nivel de fidelidad, rutina y `metrics` globales (`total`, `activos`, `porVencer`, `vencidosPurgables`, `sinRutina`, `tasaActivos`). **Oculta** `username` y `password_visible` si quien consulta no es `ADMINISTRADOR`. |
| `GET` | `/api/users/:id` | `ADMINISTRADOR`, `RECEPCIONISTA`, `MIEMBRO` (solo su propio `:id` en Worker) | Devuelve el expediente detallado del socio: datos personales, vigencia (`remaining`), escalafón (`fidelity`/`fidelidad`), plan (`membership`/`membresia`), rutina actual y bandera `canDelete` (`>30` días vencido). |
| `POST` | `/api/users` | `ADMINISTRADOR` (Recepción y Miembro), `RECEPCIONISTA` (solo Miembro) | Acepta `multipart/form-data` (`foto`, `voucher`) o JSON. Valida DNI único de 8 dígitos y `@username` único. Hashea clave con `bcrypt`. Si `tipo = 'reception'`, exige rol `ADMINISTRADOR` y guarda `celular_respaldo` y `domicilio`. Si `tipo = 'member'`, crea además `membresias` (`ACTIVO`, exige voucher si `TRANSFERENCIA`), vincula plantilla en `miembro_rutinas_asignadas` si aplica e inicializa `fidelidad` en `NOVATO`. |
| `PUT` | `/api/users/:id` | Autenticado (`Admin` / `Recepción`) | Actualiza `nombres`, `apellidos`, `celular` (y campos opcionales en Worker). Si recibe `password` no vacío (`>= 6` caracteres), recalcula `password_hash` con `bcrypt` y actualiza `password_plain`. `DNI` y `@username` son inmutables. |
| `DELETE` | `/api/users/:id/inactivo` y `/api/users/:id` | Solo `ADMINISTRADOR` | Verifica que la membresía tenga **más de 30 días de vencida** (`canDelete === true`). Si cumple, respalda nombre/DNI históricos en `solicitudes_membresia` y ejecuta `DELETE FROM usuarios WHERE id = ?` (purga física). Si no cumple, bloquea con `HTTP 400`. |

### 3.4 Productos e Inventario POS

| Método | Ruta | Rol Permitido | Descripción Exacta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/productos/ventas-turno` | `ADMINISTRADOR`, `RECEPCIONISTA` | Suma `total` y cuenta transacciones en `ventas_productos` creadas en la fecha actual cuya condición sea `estado != 'RECHAZADO'`. |
| `GET` | `/api/productos` | Todos (sanitizado por rol) | Lista productos con `activo = 1`. Para `ADMINISTRADOR` incluye `precio_costo` y calcula `margen_porcentaje`. Para `RECEPCIONISTA` elimina `precio_costo` y `margen_porcentaje`. Para `MIEMBRO` elimina costos/márgenes y además filtra productos con `stock === 0`. |
| `POST` | `/api/productos` | Solo `ADMINISTRADOR` | Crea un producto (`multipart/form-data` con campo `imagen` o JSON). Autogenera `SKU-<6 dígitos>` si no se envía SKU. |
| `PUT` | `/api/productos/:id` | Solo `ADMINISTRADOR` | Actualiza nombre, descripción, PVP, costo, stock, categoría e imagen de un producto activo. |
| `DELETE` | `/api/productos/:id` | Solo `ADMINISTRADOR` | Ejecuta **baja lógica** (`UPDATE productos SET activo = 0`) preservando la integridad de `ventas_productos` históricas. |
| `POST` | `/api/productos/vender` | `ADMINISTRADOR`, `RECEPCIONISTA` | Procesa venta (`multipart/form-data` con `comprobante` si es transferencia). Verifica stock suficiente, **descuenta preventivamente el stock** (`stock = stock - cantidad`) e inserta la venta en `ventas_productos` con `estado = 'PENDIENTE_APROBACION'` para auditoría del Administrador. Exige comprobante si es `TRANSFERENCIA` en Recepción. |

### 3.5 Tarifas y Promociones

| Método | Ruta | Rol Permitido | Descripción Exacta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/promociones/para-miembro` | Solo `MIEMBRO` | Obtiene el `nivel_actual` del socio en `fidelidad` y devuelve `{ nivel_actual, promociones }` filtrando solo promociones `activo = 1`, con `fecha_limite` vigente (según fecha de Perú) y cuyo `publico_objetivo` sea accesible por el rango del miembro (`userRank >= requiredRank`). |
| `GET` | `/api/promociones` | Todos (filtrado por rol) | Si consulta `ADMINISTRADOR` sin query param, devuelve **todas** (activas e inactivas). Si recibe `?nivel_miembro=X` (usado al renovar), filtra activas vigentes para ese nivel. Si consulta `MIEMBRO`, devuelve solo sus promos elegibles. Otros roles ven solo `activo = 1`. |
| `POST` | `/api/promociones` | Solo `ADMINISTRADOR` | Crea tarifa fija (`TARIFA_FIJA`) o campaña (`PROMOCION_VOLATIL`) con duración (`MESES`/`DIAS`), precio en Soles, público objetivo, fecha límite opcional y archivo `banner`. |
| `PATCH` | `/api/promociones/:id/archivar` | Solo `ADMINISTRADOR` | Desactiva una tarifa (`activo = 0`). |
| `PATCH` | `/api/promociones/:id/estado` | Solo `ADMINISTRADOR` | Alterna o fija `activo` (`1` o `0`) para habilitar o pausar promociones en el catálogo. |

### 3.6 Renovación de Membresías y Auditoría de Aprobaciones

| Método | Ruta | Rol Permitido | Descripción Exacta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/membresias/buscar/:dni` | `ADMINISTRADOR`, `RECEPCIONISTA` | Busca socio por DNI de 8 dígitos y retorna `{ usuario, membresia_actual }` con `dias_restantes`, `estado` (`ACTIVO`, `POR_VENCER`, `VENCIDO`), `fecha_vencimiento` y `nivel_fidelidad`. |
| `POST` | `/api/membresias/asignar` | `ADMINISTRADOR`, `RECEPCIONISTA` | Recibe `multipart/form-data` (`modo`: `'PROMO'` o `'MANUAL'`, `promocion_id` o `cantidad_tiempo`/`unidad_tiempo`, `monto`, `metodo_pago`, `comprobante`). **Caso 1 (`TRANSFERENCIA` en Recepción)**: exige voucher obligatorio, **no** suma los días todavía y crea `solicitudes_membresia` en `PENDIENTE_APROBACION`. **Caso 2 (`EFECTIVO` o Admin)**: suma los días inmediatamente sobre la vigencia actual (o desde hoy si estaba vencida) y registra `solicitudes_membresia` en `PENDIENTE_APROBACION` para arqueo de caja. |
| `GET` | `/api/aprobaciones` | Solo `ADMINISTRADOR` | Devuelve `membresias_pendientes`, `ventas_pendientes`, `resumen_hoy` (efectivo/transferencias ya aprobados hoy), `resumen_arqueo` (pendientes + aprobados) e `historial_hoy`. |
| `POST` | `/api/aprobaciones/:tipo/:id/aprobar` | Solo `ADMINISTRADOR` | `:tipo` es `membresia` o `producto`. Si es `membresia` por `TRANSFERENCIA`, aplica recién los `dias_agregados` a `membresias`. En ambos tipos, elimina el archivo físico del voucher en Express (`unlinkVoucherFile`), escribe `comprobante_url = 'PURGADO_TRAS_APROBACION'`, pasa a `estado = 'APROBADO'` y guarda `resolved_by` / `resolved_at`. |
| `POST` | `/api/aprobaciones/:tipo/:id/rechazar` | Solo `ADMINISTRADOR` | Deniega el cambio: si era `membresia` en efectivo (cuyos días ya se habían sumado preventivamente), resta `dias_agregados` de `fecha_vencimiento` y recalcula estado; si era `producto`, devuelve las unidades a `productos.stock` (`stock + cantidad`). Elimina el archivo físico del voucher y **borra físicamente la fila** (`DELETE FROM`) para que no contamine reportes financieros. |

### 3.7 Rutinas Semanales, Máquinas y Rutinas Privadas

| Método | Ruta | Rol Permitido | Descripción Exacta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/rutinas/maquinas` | `ADMINISTRADOR`, `RECEPCIONISTA`, `MIEMBRO` | Retorna las 25 máquinas ordenadas por `numero_maquina ASC`. |
| `GET` | `/api/rutinas/plantillas` | `ADMINISTRADOR`, `RECEPCIONISTA` | Retorna todas las plantillas maestras activas hidratadas con sus 6 días (`LUNES` a `SABADO`) y ejercicios ordenados. Nunca incluye rutinas privadas de socios. |
| `POST` | `/api/rutinas/plantillas` | Solo `ADMINISTRADOR` | Crea en transacción una nueva plantilla en `rutinas_plantillas`, sus 6 días en `rutinas_dias` y sus ejercicios en `rutinas_ejercicios`. |
| `PUT` | `/api/rutinas/plantillas/:id` | Solo `ADMINISTRADOR` | Actualiza nombre, descripción, días y ejercicios de una plantilla existente, y sincroniza el texto `membresias.rutina_asignada` de los miembros que la tengan activa. |
| `GET` | `/api/rutinas/buscar-atleta/:dni` | `ADMINISTRADOR`, `RECEPCIONISTA` | Localiza un `MIEMBRO` por DNI y devuelve sus datos junto con `rutina_id`, `rutina_nombre` y `rutina_etiqueta` (`"rutina: <nombre>"`). |
| `PUT` | `/api/rutinas/asignar` | `ADMINISTRADOR`, `RECEPCIONISTA` | Recibe `{ usuario_id, rutina_id }`. Ejecuta `INSERT ... ON CONFLICT(usuario_id) DO UPDATE` en `miembro_rutinas_asignadas` y sincroniza `membresias.rutina_asignada`. |
| `GET` | `/api/rutinas/mi-rutina` | Solo `MIEMBRO` | Retorna `{ rutina_asignada, rutinas_privadas }` del socio autenticado, fusionando en cada ejercicio oficial sus ajustes personalizados de `miembro_rutina_ajustes` (`series` y `tiempo_descanso_segundos`). |
| `PATCH` | `/api/rutinas/mi-rutina/ajustar-ejercicio` | Solo `MIEMBRO` | Recibe `{ rutina_ejercicio_id, series_custom, descanso_custom_segundos }` y hace upsert en `miembro_rutina_ajustes` para el socio autenticado. |
| `POST` | `/api/rutinas/privadas` | Solo `MIEMBRO` | Guarda una rutina personal de 6 días serializada en `miembro_rutinas_privadas.contenido_json`, aislada del resto de usuarios y portales. |
| `DELETE` | `/api/rutinas/privadas/:id` | Solo `MIEMBRO` | Elimina una rutina privada verificando `WHERE id = ? AND usuario_id = ?` (solo el propietario puede borrarla). |

### 3.8 Alertas "Llamar Coach", Asistente IA y Reportes

| Método | Ruta | Rol Permitido | Descripción Exacta |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/alertas-coach` | Solo `MIEMBRO` | Recibe `{ maquina_numero, motivo }`. Si el socio ya tiene una alerta `PENDIENTE`, responde `HTTP 409`. Si no, crea la alerta `PENDIENTE` en `alertas_coach`. |
| `GET` | `/api/alertas-coach/mi-alerta` | Solo `MIEMBRO` | Devuelve `{ alerta }` con la solicitud `PENDIENTE` actual del socio o `null` si ya fue atendida/cancelada. |
| `PATCH` | `/api/alertas-coach/:id/cancelar` | Solo `MIEMBRO` | Cambia a `'CANCELADA'` una alerta `PENDIENTE` perteneciente al propio socio. |
| `GET` | `/api/alertas-coach/pendientes` | `RECEPCIONISTA`, `ADMINISTRADOR` | Lista en orden FIFO (`created_at ASC`) todas las alertas `PENDIENTE` con nombre y DNI del socio, máquina y motivo. |
| `PATCH` | `/api/alertas-coach/:id/atender` | `RECEPCIONISTA`, `ADMINISTRADOR` | Marca la alerta como `'ATENDIDA'`, registrando `atendido_por` y `atendido_at`. |
| `POST` | `/api/miembro/ayuda-ia` y `/api/asistente-ia/consultar` | Solo `MIEMBRO` | Consulta al entrenador virtual con Google Gemini inyectando fecha de Perú, rutina real del socio y catálogo de 25 máquinas. |
| `GET` | `/api/reportes/dashboard` | Solo `ADMINISTRADOR` | Métricas en vivo del Bento Grid: ingresos aprobados hoy (membresías + productos), atletas activos, por vencer `<=10d`, nuevos del mes, productos con stock crítico `< 5` y últimas 4 aprobaciones pendientes. |
| `GET` | `/api/reportes/diario?fecha=YYYY-MM-DD` | Solo `ADMINISTRADOR` | Consolidado diario estructurado en 4 bloques (`bloque_a_membresias`, `bloque_b_nuevos_usuarios`, `bloque_c_productos_ganancias` con costo y ganancia neta, `bloque_d_productos_detalle` agrupado por SKU y `resumen_total`) filtrando solo operaciones con `estado = 'APROBADO'`. |

---

## 4. Explicación Función por Función por Portal

---

### 4.1 Sitio Administrador (`/admin`)

El portal administrativo utiliza `AdminLayout.jsx`, compuesto por la barra superior `Header.jsx` (reloj digital en vivo `es-PE`, indicador `SUPERADMIN / ROOT_ACCESS` y botón de cierre de sesión), el menú lateral fijo `Sidebar.jsx` con **9 módulos** y el banner global `CoachAlertsBanner.jsx` que sondea cada 2 segundos si algún socio pidió asistencia en sala.

#### A. Inicio de Sesión Exclusivo (`AdminLogin.jsx`)
- **Campos**: `Usuario` y `Contraseña` (inician completamente vacíos en producción, con botón de ojo para mostrar/ocultar clave).
- **Validación**: Llama a `login(username, password, 'admin')` -> `POST /api/auth/login/admin`. Si un recepcionista o miembro intenta ingresar sus credenciales válidas aquí, el backend responde `403` y muestra el mensaje de bloqueo de rol.

#### B. Dashboard Principal (`/admin/dashboard` — `AdminDashboard.jsx`)
- **Refresco automático**: Consulta `GET /api/reportes/dashboard` al montar y cada **15 segundos** (además del botón manual `ACTUALIZAR`).
- **Bento Grid Superior**:
  1. **Ingresos del Día (`S/`)**: Muestra el total recaudado hoy (solo transacciones `APROBADO`) y barras proporcionales dinámicas (`membPct` y `prodPct`) que comparan Membresías frente a Productos POS.
  2. **Atletas Activos**: Total de socios con membresía vigente (`fecha_vencimiento >= hoy`), conteo de socios por vencer en `<= 10 días` y nuevos miembros registrados en el mes actual.
  3. **Stock Crítico (`< 5 UNID.`)**: Número de productos activos con menos de 5 unidades, vista rápida de los más bajos y botón directo `Ver Inventario` (`/admin/productos`).
- **Sección Operativa Inferior**:
  - **Control de Acceso Inmediato**: Formulario rápido de DNI (restringido a 8 dígitos numéricos) que ejecuta `POST /api/checkin`, muestra en pantalla el semáforo (`VERDE_AUTORIZADO`, `NARANJA_AVISO` o `ROJO_DENEGADO`), nombre del atleta, plan, fecha de vencimiento y días restantes, y refresca las métricas.
  - **Transferencias por Auditar**: Contador de operaciones pendientes, lista de las 4 más recientes y botón `IR A LISTA DE CAMBIOS & APROBACIONES`.

#### C. Control de Acceso (`/admin/checkin`)
Reutiliza la terminal completa `CheckIn.jsx` (teclado numérico táctil `Numpad`, tarjeta `SemaphoreCard`, `LiveFeed` cada 5 s y expediente `TacIdModal` con privilegios de administrador).

#### D. Configurar y Manejar Rutinas (`/admin/rutinas` — `RoutinesManagement.jsx`)
Integra dos módulos conectados mediante `refreshTrigger`:
1. **Configurador Semanal Drag & Drop (`RoutineBuilder.jsx`)**:
   - **Selector superior**: Permite `+ Crear nueva rutina en blanco` o cargar cualquier plantilla existente (`Editar: <nombre>`) para modificarla.
   - **Catálogo izquierdo**: Lista las **25 máquinas numeradas** (`#01` a `#25`) con buscador en tiempo real por nombre, grupo muscular o etiqueta. Cada máquina puede **arrastrarse (Drag & Drop)** hacia un día o agregarse con el botón `+` al día seleccionado.
   - **Tablero derecho (Lunes a Sábado)**: 6 tarjetas diarias. Cada día permite elegir su enfoque muscular (`GENERAL`, `PUSH`, `PULL`, `LEGS`, `UPPER`, `LOWER`, `CORE`, `FULL BODY`; si un día se guarda con `0` ejercicios, el backend lo marca automáticamente como `'REST'`), vaciar el día completo, reordenar ejercicios con flechas arriba/abajo (`ArrowUp`/`ArrowDown`), editar parámetros (`SlidersHorizontal`) o quitar ejercicios (`X`).
   - **Modal de Ejercicio**: Al soltar o editar una máquina, abre una ventana emergente para definir **Series** (botones rápidos `3`, `4`, `5` o input `1–20`), **Repeticiones** (`6-8`, `8-12`, `10-12`, `12-15`, `15-20` o texto libre) y **Descanso en segundos** (botones `60s`, `90s`, `120s` o input `0–600`).
   - **Guardado**: El botón `Guardar rutina` / `Guardar cambios` (habilitado cuando hay al menos 1 ejercicio) solicita el nombre de la rutina y envía `POST` o `PUT` a `/api/rutinas/plantillas`. Si se edita una rutina existente, actualiza automáticamente la etiqueta `rutina_asignada` de todos los socios que la tengan asignada.
2. **Asignador de Rutinas por DNI (`RoutineAssigner.jsx`)**:
   - Busca un miembro por DNI de 8 dígitos (`GET /api/rutinas/buscar-atleta/:dni`), muestra su rutina actual (`rutina: <nombre>`) y permite asignarle o cambiarle cualquier plantilla activa mediante `PUT /api/rutinas/asignar`.

#### E. Membresías & Promociones (`/admin/membresias-promociones`) y Manejar Membresías (`/admin/membresias`)
- **`PromoForm.jsx` (Forja de Planes y Tarifas)**:
  - Selector de modalidad: `Tarifa Fija (Vigencia Continua)` (`TARIFA_FIJA`) o `Promoción Volátil (Campaña Temporal)` (`PROMOCION_VOLATIL`).
  - Validaciones: nombre obligatorio, vigencia entera (`1–1000` en `MESES` o `DIAS`), precio en Soles (`S/`), segmentación por **Nivel de Fidelidad** (`TODOS` o desde `NOVATO` hasta `ANIMAL`), fecha límite opcional y carga de imagen/banner 16:9 con previsualización en vivo.
- **`PromoGrid.jsx` (Catálogo de Promociones y Precios)**:
  - Muestra contadores de activas/inactivas. Renderiza las promociones **activas en verde esmeralda** y las **inactivas en rojo**, con botón directo `Desactivar` / `Activar` (`PATCH /api/promociones/:id/estado`).
- **`MembershipLookup.jsx` + `AddTimeModal.jsx` (Localización y Renovación)**:
  - Localiza al socio por DNI y abre el modal de asignación de tiempo, filtrando automáticamente las promociones elegibles según el nivel de fidelidad del socio (`canMemberAccessPromo`).
  - Permite elegir entre **Promoción de Catálogo** (`12 meses = 365 días`, otros meses = `meses * 30`) o **Tiempo Manual** (cantidad de meses o días e importe manual en Soles), mostrando una vista previa de los días proyectados (`actuales + nuevos`).
  - Regla de cálculo acumulativo (`calculateNewExpirationDate`): si la membresía actual vence en una fecha futura (`> hoy`), los nuevos días se suman encima de `fecha_vencimiento`; si ya venció, se suman a partir de `hoy`.

#### F. Cambios & Aprobaciones y Reporte Diario PDF (`/admin/aprobaciones` — `ApprovalsPage.jsx`)
- **Doble Columna de Auditoría (`ApprovalsList.jsx`)**:
  - Columna izquierda: **Cambios en Membresías** (`solicitudes_membresia` en `PENDIENTE_APROBACION`).
  - Columna derecha: **Venta de Productos** (`ventas_productos` en `PENDIENTE_APROBACION`).
  - Cada tarjeta muestra quién realizó la operación (`Cambiado por` / `Vendido por`), fecha y hora exacta en Perú (`formatPeruDateTime`), monto en Soles y método de pago (`EFECTIVO` o `TRANSFERENCIA`).
- **Visor Forense de Comprobantes (`VoucherModal.jsx`)**:
  - Cuando el pago fue por `TRANSFERENCIA` y tiene comprobante, habilita el botón `Ver imagen`, que abre un visor dividido con **controles de zoom (`75%` a `300%`)**, restablecimiento de escala y panel de conciliación bancaria.
- **Lógica de `ACEPTAR CAMBIO` vs `DENEGAR CAMBIO` y Purga de Fotos (Principio V)**:
  - **Al pulsar `ACEPTAR CAMBIO`**:
    1. Si es membresía por transferencia, recién acredita los días al socio. (Si era efectivo, los días ya estaban activos en puerta y aquí se concilia la caja).
    2. En Express, `unlinkVoucherFile()` **elimina físicamente del disco** el archivo de imagen del comprobante en `uploads/vouchers/`.
    3. Tanto en Express como en D1, el campo `comprobante_url` se sobrescribe con `'PURGADO_TRAS_APROBACION'` (liberando espacio y protegiendo datos bancarios) mientras el registro contable pasa a `estado = 'APROBADO'`.
  - **Al pulsar `DENEGAR CAMBIO`**:
    1. Si era membresía en efectivo (o aplicada preventivamente), resta los `dias_agregados` de `membresias.fecha_vencimiento` y recalcula si queda `ACTIVO` o `VENCIDO`.
    2. Si era venta de producto, **reintegra atómicamente el stock** (`UPDATE productos SET stock = stock + cantidad`).
    3. Purga el archivo físico del voucher y **elimina definitivamente el registro** (`DELETE FROM`) para que las operaciones rechazadas nunca alteren los reportes financieros.
- **Generador de Reporte Diario en PDF (`ReportPdfModal.jsx` + `generateReportPdf.js`)**:
  - El botón flotante inferior derecho `GENERAR REPORTE` abre un selector de fecha fiscal (`YYYY-MM-DD`), previsualiza los totales consultando `GET /api/reportes/diario?fecha=...` y descarga el documento A4 **`REPORTE YYYY-MM-DD.pdf`** con hora de emisión de Perú y 4 secciones oficiales:
    - **Resumen Ejecutivo**: Total recaudado del día, Membresías, Productos POS y Nuevos Socios.
    - **Bloque A**: Tabla detallada de pagos de membresías aprobados (Hora, Socio, DNI, Plan, Método, Monto).
    - **Bloque B**: Tabla de nuevos miembros inscritos en la fecha (Hora, Apellidos y Nombres, DNI, Celular).
    - **Bloques C y D**: Ingreso bruto por productos, **ganancia neta** (`ingresos - costo_total`) y tabla agrupada por SKU con cantidades vendidas, precio unitario y subtotal.

#### G. Usuarios & Fidelidad y Exportación Excel (`/admin/usuarios` — `UserRoster.jsx`)
- **Padrón Alfabético y Filtros**: Orden estricto `Apellidos (A → Z)`, búsqueda instantánea por apellido, nombre, DNI o `@username`, filtros por pestaña (`TODOS`, `ACTIVOS`, `POR VENCER`, `VENCIDOS`) y paginación.
- **Cálculo Matemático del Escalafón de Fidelidad (`server/utils/fidelity.js`)**:
  - Se calcula con `totalMonths = Math.floor((hoy - fecha_inscripcion_original) / 86400000) / 30.4375`.
  - **Los 8 Niveles Oficiales**:
    1. `NOVATO` (`< 1 mes`)
    2. `PRINCIPIANTE` (`1 – 3 meses`)
    3. `PROMEDIO` (`3 – 5 meses`)
    4. `EN PROGRESO` (`5 – 8 meses`)
    5. `MUTANDO` (`8 – 12 meses`)
    6. `MAMADO/A` (`1 – 2 años` / `12 – 24 meses`)
    7. `DIOS/A GRIEGO/A` (`2 – 4 años` / `24 – 48 meses`)
    8. `ANIMAL` (`> 4 años` — Nivel Apex)
  - **Regla de Penalización Automática**: Si `daysOverdue > 14` (más de 2 semanas corridas sin renovar tras vencer la membresía), el socio pierde su racha y regresa automáticamente a Nivel 1 **`NOVATO`** con `0%` de progreso.
- **Acciones por Fila**:
  - **Ver/Ocultar Contraseña**: Alterna la visualización de `password_visible` (exclusivo para soporte del Administrador).
  - **`EDITAR` (`EditUserModal.jsx`)**: Permite corregir apellidos, nombres, celular y opcionalmente definir una nueva contraseña (mínimo 6 caracteres, re-hasheada con `bcrypt`). `DNI` y `@username` aparecen bloqueados con candado.
  - **`VER MÁS` (`TacIdModal.jsx`)**: Abre el *Pasaporte Táctico de Atleta* con semáforo, barra de fidelidad, botón `IMPRIMIR CARNET` (`window.print()`) y opción de purga física si aplica.
  - **`ELIMINAR` (Purga de Inactivos >30 días)**: Permanece deshabilitado con candado salvo cuando `daysExpired > 30` (o sin membresía). Al confirmar, ejecuta `DELETE /api/users/:id/inactivo`, borrando físicamente al usuario de SQLite/D1 sin romper las tablas contables históricas.
- **Exportación Excel Estilizada (`src/utils/excelExport.js`)**:
  - El botón `EXPORTAR EXCEL` solicita hasta `10,000` registros con los filtros activos y genera en el navegador **`reporte_usuarios_fidelidad_YYYY-MM-DD.xlsx`** mediante `ExcelJS`:
    - Fila 1 combinada (`A1:H1`) con fondo oscuro `#0F172A`, texto blanco y borde inferior rojo `#DC2626`.
    - Fila 2 inmovilizada (`ySplit: 2`) con las 8 columnas: `Apellidos`, `Nombres`, `DNI`, `Usuario`, `Contraseña`, `Fidelidad`, `Estado de Membresía` y `Rutina`.
    - Formato de celda explícito de texto (`numFmt = '@'`) en `DNI` y `Contraseña` para conservar ceros iniciales, cebreado de filas, color semáforo en la columna 7 (verde/naranja/rojo) y auto-ajuste de ancho de columnas.

#### H. Inventario Maestro (`/admin/productos` — `ProductInventory.jsx`)
- **Telemetría**: Calcula en tiempo real `VALOR EN STOCK` (`sum(precio_venta * stock)`) y `SKUs DISPONIBLES`.
- **Filtros**: Por categoría (`TODOS`, `SUPLEMENTOS`, `BEBIDAS & SNACKS`, `ACCESORIOS & GEAR`) y buscador por SKU o nombre.
- **Tarjetas de Producto (`ProductMasterGrid.jsx`)**: Muestra stock, categoría, PVP y —únicamente para el Administrador— el **Costo (`S/`)** y el **Margen Bruto (`((PVP - Costo) / PVP) * 100`)**. Cuando `stock === 0`, aplica escala de grises y sello diagonal `AGOTADO // SIN STOCK DISPONIBLE`.
- **Acciones**: Barra flotante inferior derecha con `[+] AGREGAR PRODUCTOS` (`AddProductModal`), `[$] VENDER PRODUCTO` (`SellProductModal`), además de botones `EDITAR` (`EditProductModal`) y `ELIMINAR` (baja lógica `activo = 0`) en cada tarjeta.

#### I. Nuevo Usuario (`/admin/nuevo-usuario` — `AddUser.jsx`)
- El Administrador dispone de un selector superior para alternar entre:
  1. **`TIPO: RECEPCIÓN` (`ReceptionForm.jsx`)**: Registra personal de mostrador con nombres, apellidos, DNI (8 dígitos), celular principal, **celular de respaldo/emergencia** (opcional), **domicilio** (opcional), `@username`, contraseña (con botón `GENERAR SEGURA` de 12 caracteres aleatorios) y foto opcional.
  2. **`TIPO: MIEMBRO` (`MemberForm.jsx`)**: Registra un socio nuevo con foto opcional, nombres, apellidos, DNI (8 dígitos), celular, `@username`, contraseña (con generador seguro), selector de plantilla de rutina, vigencia inicial (`AÑOS` y `MESES`) y tipo de pago (`EFECTIVO` o `TRANSFERENCIA` con carga obligatoria de voucher y código de operación opcional).

---

### 4.2 Sitio Recepción (`/recepcion`)

Utiliza `ReceptionLayout.jsx` con `Header.jsx` (badge `RECEPCIONISTA // TURNO ACTIVO`), `ReceptionSidebar.jsx` (6 módulos operativos) y `CoachAlertsBanner.jsx`. Su inicio de sesión exclusivo (`ReceptionLogin.jsx`) consume `POST /api/auth/login/recepcion` y rechaza cuentas de Administradores o Miembros.

#### A. Recepción en Vivo de Alertas "Llamar Coach" (`CoachAlertsBanner.jsx`)
- Realiza polling automático cada **2 segundos** (`2000 ms`) a `GET /api/alertas-coach/pendientes`.
- Cuando uno o más miembros solicitan ayuda desde su celular, despliega en la parte superior de cualquier pantalla de Recepción (y Administración) un banner rojo pulsante con el nombre del socio, el **número/nombre de máquina** donde se encuentra y el **motivo** (`Spot / Cuidado`, `Corregir Postura`, `Duda de Rutina`).
- Al avisar al entrenador de turno y pulsar **`MARCAR COMO ATENDIDA`**, envía `PATCH /api/alertas-coach/:id/atender`, cerrando la alerta tanto en mostrador como en el móvil del socio.

#### B. Control de Acceso y Check-In por DNI (`/recepcion/checkin` — `CheckIn.jsx`)
Dividido en 3 columnas tácticas:
1. **Teclado Numérico Táctil (`Numpad.jsx`)**: Pantalla de solo lectura con contador `X / 8 DÍGITOS`, botón de retroceso (`backspace`), `LIMPIAR` y `VALIDAR` (exige exactamente 8 dígitos antes de consultar `POST /api/checkin`).
2. **Módulo de Validación y Semáforo (`SemaphoreCard.jsx`)**:
   - Evalúa `evaluateCheckIn()` en `server/utils/fidelity.js` con tres estados exactos:
     - **Verde (`VERDE_AUTORIZADO`)**: Membresía con **más de 10 días restantes** (`totalDays > 10`). Concede el acceso (`grantAccess: true`). *(Nota visual: dentro de los badges de vigencia, entre 11 y 30 días se muestra indicador preventivo ámbar/naranja, pero el pase en puerta es autorizado).*
     - **Naranja (`NARANJA_AVISO`)**: Membresía próxima a vencer con **entre 1 y 10 días restantes** (`1 <= totalDays <= 10`). **Concede el paso físico** (`grantAccess: true`) para no frenar la fila, pero despliega alerta amarilla recordando cuántos días faltan para renovar.
     - **Rojo (`ROJO_DENEGADO`)**: Membresía vencida (`totalDays <= 0`) o DNI no perteneciente a ningún `MIEMBRO`. **Bloquea el acceso** (`grantAccess: false`) y detalla el motivo exacto.
   - Muestra foto del socio (o ícono por defecto), nivel de fidelidad, vigencia restante, **hasta 3 ejercicios reales que le corresponden entrenar hoy** según el día actual en Perú (`America/Lima`), contador real de sesiones asistidas en el mes y botón `VER EXPEDIENTE` (`TacIdModal` en modo lectura, sin botón de borrado).
3. **Últimos Ingresos en Vivo (`LiveFeed.jsx`)**: Se actualiza tras cada validación y automáticamente cada **5 segundos** (`GET /api/checkin/recent`), mostrando los últimos 10 accesos con hora convertida a `America/Lima` (`formatLocalTime`).

#### C. Manejar Rutinas (`/recepcion/rutinas` — `ReceptionRoutines.jsx`)
- Incluye **`RoutineAssigner.jsx`** (buscar socio por DNI y asignarle o cambiarle una rutina oficial) y **`RoutineViewer.jsx`** (visor de **solo lectura** de todas las plantillas semanales creadas por el Administrador). Recepción no puede crear ni alterar plantillas maestras, ni ver rutinas privadas de los miembros.

#### D. Gestión de Membresías (`/recepcion/membresias` — `MembershipOps.jsx`)
- Permite buscar cualquier socio por DNI (`MembershipLookup.jsx`) y abrir `AddTimeModal.jsx` con `origen="RECEPCION"`:
  - **Pago en `EFECTIVO`**: Suma inmediatamente los días a la membresía del socio (para que pueda ingresar por el torniquete al instante) y envía el registro a `Cambios & Aprobaciones` para el arqueo de caja del Administrador.
  - **Pago por `TRANSFERENCIA`**: Exige **obligatoriamente** adjuntar foto/captura del comprobante bancario y **deja la recarga en espera** (`PENDIENTE_APROBACION`) sin sumar los días hasta que el Administrador verifique el abono en cuentas.

#### E. Venta Rápida de Productos POS (`/recepcion/productos` — `QuickSales.jsx`)
- Muestra en cabecera el indicador **`VENTAS TURNO`** (`GET /api/productos/ventas-turno`), buscador por nombre/SKU y filtros rápidos (`TODOS`, `SUPLEMENTOS`, `BEBIDAS`, `SNACKS`, `ACCESORIOS`).
- **Privacidad financiera**: El backend (`sanitizeProductForRole`) suprime `precio_costo` y `margen_porcentaje` antes de responder a Recepción. Los productos con `stock === 0` aparecen bloqueados como `AGOTADO`.
- Al pulsar `VENDER` (`SellProductModal.jsx`), valida que la cantidad no supere el stock disponible, exige foto del voucher si se elige `TRANSFERENCIA`, **reserva/descuenta el stock de inmediato** y envía la venta a `Cambios & Aprobaciones`.

#### F. Lista de Atletas (`/recepcion/atletas`) y Agregar Miembro (`/recepcion/agregar-miembro`)
- **`AthletesList.jsx`**: Padrón A-Z con métricas rápidas (`Membresías Vigentes`, `Por Vencer`, `Crítico`, `Sin Rutina Activa`), filtros por estado y botón `VER FICHA`. El backend oculta `@username` y `password_visible`, y deshabilita cualquier opción de eliminación.
- **`AddUser.jsx` en Recepción**: Detecta que el operador no es Administrador, oculta las pestañas de rol y muestra exclusivamente `MemberForm.jsx` (además el backend rechaza con `403` cualquier intento de crear usuarios `reception` sin rol `ADMINISTRADOR`).

---

### 4.3 Sitio Miembro (`/miembro`)

Diseñado con estética móvil (`MemberLayout.jsx` con marco adaptable de smartphone en escritorio, `MobileHeader.jsx` con cierre de sesión y barra inferior `MemberNav.jsx` de 4 pestañas: `Inicio`, `Mi Rutina`, `Llamar Coach`, `Ayuda IA`). Su login (`MemberLogin.jsx`) consume `POST /api/auth/login/miembro` y solo admite cuentas con rol `MIEMBRO`.

#### A. Estado de Membresía, Fidelidad y Catálogos (`MemberCard.jsx`)
Al iniciar sesión ejecuta en paralelo 4 consultas autenticadas (`/api/users/:id`, `/api/promociones/para-miembro`, `/api/productos` y `/api/rutinas/mi-rutina`):
1. **Tarjeta Principal de Vigencia**: Muestra el nombre del plan activo, el DNI del socio y una píldora con punto luminoso semáforo (`>10` días en verde, `1–10` días en ámbar, `<=0` en rojo) indicando `X DÍAS FALTANTES`.
2. **Progreso de Fidelidad**: Muestra nivel actual, meses acumulados, porcentaje hacia el siguiente rango y barra visual de los escalones (`Novato` -> `Animal`).
3. **Carrusel de Promociones Vigentes**: Muestra solo promociones activas, cuya `fecha_limite` no haya expirado en Perú y cuyo `publico_objetivo` sea igual o inferior al rango actual del socio (`TIER_ORDER` de `0` a `8`). El botón `Renovar membresía` hace scroll suave hacia esta sección.
4. **Carrusel de Productos Disponibles en Recepción**: Muestra únicamente productos activos con **`stock > 0`** y sin información de costos.

#### B. Promociones Emergentes por Sesión (`PromoPopupModal.jsx`)
- Si el socio cuenta con al menos una promoción elegible en `/api/promociones/para-miembro`, se abre automáticamente un modal promocional destacando la oferta principal, su precio en Soles y botón `Ver Ofertas` (o cierre `X`).
- **Control anti-spam por sesión**: Se controla mediante `sessionStorage` con la clave `gym_promo_popup_shown_<user.id>`. Se marca al cerrarla para no volver a interrumpir mientras navega, y `AuthContext.jsx` limpia esa clave al iniciar o cerrar sesión en el portal `miembro`.

#### C. Ver Rutina Oficial, Ajustar Ejercicios y Crear Rutinas Privadas (`MemberRoutine.jsx` y `MemberCreateRoutine.jsx`)
- **Sub-pestaña `Rutina Asignada`**:
  - Permite recorrer de `LUN` a `SÁB` los ejercicios asignados por el gimnasio (o ver aviso `DÍA DE DESCANSO / REST`).
  - Cada tarjeta de ejercicio incluye el botón **`Ajustar`**, que abre un modal para personalizar **Número de Series (`1–20`)** y **Descanso por Serie (`0–600s`)** mediante `PATCH /api/rutinas/mi-rutina/ajustar-ejercicio`. Estos cambios se guardan en `miembro_rutina_ajustes` solo para ese socio, sin modificar la plantilla maestra de los demás miembros.
- **Sub-pestaña `Mi Rutina Privada` y Creador (`MemberCreateRoutine.jsx`)**:
  - Permite al atleta armar sus propias rutinas semanales (`Lunes` a `Sábado`) buscando o arrastrando cualquiera de las 25 máquinas del gimnasio, eligiendo enfoque muscular, series, repeticiones, descansos y orden de ejercicios.
  - Se guarda mediante `POST /api/rutinas/privadas` en la tabla `miembro_rutinas_privadas` (`contenido_json`) y puede borrarse con el ícono de papelera (`DELETE /api/rutinas/privadas/:id`).
  - **Privacidad estricta**: Ningún endpoint de Administrador ni de Recepción lee `miembro_rutinas_privadas`; las rutinas personales solo son accesibles por su creador autenticado.

#### D. Botón "Llamar Coach" en Tiempo Real (`CallCoachModal.jsx`)
- Accesible tanto desde el botón principal `LLAMAR COACH A MI MÁQUINA` en el inicio como desde el ícono pulsante `Llamar Coach` en la barra inferior.
- Permite escribir la estación/máquina o tocar uno de los 4 accesos rápidos (`Máquina #08`, `#02`, `#07`, `#15`) y seleccionar el motivo (`Spot / Cuidado`, `Corregir Postura`, `Duda de Rutina`), enviando `POST /api/alertas-coach`.
- **Restricción de duplicados**: El backend rechaza con `HTTP 409` si el socio ya tiene una solicitud `PENDIENTE`.
- **Sincronización en vivo**: `MemberCard.jsx` sondea cada **2 segundos** `GET /api/alertas-coach/mi-alerta`. Mientras está pendiente, reemplaza el botón por la tarjeta `SOLICITUD EN CURSO` con opción **`Cancelar solicitud`** (`PATCH /api/alertas-coach/:id/cancelar`). Apenas Recepción o Admin pulsan *Marcar como atendida*, la tarjeta desaparece automáticamente en el celular del socio.

#### E. Funcionamiento Interno del Chat "Ayuda con IA" (`MemberAiChat.jsx`, `asistenteIaService.js` y `worker/index.js`)
- **Interfaz (`MemberAiChat.jsx`)**: Incluye 3 chips de consulta rápida, historial conversacional en pantalla y petición `POST /api/miembro/ayuda-ia` protegida con un `AbortController` de **30 segundos**.
- **Arquitectura Interna y Modelos de Google Gemini**:
  1. **En Backend Local Express (`server/services/asistenteIaService.js`)**:
     - Conecta con `https://generativelanguage.googleapis.com/v1beta/models/<modelo>:generateContent`.
     - Toma el modelo preferido de `GEMINI_MODEL` (por defecto `gemini-3.8-flash`). Si recibe HTTP `404` (modelo no existente), `429` (límite de cuota gratuita) o `503` (sobrecarga), consulta dinámicamente `GET /v1beta/models` para descubrir modelos habilitados en la cuenta y aplica una **cadena automática de fallback** de hasta 3 intentos priorizando: `gemini-3.8-flash` -> `gemini-2.5-flash-lite` -> `gemini-2.0-flash` -> `gemini-2.5-flash` -> `gemini-1.5-flash`, cacheando en memoria el modelo funcional (`cachedValidModel`).
     - Parámetros de generación: `temperature: 0.3`, `maxOutputTokens: 1024`, timeout `30 s`, enviando hasta los últimos **6 mensajes** del `historial`.
  2. **En Producción Cloudflare Worker (`worker/index.js`)**:
     - Toma `c.env.GEMINI_MODEL` (`gemini-2.5-flash` en `wrangler.toml`) y recorre en cascada `['gemini-2.5-flash', 'gemini-flash-latest', 'gemini-flash-lite-latest', 'gemini-2.5-flash-lite', 'gemini-2.0-flash']` con `temperature: 0.6`, `maxOutputTokens: 600` y timeout de `28 s`.
- **Contexto Real Inyectado Dinámicamente en `systemInstruction`**:
  - **Fecha actual de Perú**: Calculada con `timeZone: 'America/Lima'` en formato largo (`es-PE`, incluyendo día de la semana) para que cuando el socio pregunte *"¿qué me toca hoy?"*, la IA responda exactamente con los ejercicios de ese día (o indique descanso si es domingo / día `REST`).
  - **Rutina real del socio desde SQLite/D1**: Hidrata los días, enfoques, códigos de máquina, series (incluyendo ajustes personalizados del socio), repeticiones y segundos de descanso de su rutina oficial asignada (y en Express, si no tiene oficial, usa su primera rutina privada como respaldo).
  - **Catálogo físico del gimnasio**: Lista de las máquinas numeradas `#01` a `#25` con su grupo muscular para sugerir reemplazos exactos cuando una máquina está ocupada.
- **Restricciones de Dominio y Resiliencia**:
  - En Express, el prompt impone una **regla estricta de dominio**: cualquier consulta ajena al gimnasio (programación, política, matemáticas, tareas, etc.) es rechazada devolviendo exactamente: *"Solo puedo ayudarte con dudas sobre tu rutina de entrenamiento, ejercicios y máquinas del gimnasio."*
  - Si la API key es inválida (`HTTP 400/403` con `API_KEY_INVALID`), detiene los reintentos de inmediato e informa el problema de configuración; si hay saturación persistente o timeout, responde con el mensaje amigable `MENSAJE_ALTA_DEMANDA` sin exponer trazas internas.

---

## 5. Seguridad, Variables de Entorno y Despliegue en Cloudflare

### 5.1 Autenticación y Sesiones Segregadas
1. **Hash de Contraseñas**: Todas las claves se almacenan hasheadas en `usuarios.password_hash` mediante `bcryptjs` con factor de costo `10` (`bcrypt.hashSync(password, 10)`), tanto en el alta de usuarios como en `PUT /api/users/:id` y en `server/seed.js`.
2. **Tokens Portadores (`Bearer`)**: Al autenticarse, el servidor emite un token con formato `uid_<id>_<timestamp>`. Cada petición protegida lo adjunta mediante `authFetch` en la cabecera `Authorization: Bearer <token>`, y el backend verifica en cada llamada la existencia y el `rol` actual del usuario en la tabla `usuarios`.
3. **Aislamiento de Sesiones en `localStorage` (`src/context/AuthContext.jsx`)**:
   - Cada portal guarda únicamente `{ user, token, timestamp }` bajo su propia llave aislada:
     - `gym_admin_session` (Sitio Administrador)
     - `gym_recepcion_session` (Sitio Recepción)
     - `gym_miembro_session` (Sitio Miembro)
   - Nunca se guardan listas de usuarios, productos ni membresías en `localStorage` o `sessionStorage`, evitando desincronización entre vistas.

### 5.2 Aislamiento de Roles en Tres Capas
- **Capa 1 — Endpoints de Login Dedicados**: `/api/auth/login/admin`, `/api/auth/login/recepcion` y `/api/auth/login/miembro` validan estrictamente `user.rol` y rechazan con `HTTP 403` cualquier intento de ingreso cruzado.
- **Capa 2 — Enrutamiento React por Portal**: `src/App.jsx` y `AuthContext.jsx` evalúan la ruta actual y `VITE_PORTAL_MODE`, montando únicamente el layout, menú y pantallas autorizadas para ese portal.
- **Capa 3 — Autorización y Sanitización en Backend**:
  - `ADMINISTRADOR`: Acceso total a reportes, aprobaciones, purga de inactivos (`>30d`), costos/márgenes de inventario, creación de tarifas/plantillas y alta de recepcionistas.
  - `RECEPCIONISTA`: Sin acceso a `/api/aprobaciones`, `/api/reportes/*`, creación/edición/borrado de productos o tarifas, ni purga de usuarios; recibe productos sin `precio_costo` ni `margen_porcentaje` y el padrón sin `@username` ni `password_visible`.
  - `MIEMBRO`: Restringido exclusivamente a su propio expediente, promociones elegibles para su nivel, productos en stock sin costos, su rutina asignada/privadas, sus alertas de coach y el asistente IA.

### 5.3 Manejo Seguro de Variables de Entorno y `.gitignore`
Ninguna clave real se almacena en el código fuente ni en el historial de Git. El archivo `.gitignore` bloquea explícitamente `.env`, `.env.*` (excepto `!.env.example`), `*.sqlite*`, `*.db*`, `*.bak`, `uploads/*` (excepto `.gitkeep`), `dist*/` y `.wrangler/`.

| Variable | Ámbito | Propósito | Ejemplo Seguro (Sin Claves Reales) |
| :--- | :--- | :--- | :--- |
| `PORT` | Backend Express / `wrangler.toml` | Puerto HTTP del servidor local Node.js. | `3001` |
| `GEMINI_API_KEY` | `.env` local / Cloudflare Secret | Clave privada de Google AI Studio para el módulo *Ayuda con IA*. | `<TU_GEMINI_API_KEY_SECRETA>` |
| `GEMINI_MODEL` | `.env` local / `wrangler.toml` | Modelo Gemini primario antes de aplicar la cadena de fallback. | `gemini-3.8-flash` (local) / `gemini-2.5-flash` (Worker) |
| `JWT_SECRET` | Cloudflare Secret (`gymcore-api`) | Secreto reservado en el entorno seguro del Worker. | `<TU_SECRETO_DE_AUTENTICACION>` |
| `VITE_PORTAL_MODE` | Compilación Vite (`vite.config.js`) | Fija el rol exclusivo del bundle (`admin`, `recepcion` o `miembro`). | `admin` / `recepcion` / `miembro` |
| `VITE_APP_TITLE` | Compilación Vite (`index.html`) | Título inyectado en `<title>` para cada uno de los 3 sitios. | `GymAdminPro \| Administrador` |
| `VITE_API_URL` | Compilación Vite (`src/utils/api.js`) | URL base de la API en producción (vacío en local para usar proxy). | `https://gymcore-api.j34n.workers.dev` |

En Cloudflare, los secretos sensibles se cargan de forma cifrada mediante Wrangler CLI sin pasar por archivos versionados:
```bash
npx wrangler secret put GEMINI_API_KEY --name gymcore-api
npx wrangler secret put JWT_SECRET --name gymcore-api
```

### 5.4 Configuración de Despliegue en Cloudflare (Free Tier / Costo Cero)

Toda la infraestructura de producción opera dentro de la **capa gratuita (Free Tier)** de Cloudflare configurada en `wrangler.toml`, `vite.config.js` y `package.json`:

1. **Base de Datos Serverless (Cloudflare D1)**:
   - Nombre: `gymadminpro-db` (vinculada como `binding = "DB"`).
   - Para sincronizar el esquema y los datos iniciales limpios desde SQLite local hacia D1:
     ```bash
     npm run db:seed
     node scripts/export_d1.js
     npx wrangler d1 execute gymadminpro-db --local --file=server/d1_seed.sql -y
     npx wrangler d1 execute gymadminpro-db --remote --file=server/d1_seed.sql -y
     ```
2. **Backend API (`gymcore-api`)**:
   - Configurado en el bloque raíz de `wrangler.toml` (`main = "worker/index.js"`, `compatibility_flags = ["nodejs_compat"]`).
   - Incluye middleware CORS dinámico que autoriza orígenes `localhost`, `127.0.0.1`, `*.pages.dev` y `*.workers.dev`.
   - Despliegue: `npm run deploy:worker` (`wrangler deploy`).
3. **Los 3 Sitios Independientes con Cloudflare Workers Static Assets**:
   - Definidos en `wrangler.toml` mediante tres entornos dedicados (`[env.admin]`, `[env.recepcion]`, `[env.miembro]`) apuntando a `dist-admin`, `dist-recepcion` y `dist-miembro` con `not_found_handling = "single-page-application"` (lo que resuelve nativamente con `HTTP 200` cualquier ruta profunda SPA como `/admin/usuarios`, `/recepcion/atletas` o `/miembro/carnet`).
   - Compilación y despliegue completo:
     ```bash
     npm run build:all
     npm run deploy:admin      # wrangler deploy --env admin     -> gymcore-admin
     npm run deploy:recepcion  # wrangler deploy --env recepcion -> gymcore-recepcion
     npm run deploy:miembro    # wrangler deploy --env miembro   -> gymcore-miembro
     ```
4. **URLs Desplegadas**:
   - **API Central (Worker + D1)**: `https://gymcore-api.j34n.workers.dev`
   - **Sitio Administrador**: `https://gymcore-admin.j34n.workers.dev`
   - **Sitio Recepción**: `https://gymcore-recepcion.j34n.workers.dev`
   - **Sitio Miembro**: `https://gymcore-miembro.j34n.workers.dev`
