# The `.scribe` homebrew format

Status: format 1, 2026-11-03. Open: anyone may write, read or convert these files.

A `.scribe` file carries homebrew for Dungeon Scriber: one entry or a bundle of them, with who made
them, under what licence, where they live and which version they are. It is JSON underneath, so a
text editor can write one and a repo can diff it. Each entry is an authored definition in the rules
engine's own shape ([Entry shapes](#entry-shapes)), carried unchanged: what the file says is what the
engine checks. A [creature](#creatures) has its own shape, which the engine never reads.

The phone reads these files itself: opened from Files, AirDrop, Mail or another app, shared from
Safari's share menu, fetched once from a link the player pastes, read from a repo the player adds
as a source, or scanned as a QR code at the table. Dungeon Scriber's server never fetches them, and
the app lists no places to find them. What a player imports stays in My homebrew on their phone
until they add it to a campaign.

## The file

- Extension `.scribe`; media type `application/vnd.dungeonscriber.homebrew+json`; uniform type
  `io.saldivar.dungeonscriber.homebrew`, which conforms to `public.json`.
- UTF-8 JSON, at most 2 MB.
- Writers sort keys and indent for people; readers accept any JSON layout.

```json
{
  "format": "dungeon-scriber.homebrew",
  "formatVersion": 1,
  "name": "The Ashen Patron",
  "author": "Rowan Vale",
  "license": "CC-BY-4.0",
  "source": "https://github.com/rowanvale/ashen",
  "version": "4",
  "description": "A warlock patron for 5E-compatible games.",
  "entries": [
    {
      "definition": {
        "schemaVersion": 2,
        "provenance": "homebrew",
        "kind": "item",
        "id": "homebrew.censer-of-ash-7f3a2c",
        "revision": "r1762128000000",
        "name": "Censer of Ash",
        "description": "Its smoke never quite settles.",
        "effects": [{ "change": "resistance", "damageType": "fire" }],
        "data": {
          "weight": "2 lb.",
          "costCopper": null,
          "magic": { "rarity": "rare", "attunement": true }
        }
      },
      "version": "2"
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `format` | yes | Always `dungeon-scriber.homebrew`. |
| `formatVersion` | yes | `1`. A reader refuses a higher number and asks for a newer app. |
| `name` | no | The bundle's name, shown on the import preview (at most 200 characters). |
| `author` | no | Who made it, as they want to be credited (at most 200 characters). |
| `license` | no | Preferably an SPDX identifier (`CC-BY-4.0`, `CC-BY-SA-4.0`, `CC0-1.0`), or plain words (at most 100 characters). |
| `source` | no | Where the bundle lives, as a URL. Shown as text; never fetched on its own. |
| `version` | no | The bundle's version (at most 40 characters). |
| `description` | no | A few words about the bundle (at most 2,000 characters). |
| `entries` | yes | At least one entry. The 2 MB file limit is the only limit on how many. |

Each entry:

| Field | Required | Meaning |
| --- | --- | --- |
| `definition` | yes | An authored definition, version 1 or 2, at most 128 KB of JSON. |
| `version` | no | This entry's version, when it differs from the bundle's. |
| `author` | no | This entry's author, when it differs from the bundle's. |
| `license` | no | This entry's licence, when it differs from the bundle's. |

Readers ignore fields they don't know, so later minor additions don't break older apps. A change
that older readers must not misread raises `formatVersion`.

A file that is just one definition (the shape a campaign export writes for each revision) reads as a
bundle of one with no credit.

## Definitions

The `definition` object is checked by the same rules engine that runs on the server and the phone,
entry by entry, before anything is added. An entry the engine
refuses is shown with the field it refuses, such as `effects[1].damageType "flame" isn't a damage
type`, and can't be ticked; the others still come in.

- `provenance` is `"homebrew"`, and `id` starts with `homebrew.` or `homebrew:`.
- The `id` names the entry across versions: a file with the same `id` replaces the copy in My
  homebrew (the preview says "You have an older version · this replaces it"). Pick an ID once,
  with a short random suffix (`homebrew.censer-of-ash-7f3a2c`), and keep it.
- `revision` names this version of the definition. Each revision a campaign holds is immutable,
  and characters stay pinned to the one they took until their owner moves them.
- Share your own work, or work whose licence lets you share it. Material from the SRD 5.2.1 is
  CC-BY-4.0 and keeps its attribution (the editor's "Start from the SRD" adds it to the
  description).

## Entry shapes

Write version 2 (`"schemaVersion": 2`). Version 1 definitions, which an older campaign export may
hold, still read. [`schema/definition.schema.json`](schema/definition.schema.json) is generated from
the rules engine and is the full reference, with every allowed value. The
[examples](examples/) show one entry of each kind.

Every version 2 definition has these fields, all required:

| Field | Meaning |
| --- | --- |
| `schemaVersion` | `2`. |
| `provenance` | `"homebrew"`. |
| `kind` | `item`, `spell`, `feat`, `species`, `background`, `subclass` or `class`. |
| `id` | Starts with `homebrew.` or `homebrew:`, at most 160 characters of letters, digits, `.`, `:` and `-`. |
| `revision` | This version's name, in the same characters as an ID. |
| `name` | At most 200 characters. |
| `description` | The entry's text. |
| `effects` | Up to 40 changes the engine applies. May be empty, and anything left out stays text. |
| `data` | The fields of its kind, below. |

| `kind` | `data` |
| --- | --- |
| `item` | `weight` (text), `costCopper` (a number or null). Optional: `baseItemId`, `magic` (rarity, attunement, charges and more). |
| `spell` | `level` (0 to 9), `classes` (class IDs), `concentration`, `damage`, `attack`. |
| `feat` | `category` (`origin`, `general`, `fighting-style`, `epic-boon`), `minimumLevel`, `repeatable`. |
| `species` | `speed`, `darkvision`, `sizes` (`Small`, `Medium`, `Small or Medium`). |
| `background` | `abilityOptions` (three), `featId`, `featSpellList` (`cleric`, `druid`, `wizard` or null), `skills` (two), `toolId`, `equipment` (choice `a` holds items and copper, choice `b` holds copper). |
| `subclass` | `classId`, `features` (each with `id`, `name`, `level` 3 to 20, `description`). Optional: `casting`. |
| `class` | `hitDie`, `primaryAbilities`, `primaryMode`, `savingThrows`, `skillChoices`, `armorTraining`, `weaponProficiencies`, `levels` (20 rows), `casting` (or null). |

### Effects

Each effect has a `change` and that change's fields:

| `change` | Fields |
| --- | --- |
| `ability` | `ability` and either `amount` (optional `maximum`) or `score`. |
| `ac` | `amount`. |
| `acFormula` | `base`, `abilities`, `shield`. |
| `attack`, `damage` | `amount`, `scope`. |
| `extraDamage` | `dice`, `damageType`, `scope`. |
| `spellDc` | `amount`. |
| `save` | `ability` (or `all`), `amount`. |
| `check` | `skill` (or `all`), `amount`. |
| `hpMaximum` | `amount`, optional `perLevel`. |
| `speed` | `movement` and one of `amount`, `equalsWalk`, `minimum`, `multiply`, `ignoreArmor`. |
| `sense` | `sense`, `range`, optional `extends`. |
| `resistance`, `immunity`, `vulnerability` | `damageType`. |
| `conditionImmunity`, `condition` | `condition`. |
| `proficiency` | `kind` (`skill`, `save`, `weapon`, `armor`, `tool`, `language`), `value`. |
| `expertise` | `skill`. |
| `advantage`, `disadvantage` | `roll`, such as `save:dexterity` or `initiative`. |
| `rollDie` | `dice`, `rolls`. |
| `trait` | `name`, `text`: shown on the sheet, never computed. |
| `resource` | `id`, `maximum`, `recharge`, optional `regain`. |
| `grantSpell` | `spellId`, `uses`. |
| `heal`, `temporaryHp` | `dice` or `amount`. |

Any effect may also carry `id`, `when`, `qualifier`, `choose` with `count`, `trigger`, `duration` and
`target`. An `amount` is a number from -100 to 100, or a rule that scales it with level.

### Rules a schema can't state

A file can pass the schemas and still have an entry refused:

- **Choices:** `ability`, `resistance`, `immunity`, `vulnerability`, `conditionImmunity`,
  `proficiency`, `expertise` and `grantSpell` take either their main field or `choose`, not both. An
  effect with `choose` needs an `id`, and `count` needs `choose`. IDs within an entry are unique.
- **Spells:** a spell's effects apply when cast, so each needs a `trigger` or a `duration`.
- **Scope:** `scope: "item"` belongs to items.
- **Charges:** a spell cast with charges needs an item that has charges.
- **Items:** an item names one base item or a base rule, not both.
- **Classes:** `levels` covers 1 to 20 in order, and each row's `proficiency` is `ceil(level / 4) + 1`.
  A class with no `casting` has no slots, cantrips or prepared spells.
- **Subclasses:** feature IDs start with the subclass's `id` and a dot, and are unique. A casting table
  covers 1 to 20 and starts no earlier than level 3.

Some changes apply only in play, so they need a `trigger` or `duration` too. The preview names the
field it refuses, so the quickest check of a new file is to open it in the app.

## Creatures

A creature is an entry whose definition has `kind: "creature"`: a stat block, with its traits and
actions as text. The rules engine never reads it, so it has no effects and can't go on a character
sheet. In a campaign it becomes a page in the Codex, and only the table's DM, or its owner when it has
no DM, can add one there.

```json
{
  "schemaVersion": 2,
  "provenance": "homebrew",
  "kind": "creature",
  "id": "homebrew.ash-hound-1f2e3d",
  "revision": "r1762128000000",
  "name": "Ash Hound",
  "description": "Ember Bite. The hound's bite leaves a burn that smoulders for an hour.",
  "data": {
    "size": "Medium",
    "type": "beast",
    "ac": 13,
    "hp": 27,
    "speed": "40 ft.",
    "cr": "1",
    "abilities": { "str": 14, "dex": 15, "con": 13, "int": 4, "wis": 12, "cha": 6 }
  }
}
```

| Field | Required | Limits |
| --- | --- | --- |
| `id`, `revision`, `provenance` | yes | As for other definitions. |
| `name` | yes | 1 to 200 characters, not blank. |
| `description` | no | Traits and actions as text, at most 20,000 characters. A blank line starts a paragraph. |
| `data.size`, `data.type`, `data.speed`, `data.cr` | no | Text, at most 100 characters each. `cr` is text so it can say `1/4`. |
| `data.ac` | no | A whole number from 0 to 50. |
| `data.hp` | no | A whole number from 0 to 9,999. |
| `data.abilities` | no | `str`, `dex`, `con`, `int`, `wis` and `cha`, all six, each a whole number from 1 to 30. |

Characters are counted as Unicode code points. Any field in `data` may be null or left out. A phone
checks these limits when it reads the file: an entry over one is shown with the field it refuses, such
as `data.ac 99 isn't between 0 and 50`, and can't be ticked; the others still come in.

Creatures need no new `formatVersion`. Apps from before them show the entry as one they can't import
and take the file's other entries.

## Versions and updates

A version is text. When both versions are numbers separated by dots (`3`, `1.2`, `1.10.0`, with an
optional leading `v`), they compare part by part. Otherwise they are only told apart. When an
entry has no version, the phone compares what its definition hashes to.

Updates never apply themselves. The phone checks a player's sources and counts what changed; the
player applies each update into My homebrew, and adding it to a campaign is a separate step.

## A repo's index: `scribe-index.json`

A repo may put a `scribe-index.json` at its root (or at the root of the folder a source link names)
so a phone can list it and check it for updates in one request. Without one, the phone asks GitHub
for the repo's whole file list in one request, reads its `.scribe`, `.xml` and
[Foundry](#foundry-files) files one by one, and on later checks reads again only what changed. If
GitHub won't give that list, the phone walks the folders through the contents API instead, up to 40
files and 8 folders. GitHub limits both for phones without an account.

```json
{
  "format": "dungeon-scriber.homebrew-index",
  "formatVersion": 1,
  "name": "The Ashen Patron",
  "author": "Rowan Vale",
  "license": "CC-BY-4.0",
  "entries": [
    {
      "id": "homebrew.censer-of-ash-7f3a2c",
      "name": "Censer of Ash",
      "kind": "item",
      "summary": "Wondrous item · rare · attunement",
      "version": "2",
      "path": "items/censer-of-ash.scribe",
      "sha256": "9f2c…"
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `format` | yes | Always `dungeon-scriber.homebrew-index`. |
| `formatVersion` | yes | `1`. |
| `name`, `author`, `license`, `description` | no | As in a `.scribe` file, for the whole repo. |
| `entries` | yes | Up to 2,000 entries. |
| `entries[].id` | yes | The definition's `id`. |
| `entries[].name` | yes | Its name. |
| `entries[].kind` | no | `species`, `background`, `feat`, `item`, `spell`, `subclass`, `class` or `creature`. |
| `entries[].summary` | no | A short line for the list ("2nd-level evocation"). |
| `entries[].version` | no | The entry's version in that file. |
| `entries[].path` | yes | The file holding it, relative to the index: no leading `/`, no `..`, no scheme. |
| `entries[].sha256` | no | SHA-256 of that whole file, lowercase hex. The phone refuses a file that doesn't match. |

Several entries may share a `path` when one file holds a bundle. Keep the index in step with the
files: a mismatched hash stops the import of that file.

## QR codes at the table

A small file can travel as a QR code, phone to phone, with no signal. The payload is `DSHB1:`
followed by the file's compact JSON, deflated (raw DEFLATE, RFC 1951) and written in base64url
without padding. A payload over 1,600 characters is offered as a file instead (AirDrop works
offline too). A reader inflates at most 512 KB.

## Fight Club files

The app also reads a player's own Fight Club 5e compendium files (`.xml`), import only. Spells,
items, feats and species become version 2 definitions; simple modifiers (`ac +1`, `strength +2`,
`saving throws +1`, `stealth +2`, `speed +10`) become effects; healing potions heal when used.
Anything else stays in the entry's description, and the preview lists it as not automated. Monsters
become creatures: size, type, armor class, hit points, speed, challenge rating and ability scores go
in the stat block, and the rest stays in the text. Backgrounds and classes have no shape a Fight Club
file can fill, so they are listed and left out. An imported entry's `id` comes from its kind and name,
so a newer copy of the same file replaces it.

## Foundry files

The app also reads what a player gives it from Foundry VTT's 5E-compatible game system, import only: a
single exported entry (`fvtt-Item-*.json`, `fvtt-Actor-*.json`), an older pack (`.db`, one JSON document
per line), or a repo the player adds as a source when it keeps JSON source files or older packs. Spells,
items, feats and species become version 2 definitions, and whole-number active effects the rules track
become effects. Anything else stays in the entry's description, and the preview lists it as not
automated. Descriptions come out as plain text, with labels and dice kept and images and links dropped,
and nothing a file names is ever fetched. A spell that doesn't name its classes goes on every caster's
list, and the preview says so. Monsters become creatures, as Fight Club monsters do. Classes, subclasses
and backgrounds are listed and left out for now. A compiled pack (LevelDB) isn't read yet, and says so. A
bare `module.json` or `system.json` holds no entries, and its links are never followed. An imported
entry's `id` comes from its kind and name, so a newer copy of the same file replaces it. Its licence is
one the entry itself states, or none. A Foundry file holds up to 64 MB.

## What Dungeon Scriber doesn't do

- The app ships no sources, examples or "popular" repos, suggests none, and doesn't search GitHub.
  The examples in this repo are made up to show the format.
- Its server never fetches a link, a file or a repo.
- It never applies an update to a campaign on its own.
- It doesn't publish anything for anyone: a file someone shares is theirs to answer for, and the
  credit in the file travels with it.
