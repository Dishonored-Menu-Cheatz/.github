<p align="center">
  <a href="#tabs">Menu tabs</a> · <a href="#overview">Overview</a> · <a href="#keywords">Keywords</a> · <a href="#setup">Setup</a> · <a href="#reqs">Requirements</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a>
</p>

<h1 align="center">🎛️ Dishonored Menu Cheatz — External Menu for Dishonored on Windows</h1>

[![Download Dishonored Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<p align="center"><b>Stats, resources and encounter data — offline, your save, your pace.</b></p>
<p align="center"><sub>Menu Cheatz · 2026 edition · Windows 10 / 11 · 64-bit</sub></p>

A trainer menu for Dishonored: stats, resources, items and quality-of-life toggles for a single-player run. Built for the second playthrough and for testing a build without farming it first.

> **What this is:** an external menu for **Dishonored** — four tabs, a readable config beside the executable, one profile per playstyle, and nothing written outside its own folder.

| | |
|---|---|
| Product | Dishonored Menu Cheatz |
| Type | trainer menu for a single-player action game |
| Game | Dishonored |
| Platform | Windows 10 / 11, 64-bit |
| Edition | 2026 |
| Status | Concept build |

---

<a id="tabs"></a>
## ✨ Menu tabs

Four tabs, eight options each. Expand a tab for the full list.

<details>
<summary><b>👁️ Vision & info</b> — 8 options</summary>

- Preset cycling hotkey for different engagement ranges
- Item rarity colours you define yourself
- Skeleton distance scaling for long-range readability
- Distance markers in metres with a configurable cap
- Streamproof rendering so the overlay stays out of captures
- Draw distance slider instead of one fixed range
- Per-element toggles — every marker is its own switch
- Name labels with team and enemy colour separation

</details>

<details>
<summary><b>🧰 Trainer controls</b> — 8 options</summary>

- Item spawner with a search field
- Weight and carry-limit removal
- Save backup taken before the first edit of a session
- Currency and resource editing
- Unlock helper for abilities and perks
- God mode toggle with a damage-type breakdown
- Teleport to map marker
- Experience and level adjustment

</details>

<details>
<summary><b>📈 Progression</b> — 8 options</summary>

- Per-save profile slots
- Skill and attribute point allocation
- Currency and resource editing
- Unlock helper for abilities and perks
- Crafting material amounts
- Experience and level adjustment
- Reputation and faction values
- Save backup before the first edit

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Font size and language hints for non-English Windows
- Multi-profile slots for different playstyles
- Automatic config backup before every update
- Applied-module log so you can see what was on at the time
- Portable folder layout — move it, back it up, delete it
- Menu scale, opacity and theme controls
- Panic key that resets every tab to default
- Profiles storing the whole menu layout, not one tab

</details>

---

<a id="overview"></a>
## 📖 Overview

A second playthrough is where a single-player game either opens up or becomes a chore. The menu exists for that fork: skip the grind, test an idea, look at the numbers behind an encounter, and keep the parts that are actually interesting.

A note on the external design: the menu runs as its own process, draws over the game window, and reads only what it needs. That is why the build ships as a folder with a launcher rather than a patched binary — and it is also why the whole thing can be removed with one directory delete, leaving nothing in the registry.

The honest boundary: this is a concept build. Behaviour follows the game's own patches, specific version numbers are not promised, and a value a patch changes has to be re-checked in the config.

---

<a id="edition"></a>
## 🆕 2026 Edition — What Changed

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

---

<a id="keywords"></a>
## 🔍 SEO Keywords

dishonored menu cheatz, dishonored menu cheats, dishonored cheat menu, dishonored mod menu, dishonored menu, dishonored cheats, dishonored hacks, dishonored cheat panel, dishonored cheat download, dishonored menu download 2026, dishonored cheats 2026, dishonored trainer, dishonored trainer download, dishonored god mode, dishonored god mode download, dishonored infinite stamina

dishonored infinite stamina download, dishonored item spawner, dishonored item spawner download, dishonored stat editor, dishonored stat editor download, dishonored save editor, dishonored save editor download, dishonored esp, dishonored esp download, dishonored teleport, dishonored teleport download, dishonored no clip, dishonored no clip download, dishonored speed hack, dishonored speed hack download, dishonored mod menu download

dishonored cheat panel download, dishonored trainer menu, dishonored trainer menu download, dishonored external trainer, dishonored external trainer download, dishonored cheat features, dishonored menu tabs, dishonored cheat overlay, dishonored external overlay, dishonored cheat config, dishonored cheat profile, dishonored menu settings, dishonored cheat guide, dishonored cheat setup, dishonored cheat tutorial, dishonored cheat not working

dishonored cheat update, dishonored cheat reddit, dishonored cheat github, dishonored cheat working, dishonored menu cheatz download, dishonored best cheats, dishonored cheat pc, dishonored cheat windows 10, dishonored cheat windows 11, dishonored cheat system requirements

---

<a id="setup"></a>
## 📥 Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Dishonored and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

- **Not into Program Files.** Windows protects the folder and the menu needs write access to `config/`.
- **Antivirus exclusions** if the launcher is flagged — packed executables attract heuristic hits.
- **Keep a default profile.** An untouched layout is the only honest baseline for comparison.

## Files

```text
dishonored-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

---

<a id="reqs"></a>
## 🖥️ Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 16 GB | 32 GB |
      | GPU | GTX 1660 Super / RX 5600 XT | RTX 3070 / RX 6800 XT |
| Privileges | Administrator | Administrator |

---

<a id="fix"></a>
## 🛠️ Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add the folder to exclusions |
| Overlay not visible | Start the menu before the game window appears |
| Aim feels too strong | Raise smoothing and lower the FOV radius |
| Vision tab costs frames | Reduce draw distance and disable skeletons |
| Keys stop responding | Keep the game window focused; check the hotkey editor |
| Menu key does nothing | The bind was changed — reset `keys.ini` |
| Settings not saved | The folder is read-only; move it out of Program Files |
| Nothing works after a patch | A patch shifted values; check for a refreshed build |

---

<a id="faq"></a>
## ❓ FAQ

**Is this single-player only?**  
Yes. It is built for offline saves and is not designed for any online mode.

**Will it corrupt my save?**  
It takes a backup before the first edit of a session; keep your own copy as well.

**Can I revert?**  
Yes — restore the backup, or toggle the value back.

**What does external mean?**  
The trainer reads and writes values at runtime; game files stay as installed.

**Where is the config stored?**
In `config/` beside the executable, as plain text you can diff and back up.

**How do I remove it?**
Delete the folder. Nothing is registered system-wide and no service remains.

---

[![Download Dishonored Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<p align="center"><sub>Dishonored Menu Cheatz · external menu · 2026</sub></p>
