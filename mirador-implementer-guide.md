Source: [Mirador capability assessment](https://docs.google.com/spreadsheets/d/1jMal9yNxIHpgwDctQkkT1Pyc23vMpPq_5ypddZ3nLHg/edit?usp=sharing), Jun 22, 2026

# Mirador Implementer Guide

This guide is for developers and administrators deploying Mirador: configuration options, IIIF authentication, A/V setup, the plugin system, and current known issues.

---

## 1. Configuration

Mirador is configured with a settings object passed at initialization. Key areas:

### Catalog

`catalog` defines the pre-loaded list of manifests shown in the **Add resource** workflow. Note this is in-app state, not a route — refreshing the browser dismisses the view, and users return to it via the **+** button.

### Window defaults

Set the initial experience before any manifest loads: default view mode (`defaultView`, ships as `single`; Book view appears only when the manifest declares paged behavior), sidebar open/closed state, thumbnail navigation position (bottom/side/off), and related window behavior. A window can also be configured to open at a specific canvas rather than the first.

### Themes

Light and dark themes ship by default; you can supply custom themes built on Material UI's theming infrastructure. Mirador also supports full RTL layout — the entire MUI interface (sidebar, toolbars, companion windows, thumbnail strip) flips for RTL deployments. Note that UI direction is independent of *viewing direction*: a manifest's `viewingDirection` controls navigation arrows, thumbnail scroll axis, and canvas layout regardless of interface language.

### Internationalization

Built on i18next. Add or override translations via config. Two language systems interact:

- **App language** (`locale` / workspace settings) — the interface language, from your config, not the manifest.
- **Manifest language** — if a manifest provides metadata or annotations in multiple languages, users pick via a dropdown in the window.

If a user switches the app to a language the manifest also offers, the manifest language follows automatically.

> ⚠️ **Known issue:** state alignment between app language and manifest language has some stale-state problems.

### Plugin registration

Plugins are registered at application startup (see §5).

---

## 2. Authentication (IIIF Auth API v1)

Mirador implements IIIF Auth API 1.0 (and 0.x profile URIs).

### Service detection

On loading a restricted canvas, Mirador reads auth services from the Image API `info.json` response (via manifesto.js `Utils.getServices`). The flow is triggered by a *degraded* info response — HTTP 401 with an auth service attached. Non-interactive profiles (external, kiosk) trigger automatically; interactive profiles (clickthrough, login) wait for user action.

### Profile priority

The `auth.serviceProfiles` config array controls which profiles Mirador recognises and the order they're attempted. Default order: **external → kiosk → clickthrough → login**. The first untried matching service wins. Profiles not listed are silently ignored — reorder or remove entries to change which flows fire.

### The four profiles

| Profile | User experience | Config marker | Notes |
|---|---|---|---|
| **External** | None — assumes an existing SSO session cookie; token fetched silently, image upgrades | `external: true` | ⚠️ No feedback if the token request fails; image stays degraded silently |
| **Kiosk** | Popup opens automatically to the auth URL, no prompt; token fetched on close | `kiosk: true` | ⚠️ Can fail silently |
| **Clickthrough** | User confirms via the auth bar; popup opens; token fetched on close | interactive | |
| **Login** | Same flow as clickthrough with a login form in the popup; on token failure the bar shows Retry with `failureHeader`/`failureDescription` from the IIIF service | interactive | Standard institutional pattern |

### Degraded image display

When `info.json` returns degraded content, Mirador renders the lower-quality image immediately while starting the auth workflow in the background (both fire on `RECEIVE_DEGRADED_INFO_RESPONSE`). Users see degraded content rather than a blank canvas; success upgrades the image without a page reload.

### Token retrieval

After a cookie-based flow, Mirador renders an invisible iframe pointing at the token service; the service posts a JSON token back via `postMessage` (handled by the `AccessTokenSender` component). Tokens are cached in Redux state per token-service ID and sent as an `Authorization` header on subsequent image requests. Cross-origin `postMessage` must be permitted.

### Auth bar and logout

`WindowAuthenticationBar` is a persistent bar at the bottom of the window during interactive flows, showing the service's `header`/`description`/`label` and a confirm button (hidden for non-interactive profiles via `isInteractive`). After successful auth, a logout button appears if the manifest declares a logout service. Logout opens the logout URL in a new window, waits 2 seconds (intentional — gives the server time to invalidate the session cookie), then re-fetches all `info.json` responses that used the invalidated token. Visible windows reload immediately; offscreen canvases re-fetch lazily.

---

## 3. Audio and video

Canvases with a IIIF v3 `duration` property and a painting annotation of body type `Video` or `Sound` render native `<video>`/`<audio>` elements — OpenSeadragon is not used.

- **`videoOptions` / `audioOptions`** — config objects spread directly onto the element. Defaults: `{ controls: true, crossOrigin: 'anonymous' }`. Any valid HTML attribute works (`autoplay`, `muted`, `loop`, `poster`, …).
- **Multiple sources** — each resource becomes a `<source>` element with its `format` as the MIME type; the browser picks the first supported codec. Offer MP4 + WebM alternatives this way.
- **Captions** — VTT files from v3 `supplementing` annotations (body format `text/vtt`) or v2 content bodies render as `<track>` elements; `language` and `label` populate the track attributes. Handled by `MiradorCanvas.v3VttContent` / `v2VttContent`.

> ⚠️ **Known limitation:** native HTML5 playback means no HLS or adaptive streaming. Many institutions use Video.js instead and skip Mirador for video. An officially supported video plugin replacing the built-in component has been discussed.

---

## 4. Content search (IIIF Search API v1)

- **Autocomplete** requires the manifest to declare an autocomplete service linked from the search service; without it, users get no suggestions. Many deployments omit it.
- **Snippets** come from the `hits[]` array (`before`/`match`/`after`). Servers that omit `hits` produce empty or unlabelled results — provide it for a good experience.
- **Pagination** follows `within.next`; Mirador accumulates results across pages rather than replacing them.
- **`window.switchCanvasOnSearch`** (default `true`) makes the first result auto-navigate the window. Set `false` for fully manual navigation.

---

## 5. Plugin system

### Extension points

- **Companion panels** — add new sidebar panels alongside the built-ins.
- **Menu items and controls** — add buttons and menu entries across workspace and window UI.
- **Component overrides** — replace or wrap any built-in React component.
- **State** — register custom Redux reducers, sagas, and related state behavior (advanced).

Plugins are registered at startup.

### Core plugins

- **image-tools** — UI for rotation/flip (core Mirador already *reads* these from state and config; this plugin adds the UI to set them dynamically), plus saturation/brightness/contrast filters. Collapsible toolbar; visibility toggle in the window top-bar menu.
- **share** — modal with share link, iframe embed (with size options), draggable IIIF icon, and manifest-URL copy. (Possible future home for content-state sharing.)
- **download** — modal offering multiple image sizes and associated artifacts such as OCR.

---

## 6. IIIF support summary

| Capability | Spec | Notes |
|---|---|---|
| Presentation API | v2 and v3 | Both handled throughout (e.g., collections: v2 `manifests` / v3 `items`) |
| Image API deep zoom | ✅ | Via OpenSeadragon |
| Table of Contents | ✅ | v3 `structures`; v2 ranges with `viewingHint: top` |
| Paged / book behavior | ✅ | v2 `viewingHint` / v3 `behavior: paged` |
| Viewing direction (RTL) | ✅ | Independent of UI language direction |
| Annotations & layers | ✅ | Show/hide, reorder, opacity |
| Auth API | v1 (and 0.x profiles) | All four profiles |
| Search API | v1 | Incl. autocomplete and pagination |
| A/V (v3 `duration`) | ✅ | Native HTML5 only; no HLS |
| VTT captions | ✅ | v3 supplementing and v2 content |
| Collections | ✅ | Nested, with breadcrumb navigation; per-level fetch cached in Redux |

---

## 7. Known issues and open work

- **Language state alignment** — manifest language vs. app language can get stale.
- **Book view** — pan/zoom resets between pages; facing-page centering is off.
- **Silent auth failures** — external and kiosk flows give no user feedback on failure; the image just stays degraded.
- **Search snippet quality** — depends entirely on the server's `hits` array.
- **Workspace import/export** — unvalidated raw JSON; smoother UX or documented "recipes" would help.
- **HTML5 A/V limitations** — no HLS; institutions route around Mirador for video.
- **Show collection button** — absent when a manifest is opened directly by URL (no collection path in state); by design but surprising.
- **UX questions under discussion** — the two-step Add resource flow and whether the catalog should be a navigable page; paging overlay screen real estate; whether the rights display needs its own panel; visibility of the workspace-type option; hiding the whole navigation bar rather than just zoom buttons; whether Jump to window is needed outside Elastic mode; drag-and-drop manifest support.
