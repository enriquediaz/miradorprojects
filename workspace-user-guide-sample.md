Source: [Mirador capability assessment](https://docs.google.com/spreadsheets/d/1jMal9yNxIHpgwDctQkkT1Pyc23vMpPq_5ypddZ3nLHg/edit?usp=sharing), Jun 22, 2026

# The Mirador Workspace

The workspace is everything you see when Mirador loads: the area that holds your viewing windows, plus the vertical control bar on the left side of the screen. You can open several items side by side, rearrange them, and customize how the whole app looks and behaves.

> 📷 *Screenshot: full Mirador workspace with two windows open and the control bar highlighted*

## Working with multiple windows

Each item you open gets its own window. Windows are fully independent — each one keeps its own manifest, page position, zoom level, and view mode, so paging forward in one window never affects another. This makes the workspace well suited to comparing items side by side.

**To open another item,** click the large **+** button at the top of the control bar, then choose an item from the list or select **Add resource from URL** at the bottom right to paste a IIIF manifest URL.

## Choosing a workspace layout

Mirador offers two ways of arranging windows:

- **Mosaic** (default) — windows tile together in a grid. Drag a window's title bar to swap positions; drag the edges between windows to resize.
- **Elastic** — windows float freely, like a desktop. Move and resize them anywhere, even overlapping.

**To switch layouts,** click the **⚙ settings** button in the control bar and choose your preferred workspace type under **Workspace**.

> 📷 *Screenshot: the same two items shown in Mosaic vs. Elastic layout*

### Finding a hidden window

In Elastic mode, windows can overlap and hide one another. Click the **Jump to window** button in the control bar to see a list of all open windows and bring any one of them to the front. A small badge on the button shows how many windows are open.

## Customizing the app

All of these options live behind the **⚙ settings** button in the control bar:

**Change the language.** Choose from the list of available interface languages. This changes the language of Mirador's own menus and buttons. (It's separate from the language *of the item you're viewing* — if a manifest offers its metadata in several languages, you pick that in the window's information panel. Choosing an app language that the manifest also offers will select it there automatically.)

**Switch between light and dark themes.** Select **Light** or **Dark**. Your institution may also provide additional custom themes.

**Hide the zoom controls.** Turn off the on-screen zoom buttons if you prefer to zoom with your mouse or trackpad only.

## Going fullscreen

Click the **fullscreen** button in the control bar to expand the entire workspace to fill your screen. Press **Esc** to exit. (Each window also has its own fullscreen button in its top bar, if you only want to enlarge one item.)

## Saving and restoring your workspace

You can export your current workspace — open windows, layout, and settings — as a JSON file, and import it later to pick up where you left off or share an arrangement with a colleague.

**To export or import,** click the **import/export** button in the control bar.

> ⚠️ **Known limitation:** the exported file is a raw settings JSON and isn't validated on import. Edit it by hand with care.

---

## FAQ

**Why did my "Add resource" list disappear after refreshing the page?**
The resource list is part of Mirador's in-session state, not a separate page. Refreshing the browser returns you to your workspace; click the **+** button again to reopen the list.

**I changed the app language, but the item's metadata didn't change. Why?**
The app language and the manifest's metadata language are set separately. Check the item's information panel for a language picker — it appears only when the manifest actually provides multiple languages.
