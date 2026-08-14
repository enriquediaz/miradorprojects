Source: [Mirador capability assessment](https://docs.google.com/spreadsheets/d/1jMal9yNxIHpgwDctQkkT1Pyc23vMpPq_5ypddZ3nLHg/edit?usp=sharing), Jun 22, 2026

# Mirador IIIF Support Matrix

How Mirador measures up against the IIIF specifications — what's fully supported, what's partial, and where the gaps are. Intended for institutions evaluating Mirador and for contributors looking for where to help.

**Legend:** ✅ Supported · ⚠️ Partial · ❌ Not supported · ❓ Unknown/untested

## At a glance

| Specification | Coverage |
|---|---|
| **Image API** | ✅ Full — deep zoom via OpenSeadragon |
| **Presentation API (v2 & v3)** | ✅ Broad — core viewing, structure, and metadata are solid; gaps concentrate in time-based A/V features and newer v3 properties |
| **Content Search API** | ✅ v1 (including autocomplete) · ❌ v2 |
| **Authentication API** | ✅ v1 (all four profiles) · ❌ v2 |
| **Content State API** | ❌ Not supported |
| **Web Annotations** | ✅ Display · ⚠️ Collections · ❌ Authoring |
| **3D & georeferencing** | ❌ Not supported |

**Rule of thumb:** if your collection is images and books — even multilingual, deeply structured, access-restricted ones — Mirador covers you. If your needs center on time-based A/V navigation, shareable view states, or annotation creation, review the gaps below carefully.

---

## Presentation API

### Structure and navigation

| Capability | Status | What this means for you |
|---|---|---|
| Manifest display | ✅ | Core functionality — any valid v2 or v3 manifest renders |
| Collections | ✅ | Users browse collections in a dialog with full hierarchy navigation |
| Table of contents (Ranges) | ✅ | Chapter/section structure appears as a clickable sidebar TOC |
| Multi-canvas navigation | ✅ | Page-turning UI for books and other multi-page items |
| Start canvas | ✅ | Items open at the publisher's chosen page (v2 `startCanvas`, v3 `start`) — canvas-level only, no temporal offset into A/V |
| Viewing direction | ✅ | All four values; navigation arrows and thumbnails follow the reading direction |
| navDate (timeline navigation) | ❌ | Date stamps on canvases are ignored — no date-based navigation ([recipe 0230](https://iiif.io/api/cookbook/recipe/0230-navdate/)) |

### Metadata and display

| Capability | Status | What this means for you |
|---|---|---|
| Multi-language metadata | ✅ | Language picker for manifests published in several languages; can also drive the app UI language |
| Homepage links | ✅ | "View at institution" links from manifest/canvas `homepage` appear in the info panel ([recipe 0047](https://iiif.io/api/cookbook/recipe/0047-homepage/)) |
| Alternate renderings | ✅ | Downloadable representations declared in the manifest (e.g. a PDF of the whole book) are exposed |
| Placeholder canvas | ❓ | v3 preview canvas for restricted/loading content — behavior untested |
| Manifest-declared rotation | ❌ | The spec's two rotation mechanisms (`ImageApiSelector` rotation, `CssStylesheet`) are ignored. Users *can* rotate images, but only via viewer controls/config — a manifest can't request it ([recipe 0040](https://iiif.io/api/cookbook/recipe/0040-image-rotation-service/)) |

### Images and layers

| Capability | Status | What this means for you |
|---|---|---|
| Multiple painting annotations per canvas | ✅ | Foundation for composite and layered images |
| Choice resources | ⚠️ | **Images only:** alternate versions of an image (e.g. natural light vs. X-ray) become toggleable layers with opacity and ordering controls (v2 and v3). Choice bodies on **A/V canvases** (quality alternatives) and **text resources** are not expanded and have no UI |

### Audio and video

| Capability | Status | What this means for you |
|---|---|---|
| A/V content | ✅ | Plays in a native HTML5 player — anything the browser's `<video>`/`<audio>` supports; no HLS/adaptive streaming |
| Captions (VTT) | ✅ | VTT supplementing annotations render as native browser captions, synchronized by the browser |
| Transcripts (non-VTT) | ❌ | Full transcripts supplied as `text/plain` or `text/html` supplementing annotations are not displayed (viewers like Clover do this) |
| Temporal media fragments | ❌ | `#t=start,end` on canvas targets is silently ignored — no jumping to timestamps from a TOC, no segmented canvases, no time-targeted annotations |
| Auto-advance / repeat behaviors | ❌ | v3 playlist-style behaviors (`auto-advance`, `repeat`) are not handled |
| Accompanying canvas | ❌ | Secondary synchronized canvas — e.g. a sign-language interpretation video alongside the main content ([recipe 0014](https://iiif.io/api/cookbook/recipe/0014-accompanyingcanvas/)) |

> **The pattern:** Mirador handles A/V *playback* well but not A/V *time-based structure*. If your manifests rely on timestamps — segmented oral histories, timed annotations, playlists — Mirador currently won't honor them.

---

## Content Search API

| Capability | Status | What this means for you |
|---|---|---|
| Search API v1 | ✅ | Full-text search inside items via a companion search panel |
| Autocomplete (v1) | ✅ | Type-ahead suggestions, when the manifest declares an autocomplete service |
| Search API v2 | ❌ | The v2 re-alignment (Presentation v3 / W3C Web Annotation response shapes) isn't parsed; Mirador's search code reads v1/v0 shapes directly |

---

## Authentication API

| Capability | Status | What this means for you |
|---|---|---|
| Auth API v1 | ✅ | All four access patterns: external (SSO), kiosk, clickthrough, and login |
| Auth API v2 | ❌ | The v2 probe-service model is not implemented (known gap) |

---

## Content State API

| Capability | Status | What this means for you |
|---|---|---|
| Content State (all forms) | ❌ | No `iiif-content` URL parameter, no encoded-state decoding, no drag-and-drop or postMessage import. **Practical impact:** you can't share a link that opens Mirador to an exact view (item + page + region). Deep-linking works only through Mirador's own config (`canvasId`) or the manifest's `start` property — neither is portable across viewers. A "share this view" feature via the share plugin has been floated |

---

## Annotations

| Capability | Status | What this means for you |
|---|---|---|
| Annotation display | ✅ | Annotations with SVG and fragment selectors render as overlays, listed in a companion window |
| Annotation collections | ⚠️ | Linked/paginated `AnnotationCollection` resources partially handled: pages load, but collection labels aren't shown (lists are flattened) and pagination is likely unsupported ([issue #589](https://github.com/ProjectMirador/mirador/issues/589)) |
| Annotation authoring | ❌ | Creating annotations relied on the `mirador-annotations` plugin, which was not maintained through the Mirador 4 upgrade |

---

## Emerging areas

| Capability | Status | What this means for you |
|---|---|---|
| 3D | ❌ | Not supported; a more robust 3D spec is expected in Presentation API 4 |
| Maps / georeferencing | ❌ | No Leaflet/OpenLayers integration |

---

*Statuses reflect an internal capability assessment; "Unknown" means untested rather than absent. Cookbook links point to the IIIF recipe that exercises each unsupported feature, so claims can be verified against a live example.*
