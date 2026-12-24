# 05 — Decisiones Abiertas

Antes de pasar de la **Fase 0** a la implementación de la **Fase 1**, es necesario cerrar las siguientes decisiones base. Una vez resueltas, cada una se consolidará como un ADR (*Architecture Decision Record*).

## Resumen

| ID | Decisión | Impacto | Estado |
| --- | --- | --- | --- |
| `DEC-01` | Hardware local de inferencia y selección inicial de modelos | Alto | Resuelta ([ADR-0001](adr/0001-entorno-local-y-primer-corte-vertical.md)) |
| `DEC-02` | Stack tecnológico del núcleo orquestador y servidores MCP | Alto | Abierta |
| `DEC-03` | Infraestructura objetivo inicial (hipervisor, Git, IaC, contenedores) | Alto | En descubrimiento (Fase 1) |
| `DEC-04` | Primer corte vertical real de extremo a extremo | Alto | Resuelta ([ADR-0001](adr/0001-entorno-local-y-primer-corte-vertical.md)) |
| `DEC-05` | Interfaz principal y mecanismo de aprobación HITL | Medio | Abierta |
| `DEC-06` | Requisitos institucionales de cumplimiento, seguridad y retención | Alto | Abierta |

---

## Detalle de decisiones

### `DEC-01` — Hardware local de inferencia y modelos *(Resuelta en [ADR-0001](adr/0001-entorno-local-y-primer-corte-vertical.md) y [ADR-0002](adr/0002-contenerizacion-total-docker.md))*
- **Decisión:** desarrollo e inferencia inicial en el portátil local (**Apple M3 Max, 48 GB de memoria unificada**, `macOS 26.6.2`) respetando la regla de ejecución **100 % en Docker** ([ADR-0002](adr/0002-contenerizacion-total-docker.md)).
- **Opciones de motor LLM en Docker para macOS (pendiente de elegir una):**
  - **Docker Model Runner** (`docker model`): aceleración Metal nativa en M3 Max accesible desde contenedores vía `model-runner.docker.internal` (recomendado en macOS).
  - **Contenedor `ollama/ollama` puro en Compose:** en macOS corre sobre CPU virtualizada (16 CPUs / ~31 GB RAM, práctico para modelos ligeros 3B–8B); en servidor Linux institucional aprovecha GPU *passthrough*.
- **Esquema objetivo:** endpoint compatible con la API de OpenAI (`LLM_BASE_URL`) para migrar sin fricción a `vLLM` u `ollama` con GPU en producción.

### `DEC-02` — Stack tecnológico del núcleo y servidores MCP
- **Pregunta:** ¿Qué lenguaje y ecosistema se usará dentro de los contenedores para el orquestador, la CLI y los servidores MCP?
- **Nota por [ADR-0002](adr/0002-contenerizacion-total-docker.md):** al ejecutarse todo dentro de imágenes Docker reproducibles, **las versiones instaladas en el host ya no condicionan la elección del lenguaje**.
- **Opciones a evaluar:**
  - **Go:** imágenes mínimas, binario único robusto y excelente concurrencia para análisis de red L3/L4/L7, CLI (`adminctl`) y MCP; muy alineado con DevOps/infra (Terraform/OpenTofu, Kubernetes).
  - **Python (3.12+ con `uv`):** máximo ecosistema para IA, agentes, *evals* y MCP dentro del contenedor.
  - **TypeScript / Node.js:** buen soporte MCP y ágil si se prevé una micro-UI web integrada.
  - **Híbrido (Go para servidores MCP de red/CLI + Python para orquestador/agentes):** combina rendimiento y ecosistema a costa de mantener dos stacks.
- **Por qué bloquea la Fase 1:** define la estructura del repositorio, los `Dockerfile` y las librerías base.

### `DEC-03` — Infraestructura objetivo inicial *(En descubrimiento — Fase 1)*
- **Estado:** los agentes de análisis N0 definidos en [ADR-0001](adr/0001-entorno-local-y-primer-corte-vertical.md) ayudarán a inventariar automáticamente los servicios accesibles en la red local.
- **Elementos a confirmar:**
  - **Hipervisor:** Proxmox VE, VMware vSphere/ESXi, ambos u otro.
  - **Contenedores:** Docker / Compose, Kubernetes (k3s/RKE2/kubeadm/OpenShift) o ambos.
  - **Git local y CI/CD:** Forgejo, Gitea, GitLab local, Jenkins, Woodpecker, etc.
  - **IaC:** OpenTofu o Terraform; uso actual de Ansible.
  - **Red / DNS / Firewall:** OPNsense/pfSense, Bind/CoreDNS/Pi-hole, NetBox, etc.
  - **Secretos e identidad:** OpenBao/Vault, LDAP/Active Directory, Keycloak/OIDC.

### `DEC-04` — Primer corte vertical real *(Resuelta en [ADR-0001](adr/0001-entorno-local-y-primer-corte-vertical.md))*
- **Decisión:** iniciar con **descubrimiento y análisis de red/servicios en Nivel 0 (estrictamente solo lectura)** mediante los agentes `net-discovery-agent`, `service-profiler-agent` y `topology-doc-agent`, protegidos por *allowlist* explícita, límites de tasa y Audit Log.
- **Siguiente paso:** una vez inventariado el entorno real (`DEC-03`), evolucionar en Fase 2 hacia el flujo completo de alta declarativa vía GitOps (`N0 → N1 → N2`).

### `DEC-05` — Interfaz principal y mecanismo de aprobación HITL
- **Pregunta:** ¿Cómo preferirán interactuar los operadores y aprobar cambios críticos N2?
- **Opciones a evaluar:**
  - Solo CLI/TUI (`adminctl`) al principio.
  - CLI/TUI + chat interno (Matrix / Mattermost) para aprobaciones colaborativas.
  - Incorporar una micro-UI web dedicada exclusivamente a visualizar `diffs`/planes y pulsar «Aprobar / Rechazar».

### `DEC-06` — Requisitos institucionales de cumplimiento y retención
- **Pregunta:** ¿Existen normativas o políticas internas que impongan requisitos específicos desde el día uno?
- **Puntos a concretar:**
  - Operación estrictamente *air-gapped* vs acceso controlado a actualizaciones/registros internos.
  - Tiempo mínimo de retención y firma del Audit Log inmutable.
  - Separación de roles (quién puede pedir cambios frente a quién puede aprobar N2).
  - Políticas sobre datos personales o clasificados que no puedan almacenarse en `pgvector` ni en trazas de inferencia.
