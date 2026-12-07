# GymAdminPro — Memoria Técnica

## 1. Aplicación y Roles
**GymAdminPro** es un sistema de administración de gimnasios estructurado en 3 sitios y roles independientes:
- **(A) Sitio Administrador**: Web escritorio y móvil (`/admin`). Supervisión general, inventario maestro con costos/márgenes, tarifas y promociones, cambios y aprobaciones financieras con auditoría de comprobantes, reportes diarios PDF, exportación Excel `.xlsx`, configuración de rutinas semanales, alertas de coach y gestión de personal.
- **(B) Sitio Recepción**: Exclusivo Web escritorio (`/recepcion`). Terminal operativa de mostrador: control de acceso y check-in por DNI con semáforo, punto de venta rápido (POS), renovación de membresías con validación de pagos, asignación/consulta de rutinas y atención en vivo de alertas *"Llamar Coach"*.
- **(C) Sitio Miembro**: Exclusivo Móvil (`/miembro`). Portal del atleta: carnet digital interactivo con saldo de vigencia y nivel de fidelidad (acceso físico validado en mostrador por DNI de 8 dígitos), promociones activas, rutina física asignada con ajustes personales, rutinas privadas, botón *"Llamar Coach"* y asistente *"Ayuda con IA"*.

> **Acceso segregado y base común**: Cada sitio cuenta con su propio inicio de sesión exclusivo (sin autocompletado demo en producción) que rechaza cuentas de roles no permitidos. Los 3 sitios se conectan a la misma API central y base de datos relacional compartida (`server/gymcore.db` en local y Cloudflare D1 `gymadminpro-db` en producción) para mantener los datos sincronizados en tiempo real.
> Todo el desarrollo visual sigue fielmente los lineamientos de diseño ubicados en `stitch-referencias/`.

## 2. Stack Tecnológico y Decisiones
- **Frontend**: React (`^18.3.1`) con Vite (`^5.4.14`) y Tailwind CSS (`^3.4.17`), compilable en modo multi-portal local o en 3 bundles independientes por rol (`VITE_PORTAL_MODE=admin|recepcion|miembro`) con logotipo unificado `/favicon.svg`, reportes PDF (`jspdf` + `jspdf-autotable`) y exportación Excel `.xlsx` (`exceljs`).
- **Backend / Persistencia**: En local, API REST Express (`^4.21.2`) en Node.js con SQLite nativo (`node:sqlite` sobre `server/gymcore.db`, y `:memory:` aislado en Vitest). En producción (Costo Cero / Free Tier), Cloudflare Worker serverless con Hono (`worker/index.js`) conectado a Cloudflare D1 (`gymadminpro-db`) y Cloudflare Workers Static Assets (`wrangler.toml`).
- **Asistente IA**: Integración con Google Gemini REST API (`GEMINI_API_KEY` vía `.env` local o `wrangler secret`), con cascada automática de modelos, zona horaria `America/Lima` y restricción temática deportiva.
- **Autenticación**: Inicio de sesión desacoplado por portal que acepta `@username`, `username` o `DNI` de 8 dígitos verificados con hash `bcryptjs`, validación estricta de rol por endpoint/vista, tokens portadores (`Bearer`) y llaves aisladas en `localStorage`.
- **Lineamientos**: Simplicidad ante todo (MVP v1 sin sobreingeniería), español de Perú (moneda Soles `S/`, DNI de 8 dígitos, zona horaria `America/Lima`).

## 3. Estructura, Ejecución en Local y Despliegue
- **Instalar dependencias**: `npm install`
- **Semilla limpia de producción (SQLite local)**: `npm run db:seed` (6 usuarios reales + 25 máquinas) y `node scripts/export_d1.js` para regenerar `server/d1_seed.sql`.
- **Iniciar entorno local completo**: `npm run dev`
  - Inicia concurrentemente el servidor backend SQLite con auto-reload (`node --watch server/server.js` en `http://localhost:3001`) y el servidor frontend Vite (`http://localhost:5173`).
  - Los 3 portales operan de manera independiente a través de sus URLs y accesos dedicados:
    - **Sitio Administrador**: `http://localhost:5173/admin` (Login exclusivo para Administrador)
    - **Sitio Recepción**: `http://localhost:5173/recepcion` (Login exclusivo para Recepción)
    - **Sitio Miembro**: `http://localhost:5173/miembro` (Login exclusivo para Miembro)
    - **Selector Táctico de Portales**: `http://localhost:5173/` (Landing de selección rápida en desarrollo)
- **Ejecutar tests**: `npm test` (25 suites en SQLite `:memory:`)
- **Compilación / Build**: `npm run build` (local) y `npm run build:all` (`build:admin`, `build:recepcion`, `build:miembro` para los 3 sitios independientes).
- **Despliegue en Cloudflare Free Tier**: `npm run deploy:worker`, `npm run deploy:admin`, `npm run deploy:recepcion`, `npm run deploy:miembro`:
  - **API Worker + D1**: `https://gymcore-api.j34n.workers.dev`
  - **Sitio Administrador**: `https://gymcore-admin.j34n.workers.dev`
  - **Sitio Recepción**: `https://gymcore-recepcion.j34n.workers.dev`
  - **Sitio Miembro**: `https://gymcore-miembro.j34n.workers.dev`

## 4. Convenciones y Flujo Git
- **Ramas de trabajo**: Derivadas de `main` siguiendo la nomenclatura `NNN-nombre-feature`.
- **Regla de cierre de feature**:
Cuando te pida "cerrar la feature", ejecuta: verificar el working tree y commitear los cambios pendientes; correr tests (parar si fallan); hacer checkout de main; fusionar la rama de la feature con --no-ff y el mensaje "Merge feature NNN: <nombre>"; borrar la rama local y la rama remota correspondiente; subir main al remoto; y mostrar git log --oneline --graph -10. Si el push falla, informar el error y dejar claro qué pasos sí se completaron.

Las reglas de producto viven en `.specify/memory/constitution.md`, el estado del producto en `specs/README.md` y la referencia técnica detallada en `DOCUMENTACION_APP.md`.
