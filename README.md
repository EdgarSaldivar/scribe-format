# The `.scribe` format

An open file format for 5E-compatible homebrew: spells, items, feats, species, backgrounds, subclasses,
classes and creatures. It is JSON underneath, so a text editor can write one and a repo can diff it.

Dungeon Scriber, an app for tabletop groups, reads and writes these files. Anyone may write, read or convert them, and you don't need to ask.

- [`SPEC.md`](SPEC.md): the format, with every field.
- [`examples/`](examples/): one made-up entry of each kind. Copy one to start.
- [`schema/`](schema/): JSON Schemas for files, entries and repo indexes.

## Make a file

**In the app:** open an entry in My homebrew and choose **Share as a file**.

**By hand:** copy an example, change the `name`, the `description` and the `data`, and give each entry
a new `id` with a short random suffix (`homebrew.censer-of-ash-7f3a2c`). Keep that `id` for later
versions: it's how a phone knows a file replaces its older copy.

Then open the file in the app. The preview shows each entry, and names the field it refuses if
something is wrong.

## Share it

- Send the file: AirDrop, Mail, Messages, or anything else that shares a file.
- Show a QR code at the table. Small files fit, and it works with no signal.
- Link to it. Anyone can paste the link into the app.
- Put it in a public GitHub repo. Anyone can add the repo as a source, and their phone checks it for
  updates. A [`scribe-index.json`](SPEC.md#a-repos-index-scribe-indexjson) at the root makes this
  faster.

Dungeon Scriber's server never fetches any of these. A player's phone does, and what they import stays
on that phone until they add it to a campaign.

**Share your own work, or work whose licence lets you share it.** A file carries who made it and how
others may use it, so fill in `author` and `license`.

## Licence

This text, the schemas and the examples are under [CC BY 4.0](LICENSE). The format itself is free to
use: reading or writing `.scribe` files needs no licence from anyone. This repo only documents the
format, and doesn't host or list other people's homebrew.
