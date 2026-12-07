# Dendro data model

Dendro has three kinds of things: **topics**, **reading points**, and **materials**. A reading point is one item in your reading queue. It belongs to a topic, and it records where in a source you should resume reading.

## The three kinds of things

| Thing | What it is | Where it's stored |
|---|---|---|
| **Topic** | A group of reading points, like a folder or a playlist. Has a name, icon, colour and settings. | One `.irdeck` file per topic |
| **Reading point** | One item to read: "this place in this source". Holds the schedule (when it's next due) and your notes about it. | Inside its topic's `.irdeck` file |
| **Material** | A whole source, such as a book, PDF or long note, that several reading points come from. Optional. | One JSON file per material |

A **source** is not a separate saved thing. It's the file or URL a reading point refers to: a note, PDF, EPUB, Canvas or web page.

## Where the files are

All reading data is under the vault folder `weave Incremental reading/` (the folder can be changed in settings; paths are built in `src/config/paths.ts`, `getV2Paths`):

```
weave Incremental reading/
  points/
    My topic.irdeck        ← topic settings + all its reading points (JSON)
    Another topic.irdeck
  materials/               ← one JSON record per imported material
  registry/                ← indexes for faster lookup (can be rebuilt)
  IR/                      ← copies of documents you imported and split
```

The plugin folder `.obsidian/plugins/dendro/` holds only your settings (`data.json`), caches, and the last reading position on each device. Dendro can rebuild the caches. (`getPluginPathsById` in `src/config/paths.ts`.)

## What a reading point contains

Each point in a `.irdeck` file is an `IRPoint` (`src/types/ir-point-storage-types.ts`):

| Part | Contents |
|---|---|
| `source` | Source type (markdown, pdf, epub), file path, title |
| `trace` | **Where in the source** to resume, plus whether that location still resolves (`verified`, `degraded`, `broken`) |
| `schedule` | Status, priority (0–10), next due date, current interval in days, reason it was finished |
| `relations` | Its topic, an optional parent point, linked notes and cards |
| `userData` | Title, your note, tags, starred |
| `stats` | Times shown, reading time, extracts and cards made |

The location in `trace` depends on the source type:

| Location type | Points to |
|---|---|
| `markdown-block` | A block in a note (`^block-id`) or a range of lines |
| `markdown-chunk` | A whole split file made by import |
| `pdf-selection` | A selection in a PDF (needs the PDF++ plugin) |
| `epub-chapter` | A chapter or position in an EPUB (needs Weave EPUB Reader) |
| `canvas-node` | A card on a Canvas |

Web links are stored as a resume link to the URL.

**Status** moves through these values: `new` → `queued` (scheduled, not yet due) → `scheduled` (due today or overdue) → `active` (open now). It can also be `suspended` (paused), `done` (finished) or `removed`.

## How reading points get created

**1. Add link (the "+" button).** You paste a link to something that already exists: a block, a note, a PDF selection, an EPUB location, a Canvas card or a URL. Dendro creates one reading point that refers to it. Nothing is copied. The point only stores the location. (`src/services/incremental-reading/reading-target/`)

**2. Import reading materials.** You pick a whole document. Dendro copies it into the `IR/` import folder and splits it into numbered Markdown files (`01_Intro.md`, `02_...`). It splits by heading, by blank lines or by a marker you choose. Each split file ends with a link back to the original, and each one becomes a reading point. The document as a whole gets a **material** record. (`src/services/incremental-reading/ReadingMaterialManager.ts`)

## Older data models still in the code

The code still carries three older versions of this data model:

- `blocks.json` (`IRBlock` in `src/types/ir-types.ts`)
- `chunks.json` + `sources.json`, with `weave_type` frontmatter in chunk files (`IRChunkFileData`, `IRSourceFileMeta`)
- a `topics.json` / `decks.json` list of topics (`IRDeck`)

New data is written only as points in `.irdeck` files. But much of the code still works with the older "chunk" and "block" shapes. Dendro builds those in memory from the points and converts them back when saving (`saveChunkData` in `src/services/incremental-reading/IRStorageService.ts`). So the code is larger and less direct than the model above.

Older names still appear in the code: **deck** means topic, and **chunk** or **block** means reading point.
