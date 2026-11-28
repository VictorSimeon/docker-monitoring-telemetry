# Laboratorio de Monitorización, Observabilidad y Telemetría (Prometheus, Grafana, Loki, Jaeger y OpenTelemetry)
 
Entorno práctico en contenedores construido con **Docker Compose** y **Docker** para demostrar los tres pilares de la observabilidad—**Métricas**, **Logs** y **Trazas Distribuidas**—junto con visualización en tiempo real, telemetría unificada con OpenTelemetry y alertas automatizadas (desarrollado para un seminario técnico en la ETSIIT – UGR).
 
---
 
## Pilar 1: Métricas basadas en Pull (Prometheus + Grafana)
 
El objetivo de esta configuración es demostrar de forma local el modelo de recolección de métricas basado en *scraping* (**Pull**) y su visualización en tiempo real.
 
### Arquitectura del entorno
 
| Servicio | Imagen Docker | Puerto local | Función |
| :--- | :--- | :---: | :--- |
| **Node Exporter** | `prom/node-exporter:latest` | `9100` | Expone métricas de hardware y kernel de Linux en `/metrics`. |
| **Prometheus** | `prom/prometheus:latest` | `9090` | Recolecta y almacena series temporales cada 5 segundos. |
| **Grafana** | `grafana/grafana:latest` | `3000` | Visualización interactiva mediante paneles (dashboards). |
 
### Requisitos previos
 
- Sistema operativo Linux (probado en **Ubuntu**).
- **Docker Engine** y el plugin **Docker Compose** (`docker compose version`).
#### Instalación rápida de Docker (si no lo tienes instalado)
 
```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
 
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
 
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER
newgrp docker
```
 
### Archivos de configuración
 
#### 1. `prometheus.yml`
Define el intervalo de recolección (`scrape_interval`) y los objetivos monitorizados a través de la red interna de Docker:
 
```yaml
global:
  scrape_interval: 5s
 
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
 
  - job_name: 'linux_node'
    static_configs:
      - targets: ['node-exporter:9100']
```
 
#### 2. `docker-compose.yml`
Orquesta los tres contenedores, montando los directorios del host (`/proc`, `/sys`, `/`) en modo solo lectura para que `node-exporter` pueda leer las métricas reales del sistema:
 
```yaml
services:
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
 
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"
 
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
```
 
### Arranque y verificación
 
1. **Inicia los contenedores en segundo plano:**
```bash
docker compose up -d
docker ps
```
 
2. **Comprueba la recolección de métricas:**
   - **Métricas en bruto:** `http://localhost:9100/metrics`
     ![Métricas en bruto de Node Exporter](assets/01-node-exporter.png)
   - **Estado de los objetivos en Prometheus:** `http://localhost:9090/targets` (deberían aparecer como `UP`).
     ![Estado de los objetivos en Prometheus](assets/02-prometheus.png)
3. **Configura Grafana:**
   - Accede a `http://localhost:3000` (credenciales por defecto: `admin` / `admin`).
   - Añade una fuente de datos en **Connections → Data sources → Prometheus** apuntando a `http://prometheus:9090`.
     ![Fuente de datos Prometheus en Grafana](assets/03-datasource_grafana.png)
   - Importa el dashboard oficial **Node Exporter Full** en **Dashboards → New → Import** usando el ID `1860`.
     ![Dashboard Node Exporter Full](assets/04-dashboard.png)
### Prueba de carga y apagado
 
Para generar un pico controlado de CPU en todos los núcleos disponibles (14 núcleos lógicos en el equipo de pruebas) y observar su impacto en las gráficas de Grafana:
 
```bash
for i in $(seq 1 $(nproc)); do yes > /dev/null & done
sleep 35
killall yes
```
 
![Pico de carga de CPU en Grafana](assets/05-generación_pico.png)
 
Para generar en cambio un pico controlado de CPU en un único núcleo:
 
```bash
yes > /dev/null &
sleep 15
killall yes
```
 
Para detener y eliminar los contenedores del stack de monitorización al terminar:
 
```bash
docker compose down
```
 
---
 
## Pilar 2: Análisis centralizado de logs (Grafana Loki)
 
Para inspeccionar eventos discretos del sistema y de las aplicaciones sin conectarse manualmente por SSH a cada nodo, **Grafana Loki** agrega los logs enviados por agentes ligeros (como **Promtail**). A diferencia de los motores de indexación de texto completo (p. ej., ElasticSearch), Loki indexa únicamente las etiquetas de metadatos, lo que mantiene bajo el consumo de almacenamiento y memoria.
 
Usando el entorno público **Grafana Play** (dataset `LokiNGINXLogs` mediante **Explore**), la exploración de logs se estructura en tres capas:
 
1. **Filtrado por etiquetas (arriba):** las consultas LogQL (p. ej., `{job=~".+"}`) filtran flujos usando etiquetas de metadatos indexadas (`agent=promtail`, `host=appfelstrudel`, `job=nginx_access_log`) para aislar servidores y servicios concretos.
2. **Histograma de volumen de logs (centro):** muestra la tasa de ingesta de logs a lo largo del tiempo (82,4K entradas/hora), resaltando picos de tráfico o ráfagas repentinas de errores.
3. **Inspección forense de peticiones (abajo):** expande entradas individuales de log en JSON para inspeccionar la IP del cliente (`remote_addr`), la URI solicitada (`request`), el contenedor de backend (`upstream`) y el código de respuesta HTTP (`status: "200"`).
![Exploración de logs con Grafana Loki](assets/06-grafana_loki.png)
 
---
 
## Pilar 3: Laboratorio de trazado distribuido (Jaeger + HotROD)
 
Para complementar las métricas del host y los logs con trazado de peticiones de extremo a extremo entre microservicios, se desplegó un laboratorio de observabilidad temporal usando **Jaeger** y la aplicación de demostración **HotROD** (un benchmark de microservicios de transporte compartido compuesto por 6 servicios: `frontend`, `customer`, `mysql`, `driver`, `redis-manual` y `route`).
 
### 1. Comandos de despliegue
 
Ejecuta Jaeger (`all-in-one`) y la aplicación HotROD en dos terminales separadas usando la red del host, de modo que las trazas de OpenTelemetry se exporten directamente mediante OTLP (`http://localhost:4318`):
 
```bash
# Terminal 1: Iniciar el backend y la interfaz de Jaeger
docker run --rm --network host jaegertracing/all-in-one
```
 
```bash
# Terminal 2: Iniciar los microservicios de HotROD y apuntar el exportador OTLP a Jaeger
docker run --rm --network host \
  -e OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 \
  jaegertracing/example-hotrod all
```
 
### 2. Generación y análisis de trazas
 
1. Abre la interfaz web de HotROD en `http://localhost:8080` y solicita un viaje (`GET /dispatch`).
2. Abre la interfaz de Jaeger en `http://localhost:16686`, selecciona el servicio **`frontend`** e inspecciona la línea de tiempo en cascada (waterfall) resultante.
![Cascada de una traza distribuida en Jaeger](assets/07-jaeger.png)
 
### 3. Cuellos de botella y fallos identificados en la traza
 
Al inspeccionar la petición `frontend: GET /dispatch` (**641,99 ms** de duración total en **6 servicios** y **40 spans**) se revelan tres problemas de causa raíz que son invisibles para las métricas estándar del host:
 
- **Cuello de botella de latencia en la base de datos:** el servicio `customer` ejecuta una consulta `mysql SQL SELECT` que tarda **252,67 ms** (~39 % del tiempo total de la petición).
- **Errores de caché ocultos:** varios spans `redis-manual GetDriver` muestran marcadores de error (`!`), lo que indica búsquedas fallidas y reintentos dentro del servicio `driver`.
- **Llamadas secuenciales sin paralelizar:** dentro de `driver` (**204,11 ms**), varias llamadas `GetDriver` se ejecutan de forma secuencial, en forma de escalera, en lugar de concurrente.
---
 
## Pipeline de telemetría unificada: OpenTelemetry (OTel)
 
Para evitar la dependencia de un proveedor (vendor lock-in) y estandarizar la instrumentación en servicios heterogéneos, **OpenTelemetry** desacopla la generación de telemetría (mediante SDKs de lenguaje y el protocolo **OTLP**) de los backends de almacenamiento a través de un **OTel Collector** central:
 
1. **Receivers (receptores):** ingieren métricas, logs y trazas en múltiples formatos (OTLP, Prometheus, Jaeger).
2. **Processors (procesadores):** filtran, agrupan por lotes y enriquecen los datos de telemetría (p. ej., aplicando *tail-based sampling* para conservar el 100 % de las trazas con errores o alta latencia mientras se muestrea el tráfico sano).
3. **Exporters (exportadores):** enrutan cada tipo de señal a su backend especializado (**Prometheus**, **Loki** y **Jaeger**), consultados de forma centralizada desde **Grafana**.
![Arquitectura del OpenTelemetry Collector](assets/08-otel_arquitectura.png)
 
---
 
## Alertas automatizadas y respuesta a incidentes (Grafana + Telegram)
 
Los dashboards pasivos requieren supervisión manual; en producción, **Grafana Alerting** evalúa continuamente reglas PromQL en segundo plano y envía notificaciones en tiempo real a canales externos de incidentes.
 
### 1. Configuración de la regla de alerta y del punto de contacto
 
1. **Regla de alerta PromQL (`Saturación > 80%`):**
   Evalúa la utilización total de CPU del host cada `10s` con una ventana de confirmación de `10s` (`Pending period`) antes de dispararse:
```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```
 
   - **Condición:** `WHEN last() OF query IS ABOVE 80`
   - **Intervalo de evaluación:** `10s` | **Pending period:** `10s`
2. **Integración con el bot de Telegram:**
   Se creó un bot dedicado mediante `@BotFather` y se configuró un punto de contacto de Telegram (`Telegram-Alertas`) en el Alertmanager de Grafana usando `<YOUR_BOT_API_TOKEN>` y `<YOUR_CHAT_ID>`.
### 2. Prevención de la fatiga de alertas y prueba de disparo en vivo
 
Para validar tanto el filtrado de picos transitorios como la notificación de incidentes sostenidos:
 
- **Pico transitorio filtrado (pico izquierdo):** un breve pico de carga que tocó el umbral del 80 % descendió antes de completar el pending period de 10 s, volviendo a *Normal* sin generar ruido (prevención de la fatiga de alertas).
- **Saturación sostenida (estado Firing):** al saturar los 14 núcleos lógicos (`for i in $(seq 1 $(nproc)); do yes > /dev/null & done`), el uso de CPU llegó al 100 % superando la ventana de espera, lo que hizo pasar la regla a *Firing* y entregó automáticamente la alerta a Telegram desde un bot.
 
