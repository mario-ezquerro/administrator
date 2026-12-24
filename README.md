<p align="center">
  <img src="assets/logo.webp" alt="Administrator — Global Network Control" width="380" />
</p>

# administrator

Plano de control agéntico **100 % local (on-premise)** para la operación, documentación y gobierno de infraestructura institucional.

Inspirado con humor en el *Administrator* de *Phineas y Ferb* (ese sistema central capaz de controlar toda la infraestructura desde un único punto), pero diseñado con rigor de ingeniería institucional como el sucesor natural de los portales web CRUD, las wikis obsoletas y las CMDB mantenidas a mano.

## Tesis central

- **Operación *Intent-First*:** en lugar de navegar decenas de formularios y paneles web (Proxmox, vSphere, Portainer, wikis, tickets), los operadores expresan qué necesitan en lenguaje natural y el sistema investiga, planifica y coordina.
- **Cerebro probabilístico, manos deterministas:** la IA local razona, consulta estado y genera código/planes; la ejecución real ocurre únicamente mediante herramientas deterministas (OpenTofu/Terraform, Ansible, manifiestos declarativos, APIs tipadas y GitOps).
- **100 % local y soberano:** inferencia, memoria, secretos, repositorios y auditoría residen íntegramente en la infraestructura de la institución (preparado para entornos aislados / *air-gapped*).
- **100 % contenerizado en Docker:** todo componente ejecutable se despliega de forma reproducible y aislada mediante Docker Compose, sin dependencias instaladas en el host.
- **Agentes pequeños, especializados y enchufables:** en vez de un bot monolítico con acceso ilimitado, `administrator` orquesta agentes modulares definidos por contrato que se crean a medida según las necesidades reales del entorno.

## Estado actual

**Fase 0 completada para el arranque de Fase 1.**  
La documentación fundacional y las decisiones base para la Fase 1 (`DEC-01`, `DEC-02`, `DEC-04`) están resueltas en los ADRs: ejecución 100 % en Docker, stack híbrido Go + Python, Docker Model Runner activado y primer corte vertical de análisis de red/servicios N0. Listo para iniciar el *scaffold* de Fase 1.

## Documentación

| Documento | Descripción |
| --- | --- |
| [01 — Visión y Estrategia](docs/01-vision-y-estrategia.md) | Tesis frente a los frontales web clásicos, alcance institucional, principios rectores y anti-objetivos. |
| [02 — Arquitectura](docs/02-arquitectura.md) | Diseño en 6 capas, diagrama de flujo, recorrido extremo a extremo y modelo de amenazas. |
| [03 — Contrato de Agentes y MCP](docs/03-contrato-agentes-y-mcp.md) | Especificación declarativa `agent.yaml`, reglas para servidores MCP locales y ciclo de vida de agentes. |
| [04 — Hoja de Ruta](docs/04-hoja-de-ruta.md) | Fases incrementales por cortes verticales, entregables, criterios de salida y métricas de éxito. |
| [05 — Decisiones Abiertas](docs/05-decisiones-abiertas.md) | Preguntas pre-ADR (`DEC-01` a `DEC-06`) que deben resolverse antes de implementar la Fase 1. |
| [ADR-0001 — Entorno Local y Primer Corte Vertical](docs/adr/0001-entorno-local-y-primer-corte-vertical.md) | Hardware local confirmado (Apple M3 Max, 48 GB), motor LLM previsto y primer corte vertical de análisis de red N0. |
| [ADR-0002 — Contenerización Total con Docker](docs/adr/0002-contenerizacion-total-docker.md) | Regla global de ejecución en Docker Compose, opciones de inferencia LLM y alcance L3/L4/L7 de red en macOS/Linux. |
| [ADR-0003 — Stack Híbrido (Go + Python) y Docker Model Runner](docs/adr/0003-stack-hibrido-go-python-y-model-runner.md) | Arquitectura híbrida Go (MCP red/CLI) + Python (orquestador/agentes), Docker Model Runner activado y estructura inicial de Fase 1. |

## Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0 (GPL-3.0)**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
