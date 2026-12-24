# ADR-0001 — Entorno Local y Primer Corte Vertical de Análisis

- **Estado:** Aceptado (Fase 1 — Entorno inicial de desarrollo y pruebas)
- **Fecha:** 2026-12-24
- **Decisiones que resuelve:** `DEC-01`, `DEC-04` (y habilita el descubrimiento de `DEC-03`)

## 1. Contexto

El desarrollo y las primeras pruebas de `administrator` se realizarán directamente desde el portátil local del equipo, aprovechando la conectividad hacia los sistemas disponibles en la red local. En lugar de esperar a disponer de un servidor dedicado de inferencia o de un inventario manual completo, interesa validar cuanto antes la arquitectura agéntica real de forma segura y sin riesgo de mutación.

---

## 2. Decisión 1 (`DEC-01`) — Hardware de inferencia local

- **Hardware confirmado:** **Apple M3 Max con 48 GB de memoria unificada** (`macOS 26.6.2`).
- **Capacidad operativa estimada:** la memoria unificada disponible permite ejecutar un esquema de inferencia local de dos niveles manteniendo margen holgado para macOS, Docker y los servicios propios de `administrator`:
  - *Tier `fast`*: modelos de **8B–14B** cuantizados para clasificación, enrutado y llamadas simples a herramientas.
  - *Tier `reasoning`*: modelos de **~32B** cuantizados (aprox. 18–22 GB en memoria) para síntesis, correlación topológica y planificación.
- **Motor de inferencia local previsto:** **Ollama** (o **MLX / `mlx-lm`** nativo en Apple Silicon), instalado vía Homebrew y expuesto siempre detrás de una interfaz compatible con la API de OpenAI (LLM Gateway). Esta abstracción permitirá migrar más adelante a `vLLM` en un servidor institucional sin modificar el código de los agentes.
- **Runtimes locales ya detectados en el equipo:** `Go 1.26.3`, `Node.js v25.9.0`, `Docker 29.10.2`, `Homebrew 7.0.18` y `Python 3.9.6` del sistema (aún sin motor LLM local ni `uv`/`nmap` instalados).

---

## 3. Decisión 2 (`DEC-04`) — Primer corte vertical real

El primer corte vertical de `administrator` será un **sistema de agentes de descubrimiento y análisis de red y servicios en Nivel 0 (estrictamente solo lectura)**, ejecutándose contra los sistemas accesibles en la red local autorizada.

### Agentes iniciales de análisis

1. **`net-discovery-agent`** — Descubrimiento controlado de hosts activos y puertos abiertos sobre una lista blanca explícita (*allowlist*) de subredes o direcciones IP autorizadas.
2. **`service-profiler-agent`** — Identificación y perfilado no intrusivo de los servicios detectados (por ejemplo: hipervisores Proxmox VE / VMware, Docker / Kubernetes, servidores Git locales, endpoints HTTP/TLS, SSH y bases de datos) para inferir rol y tecnología de cada activo.
3. **`topology-doc-agent`** *(v0 de `cmdb-doc`)* — Consolidación de los hallazgos en el inventario vivo estructurado y generación de resúmenes topológicos y alertas informativas (por ejemplo: servicios expuestos inesperados o estado de certificados TLS).

### Salvaguardas obligatorias en Fase 1

- **Estrictamente solo lectura (N0):** ninguna herramienta tendrá capacidad de escritura, modificación ni ejecución remota.
- ***Allowlist* obligatoria:** prohibición técnica (en el servidor MCP, fuera del LLM) de escanear o consultar rangos IP fuera de la lista explícitamente autorizada por configuración.
- **Límites de concurrencia y tasa:** control de velocidad y *timeouts* para evitar saturar la red o disparar comportamientos intrusivos.
- **Trazabilidad total:** registro de cada barrido, sonda y conclusión en el Audit Log local.

---

## 4. Consecuencias

- **Positivas:**
  - Permite probar `administrator` con infraestructura real desde el primer día y con riesgo operativo prácticamente nulo.
  - Los propios agentes de análisis generarán la evidencia técnica real necesaria para completar el inventario de `DEC-03` (hipervisores, contenedores, Git, etc.).
  - Valida tempranamente el rendimiento, la latencia y la precisión de *tool calling* de modelos locales en Apple M3 Max (48 GB).
- **Compensaciones:**
  - Al depender inicialmente del portátil, la inferencia no estará disponible 24/7 hasta desplegar un nodo dedicado.
  - Las pruebas de mutación determinista (GitOps, OpenTofu/Ansible, aprobaciones N2) se reservan para la Fase 2 una vez consolidado el inventario N0.
