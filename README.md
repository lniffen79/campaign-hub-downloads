# TTRPG Gaming Hub — Android downloads

## About

TTRPG Gaming Hub is a local-first, 5e-compatible tabletop RPG console for Android. It brings character sheets, a dice roller, an initiative tracker, a journal, encounter tools and local generators together in one offline app. No account or cloud connection is required.

This repository is the public distribution point for the **no-books** build only. It intentionally contains no source code, rulebook PDFs/EPUBs, extracted book text, full-library APK, or `.hubpack`. The full bundled-library APK remains private.

The app was called **Campaign Hub** before December 2026. It is now **TTRPG Gaming Hub**, with the Android package `com.ttrpggaminghub` — see [Upgrading from Campaign Hub](#upgrading-from-campaign-hub).

## Download

- [TTRPG-Gaming-Hub.apk](https://github.com/lniffen79/ttrpg-gaming-hub/releases/latest/download/TTRPG-Gaming-Hub.apk)
- [SHA-256 checksum](https://github.com/lniffen79/ttrpg-gaming-hub/releases/latest/download/SHA256SUMS)
- [Latest release page](https://github.com/lniffen79/ttrpg-gaming-hub/releases/latest)

**SHA-256:** `3a59b0c1b2b42f6de93c1e41c5b9c41b4b7b12fe498ec1ca99802c4f14598646`

`CampaignHub-NoBooks.apk` in the same release is the identical file under the old name, kept so existing links keep working.

The APK does not include a book pack. Pack-dependent features are optional; see [Book packs](#book-packs).

## Upgrading from Campaign Hub

The rename also changed the Android package, so this build installs **beside** an older Campaign Hub install rather than replacing it, and it does not read the old app's data.

1. In the old app, open **Library → Data & devices → Back up campaign** and save the JSON file.
2. Uninstall the old Campaign Hub app.
3. Install TTRPG Gaming Hub, then open **Library → Data & devices → Restore campaign** and pick that file.

## Features

| Feature | What it does |
| --- | --- |
| **Characters** | Multiple character sheets with derived modifiers, saves, 18 skills with proficiency/expertise, passive Perception, spell save DC and attack, HP with temp HP, hit dice, spell slots, spells, inventory weight and encumbrance, currency and notes. Click an ability or skill to roll it; export or import sheets as JSON. |
| **Dice** | d4–d100, dice count and modifiers, advantage/disadvantage, expressions like `2d6+3` and `4d6kh3`, critical/fumble highlighting, and a persistent roll history. |
| **Library** | **Requires a pack.** Full-text search across an imported book pack with book and page/section citations, highlighted snippets, and a page reader. Android cannot add or reindex the original PDFs/EPUBs; import a `.hubpack` instead. |
| **Encounter** | Initiative order, current turn and round counter, HP with damage/heal and temp HP, AC, condition chips, “Add party” from saved characters, and roll initiative for the table. With an imported pack, search monsters and pull in their stat blocks. |
| **Create from books** | **Requires a pack.** A wizard that builds a playable starting sheet from an imported pack: race, subrace, class, subclass, background, feat, skills, starting equipment, ability scores, saves and class features. Spell selection and slot totals are completed on the character sheet. Options can be filtered by source book; parsed options cite their page. |
| **GM Toolkit** | Local generators for worlds, five-room dungeons, NPCs, encounters, shops and quick fixes via `!world`, `!dungeon`, `!npc`, `!encounter`, `!shop` and `!quick`. Results can search an imported pack. |
| **World Builder** | Region generator with geography, climate, government, three factions and political tension; settlement generator with population, prosperity, locations, tavern and shop hooks; five state-linked rumors; and a lore note-keeper saved on the device. |
| **Journal** | Autosaved campaign story plus a notes and clues scratchpad for NPCs, secrets and loose ends, with live word counts. |
| **Dungeon Builder** | Five-room dungeons with sight/sound/smell read-aloud text, a secret with a Perception/Investigation DC, an interactive object and trap mechanics where present. With an imported pack, wandering monsters are budgeted by party level from the imported bestiary. |
| **Campaign data** | Back up characters, journal, encounters and other campaign data to one JSON file, then restore it on the same or another device. Book packs and campaign backups are separate. |

### Screenshots

Sample data from the no-books build. No book text, private library, or real campaign data is shown.

**Characters** — sheets with derived math, click-to-roll abilities and skills, HP, spells and inventory.

[![TTRPG Gaming Hub character sheet](screenshots/characters.png)](screenshots/characters.png)

**Dice** — every die, modifiers, advantage/disadvantage, expressions and persistent roll history.

[![TTRPG Gaming Hub dice roller](screenshots/dice.png)](screenshots/dice.png)

**Encounter** — initiative order, rounds, HP, AC, conditions and party members.

[![TTRPG Gaming Hub encounter tracker](screenshots/encounter.png)](screenshots/encounter.png)

**Dungeon Builder** — five-room dungeons with read-aloud details, secrets, traps, objects and rewards.

[![TTRPG Gaming Hub Dungeon Builder](screenshots/dungeon.png)](screenshots/dungeon.png)

Everything runs on the device — no account, no cloud connection and no Node server on Android. The app requests no Android permissions at all, including no internet access.

### No-books quick reference

| Works immediately | Needs an imported `.hubpack` |
| --- | --- |
| Character sheets, dice, initiative and HP tracking, journal, world/dungeon generators, and campaign backup | Full-text library search, bestiary search, book citations, and Create from books |

### Book packs

No `.hubpack` is distributed in this public repository. Pack-dependent tools need a pack built from books you own using the private desktop app (not distributed here), or a pack supplied by someone who already has access. Copy the `.hubpack` to the phone and import it through **Library → Data & devices → Import book pack**. The pack contains extracted text and metadata, not the original PDF/EPUB files. Without a pack, character sheets, dice, initiative/HP tracking, the journal, local generators and campaign backup still work.

## Credits and licences

### App licence

The app is **free to download and use**, paid games included, and you can hand an unmodified copy to people you know with the licence text alongside it. Its code, interface and written content are all rights reserved: public distribution (app stores, file hosts, mirrors), passing on modified builds, or bundling the app into a product you sell need written permission. The SRD 5.1 material below stays under CC BY 4.0 and those rights are not limited by this notice.

The built-in baseline character options, rules tables and monster list include material from the System Reference Document 5.1. The licence requires this statement, and the app shows the same notice under **Library → Data & devices → Credits & licences**:

> This work includes material taken from the System Reference Document 5.1 (“SRD 5.1”) by Wizards of the Coast LLC and available at [dnd.wizards.com/resources/systems-reference-document](https://dnd.wizards.com/resources/systems-reference-document). The SRD 5.1 is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/legalcode) available at creativecommons.org/licenses/by/4.0/legalcode.

**Changes made:** that material is condensed and reformatted — options are restructured into the character creator’s tables, and monster stat blocks are simplified and derived from challenge rating rather than reproduced. Everything else in this app is original to this project, and no third-party book text is bundled.

The app is compatible with fifth edition rules, and no third-party product-identity names are used in its game content.

## Install

Enable **Install unknown apps** for your file manager, then open the downloaded APK. This build is signed with a local sideload key, not an upload key for Google Play, and Android may warn that the app is from an unknown source.

Requires Android 7.0 (API 24) or newer. It is built for Android 16 (API 36).
