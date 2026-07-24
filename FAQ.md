# FAQ

Frequently asked questions about MaplatCore.

## Table of Contents

- [Can I use MaplatCore commercially?](#can-i-use-maplatcore-commercially)
- [What is the difference between MaplatCore and Maplat (`@maplat/ui`)?](#what-is-the-difference-between-maplatcore-and-maplat-maplatui)
- [What license were past versions under?](#what-license-were-past-versions-under)
- [Does MaplatCore require OpenLayers?](#does-maplatcore-require-openlayers)
- [Does MaplatCore work on Node.js (server-side)?](#does-maplatcore-work-on-nodejs-server-side)
- [See Also](#see-also)

---

## Can I use MaplatCore commercially?

Yes. MaplatCore is licensed under **Apache License 2.0**, which permits
commercial use, modification, and redistribution. The patent grant (Patent No.
6684776) is included. See the [README](../blob/master/README.md) License
section for details.

## What is the difference between MaplatCore and Maplat (`@maplat/ui`)?

[Maplat](https://github.com/code4history/Maplat) (`@maplat/ui`) is the
end-user-facing viewer application. It is built **on top of** MaplatCore
(`@maplat/core`) and adds the PWA shell, UI components (map selector, POI list,
info balloon), the app-loader protocol, and i18n.

MaplatCore is the lower-level rendering library. Use `@maplat/ui` when you are
building an end-user web app; use `@maplat/core` when you need lower-level
control over the map lifecycle (custom UI, embedding into an existing app).

## What license were past versions under?

Versions before 0.13.2 were published under the "Maplat Limited License 1.1"
(a restricted license). Starting from 0.13.2, MaplatCore has reverted to
Apache License 2.0. Note that npmjs.com still shows the restricted license
notation for past versions — this is an npm display limitation, not a current
licensing issue. See
[known-discrepancies](../blob/master/FOSS4G_PREPARE/doc-architecture/known-discrepancies.md)
for details.

## Does MaplatCore require OpenLayers?

Yes. OpenLayers (`ol`) is a required peer dependency. MaplatCore uses OpenLayers
as its rendering engine for raster tiles and the map viewport. You must install
`ol` (`^9.0.0 || ^10.0.0`) yourself and import its CSS.

Mapbox GL JS and MapLibre GL JS are **optional** peer dependencies — only
needed if you use vector tiles.

## Does MaplatCore work on Node.js (server-side)?

MaplatCore is designed for browser rendering. Installing it from npm in a
Node.js project is intended for development/bundling use, not for server-side
rendering.

If you need server-side **coordinate transform only**, use
[`@maplat/tin`](https://github.com/code4history/MaplatTin) (which has no
OpenLayers dependency) directly.

---

**[日本語版はこちら / Read this page in Japanese](FAQ.ja)**

## See Also

- [Home](Home)
- [Concepts](Concepts) — relationship to Maplat / MaplatTin
- [README](../blob/master/README.md)
- [MaplatTin](https://github.com/code4history/MaplatTin) — standalone TIN transform library
