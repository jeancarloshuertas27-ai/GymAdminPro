# Architectural & Technical Research: Feature 005 (Producción y Despliegue)

## 1. Exportación Ejecutiva `.xlsx` con ExcelJS frente a CSV Plano
- **Decisión**: Utilizar `exceljs` (`^4.4.0`) en `src/utils/excelExport.js` para construir libros nativos `.xlsx` directamente en el navegador.
- **Motivo**: Los archivos CSV planos son abiertos por Excel aplicando inferencia numérica que elimina los ceros a la izquierda de los DNIs peruanos (ej. `07123456` pasa a `7123456`) y exige pasos de importación manual para usuarios no técnicos (violando el Principio IV).
- **Implementación clave**:
  - Asignación explícita de `cell.numFmt = '@'` en columnas de `DNI` y `Contraseña`.
  - Cabecera combinada (`#0F172A` + borde inferior `#DC2626`), congelamiento de las 2 primeras filas (`ySplit: 2`), auto-ajuste de anchos y estilo semáforo en la columna de estado de membresía.

## 2. Resiliencia Multi-Modelo Gemini y Zona Horaria Oficial `America/Lima`
- **Decisión**: Implementar un motor con autodetección dinámica de modelos vía `GET /v1beta/models` y cadena de fallback automático ante códigos `404`, `429` o `503`, protegido por `AbortController` (`30s` en Express, `28s` en Worker).
- **Motivo**: En el nivel gratuito de Google AI Studio, los nombres de modelos Flash varían entre versiones o sufren picos temporales de cuota (`429`/`503`). Sin cascada ni caché en memoria (`cachedValidModel`), el chat de socios fallaría en producción.
- **Contexto Temporal y Temático**:
  - Los servidores cloud operan en UTC (`UTC+0`), lo que a partir de las 19:00 hora de Perú desplazaba el calendario al día siguiente. Se fijó `timeZone: 'America/Lima'` tanto en la inyección de `systemInstruction` como en el formateo visual (`src/utils/formatTime.js`).
  - El prompt en `asistenteIaService.js` impone rechazo exacto (`RECHAZO_TEMATICO_EXACTO`) a cualquier pregunta fuera de entrenamiento/máquinas del gimnasio.

## 3. Hosting Costo Cero con Cloudflare Workers Static Assets (Sin `public/_redirects`)
- **Decisión**: Publicar la API y los 3 portales independientes sobre **Cloudflare Workers + Workers Static Assets + Cloudflare D1** usando los entornos de `wrangler.toml` (`gymcore-api`, `gymcore-admin`, `gymcore-recepcion`, `gymcore-miembro`).
- **Hallazgo resuelto en despliegue**: Se eliminó `public/_redirects` porque generaba colisión de validación (`code: 100324`) al coexistir con `assets = { not_found_handling = "single-page-application" }` en `wrangler.toml`. Con `not_found_handling = "single-page-application"`, las rutas profundas (`/admin/usuarios`, `/recepcion/checkin`, `/miembro/rutina`) resuelven nativamente `index.html` con `HTTP 200`.

## 4. Persistencia Temporal de Imágenes en D1 sin Almacenamiento de Pago
- **Decisión**: En `worker/index.js`, `parseRequestPayload()` convierte archivos recibidos vía `multipart/form-data` (fotos, productos, banners, comprobantes hasta `5 MB`) en Data URLs Base64 almacenadas en columnas `TEXT` de D1, purgando `comprobante_url` a `'PURGADO_TRAS_APROBACION'` al aprobar el pago.
- **Motivo**: Mantiene costo `$0/mes` evitando depender de buckets externos o volumen local inexistente en Workers, respetando al mismo tiempo la restricción de peso y el Principio V (purga inmediata tras auditoría).

## 5. Aislamiento `:memory:` en Pruebas Automatizadas y Semilla Real Auditada
- **Decisión**: Configurar `server/db.js` para abrir SQLite en `:memory:` cuando `process.env.NODE_ENV === 'test' || process.env.VITEST` es verdadero, manteniendo `server/gymcore.db` exclusivo para ejecución real y generación de `server/d1_seed.sql` vía `scripts/export_d1.js`.
- **Motivo**: Evita que la ejecución de los `84` tests (`npm test`) sobrescriba o deje usuarios ficticios en la base de datos de desarrollo/producción.
