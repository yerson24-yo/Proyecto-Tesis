# AGENTS.md

Guia rapida para agentes que trabajen en este repositorio.

## Resumen

Este proyecto es un laboratorio local de asistente de voz IoT. Un navegador Android graba audio, el backend FastAPI lo guarda y transcribe con Whisper, consulta Ollama/Qwen2 para detectar intencion y estado de animo, y publica comandos MQTT para un ESP32.

## Mapa de la aplicacion

```text
proy_ia_security/
├── backend/
│   └── app_api.py          # API FastAPI, Whisper, Ollama y MQTT
├── frontend/
│   └── index.html          # UI movil estatica para grabar y enviar audio
├── audios_recibidos/
│   └── .gitkeep            # Carpeta donde se guardan audios subidos
├── README.md               # Documentacion de topologia, red y troubleshooting
├── requirements.txt        # Dependencias Python del backend
└── AGENTS.md               # Este mapa operativo
```

## Flujo principal

1. `frontend/index.html` apunta a `http://192.168.0.2:8000`.
2. El usuario prueba conectividad con `GET /ping`.
3. El usuario graba audio desde Android.
4. El frontend envia `multipart/form-data` a `POST /voice-intent`.
5. `backend/app_api.py` guarda el audio en `audios_recibidos/`.
6. Whisper transcribe el archivo.
7. Ollama ejecuta `qwen2:7b-instruct-q4_0` y devuelve JSON de intencion.
8. El backend publica por MQTT en:
   - `casa/esp32/led`
   - `casa/esp32/rgb`
9. El ESP32 consume los payloads y controla LED/RGB.

## Backend

Archivo principal: `backend/app_api.py`.

Endpoints:

- `GET /`: health check basico.
- `GET /ping`: prueba rapida para el frontend.
- `POST /voice-intent`: recibe el audio, transcribe, consulta Ollama y publica MQTT.

Configuracion relevante:

- Broker MQTT local desde WSL: `127.0.0.1:1883`.
- Modelo Whisper cargado al inicio: `tiny`.
- Modelo Ollama esperado: `qwen2:7b-instruct-q4_0`.
- Carpeta de audios: calculada relativa a la raiz del repo.

## Frontend

Archivo principal: `frontend/index.html`.

Es HTML + JavaScript vanilla. Usa un input `accept="audio/*"` con `capture` para abrir la grabadora nativa de Android. Si cambia la IP LAN del host Windows, actualizar:

```javascript
const HOST = "http://192.168.0.2:8000";
```

## Servicios externos requeridos

- Ollama activo en WSL con el modelo `qwen2:7b-instruct-q4_0`.
- Mosquitto activo en WSL escuchando en `0.0.0.0:1883`.
- Windows `portproxy` reenviando:
  - `192.168.0.2:8000` hacia WSL puerto `8000`
  - `192.168.0.2:1883` hacia WSL puerto `1883`
- Firewall de Windows permitiendo los puertos `8000` y `1883`.

## Comandos utiles

Crear entorno e instalar dependencias:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Levantar API:

```bash
cd backend
uvicorn app_api:app --host 0.0.0.0 --port 8000
```

Validar sintaxis Python:

```bash
python3 -m py_compile backend/app_api.py
```

Verificar Mosquitto:

```bash
ps -ef | grep mosquitto
sudo ss -ltnp | grep 1883
```

## Reglas para futuros cambios

- No hardcodear rutas absolutas de usuario como `/home/abraham/...` o `/home/yerson/...`; usar rutas relativas al repo.
- Mantener sincronizados README y `AGENTS.md` si cambian endpoints, topics MQTT, puertos o modelos.
- No commitear audios nuevos generados durante pruebas. La carpeta existe por `.gitkeep`.
- No borrar audios ya versionados salvo que el usuario lo pida explicitamente.
- Antes de tocar red/topologia, revisar README: ahi esta documentado el estado validado del laboratorio.
