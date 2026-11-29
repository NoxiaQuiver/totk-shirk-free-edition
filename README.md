# ToTK Shirk-Free Edition

A community mod for Muslim Zelda fans concerned about polytheistic references and simulated worship in *The Legend of Zelda: Tears of the Kingdom*.

The project aims to neutralise religious terminology, interaction prompts and selected dialogue whilst preserving the original gameplay, artistic direction and progression.

**This is primarily a text-based localisation mod, not a visual asset or gameplay overhaul.** It modifies the game's language archives without replacing character models, textures, animations, environments or gameplay mechanics.

## v0.3.0 Beta | Ready-to-install packages

- **Game version:** 1.4.3
- **Platform:** Nintendo Switch with Atmosphère LayeredFS
- **Mod type:** Text modification and localisation
- **Availability:** 15 regional language variants

No Python, Zstandard installation, RomFS extraction or build commands are required for these prebuilt packages.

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

## Installation

1. Ensure your Nintendo Switch is running Atmosphère custom firmware.
2. Ensure the installed game is version **1.4.3** and fully close it.
3. Download the ZIP corresponding to your game's language and extract it on your PC.
4. Back up existing ToTK modifications. Remove any previous version of this mod's language overrides and resource table without removing unrelated mods.
5. Copy the extracted `atmosphere` folder to the root of your Switch's microSD card. Merge folders if prompted.
6. Safely eject the card, reboot into Atmosphère and launch the game.

Each package contains its corresponding language archive and Resource Size Table (RESTBL).

**Install only one language package at a time.** Do not overwrite a resource table required by another mod without a compatible merge.

## What changes?

The modification focuses on recontextualising religious terminology and selected interactions through text.

Examples from the English edition:

| Original | Modified |
|---|---|
| Pray | Inspect |
| Goddess Statue | Ancient Terminal |
| Shrine | Trial Chamber |
| Light of Blessing | Light Crystal |
| Mother Goddess Statue | Central Terminal |
| Horned Statue | Essence Terminal |
| Bargainer Statue | Exchange Terminal |
| Rauru's Blessing | Rauru's Reward |
| Temple of Time | Hall of Time |

Additional changes include selected NPC dialogue, quest objectives, inventory descriptions, map annotations and tutorial messages.

## Technical scope

| Component | Modified |
|---|---|
| Interaction prompts | Yes |
| Religious terminology | Yes |
| Selected NPC dialogue | Yes |
| Quest objectives | Yes, selected entries |
| Item descriptions | Yes, selected entries |
| Map annotations | Yes, selected entries |
| Resource Size Table | Yes, for memory allocation |
| Character models | No |
| Environmental models | No |
| Textures | No |
| Animations | No |
| Music and spoken audio | No |
| Combat mechanics | No |
| Underlying gameplay logic | No |

The mod operates through Atmosphère's LayeredFS mechanism, which loads replacement language files without rebuilding or permanently modifying the original game installation.

## Status and limitations

American English retains the hardware-tested v0.2.1 hotfix. All other regional variants have passed offline checks but still require physical Nintendo Switch testing.

The non-English variants are first-pass localisations and require native-speaker review.

As this is primarily a text-based modification, original religious imagery, statues, animations, spoken dialogue and underlying interactions remain present.

Full dialogue parity, complete gameplay regression testing and removal of all religiously problematic material have not yet been established.

The project name expresses its development objective, not a guarantee of religious permissibility.

## Troubleshooting

If the game crashes:

- Verify that your game version is 1.4.3.
- Ensure only one language package is installed.
- Confirm that the corresponding Resource Size Table is present.
- Check for conflicts with other modifications.

To uninstall the mod, remove only its two override files or restore your backed-up versions.

**Never delete the entire Atmosphère directory.**

## Reporting issues

Community contributions are welcome, particularly for localisation improvements and hardware testing.

When reporting an issue, include:

- Language code
- Game version
- Atmosphère version
- Mod version
- Exact location or quest
- Screenshot or crash report, if available

Never attach console keys or game dumps.

## Distribution notice

This package collection is prepared for private testing. The modified language archives contain original game material. Do not publish or distribute them without appropriate rights or permission. Patch-based distribution is the recommended public distribution method.

This is an independent, unofficial fan modification and is not affiliated with or endorsed by Nintendo.

---

**No Shirk in Gaming | Faith First.**
