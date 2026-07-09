<div align="center">

<img src="frontend/public/logo.png" alt="CATA" width="96" height="96" style="border-radius:20px" />

# CATA — Motor de Catálogos Automatizados

### De tu inventario a un catálogo PDF profesional para WhatsApp, en menos de 30 segundos.

Sube un CSV, Excel o Google Sheets y CATA genera un catálogo PDF con fotos, precios y un **botón de pedido por WhatsApp en cada producto**. Sin diseñador, sin registro, sin complicaciones.

<br />

[**🌐 Probar en catagenerator.com**](https://catagenerator.com) · [Cómo funciona](#-cómo-funciona) · [Precios](#-modelo-de-negocio) · [Arquitectura](#-arquitectura) · [Ejecutar en local](#-ejecutar-en-local)

<br />

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?logo=typescript&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-ARQ-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Paddle](https://img.shields.io/badge/Pagos-Paddle-1a1a2e)
![Estado](https://img.shields.io/badge/Estado-En%20producción-success)

</div>

---

## 💡 El problema que resuelve

En Latinoamérica, **millones de PyMEs venden por WhatsApp** — pero mostrar su inventario sigue siendo un caos: fotos sueltas, listas de precios por nota de voz y PDFs armados a mano en Word que tardan horas y quedan mal.

**CATA convierte ese caos en un catálogo profesional en un clic.** El vendedor sube el inventario que ya tiene y recibe un PDF listo para enviar, donde cada producto tiene un botón que abre WhatsApp con el pedido **ya redactado**. El cliente solo pulsa *enviar*.

<div align="center">

| **+1.500** | **< 10 min** | **100%** |
|:---:|:---:|:---:|
| productos en un catálogo | para generarlo completo | botones de WhatsApp reales |

</div>

---

## 🖼️ Así se ve el resultado

<div align="center">

<img src="frontend/public/demo-portada.png" alt="Portada personalizada" width="31%" />
<img src="frontend/public/demo-productos.png" alt="Tarjetas de producto" width="31%" />
<img src="frontend/public/demo-categoria.png" alt="Índice de categorías" width="31%" />

<sub>**Portada personalizada** con logo y mensaje · **Tarjetas de producto** con foto, precio y botón *"Lo quiero"* · **Índice de categorías** navegable.</sub>

</div>

---

## ✨ Qué hace CATA

| | Característica | Descripción |
|:---:|---|---|
| 🤖 | **Detección automática de columnas** | Reconoce `nombre`, `precio`, `categoría`, `imagen`, `descripción`… sin importar cómo las nombres. Compatible con exportaciones de WooCommerce, Shopify, MercadoLibre y Siigo. |
| 💬 | **Botón de WhatsApp por producto** | Cada tarjeta abre WhatsApp con el nombre y precio ya escritos. Convierte el catálogo en un canal de venta directo. |
| 📥 | **Múltiples fuentes** | CSV, Excel (`.xlsx`/`.xls`), Google Sheets publicado, o un ZIP con inventario **+ las fotos** de tus productos. |
| 🖼️ | **Imágenes embebidas** | Descarga y embebe fotos desde una columna de URLs (compatible con Google Drive y Dropbox) o directamente desde el ZIP. |
| 🏷️ | **Categorías e índice** | Agrupa productos con encabezados visuales y genera un índice navegable para catálogos grandes. |
| 🎨 | **3 plantillas + tu marca** | Moderna, minimalista u oscura. Personaliza color, logo y mensaje de portada. |
| ⚡ | **Generación asíncrona** | Sube el archivo, cierra la pestaña y vuelve cuando esté listo. Cola de trabajos con reintentos automáticos. |
| 🌎 | **Multi-moneda** | COP, MXN, ARS, PEN, CLP, USD y EUR. Pensado para toda Latinoamérica. |

---

## 🔄 Cómo funciona

```
┌──────────────┐     ┌───────────────┐     ┌──────────────┐     ┌──────────────┐
│  1. Sube tu  │ ──▶ │ 2. CATA mapea │ ──▶ │ 3. El worker │ ──▶ │ 4. Descarga  │
│  inventario  │     │  las columnas │     │  genera el   │     │  y comparte  │
│  CSV · XLSX  │     │  y encola el  │     │  PDF con     │     │  por         │
│  Sheets · ZIP│     │  trabajo      │     │  fotos (ARQ) │     │  WhatsApp    │
└──────────────┘     └───────────────┘     └──────────────┘     └──────────────┘
```

1. **Sube tu inventario** — arrastra un CSV/Excel, pega el enlace de Google Sheets o sube un ZIP con fotos.
2. **Elige tu estilo** — plantilla, color y nombre de marca. CATA detecta las columnas automáticamente.
3. **Comparte y vende** — descarga el PDF; cada producto abre WhatsApp directo con el pedido.

---

## 💳 Modelo de negocio

CATA opera como **SaaS freemium**, combinando pago único y suscripción, procesado con **Paddle** (Merchant of Record — gestiona impuestos y facturación global).

<div align="center">

| Plan | Precio | Incluye |
|------|:------:|---------|
| **Gratis** | `$0` | 1 catálogo de prueba con marca de agua · todas las plantillas |
| **Por catálogo** | `$13.50 USD` | 1 catálogo sin marca de agua (pago único) |
| **Pro mensual** ⭐ | `$29.30 USD/mes` | Catálogos **ilimitados**, sin marca de agua, imágenes y soporte por WhatsApp |

</div>

El acceso sin marca de agua se valida **en el servidor** mediante códigos de activación de 8 caracteres y tokens firmados con HMAC — permitiendo restaurar el plan en cualquier dispositivo sin registro.

---

## 🏗️ Arquitectura

Aplicación *full-stack* contenerizada, diseñada para correr en un único servidor económico (funciona en una `e2-micro` de Google Cloud, *Always Free*).

```
                          ┌────────────────────┐
   Navegador  ──────────▶ │   nginx            │  ← sirve la SPA (React)
   (React SPA)            │   reverse proxy     │  ← enruta /api/* → FastAPI
                          └─────────┬──────────┘
                                    │
                 ┌──────────────────┴──────────────────┐
                 ▼                                      ▼
        ┌─────────────────┐   enqueue         ┌──────────────────┐
        │  FastAPI (API)  │ ────────────────▶ │   Redis (cola)   │
        │  uploads · auth │                   └────────┬─────────┘
        │  webhooks Paddle│                            │ ARQ
        └────────┬────────┘                            ▼
                 │                            ┌──────────────────┐
                 ▼                            │  Worker (ARQ)    │
        ┌─────────────────┐                   │  ReportLab → PDF │
        │  SQLite         │ ◀─────────────────│  reintentos +    │
        │  jobs · clientes│                   │  limpieza (cron) │
        └─────────────────┘                   └────────┬─────────┘
                                                       ▼
                                     ┌───────────────────────────────┐
                                     │ Cloudflare R2 (backup de PDFs) │
                                     │ Resend (email) · Sentry (errores)│
                                     └───────────────────────────────┘
```

### Stack técnico

**Backend** — `FastAPI` (API async + OpenAPI) · `ARQ + Redis` (cola de trabajos con reintentos y `cron` de limpieza) · `ReportLab + Pillow` (motor de PDF) · `RapidFuzz` (mapeo inteligente de columnas) · `SQLite/aiosqlite` (persistencia) · `SlowAPI` (rate limiting).

**Frontend** — `React 18 + TypeScript + Vite` (SPA con flujo guiado de 3 pasos) · `Tailwind CSS` (*mobile-first*, tema oscuro) · `Paddle.js` (checkout).

**Infraestructura & servicios** — `Docker Compose` · `nginx` · `Let's Encrypt` (SSL) · `GitHub Actions` (CI/CD en push a `main`) · `Cloudflare R2` (respaldo de PDFs) · `Resend` (emails transaccionales) · `Sentry` (monitoreo de errores).

---

## 🚀 Ejecutar en local

### Requisitos
- Docker y Docker Compose

### Arranque

```bash
git clone https://github.com/Soysamdval/CATA_GC.git
cd CATA_GC

# Configura las variables (los valores por defecto sirven para desarrollo)
cp .env.example .env

# Levanta todo el stack: API + worker + Redis + frontend
docker compose up --build
```

<div align="center">

| Servicio | URL |
|----------|-----|
| Frontend (SPA) | http://localhost:5173 |
| API | http://localhost:8000 |
| Documentación OpenAPI | http://localhost:8000/docs |
| Health check | http://localhost:8000/health |

</div>

> **Producción:** usa `docker-compose.prod.yml` y el script `./deploy.sh`. Define `ENVIRONMENT=production` junto con `SECRET_KEY`, `ADMIN_KEY` y las claves de Paddle — la app valida su presencia al arrancar.

---

## 📡 API principal

<div align="center">

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/upload/csv` | Sube CSV/Excel y encola la generación. |
| `POST` | `/upload/zip` | Sube un ZIP con inventario **+ fotos**. |
| `POST` | `/upload/sheets` | Genera desde un Google Sheets publicado. |
| `GET`  | `/status/{job_id}` | Estado del trabajo (`pending` → `processing` → `completed`). |
| `GET`  | `/download/{job_id}` | Descarga el PDF (se restaura desde R2 si es necesario). |
| `POST` | `/activate` | Activa un plan con código o `checkout_id` de Paddle. |
| `POST` | `/webhooks/paddle` | Webhook de pagos (verificado por firma HMAC). |

</div>

**Límites:** hasta **1.000 productos** por catálogo · **10 MB** por CSV/Excel · **80 MB** por ZIP.

### Ejemplo — subir un CSV

```bash
curl -X POST https://catagenerator.com/api/upload/csv \
  -F "file=@inventario.csv" \
  -F "template=modern" \
  -F "catalog_title=Mi Tienda" \
  -F "whatsapp_number=573001234567" \
  -F "currency=COP"
```

---

## 📁 Estructura del proyecto

```
CATA_GC/
├── app/                    # Backend FastAPI + worker
│   ├── main.py             # Endpoints: uploads, activación, webhooks Paddle
│   ├── worker.py           # Worker ARQ: genera PDF + reintentos + cleanup
│   ├── cata_pdf.py         # Motor de generación de catálogos (ReportLab)
│   ├── mapper.py           # Detección automática de columnas (fuzzy match)
│   ├── sheets.py           # Ingesta CSV / Excel / Google Sheets
│   ├── zip_handler.py      # Inventario + imágenes desde ZIP
│   ├── auth.py             # Tokens de acceso firmados (HMAC)
│   ├── db.py · storage.py  # SQLite + respaldo en Cloudflare R2
│   └── email.py            # Emails transaccionales (Resend)
├── frontend/               # SPA React + TypeScript + Vite + Tailwind
│   └── src/                # Landing, flujo de 3 pasos, checkout Paddle
├── nginx/                  # Reverse proxy y configuración de producción
├── docker-compose.yml      # Stack de desarrollo
├── docker-compose.prod.yml # Stack de producción
└── deploy.sh               # Despliegue automatizado
```

---

## 🗺️ Casos de uso

CATA sirve a **cualquier negocio que venda por WhatsApp**: tiendas de ropa · calzado · ferreterías · distribuidoras · cosméticos · alimentos · tecnología · bisutería · muebles · viveros · mascotas · mayoristas.

<div align="center">
<sub>Disponible en Colombia · México · Argentina · Perú · Chile · y toda Latinoamérica.</sub>
</div>

---

## 👤 Autoría

Creado por **Samuel Esteban Sánchez Moreno** — *Sam D Val*, fundador de **Polymath Labs**.

<div align="center">

<br />

**CATA** — Convierte tu inventario en ventas por WhatsApp.

[**🌐 catagenerator.com**](https://catagenerator.com)

<sub>© 2026 Polymath Labs · Todos los derechos reservados</sub>

</div>

