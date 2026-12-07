![Prism Launcher (Minecraft Forge)](./assets/hero.svg)

### [**📘 Prism Launcher (Minecraft Forge) (v2.4.6) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# Prism Launcher (Minecraft Forge) — Client Plugin & Configuration Pack (v2.4.6 · Windows 10/11 x64)

Modular client extension and configuration loader for **Prism Launcher (Minecraft Forge)** (`v2.4.6`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **🔗 Release Distribution (`v2.4.6`):** The verified Windows 10/11 (x64) package (`prism-launcher-minecraft-mod-v4-v2.4.6-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Setup Instructions (`v2.4.6` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `prism-launcher-minecraft-mod-v4-v2.4.6-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./presets/` |

---

## Plugin & Loader Architecture (`Prism Launcher (Minecraft Forge)` v2.4.6)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./core/` & `./presets/`).

---

## Default Configuration Profile (`./presets/prism_launcher_minecraft_mod_v4.json`)

```json
{
  "package": "prism-launcher-minecraft-mod-v4",
  "target": "Prism Launcher (Minecraft Forge)",
  "version": "v2.4.6",
  "build_salt": "0x383BAF",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
prism-launcher-minecraft-mod-v4/
├── presets/
│   └── prism_launcher_minecraft_mod_v4.json        # Default runtime parameters & keybind presets
├── core/
│   ├── prism_launcher_minecraft_mod_v4_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Prism Launcher (Minecraft Forge)` (`prism-launcher-minecraft-mod-v4`) |
| **Version** | `v2.4.6` (Build `0x383BAF`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `prism-launcher-minecraft-mod-v4-v2.4.6-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `303389dc3b4d2c112fe47140...` |
| **License** | `BSD-3-Clause` |

---

## Live Dashboard Preview (`v2.4.6`)

![Prism Launcher (Minecraft Forge) Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`prism launcher minecraft` · `prism launcher minecraft mod v4` · `prism launcher minecraft v2.4.6` · `prism launcher minecraft windows 11` · `prism launcher minecraft x64` · `prism launcher minecraft download` · `prism launcher minecraft github` · `prism launcher minecraft 2026` · `prism launcher minecraft portable` · `prism launcher minecraft setup` · `prism launcher minecraft config` · `prism launcher minecraft release`
