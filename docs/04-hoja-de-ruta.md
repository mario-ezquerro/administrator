# 04 — Hoja de Ruta

## 1. Estrategia de entrega

El principal riesgo en proyectos como `administrator` es intentar conectar todos los sistemas institucionales (Proxmox, VMware, Kubernetes, Docker, redes, Git, CI/CD, IaC y observabilidad) desde el primer día.

Para evitar un proyecto sobredimensionado o bloqueado, la hoja de ruta avanza por **cortes verticales incrementales**: primero un núcleo pequeño con un caso real completo de extremo a extremo, y después expansión horizontal añadiendo nuevos agentes bajo el mismo contrato.

---

## 2. Fases del plan

### Fase 0 — Estrategia, Arquitectura y Decisiones Base *(Actual)*
- **Objetivo:** alinear visión, límites de seguridad, arquitectura por capas y decisiones técnicas fundacionales antes de escribir código.
- **Entregables:**
  - Documentación estratégica y arquitectónica en `docs/`.
  - Resolución de las decisiones pre-ADR en [05-decisiones-abiertas.md](05-decisiones-abiertas.md).
  - Registro formal de ADRs iniciales (hardware/modelos, stack del núcleo, entorno objetivo inicial).
- **Criterios de salida:** `DEC-01` a `DEC-06` decididas y aprobadas; primer corte vertical concreto seleccionado.

---

### Fase 1 — Núcleo Mínimo + Primer Agente de Solo Lectura (Nivel 0)
- **Objetivo:** demostrar que el motor agéntico local funciona de forma fiable, rápida y auditable sin riesgo alguno de mutación.
- **Entregables:**
  - LLM Gateway local configurado (enrutado al menos hacia un modelo `fast` y preparado para `reasoning`).
  - Núcleo orquestador mínimo capaz de cargar `agent.yaml` y ejecutar flujos N0.
  - CLI inicial (`adminctl`) para lanzar consultas e inspeccionar ejecuciones.
  - Audit Log inmutable (*append-only*) y base PostgreSQL para inventario vivo básico.
  - Primer servidor MCP estrictamente de solo lectura y agente `cmdb-doc` (descubrimiento e inventario real de un primer dominio).
- **Criterios de salida:**
  - Consultas de estado real respondidas desde `adminctl` en local sin salir de la red.
  - Inventario persistido en PostgreSQL y trazas completas de cada invocación en el Audit Log.
  - Cero herramientas con capacidad de escritura habilitadas en esta fase.

---

### Fase 2 — Ejecución Determinista GitOps + Gobernanza (Niveles 1 y 2)
- **Objetivo:** cerrar el primer ciclo completo de cambio seguro (intención → propuesta IaC → validación → aprobación humana → aplicación).
- **Entregables:**
  - Integración con repositorio Git local y runner determinista de IaC (OpenTofu/Terraform o Ansible).
  - Motor de workflows duraderos con pausa y reanudación HITL.
  - Puerta de Policy-as-Code externa al LLM (al menos cuotas básicas y protección de recursos críticos).
  - Inyección de secretos fuera del contexto del LLM (OpenBao/Vault o mecanismo equivalente aprobado).
  - Mecanismo de aprobación N2 mostrando `plan`/diff exacto antes de aplicar.
- **Criterios de salida:**
  - Un cambio real de bajo riesgo en entorno de laboratorio/staging completado de principio a fin vía Git + aprobación humana.
  - Pruebas automatizadas demostrando que un intento fuera de política es bloqueado aunque el modelo lo solicite.
  - Ninguna credencial presente en los prompts o trazas del modelo.

---

### Fase 3 — Expansión Modular de Agentes de Infraestructura
- **Objetivo:** ampliar capacidades horizontales añadiendo agentes independientes sobre el contrato ya validado.
- **Entregables (priorizados según necesidad real):**
  - `hypervisor`: plantillas, VMs, *snapshots* y estado de clústeres de virtualización.
  - `containers`: despliegue y diagnóstico de stacks Docker/Compose y/o Kubernetes.
  - `network`: gestión de DNS interno, IPAM y propuestas de cambios en VLANs/firewall.
  - `git-cicd`: aprovisionamiento estandarizado de repositorios y pipelines CI/CD locales.
  - Micro-UI opcional estrictamente limitada a supervisión de workflows, *diffs* y aprobaciones N2.
- **Criterios de salida:** cada nuevo agente entra con su `agent.yaml`, pruebas de *sandbox*, conjunto mínimo de *evals* y aprobación explícita de políticas antes de habilitar N2.

---

### Fase 4 — Operación Reactiva, Observabilidad y Evaluación Continua
- **Objetivo:** pasar de operación puramente reactiva ante peticiones humanas a asistencia proactiva sobre la salud del sistema.
- **Entregables:**
  - Agente `sre-watchdog` conectado por webhooks a alertas, logs y métricas locales.
  - Detección automática de *drift* entre Git e infraestructura real por `cmdb-doc`.
  - Propuestas automáticas de diagnóstico de causa raíz y PRs de remediación (manteniendo HITL en N2).
  - Suite continua de benchmarking para comparar nuevos modelos locales (precisión de *tool calling*, latencia y consumo de VRAM).
- **Criterios de salida:** reducción medible del tiempo medio de diagnóstico (MTTD) y alertas enriquecidas con contexto verificable sin falsos cambios autónomos en producción.

---

## 3. Métricas de éxito del proyecto

| Métrica | Qué mide |
| --- | --- |
| **Mutaciones no aprobadas en producción** | Debe ser estrictamente **0** (invariante de seguridad). |
| **Precisión de *tool calling* en local** | Porcentaje de llamadas válidas al primer intento sobre la batería de *evals* interna. |
| **Tiempo de aprovisionamiento estándar** | Reducción del tiempo desde la petición hasta el entorno listo y documentado. |
| **Cobertura de inventario vivo y *drift*** | Porcentaje de activos detectados automáticamente y tiempo hasta alertar divergencias. |
| **Completitud de auditoría** | 100 % de ejecuciones N1/N2 trazables desde la intención original hasta el resultado final. |
