# 03 — Contrato de Agentes y MCP

## 1. Principio de extensibilidad modular

En `administrator`, añadir una nueva capacidad (por ejemplo, gestionar un nuevo tipo de firewall, una cabina de almacenamiento o un gestor de copias de seguridad) **no debe requerir modificar el código del núcleo orquestador**.

Cada agente es un módulo autónomo compuesto por:
1. Un manifiesto declarativo (`agent.yaml`).
2. Un archivo de instrucciones de dominio acotadas (`prompt.md`).
3. Referencias a uno o más servidores **MCP** locales y la lista blanca exacta de herramientas permitidas.
4. Reglas de política vinculadas (OPA/Cedar) y una batería mínima de pruebas de evaluación.

---

## 2. Contrato declarativo (`agent.yaml`)

El siguiente ejemplo ilustra el contrato propuesto para un agente especializado en infraestructura como código (`iac-agent`):

```yaml
apiVersion: administrator.local/v1alpha1
kind: AgentSpec
metadata:
  name: iac-agent
  owner: plataforma-infra
  version: 0.1.0
  description: >
    Genera, valida y planifica cambios de infraestructura declarativa
    mediante OpenTofu y Ansible sobre repositorios Git locales.

runtime:
  model_tier: reasoning          # fast | reasoning
  prompt_file: ./prompt.md
  limits:
    max_steps: 12
    timeout_seconds: 300
    max_retries_per_tool: 2

capabilities:
  mcp_servers:
    - name: git-local
      allowed_tools:
        - repo_read_file
        - branch_create
        - commit_changes
        - pr_open
    - name: opentofu-runner
      allowed_tools:
        - tofu_validate
        - tofu_plan
        - tofu_apply_approved

risk_classification:
  repo_read_file: read                 # N0
  tofu_validate: read                  # N0
  branch_create: write_reversible      # N1
  commit_changes: write_reversible     # N1
  pr_open: write_reversible            # N1
  tofu_plan: write_reversible          # N1
  tofu_apply_approved: destructive     # N2 (exige HITL + artifact plan)

governance:
  policy_bundles:
    - policies/iac-quotas.rego
    - policies/protect-prod.rego
  require_dry_run_before:
    - tofu_apply_approved
  approval:
    required_for_risk:
      - destructive
    approver_groups:
      - infra-admins
    include_artifacts:
      - tofu_plan_diff
```

### Semántica de niveles de riesgo
- **`read` (N0):** nunca altera estado persistente; solo inspecciona y devuelve datos compactos.
- **`write_reversible` (N1):** modifica estado aislado o reversible (ramas, PRs, borradores, *plans*, *snapshots*), sujeto a validación de políticas y auditoría.
- **`destructive` (N2):** afecta estado real compartido o productivo o es difícil de revertir. El núcleo **impide su invocación** salvo que exista un artefacto previo de `dry-run`/plan aprobado criptográficamente o mediante registro inmutable por un aprobador autorizado.

---

## 3. Estándar para servidores MCP locales

Los modelos locales tienen ventanas de contexto más sensibles y menor tolerancia al ruido que los grandes modelos comerciales. Por eso, todo servidor MCP construido para `administrator` debe cumplir seis reglas de diseño:

1. **Superficie pequeña (5–10 herramientas por agente):** es preferible varios servidores MCP cohesivos y pequeños que un único servidor con 80 herramientas.
2. **Esquemas JSON estrictos y explícitos:** tipos cerrados, enumeraciones (`enum`), descripciones concisas y valores obligatorios claros para maximizar la fiabilidad del *tool calling* en local.
3. **Salidas compactas y estructuradas:** devolver únicamente los campos útiles para la decisión (nunca volcados JSON crudos de 50 KB ni logs enteros sin paginar/filtrar). Incluir resúmenes y punteros a artefactos completos cuando haga falta.
4. **Modo `dry-run` / `plan` obligatorio en mutaciones:** toda herramienta que cree, modifique o destruya recursos debe ofrecer una vista previa determinista antes de la ejecución real.
5. **Credenciales y alcance fuera del LLM:** el servidor MCP resuelve las credenciales mediante OpenBao/Vault o variables aisladas en su propio proceso y aplica restricciones de RBAC por defecto (por ejemplo, restringir el servidor MCP de staging para que ni siquiera tenga token sobre producción).
6. **Idempotencia y errores accionables:** las operaciones repetibles deben ser seguras; cuando algo falle, devolver errores estructurados que permitan al agente distinguir si debe corregir un parámetro o escalar a un humano.

---

## 4. Ciclo de vida y validación de un agente

Ningún agente pasa a operar contra infraestructura real sin recorrer cuatro etapas:

1. **Definición:** creación de `agent.yaml`, `prompt.md` y lista mínima de herramientas MCP.
2. **Pruebas en *sandbox*:** ejecución contra entorno de laboratorio o *mocks* deterministas de los servidores MCP para verificar manejo de errores y respeto a límites.
3. **Evaluación determinista (*evals*):** batería de escenarios representativos (incluyendo intentos de *prompt injection* y peticiones ambiguas) que comprueba:
   - Que el agente elige las herramientas correctas.
   - Que respeta los límites de pasos y salidas.
   - Que las políticas bloquean sistemáticamente cualquier intento fuera de alcance.
4. **Promoción controlada:** activación progresiva empezando en modo N0 (solo lectura/observación), después N1 (propuestas/PRs) y finalmente N2 con aprobación humana.

> [!NOTE]
> El esquema exacto de `agent.yaml`, el lenguaje de políticas (OPA/Rego vs Cedar) y el SDK de implementación se fijarán cuando se resuelvan las decisiones abiertas en [05-decisiones-abiertas.md](05-decisiones-abiertas.md).
