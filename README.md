# Campaign Hub Android downloads

## About

Campaign Hub is a local-first D&D 5e campaign console for Android. It brings character sheets, a dice roller, an initiative tracker, a journal, encounter tools and local generators together in one offline app. No account or cloud connection is required.

This repository is the public distribution point for the **no-books** build only. It intentionally contains no source code, rulebook PDFs/EPUBs, extracted book text, full-library APK, or `.hubpack`. The full bundled-library APK remains private.

## Download

- [CampaignHub-NoBooks.apk](https://github.com/lniffen79/campaign-hub-downloads/releases/latest/download/CampaignHub-NoBooks.apk)
- [SHA-256 checksum](https://github.com/lniffen79/campaign-hub-downloads/releases/latest/download/SHA256SUMS)
- [Latest release page](https://github.com/lniffen79/campaign-hub-downloads/releases/latest)

**SHA-256:** `63015453a897e88fc7440b5d2d09b01a5e5767e34aa8fba05916f8c2cb6582c1`

The APK does not include a book pack. Pack-dependent features are optional; see [Book packs](#book-packs).

## Features

| Feature | What it does |
| --- | --- |
| **Characters** | Multiple 5e character sheets with derived modifiers, saves, 18 skills with proficiency/expertise, passive Perception, spell save DC and attack, HP with temp HP, hit dice, spell slots, spells, inventory weight and encumbrance, currency and notes. Click an ability or skill to roll it; export or import sheets as JSON. |
| **Dice** | d4–d100, dice count and modifiers, advantage/disadvantage, expressions like `2d6+3` and `4d6kh3`, critical/fumble highlighting, and a persistent roll history. |
| **Library** | **Requires a pack.** Full-text search across an imported book pack with book and page/section citations, highlighted snippets, and a page reader. Android cannot add or reindex the original PDFs/EPUBs; import a `.hubpack` instead. |
| **Encounter** | Initiative order, current turn and round counter, HP with damage/heal and temp HP, AC, condition chips, “Add party” from saved characters, and roll initiative for the table. With an imported pack, search monsters and pull in their stat blocks. |
| **Create from books** | **Requires a pack.** A wizard that builds a playable starting sheet from an imported pack: race, subrace, class, subclass, background, feat, skills, starting equipment, ability scores, saves and class features. Spell selection and slot totals are completed on the character sheet. Options can be filtered by source book; parsed options cite their page. |
| **DM Toolkit** | Local generators for worlds, five-room dungeons, NPCs, encounters, shops and quick fixes via `!world`, `!dungeon`, `!npc`, `!encounter`, `!shop` and `!quick`. Results can search an imported pack. |
| **World Builder** | Region generator with geography, climate, government, three factions and political tension; settlement generator with population, prosperity, locations, tavern and shop hooks; five state-linked rumors; and a lore note-keeper saved on the device. |
| **Journal** | Autosaved campaign story plus a notes and clues scratchpad for NPCs, secrets and loose ends, with live word counts. |
| **Dungeon Builder** | Five-room dungeons with sight/sound/smell read-aloud text, a secret with a Perception/Investigation DC, an interactive object and trap mechanics where present. With an imported pack, wandering monsters are budgeted by party level from the imported bestiary. |
| **Campaign data** | Back up characters, journal, encounters and other campaign data to one JSON file, then restore it on the same or another device. Book packs and campaign backups are separate. |

### Screenshots

Sample data from the no-books build. No book text, private library, or real campaign data is shown.

**Characters** — sheets with derived 5e math, click-to-roll abilities and skills, HP, spells and inventory.

[![Campaign Hub character sheet](screenshots/characters.png)](screenshots/characters.png)

**Dice** — every die, modifiers, advantage/disadvantage, expressions and persistent roll history.

[![Campaign Hub dice roller](screenshots/dice.png)](screenshots/dice.png)

**Encounter** — initiative order, rounds, HP, AC, conditions and party members.

[![Campaign Hub encounter tracker](screenshots/encounter.png)](screenshots/encounter.png)

**Dungeon Builder** — five-room dungeons with read-aloud details, secrets, traps, objects and rewards.

[![Campaign Hub Dungeon Builder](screenshots/dungeon.png)](screenshots/dungeon.png)

Everything runs on the device — no account, no cloud connection and no Node server on Android.

### No-books quick reference

| Works immediately | Needs an imported `.hubpack` |
| --- | --- |
| Character sheets, dice, initiative and HP tracking, journal, world/dungeon generators, and campaign backup | Full-text library search, bestiary search, book citations, and Create from books |

### Book packs

No `.hubpack` is distributed in this public repository. Pack-dependent tools need a pack built from books you own using the private desktop app (not distributed here), or a pack supplied by someone who already has access. Copy the `.hubpack` to the phone and import it through **Library → Data & devices → Import book pack**. The pack contains extracted text and metadata, not the original PDF/EPUB files. Without a pack, character sheets, dice, initiative/HP tracking, the journal, local generators and campaign backup still work.

## Install

Enable **Install unknown apps** for your file manager, then open the downloaded APK. It is debug-signed for sideloading, not a Play Store release. Android may warn that the app is from an unknown source.
