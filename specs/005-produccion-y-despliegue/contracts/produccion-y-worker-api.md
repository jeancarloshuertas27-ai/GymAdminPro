# API Contracts: Ajustes de Producción, IA y Cloudflare Worker (Feature 005)

Todos los endpoints mantienen paridad 1:1 entre el servidor local Express (`server/server.js`) y el Worker serverless Hono (`worker/index.js` en `https://gymcore-api.j34n.workers.dev`).

---

## 1. Asistente Deportivo IA para Miembros

### `POST /api/miembro/ayuda-ia` *(y alias compatible `POST /api/asistente-ia/consultar`)*
- **Autorización**: `Bearer Token` obligatorio con rol exclusivo `MIEMBRO` (`401` sin sesión, `403` otros roles).
- **Request Body (`application/json`)**:
  ```json
  {
    "pregunta": "¿Qué ejercicios me tocan hoy y qué máquina reemplaza a la #01?",
    "historial": [
      { "role": "user", "text": "..." },
      { "role": "model", "text": "..." }
    ]
  }
  ```
  *(También acepta el campo `mensaje` como sinónimo de `pregunta`; máximo 6 turnos previos de `historial`).*
- **Comportamiento Interno**:
  1. Calcula la fecha y día exactos en zona horaria `America/Lima`.
  2. Lee la rutina oficial asignada al socio (con sus ajustes personales de `miembro_rutina_ajustes` o su primera rutina privada en Express) y el catálogo completo de 25 máquinas.
  3. Llama a Gemini REST API con cascada automática ante errores `404`, `429` o `503` y timeout de `30s` (`28s` en Worker).
- **Responses**:
  - `200 OK`:
    ```json
    {
      "respuesta": "Hoy lunes te toca Push...",
      "modelo_usado": "gemini-2.5-flash",
      "fuente": "GEMINI_API"
    }
    ```
    *(Si la consulta es ajena al gimnasio, retorna `200 OK` con `fuente: "FILTRO_TEMATICO"` y el texto exacto: `"Solo puedo ayudarte con dudas sobre tu rutina de entrenamiento, ejercicios y máquinas del gimnasio."`)*
  - `400 Bad Request`: Pregunta vacía o faltante.
  - `502 Bad Gateway`: `GEMINI_API_KEY` inválida o rechazada por Google AI.
  - `503 Service Unavailable`: Clave faltante o agotamiento persistente de cuota tras recorrer la cascada de modelos (devuelve mensaje amigable sin exponer detalles sensibles).

---

## 2. Autenticación Multi-Identificador Sin Modo Demo

### `POST /api/auth/login` y `POST /api/auth/login/:portal`
- **Portales válidos en ruta**: `admin` (`ADMINISTRADOR`), `recepcion` (`RECEPCIONISTA`), `miembro` (`MIEMBRO`).
- **Request Body (`application/json`)**:
  ```json
  {
    "username": "@cmendoza",
    "password": "********"
  }
  ```
- **Reglas de resolución**:
  - Acepta `@username` (`COLLATE NOCASE`), `username` sin `@` (normalizando a `@<username>`), o `dni` exacto de 8 dígitos numéricos.
  - Verifica `password` contra `usuarios.password_hash` con `bcrypt.compareSync`.
  - Si se llama a `/login/:portal` (o se incluye `portal` en body), valida estrictamente que `user.rol` corresponda al portal solicitado (`403 Forbidden` en caso contrario).
- **Response `200 OK`**:
  ```json
  {
    "token": "uid_1_1733530000000",
    "user": {
      "id": 1,
      "rol": "ADMINISTRADOR",
      "username": "@cmendoza",
      "nombres": "...",
      "apellidos": "...",
      "dni": "..."
    }
  }
  ```

---

## 3. Edición de Usuario con Cambio Opcional de Contraseña y Exportación del Padrón

### `PUT /api/users/:id`
- **Autorización**: `Bearer Token` (`ADMINISTRADOR` / `RECEPCIONISTA`).
- **Request Body (`application/json`)**:
  ```json
  {
    "nombres": "Nombres",
    "apellidos": "Apellidos",
    "celular": "999888777",
    "password": "opcional_min_6_chars"
  }
  ```
- **Reglas**:
  - `dni` y `username` permanecen inmutables (ignorados/rechazados si se intenta alterarlos).
  - Si `password` viene presente y no vacío, valida longitud mínima de 6 caracteres (`400 Bad Request` si es menor), genera nuevo hash `bcryptjs` (`saltRounds = 10`) y actualiza tanto `password_hash` como `password_plain`.

### `GET /api/users?search=...&status=...&page=1&limit=10000`
- **Uso en Feature 005**: Utilizado por `UserRoster.jsx` al pulsar `EXPORTAR EXCEL` para obtener hasta `10,000` registros filtrados y construir en navegador el archivo `.xlsx` con `src/utils/excelExport.js`.
- **Seguridad por rol**: Únicamente el `ADMINISTRADOR` recibe `username` y `password_visible` en la respuesta; para `RECEPCIONISTA`, dichos campos se omiten explícitamente antes de responder.

---

## 4. Paridad de Entrada/Salida en Cloudflare Worker (`worker/index.js`)

- **CORS Multi-Origen**: Autoriza solicitudes desde `http://localhost:5173`, `http://127.0.0.1:5173`, `https://gymcore-admin.j34n.workers.dev`, `https://gymcore-recepcion.j34n.workers.dev`, `https://gymcore-miembro.j34n.workers.dev`, así como cualquier subdominio `*.workers.dev` o `*.pages.dev`, habilitando métodos `GET, POST, PUT, PATCH, DELETE, OPTIONS` y cabecera `Authorization`.
- **`parseRequestPayload(c)`**: Unifica la lectura de cuerpos `application/json` y `multipart/form-data`, convirtiendo archivos binarios de imágenes/PDF (`<= 5 MB`) en cadenas Base64 Data URL compatibles con las columnas `TEXT` de Cloudflare D1.
