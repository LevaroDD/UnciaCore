# Modrinth page setup — copy/paste sheet

Everything in this folder is ready to upload manually. Both projects launch as **version 1** (first release). Create the **modpack project first**, then the **mod project**, then add one version to each.

---

## 1. Modpack project — Uncia SkyBlock+

**Create project → Modpack**

| Field | Value |
|---|---|
| Name | `Uncia SkyBlock+` |
| URL slug | `leopard-skyblock-modpack` |
| Summary | see `modpack/summary.txt` |
| Project type | Modpack |
| License | MIT |
| Categories / tags | Adventure, Multiplayer, Optimization |
| Environment | Client-side required, Server-side unsupported |
| Icon | `modpack/icon.png` (512×512) |
| Description / body | paste the whole of `modpack/description.md` |
| Source link | `https://github.com/SnowLeopardSkyBlock/UnciaCore` |
| Issues link | `https://github.com/SnowLeopardSkyBlock/UnciaCore/issues` |
| Wiki / Discord / Donation | leave empty |

Summary (exact, 144 chars):

> A clean, pre-configured Hypixel SkyBlock modpack for Minecraft 26.3 (Fabric): 113 mods, curated visuals and the UnciaCore setup wizard.

**Then add version:**

| Version field | Value |
|---|---|
| Name | `Uncia SkyBlock+ 1` |
| Version number | `1` |
| Release channel | Release |
| Minecraft versions | `26.3` |
| Loaders | Fabric |
| Dependencies | none |
| File | `modpack/uncia-skyblock-plus-1.mrpack` |
| Changelog | paste `changelog.md` (shared with the mod) |

File SHA-1: `338842d04d95d54cda94be0e6887761e44983b63`

Optional files to attach/link on the page: `modpack/CREDITS.md`, `modpack/LICENSE-MODPACK.txt`.

---

## 2. Mod project — UnciaCore

**Create project → Mod**

| Field | Value |
|---|---|
| Name | `UnciaCore` |
| URL slug | `unciacore` |
| Summary | see `mod/summary.txt` |
| Project type | Mod |
| License | MIT |
| Categories / tags | Management, Utility |
| Environment | Client-side required, Server-side unsupported |
| Loaders / versions | Fabric · 26.3 (added with the version below) |
| Icon | `mod/icon.png` (512×512) |
| Description / body | paste the whole of `mod/description.md` |
| Source link | `https://github.com/SnowLeopardSkyBlock/UnciaCore` |
| Issues link | `https://github.com/SnowLeopardSkyBlock/UnciaCore/issues` |
| Wiki / Discord / Donation | leave empty |

Summary (exact, 147 chars):

> Setup and configuration companion for Uncia SkyBlock+: one clean window for performance, visuals, HUD, game helpers, routes, keybinds and backups.

**Then add version:**

| Version field | Value |
|---|---|
| Name | `UnciaCore 1` |
| Version number | `1` |
| Release channel | Release |
| Minecraft versions | `26.3` |
| Loaders | Fabric |
| File | `mod/unciacore-1.jar` |
| Changelog | paste `changelog.md` |
| Dependencies | **Fabric API** — Required (`P7dR8mSH`); **Mod Menu** — Optional (`mOgUt4GM`) |

File SHA-1: `b2b0206381a399a1003b1b8178b5e970dd164412`

Optional file to attach/link: `mod/LICENSE`.

---

## 3. Gallery (optional)

None required. If you want a gallery image:
- Modpack icon / logo: `modpack/icon.png` (transparent Uncia emblem, 512×512)
- Real shader screenshots available: `UnciaCore/artwork/screenshots/shaders/visuals-default.png` and `visuals-shaders.png`

---

## 4. Why these slugs matter

The mod and modpack already contain these links:
- Modpack: `https://modrinth.com/modpack/leopard-skyblock-modpack`
- Mod: `https://modrinth.com/mod/unciacore` (also `fabric.mod.json` homepage)

Use those exact URL slugs so the in-game Modrinth links and `fabric.mod.json` point to the right pages.
