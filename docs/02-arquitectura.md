# 02 — Arquitectura

## 1. Visión general de 6 capas

`administrator` se diseña como un **plano de control agéntico desacoplado**. Separar la intención, la coordinación, las herramientas, la seguridad y la inferencia permite evolucionar modelos o tecnologías de infraestructura sin reescribir el núcleo.

```mermaid
flowchart TD
    subgraph L1["1. Capa de Interfaz (Intent-First)"]
        CLI["CLI / TUI (adminctl)"]
        CHAT["Chat interno (Matrix / Mattermost)"]
        HOOKS["Webhooks y alertas"]
        MICROUI["Micro-UI (estado, diffs y aprobaciones)"]
    end

    subgraph L2["2. Núcleo Orquestador"]
        PLANNER["Planner / Router"]
        WORKFLOW["Motor de workflows duraderos (estado y pausas HITL)"]
        REGISTRY["Registro dinámico de agentes"]
    end

    subgraph L3["3. Ecosistema de Agentes Especializados"]
        AG_HYP["hypervisor"]
        AG_NET["network"]
        AG_IAC["iac"]
        AG_CTR["containers"]
        AG_GIT["git-cicd"]
        AG_DOC["cmdb-doc"]
        AG_SRE["sre-watchdog"]
    end

    subgraph L5["5. Gobernanza, Seguridad y Políticas"]
        POLICY["Policy-as-Code (OPA / Cedar)"]
        SECRETS["Secretos efímeros (OpenBao / Vault)"]
        AUDIT["Audit Log inmutable"]
    end

    subgraph L4["4. Capa de Herramientas y Ejecución"]
        MCP["Servidores MCP locales por dominio"]
        GITOPS["Git local + CI/CD (OpenTofu / Ansible / Compose / Helm)"]
        INFRA["Infraestructura on-premise (Proxmox / VMware / K8s / Red)"]
    end

    subgraph L6["6. Inferencia y Memoria 100 % Local"]
        LLM["LLM Gateway local (routing fast / reasoning)"]
        PG["PostgreSQL (inventario vivo y estado)"]
        VEC["pgvector (runbooks e historial)"]
    end

    L1 --> PLANNER
    PLANNER --> WORKFLOW
    REGISTRY --> WORKFLOW
    WORKFLOW --> L3
    L3 --> LLM
    L3 --> PG
    L3 --> VEC
    L3 --> POLICY
    POLICY --> AUDIT
    POLICY --> MCP
    SECRETS --> MCP
    MCP --> GITOPS
    GITOPS --> INFRA
    MCP --> INFRA
    MICROUI -. "Aprobación N2" .-> WORKFLOW
    CLI -. "Aprobación N2" .-> WORKFLOW
    CHAT -. "Aprobación N2" .-> WORKFLOW
```

---

## 2. Descripción de capas

### Capa 1 — Interfaz (*Intent-First*)
Expone múltiples puntos de entrada hacia el mismo núcleo, evitando un portal CRUD tradicional:
- **CLI / TUI (`adminctl`):** interfaz primaria para técnicos de sistemas y automatización por scripts.
- **Chat institucional (Matrix / Mattermost):** peticiones colaborativas, resúmenes de estado y solicitudes de aprobación trazables por usuario.
- **Webhooks / eventos:** entrada desde sistemas de monitorización o CI/CD para disparar investigaciones de nivel N0/N1.
- **Micro-UI de supervisión:** interfaz mínima estrictamente orientada a visualizar workflows en curso, inspeccionar *diffs* / `plan` y aprobar o rechazar acciones N2.

### Capa 2 — Núcleo Orquestador
Actúa como coordinador central sin conocer los detalles internos de cada tecnología:
- **Planner / Router:** interpreta la intención, consulta el registro de agentes y descompone peticiones complejas en un grafo de tareas (DAG).
- **Motor de workflows duraderos:** persiste cada paso para tolerar reinicios, gestionar reintentos acotados y **pausar la ejecución en puntos HITL (*Human-in-the-Loop*)** hasta recibir aprobación humana.
- **Registro dinámico de agentes:** carga en caliente o al inicio las definiciones declarativas (`agent.yaml`) descritas en [03-contrato-agentes-y-mcp.md](03-contrato-agentes-y-mcp.md).

### Capa 3 — Ecosistema de Agentes Especializados
Catálogo inicial previsto (se incorporarán de forma incremental):

| Agente | Ámbito principal | Nivel máximo típico |
| --- | --- | --- |
| `hypervisor` | Gestión e inventario de VMs, plantillas y *snapshots* (Proxmox / VMware). | N2 (vía IaC/aprobación) |
| `network` | VLANs, IPAM, DNS interno, balanceadores y propuestas de reglas de firewall. | N2 |
| `iac` | Generación, validación y planificación de módulos OpenTofu/Terraform y playbooks Ansible. | N1 (PR/plan) / N2 (apply) |
| `containers` | Stacks Docker/Compose y despliegues en clústeres Kubernetes locales. | N1 / N2 |
| `git-cicd` | Creación y configuración de repositorios locales, permisos y pipelines CI/CD. | N1 / N2 |
| `cmdb-doc` | Descubrimiento continuo, detección de *drift* y mantenimiento automático del inventario y la documentación. | N0 / N1 |
| `sre-watchdog` | Correlación de alertas, lectura de logs/métricas, diagnóstico de causa raíz y propuesta de remediación. | N0 / N1 |

### Capa 4 — Capa de Herramientas y Ejecución
- **Servidores MCP locales:** encapsulan el acceso a cada dominio técnico (hipervisor, Git, IaC, K8s, DNS) con esquemas tipados, salidas compactas y modos `dry-run` obligatorios.
- **Ejecución GitOps:** los cambios estructurales se materializan como commits y *Pull Requests* en el Git local, se validan en CI y se aplican mediante OpenTofu, Ansible o controladores GitOps.

### Capa 5 — Gobernanza, Seguridad y Políticas
Opera de manera **ortogonal y externa al LLM**. Toda invocación de herramienta que cruce hacia MCP pasa obligatoriamente por este control:
- **Policy-as-Code (OPA / Cedar):** evalúa políticas deterministas (entorno, etiquetas, cuotas, ventanas de mantenimiento, identidad del solicitante y nivel de riesgo).
- **Gestión de secretos (OpenBao / Vault):** los servidores MCP obtienen credenciales efímeras y de mínimo privilegio; **ningún secreto se inyecta en el contexto del LLM**.
- **Audit Log inmutable (*append-only*):** almacena petición original, identidad, plan generado, llamadas a herramientas, veredicto de política, aprobador humano y resultado de ejecución.

### Capa 6 — Inferencia y Memoria 100 % Local
- **LLM Gateway local:** abstrae el motor de inferencia (por ejemplo `vLLM`, `llama.cpp` u `Ollama`) y enruta según complejidad:
  - *Tier `fast`* (modelos ligeros de 8B–14B): clasificación, resúmenes, lectura de logs y llamadas simples a herramientas.
  - *Tier `reasoning`* (modelos de 32B–70B+ o MoE local): planificación multi-agente, generación de OpenTofu/Ansible y diagnóstico complejo.
- **Inventario vivo y estado (PostgreSQL):** modelo relacional/grafo del estado observado de la infraestructura (sustituye la CMDB estática manual).
- **Memoria semántica (`pgvector`):** *runbooks* institucionales, decisiones pasadas, topologías de referencia e historial de incidentes para RAG local.

---

## 3. Flujo extremo a extremo (caso ejemplo)

**Petición del operador:** *«Da de alta un entorno de staging para el servicio `portal-pagos`: repositorio en Git local con CI básico, VM con Docker en la VLAN de staging y registro DNS interno.»*

1. **Entrada e identidad:** la petición entra por `adminctl` o chat interno autenticada contra el directorio institucional.
2. **Planificación:** el `Planner` crea un workflow duradero y asigna subtareas a `cmdb-doc` (N0), `git-cicd` (N1), `iac` (N1) y `network` (N1/N2).
3. **Observación (N0):** `cmdb-doc` consulta PostgreSQL y el estado real para confirmar nombre libre, siguiente IP disponible en la VLAN de staging y capacidad del hipervisor.
4. **Propuesta determinista (N1):**
   - `git-cicd` propone la estructura del repositorio y pipeline.
   - `iac` genera los ficheros OpenTofu/Ansible en una nueva rama Git y ejecuta `tofu plan`.
   - `network` prepara la entrada DNS y verifica que no colisiona con registros existentes.
5. **Validación de políticas:** OPA verifica que la VM respeta las cuotas de staging, no toca VLANs de producción y usa imágenes base aprobadas.
6. **Pausa HITL (N2):** el workflow queda en espera y muestra al operador un resumen compacto con el `plan`/diff exacto de OpenTofu, los cambios de red y el enlace a la rama/PR.
7. **Aprobación y aplicación:** tras la aprobación humana (registrada en el Audit Log), el pipeline/MCP aplica los cambios de forma determinista con credenciales efímeras.
8. **Verificación y cierre:** `cmdb-doc` comprueba salud básica, actualiza automáticamente el inventario vivo y registra la operación en la memoria semántica del sistema.

---

## 4. Modelo de amenazas y mitigaciones clave

| Amenaza | Vector típico | Mitigación arquitectónica |
| --- | --- | --- |
| ***Prompt injection* indirecto** | Texto malicioso dentro de logs, nombres de VM, issues Git o ficheros de configuración leídos por un agente. | Delimitación estricta entre datos y órdenes; permisos mínimos por agente; Policy-as-Code fuera del LLM; aprobación humana obligatoria en N2. |
| **Alucinación de llamada destructiva** | El modelo genera un identificador erróneo o solicita borrar el recurso equivocado. | Prohibición de ejecución directa de borrado sin `plan`/`diff` + aprobación N2; validación de etiquetas protegidas (`env=prod`) en OPA y en el servidor MCP. |
| **Fuga de secretos al contexto del LLM** | Lectura accidental de `.env`, *tokens*, certificados o estados de Terraform con contraseñas. | Inyección de credenciales exclusivamente en el runtime del servidor MCP; filtrado/redacción previa de salidas antes de devolverlas al modelo; OpenBao/Vault con secretos efímeros. |
| **Deriva (*drift*) entre Git y la realidad** | Cambios manuales hechos directamente en Proxmox/ESXi/K8s fuera del sistema. | Escaneo periódico de solo lectura por `cmdb-doc` (N0) comparando estado real frente a Git/SSOT y generando alertas o PRs de reconciliación. |
| **Bucles o consumo descontrolado** | Un agente reintenta indefinidamente una operación fallida saturando la GPU local o la API. | Límites duros por workflow y por agente (`max_steps`, *timeout*, presupuesto de tokens, *circuit breaker*). |
