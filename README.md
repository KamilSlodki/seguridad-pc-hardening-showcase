# Seguridad PC · Hardening Framework (Windows) — Showcase

**Engineered by [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/)** · Valencia, España · Remote-first

**Framework metodológico de seguridad y hardening defensivo para PC Windows, estructurado en 10 dominios técnicos (baseline · superficie · parching · credenciales · navegador · red & firewall · persistencias · backups · detección · iteraciones) con modelo de 3 capas (prevención · detección · recuperación), 3 reglas bloqueantes operativas (R1 read-first lectura completa antes de modificar · R2 privacidad outputs operativos fuera del scope público · R3 scope locking cada iteración toca un dominio único), suite de scripts PowerShell read-only para diagnóstico, ADRs versionados con plantilla fija (contexto · decisión · alternativas · consecuencias · plan rollout · plan rollback), bootstrap formal por fases (Fase 0 inventario · Fases 1..N por dominio) y disciplina de documentación arc42 + ADR + runbooks. Stack PowerShell · Markdown · YAML.**

[![Type](https://img.shields.io/badge/type-showcase%20%C2%B7%20metodolog%C3%ADa-blue.svg)](#sobre-este-showcase)
[![Status](https://img.shields.io/badge/status-iteraci%C3%B3n%201%20cerrada%20%C2%B7%20en%20mantenimiento-success.svg)](#estado)
[![Role](https://img.shields.io/badge/role-B2B%20Delivery%20Engineer%20%C2%B7%20Defensive%20Engineering-blueviolet.svg)](#contacto)
[![Engineering Doctrine](https://img.shields.io/badge/engineering%20doctrine-5%20protocols-9cf.svg)](#sistema-operativo-de-ingeniería)
[![Scope](https://img.shields.io/badge/scope-PC%20Windows%20%C2%B7%20defensive%20only-9cf.svg)](#alcance)
[![Stack](https://img.shields.io/badge/stack-PowerShell%20%7C%20Markdown%20%7C%20YAML-informational.svg)](#stack-técnico)

> **Nota sobre alcance del showcase**: por **prioridad de seguridad**, este repositorio describe **únicamente la metodología y la disciplina de ingeniería defensiva**. Outputs operativos, listados de software, versiones de paquetes, configuraciones específicas, scripts completos de diagnóstico e iteraciones con TASK_SPECs concretos quedan fuera del scope del showcase. El subset técnico mostrado es la **arquitectura metodológica** que demuestra disciplina de ingeniería aplicada a hardening defensivo sin exponer superficie de ataque.

---

## Sobre este showcase

Framework metodológico de **seguridad y hardening defensivo de PC Windows**. El valor del showcase es **metodológico-arquitectónico**: demuestra que la misma disciplina de ingeniería aplicada en proyectos B2B (stage-gate · ADRs · invariantes · read-first · scope locking · verificación adversarial) se aplica al hardening de un PC con resultados auditables.

**No es**:
- Software de seguridad comercial o framework reutilizable como producto.
- Auditoría de seguridad para clientes (eso vive en proyectos B2B independientes con su propio scope).
- Sustituto de EDR/XDR/MDR profesional.

**Es**:
- Disciplina de ingeniería aplicada al hardening de un PC con el mismo rigor que cualquier sistema de producción.
- Trazabilidad de decisiones de hardening con ADRs versionados.
- Reducción documentada de superficie de ataque medible iteración por iteración.

---

## El problema

Un PC Windows que opera con datos sensibles (proyectos bajo NDA · credenciales de múltiples plataformas · información operativa de negocio) es un activo crítico que merece **el mismo rigor de ingeniería que cualquier sistema de producción**. Sin embargo, la práctica habitual del hardening de estaciones de trabajo está plagada de antipatrones:

| Antipatrón sistémico | Patrón aplicado en este framework |
|---|---|
| Modificar configuraciones de seguridad sin haber leído primero la configuración actual → introducir regresiones no detectables | **R1 Read-First obligatoria**: antes de modificar cualquier configuración del sistema, ejecutar primero la captura read-only completa del estado actual. Solo después se propone cambio. |
| Cambios masivos cross-dominio en una sola sesión → imposible rastrear qué cambio causó qué efecto | **R3 Scope Locking**: cada iteración toca un único dominio (de los 10 definidos). Una iteración = un dominio = un commit = un ADR. |
| Hardening sin línea base → no se puede medir mejora ni detectar deriva | **Fase 0 Baseline obligatoria**: inventario completo del estado del PC antes de cualquier intervención. Sin baseline no se inicia ninguna iteración. |
| Configuraciones sensibles documentadas en repos públicos → mapa de superficie de ataque entregado al adversario | **R2 Privacidad estricta**: outputs operativos quedan fuera del scope del showcase. El material público solo contiene metodología. |
| Decisiones de hardening sin documentar → pérdida de contexto al volver meses después; cambios incomprensibles | **ADRs versionados** con plantilla fija: contexto · decisión · alternativas evaluadas · consecuencias · plan rollout · plan rollback. |
| Sin separación prevención / detección / recuperación → enfoque solo preventivo deja brechas críticas | **Modelo 3 capas explícito**: prevención (reducir superficie) · detección (alertar ante anomalía) · recuperación (backups testeados con drill periódico). Las 3 obligatorias. |
| Modificar reglas de firewall sin plan de rollback documentado → pérdida de conectividad sin forma de revertir rápido | **Plan rollback obligatorio en cada ADR**: comando o procedimiento exacto para revertir el cambio, testeado antes de aplicar. |
| Tracking de iteraciones en notas sueltas → no hay continuidad ni medición | **Suite de iteraciones numeradas** con bootstrap formal y TASK_SPECs (no publicados) · cada iteración cierra con métrica observable de superficie reducida. |
| Backups asumidos sin restore drill → falsa sensación de seguridad | **Restore drill periódico**: la capa de recuperación incluye prueba real de restauración, no solo "tener backups". |
| Mezclar audit defensivo de un PC con engagement profesional → contaminación de scope | **Aislamiento absoluto**: este framework NO se ofrece como servicio · NO audita PCs de terceros · NO replica configuraciones a clientes. |

---

## Los 10 dominios técnicos

Taxonomía cerrada que estructura todo el framework. Cada dominio es scope independiente (R3 scope locking).

| # | Dominio | Foco metodológico |
|---|---|---|
| 00 | **Baseline** | Inventario read-only del estado actual antes de cualquier intervención |
| 01 | **Superficie** | Reducción de superficie de ataque (software innecesario · servicios · puertos · features OS) |
| 02 | **Parching** | Política y cadencia de actualizaciones del OS y software crítico |
| 03 | **Credenciales** | Gestión de credenciales · MFA obligatorio · password manager · rotación |
| 04 | **Navegador** | Hardening de navegadores · extensiones revisadas · políticas de cookies y storage |
| 05 | **Red y firewall** | Reglas de firewall · DNS hardening · network segmentation cuando aplica |
| 06 | **Persistencias** | Auditoría de mecanismos de persistencia legítimos vs sospechosos |
| 07 | **Backups** | Estrategia de backups · cifrado · drill de restauración |
| 08 | **Detección** | Indicadores observables · alertas locales · revisión periódica de logs |
| 09 | **Iteraciones** | Suite formal de TASK_SPECs versionados (fuera del scope público por privacidad R2) |

---

## Modelo de 3 capas

Toda intervención clasifica en una de las 3 capas:

```
┌─────────────────────────────────────────────────────┐
│  RECUPERACIÓN — backups testeados con drill         │
│  (qué hacer cuando lo demás falla)                  │
├─────────────────────────────────────────────────────┤
│  DETECCIÓN — alertas + revisión periódica de logs   │
│  (saber que algo está pasando)                      │
├─────────────────────────────────────────────────────┤
│  PREVENCIÓN — reducir superficie de ataque          │
│  (que la cosa no pase)                              │
└─────────────────────────────────────────────────────┘
```

Las 3 capas son **obligatorias y complementarias**. Un dominio cubierto solo con prevención sin detección ni recuperación está incompleto.

---

## Las 3 reglas bloqueantes

Documentadas formalmente en ADR propio. Cualquier intervención que viole una de las 3 reglas se bloquea automáticamente.

### R1 — Read-First

Antes de modificar cualquier configuración del sistema, primero ejecutar la captura read-only completa del estado actual del dominio afectado. Sin baseline previa, NO se procede.

**Por qué**: regresiones invisibles. Si modificas sin haber leído primero, no puedes detectar qué cambió por tu acción vs qué ya estaba así. Convierte cada acción en un experimento sin grupo de control.

### R2 — Privacidad

Outputs operativos quedan fuera del scope del material publicado. El material público (este showcase) solo contiene **metodología**.

**Por qué**: el output de un baseline detallado es un mapa de superficie de ataque entregado al adversario. Publicar datos operativos concretos da al atacante exactamente la información que necesita para construir un ataque dirigido.

### R3 — Scope Locking

Cada iteración toca un único dominio. Una iteración = un dominio = un commit = un ADR. Prohibido tocar 2+ dominios en una misma intervención.

**Por qué**: trazabilidad causa-efecto. Si tocas firewall y persistencias en la misma sesión y algo se rompe, no sabes cuál de los dos fue. Scope locking convierte cada cambio en testeable de forma aislada con plan de rollback claro.

---

## Stack técnico

| Capa | Tecnología | Rol |
|---|---|---|
| **Scripting** | PowerShell | Diagnóstico read-only del estado del PC |
| **Documentación** | Markdown + YAML frontmatter | ADRs · runbooks · TASK_SPECs |
| **Versionado** | Git | Trazabilidad de cada iteración con ADR asociado |

NO se usa: herramientas de seguridad ofensivas, scanners agresivos, software de tercero que requiera privilegios elevados sin auditoría previa. **Defensive only**.

---

## Patterns metodológicos diferenciadores

### 1. Bootstrap formal por fases

```
Fase 0 — Bootstrap
  └─ Inventario read-only completo (10 dominios)
  └─ Identificación de gaps vs modelo 3 capas
  └─ Priorización de iteraciones según riesgo

Fases 1..N — Iteraciones (una por dominio)
  └─ R1 baseline read-only del dominio
  └─ ADR propuesto con plan rollout + plan rollback
  └─ Aplicación del cambio
  └─ Verificación post-cambio (estado vs ADR esperado)
  └─ Métrica observable de superficie reducida
```

### 2. ADRs con plantilla fija

Cada decisión de hardening se documenta con la misma plantilla:

```yaml
adr_id: <ID>
fecha: YYYY-MM-DD
dominio: <uno de los 10>
contexto: <qué problema o riesgo se aborda>
decisión: <qué se hace exactamente>
alternativas: <qué se evaluó y se descartó · por qué>
consecuencias: <impacto positivo + impacto negativo + nuevas dependencias>
plan_rollout: <pasos exactos para aplicar el cambio>
plan_rollback: <pasos exactos para revertir si algo falla>
métrica: <indicador observable que confirma efectividad>
```

### 3. Read-first como invariante

Cada script de diagnóstico es read-only por construcción. Revisión manual + convención de naming aseguran que no se cuela un script que modifique estado sin pasar antes por baseline + ADR.

### 4. Aislamiento absoluto del framework

- Este framework NO audita PCs de terceros.
- NO se ofrece como servicio.
- NO se replica para clientes en engagements profesionales.
- NO comparte código ni scripts entre instancias.

El aislamiento es deliberado: previene contaminación de scope entre instancias y reduce blast radius de cualquier configuración derivada.

---

## Estado

Framework formalizado, con su primera iteración cerrada y en mantenimiento:

- **Iteración 1 cerrada (mayo de 2026)**: baseline de solo lectura completado y una primera remediación acotada ejecutada y verificada sobre los hallazgos prioritarios.
- **Iteraciones siguientes** especificadas (credenciales · superficie) y pendientes de ejecutar; sin intervenciones nuevas desde entonces. El baseline queda como referencia para medir deriva cuando se retomen.
- **Reglas R1/R2/R3** documentadas y operativas.
- **ADRs versionados** con plantilla fija.
- **Modelo 3 capas** documentado y aplicado.
- **Bootstrap formal por fases** establecido.
- **Detalles operativos** fuera del scope público por privacidad R2.

---

## Alcance

| In-scope | Out-of-scope |
|---|---|
| Hardening defensivo de PC Windows | PCs de terceros · clientes · familiares |
| Reducción de superficie · detección · recuperación | Operaciones ofensivas · pentest · red team |
| Documentación metodológica | Software comercial · servicio gestionado |
| ADRs y runbooks versionados | Outputs reales con datos del sistema (privacidad R2) |

---

## Donde se aplica este patrón

El patrón "**hardening defensivo con baseline obligatorio · scope locking por dominio · ADRs versionados · modelo 3 capas · privacidad estricta de outputs**" es **horizontal a cualquier intervención sobre un sistema crítico que requiere trazabilidad y reversibilidad**:

- Hardening de servidores de producción con disciplina change-management.
- Compliance hardening (CIS · NIST · ISO 27001) con trazabilidad de controles.
- Lockdown de estaciones de trabajo en entornos regulados.
- Gestión de cambios en infraestructura cloud con plan rollback obligatorio.
- Configuration management defensivo en entornos heterogéneos.

Los patterns metodológicos (read-first · scope locking · ADRs con rollback · modelo 3 capas · privacidad de outputs · taxonomía cerrada de dominios) son **horizontales a cualquier intervención técnica donde la trazabilidad de quién cambió qué y por qué es requisito**.

---

## Sistema operativo de ingeniería

Este proyecto se desarrolló bajo el sistema operativo de ingeniería propio del autor, replicado cross-proyecto en múltiples proyectos del ecosistema:

- **Automation Engineering Protocol** — stage-gate horizontal de cambio: change-spec → guard layer → release train → rollback playbook.
- **Prompt Engineering Protocol** — diseño modular con catálogo cerrado de patrones (no aplicable aquí, framework determinista sin LLM).
- **Post-Development Verification Protocol** — 4 niveles (estática · integración · canarios E2E · observabilidad).
- **Post-Development Gates** — gates pre-merge / pre-deploy / post-deploy con checklist bloqueante.
- **Frozen Zones & Regression Prevention** — CONFIG vs HEALTH · auditoría holística periódica.

Cada decisión estructural se documenta como ADR versionada. Cada cambio significativo pasa por `verify-findings` adversarial. Disciplina doctrinal cross-proyecto consolidada. La documentación es activo de primera clase.

Protocolo de documentación detallado (arc42 + ADR + runbooks + postmortems) en [`docs/documentation-protocol.md`](docs/documentation-protocol.md).

*Detalles operativos quedan fuera del scope público por prioridad de seguridad.*

---

## Contacto

**Kamil Slodki** — Valencia, España

- Email: `solutions.satdata@gmail.com`
- LinkedIn: [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/)
- Portfolio: [satdata-portfolio](https://github.com/KamilSlodki/satdata-portfolio)

Disponible para **founding / staff AI roles** (remote · full-time + equity) y **B2B consulting / fractional CTO engagements** (retainer · day-rate · proyectos cerrados). Para consultas técnicas concretas, briefings de proyecto o detalles de compensación, escribir directamente al email comercial.
