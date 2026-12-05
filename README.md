<div align="center">

# THE ELDER SCROLLS IV: OBLIVION
### ULTIMATE VITA EDITION

*Bringing Cyrodiil to PlayStation Vita.*

![Platform](https://img.shields.io/badge/Platform-PS_Vita-244b80?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-ARMv7-7d633d?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Pre--Alpha-b58b49?style=for-the-badge)
![Hardware milestone](https://img.shields.io/badge/Hardware_milestone-v067-39734d?style=for-the-badge)

[About](#about) · [Development status](#development-status) · [Screenshots](#screenshots) · [Roadmap](#roadmap) · [Credits](#credits)

</div>

---

## About

Oblivion – Ultimate Vita Edition is an unofficial fan project aiming to bring the original 2006 release of *The Elder Scrolls IV: Oblivion* to the PlayStation Vita through a native ARMv7 engine implementation.

The goal is to preserve the original game experience while adapting its engine, rendering, audio and memory management to the Vita's hardware.

This is my first game porting project, which I work on alongside nursing school. Development is ongoing, and there is no release date yet.

## Development status

**Pre-alpha — not yet a complete playable game.**

The v067 milestone successfully runs on physical PS Vita hardware. Character creation and movement inside the Imperial Prison have been demonstrated, although loading remains slow and can be unstable.

| Physical hardware milestone | Result |
| --- | --- |
| Imperial Prison performance after loading | 30.87–40.08 FPS (approximately 36 FPS) |
| Native execution | ARMv7 |
| CPU affinity tests | Four cores accessible with CapUnlocker |
| CPU/GPU clocks | Not reliably recorded; overclocking was used during testing |

These measurements describe a limited prison scene, not the complete game. Four-core access does not imply full multicore utilization.

### Current progress

- [x] Native startup on physical PS Vita
- [x] Character creation and FaceGen customization
- [x] Original prison geometry, DDS textures and lighting
- [x] Grounded player movement and collision
- [x] Original background music
- [x] Initial HUD and crosshair
- [ ] Reliable startup and prison loading
- [ ] Complete first-person arms, fists and combat
- [ ] Reliable original dialogue on physical hardware
- [ ] Complete NPC behavior and scripted tutorial
- [ ] Full exterior world streaming

Several implemented systems are still partial. Emulator results and physical hardware results are tracked separately.

## Screenshots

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

The exaggerated FaceGen preview demonstrates slider deformation at an extreme setting. These are work-in-progress captures, not final visuals. v068 is shown in emulator captures; the documented physical hardware milestone remains v067.

## Technical direction

The existing native Vita implementation uses VitaSDK, vitaGL/GXM, C++, Rust-based asset processing and Jolt Physics. The current development approach uses original game data rather than conventional static recompilation of the original x86 executable.

We are also exploring a more direct adaptation of the reconstructed Oblivion engine used by [Viblivion](https://github.com/new-coke/viblivion), including a Vita-specific graphics backend and ARMv7 optimizations. This is an experimental direction, not a completed port. The working v067 hardware baseline is being preserved while alternatives are evaluated.

## Roadmap

| Milestone | Status |
| --- | --- |
| Native hardware proof of concept | Achieved (v067) |
| Loading stability and hardware profiling | In development |
| Reconstructed engine feasibility and integration | Experimental |
| First-person combat and original sound events | Planned |
| Complete Imperial Prison sequence | Planned |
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
