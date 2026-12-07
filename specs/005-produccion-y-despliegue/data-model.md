# Data Model & Production Seed Continuity: Feature 005

## Nota Expresa de Continuidad de Esquema

La **Feature 005 (`005-produccion-y-despliegue`)** **NO modifica la estructura DDL ni agrega nuevas tablas** respecto a [`server/schema.sql`](../../server/schema.sql) consolidado en la Feature 004. Tanto SQLite local (`server/gymcore.db`) como Cloudflare D1 (`gymadminpro-db`) comparten exactamente el mismo esquema relacional de **16 tablas** con integridad referencial activa (`PRAGMA foreign_keys = ON;`):

1. `usuarios`
2. `membresias`
3. `fidelidad`
4. `checkins`
5. `promociones`
6. `productos`
7. `ventas_productos`
8. `solicitudes_membresia`
9. `maquinas_ejercicios`
10. `rutinas_plantillas`
11. `rutinas_dias`
12. `rutinas_ejercicios`
13. `miembro_rutinas_asignadas`
14. `miembro_rutina_ajustes`
15. `miembro_rutinas_privadas`
16. `alertas_coach`

---

## Adaptaciones de Persistencia en Producción (Post-004)

### 1. Semilla Limpia de Producción (`server/seed.js` y `server/d1_seed.sql`)
- Al ejecutar `npm run db:seed`, se purgan todas las tablas operativas y los archivos de `uploads/*` (conservando `.gitkeep`), inicializando únicamente datos reales auditados:
  - **25 máquinas numeradas (`#01`–`#25`)** en `maquinas_ejercicios`.
  - **6 cuentas reales** en `usuarios` (con hash `bcryptjs` de factor `10` y registros vinculados en `membresias` y `fidelidad` para los miembros):
    - `ADMINISTRADOR`: `@cmendoza`
    - `RECEPCIONISTA`: `@preyes`
    - `MIEMBRO` (4 socios reales): `@dquispe`, `@avega`, `@mvaldivia`, `@vtorres`
  - **0 registros ficticios** en `productos`, `promociones`, `ventas_productos`, `solicitudes_membresia`, `checkins`, `rutinas_plantillas` ni `alertas_coach`.
- El script `scripts/export_d1.js` transforma `server/schema.sql` y los datos limpios de `server/gymcore.db` en `server/d1_seed.sql` (con `PRAGMA foreign_keys=OFF;` temporal para restauración ordenada en Cloudflare D1 remoto).

### 2. Aislamiento `:memory:` en Tests (`server/db.js`)
- Cuando `NODE_ENV === 'test' || VITEST`, `server/db.js` instancia `new DatabaseSync(':memory:')` e invoca `seedTestFixtures()` en memoria RAM.
- Esto asegura que las 25 suites de Vitest (`84` tests) se ejecuten en un entorno determinista sin tocar `server/gymcore.db`.

### 3. Ciclo de Vida de `comprobante_url` y Auditoría Financiera
- **En local (Express)**: `multer` almacena el comprobante en `uploads/vouchers/<archivo>` y guarda la ruta `/uploads/vouchers/...`. Al pulsar `ACEPTAR CAMBIO`, `unlinkVoucherFile()` elimina el archivo del disco y fija `comprobante_url = 'PURGADO_TRAS_APROBACION'`.
- **En Cloudflare Worker (`worker/index.js`)**: `parseRequestPayload()` codifica el archivo en `data:<mime>;base64,...` dentro de `comprobante_url`. Al aprobar, reemplaza el campo con `'PURGADO_TRAS_APROBACION'` eliminando el payload Base64 de D1.
- **Al denegar (`POST /api/aprobaciones/:tipo/:id/rechazar`)**: Tanto en local como en D1, se revierten preventivamente los días agregados a `membresias` (si la operación los acreditó al crearse) o se reintegra el `stock` a `productos`, se elimina cualquier archivo de voucher en disco y se ejecuta `DELETE FROM` sobre el registro rechazado para preservar reportes netos limpios.
