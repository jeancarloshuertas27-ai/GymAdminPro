# GymAdminPro

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-Hono_%2B_D1-F38020?style=flat&logo=cloudflare&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-IA_Deportiva-4285F4?style=flat&logo=google&logoColor=white)
![Vitest](https://img.shields.io/badge/Tests-25_Suites_Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)

**GymAdminPro** es una plataforma web integral para la administración operativa, financiera y deportiva de gimnasios, diseñada para el contexto de Perú (moneda en Soles `S/`, DNI de 8 dígitos y zona horaria `America/Lima`).

El sistema divide la operación en **3 portales independientes por rol** conectados a una única API y base de datos compartida en tiempo real (SQLite en local y Cloudflare D1 en producción).

---

## Portales del Sistema

| Portal | Enfoque | Producción (Cloudflare) |
| :--- | :--- | :--- |
| **Administrador** | Supervisión financiera, auditoría de pagos, inventario con costos/márgenes, tarifas, padrón maestro, reportes PDF/Excel y diseño de rutinas. | [gymcore-admin.j34n.workers.dev](https://gymcore-admin.j34n.workers.dev) |
| **Recepción** | Terminal de mostrador: check-in por DNI con semáforo, punto de venta rápido (POS), renovación de membresías, asignación de rutinas y alertas de coach. | [gymcore-recepcion.j34n.workers.dev](https://gymcore-recepcion.j34n.workers.dev) |
| **Miembro** | Web móvil para socios: carnet digital de vigencia y fidelidad, promociones personalizadas, rutinas asignadas y privadas, botón "Llamar Coach" y chat con IA. | [gymcore-miembro.j34n.workers.dev](https://gymcore-miembro.j34n.workers.dev) |

> **Aislamiento estricto por rol:** Cada portal cuenta con su propio endpoint de autenticación (`/api/auth/login/{rol}`) y rechaza con `HTTP 403` cualquier cuenta que no pertenezca a ese sitio.

---

## Funcionalidades Principales

### Sitio Administrador (`/admin`)
- **Dashboard en vivo (Bento Grid):** Ingresos aprobados del día (membresías vs. productos), atletas activos, vencimientos próximos, nuevos socios del mes y alertas de stock crítico (`< 5` unidades).
- **Auditoría de Pagos y Reporte Diario PDF:** Revisión en doble columna (membresías y ventas POS) con visor de comprobantes con zoom. Al aprobar un movimiento, el sistema elimina la imagen del voucher para ahorrar espacio y consolida los montos en el reporte A4 **`REPORTE YYYY-MM-DD.pdf`** (`jsPDF` + `autoTable`), incluyendo ganancia neta real.
- **Padrón de Usuarios, Fidelidad y Excel:** Listado A–Z con 8 niveles progresivos de fidelidad (`NOVATO` hasta `ANIMAL`, con reinicio automático tras 14 días sin renovar), purga controlada de inactivos (> 30 días vencidos) y exportación estilizada a **`.xlsx`** con `ExcelJS`.
- **Constructor de Rutinas Drag & Drop:** Armado semanal de Lunes a Sábado con un catálogo de **25 máquinas numeradas (`#01` a `#25`)**, series, repeticiones y tiempos de descanso.
- **Inventario Maestro y Promociones:** Control de stock, precio de venta, precio de costo, margen bruto, tarifas fijas y campañas segmentadas por nivel de fidelidad.

### Sitio Recepción (`/recepcion`)
- **Control de Acceso (Check-In por DNI):** Teclado numérico táctil con semáforo automático:
  - **Verde:** Membresía vigente con más de 10 días restantes.
  - **Naranja:** Acceso permitido con alerta preventiva (1 a 10 días restantes).
  - **Rojo:** Acceso denegado por membresía vencida o DNI no registrado.
- **Renovación y POS Rápido:** Cobros en **Efectivo** (activación inmediata) o **Transferencia** (comprobante obligatorio sujeto a aprobación del Administrador). Oculta costos y márgenes de productos al recepcionista.
- **Alertas "Llamar Coach" en Tiempo Real:** Banner sonoro/visual en mostrador cuando un socio solicita asistencia indicando su número de máquina.

### Sitio Miembro (`/miembro`)
- **Carnet Digital y Promociones:** Estado de membresía, barra de progreso de fidelidad, promociones emergentes según su rango y catálogo de productos con stock disponible.
- **Rutinas Oficiales y Privadas:** Consulta diaria con ajuste personal de series/descanso (sin alterar la plantilla global) y creador de rutinas privadas exclusivas para cada socio.
- **Botón "Llamar Coach":** Solicitud directa de apoyo en sala con estado sincronizado en vivo.
- **Ayuda con IA (Google Gemini):** Entrenador virtual contextualizado con la fecha actual de Perú (`America/Lima`), la rutina real del socio y las 25 máquinas del gimnasio, con detección automática de modelos y fallback en capa gratuita.

---

## Arquitectura y Stack Tecnológico

- **Frontend:** React 18, Vite 5, Tailwind CSS 3, Lucide React, `jsPDF` + `jspdf-autotable`, `ExcelJS`.
- **Backend Local:** Node.js, Express, `node:sqlite` (`DatabaseSync` en modo WAL), `multer`, `bcryptjs`.
- **Backend y Hosting Producción (Free Tier):** Cloudflare Workers + Hono (`worker/index.js`), Cloudflare D1 (`gymadminpro-db`) y Cloudflare Workers Static Assets para los 3 bundles independientes (`dist-admin`, `dist-recepcion`, `dist-miembro`).
- **IA Generativa:** Google Gemini REST API (`v1beta`).
- **Pruebas Automatizadas:** Vitest (25 suites unitarias y de integración sobre SQLite en memoria).

---

## Instalación y Ejecución Local

### Requisitos previos
- Node.js 22 o superior (requerido para el módulo nativo `node:sqlite`).
- Una clave gratuita de [Google AI Studio](https://aistudio.google.com/app/apikey) para el módulo **Ayuda con IA**.

### Pasos
1. **Clonar el repositorio e instalar dependencias:**
   ```bash
   git clone [https://github.com/](https://github.com/)<TU_USUARIO>/<TU_REPOSITORIO>.git
   cd <TU_REPOSITORIO>
   npm install
