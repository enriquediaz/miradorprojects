Source: [Mirador capability assessment](https://docs.google.com/spreadsheets/d/1jMal9yNxIHpgwDctQkkT1Pyc23vMpPq_5ypddZ3nLHg/edit?usp=sharing), Jun 22, 2026

# Mirador User Guide

Mirador is a viewer for images, audio, and video published in the IIIF format. Libraries, archives, and museums around the world use it to share digitized collections. This guide explains what you'll see on screen and how to use it.

> 📷 *Screenshot: Mirador with one item open, key regions labeled: workspace control bar (left), window top bar, sidebar, viewing area*

---

## 1. Viewing images

### Zoom and pan

Zoom deeply into high-resolution images with your mouse wheel, trackpad, or the on-screen **+ / −** controls. Click and drag to pan. Images stay sharp at any zoom level.

### Turning pages

For multi-page items (books, manuscripts, albums), navigation arrows let you page forward and back through the item.

### Jumping to a page

You don't have to start at page one — use the thumbnail strip, the index panel (see below), or a direct link to open an item at a specific page.

---

## 2. The window

Every item opens in its own window with a top bar of controls.

### The sidebar

Click the **☰ menu** icon on the left of the window's top bar to open the sidebar. Depending on the item, you'll see some or all of these tabs:

**ℹ About this item** — the item's title, description, and catalog metadata, as provided by the publishing institution.

**© Rights** — attribution, license, and usage information.

**¶ Index** — two ways to move through the item: a page list (with optional thumbnails) and, when the publisher provides one, a **Table of Contents** with chapters and sections you can click to jump to.

**Annotations** — notes, transcriptions, or commentary attached to specific regions of the page. Click an annotation in the list to see it highlighted in the viewer. Use the **👁 visibility** toggle to show or hide all highlights at once.

> 💡 An orange dot on the annotations tab means annotations have loaded for the page you're viewing. If the tab appears without a dot, the item contains annotations somewhere, just not necessarily on the current page.

**Layers** — some images are published as stacked layers (for example, different photographs of the same manuscript page). Show or hide each layer, drag to reorder them, or adjust each layer's opacity with the slider.

### View modes

Click the view menu in the window top bar to choose how pages are displayed:

- **Single** — one page at a time (default)
- **Book** — facing pages side by side (appears only for items published as page-turning books)
- **Gallery** — all pages as a grid of thumbnails

> ⚠️ **Known issue:** in Book view, zoom is currently reset when turning pages, and facing-page centering can be off.

### Thumbnail strip

From the same menu, position the thumbnail navigation strip along the **bottom**, the **side**, or turn it **off**.

### Fullscreen and closing

The window top bar also has a **fullscreen** button (enlarges just that window) and a **✕ close** button.

### Right-to-left items

Items published in right-to-left reading order (such as Arabic or Hebrew manuscripts) automatically page and scroll in the correct direction, independent of the interface language.

---

## 3. The workspace

The workspace is everything you see when Mirador loads: the area holding your windows, plus the vertical control bar on the left.

### Working with multiple windows

Each item you open gets its own window. Windows are fully independent — each keeps its own item, page position, zoom level, and view mode, so paging forward in one never affects another. This makes Mirador well suited to side-by-side comparison.

**To open another item,** click the large **+** button at the top of the control bar, then choose from the list or select **Add resource from URL** at the bottom right to paste a IIIF manifest URL.

### Choosing a workspace layout

Mirador offers two ways of arranging windows:

- **Mosaic** (default) — windows tile in a grid. Drag a window's title bar to swap positions; drag edges to resize.
- **Elastic** — windows float freely, like a desktop. Move and resize them anywhere, even overlapping.

**To switch,** click the **⚙ settings** button in the control bar and choose the workspace type.

### Finding a hidden window

In Elastic mode, windows can overlap and hide one another. Click **Jump to window** in the control bar to list all open windows and bring any one to the front. A badge on the button shows how many are open.

### Customizing the app

All of these live behind the **⚙ settings** button:

**Language** — changes the language of Mirador's own menus and buttons. This is separate from the language *of the item's metadata*; if a manifest offers several languages, pick one in the item's information panel. Choosing an app language the manifest also offers will select it there automatically.

**Theme** — switch between light and dark. Your institution may provide additional themes.

**Zoom controls** — hide the on-screen zoom buttons if you prefer mouse or trackpad zooming.

### Going fullscreen

The **fullscreen** button in the control bar expands the whole workspace. Press **Esc** to exit.

### Saving and restoring your workspace

Export your current workspace — open windows, layout, and settings — as a JSON file, and import it later to pick up where you left off or share an arrangement with a colleague. Both actions are behind the **import/export** button in the control bar.

> ⚠️ **Known limitation:** the exported file is a raw settings JSON and isn't validated on import. Edit by hand with care.

---

## 4. Searching inside an item

If the publisher provides a search service, a **search** tab appears in the sidebar.

- Type a term; if the server supports it, suggestions appear as you type.
- Results are listed as text snippets with your match highlighted in context.
- Clicking a result jumps to that page and highlights the matched region on the image. By default, the first result navigates automatically.
- Long result lists load in pages — click **Load more** to fetch the next batch; earlier results stay in the list.

> 💡 Snippet quality varies by institution — some servers return full sentence context, others only the bare match.

---

## 5. Audio and video

Items published as audio or video play in a built-in player with standard controls (play/pause, volume, timeline).

- **Captions and subtitles** — when the publisher provides caption files, use your browser's native **CC** control to turn them on and choose a language.
- **Formats** — publishers can offer several file formats; your browser automatically picks one it supports.

> ⚠️ **Known limitation:** playback uses the browser's built-in player, which doesn't support streaming formats such as HLS. Some institutions use a different viewer for video for this reason.

---

## 6. Collections

Some IIIF resources are *collections* — curated groups of items, possibly nested.

- Opening a collection shows a browsing dialog listing its members with thumbnails.
- **Filter** the list by typing part of a title.
- Click a **sub-collection** to descend into it; the **Back** button climbs one level up.
- Click an **item** to open it in the current window.
- The dialog also shows the collection's own description and rights information.

After opening an item this way, a **Show collection** button in the item's sidebar takes you back to browsing.

> 💡 The Show collection button appears only when you arrived via a collection. Items opened directly by URL won't have it, because Mirador doesn't know which collection they belong to.

---

## 7. Optional toolbar tools

Institutions can add these tools to Mirador. If you don't see them, your instance doesn't include them.

### Image tools

A horizontal toolbar over the image with controls to **rotate**, **flip**, and adjust **brightness, contrast, saturation**, and other filters. Click **✕** to collapse the toolbar, or hide it entirely via the window's top bar menu.

### Share

Opens a dialog with sharing options: a **link** to the item, an **embed code** for placing the viewer on another website (with size options), a draggable **IIIF icon** for adding the item to another IIIF viewer, and a **copy link** button for the manifest URL.

### Download

Opens a dialog to download the image at various sizes, plus related files the publisher offers, such as OCR text.

---

## 8. Restricted items

Some items require sign-in or an acknowledgement before viewing at full quality.

- **You may briefly see a low-resolution version** while Mirador checks your access — if you have access, it upgrades to full quality automatically, without reloading the page.
- **If action is needed,** a bar appears at the bottom of the window explaining what's required, with a button that opens the institution's sign-in or acknowledgement page in a popup. Complete it and close the popup; the image reloads at full quality.
- **If sign-in fails,** the bar shows an explanation and a **Retry** button.
- **To sign out,** use the logout button in the same bar (shown only where the institution supports it).

> 💡 If you're already signed in through your institution (single sign-on), full-quality access often happens silently with no prompt at all.

---

## FAQ

**Why did the "Add resource" list disappear after refreshing the page?**
The resource list is part of Mirador's in-session state, not a separate page. Click the **+** button again to reopen it.

**I changed the app language, but the item's metadata didn't change. Why?**
App language and metadata language are set separately. Check the item's information panel for a language picker — it appears only when the manifest provides multiple languages.

**Why don't I see a Book view option?**
Book view appears only when the publisher marks the item as a paged book in its manifest.

**What does the orange dot on the annotations tab mean?**
Annotations for the current page have loaded. Without the dot, the item has annotations somewhere, but not yet fetched for this page.

**Why is there no search tab for my item?**
Search requires the publishing institution to run a search service for that item. No service, no tab.

**A restricted image stays blurry and nothing prompts me to sign in. What happened?**
Your institution may use silent (single sign-on) authentication, and the background request may have failed without a visible error. Try refreshing after signing in to your institution's portal, or contact the publisher.
