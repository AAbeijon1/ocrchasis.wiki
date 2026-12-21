# OCR Chasis - Visión Artificial

## Descripción

Sistema full-stack que verifica en tiempo real que el **número de motor grabado en el metal** coincida con el **número de la etiqueta / código de barras** en una línea de montaje. Detecta la región de interés con YOLOv8, lee el serial grabado con OCR multimodal vía LLM, valida el código de barras y, si hay diferencia, genera o imprime la etiqueta correcta en una impresora Zebra.

Proyecto de portfolio: el repositorio incluye código, documentación de arquitectura y pruebas unitarias, sin credenciales ni datos de producción.

---

## Arquitectura

![Arquitectura y Habilidades](Arquitectura_y_Habilidades.png)

![Plano Técnico](Plano_Técnico_OCR_Chasis_-_Slide_1.png)

---

## Quick Start

### 1. Docker Compose (recomendado)

```bash
# Copiar la plantilla a la raíz del proyecto y completar valores
cp backend/.env.example .env

# Levantar PostgreSQL + backend (compila también el frontend)
docker compose up -d --build

# Verificar salud
curl http://localhost:8000/api/v1/health
```

Abrir `http://localhost:8000`. En Windows PowerShell usar `Copy-Item backend\.env.example .env`.

### 2. Desarrollo local

Backend:

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate

# Torch CPU-only (opcional, recomendado en máquinas sin GPU)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt

uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Configurar las variables en un `.env` en la raíz del proyecto (misma plantilla que `backend/.env.example`) y colocar el modelo en `model.pt` o definir `MODEL_PATH`.

Frontend:

```bash
cd frontend
npm install
npm run dev
```

### 3. APK Android

```bash
bash scripts/build-apk.sh 1.0.0 http://<IP-del-backend>:8000
```

El script compila el frontend con `VITE_API_URL`, sincroniza Capacitor y genera el APK release sin firmar en la raíz del repo.

### 4. Tests

```bash
cd backend
python -m unittest discover -s tests -v
```

---

## API principal

Todos los endpoints tienen prefijo `/api/v1`.

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/health` | Estado del servicio |
| `GET` | `/metrics` | Métricas de tiempo/etapas |
| `POST` | `/inspect` | Inspección de una imagen del motor (YOLO + OCR) |
| `POST` | `/inspect-label` | Inspección de etiqueta (barcode + OCR) |
| `POST` | `/process-video` | Procesamiento asíncrono de video |
| `GET` | `/process/{process_id}/poll` | Polling del progreso del video |
| `POST` | `/stream/start` · `/stream/{id}/stop` | Streaming en vivo |
| `GET` | `/stream/{stream_id}/latest` · `/streams` | Último resultado y listado de streams |
| `POST` | `/session/save` | Guarda una sesión de validación motor ↔ etiqueta |
| `GET` | `/sessions/report` | Historias/reporte de sesiones |
| `GET` | `/results/history` · `/results/{record_id}` | Historial y detalle de resultados |
| `POST` | `/results/clear` | Limpia resultados |
| `POST` | `/validate` | Valida un texto contra la lista de motores/etiquetas |
| `POST`/`GET` | `/label/generate` · `/label/print` · `/label/align` | PDF de etiqueta, impresión Zebra y realineación |
| `POST`/`GET` | `/rtsp/start` · `/rtsp/stop` · `/rtsp/status` · `/rtsp/mjpeg` | Control de fuente RTSP |
| `WS` | `/preview/stream` | Preview de cámara en tiempo real |

---

## Variables de entorno

La plantilla completa está en [`backend/.env.example`](https://github.com/AAbeijon1/ocrchasis/blob/master/backend/.env.example) y [`frontend/.env.example`](https://github.com/AAbeijon1/ocrchasis/blob/master/frontend/.env.example). Principales:

| Variable | Default | Uso |
|---|---|---|
| `DATABASE_URL` | `postgresql://postgres:postgres@localhost:5432/motor_inspection` | Conexión PostgreSQL |
| `OPENROUTER_API_KEY` | vacío | API key para OCR multimodal (si está vacía, OCR deshabilitado) |
| `OPENROUTER_MODEL` | `qwen/qwen3-vl-30b-a3b-instruct` | Modelo de visión |
| `MODEL_PATH` | `./model.pt` | Pesos YOLO |
| `DETECTION_CONFIDENCE` | `0.20` | Confianza mínima de detección |
| `OCR_MIN_CONFIDENCE` | `0.05` | Confianza mínima para disparar OCR |
| `ZEBRA_HOST` / `ZEBRA_PORT` | vacío / `9100` | Impresora Zebra (ZPL por TCP raw) |
| `PORT` | `8000` | Puerto del backend |
| `VITE_API_URL` | mismo origen | URL del backend para el frontend/APK |
| `VITE_BASE_PATH` | `/` | Subpath de despliegue (ej. `/ocrchasis/`) |

En Docker Compose, `DATABASE_URL` se sobrescribe apuntando al servicio `db`. Las credenciales de la impresora Zebra y de OpenRouter se configuran por entorno; no están en el código.

---

## Reglas de validación (resumen)

1. **Detección**: YOLO filtra cajas por confianza y tamaño mínimo; descarta regiones demasiado alargadas.
2. **Clasificación IA**: el OCR distingue MOTOR (metal grabado) de ETIQUETA (papel/sticker) y FONDO; solo MOTOR continúa como serial.
3. **Post-procesamiento OCR**: descarta textos basura (>30 caracteres, repetitivos o solo numéricos).
4. **Match exacto**: la comparación entre el serial del motor y la etiqueta/código de barras es exacta salvo espacios exteriores; mayúsculas, espacios internos y símbolos son significativos.
5. **Impresión**: cuando no coincide, la etiqueta se genera siempre con el número de motor (fuente de verdad), en PDF o directo a Zebra.

El detalle completo y los diagramas de cada flujo están en [`diagrama.md`](https://github.com/AAbeijon1/ocrchasis/blob/master/diagrama.md).

---

## Seguridad y buenas prácticas

- **Sin secretos versionados**: `.env` está en `.gitignore`; las plantillas usan placeholders.
- **Datos de runtime fuera de git**: uploads, outputs, dist, modelos `.pt` y artefactos de build están ignorados.
- **Despliegue**: usar HTTPS en producción (soporte de `SSL_CERTFILE` / `SSL_KEYFILE` en el CMD del Dockerfile) y restringir CORS según el entorno.
- **Licencia**: MIT © 2026 Alejandro Abeijón. Ver [`LICENSE`](https://github.com/AAbeijon1/ocrchasis/blob/master/LICENSE).
