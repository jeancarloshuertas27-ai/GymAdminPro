# Quickstart: Ejecución Local, Pruebas, Base de Datos D1 y Despliegue en Cloudflare

Este documento resume los comandos reales vigentes del repositorio (`package.json`, `vite.config.js` y `wrangler.toml`) para operar **GymAdminPro** en desarrollo y producción gratuita.

---

## 1. Requisitos e Instalación Inicial

```bash
npm install
cp .env.example .env
```
*(En `.env`, configurar `GEMINI_API_KEY` con una clave válida de Google AI Studio. Nunca versionar `.env` en Git).*

---

## 2. Entorno Local (Express + SQLite)

### Inicializar o reiniciar la base de datos limpia de producción
```bash
npm run db:seed
```
- Limpia `server/gymcore.db` y `uploads/*`.
- Crea las **25 máquinas oficiales (`#01`–`#25`)** y los **6 usuarios reales** (`@cmendoza`, `@preyes`, `@dquispe`, `@avega`, `@mvaldivia`, `@vtorres`).

### Levantar Backend (`:3001`) + Frontend (`:5173`)
```bash
npm run dev
```
Accesos disponibles en navegador:
- **Selector Táctico**: `http://localhost:5173/`
- **Sitio Administrador**: `http://localhost:5173/admin`
- **Sitio Recepción**: `http://localhost:5173/recepcion`
- **Sitio Miembro**: `http://localhost:5173/miembro`

---

## 3. Suite Automatizada de Pruebas (SQLite `:memory:`)

```bash
npm test
```
- Ejecuta `vitest run --fileParallelism=false` (25 archivos de prueba, 84 tests).
- `server/db.js` conmuta automáticamente a `:memory:`, por lo que `npm test` nunca altera `server/gymcore.db`.

---

## 4. Compilación de los 3 Sitios Independientes

```bash
npm run build:all
```
Ejecuta secuencialmente:
1. `npm run build:admin` → genera `dist-admin/` (`VITE_PORTAL_MODE=admin`, título `GymAdminPro | Administrador`).
2. `npm run build:recepcion` → genera `dist-recepcion/` (`VITE_PORTAL_MODE=recepcion`, título `GymAdminPro | Recepción`).
3. `npm run build:miembro` → genera `dist-miembro/` (`VITE_PORTAL_MODE=miembro`, título `GymAdminPro | Miembro`).

*(Cada bundle incluye `/favicon.svg` en su raíz y apunta a `VITE_API_URL=https://gymcore-api.j34n.workers.dev`).*

---

## 5. Sincronización de Cloudflare D1 y Secretos (Free Tier)

### Generar `server/d1_seed.sql` y aplicarlo en Cloudflare D1
```bash
npm run db:seed
node scripts/export_d1.js
npx wrangler d1 execute gymadminpro-db --local --file=server/d1_seed.sql -y
npx wrangler d1 execute gymadminpro-db --remote --file=server/d1_seed.sql -y
```

### Cargar variables secretas en el Worker API (fuera de Git)
```bash
npx wrangler secret put GEMINI_API_KEY --name gymcore-api
npx wrangler secret put JWT_SECRET --name gymcore-api
```

---

## 6. Despliegue en Cloudflare Workers (Costo `$0/mes`)

```bash
npm run deploy:worker
npm run deploy:admin
npm run deploy:recepcion
npm run deploy:miembro
```

### URLs Productivas Activas

| Servicio | Tipo en Cloudflare | URL Pública |
| :--- | :--- | :--- |
| **API Central + D1** | Cloudflare Worker (Hono) + D1 (`gymadminpro-db`) | `https://gymcore-api.j34n.workers.dev` |
| **Sitio Administrador** | Workers Static Assets (`dist-admin`) | `https://gymcore-admin.j34n.workers.dev` |
| **Sitio Recepción** | Workers Static Assets (`dist-recepcion`) | `https://gymcore-recepcion.j34n.workers.dev` |
| **Sitio Miembro** | Workers Static Assets (`dist-miembro`) | `https://gymcore-miembro.j34n.workers.dev` |
