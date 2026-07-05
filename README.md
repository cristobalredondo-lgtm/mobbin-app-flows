# MOBBIN — Flows de apps (referencia UI)

Biblioteca de **flows de apps móviles (iOS)** capturados desde [Mobbin](https://mobbin.com): pantalla a pantalla de onboardings, paywalls, checkouts, settings, etc. Uso interno del equipo RunnerPro como referencia de diseño/UX y benchmarking de producto.

## Qué hay

**25 apps · 2.988 flows · 15.489 pantallas `.webp`**

Ver el desglose completo por app en [`_INVENTARIO.md`](_INVENTARIO.md).

Apps incluidas: running/fitness (Strava, Runna, Hevy, Peloton, WHOOP, Equinox+, The Outsiders, Apple Fitness, Apple Health), nutrición/salud/mindfulness (Noom, Flo, Yuka, MyFitnessPal, Cal AI, Headspace, Headway), streaming (Spotify, Netflix), educación/idiomas (Duolingo), dating (Bumble), fintech (Revolut, N26), delivery/marketplace (Uber Eats, Glovo, Vinted).

## Estructura

```
<App>/<flow-slug>/
  ├── 01.webp
  ├── 02.webp
  ├── ...
  └── metadata.json
```

`metadata.json` de cada flow:

```json
{
  "flow_name": "Onboarding",
  "app": "Headspace",
  "mobbin_url": "https://mobbin.com/flows/<id>",
  "screen_count": 21,
  "complete": true,
  "screens": [{ "position": 1, "file": "01.webp" }, ...]
}
```

- Flows con nombre duplicado dentro de una misma app llevan sufijo `-2`, `-3`, …
- Las imágenes son `.webp` (la mayoría de visores/navegadores las abren directo).

## Cómo descargarlo

```bash
git clone https://github.com/<usuario>/<repo>.git
```

O descarga el ZIP desde el botón **Code → Download ZIP** en GitHub.

## Fuente y uso

Contenido curado por Mobbin (mobbin.com) sobre UI de apps de terceros. Este repositorio es un espejo de referencia para uso interno del equipo. Respeta los términos de Mobbin y los derechos de las apps originales.
