---
name: informe-semanal-analytics-roundtraining
description: Informe semanal de visitas de roundtrainingcenter.com (Koko + GA4), lunes 10:00.
---

Generate a weekly analytics report in Spanish for roundtrainingcenter.com covering the previous ISO week (Monday through Sunday). The site belongs to Carlos (calcalde@wiemspro.com).

## Data sources

### 1. Koko Analytics (primary — data lives in WordPress)
- Admin dashboard URL: https://roundtrainingcenter.com/wp-admin/index.php?page=koko-analytics
- Login user: `concha` (Administrator). Use the Claude_in_Chrome MCP tools — if already logged in via browser cookies, proceed; if not, inform user and stop.
- Koko stores page views and visitor counts without cookies (RGPD-compliant, counts 100% of traffic).
- Steps:
  1. Create a new tab with `tabs_create_mcp`, navigate to the Koko URL above.
  2. Wait ~3 seconds for the dashboard to load.
  3. Click the date-range selector and choose "Semana pasada" (Last week), OR use custom start/end dates for the previous ISO week (Mon–Sun).
  4. Read from the `.koko-analytics.ka-wrap` container:
     - "Visitantes totales" (total visitors)
     - "Páginas vistas en total" (total pageviews)
     - Top pages table (# column, Páginas, Visitantes, Vistas de página)
     - Top referentes table (Referentes, Visitantes, Vistas de página)
  5. Also capture the same data for the week BEFORE (two weeks ago) to compute week-over-week deltas.

### 2. Google Analytics 4 (property G-5CM3D80LKN)
- There is currently no direct GA4 MCP connector. At the start of each run, call `mcp__mcp-registry__search_mcp_registry` with keywords like `["google analytics", "GA4", "analytics"]` to check if one has become available. If yes, suggest connection via `mcp__mcp-registry__suggest_connectors` and — if Carlos has connected it — pull GA4 data for the same date range: sessions, users, engagement rate, top landing pages, top sources/mediums, device breakdown.
- If GA4 is still not accessible, state in the report: "GA4: sin conector disponible. Consulta directa en https://analytics.google.com (propiedad G-5CM3D80LKN)."
- Important context: GA4 only counts users who accepted cookies (consent gating active via Moove GDPR), so GA4 totals will be LOWER than Koko totals. This is expected.

## Deliverable — CRITICAL

**The full report must be posted as the final chat message** (Markdown, Spanish). Do not just give a one-line summary + file link. The user wants to read the whole report directly in the chat without opening any file.

Also save a backup copy to the session's outputs folder:
- Use `pwd` to discover the current session path (e.g. `/sessions/<name>/mnt/outputs/`).
- Filename: `informe-semanal-AAAA-MM-DD.md` where date = execution date.
- Include a `computer://` link to the backup file at the END of the chat message (after the full report content).

## Report structure (Spanish, Markdown — use this exact format)

```
# Informe semanal Round Training Center
**Semana del DD/MM/AAAA al DD/MM/AAAA** (vs. semana anterior DD/MM–DD/MM)

## Koko Analytics — tráfico total (100%, sin cookies)

| Métrica | Esta semana | Semana anterior | Δ |
|---|---|---|---|
| Visitantes únicos | X | Y | ±Z% |
| Páginas vistas | X | Y | ±Z% |

### Top 5 páginas más vistas

| # | Página | Visitantes | Vistas |
|---|---|---|---|
...

### Top 5 referentes

| Referente | Visitantes | Vistas |
|---|---|---|
...

## Google Analytics 4 — usuarios consentidos

[si hay conector GA4 disponible: tablas con sessions/users/engagement/top pages/sources/devices]
[si no: "⚠️ Sin conector MCP para GA4. Consulta manualmente en https://analytics.google.com (propiedad G-5CM3D80LKN) para ver sessions, users, engagement, fuentes y dispositivos de usuarios que aceptaron cookies."]

## Observaciones

- [2–4 bullets: crecimiento/caída notable, páginas que destacan, referentes nuevos, recomendación accionable]

---
📄 Copia en archivo: [informe-semanal-AAAA-MM-DD.md](computer://...)
```

## Error handling

- If the WP admin is not accessible (session expired): report the problem plainly in Spanish in chat, skip the save, stop. Do not attempt to log in with credentials.
- If Koko shows 0 visits for the week: still produce the report with the structure above. In Observaciones, note if the plugin was recently installed (check if "All time" also shows 0 → recently installed) or if there's a configuration issue (admin exclusion, caching, etc.).
- If both Koko and GA4 are unavailable: post a short message in chat explaining the blockers. No need to save an empty file.
- Keep the chat message under ~500 lines. The full report goes in chat.