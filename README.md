<div align="center">

# THE ELDER SCROLLS IV: OBLIVION
### ULTIMATE VITA EDITION

*Bringing Cyrodiil to PlayStation Vita.*

![Platform](https://img.shields.io/badge/Platform-PS_Vita-244b80?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-ARMv7-7d633d?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Pre--Alpha-b58b49?style=for-the-badge)
![Hardware milestone](https://img.shields.io/badge/Hardware_milestone-p141-39734d?style=for-the-badge)

[Gameplay video](#gameplay-demonstration) · [About](#about) · [Development status](#development-status) · [Screenshots](#screenshots) · [Devlog](#development-log) · [Roadmap](#roadmap) · [Credits](#credits)

</div>

---

## Gameplay demonstration

<div align="center">
  <a href="https://youtu.be/2H7E8WosEIA"><img src="https://i.ytimg.com/vi/2H7E8WosEIA/hqdefault.jpg" width="640" alt="AI-generated promotional artwork for the physical PS Vita gameplay video"></a>
  <p><sub>AI-generated promotional thumbnail — not an actual gameplay screenshot. The video itself shows authentic gameplay recorded directly on physical PS Vita OLED hardware.</sub></p>
  <p><strong><a href="https://youtu.be/2H7E8WosEIA">▶ Watch the four-minute physical PS Vita gameplay demonstration on YouTube</a></strong></p>
  <p><em>p141 · PS Vita OLED · December 6, 2026 · Experimental pre-alpha</em></p>
</div>

Recorded directly from physical hardware, demonstrating the current native ARMv7 port rather than emulation or remote play. Rendering defects, variable performance and Save/Load instability remain unresolved in this milestone.

[Read the accompanying hardware development log](docs/devlogs/2026-12-06-p141.md).

## About

Oblivion – Ultimate Vita Edition is an unofficial fan project aiming to bring the original 2006 release of *The Elder Scrolls IV: Oblivion* to the PlayStation Vita through a native ARMv7 engine implementation.

The goal is to preserve the original game experience while adapting its engine, rendering, audio and memory management to the Vita's hardware.

This is my first game porting project, which I work on alongside nursing school. Development is ongoing, and there is no release date yet.

## Development status

**Pre-alpha — not yet a complete playable game.**

The reconstructed original Oblivion engine now runs natively on physical PS Vita. The current hardware candidate, **p141**, reaches Imperial Prison gameplay through New Game, with scripted dialogue and NPC arrivals demonstrated. Save/Load reliability, rendering correctness and heavy-scene performance remain major development priorities.

### Physical hardware milestones

| Build | Result |
| --- | --- |
| v067 (earlier native prototype) | Character creation, prison movement and approximately 31–40 FPS in a limited scene |
| p133 (reconstructed engine) | Existing save loaded in under 30 seconds; original NPC voices demonstrated |
| p141 (reconstructed engine) | New Game, improved perceived input responsiveness, scripted prison sequence; approximately 2.7–22.7 FPS in photographed scenes |

The earlier prototype and reconstructed engine are different implementations, and these results are not controlled comparisons. The p141 test recorded ARM 444 MHz and GPU 222 MHz, with no explicit performance profile enabled. Four-core access was previously demonstrated with CapUnlocker; full utilization is not yet established.

### Current progress

- [x] Reconstructed engine startup and interactive gameplay on physical PS Vita
- [x] Character creation and FaceGen
- [x] Original prison geometry and textures (rendering defects remain)
- [x] Grounded player movement and collision
- [x] Original music and NPC voice playback
- [x] HUD, menus and scripted prison dialogue
- [ ] Reliable Save/Load (p141 crashes on Continue and manual Save)
- [ ] Correct environmental and character lighting/materials
- [ ] Stable performance in NPC-heavy scenes
- [ ] Complete combat and tutorial on physical hardware
- [ ] Full exterior world streaming

Several implemented systems are still partial. Emulator results and physical hardware results are tracked separately.

## Screenshots

### Physical PS Vita — p141 · December 6, 2026

Photographs from the real PS Vita OLED hardware test, not Vita3K. These show experimental gameplay, including unresolved rendering defects. FPS overlays are scene-specific observations, not a whole-game benchmark.

<div align="center">
  <img src="docs/screenshots/physical-vita-05.jpg" width="850" alt="p141 physical PS Vita gameplay photograph 5">
  <p><em>Imperial Prison — p141 · physical hardware</em></p>
</div>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/physical-vita-01.jpg" width="100%" alt="p141 physical PS Vita test photograph 1"><br><em>Hardware test · 01</em></td>
    <td width="50%"><img src="docs/screenshots/physical-vita-02.jpg" width="100%" alt="p141 physical PS Vita test photograph 2"><br><em>Hardware test · 02</em></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/physical-vita-03.jpg" width="100%" alt="p141 physical PS Vita test photograph 3"><br><em>Hardware test · 03</em></td>
    <td width="50%"><img src="docs/screenshots/physical-vita-04.jpg" width="100%" alt="p141 physical PS Vita test photograph 4"><br><em>Hardware test · 04</em></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/physical-vita-06.jpg" width="100%" alt="p141 physical PS Vita test photograph 6"><br><em>Hardware test · 06</em></td>
    <td width="50%"><img src="docs/screenshots/physical-vita-07.jpg" width="100%" alt="p141 physical PS Vita test photograph 7"><br><em>Hardware test · 07</em></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/physical-vita-08.jpg" width="100%" alt="p141 physical PS Vita test photograph 8"><br><em>Hardware test · 08</em></td>
    <td width="50%"><img src="docs/screenshots/physical-vita-09.jpg" width="100%" alt="p141 physical PS Vita test photograph 9"><br><em>Hardware test · 09</em></td>
  </tr>
</table>

[Read the full p141 hardware development log](docs/devlogs/2026-12-06-p141.md).

### Historical prototype — Vita3K

Development captures from **Vita3K (PC emulator)**, collected December 5, 2026. Window titles are retained for transparency. Displayed emulator FPS must not be interpreted as physical Vita performance.

<div align="center">
  <img src="docs/screenshots/main-menu-v068.webp" width="850" alt="Oblivion main menu in v068 on Vita3K">
  <p><em>Main menu — v068 · Vita3K</em></p>
</div>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/facegen-v068.webp" width="100%" alt="FaceGen slider stress test"><br><strong>FaceGen slider stress test</strong><br><em>v068 · Vita3K</em></td>
    <td width="50%"><img src="docs/screenshots/prison-gate-v066.webp" width="100%" alt="Gate interaction and Redguard dialogue"><br><strong>Gate interaction and Redguard dialogue</strong><br><em>v066 · Vita3K</em></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/character-menu-v066.webp" width="100%" alt="Character attributes and menu tabs"><br><strong>Character attributes and menu tabs</strong><br><em>v066 · Vita3K</em></td>
    <td width="50%"><img src="docs/screenshots/prison-dialogue-smoke-test.webp" width="100%" alt="Breton dialogue and HUD"><br><strong>Breton dialogue and HUD</strong><br><em>Smoke test · Vita3K</em></td>
  </tr>
</table>

The exaggerated FaceGen preview demonstrates slider deformation at an extreme setting. These are work-in-progress captures, not final visuals. v068 is shown in these historical emulator captures; v067 was the earlier prototype hardware milestone.

## Development log

- [6 December 2026 — p141 physical hardware milestone](docs/devlogs/2026-12-06-p141.md): gameplay, detailed FPS observations, Save/Load crashes and rendering issues.

## Technical direction

The earlier native prototype used VitaSDK, vitaGL/GXM, C++, Rust-based asset processing and Jolt Physics. That working v067 baseline is preserved.

The active development track adapts the reconstructed original Oblivion engine from [Viblivion](https://github.com/new-coke/viblivion) and [TES4Decomp](https://github.com/SurDno/tes4decomp-public) to native ARMv7, using a Vita-specific vitaGL/GXM graphics backend, shader translation and persistent shader caching. Original PC game data is used locally.

Independent optimization work includes vertex/index processing, memory copies, GPU buffer management, native GXM profiling and optional fourth-core support. Candidate improvements require validation before being treated as physical hardware gains.

## Roadmap

| Milestone | Status |
| --- | --- |
| Native hardware proof of concept | Achieved (v067) |
| Loading stability and hardware profiling | In development |
| Reconstructed engine running on physical hardware | Achieved (p133/p141; experimental) |
| Original audio and scripted dialogue | Demonstrated; further validation needed |
| Save/Load and rendering correctness | In development |
| Complete Imperial Prison sequence | In development |
| Playable tutorial through the sewer exit | First alpha target |
| Cyrodiil and the full original game | Long-term goal |

The first public milestone is intended to be an early playable alpha covering the original opening, character creation, Imperial Prison and the tutorial through the sewer exit into Cyrodiil. This is a target, not a release commitment.

## Downloads and installation

There is no public playable release yet. Installation instructions and supported game-data requirements will be provided when an alpha is ready.

## Credits

- Bethesda Game Studios — the original *The Elder Scrolls IV: Oblivion*.
- [new-coke / Viblivion](https://github.com/new-coke/viblivion) — Nintendo Switch port and reconstructed-engine research.
- [SurDno / tes4decomp-public](https://github.com/SurDno/tes4decomp-public) — reconstructed Oblivion engine source.
- [Oblivion Android](https://github.com/HHKK0127/Oblivion_Android) — engine development reference.
- [NVForever](https://github.com/elpepi21/NVForever) and the Fallout: New Vegas Vita development community — platform research and inspiration.
- [VitaSDK](https://vitasdk.org/), [vitaGL](https://github.com/Rinnegatamante/vitaGL) and [Jolt Physics](https://github.com/jrouwe/JoltPhysics) — development tools and libraries.
- The PS Vita homebrew community.

Development is assisted by Claude and OpenAI Codex/ChatGPT. Existing source attribution and notices are retained as applicable.

This is an unofficial fan project, not an official Bethesda or PlayStation release. Original game assets and trademarks belong to their respective rights holders.

---

<div align="center">

*The road to Cyrodiil begins in a prison cell.*

</div>
