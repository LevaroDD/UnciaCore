# UnciaCore

**UnciaCore** is the setup and configuration companion mod for **[Uncia SkyBlock+](https://modrinth.com/modpack/leopard-skyblock-modpack)** — a clean, pre-configured Hypixel SkyBlock modpack for **Minecraft 26.3 (Fabric 0.20.1)**. It turns the whole pack into one tidy in-game window: change a performance profile, a HUD layout, a shader preset or 372 game helper switches, and every click **saves and applies instantly**.

Bundled with Uncia SkyBlock+, and also available separately if you want to build your own instance around it.

> **Links:** [Modrinth](https://modrinth.com/mod/unciacore) · [GitHub](https://github.com/LevaroDD/UnciaCore) · [Issues](https://github.com/LevaroDD/UnciaCore/issues) · [Uncia SkyBlock+ modpack](https://modrinth.com/modpack/leopard-skyblock-modpack)

---

## ✨ What it does

- **One window, everything in reach.** A dark, high-contrast layout with a sidebar grouped into **Setup**, **Helpers**, **Routing** and **Finish**. Open it from the title-screen **UnciaCore** button, from **Mod Menu**, or with `/unciacore` (alias `/slc`).
- **Instant apply on every click.** No "save and restart" dance. Each selection writes its config patches immediately, takes a `pre-apply` backup the first time, and remembers the plan so it is re-applied on the next launch (even after Minecraft rewrites `options.txt`).
- **Performance profiles.** Balanced 120 FPS, Max FPS — low-end / PvP, High quality and Cinematic — shaders-ready. Each tunes FPS cap, render/simulation distance, graphics, particles, clouds, shadows, mipmaps, anisotropy, biome blend, entity distance and menu blur.
- **Visuals & resource packs.** Shader preset cards (Shaders OFF, Complementary Unbound + Euphoria, Complementary Reimagined, MakeUp UltraFast) with real in-game previews, plus 22 curated resource packs with real icons, authors, coloured descriptions and individual switches in a fixed order.
- **HUD, chat & scoreboard presets.** Clean HUD, Clean HUD + info widgets and Bare minimum HUD — keep the custom Hypixel scoreboard while removing widget, tab, map and chat clutter.
- **Game helpers on one page.** Nine aspect tabs — Dungeons, Mining, Farming & Garden, Fishing, Foraging, Rift, Kuudra & Crimson, Slayers and Bazaar / Auction / Inventory — each with **Recommended**, **Max helpers** and **All off** presets and plain on/off switches (372 features in total).
- **Routes & waypoints.** Four presets: Odin + NoammAddons (recommended), NoammAddons only, Odin only, or Off. Skyblocker secret waypoints and Stella routes are always kept off so lines never double up.
- **Keybinds.** Three presets: Pack cheat sheet (11 curated bindings, every other mod key unbound), Essentials (F10 + C only) or Vanilla controls only.
- **Backups & restore.** Create snapshots, refresh, restore or unqueue a restore, export a copy, and drop `.zip` backups into `unciacore/imports/` to restore them. Automatic backup before the first change each session.
- **Review & apply.** A read-only summary of every current choice with helper counts per tab, pack totals, a **Re-apply everything now** button and shortcuts to Backups and Changelog.
- **Changelog inside the game.** Full release notes rendered on the Changelog step.

---

## 🧭 The wizard at a glance

| Step | What you can change |
|---|---|
| **Welcome** | Intro, what's included, hotkey cheat sheet and step shortcuts |
| **Performance & video** | Balanced / Max FPS / High quality / Cinematic profiles |
| **Visuals & resource packs** | Shader presets and 22 individually switchable resource packs |
| **HUD & chat** | Clean HUD / Clean HUD + info widgets / Bare minimum HUD |
| **Game helpers** | 9 aspect tabs, 372 switches, Recommended / Max / Off per tab |
| **Routes & waypoints** | Odin + NoammAddons / NoammAddons only / Odin only / Off |
| **Keybinds** | Pack cheat sheet / Essentials / Vanilla controls only |
| **Review & apply** | Read-only summary + Re-apply everything now |
| **Backups & restore** | Backups, restore, export and imports |
| **Changelog** | Release notes with update notes |

> The whole wizard is drawn on a fixed 960×540 canvas stretched to fill the window at every resolution, screen size and GUI scale, so it looks the same everywhere.

---

## 💬 Commands

| Command | What it does |
|---|---|
| `/unciacore` or `/slc` | Open the setup window |
| `/slc apply` | Apply the saved plan now |
| `/slc backup` | Snapshot your configs |
| `/slc status` | Show current state and last apply summary |
| `/slc reload` | Re-read pack data from disk |

---

## 📦 Requirements

- **Minecraft 26.3**, **Fabric Loader 0.20.1+**, **Java 25**
- **Fabric API** (required)
- **Mod Menu** (recommended — adds the Mods button and config entry)
- The pack data files live in `unciacore/` in your instance; UnciaCore creates its runtime files there automatically.

---

## 🚀 Installation

1. Install **Fabric 0.20.1** for **Minecraft 26.3** (or use the **[Uncia SkyBlock+](https://modrinth.com/modpack/leopard-skyblock-modpack)** modpack, which includes UnciaCore and everything pre-configured).
2. Drop `unciacore-1.jar` into your `mods/` folder — get it from [Modrinth](https://modrinth.com/mod/unciacore) or [GitHub Releases](https://github.com/LevaroDD/UnciaCore/releases/latest).
3. Launch the game and click **UnciaCore** on the title screen (or run `/unciacore` in game).

---

## 🎁 Credits & license

- **Inspiration:** [SkyBlock Enhanced](https://modrinth.com/modpack/skyblock-enhanced) by **Kd_Gaming1** — the benchmark for a pre-configured, wizard-driven SkyBlock pack; and **ALAND** for resource-pack polish and inspiration. Huge thanks to both.
- **Modpack:** [Uncia SkyBlock+](https://modrinth.com/modpack/leopard-skyblock-modpack) bundles 113 curated mods, 22 resource packs and 3 shader packs; all bundled content remains under its own license and authorship (see the modpack's `CREDITS.md`).
- **UnciaCore** is released under the **MIT License** — see the `LICENSE` file in the jar/source repository.
- Built by the **Uncia SkyBlock+ contributors**.

**Source & issues:** [github.com/LevaroDD/UnciaCore](https://github.com/LevaroDD/UnciaCore) · [Report an issue](https://github.com/LevaroDD/UnciaCore/issues)
