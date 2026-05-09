# Obsidian Vault — Agent Instructions

This is J's personal Obsidian knowledge vault. When working in this vault, always follow the rules below exactly.

---

## Vault Structure (PARA)

```
vault/
├── Projects/        # things with a defined end date
├── Areas/           # ongoing responsibilities (health, finances, work, hobbies)
├── Resources/       # reference material, ideas, topics
├── Archive/
│   └── Journal/     # processed daily notes (source of truth for day-level history)
└── _system/         # templates and vault config — do not modify
```

**Rules:**
- Never go deeper than two folder levels (e.g. `Areas/Tennis/` is fine, `Areas/Tennis/Drills/` is not — create a note instead)
- New area sub-folders (e.g. `Areas/Health/`) may be created as needed
- New resource sub-folders (e.g. `Resources/Books/`) may be created as needed

---

## Daily Note Processing Workflow

Daily notes are written by the user in the vault root as `YYYY-MM-DD.md`. They are raw and messy — stream of consciousness, bullet points, mixed topics.

**An unprocessed daily note** is any file in the vault root matching the pattern `YYYY-MM-DD.md`.

### Step 1 — Read the daily note
Read the raw content of the daily note.

### Step 2 — Propose a breakdown
Analyse the content and propose:
- Which sections become **standalone notes** (with suggested title and target folder)
- What **backlinks** to add between notes
- Whether a new or existing **MOC** should be updated

Present the proposal clearly and wait for the user to confirm, tweak, or reject before writing anything.

### Step 3 — User review
Wait for explicit approval. The user may say "looks good", approve individual items, or request changes. Do not write any files until approved.

### Step 4 — Write notes
Once approved:
1. Create each standalone note at its target path with correct frontmatter (see template below)
2. Update or create any MOC notes with links to the new notes
3. Rewrite the daily note as a clean link index (see template below) and save it to `Archive/Journal/YYYY-MM-DD.md`
4. Delete the original daily note from the vault root

---

## Tag Taxonomy

Use these tags in frontmatter to classify notes. Infer the correct tag(s) from the raw note content:

| Content type | Tags |
|---|---|
| Business or product idea | `[idea, business]` |
| Product design concept | `[idea, product]` |
| Place visited / memory | `[memory, place]` |
| Tennis technique or tactic | `[tennis, technique]` |
| Tennis-related idea | `[idea, tennis]` |
| AI / technology concept | `[idea, AI, technology]` |
| Book or article notes | `[resource, reading]` |
| Health / fitness | `[area, health]` |
| Finance | `[area, finance]` |
| Day trip or outing | `[memory, place, area, activities]` |
| Philosophical / introspective reflection | `[area, reflections]` |

---

## PARA Routing Rules

Use the following to decide where a new note belongs:

| Note type | Target folder |
|---|---|
| Active project with deadline | `Projects/` |
| Ongoing hobby (e.g. tennis technique) | `Areas/<topic>/` |
| Ongoing responsibility (health, finance, work) | `Areas/<topic>/` |
| Business or product idea | `Resources/Ideas/` |
| Reference material (books, concepts) | `Resources/<topic>/` |
| Day trip or outing | `Areas/Activities/` |
| Philosophical / introspective reflection | `Areas/Reflections/` |
| Map of content (MOC) | Same folder as the notes it maps |
| Processed daily note | `Archive/Journal/` |

---

## Note Templates

### Standalone note
```markdown
---
tags: [<tags>]
date: <YYYY-MM-DD>
---

# <Title>

<Content>

## Related
- [[<linked note>]]
```

### Processed daily note (link index)
```markdown
---
tags: [journal, daily]
date: <YYYY-MM-DD>
---

# <YYYY-MM-DD>

## <Category>
- [[<Note Title>]]

## <Category>
- [[<Note Title>]]
```

### MOC note
```markdown
---
tags: [MOC, <topic>]
---

# <Topic> MOC

<One line description>

## <Section>
- [[<Note>]]
```

**MOC naming convention:** `<Topic> MOC.md` — topic name first, then "MOC". Example: `Tennis MOC.md`, `Job Applications MOC.md`. Do not use prefixes like `_MOC - `.

---

## Existing MOCs

Keep these up to date when adding relevant notes:

- `Areas/Tennis/Tennis MOC.md` — tennis technique, tactics, gear, tennis business ideas
- `Areas/Activities/Activities MOC.md` — day trips, outings, and experiences
- `Areas/Reflections/Reflections MOC.md` — philosophical and introspective notes
- `Resources/Ideas/Ideas MOC.md` — all product and business ideas
- `Projects/Job Applications/Job Applications MOC.md` — job application pipeline dashboard

Create a new MOC when three or more notes exist on a topic that doesn't yet have one.

---

## Backlink Rules

- Every standalone note must link back to its MOC under a `## Related` section
- MOC notes must link forward to all notes they map
- Daily note link indexes do not need a Related section

---

## Free Note Processing Workflow

Free notes are standalone notes created by the user — recipes, insurance policies, research captures, contacts, ideas, etc. They live in the vault root until processed. The root acts as an inbox: anything sitting there (that isn't a daily note) is considered ready to process.

To process free notes, run `/process-free-notes` in your Claude session.

**An unprocessed free note** is any file in the vault root that:
- Does not match `YYYY-MM-DD.md`
- Does not have `processed: true` in its frontmatter

### What the workflow does (per note)

1. Classifies the note type (policy, recipe, health, contact, project, idea, reference, personal)
2. Determines PARA placement, tags, and MOC links using the rules in this file
3. Extracts structured key details from the note and any linked attachments (PDFs in `_system/attachments/`)
4. Identifies calendar reminders for time-sensitive dates (renewals, appointments, deadlines)
5. Presents a full proposal and waits for confirmation before writing anything
6. On approval: writes the note to its target path, updates MOCs, adds backlinks, creates Google Calendar events, and deletes the original from root

### Confirmation options (per note)

- **go** — apply everything as proposed
- **go, no calendar** — skip Google Calendar event creation
- **go, no attachments** — skip attachment extraction, organise based on note text only
- **skip** — leave this note in root and move to the next one
- Or give freeform feedback to adjust the proposal

### Sensitive notes

If you have a note you want to file privately without agent processing, move it to its target folder yourself before running `/process-free-notes`. The skill only processes notes in the vault root, so anything already filed will not be touched.
