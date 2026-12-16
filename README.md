# Ultima: Vice & Virtue v1.0

**By RetchERezzed | Private test release**

A NES ROM hack of Ultima III that expands moral freedom while preserving the original adventure, challenge, and quest requirements.

![Actual v1.0 gameplay: Royal City and earned Honored reputation](media/Ultima_Vice_and_Virtue_v1.0_12s_15fps.gif)

## Features

- Local reputation in all 11 settlements, with 141 eligible ordinary adult NPC source slots.
- Welcomed, Respected and Honored goodwill ranks; distrust and wanted responses.
- Persistent civilian and royal deaths, local law, restitution and consequences.
- Voluntary food, relief and regional protection deeds.
- A permanent independent campsite for supplies, recovery, advancement, saving and quest support.
- History-dependent epilogues and optional aid acknowledgment.
- Original native clues, quest progression, combat balance and service prices retained.

## Private visual-enhanced emulator edition (CP18 QA candidate)

[Visual-enhanced v1.0 BPS patch and readme](release/Ultima_Vice_and_Virtue_v1.0_Visual_Enhanced.zip) | [CP18 QA report](qa/Ultima_CP18_Visual_Fixes_QA.txt)

Adds four-screen terrain scrolling, reduced whole-actor sprite blanking, and repairs dungeon objects after closing a Gem or Cleric MAP view. CP18 additionally fixes late video writes during overworld status/menu and town dialogue drawing. Output CRC32 **82F76942**. Windows now reveal more slowly. Requires MMC3/mapper 4 with four-screen support and extended sprite limit; walking is slower, old emulator states are incompatible, and actual NES hardware is unverified. All seven ending history cases completed the native final castle and credits (three earned checkpoints and four controlled-history cases). Some exact-build interactions and route retries remain incomplete, as listed in the CP18 report. Keep this visual edition private as a QA candidate. The standard IPS below remains a fallback. Do not stack them.

## Private standard edition download

[IPS patch and readme](release/Ultima_Vice_and_Virtue_v1.0_Final.zip) | [12 native screenshots](media/Ultima_Vice_and_Virtue_v1.0_Final_Screenshots.zip) | [QA evidence and testing guide](qa/Ultima_Vice_and_Virtue_v1.0_QA_and_Playtest.zip)

Apply only to your own unmodified USA iNES ROM, CRC32 **AF09AF09**. Patched CRC32: **A5AD2B7F**. Use a fresh game and back up any existing saves. Do not stack patches or use mismatched emulator states.

## Private testing status

The exact final patch passed all 11 native settlement dialogue checks, seven targeted ending/credits replays, 24,608 reaction-machine checks and 43,200 existing regression comparisons. Campaign testing builds on prior segmented, native campaign checkpoints. It was not seven new full playthroughs.

The standard-edition (pre-CP18) release GIF is 12 seconds: three continuous four-second native sequences, sampled at 15 FPS from a 30 FPS extraction. Scenes show overworld exploration, earned Honored dialogue, and a controlled wanted-state restitution and custody test. No fabricated movement or interpolation. The same party sprite flicker was reproduced in unmodified Ultima III; see the [comparison note](qa/Flicker_Comparison.txt).

**Physical NES and independent player testing remain outstanding.** Keep this repository private until the owner approves public publication. Do not invite testers or share a link without owner approval.

[Full readme](Readme.txt) | [Checksums](SHA256SUMS.txt) | [Private playtest response form](qa/Tester_Feedback.txt)

Unofficial fan project. No ROM, BIOS, emulator, or standalone proprietary assets are provided.
