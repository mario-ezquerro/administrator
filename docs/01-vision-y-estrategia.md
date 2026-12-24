# 01 — Visión y Estrategia

## 1. Contexto y tesis

Durante años, gestionar y documentar infraestructura ha dependido de una colección fragmentada de **frontales web clásicos**: consolas de virtualización, paneles de contenedores, portales internos de formularios CRUD y herramientas de documentación/CMDB (como proyectos previos de corte tradicional tipo *rackdoc*, *gubernator* o *sarrera*).

Ese modelo comparte tres fallos estructurales:

1. **La interfaz escala mal con la complejidad:** cada nueva herramienta añade otra consola, otro conjunto de permisos y más pasos manuales repetitivos.
2. **La documentación siempre llega tarde:** separar la acción real (crear una VM, cambiar una VLAN, desplegar un stack) de su documentación garantiza que el inventario y la realidad diverjan.
3. **Los formularios rígidos no capturan intención operativa:** obligan al técnico a traducir manualmente un objetivo de alto nivel en decenas de clics propensos a error.

La tesis de **`administrator`** es que **los frontales web clásicos han dejado de ser la interfaz primaria de operación**. El presente y el futuro de la administración institucional pasan por **sistemas locales de agentes de IA especializados**, cada uno con un ámbito acotado y herramientas controladas, capaces de entender intención, observar el estado real y proponer cambios reproducibles.

---

## 2. El concepto `administrator`

`administrator` es un **plano de control agéntico on-premise** para instituciones con requisitos estrictos de soberanía del dato, seguridad y trazabilidad.

A partir de una arquitectura modular, su alcance abarca progresivamente el ciclo de vida completo de la infraestructura técnica local:

- **Hipervisores y máquinas virtuales:** Proxmox VE, VMware vSphere/ESXi u otros hipervisores locales.
- **Redes y servicios base:** VLANs, direccionamiento IP, DNS interno, balanceo, reglas de cortafuegos.
- **Contenedores y orquestación:** Docker / Docker Compose y clústeres Kubernetes locales.
- **Código y automatización:** repositorios Git locales (Forgejo/Gitea/GitLab), pipelines CI/CD.
- **Infraestructura como Código (IaC):** OpenTofu/Terraform y Ansible.
- **Inventario vivo y observabilidad:** descubrimiento automático, registro de topología, análisis de logs/métricas y respuesta a incidentes.

---

## 3. Restricciones institucionales no negociables

1. **Soberanía y ejecución 100 % local:** ningún prompt, log, inventario, topología ni credencial sale de la red institucional. La inferencia de LLM debe funcionar localmente (con capacidad para operar en red aislada o *air-gapped*).
2. **Seguridad y auditoría estrictas:** toda acción propuesta, aprobada, rechazada o ejecutada debe quedar registrada de forma inmutable (quién pidió qué, qué agente actuó, qué política evaluó la acción y qué resultado obtuvo).
3. **Ejecución determinista:** el sistema no puede depender de la creatividad del modelo en producción. Los cambios sobre infraestructura deben pasar por APIs tipadas, módulos IaC y validaciones automáticas.
4. **Reversibilidad:** todo cambio estructural debe poder revisarse antes de aplicarse y revertirse mediante historial Git o *snapshots*/*rollbacks* controlados.

---

## 4. Principios rectores

### 4.1 Cerebro probabilístico, manos deterministas
La IA es excelente para interpretar peticiones ambiguas, correlacionar síntomas, redactar configuración y coordinar pasos. Es mala garantizando precisión absoluta al mutar estado. Por ello, **la IA nunca improvisa comandos destructivos libres**: traduce intención en planes y artefactos declarativos que ejecutan herramientas deterministas.

### 4.2 Git como Única Fuente de Verdad (SSOT)
Para cambios estructurales (VMs, redes, servicios, pipelines, políticas), los agentes no operan «en caliente» sobre la consola. Generan cambios en repositorios Git locales (OpenTofu, Ansible, Compose/Helm), permiten que el CI valide sintaxis, políticas y `plan`/`diff`, y solo aplican lo validado. Así se heredan historial, revisión, reproducibilidad y *rollback*.

### 4.3 Autonomía graduada por impacto
No todas las operaciones tienen el mismo riesgo. El sistema aplica tres niveles explícitos:

| Nivel | Tipo de acción | Autonomía |
| --- | --- | --- |
| **N0 — Lectura y diagnóstico** | Consultar inventario, leer logs/métricas, detectar *drift*, actualizar documentación viva. | Totalmente autónomo y auditado. |
| **N1 — Reversible / bajo riesgo** | Crear rama Git, generar código IaC, ejecutar `plan`/`dry-run`, abrir *Pull Request*, tomar *snapshot*. | Autónomo con registro y notificación. |
| **N2 — Impacto / producción / destructivo** | Aplicar cambios en producción, modificar redes/cortafuegos, rotar secretos, destruir recursos. | **Bloqueado** hasta aprobación humana explícita (*Human-in-the-Loop*) con `plan`/`diff` visible. |

### 4.4 Agentes pequeños, especializados y enchufables a medida
En entornos con modelos locales, la especialización supera ampliamente al tamaño bruto. Cada agente tiene un rol estrecho, instrucciones de dominio claras y un conjunto reducido de herramientas (idealmente 5–10). Cuando aparece una nueva necesidad institucional, se añade un agente nuevo por contrato sin reescribir el núcleo.

### 4.5 Seguridad y políticas fuera del alcance del LLM
Las instrucciones del *system prompt* no son un control de seguridad. Las reglas duras (cuotas máximas de CPU/RAM, VLANs permitidas, prohibición de borrar recursos etiquetados como `prod`, alcance de credenciales) se aplican mediante **Policy-as-Code** y validación determinista en la capa de ejecución, fuera del alcance del modelo.

---

## 5. Anti-objetivos (qué NO es `administrator`)

Para evitar que el proyecto pierda foco o comprometa la seguridad:

- **No es otro frontal web CRUD monolítico:** puede existir una micro-vista ligera para observar estado, revisar *diffs* y aprobar acciones N2, pero no un catálogo gigante de formularios manuales.
- **No es un bot con `root` y SSH libre en producción:** no se delega acceso shell irrestricto a un LLM.
- **No reemplaza a Proxmox, Kubernetes, OpenTofu, Ansible ni Git:** los orquesta y reduce su fricción operativa; no reinventa sus motores.
- **No es un producto SaaS dependiente de APIs externas en la nube:** toda dependencia crítica debe tener implementación local operable por la institución.
