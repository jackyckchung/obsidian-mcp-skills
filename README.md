# Obsidian MCP Skills

A small set of Claude skills that turn an Obsidian vault into an agent-managed knowledge base. They handle the boring parts of running a [PARA](https://fortelabs.com/blog/para/) vault — daily-note breakdown, free-note filing, calendar events, and tidying imported notes — so the only thing left is writing.

This repo is the companion to [a blog post on the setup](#) <!-- TODO: replace with blog URL -->. The skills assume an Obsidian vault, Claude with the [Obsidian MCP server](https://github.com/MarkusPfundstein/mcp-obsidian) wired up, and a `CLAUDE.md` in the same project that defines vault rules.

---

## What's in here

| File | Purpose |
|---|---|
| `CLAUDE.md` | Vault rules: PARA structure, tag taxonomy, note templates, MOC list, backlink rules. Skills read this on every run. |
| `process-daily-notes.skill` | Breaks a raw `YYYY-MM-DD.md` daily note into properly filed standalone notes, updates MOCs, and archives the daily note as a clean link index. |
| `process-free-notes.skill` | Files any non-daily note sitting in the vault root: classifies, routes to PARA, extracts data from PDF/image attachments, creates calendar reminders for renewals/deadlines. |
| `process-events-note.skill` | Drains `_events.md` (a free-form event inbox) into Google Calendar, with flexible date/time/reminder parsing. |
| `process-tidy-note.skill` | Cleans up an existing note in place — frontmatter, structure, versioning format for iterative content (recipes, workouts), and MOC backlinks. |

The skills lean heavily on `CLAUDE.md`. If you adopt a different folder structure or tag system, edit `CLAUDE.md` and the skills will follow.

---

## Prerequisites

You need three things in place before the skills can do anything useful.

### 1. Local REST API plugin in Obsidian

The MCP server talks to your vault through Obsidian's [Local REST API community plugin](https://github.com/coddingtonbear/obsidian-local-rest-api).

1. In Obsidian, open **Settings → Community plugins** and turn off Restricted mode if you haven't already.
2. **Browse**, search for **Local REST API**, install, then enable it.
3. Open the plugin's settings and copy the **API key**. You'll need it for the next step.
4. Note the port (default `27124` for HTTPS). Leave the plugin running whenever you want Claude to access the vault.

### 2. Configure the Obsidian MCP server

[`MarkusPfundstein/mcp-obsidian`](https://github.com/MarkusPfundstein/mcp-obsidian) is a Python MCP server that exposes the Local REST API to Claude. The repo's README has the canonical instructions; the short version is:

1. Install [`uv`](https://docs.astral.sh/uv/) if you don't have it (`brew install uv` on macOS).
2. Add the server to your Claude config (Claude Desktop, Claude Code, or wherever you'll use it) with the API key and host from step 1. The `mcp-obsidian` README shows the exact JSON snippet for each client.
3. Restart your Claude client and confirm the `obsidian` tools are listed.

If you get stuck, paste the error into Claude — it can read the `mcp-obsidian` README and walk you through the fix.

### 3. (Optional) Google Calendar

Two skills (`process-events-note`, `process-free-notes`) create calendar events. They degrade gracefully if Google Calendar isn't connected — instead of creating events, they leave a callout in the note listing the dates to add manually. Skip this if you don't want calendar integration.

---

## Installing the skills

The `.skill` files are zipped `SKILL.md` bundles ready for Claude Cowork.

1. Create a Cowork project for your vault (or reuse one).
2. Drop `CLAUDE.md` into the project so the skills have the vault rules to read.
3. Upload each `.skill` file to the project's skills.
4. Make sure the Obsidian MCP server is enabled for that project.

Once installed, invoke them by slash command in any conversation in that project:

- `/process-daily-notes`
- `/process-free-notes`
- `/process-events-note`
- `/process-tidy-note`

Or just say what you want — each skill's description tells Claude when to trigger.

---

## Customising for your vault

`CLAUDE.md` is the contract between you and the skills. Anything in it overrides the skills' defaults. Common edits:

- **Folder structure** — change the PARA tree if you don't use PARA, or rename folders to taste.
- **Tag taxonomy** — replace the example tags with the ones you actually use.
- **MOC list** — add your existing MOCs so the skills route notes into them instead of creating duplicates.
- **Templates** — adjust the standalone-note, daily-note, and MOC templates.

The skills don't hard-code folder names — they all read `CLAUDE.md` on each run, so edits take effect immediately.

---

## Notes on the source format

Each `.skill` file is a zip containing a single `SKILL.md`. To read or edit one, unzip it:

```bash
unzip process-free-notes.skill -d process-free-notes
```

Edit `process-free-notes/SKILL.md`, then re-zip:

```bash
cd process-free-notes && zip ../process-free-notes.skill SKILL.md
```

---

## Licence

MIT. Fork it, change it, share what you build.
