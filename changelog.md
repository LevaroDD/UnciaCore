# UnciaCore 1 — Changelog & update notes

**Uncia SkyBlock+** — first release · Minecraft 26.3 · Fabric 0.20.1 · OpenJDK 25

## Setup wizard — UnciaCore 1

- **Uncia SkyBlock+ identity** — the pack launches as **Uncia SkyBlock+** with a snow-leopard emblem: seamless transparent Welcome emblem, pack icon, launcher icon, window icons, a full **UNCIA SKYBLOCK+** main-menu title lockup and an edition logo.
- **Sidebar + two-column layout** — the wizard is a single window with a dark sidebar grouped into **Setup** (Welcome, Performance, Visuals & packs, HUD & chat), **Helpers** (Game helpers), **Routing** (Routes & waypoints, Keybinds) and **Finish** (Review & apply, Backups & restore, Changelog). PgUp / PgDn jump between steps.
- **Welcome page** — the complete uncropped Uncia emblem, intro, "what's included", step cards that jump straight to the right page, and a handy hotkey cheat sheet. Modrinth / GitHub links live once, at the bottom of the sidebar.
- **Fixed 960×540 canvas** — the whole wizard is laid out on a 960×540 design canvas stretched to fill the window at every screen size, resolution and GUI scale, so the layout looks the same everywhere; every texture (emblem, pack icons, shader tile, HUD preview) is scaled into its box instead of being cropped.
- **Clean text-only pages where it helps** — the sidebar is text-only (brand name + version, grouped steps, Modrinth/GitHub links at the bottom, no decorative emblems). Performance, Routes & waypoints and Keybinds are text-only — no placeholder pictures. HUD & chat adds a preset preview card for the selected HUD profile.
- **Option cards with detail panels** — every profile card shows a radio, badge and one-line summary; the selected option's detail panel shows its description, highlights, a specs table or keycap list (two columns when long).
- **Visuals & resource packs** — pixel-framed detail card in the left column: big square pack art beside the category chip, title and description, a footer with the author and Recommended/Optional, then the coloured ON/OFF status, pack notes and a pixel-framed blue TIP box under an ABOUT THIS PAGE chip. Shader presets use the same card with their preview tile. Pack rows show their real icon, coloured title, description, author and a boxed ON/OFF chip; hover a pack or shader to preview it, click a pack to pin/toggle it. The Immersive group keeps All on / All off shortcuts and the pack order stays fixed.
- **Game helpers on one page** — aspect tabs (Dungeons, Mining, Farming, Fishing, Foraging, Rift, Kuudra, Slayers, Bazaar & AH) with per-tab Recommended / Max helpers / All off presets and 372 plain on/off switches. The Dungeons tab lists only NoammAddons, Odin, Blade Addons and NoFrills helpers (97 switches, 31 recommended).
- **Routes & waypoints** — four presets: Odin + NoammAddons (recommended), NoammAddons only, Odin only, or Off. Skyblocker secret waypoints and Stella routes are always kept OFF so lines never draw twice.
- **Review & apply** — a read-only summary of every current choice with helper counts per tab and pack totals, a **Re-apply everything now** button and shortcuts to Backups and Changelog.
- **Backups, restore & export** — create snapshots, refresh, restore/unqueue, export, and drop your own `.zip` backups into `unciacore/imports/`.
- **Placeholder preview art** — the HUD preset preview card uses the clearly labelled `PLACEHOLDER` HUD tiles until real in-game HUD screenshots are supplied; Reimagined and UltraFast shader cards keep `PLACEHOLDER` tiles until their real shots arrive (Shaders OFF and Unbound + Euphoria use real screenshots). Other placeholder page previews in the jar are not shown.
- **Every click saves and applies immediately** — the first change each session takes a `pre-apply` backup; the footer says when to restart Minecraft, and the plan is re-checked at pre-launch so nothing is lost when Minecraft rewrites `options.txt` on exit.
- **Dark high-contrast look** — flat dark navy background, one sky-blue accent, white text, green = on, grey = off and amber only for warnings.
- **Credits & licenses** — huge thanks to **SkyBlock Enhanced** by Kd_Gaming1 and **ALAND** for the inspiration and resource-pack polish (full credits in `CREDITS.md`). UnciaCore and original Uncia SkyBlock+ work are both **MIT licensed** (`LICENSE` and `LICENSE-MODPACK.txt`); bundled third-party content keeps its own license.
- **Odin JSON config support** — the patch engine can edit JSON files whose root is an array.

## Pack contents

- **113 Fabric mods** for Minecraft 26.3 on Fabric Loader 0.20.1, all resolved from Modrinth and pinned by hash. **UnciaCore** is bundled and included in the pack.
- **22 curated resource packs** and **3 shader packs** — curated visuals ON, shaders OFF by default. ALAND's Enchanted Books is not included.
- **Clean HUD, curated keybinds** — macros and auto-actions off, 1080p fullscreen, GUI scale 2, 120 FPS cap, render distance 10 / simulation distance 7.
- **Custom main menu** — Simple Menu with the full **UNCIA SKYBLOCK+** title lockup, custom window title and icon, Realms hidden and a Modrinth button.
- **Commands** — `/unciacore` (alias `/slc`) opens the wizard; `apply`, `backup`, `status` and `reload` subcommands are built in.

---

*UnciaCore is MIT licensed and built for Fabric 26.3. Uncia SkyBlock+ original work is MIT licensed (see `LICENSE-MODPACK.txt`); all bundled mods and resource packs keep their original licenses and authorship — see `CREDITS.md`. Thanks to SkyBlock Enhanced by Kd_Gaming1 and ALAND. Project pages: https://modrinth.com/modpack/leopard-skyblock-modpack and https://modrinth.com/mod/unciacore*
