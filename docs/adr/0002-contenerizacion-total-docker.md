# ADR-0002 — Contenerización Total con Docker

- **Estado:** Aceptado (Regla arquitectónica global)
- **Fecha:** 2026-12-24
- **Relación con otros documentos:** Complementa [ADR-0001](0001-entorno-local-y-primer-corte-vertical.md) y condiciona `DEC-01` y `DEC-02`.

## 1. Contexto

Todo componente ejecutable de `administrator` —núcleo orquestador, agentes especializados, servidores MCP, base de datos, políticas, CLI/utilidades operativas e inferencia— debe ejecutarse **dentro de contenedores Docker**.

El objetivo es garantizar:
- **Reproducibilidad y cero contaminación del host:** no instalar runtimes, motores de IA ni dependencias dispersas en el portátil ni en los servidores.
- **Aislamiento de seguridad y red:** cada servicio y servidor MCP dispone únicamente de los permisos y conectividad de red necesarios.
- **Portabilidad directa:** el mismo despliegue debe trasladarse sin fricción desde el portátil de desarrollo (macOS ARM64) hacia servidores Linux institucionales.

### Entorno Docker confirmado en el portátil
- **Docker Desktop:** `29.10.2` (`linux/aarch64`)
- **Recursos asignados al engine:** `16 CPUs` y `~31,3 GB` de RAM (`33597603840` bytes)
- **Docker Compose:** `v5.8.1`
- **Docker Model Runner (cliente):** `docker model v1.2.11` (actualmente inactivo en el daemon)

---

## 2. Decisión

### 2.1 Despliegue 100 % declarativo con Docker Compose
Toda la pila se define mediante `docker-compose.yml` con perfiles por entorno (`dev-macos` / `prod-linux`) y **redes internas aisladas**, separando:
- Plano de datos y estado (`postgres` / `pgvector` y Audit Log).
- Orquestador y agentes.
- Servidores MCP y secretos.
- Salida de red controlada (exclusivamente para los MCP autorizados a inspeccionar la *allowlist*).

### 2.2 Estrategia de inferencia LLM compatible con Docker
El núcleo consumirá siempre un endpoint compatible con la API de OpenAI configurable por variable de entorno (`LLM_BASE_URL`).

- **En macOS (Apple Silicon) — dos modos gestionados desde Docker:**
  - **Modo A (recomendado en Mac): Docker Model Runner** (`docker model` de Docker Desktop). Ofrece aceleración **Metal** nativa en el M3 Max y se consume directamente desde los contenedores mediante `model-runner.docker.internal`, con soporte declarativo en Docker Compose.
  - **Modo B (contenedor Linux puro): `ollama/ollama`** dentro del propio `docker-compose.yml`. En macOS ejecutará sobre CPU virtualizada (16 núcleos / ~31 GB RAM, práctico para modelos ligeros de 3B–8B), mientras que en un servidor Linux institucional aprovechará GPU *passthrough* (NVIDIA/AMD) sin cambiar el diseño.
- **En producción institucional (Linux):** contenedor `vLLM` u `ollama/ollama` con GPU *passthrough*.

### 2.3 Análisis de red desde contenedores (compatibilidad macOS + Linux)
En Docker Desktop para macOS, los contenedores corren dentro de una máquina virtual Linux y **no tienen acceso directo de capa 2 (ARP)** sobre las interfaces Wi-Fi/Ethernet del host.

Por ello:
- `net-discovery-agent` y `service-profiler-agent` implementarán descubrimiento portátil de **capas 3, 4 y 7**: sondeo TCP concurrente, resolución DNS, inspección no intrusiva de *banners*, cabeceras HTTP y certificados TLS únicamente sobre la *allowlist* CIDR configurada.
- Este enfoque funciona de manera idéntica tanto en macOS como en Linux.
- En despliegues Linux institucionales podrá añadirse opcionalmente un perfil complementario de capa 2 si se requiere.

### 2.4 Independencia del host para el stack (`DEC-02`)
Al empaquetarse todo en imágenes Docker reproducibles, la elección del lenguaje para el núcleo y los servidores MCP (**Go**, **Python 3.12+**, **TypeScript** o enfoque **híbrido**) deja de depender de las versiones instaladas en el sistema operativo host.

---

## 3. Consecuencias

- **Positivas:**
  - Portabilidad total desde el portátil de pruebas hasta los servidores institucionales.
  - Aislamiento real entre agentes, credenciales, base de datos y acceso a la red local.
  - Libertad total para elegir el stack óptimo (`DEC-02`) sin ensuciar el sistema operativo host.
- **Compensaciones:**
  - En macOS hay que decidir explícitamente entre **Docker Model Runner** (aceleración Metal, gestionado por Docker Desktop) o **`ollama/ollama`** en contenedor puro (CPU virtualizada en Mac, máxima paridad Linux).
  - El descubrimiento de red en macOS se limita a L3/L4/L7 sobre rangos IP/CIDR configurados explícitamente.
