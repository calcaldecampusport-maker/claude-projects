# CLAUDE.md — claude-projects

> ## 📦 REPOSITORIO HISTÓRICO
>
> Lo que hay aquí **ya no está en uso**. Se conserva como referencia de cómo se hacía la
> contabilización antes de los pipelines. Verificado el 17/09/2026.

## Qué es

Cuatro **Skills de Claude** para tareas programadas, escritas en mayo de 2026:

| Skill | Qué hacía |
|---|---|
| `facturas-pendientes-drive` | Procesaba las facturas de CARARJFAM2019 en Drive (PDF, JPG, HEIC), dejaba un JSON por archivo en `Cola_VPS`, esperaba 10 min, verificaba los apuntes en Odoo y subía un CSV de reporte |
| `facturas-pendientes-best-training` | Lo mismo para Best Training |
| `procesar-facturas-proveedor` | Facturas de proveedor |
| `informe-semanal-analytics-roundtraining` | Informe semanal de analítica |

Un solo commit, del **04/05/2026**.

## Por qué ya no se usan

Lo verificado el 17/09/2026:

- **No hay ninguna `SKILL.md` instalada** en el servidor (ni en `/opt/odoo17/.claude` ni
  en `/root/.claude`).
- **Ningún cron las menciona.**
- La carpeta de Drive con la que trabajaban —`Cola_VPS` de CARARJFAM, id
  `1dIQ0IKGGk-3oJc9129pmA5IDepVzp71-`— la gestiona hoy `/opt/automation/companies.py`.

Es decir: **los pipelines de `odoo-deploy` las sustituyeron**. Hacen lo mismo (leer Drive,
extraer, contabilizar en Odoo, mover el archivo según el resultado) pero como proceso del
servidor con crons, logs, guards de idempotencia y aislamiento por empresa, en vez de como
una skill que alguien lanza.

## Para qué sirve todavía

Los `SKILL.md` documentan **las reglas de negocio de la extracción** con bastante detalle:
qué campos se leen, cómo se trata el IVA "tal como aparece en el documento", qué ids de
carpeta de Drive corresponden a cada estado. Si alguna vez hay que entender por qué el
pipeline hace algo de una forma concreta, aquí está el planteamiento original.

## Qué NO hacer

- ❌ No reactivar estas skills. Duplicarían el trabajo de los pipelines y contabilizarían
  los mismos documentos dos veces.
- ❌ No tomar sus ids de carpeta de Drive como fuente actual: la buena es el
  `companies.py` de cada pipeline.

## Dónde está lo vivo

| Antes lo hacía esta skill | Hoy lo hace |
|---|---|
| `facturas-pendientes-drive` | `/opt/automation` (CARARJFAM, repo `odoo-deploy`) |
| `facturas-pendientes-best-training` | `/opt/automation_bt_round` (repo `odoo-deploy`) |
| `procesar-facturas-proveedor` | los `process_invoice.py` de cada pipeline |
