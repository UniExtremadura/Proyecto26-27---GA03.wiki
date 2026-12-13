# Práctica 5 · Monitorización con Grafana Cloud

**Grupo:** GA03 · **Componente monitorizado:** backend Flask de la plataforma digital UNEX · **Servicio (`job`):** `gps-GA03`

---

## 1. Objetivo y arquitectura

**Objetivo.** Observar el comportamiento real del backend (tráfico, latencia y carga) con Grafana Cloud, sin modificar el código de negocio.

**Qué se monitoriza.** El backend Flask (`run.py` → `app/`), que expone la web, la API y `/health`.

**Cómo viajan los datos.**

```
Backend Flask
  └─ agente OpenTelemetry (opentelemetry-instrument)
        └─ OTLP / HTTP (protobuf)
              └─ Grafana Cloud OTLP Gateway
                    ├─ Mimir  → métricas
                    ├─ Tempo  → trazas
                    └─ Loki   → logs
                          └─ Dashboard (Grafana)
```

| Pieza | Función |
|---|---|
| `opentelemetry-distro` + `opentelemetry-exporter-otlp` | Instrumentan Flask automáticamente y exportan por OTLP |
| OTLP Gateway de Grafana Cloud | Punto único de entrada; reparte a Mimir, Tempo y Loki |
| Mimir (Prometheus) | Almacena métricas; se consultan con PromQL |
| Tempo | Almacena trazas |
| Loki | Almacena logs |

La instrumentación es **automática**: no se ha tocado la lógica de las rutas.

---

## 2. Creación del stack y gestión de usuarios

1. Alta en <https://grafana.com> y creación de un stack gratuito. Nombre del stack: broadketchup23, Region: EU France
2. Creación de una **Access Policy** con permisos de escritura de métricas, trazas y logs (`metrics:write`, `traces:write`, `logs:write`), y de un **token** asociado.
3. Obtención de los datos de conexión en *Connections → OpenTelemetry*: endpoint OTLP, instance ID y token.
4. Invitación de los miembros del grupo al stack (*Administration → Users and access → Users*).

---

## 3. Configuración

### 3.1 Variables de entorno

Se definen en un archivo `.env` local (**está en `.gitignore`**). El token aparece sustituido por `<TOKEN>`:

```dotenv
OTEL_SERVICE_NAME=gps-GA03
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=practica,service.version=1.0.0
OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic%20<TOKEN>
OTEL_METRICS_EXPORTER=otlp
OTEL_TRACES_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_METRIC_EXPORT_INTERVAL=10000
OTEL_SEMCONV_STABILITY_OPT_IN=http
```

Donde `<TOKEN>` es `base64("<instanceID>:<token>")`.

| Variable | Para qué sirve |
|---|---|
| `OTEL_SERVICE_NAME` | Nombre del servicio; aparece como `job` en Prometheus y como `service_name` en Loki/Tempo |
| `OTEL_RESOURCE_ATTRIBUTES` | Etiquetas de entorno y versión |
| `OTEL_EXPORTER_OTLP_ENDPOINT` / `_PROTOCOL` | Destino y protocolo de envío |
| `OTEL_EXPORTER_OTLP_HEADERS` | Autenticación. Debe llevar el nombre del header (`Authorization=`) |
| `OTEL_*_EXPORTER=otlp` | Activa el envío de métricas, trazas y logs |
| `OTEL_METRIC_EXPORT_INTERVAL=10000` | Envía métricas cada 10 s |
| `OTEL_SEMCONV_STABILITY_OPT_IN=http` | Usa las convenciones HTTP nuevas (`http_server_request_duration_seconds_*`, en segundos) |

### 3.2 Cambios en el repositorio

El proyecto **no usa Docker** (no hay `Dockerfile` ni `docker-compose.yml`), por lo que no se ha modificado ninguno. Los cambios han sido:

| Archivo | Cambio |
|---|---|
| `requirements.txt` | Añadidos `opentelemetry-distro` y `opentelemetry-exporter-otlp` |
| `run.py` | `app.run(threaded=True, debug=False, use_reloader=False)`. El reloader de Flask lanza un proceso hijo y rompe la instrumentación |
| `app/modules/health.py` | Nueva ruta `GET /health/lenta` (espera 40 s) para generar peticiones activas simultáneas |
| `.gitignore` | Añadido `.env` |
| `monitoring/dashboard.json` | Dashboard exportado |

### 3.3 Cómo arrancar el componente instrumentado

**Instalación (una sola vez)**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
opentelemetry-bootstrap -a install
```

**PowerShell (Windows)** — en cada terminal nueva:

```powershell
Get-Content .env | ForEach-Object {
    if ($_ -match '^\s*([^#=\s]+)\s*=\s*(.*)$') {
        [Environment]::SetEnvironmentVariable($matches[1], $matches[2], 'Process')
    }
}
opentelemetry-instrument python run.py
```

Para ejecutarlo en PowerShell, el `.env` debe estar sin `export` y sin comillas.

**Bash / Git Bash / Linux / macOS**

```bash
set -a; source .env; set +a
opentelemetry-instrument python run.py
```

Con `export` y comillas en el `.env` si se usa `source`.

**Comprobación:** `echo $env:OTEL_EXPORTER_OTLP_ENDPOINT` debe mostrar la URL de `grafana.net`. Si la app intenta conectar con `localhost:4317`, las variables no estaban cargadas en esa terminal.

---

## 4. Generación de tráfico

Herramienta: **PowerShell** (`Invoke-WebRequest`) contra el servidor local `http://127.0.0.1:5000`.

**Tráfico variado (200 y 404)**, para poblar latencia, ritmo de peticiones y reparto por ruta:

```powershell
$rutas = "/", "/health", "/asignaturas/", "/eventos", "/api/eventos", "/buscar?q=beca", "/no-existe"
1..200 | ForEach-Object {
    $r = Get-Random $rutas
    try { Invoke-WebRequest "http://127.0.0.1:5000$r" -UseBasicParsing | Out-Null } catch {}
    Start-Sleep -Milliseconds 200
}
```

**Peticiones activas simultáneas.** La métrica `http_server_active_requests` es instantánea y las peticiones normales duran milisegundos, así que se usa la ruta de prueba `/health/lenta` (40 s) con 10 peticiones en paralelo:

```powershell
1..10 | ForEach-Object {
    Start-Job { Invoke-WebRequest http://127.0.0.1:5000/health/lenta -UseBasicParsing -TimeoutSec 60 | Out-Null }
}
```

También se ha navegado manualmente por la web (cada click que llega al servidor genera una petición).

---

## 5. Dashboard

Dashboard **GPS** (`monitoring/dashboard.json`), fuente de datos `grafanacloud-<stack>-prom`. Las cuatro visualizaciones son de tipos distintos.

### 5.1 Peticiones activas — *Gauge* (unidad: `short`)

```promql
sum(http_server_active_requests{job="gps-GA03"})
```

- **Mide:** peticiones que el servidor está procesando en este instante. Rango fijado de 0 a 10.
- **Interpretación:** con tráfico ligero lo normal es 0; sube cuando hay peticiones lentas o simultáneas. Un valor sostenido alto indica saturación.

### 5.2 Latencia p95 — *Time series* (unidad: segundos)

```promql
histogram_quantile(0.95, sum by (le) (rate(http_server_request_duration_seconds_bucket{job="gps-GA03"}[$__rate_interval])))
```

- **Mide:** tiempo por debajo del cual responde el 95 % de las peticiones.
- **Interpretación:** si sube, una parte de los usuarios percibe lentitud aunque la media sea buena. Es el valor que más se parece a la experiencia real. `sum by (le)` es obligatorio: sin él, el panel sale vacío o `NaN`.

### 5.3 Peticiones por segundo — *Stat* (unidad: `reqps`)

```promql
sum(rate(http_server_request_duration_seconds_count{job="gps-GA03"}[$__rate_interval]))
```

- **Mide:** ritmo de peticiones recibidas.
- **Interpretación:** indica la carga actual. Una caída brusca a 0 sin motivo sugiere que el servicio dejó de responder.

### 5.4 Latencia media por ruta — *Bar gauge* (segundos)

```promql
sum by (http_route) (rate(http_server_request_duration_seconds_sum{job="gps-GA03"}[$__rate_interval]))
/
sum by (http_route) (rate(http_server_request_duration_seconds_count{job="gps-GA03"}[$__rate_interval]))
```

Leyenda: `{{http_route}}`.

- **Mide:** tiempo medio de respuesta de cada ruta (suma de duraciones dividida entre número de peticiones).
- **Interpretación:** permite identificar qué ruta es la más lenta. `/health/lenta` aparece destacada por diseño.

**Capturas con tráfico real:**

<img width="1528" height="713" alt="image" src="https://github.com/user-attachments/assets/19b8c425-680a-4301-aa17-56ee19267292" />

---

## 6. URL pública del dashboard y JSON exportado

- **URL pública (Shared dashboard)**: https://broadketchup23.grafana.net/public-dashboards/8edeb4d6cc704132872292090bf1172a
  - Se crea en *Share → Share externally*.
  - Un dashboard público solo puede mostrar paneles cuya consulta no use variables de plantilla; por eso los valores (`job="gps-GA03"`) están escritos directamente en las consultas.
- **JSON exportado:** [`monitoring/dashboard.json`](../blob/main/monitoring/dashboard.json) (*Export → Export as JSON*).

---

## 7. Problemas encontrados y reparto de tareas

### 7.1 Problemas y soluciones

| Problema | Causa | Solución |
|---|---|---|
| `set -a` / `source` no reconocidos | Son comandos de Bash y la terminal era PowerShell | Cargar el `.env` con `Get-Content ... SetEnvironmentVariable`, o usar Git Bash |
| `Header format invalid!` al arrancar | `OTEL_EXPORTER_OTLP_HEADERS` sin nombre de header | Debe ser `Authorization=Basic%20<TOKEN>`, sin espacios |
| `Failed to export ... localhost:4317` | La app arrancó sin las variables `OTEL_*` y usó los valores por defecto | Cargar el `.env` y comprobar con `echo` en la **misma** terminal antes de arrancar |
| Aviso `OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED is no longer supported` | Variable obsoleta | No definirla; instalar `opentelemetry-instrumentation-logging` |
| La app no mostraba la dirección o no enviaba datos | `debug=True` activa el reloader de Flask | `debug=False, use_reloader=False` en `run.py` |
| Error `removeChild` en Drilldown | Fallo del frontend de Grafana por el traductor automático del navegador | Desactivar la traducción de la página |
| Drilldown vacío | Los datos no llegaban por los problemas anteriores | Corregir variables y esperar 1-2 min con tráfico |
| `Peticiones activas` siempre en 0 | La métrica es instantánea; las peticiones normales duran ms | Ruta `/health/lenta` + 10 peticiones paralelas |
| Panel de latencia vacío o `NaN` | Sin tráfico en el intervalo, o falta `sum by (le)` | Generar tráfico y usar `sum by (le)` en `histogram_quantile` |
| Token expuesto | Se compartió fuera del repositorio | Revocado y regenerado; `.env` añadido a `.gitignore` |

### 7.2 Reparto de tareas

| Miembro | Tareas |
|---|---|
| Javier | Creación del stack y usuarios |
| Lucas | Instrumentación y configuración del backend |
| Pablo | Generación de tráfico |
| Gonzalo | Diseño del dashboard (paneles y consultas) |
| Pedro | Documentación en la wiki y exportación del JSON |
