# ToTK Shirk-Free Edition

A community mod for Muslim and Christian Zelda fans concerned about polytheistic references and simulated worship in The Legend of Zelda: Tears of the Kingdom. The project aims to neutralise religious terminology and selected dialogue whilst preserving gameplay and progression.

## v0.3.0 beta | Ready-to-install packages

**Game version:** 1.4.3  
**Platform:** Nintendo Switch with Atmosphère LayeredFS  
**Availability:** 15 regional language variants; select just one.

No Python, Zstandard installation, RomFS extraction or build commands are required for these prebuilt test packages.

## Choose your language

| Language | Region | Package | Hardware testing |
|---|---|---|---|
| American English | `USen` | [English-US.zip](packages/English-US.zip?raw=true) | Initial test passed |
| British English | `EUen` | [English-UK.zip](packages/English-UK.zip?raw=true) | Pending |
| European French | `EUfr` | [French-EU.zip](packages/French-EU.zip?raw=true) | Pending |
| Canadian French | `USfr` | [French-CA.zip](packages/French-CA.zip?raw=true) | Pending |
| European Spanish | `EUes` | [Spanish-EU.zip](packages/Spanish-EU.zip?raw=true) | Pending |
| Latin American Spanish | `USes` | [Spanish-LATAM.zip](packages/Spanish-LATAM.zip?raw=true) | Pending |
| German | `EUde` | [German.zip](packages/German.zip?raw=true) | Pending |
| Italian | `EUit` | [Italian.zip](packages/Italian.zip?raw=true) | Pending |
| Dutch | `EUnl` | [Dutch.zip](packages/Dutch.zip?raw=true) | Pending |
| Russian | `EUru` | [Russian.zip](packages/Russian.zip?raw=true) | Pending |
| Brazilian Portuguese | `USpt` | [Portuguese-BR.zip](packages/Portuguese-BR.zip?raw=true) | Pending |
| Japanese | `JPja` | [Japanese.zip](packages/Japanese.zip?raw=true) | Pending |
| Korean | `KRko` | [Korean.zip](packages/Korean.zip?raw=true) | Pending |
| Simplified Chinese | `CNzh` | [Chinese-Simplified.zip](packages/Chinese-Simplified.zip?raw=true) | Pending |
| Traditional Chinese | `TWzh` | [Chinese-Traditional.zip](packages/Chinese-Traditional.zip?raw=true) | Pending |

## Install

1. Ensure the installed game is version **1.4.3** and fully close it.
2. Download the ZIP for the language your game uses. Extract it on your PC.
3. Back up existing ToTK mods. Remove the previous edition's language overrides and resource table before installing a new package; do not remove unrelated mods or Atmosphère itself.
4. Copy the extracted `atmosphere` folder to the root of your Switch microSD card. Merge folders if prompted.
5. Safely eject the card, reboot into Atmosphère and launch the game.

Each package contains its matching language archive and Resource Size Table (RESTBL). Do not install multiple languages together or overwrite a resource table required by another mod without a compatible merge.

## What changes

- The Pray interaction prompt becomes Inspect (or its localised equivalent).
- Religious terms, map labels, item descriptions and selected dialogue are neutralised.
- Resource allocations are adjusted to accommodate the modified language archive.

## Status and limitations

American English retains the hardware-tested v0.2.1 hotfix. Other regional variants have passed offline checks but still need physical Switch testing. The non-English variants are first-pass localisations and need native-speaker review. Full dialogue parity, complete gameplay regression and removal of all religiously problematic material have not been established. Visuals, animations, spoken dialogue and underlying gameplay are unchanged. The project name expresses its objective, not a guarantee of religious permissibility.

If the game crashes, close it and remove only this mod's two override files, or restore your backed-up mod files. Never delete the entire Atmosphère directory.

## Reporting issues

Include the language code, game and Atmosphère versions, exact location or quest, and a screenshot or crash report if possible. Never attach console keys or game dumps.

## Distribution notice

This package collection is prepared for private testing. The prebuilt archives contain original game material. Do not publish or distribute them without appropriate rights or permission. The patch-based release is the recommended public distribution method. This project is not affiliated with Nintendo.
