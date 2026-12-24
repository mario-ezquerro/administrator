# 05 — Decisiones Abiertas

Antes de pasar de la **Fase 0** a la implementación de la **Fase 1**, es necesario cerrar las siguientes decisiones base. Una vez resueltas, cada una se consolidará como un ADR (*Architecture Decision Record*).

## Resumen

| ID | Decisión | Impacto | Estado |
| --- | --- | --- | --- |
| `DEC-01` | Hardware local de inferencia y selección inicial de modelos | Alto | Resuelta ([ADR-0001](adr/0001-entorno-local-y-primer-corte-vertical.md) / [ADR-0002](adr/0002-contenerizacion-total-docker.md) / [ADR-0003](adr/0003-stack-hibrido-go-python-y-model-runner.md)) |
| `DEC-02` | Stack tecnológico del núcleo orquestador y servidores MCP | Alto | Resuelta ([ADR-0003](adr/0003-stack-hibrido-go-python-y-model-runner.md)) |
| `DEC-03` | Infraestructura objetivo inicial (hipervisor, Git, IaC, contenedores) | Alto | En descubrimiento (Fase 1) |
| `DEC-04` | Primer corte vertical real de extremo a extremo | Alto | Resuelta ([ADR-0001](adr/0001-entorno-local-y-primer-corte-vertical.md)) |
| `DEC-05` | Interfaz principal y mecanismo de aprobación HITL | Medio | Abierta |
| `DEC-06` | Requisitos institucionales de cumplimiento, seguridad y retención | Alto | Abierta |

---

## Detalle de decisiones

### `DEC-01` — Hardware local de inferencia y modelos *(Resuelta en [ADR-0001](adr/0001-entorno-local-y-primer-corte-vertical.md), [ADR-0002](adr/0002-contenerizacion-total-docker.md) y [ADR-0003](adr/0003-stack-hibrido-go-python-y-model-runner.md))*
- **Decisión:** desarrollo e inferencia inicial en el portátil local (**Apple M3 Max, 48 GB de memoria unificada**, `macOS 26.6.2`) bajo la regla **100 % en Docker** ([ADR-0002](adr/0002-contenerizacion-total-docker.md)).
- **Motor LLM activado en macOS:** **Docker Model Runner** (`docker desktop enable model-runner --tcp=12434`), con aceleración Metal nativa para M3 Max y acceso desde contenedores vía `LLM_BASE_URL` compatible con OpenAI. Los backends (`llama.cpp`, `mlx`, `vllm`) se instalarán al descargar el primer modelo en Fase 1.
- **Portabilidad institucional:** en servidores Linux se mantiene la misma interfaz OpenAI (`LLM_BASE_URL`) apuntando a `vLLM` u `ollama/ollama` con GPU *passthrough*.

### `DEC-02` — Stack tecnológico del núcleo y servidores MCP *(Resuelta en [ADR-0003](adr/0003-stack-hibrido-go-python-y-model-runner.md))*
- **Decisión:** arquitectura **híbrida Go + Python 3.12+ (`uv`)** íntegramente contenerizada en Docker:
  - **Go:** servidores MCP de red e infraestructura (`services/mcp-net-discovery`) y CLI operativa (`cmd/adminctl`), aprovechando concurrencia, bajo consumo y controles deterministas.
  - **Python 3.12+ (`uv`):** núcleo orquestador (`services/orchestrator`), gestión de `agent.yaml`, bucle de *tool calling*, integración con PostgreSQL/`pgvector`, *Audit Log* y futuras *evals*.
- **Estructura prevista:** detallada en [ADR-0003](adr/0003-stack-hibrido-go-python-y-model-runner.md).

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
