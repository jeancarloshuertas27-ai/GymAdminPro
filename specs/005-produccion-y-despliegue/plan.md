# Implementation Plan: Sincronización de Producción, ExcelJS, Resiliencia IA y Despliegue Costo Cero

**Branch**: `005-produccion-y-despliegue` | **Date**: 2026-12-06 | **Spec**: [spec.md](./spec.md)  
**Input**: Consolidación técnica de la puesta en producción de GymAdminPro con paridad total entre entorno local (Express + SQLite) y nube gratuita en Cloudflare (Workers + Hono + D1 + Workers Static Assets).

---

## Summary

Formalizar e integrar la última milla de producción de **GymAdminPro**:
1. Reemplazo de exportación plana CSV por libros **Excel `.xlsx`** estilizados mediante `exceljs` (`src/utils/excelExport.js`).
2. Resiliencia multi-modelo en Google Gemini REST API (`server/services/asistenteIaService.js` y `worker/index.js`) junto con el endpoint dedicado `POST /api/miembro/ayuda-ia`, hora oficial `America/Lima` y guarda temática estricta.
3. Limpieza integral de producción: pantallas de login vacías sin modo demo, login flexible (`@username`, `username` o `dni`) con `bcryptjs`, cambio opcional de clave en `EditUserModal`, aislamiento SQLite `:memory:` en `Vitest` y semilla limpia real (`server/seed.js` + `scripts/export_d1.js` -> `server/d1_seed.sql`).
4. Identidad unificada con `public/favicon.svg`, `index.html` y compilación multi-sitio segregada en `vite.config.js` (`dist-admin`, `dist-recepcion`, `dist-miembro`).
5. Paridad total 1:1 del backend en `worker/index.js` (Hono) sobre Cloudflare D1 (`gymadminpro-db`) y despliegue en 4 Workers Free Tier configurados en `wrangler.toml`.

---

## Technical Context

- **Frontend Stack**: React `^18.3.1`, React DOM `^18.3.1`, Vite `^5.4.14`, Tailwind CSS `^3.4.17`, Lucide React `^0.475.0`.
- **Reportes y Exportación en Cliente**: `exceljs` `^4.4.0` (`reporte_usuarios_fidelidad_YYYY-MM-DD.xlsx`) y `jspdf` `^4.2.1` + `jspdf-autotable` `^5.0.9` (`REPORTE YYYY-MM-DD.pdf`).
- **Backend Local**: Node.js (`type: module`), Express `^4.21.2`, `cors`, `multer`, `dotenv`, `bcryptjs` `^2.4.3`, `node:sqlite` (`DatabaseSync` con `WAL` en `server/gymcore.db` y `:memory:` automático en pruebas).
- **Backend y Hosting Producción (Costo Cero / Free Tier)**:
  - API Worker: `Hono ^4.13.19` en `worker/index.js`, flag `nodejs_compat`, binding `DB` hacia Cloudflare D1 (`gymadminpro-db`, ID `7494aac7-a82f-44c6-87e5-664a8d6bfaf4`).
  - Frontends Independientes: Cloudflare Workers Static Assets (`[env.admin]`, `[env.recepcion]`, `[env.miembro]`) sirviendo `dist-admin`, `dist-recepcion` y `dist-miembro` con `not_found_handling = "single-page-application"`.
- **IA Generativa**: Google Gemini API (`v1beta`) vía `fetch`, sin SDK pesado, utilizando `GEMINI_API_KEY` como variable secreta de entorno (`.env` en local / `wrangler secret put` en Cloudflare).
- **Testing**: Vitest `^2.1.8` (`vitest run --fileParallelism=false`) cubriendo `25` archivos de test y `84` aserciones unitarias y de integración.

---

## Constitution Check (v1.2.0)

*GATE: Verificado contra `.specify/memory/constitution.md` v1.2.0.*

- **I. Simplicidad ante todo**: Se reutilizó la misma lógica matemática (`server/utils/fidelity.js`) en Express y Cloudflare Worker; la exportación `.xlsx` y PDF corren directo en el navegador sin colas ni microservicios; los archivos en Cloudflare se procesan como Base64 Data URI en D1 sin añadir R2 de pago.
- **II. Idioma y mercado local (Perú)**: Todas las interfaces, exportaciones Excel/PDF, mensajes de error y respuestas de IA usan español de Perú, moneda `S/`, DNI numérico de 8 dígitos y zona horaria oficial `America/Lima` (`UTC-5`).
- **III. Cero alcance fantasma**: Todas las funciones documentadas corresponden exactamente a los requerimientos de producción solicitados y verificados en el código vigente.
- **IV. Verificable por personas no técnicas**: Cada mejora (login limpio, descarga `.xlsx`, chat IA con fecha Perú, ícono en pestaña y URLs públicas) se verifica directamente desde el navegador sin comandos.
- **V. Datos del usuario y recursos con respeto**:
  - Al aprobar un comprobante en `Cambios & Aprobaciones`, tanto Express (`unlinkVoucherFile`) como Cloudflare Worker sobrescriben `comprobante_url = 'PURGADO_TRAS_APROBACION'` y eliminan la evidencia física.
  - Ninguna clave secreta (`GEMINI_API_KEY`, `JWT_SECRET`) existe en código fuente ni en Git.
- **VI. Separación Estricta en 3 Sitios por Rol**: Los 3 portales tienen bundles independientes (`VITE_PORTAL_MODE`), títulos dedicados, logins excluyentes y sesión aislada (`gym_admin_session`, `gym_recepcion_session`, `gym_miembro_session`), conectados a una sola API y base compartida (`gymcore.db` en local / `gymadminpro-db` en producción).

---

## Project Structure (Archivos Relevantes de Feature 005)

```text
gymcore/
├── public/
│   └── favicon.svg                           # Ícono SVG oficial (#0F172A + #DC2626 + mancuerna)
├── scripts/
│   └── export_d1.js                          # Genera server/d1_seed.sql desde gymcore.db
├── server/
│   ├── db.js                                 # Conmutación automática :memory: en test + seed 25 máquinas
│   ├── seed.js                               # Reinicio limpio de producción (6 usuarios + 25 máquinas)
│   ├── d1_seed.sql                           # Volcado limpio para Cloudflare D1
│   ├── routes/
│   │   ├── auth.js                           # Login multi-identificador (@user, user, dni) con bcrypt
│   │   ├── users.js                          # Alta, edición opcional de clave y padrón ?limit=10000
│   │   └── asistenteIa.js                    # Expone /api/asistente-ia y /api/miembro/ayuda-ia
│   └── services/
│       └── asistenteIaService.js             # Autodetección/cascada Gemini, America/Lima y guarda temática
├── src/
│   ├── App.jsx                               # Enrutamiento VITE_PORTAL_MODE y título dinámico por portal
│   ├── context/AuthContext.jsx               # Sesiones segregadas y fallback de portal en producción
│   ├── pages/
│   │   ├── admin/AdminLogin.jsx              # Login Admin limpio sin modo demo
│   │   ├── admin/UserRoster.jsx              # Padrón + botón EXPORTAR EXCEL (excelExport.js)
│   │   ├── reception/ReceptionLogin.jsx      # Login Recepción limpio sin modo demo
│   │   ├── reception/ReceptionRoutines.jsx   # Asignación + RoutineViewer (solo lectura)
│   │   ├── member/MemberLogin.jsx            # Login Miembro limpio sin modo demo
│   │   ├── member/MemberAiChat.jsx           # Chat IA consumiendo POST /api/miembro/ayuda-ia
│   │   └── Login.jsx                         # Login genérico sin credenciales precargadas
│   ├── components/
│   │   ├── admin/RoutineViewer.jsx           # Visor de solo lectura reutilizado en Recepción
│   │   └── modals/EditUserModal.jsx          # Edición segura con cambio opcional de contraseña
│   └── utils/
│       ├── api.js                            # Resolución VITE_API_URL vs proxy local
│       └── excelExport.js                    # Generación ExcelJS estilizada .xlsx
├── worker/
│   └── index.js                              # Paridad completa Hono + D1 + Gemini cascada + CORS + Base64
├── tests/
│   ├── unit/excelExport.test.js              # Pruebas de libro, formato '@', anchos y colores ExcelJS
│   ├── unit/asistenteIaFallback.test.js      # Pruebas de cascada ante 404/429/503 y cache de modelo
│   └── integration/ayudaIaApi.test.js        # 8 pruebas de /api/miembro/ayuda-ia (roles, tema, Gemini mock)
├── index.html                                # Vínculos favicon/apple-touch-icon y %VITE_APP_TITLE%
├── vite.config.js                            # Configuración multi-portal (admin, recepcion, miembro)
├── wrangler.toml                             # Worker API + D1 + 3 Workers Static Assets SPA
└── package.json                              # Scripts build:all, deploy:*, db:seed y test
```
