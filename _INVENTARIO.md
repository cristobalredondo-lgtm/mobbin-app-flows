# Inventario MOBBIN — flows de apps (iOS)

Actualizado: 2026-07-05. Capturas de flows de Mobbin descargadas vía MCP `search_flows` (enumeración exhaustiva por paginación) + descarga HTTP (urllib).

**25 apps · 2988 flows · 15489 pantallas .webp**

| App | Flows | Pantallas |
|-----|------:|----------:|
| Apple-Fitness | 83 | 332 |
| Apple-Health | 96 | 509 |
| Bumble | 86 | 619 |
| Cal-AI | 30 | 149 |
| Duolingo | 164 | 1281 |
| Equinox-Plus | 61 | 287 |
| Flo | 71 | 595 |
| Glovo | 36 | 242 |
| Headspace | 138 | 653 |
| Headway | 90 | 452 |
| Hevy | 95 | 399 |
| MyFitnessPal | 143 | 729 |
| N26 | 169 | 833 |
| Netflix | 184 | 815 |
| Noom | 99 | 664 |
| Peloton | 65 | 330 |
| Revolut | 200 | 1056 |
| Runna | 170 | 815 |
| Spotify | 355 | 1426 |
| Strava | 191 | 946 |
| The-Outsiders | 38 | 171 |
| Uber-Eats | 215 | 1100 |
| Vinted | 125 | 639 |
| WHOOP | 51 | 296 |
| Yuka | 33 | 151 |
| **TOTAL** | **2988** | **15489** |

## Estructura

```
<App>/<flow-slug>/NN.webp + metadata.json
```

- `metadata.json` por flow: `flow_name`, `app`, `mobbin_url`, `flow_id`, `screen_count`, `complete`, `screens[]`.
- Flows con nombre duplicado dentro de una app llevan sufijo `-2`, `-3`, …
- Fuente: Mobbin (mobbin.com). Contenido curado de UI de apps de terceros — uso interno de referencia.
