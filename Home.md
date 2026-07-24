# MaplatCore Wiki

Welcome to the MaplatCore Wiki. This is the long-form reading area for the
MaplatCore library — tutorials, concept articles, FAQ, and gallery live here.

MaplatCore is the core library of the Maplat Historical Map / Illustrated Map
Viewer. It transforms each map's coordinates with a nonlinear but homeomorphic
projection, so maps can collaborate with GPS and accurate modern maps **without
distorting the original images**. The end-user viewer built on top of it is
[Maplat](https://github.com/code4history/Maplat); the data authoring tool is
[MaplatEditor](https://github.com/code4history/MaplatEditor).

For the latest install steps, version info, badges, and license, please see the
[README](../blob/master/README.md) first. This Wiki holds the
**release-independent** material that grows between releases (ADR-0012).

## Wiki Index

- **[Home](Home)** — this page
- **[Tutorials](Tutorials)** — step-by-step guides
- **[Concepts](Concepts)** — background, theory (TIN, homeomorphic transform, GPS integration)
- **[API Reference](API-Reference)** — concepts and usage patterns for the MaplatApp API
- **[FAQ](FAQ)** — frequently asked questions
- **[Gallery](Gallery)** — case studies, screenshots, demos built on MaplatCore

**[日本語版はこちら / Read this page in Japanese](Home.ja)**

> **Looking for install / version info?** See the [README](../blob/master/README.md).

## Related Repositories

MaplatCore is part of the Maplat ecosystem by
[Code for History](https://github.com/code4history).

Sister repositories:

| Repository | Description |
|---|---|
| [Maplat](https://github.com/code4history/Maplat) | End-user viewer built on MaplatCore (`@maplat/ui`) |
| [MaplatTin](https://github.com/code4history/MaplatTin) | TIN-based bijective coordinate transform library (`@maplat/tin`) |
| [MaplatTransform](https://github.com/code4history/MaplatTransform) | Preprocessing transform tools (`@maplat/transform`) |
| [MaplatEditor](https://github.com/code4history/MaplatEditor) | Desktop data editor for creating Maplat map and app data |

> **Ecosystem Map**: currently not published externally. See the README
> §Related section for the full picture. Product site:
> [maplat.jp](https://www.maplat.jp/en/) · Corporate:
> [Nayuta, Inc.](https://www.nayuta-inc.co.jp/en/)
