# Feature Specification: Sincronización de Producción, ExcelJS, Resiliencia IA y Despliegue en Cloudflare (Costo Cero)

**Feature Branch**: `005-produccion-y-despliegue`  
**Created**: 2026-12-06  
**Status**: Completed & Deployed in Production  
**Input**: Consolidación de todas las mejoras post-004 implementadas en producción: exportación Excel `.xlsx` estilizada con `exceljs`, resiliencia/fallback de modelos Gemini y zona horaria `America/Lima` en "Ayuda con IA", limpieza a estado de producción (pantallas de login vacías sin autocompletado demo, aislamiento `:memory:` en pruebas y semilla limpia con 6 usuarios reales y 25 máquinas), logotipo vectorial unificado `/favicon.svg` con títulos dinámicos por portal y despliegue costo cero en Cloudflare Workers (Hono) + Cloudflare D1 + Workers Static Assets.

---

## Clarifications

### Session 2026-12-06
- **Q1: ¿Cómo evoluciona la exportación del padrón de usuarios frente a versiones anteriores?**  
  **A1**: Se reemplaza la exportación plana CSV por generación nativa en navegador de archivos **Excel `.xlsx`** estilizados mediante `exceljs` (`src/utils/excelExport.js`), manteniendo ceros iniciales en DNI/contraseña (`numFmt = '@'`), fila superior congelada y semáforo cromático por estado de membresía.
- **Q2: ¿Qué endpoint utiliza el portal miembro para "Ayuda con IA" y cómo garantiza disponibilidad ante errores de cuota o modelo?**  
  **A2**: Se formaliza `POST /api/miembro/ayuda-ia` (manteniendo compatibilidad con `POST /api/asistente-ia/consultar`), con autodetección de modelos disponibles (`v1beta/models`), cascada automática de fallback ante respuestas `404`, `429` o `503`, timeout de 30 segundos, inyección obligatoria de fecha/hora oficial de Perú (`America/Lima`) y rechazo temático estricto ante consultas ajenas al gimnasio.
- **Q3: ¿Qué define el estado limpio de producción en frontend, base de datos y pruebas?**  
  **A3**: Los formularios de inicio de sesión de los 3 sitios arrancan 100% vacíos sin valores precargados ni botones demo; las pruebas automatizadas (`Vitest`) operan en SQLite `:memory:` sin tocar `server/gymcore.db`; y `server/seed.js` / `server/d1_seed.sql` reinician el sistema con exactamente **6 usuarios reales** (`@cmendoza`, `@preyes`, `@dquispe`, `@avega`, `@mvaldivia`, `@vtorres`) y **25 máquinas numeradas (`#01`–`#25`)**, sin productos, promociones ni movimientos ficticios.
- **Q4: ¿Cuál es la arquitectura final de despliegue en la nube con costo cero?**  
  **A4**: 4 Workers en Cloudflare Free Tier configurados en `wrangler.toml`: `gymcore-api` (API Hono en `worker/index.js` vinculada a Cloudflare D1 `gymadminpro-db`) y 3 sitios independientes con Cloudflare Workers Static Assets (`gymcore-admin`, `gymcore-recepcion`, `gymcore-miembro`, `not_found_handling = "single-page-application"`).

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Despliegue Multi-Sitio Costo Cero en Cloudflare Workers + D1 y Sincronización Total (Priority: P1)

**Como** propietario y administrador de GymAdminPro,  
**quiero** que los 3 sitios web independientes (Administrador, Recepción y Miembro) operen en URLs públicas dedicadas bajo la capa gratuita de Cloudflare conectados a una misma API y base de datos compartida,  
**para** gestionar el gimnasio en producción desde cualquier PC o celular con costo `$0/mes` y paridad total frente al entorno local.

- **Por qué esta prioridad**: Es la base de operación productiva en la nube sin costo recurrente ni desincronización entre portales.
- **Prueba Independiente**: Abrir `https://gymcore-admin.j34n.workers.dev`, `https://gymcore-recepcion.j34n.workers.dev` y `https://gymcore-miembro.j34n.workers.dev`, iniciar sesión según el rol de cada sitio, registrar una operación en uno y reflejarla inmediatamente en los otros dos mediante `https://gymcore-api.j34n.workers.dev` y Cloudflare D1 (`gymadminpro-db`).

**Acceptance Scenarios**:
1. **Given** los 3 sitios compilados mediante `npm run build:all` con `VITE_PORTAL_MODE` (`admin`, `recepcion`, `miembro`) y `VITE_API_URL`, **When** un usuario accede a la raíz `/` o a una ruta profunda (ej. `/admin/usuarios`, `/recepcion/atletas`, `/miembro/rutina`), **Then** Cloudflare Workers Static Assets (`not_found_handling = "single-page-application"`) resuelve con `HTTP 200` y monta exclusivamente el portal de ese rol sin mostrar `PortalSelect`.
2. **Given** el backend serverless `worker/index.js` con Hono conectado a `env.DB` (`gymadminpro-db`), **When** recibe peticiones `GET`/`POST`/`PUT`/`PATCH`/`DELETE` desde cualquiera de los dominios autorizados (`*.workers.dev`, `*.pages.dev`, `localhost`), **Then** valida cabeceras CORS, autentica tokens `Bearer` contra la tabla `usuarios`, comparte los cálculos matemáticos de `server/utils/fidelity.js` y ejecuta las mismas reglas de negocio que Express + SQLite local.
3. **Given** una carga de imagen o comprobante (`multipart/form-data`) desde producción donde no existe disco local, **When** el usuario envía una foto, banner, producto o voucher bancario (`<= 5 MB`), **Then** `parseRequestPayload()` en `worker/index.js` lo convierte a Data URL Base64 en D1 y, al aprobar el cambio en `Cambios & Aprobaciones`, sobrescribe `comprobante_url = 'PURGADO_TRAS_APROBACION'` (Principio V).

---

### User Story 2 - Limpieza de Producción, Login sin Demo, Contraseñas Seguras y Aislamiento de Tests (Priority: P1)

**Como** responsable técnico y operador de seguridad del gimnasio,  
**quiero** que ningún formulario de acceso precargue cuentas de prueba, que los inicios de sesión y ediciones validen claves hasheadas reales de forma flexible y que la suite de pruebas nunca contamine la base de datos operativa,  
**para** operar el sistema en producción sin brechas ni datos ficticios.

- **Por qué esta prioridad**: Evita exposición de accesos demo, errores de autenticación por desfase de hashes y corrupción accidental de datos reales al correr pruebas.
- **Prueba Independiente**: Abrir las pantallas de login de Admin, Recepción y Miembro comprobando inputs vacíos; iniciar sesión indistintamente con `@username`, `username` sin `@` o `dni` de 8 dígitos; ejecutar `npm test` y verificar que `server/gymcore.db` conserva intactos los 6 usuarios reales y 25 máquinas de `server/seed.js`.

**Acceptance Scenarios**:
1. **Given** las pantallas `AdminLogin.jsx`, `ReceptionLogin.jsx`, `MemberLogin.jsx` y `Login.jsx`, **When** se renderizan en navegador, **Then** los campos `Usuario` y `Contraseña` aparecen vacíos y sin botones de autocompletado o cambio de usuario demo.
2. **Given** un usuario registrado con contraseña hasheada mediante `bcryptjs` (`saltRounds = 10`), **When** inicia sesión ingresando `@username`, `username` (insensible a mayúsculas) o su `dni` exacto de 8 dígitos en `POST /api/auth/login/:portal`, **Then** el backend valida el hash y la correspondencia exacta de `rol` (`403` si pertenece a otro portal).
3. **Given** el modal `EditUserModal.jsx` en Sitio Administrador, **When** el administrador ingresa una nueva contraseña opcional de al menos 6 caracteres, **Then** `PUT /api/users/:id` la re-hashea con `bcryptjs`, actualiza `password_plain` y mantiene `dni` y `@username` bloqueados como inmutables.
4. **Given** la ejecución de `npm test`, **When** Vitest define `NODE_ENV === 'test'` o `VITEST`, **Then** `server/db.js` abre SQLite exclusivamente en `:memory:` y carga fixtures temporales en RAM sin modificar `server/gymcore.db`, mientras `npm run db:seed` y `scripts/export_d1.js` generan el estado limpio oficial (6 usuarios reales y 25 máquinas).

---

### User Story 3 - Resiliencia Multi-Modelo y Zona Horaria Perú en "Ayuda con IA" (Priority: P1)

**Como** miembro del gimnasio que consulta al asistente virtual desde su celular,  
**quiero** que "Ayuda con IA" responda de forma confiable aun si un modelo Gemini sufre saturación o cambia de versión, reconociendo la fecha y día exacto de Perú,  
**para** obtener orientación precisa sobre mi rutina diaria sin interrupciones ni respuestas fuera de tema.

- **Por qué esta prioridad**: Elimina caídas por errores transitorios (`404`/`429`/`503`) de la API gratuita de Google Gemini y evita desfasajes horarios UTC en los días de rutina.
- **Prueba Independiente**: Enviar preguntas desde `MemberAiChat.jsx` hacia `POST /api/miembro/ayuda-ia`, verificar en pruebas unitarias la rotación automática ante `404`/`429`/`503`, validar la respuesta contextualizada al día actual en `America/Lima` y confirmar el rechazo exacto de preguntas no deportivas.

**Acceptance Scenarios**:
1. **Given** una consulta autenticada del socio a `POST /api/miembro/ayuda-ia`, **When** el modelo configurado en `GEMINI_MODEL` responde `404`, `429` o `503`, **Then** `asistenteIaService.js` descubre modelos activos en `/v1beta/models` y recorre en cascada los modelos alternativos (`gemini-3.8-flash` → `gemini-2.5-flash-lite` → `gemini-2.0-flash` → `gemini-2.5-flash` → `gemini-1.5-flash` en Express; cascada Flash en `worker/index.js`) dentro de un timeout de 30s (`28s` en Worker).
2. **Given** la construcción del `systemInstruction` en backend y Worker, **When** se genera el contexto del socio, **Then** inyecta la fecha/día actual calculada en zona horaria oficial **`America/Lima`**, la rutina real asignada del socio (incluyendo ajustes personalizados o primera rutina privada en Express) y las 25 máquinas disponibles.
3. **Given** una consulta ajena al entrenamiento, ejercicios, máquinas o nutrición deportiva (por ejemplo programación, matemáticas o política), **When** el asistente evalúa la pregunta, **Then** devuelve exactamente el mensaje de rechazo temático configurado (`RECHAZO_TEMATICO_EXACTO`), sin exponer trazas internas ni errores de API key al usuario final.

---

### User Story 4 - Exportación Ejecutiva Excel `.xlsx` Estilizada del Padrón y Fidelidad (Priority: P2)

**Como** administrador del gimnasio,  
**quiero** descargar el padrón filtrado de socios y su escalafón de fidelidad en un archivo Excel `.xlsx` con formato ejecutivo legible directamente sin importar columnas ni perder ceros en los DNI,  
**para** archivar o compartir listados administrativos profesionales desde el navegador.

- **Por qué esta prioridad**: Reemplaza el CSV plano que corrompía ceros iniciales del DNI peruano en Excel y entrega formato corporativo inmediato.
- **Prueba Independiente**: Pulsar `EXPORTAR EXCEL` en `/admin/usuarios`, abrir `reporte_usuarios_fidelidad_YYYY-MM-DD.xlsx` y validar la ejecución de `tests/unit/excelExport.test.js`.

**Acceptance Scenarios**:
1. **Given** el padrón de atletas en `UserRoster.jsx`, **When** el Administrador pulsa `EXPORTAR EXCEL`, **Then** consulta `GET /api/users?limit=10000` respetando los filtros activos (`search`, `status`) y genera `reporte_usuarios_fidelidad_YYYY-MM-DD.xlsx` mediante `buildUsersRosterWorkbook()` en `src/utils/excelExport.js`.
2. **Given** el libro generado con `exceljs`, **When** se inspecciona su estructura y estilos, **Then** contiene una fila de título combinada (`A1:H1`) con fondo `#0F172A` y borde rojo `#DC2626`, fila 2 congelada (`ySplit: 2`) con las 8 columnas (`Apellidos`, `Nombres`, `DNI`, `Usuario`, `Contraseña`, `Fidelidad`, `Estado de Membresía`, `Rutina`), formato de texto `@` explícito en DNI y Contraseña, y semáforo cromático en estado de membresía.

---

### User Story 5 - Identidad Visual de Pestaña (`favicon.svg`), Títulos Dinámicos y Visor de Rutinas en Recepción (Priority: P2)

**Como** usuario de cualquiera de los 3 sitios (Administrador, Recepción o Miembro),  
**quiero** identificar inmediatamente cada pestaña o acceso directo en celular mediante el logotipo personalizado de GymAdminPro y su título descriptivo por portal,  
**para** distinguir visualmente cada ambiente de trabajo en escritorio y móvil.

- **Por qué esta prioridad**: Mejora la usabilidad diaria multi-pestaña y permite anclar el Sitio Miembro como acceso directo en iOS/Android con ícono propio.
- **Prueba Independiente**: Compilar con `npm run build:all`, verificar la presencia de `favicon.svg` en `dist-admin/`, `dist-recepcion/` y `dist-miembro/`, abrir cada sitio en el navegador y comprobar ícono y `<title>`, además de validar `RoutineViewer.jsx` en `/recepcion/rutinas`.

**Acceptance Scenarios**:
1. **Given** `public/favicon.svg` (fondo `#0F172A`, borde/discos `#DC2626` y barra blanca centrada), **When** Vite compila la aplicación mediante `index.html`, **Then** incluye `<link rel="icon" type="image/svg+xml" href="/favicon.svg" />` y `<link rel="apple-touch-icon" href="/favicon.svg" />`, copiando `favicon.svg` en la raíz de todos los bundles `dist*`.
2. **Given** la configuración de `vite.config.js` y la navegación en `src/App.jsx`, **When** se carga cada portal independiente, **Then** asigna dinámicamente `<title>` a `GymAdminPro | Administrador`, `GymAdminPro | Recepción` o `GymAdminPro | Miembro`.
3. **Given** un recepcionista en `/recepcion/rutinas` (`ReceptionRoutines.jsx`), **When** necesita consultar los ejercicios de una plantilla oficial antes de asignarla, **Then** puede expandir el componente de solo lectura `RoutineViewer.jsx` sin acceso a edición o creación de plantillas.

---

### Edge Cases

- **Errores de API Key Gemini**: Ante `HTTP 400/403` con `API_KEY_INVALID`, el servicio detiene de inmediato la cascada de modelos sin consumir cuota intentando modelos alternativos y devuelve `HTTP 502` controlado.
- **Rutas SPA directas en producción**: Acceder directamente por URL a `/admin/aprobaciones` o recargar `/miembro/rutina` no debe devolver `404` ni depender de `public/_redirects` (eliminado para evitar conflicto `100324` con `assets.not_found_handling = "single-page-application"`).
- **DNI con cero a la izquierda en Excel**: DNIs como `07412589` deben preservar sus 8 dígitos intactos gracias a `cell.numFmt = '@'` en `src/utils/excelExport.js`.
- **Rechazo o aprobación en caja con efectivo**: Aunque pagos en efectivo de membresías y ventas aplican días/stock preventivamente al registrarse, permanecen en `PENDIENTE_APROBACION` para auditoría diaria; denegar el cambio revierte los días o reintegra el stock atómicamente y elimina el registro rechazado.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `src/utils/excelExport.js` DEBE construir un libro `.xlsx` mediante `exceljs` con fila de título combinada (`A1:H1` `#0F172A` / `#DC2626`), cabecera inmovilizada (`ySplit: 2`), formato texto `@` explícito en columnas `DNI` y `Contraseña`, estilo semáforo por estado de membresía y exportación desde `UserRoster.jsx` bajo el nombre `reporte_usuarios_fidelidad_YYYY-MM-DD.xlsx`.
- **FR-002**: El asistente deportivo DEBE exponerse en `POST /api/miembro/ayuda-ia` (manteniendo compatibilidad con `POST /api/asistente-ia/consultar`) exclusivamente para el rol `MIEMBRO`, inyectando fecha actual en `America/Lima`, rutina real del socio y catálogo de 25 máquinas.
- **FR-003**: `server/services/asistenteIaService.js` y `worker/index.js` DEBEN implementar resiliencia multi-modelo con autodetección/cascada automática ante respuestas `404`, `429` y `503`, timeout por solicitud (`AbortController`) y guarda estricta fuera de dominio (`RECHAZO_TEMATICO_EXACTO`).
- **FR-004**: Las vistas de acceso (`AdminLogin.jsx`, `ReceptionLogin.jsx`, `MemberLogin.jsx`, `Login.jsx`) DEBEN iniciar con credenciales vacías sin valores precargados ni selectores demo.
- **FR-005**: El endpoint `POST /api/auth/login/:portal?` DEBE aceptar indistintamente `@username`, `username` sin `@` o `dni` de 8 dígitos, verificando la clave contra `password_hash` con `bcryptjs` y validando correspondencia estricta de rol.
- **FR-006**: `PUT /api/users/:id` y `EditUserModal.jsx` DEBEN permitir al Administrador actualizar opcionalmente la contraseña del usuario (mínimo 6 caracteres, re-hasheada con `bcryptjs`), manteniendo `dni` y `@username` inmutables.
- **FR-007**: `server/db.js` DEBE conmutar automáticamente a SQLite `:memory:` cuando `NODE_ENV === 'test' || VITEST` esté activo, protegiendo `server/gymcore.db`.
- **FR-008**: `server/seed.js` (`npm run db:seed`) y `scripts/export_d1.js` -> `server/d1_seed.sql` DEBEN producir un estado limpio de producción compuesto por 6 usuarios reales (`@cmendoza`, `@preyes`, `@dquispe`, `@avega`, `@mvaldivia`, `@vtorres`) y 25 máquinas numeradas (`#01`–`#25`), sin datos ficticios de ventas, promociones ni aprobaciones.
- **FR-009**: `public/favicon.svg` y `index.html` DEBEN proveer identidad vectorial unificada (`#0F172A` / `#DC2626`) para navegador (`icon`) y pantalla de inicio móvil (`apple-touch-icon`), acompañada de títulos dinámicos por portal desde `vite.config.js` y `src/App.jsx`.
- **FR-010**: `vite.config.js` y `package.json` DEBEN compilar 3 salidas independientes (`dist-admin`, `dist-recepcion`, `dist-miembro`) fijando `VITE_PORTAL_MODE`, `VITE_APP_TITLE` y `VITE_API_URL` mediante `npm run build:all`.
- **FR-011**: `worker/index.js` (Hono) y `wrangler.toml` DEBEN proveer paridad operativa completa con el backend Express contra Cloudflare D1 (`gymadminpro-db`), incluyendo middleware CORS multi-origen, cálculo compartido con `server/utils/fidelity.js` y procesamiento de imágenes `multipart/form-data` en Base64 Data URL (`<= 5 MB`), sin almacenamiento de claves reales en el repositorio.
- **FR-012**: `ReceptionRoutines.jsx` DEBE incluir el visor desplegable de solo lectura `RoutineViewer.jsx` para consulta de plantillas maestras desde Recepción.

### Key Continuity Notes

- **Esquema SQL**: La Feature 005 mantiene **intactas las 16 tablas** de `server/schema.sql` consolidadas hasta la Feature 004, garantizando compatibilidad bidireccional entre SQLite local y Cloudflare D1.
- **Control de acceso físico**: Opera exclusivamente mediante DNI numérico de 8 dígitos en mostrador; el Sitio Miembro no utiliza códigos QR.

---

## Success Criteria *(mandatory)*

- **SC-001**: Las 25 suites automatizadas de Vitest (`84` tests unitarios y de integración, incluyendo `tests/unit/excelExport.test.js`, `tests/integration/ayudaIaApi.test.js` y `tests/unit/asistenteIaFallback.test.js`) aprueban al 100% en aislamiento `:memory:` sin alterar `server/gymcore.db`.
- **SC-002**: Los comandos `npm run build:all` (`dist-admin`, `dist-recepcion`, `dist-miembro`) compilan sin errores copiando `favicon.svg` y asignando títulos y `VITE_PORTAL_MODE` específicos.
- **SC-003**: Los 4 Workers de Cloudflare Free Tier (`gymcore-api`, `gymcore-admin`, `gymcore-recepcion`, `gymcore-miembro`) operan en producción con costo `$0/mes`, `HTTP 200` en rutas SPA directas y sincronización en tiempo real sobre `gymadminpro-db`.
- **SC-004**: El archivo `reporte_usuarios_fidelidad_YYYY-MM-DD.xlsx` se descarga desde `/admin/usuarios` preservando ceros iniciales en DNI y estilos ejecutivos sin errores de formato en Microsoft Excel / LibreOffice.
- **SC-005**: El asistente `/api/miembro/ayuda-ia` responde con contexto real de rutina y hora Perú (`America/Lima`) sobre Gemini, absorbe fallos `404`/`429`/`503` mediante fallback de modelos y rechaza consultas no deportivas.
- **SC-006**: El repositorio y los artefactos versionados mantienen cero secretos reales (`.env` ignorado, secretos gestionados vía `wrangler secret put`).
