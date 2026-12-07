# Tasks: Sincronización de Producción, ExcelJS, Resiliencia IA y Despliegue en Cloudflare

**Feature**: `005-produccion-y-despliegue`  
**Status**: **100% Completada y Desplegada en Producción**  
**Source of Truth**: Implementación verificada en el código fuente del repositorio y documentada en [`DOCUMENTACION_APP.md`](../../DOCUMENTACION_APP.md).

---

## Phase 1: Branding Unificado y Compilación Multi-Portal

- [x] T001 Diseñar e incorporar el logotipo vectorial SVG de gimnasio (`#0F172A`, `#DC2626` y mancuerna) accesible como `/favicon.svg` en [`public/favicon.svg`](../../public/favicon.svg)
- [x] T002 Vincular `<link rel="icon">` y `<link rel="apple-touch-icon">` junto con `%VITE_APP_TITLE%` en [`index.html`](../../index.html)
- [x] T003 Configurar compilación segregada por portal (`admin`, `recepcion`, `miembro`), inyección de `VITE_PORTAL_MODE`, `VITE_APP_TITLE` y `VITE_API_URL` en [`vite.config.js`](../../vite.config.js)
- [x] T004 Añadir scripts `build:admin`, `build:recepcion`, `build:miembro` y `build:all` en [`package.json`](../../package.json)
- [x] T005 Adaptar el enrutamiento dinámico por `VITE_PORTAL_MODE`, la actualización de `document.title` y el aislamiento de sesión en [`src/App.jsx`](../../src/App.jsx) y [`src/context/AuthContext.jsx`](../../src/context/AuthContext.jsx)
- [x] T006 Centralizar la resolución entre proxy local (`/api`) y Worker remoto (`VITE_API_URL`) en `getApiUrl()` dentro de [`src/utils/api.js`](../../src/utils/api.js)

---

## Phase 2: Limpieza de Producción, Autenticación Segura y Aislamiento de Base de Datos

- [x] T007 Eliminar valores precargados, autocompletado y botones demo en [`src/pages/admin/AdminLogin.jsx`](../../src/pages/admin/AdminLogin.jsx), [`src/pages/reception/ReceptionLogin.jsx`](../../src/pages/reception/ReceptionLogin.jsx), [`src/pages/member/MemberLogin.jsx`](../../src/pages/member/MemberLogin.jsx) y [`src/pages/Login.jsx`](../../src/pages/Login.jsx)
- [x] T008 Soportar login flexible por `@username`, `username` sin `@` o `dni` con verificación `bcryptjs` y bloqueo de rol por portal en [`server/routes/auth.js`](../../server/routes/auth.js)
- [x] T009 Permitir actualización opcional de contraseña (`>= 6` caracteres, re-hasheada con `bcryptjs`) manteniendo `dni` y `@username` inmutables en [`src/components/modals/EditUserModal.jsx`](../../src/components/modals/EditUserModal.jsx), [`server/services/userService.js`](../../server/services/userService.js) y [`server/routes/users.js`](../../server/routes/users.js)
- [x] T010 Configurar SQLite `:memory:` automático bajo `NODE_ENV === 'test' || VITEST` con fixtures aislados en RAM en [`server/db.js`](../../server/db.js)
- [x] T011 Implementar reinicio limpio de producción con 6 usuarios reales (`@cmendoza`, `@preyes`, `@dquispe`, `@avega`, `@mvaldivia`, `@vtorres`) y 25 máquinas numeradas en [`server/seed.js`](../../server/seed.js)
- [x] T012 Crear exportador de esquema y datos limpios hacia [`server/d1_seed.sql`](../../server/d1_seed.sql) en [`scripts/export_d1.js`](../../scripts/export_d1.js)

---

## Phase 3: Resiliencia Multi-Modelo en "Ayuda con IA" y Visor de Rutinas en Recepción

- [x] T013 Exponer el endpoint dedicado `POST /api/miembro/ayuda-ia` manteniendo compatibilidad con `/api/asistente-ia/consultar` en [`server/routes/asistenteIa.js`](../../server/routes/asistenteIa.js)
- [x] T014 Implementar autodetección de modelos en `/v1beta/models`, cascada resiliente ante HTTP `404`/`429`/`503`, caché en memoria, timeout de 30s, zona horaria `America/Lima` y rechazo temático estricto (`RECHAZO_TEMATICO_EXACTO`) en [`server/services/asistenteIaService.js`](../../server/services/asistenteIaService.js)
- [x] T015 Conectar el chat del miembro con `POST /api/miembro/ayuda-ia` y manejo de `AbortController` de 30s en [`src/pages/member/MemberAiChat.jsx`](../../src/pages/member/MemberAiChat.jsx)
- [x] T016 Integrar el visor desplegable de solo lectura [`src/components/admin/RoutineViewer.jsx`](../../src/components/admin/RoutineViewer.jsx) dentro de [`src/pages/reception/ReceptionRoutines.jsx`](../../src/pages/reception/ReceptionRoutines.jsx)

---

## Phase 4: Exportación Ejecutiva Excel `.xlsx` Estilizada

- [x] T017 Construir el generador `buildUsersRosterWorkbook()` y `exportUsersToExcelFile()` con `exceljs` (título `#0F172A`/`#DC2626`, fila 2 congelada, formato texto `@` en DNI y Contraseña, semáforo de estado y anchos automáticos) en [`src/utils/excelExport.js`](../../src/utils/excelExport.js)
- [x] T018 Integrar el botón `EXPORTAR EXCEL` consultando hasta `10,000` registros filtrados (`reporte_usuarios_fidelidad_YYYY-MM-DD.xlsx`) en [`src/pages/admin/UserRoster.jsx`](../../src/pages/admin/UserRoster.jsx)

---

## Phase 5: Paridad Cloudflare Worker (Hono) + D1 y Despliegue Costo Cero

- [x] T019 Implementar la paridad completa de endpoints (`/api/health`, `auth`, `users`, `checkin`, `membresias`, `promociones`, `productos`, `aprobaciones`, `reportes`, `rutinas`, `alertas-coach` y `ayuda-ia`) usando Hono y Cloudflare D1 en [`worker/index.js`](../../worker/index.js)
- [x] T020 Reutilizar `calculateFidelity`, `calculateRemainingTime` y `evaluateCheckIn` desde [`server/utils/fidelity.js`](../../server/utils/fidelity.js) dentro de [`worker/index.js`](../../worker/index.js) y convertir cargas `multipart/form-data` en Base64 Data URL con purga a `'PURGADO_TRAS_APROBACION'` al aprobar
- [x] T021 Configurar `gymcore-api`, binding D1 `gymadminpro-db` y los 3 entornos Workers Static Assets (`[env.admin]`, `[env.recepcion]`, `[env.miembro]`) con `not_found_handling = "single-page-application"` en [`wrangler.toml`](../../wrangler.toml) y scripts `deploy:*` en [`package.json`](../../package.json)
- [x] T022 Desplegar y verificar en vivo las 4 URLs gratuitas (`gymcore-api.j34n.workers.dev`, `gymcore-admin.j34n.workers.dev`, `gymcore-recepcion.j34n.workers.dev`, `gymcore-miembro.j34n.workers.dev`) con `GEMINI_API_KEY` y `JWT_SECRET` cargados vía `wrangler secret`

---

## Phase 6: Pruebas Automatizadas y Documentación SDD

- [x] T023 Validar generación de `.xlsx` y preservación de formato texto en DNI con [`tests/unit/excelExport.test.js`](../../tests/unit/excelExport.test.js)
- [x] T024 Validar fallback de modelos Gemini y endpoint `/api/miembro/ayuda-ia` en [`tests/unit/asistenteIaFallback.test.js`](../../tests/unit/asistenteIaFallback.test.js) y [`tests/integration/ayudaIaApi.test.js`](../../tests/integration/ayudaIaApi.test.js)
- [x] T025 Verificar la suite completa (`npm test` → 25 suites / 84 tests aprobados) y consolidar documentación técnica e histórica en [`DOCUMENTACION_APP.md`](../../DOCUMENTACION_APP.md) y [`specs/005-produccion-y-despliegue/`](./spec.md)
