# Inventario MOBBIN — flows de apps (iOS)

Actualizado: 2026-07-05. Capturas de flows de Mobbin descargadas vía MCP `search_flows` (enumeración exhaustiva) + descarga HTTP.

**29 apps · 2723 flows · 14004 pantallas .webp**

| App | Flows | Pantallas | Faltan |
|-----|------:|----------:|-------:|
| Any-Distance | 105 | 534 | — |
| Apple-Fitness | 83 | 332 | — |
| Apple-Health | 96 | 509 | — |
| Cal-AI | 30 | 149 | — |
| Discord | 200 | 1022 | — |
| Equinox-Plus | 61 | 287 | — |
| Flo | 71 | 595 | — |
| Future-Pro | 13 | 81 | — |
| Glovo | 36 | 242 | — |
| Headspace | 138 | 653 | — |
| Headway | 90 | 452 | — |
| Hevy | 95 | 399 | — |
| Ladder | 46 | 236 | — |
| MyFitnessPal | 143 | 729 | — |
| N26 | 169 | 833 | — |
| Nike-Training-Club | 61 | 305 | — |
| Noom | 99 | 664 | — |
| Peloton | 65 | 330 | — |
| Revolut | 200 | 1056 | — |
| Runbuds | 37 | 157 | — |
| Runna | 170 | 815 | — |
| Strava | 191 | 946 | — |
| Tempo | 44 | 207 | — |
| The-Outsiders | 38 | 171 | — |
| Uber-Eats | 215 | 1100 | — |
| Vinted | 125 | 639 | — |
| WHOOP | 51 | 296 | — |
| Yuka | 33 | 151 | — |
| adidas-Running | 18 | 114 | — |
| **TOTAL** | **2723** | **14004** | **—** |

## Estructura

```
<App>/<flow-slug>/NN.webp + metadata.json
```

- `metadata.json` por flow: `flow_name`, `app`, `mobbin_url`, `screen_count`, `complete`, `screens[]`.
- Flows con nombre duplicado dentro de una app llevan sufijo `--<fid8>`.
- Fuente: Mobbin (mobbin.com). Contenido curado de UI de apps de terceros — uso interno de referencia.
