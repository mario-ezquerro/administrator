# ADR-0003 — Stack Híbrido (Go + Python) y Docker Model Runner

- **Estado:** Aceptado
- **Fecha:** 2026-12-24
- **Decisiones que resuelve:** `DEC-02` (stack tecnológico) y cierra la elección del motor LLM local de `DEC-01` en macOS.
- **Relación con otros documentos:** Complementa [ADR-0001](0001-entorno-local-y-primer-corte-vertical.md) y [ADR-0002](0002-contenerizacion-total-docker.md).

## 1. Contexto

Con la ejecución **100 % en Docker** definida en [ADR-0002](0002-contenerizacion-total-docker.md) y el primer corte vertical de análisis de red en Nivel 0 (`ADR-0001`), el sistema debe combinar:
- Alto rendimiento, concurrencia limpia y aplicación determinista de límites/políticas en el plano de red y CLI.
- Agilidad y ecosistema maduro para orquestación agéntica, *tool calling*, RAG local y evaluaciones (*evals*).
- Inferencia LLM local acelerada por GPU Metal en el portátil Apple M3 Max (48 GB) sin instalar motores externos fuera de Docker.

---

## 2. Decisión 1 — Stack híbrido Go + Python dentro de Docker

Se adopta una arquitectura híbrida con **fronteras limpias por contenedor y protocolo** (MCP, API compatible con OpenAI y PostgreSQL):

### Go (plano de red, sistemas y CLI)
Empaquetado en imágenes *multi-stage* mínimas:
- **Servidores MCP de infraestructura y red** (empezando por `services/mcp-net-discovery`): sondeo TCP concurrente, resolución DNS, perfilado HTTP/TLS/banners, bajo consumo de memoria y aplicación determinista de la *allowlist* CIDR, *rate-limiting* y *timeouts* fuera del alcance del LLM.
- **CLI operativa (`cmd/adminctl`)**: ejecutable también como contenedor efímero o binario generado en Docker.

### Python 3.12+ con `uv` (plano cognitivo y agéntico)
Empaquetado en imágenes *slim* reproducibles:
- **Núcleo orquestador (`services/orchestrator`)**: carga de manifiestos declarativos `agent.yaml`, planificación y bucle de *tool calling* contra los servidores MCP, cliente compatible con OpenAI hacia el LLM Gateway, persistencia en PostgreSQL + `pgvector`, registro en el *Audit Log* inmutable y futura suite de *evals*.

---

## 3. Decisión 2 — Inferencia acelerada con Docker Model Runner (macOS)

- **Estado operativo:** **Docker Model Runner** activado en Docker Desktop mediante `docker desktop enable model-runner --tcp=12434` (`docker model status` confirma `Docker Model Runner is running`).
- **Backends:** actualmente ningún backend (`llama.cpp`, `mlx`, `vllm`) está instalado aún; se instalará/descargará automáticamente al incorporar el primer modelo en la Fase 1.
- **Integración portátil:** los contenedores del orquestador consumirán siempre `LLM_BASE_URL` (compatible con la API de OpenAI, por ejemplo `http://model-runner.docker.internal/engines/llama.cpp/v1`). Esto permite migrar sin cambios de código a `vLLM` u `ollama/ollama` con GPU *passthrough* en servidores Linux institucionales.

---

## 4. Estructura inicial prevista del monorepo (Fase 1)

```text
administrator/
├── docker-compose.yml              # Orquestación 100 % Docker (perfiles dev-macos / prod-linux)
├── .env.example                    # Variables de entorno (LLM_BASE_URL, allowlist CIDR, DB)
├── agents/                         # Contratos declarativos (agent.yaml + prompt.md)
│   ├── net-discovery/
│   ├── service-profiler/
│   └── topology-doc/
├── services/
│   ├── orchestrator/               # Python 3.12+ (uv) — orquestador, LLM Gateway, Audit Log
│   └── mcp-net-discovery/          # Go — servidor MCP N0 (allowlist CIDR + L3/L4/L7)
├── cmd/
│   └── adminctl/                   # Go — CLI operativa
├── db/
│   └── migrations/                 # Esquema PostgreSQL + pgvector + Audit Log append-only
└── docs/                           # Estrategia, arquitectura, contratos, hoja de ruta y ADRs
```

---

## 5. Consecuencias

- **Positivas:**
  - Cada lenguaje se usa donde más aporta: Go para red concurrente, seguridad determinista y CLI; Python para IA, orquestación y *evals*.
  - El desacoplamiento por protocolo (MCP + HTTP/OpenAI + SQL) permite evolucionar o sustituir cualquier componente de forma independiente.
  - Aceleración Metal operativa dentro del ecosistema Docker en el M3 Max sin contaminar el sistema operativo host.
- **Compensaciones:**
  - Mantener dos *toolchains* (Go y Python/`uv`), ambos encapsulados y reproducibles en sus respectivos `Dockerfile`.
