# Protocolo de documentación

Este proyecto se desarrolló bajo el protocolo de documentación propio del autor, replicado cross-proyecto en múltiples proyectos del ecosistema. **La documentación es activo de primera clase, no afterthought.**

> Este showcase aplica **sanitización extrema por prioridad de seguridad**. Outputs operativos, baselines, listados de servicios, configuraciones específicas, scripts completos de diagnóstico, TASK_SPECs de iteraciones y ADRs específicos del PC quedan fuera del scope del material publicado. El subset técnico mostrado es exclusivamente la **arquitectura metodológica** que demuestra la disciplina de ingeniería sin comprometer superficie de ataque.

---

## 5 capas documentales

### 1. arc42 — Marco de arquitectura del software

Marco estandarizado de 12 secciones. En el material publicado se proyectan únicamente las secciones genéricas (introducción · estrategia de solución · vista de bloques abstracta · conceptos cross-cutting · requisitos de calidad técnica). Secciones con contexto operativo (despliegue · riesgos específicos · contexto del entorno) quedan fuera del scope público.

### 2. C4 — Modelo visual de arquitectura

Por privacidad R2 NO se publican diagramas C4 detallados (revelarían superficie de ataque). El material público se limita a la descripción textual de capas y dominios.

### 3. ADR — Architecture Decision Records

Decisiones estructurales documentadas con plantilla fija (contexto · decisión · alternativas · consecuencias · plan rollout · plan rollback). Los ADRs concretos quedan fuera del scope público. La metodología de ADR es lo único publicado.

### 4. Runbooks operativos

Procedimientos de baseline · iteración por dominio · backup · restore drill · response a incidente. Quedan fuera del scope público por contener referencias a configuraciones, paths y credenciales del entorno.

### 5. Postmortems formales

Cada incidente o falso positivo cierra con postmortem: cronología · causa raíz · acción correctiva (que escala a ADR si aplica) · métrica observable. Quedan fuera del scope público.

---

## Disciplina cross-proyecto

- **Disciplina doctrinal cross-proyecto** consolidada en engineering-playbook.
- **`verify-findings` adversarial**: auditoría con segundo agente independiente. Ratio de ruido objetivo < 15 %.
- **Convenciones**: español · sin emojis decorativos · tono operativo y directo.
- **R1 Read-First** obligatoria antes de cualquier modificación.
- **R2 Privacidad** estricta de outputs.
- **R3 Scope Locking** por dominio.
- **Modelo 3 capas** aplicado en cada iteración.

---

*Detalles operativos quedan fuera del scope público por prioridad de seguridad.*
