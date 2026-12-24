# 05 — Decisiones Abiertas

Antes de pasar de la **Fase 0** a la implementación de la **Fase 1**, es necesario cerrar las siguientes decisiones base. Una vez resueltas, cada una se consolidará como un ADR (*Architecture Decision Record*).

## Resumen

| ID | Decisión | Impacto | Estado |
| --- | --- | --- | --- |
| `DEC-01` | Hardware local de inferencia y selección inicial de modelos | Alto | Abierta |
| `DEC-02` | Stack tecnológico del núcleo orquestador y servidores MCP | Alto | Abierta |
| `DEC-03` | Infraestructura objetivo inicial (hipervisor, Git, IaC, contenedores) | Alto | Abierta |
| `DEC-04` | Primer corte vertical real de extremo a extremo | Alto | Abierta |
| `DEC-05` | Interfaz principal y mecanismo de aprobación HITL | Medio | Abierta |
| `DEC-06` | Requisitos institucionales de cumplimiento, seguridad y retención | Alto | Abierta |

---

## Detalle de decisiones

### `DEC-01` — Hardware local de inferencia y modelos
- **Pregunta:** ¿Con qué hardware local se cuenta para inferencia LLM (GPU/VRAM, RAM unificada, CPU, servidor dedicado) y cuánta concurrencia de agentes se espera?
- **Opciones a evaluar:**
  - Estación / nodo único (16–24 GB VRAM): modelos 8B–14B cuantizados y 32B ajustado; paralelismo muy limitado.
  - Nodo intermedio (48–96 GB VRAM o equivalente en memoria unificada): router real `fast` (8B–14B) + `reasoning` (32B–70B o MoE eficiente).
  - Clúster dedicado de inferencia: alta concurrencia multi-agente con `vLLM`.
- **Por qué bloquea la Fase 1:** condiciona el diseño del *context budget*, el tamaño máximo de los prompts/MCP outputs y la selección del motor (`Ollama`, `llama.cpp` o `vLLM`).

### `DEC-02` — Stack tecnológico del núcleo y servidores MCP
- **Pregunta:** ¿Qué lenguaje y ecosistema se usará para el orquestador, la CLI y los servidores MCP?
- **Opciones a evaluar:**
  - **Python:** máximo ecosistema para IA, agentes, MCP y automatización (ideal para prototipar rápido).
  - **Go:** binario único robusto, excelente concurrencia, gran afinidad con el ecosistema infra/DevOps (Terraform, Kubernetes, CLI `adminctl`).
  - **TypeScript / Node.js:** buen soporte MCP y ágil si se prevé una micro-UI web integrada.
  - **Híbrido (Go en plano de control/CLI + Python en capa agéntica o MCP específicos):** mayor robustez operativa a costa de mantener dos ecosistemas.
- **Por qué bloquea la Fase 1:** define la estructura del repositorio, empaquetado y librerías base.

### `DEC-03` — Infraestructura objetivo inicial
- **Pregunta:** ¿Qué tecnologías concretas existen hoy en el entorno local que `administrator` deberá gestionar primero?
- **Elementos a confirmar:**
  - **Hipervisor:** Proxmox VE, VMware vSphere/ESXi, ambos u otro.
  - **Contenedores:** Docker / Compose, Kubernetes (k3s/RKE2/kubeadm/OpenShift) o ambos.
  - **Git local y CI/CD:** Forgejo, Gitea, GitLab local, Jenkins, Woodpecker, etc.
  - **IaC:** OpenTofu o Terraform; uso actual de Ansible.
  - **Red / DNS / Firewall:** OPNsense/pfSense, Bind/CoreDNS/Pi-hole, NetBox, etc.
  - **Secretos e identidad:** OpenBao/Vault, LDAP/Active Directory, Keycloak/OIDC.

### `DEC-04` — Primer corte vertical real
- **Pregunta:** ¿Cuál será el primer caso de uso real que demostrará el valor de `administrator` de extremo a extremo?
- **Candidatos típicos:**
  - **Opción A (Discovery + CMDB viva, N0):** inventariar automáticamente hipervisor/Docker/red y responder consultas desde CLI.
  - **Opción B (Alta de servicio en staging, N0→N1→N2):** crear repo Git + código OpenTofu/Compose + PR + aprobación + despliegue en laboratorio.
  - **Opción C (Diagnóstico de incidentes, N0):** ante una alerta o caída, leer logs/estado y entregar diagnóstico con runbooks locales.
- **Recomendación actual:** empezar por **Opción A** en Fase 1 y evolucionar inmediatamente hacia **Opción B** en Fase 2.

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
