# Concepts

Background and theory behind MaplatCore: coordinate transform, base-map
pluggability, POI/layer model, and the relationship to the wider Maplat
ecosystem.

## Table of Contents

- [What MaplatCore provides](#what-maplatcore-provides)
- [Nonlinear homeomorphic coordinate transform](#nonlinear-homeomorphic-coordinate-transform)
- [Base-map pluggability (OpenLayers / Mapbox GL JS / MapLibre GL JS)](#base-map-pluggability-openlayers--mapbox-gl-js--maplibre-gl-js)
- [POI and layer model](#poi-and-layer-model)
  - [Two levels of layer presentation](#two-levels-of-layer-presentation)
- [Attribution and licensing](#attribution-and-licensing)
- [Event model](#event-model)
- [Relationship to Maplat (`@maplat/ui`)](#relationship-to-maplat-maplatui)
- [Relationship to MaplatTin (`@maplat/tin`)](#relationship-to-maplattin-maplattin)
- [See Also](#see-also)

---

## What MaplatCore provides

MaplatCore is the **core library** of the Maplat viewer stack. It exposes the
`MaplatApp` class, which:

- Loads map and app definition JSON
- Computes (or loads pre-computed) the nonlinear homeomorphic TIN transform
- Initializes the OpenLayers map
- Exposes markers / lines / vectors / POI layers / GPS / event APIs

The end-user-facing viewer [Maplat](https://github.com/code4history/Maplat)
(`@maplat/ui`) is built on top of MaplatCore and adds the PWA shell,
UI components, and the app-loader protocol. MaplatCore is the lower-level
library for embedding map rendering with the same transform guarantees into a
custom application.

## Nonlinear homeomorphic coordinate transform

The defining property of Maplat is that historical maps are overlaid on
accurate modern maps **without distorting the original image**. This is
achieved by a TIN (Triangulated Irregular Network) transform that is:

- **Nonlinear** — each triangle has its own affine map, so the overall
  transform can bend smoothly across the image.
- **Homeomorphic** — the transform is continuous and has a continuous
  inverse, so the topology of the original image is preserved. No folding,
  no tearing.
- **Bidirectional / bijective** (in strict mode) — each point on the historical
  image maps to exactly one point on the modern map and vice versa.

The transform library is maintained as a separate package:
[`@maplat/tin`](https://github.com/code4history/MaplatTin) (see
[MaplatTin Wiki](https://github.com/code4history/MaplatTin/wiki) for theory).

### Strict and loose modes

| State | `strict_status` | Behavior |
|---|---|---|
| Topology preserved | `STATUS_STRICT` | Bidirectional bijection guaranteed |
| Topology broken, strict mode | `STATUS_STRICT_ERROR` | Forward transform only; `kinks` property holds edge intersections |
| Topology broken, loose mode | `STATUS_LOOSE` | Bidirectional transform possible, but bijection is **not** guaranteed |

This is the core theoretical guarantee that lets Maplat overlay historical
maps on accurate modern maps **without distorting the original image**.

## Base-map pluggability (OpenLayers / Mapbox GL JS / MapLibre GL JS)

MaplatCore uses **OpenLayers** as the rendering engine (required peer
dependency). OpenLayers handles raster tile sources and the map viewport.

For **vector tiles**, MaplatCore supports two optional peer dependencies:

- `mapbox-gl` (`^2.0.0 || ^3.0.0`) — for Mapbox vector tiles. Requires
  a `mapboxToken` option.
- `maplibre-gl` (`^5.0.0 || ^6.0.0`) — for MapLibre vector tiles. No token
  required.

Both are injected via the `option` object (`mapboxgl` / `maplibregl` keys), so
the bundler can tree-shake the unused one.

## POI and layer model

Maplat manages point data (markers) in **layers**. The default layer is
`'main'`. Each layer can have its own default icon and selected-icon. POI
layers are independent of base-map sources — they are added on top of any
map.

See [Tutorials § POI layer management](Tutorials#4-poi-layer-management) for
the API and [API-Reference](API-Reference) for the conceptual model.

### Two levels of layer presentation

Presentation attributes (`hide` / `title` / `icon` / `selectedIcon`) live at
**two levels**, and it matters which one a given value comes from:

| Level | Where it lives | Who owns it |
|---|---|---|
| **Layer metadata** (upper) | `FeatureCollection.properties` of the POI source itself | The POI source. Shared by every map/app that references it |
| **Per-reference override** (lower) | The **layer ref (wrapper)** object in `setting.pois` | The referencing map/app only |

A layer ref (wrapper) is an element of `setting.pois` of the form
`{ layer: <URL | FeatureCollection>, hide?, title?, icon?, selectedIcon? }`.
It references an external file and overrides only the display attributes for
this map/app; **the referenced content itself is not modified.**

Override rules:

- The override **wins over** `FeatureCollection.properties` of the same name.
- Only the four override keys are honoured. Unknown keys are **dropped with a
  `console.warn`** — they are not an error, so newer wrappers stay readable by
  older releases.
- `hide: true` (boolean `true` only) hides the layer by default in this
  map/app. `hide: false` and non-boolean values are ignored, and the value
  carried by the source is kept.
- Internal cluster keys (`pois` / `id` / `namespaceID`) cannot be overwritten
  from a wrapper.

The full matrix of accepted `pois` shapes is in
[`README.md § POI specification`](../blob/master/README.md) and the API-level
description is in
[`docs/api/maplat-core.md`](../blob/master/docs/api/maplat-core.md).

## Attribution and licensing

Maplat keeps **two independent attribution channels** per map source, because
the map image and the data drawn on top of it can come from different rights
holders and different licenses.

| Concept | Field | Companion license field | Example |
|---|---|---|---|
| **Map image attribution** | `attr` | `license` (+ free-text `licenseNote`) | `©︎ OpenStreetMap contributors` |
| **Data attribution** | `dataAttr` | `dataLicense` (+ free-text `dataLicenseNote`) | `©︎ OpenStreetMap contributors` |

Both fields accept either a plain string or a localized object
(`{ "en": "...", "ja": "..." }`).

Keeping the two apart is what lets a historical map image under one license
carry ground-control points or POI data under another. **`ODbL` (Open
Database License)** is a `dataLicense` value, not a `license` value: the
built-in OpenStreetMap source ships `license: "Custom"` with
`dataLicense: "ODbL"`, and both `attr` and `dataAttr` set to
`©︎ OpenStreetMap contributors`. `Custom` selects the free-text note fields
when a preset license does not fit.

> Do not confuse `attr` with the older Maplat data files where `attr` was the
> only attribution field. `dataAttr` was added later; a source that omits it
> simply has no separate data attribution.

## Event model

MaplatCore dispatches events via `app.addEventListener(type, callback)`. The
core events are:

- `clickMarker` — `evt.detail` carries the clicked marker's data
- `clickMap` — fired when the map background is clicked
- `gps_result` — fired when a GPS position update happens
- `gps_error` — fired when GPS fails

The event names are stable across releases. Payload schemas may evolve; see
[`docs/api/`](../blob/master/docs/api/) for the current shapes.

## Relationship to Maplat (`@maplat/ui`)

[Maplat](https://github.com/code4history/Maplat) is the end-user viewer
application. It uses MaplatCore as its rendering core and adds:

- PWA shell (manifest, service worker, share, URL state)
- App-loader protocol (fetches app JSON, manages sources)
- UI components (map selector, POI list, info balloon, etc.)
- i18n

If you are building a web app for end users, use `@maplat/ui` directly. If you
need lower-level control over the map lifecycle, use `@maplat/core`.

## Relationship to MaplatTin (`@maplat/tin`)

[MaplatTin](https://github.com/code4history/MaplatTin) is the standalone TIN
transform library. MaplatCore uses it internally for coordinate transform.
MaplatTin is independent of OpenLayers and can be used in a Node.js context
for offline transform computation (e.g. preprocessing pipelines with
[MaplatTransform](https://github.com/code4history/MaplatTransform)).

---

**[日本語版はこちら / Read this page in Japanese](Concepts.ja)**

## See Also

- [Home](Home)
- [Tutorials](Tutorials) — usage walkthrough
- [API-Reference](API-Reference) — API concepts and usage patterns
- [MaplatTin Wiki](https://github.com/code4history/MaplatTin/wiki) — TIN theory
- [README](../blob/master/README.md)
