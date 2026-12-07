# GymAdminPro — Estado de Especificaciones SDD (`specs/`)

Este índice consolida las especificaciones funcionales y técnicas de **GymAdminPro** sincronizadas con el código real en producción (Perú: moneda Soles `S/`, DNI numérico de 8 dígitos y zona horaria oficial `America/Lima`).

---

## Tabla Resumen de Features (001 – 005)

| Código | Feature | Especificación y Artefactos | Alcance Consolidado | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **001** | Usuarios, Acceso y Fidelidad Base | [`001-usuarios-y-acceso/`](./001-usuarios-y-acceso/spec.md) ([plan](./001-usuarios-y-acceso/plan.md), [tasks](./001-usuarios-y-acceso/tasks.md)) | Login segregado por rol, Check-In por DNI con semáforo táctico, padrón alfabético A–Z, cálculo de fidelidad de 8 niveles y alta de Recepción/Miembro. | **Completada y Sincronizada** |
| **002** | Membresías, Promociones y Productos POS | [`002-membresias-y-productos/`](./002-membresias-y-productos/spec.md) ([plan](./002-membresias-y-productos/plan.md), [tasks](./002-membresias-y-productos/tasks.md)) | Tarifas fijas y promociones volátiles segmentadas por nivel, renovación acumulativa por DNI, inventario maestro con costo/margen privado y venta rápida POS. | **Completada y Sincronizada** |
| **003** | Auditoría, Reportes PDF y 3 Sitios Independientes | [`003-auditoria-reportes-y-3-sitios/`](./003-auditoria-reportes-y-3-sitios/spec.md) ([plan](./003-auditoria-reportes-y-3-sitios/plan.md), [tasks](./003-auditoria-reportes-y-3-sitios/tasks.md)) | Arquitectura desacoplada en 3 portales independientes (`/admin`, `/recepcion`, `/miembro`), Dashboard Bento, Lista de Cambios con visor forense y purga de vouchers, Reporte diario PDF y purga de inactivos `>30d`. | **Completada y Sincronizada** |
| **004** | Rutinas Semanales, Llamar Coach y App Miembro | [`004-rutinas-y-app-miembro/`](./004-rutinas-y-app-miembro/spec.md) ([plan](./004-rutinas-y-app-miembro/plan.md), [tasks](./004-rutinas-y-app-miembro/tasks.md)) | Catálogo de 25 máquinas (`#01`–`#25`), constructor Drag & Drop de rutinas semanales, asignación por DNI, personalización de series/descanso, rutinas privadas, alertas en vivo *"Llamar Coach"* y asistente IA. | **Completada y Sincronizada** |
| **005** | Sincronización de Producción, ExcelJS, Resiliencia IA y Cloudflare Costo Cero | [`005-produccion-y-despliegue/`](./005-produccion-y-despliegue/spec.md) ([plan](./005-produccion-y-despliegue/plan.md), [tasks](./005-produccion-y-despliegue/tasks.md)) | Exportación ejecutiva `.xlsx` con `exceljs`, resiliencia/fallback multi-modelo Gemini y hora `America/Lima` en `/api/miembro/ayuda-ia`, limpieza de logins sin demo, semilla limpia de producción (6 usuarios reales + 25 máquinas), aislamiento `:memory:` en Vitest, `favicon.svg` unificado y despliegue en Cloudflare Workers (Hono) + D1 + Static Assets. | **Completada y Sincronizada** |

---

## Arquitectura Vigente de Producción

**GymAdminPro** opera a través de **3 sitios web independientes** conectados a una sola API central y base relacional compartida (`16` tablas en `server/schema.sql`):

- **Entorno Local (`npm run dev`)**:
  - Frontend React (`^18.3.1`) + Vite (`^5.4.14`) + Tailwind CSS (`^3.4.17`) en `http://localhost:5173`.
  - Backend Express (`^4.21.2`) + `node:sqlite` en `http://localhost:3001` sobre `server/gymcore.db` (conmuta automáticamente a `:memory:` al ejecutar `npm test`).
- **Entorno Producción Costo Cero (Cloudflare Free Tier)**:
  - **API Central + D1**: `https://gymcore-api.j34n.workers.dev` (Worker `Hono ^4.13.19` en `worker/index.js` + Cloudflare D1 `gymadminpro-db`).
  - **Sitio Administrador**: `https://gymcore-admin.j34n.workers.dev` (`VITE_PORTAL_MODE=admin`, `dist-admin/`).
  - **Sitio Recepción**: `https://gymcore-recepcion.j34n.workers.dev` (`VITE_PORTAL_MODE=recepcion`, `dist-recepcion/`).
  - **Sitio Miembro**: `https://gymcore-miembro.j34n.workers.dev` (`VITE_PORTAL_MODE=miembro`, `dist-miembro/`).

---

## Referencias Maestras

- **Reglas de Producto (Constitución v1.2.0)**: [`constitution.md`](../.specify/memory/constitution.md)
- **Memoria Técnica Operativa**: [`AGENTS.md`](../AGENTS.md)
- **Documentación Técnica Integral del Código**: [`DOCUMENTACION_APP.md`](../DOCUMENTACION_APP.md)
