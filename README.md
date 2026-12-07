# YMCA Flyer Builder

Backup copy of the `ymca-flyer-builder` Claude skill documentation for YMCA of Greater Charlotte. The skill lets staff without Canva licenses ask Claude for a brand-compliant flyer as a PDF. Marketing owns the brand rules and skill updates. IT handles publication.

## Source of truth

This repo is a redundant, offline copy. The live work happens in the Flyer Builder project in Claude and in the working drive on OneDrive. Do not edit files here first. Make the change in the project, and the same change is pushed here in the same session.

## What is in this repo

The folder layout matches the paths in the Claude project, so files map one to one.

| Path | What it is |
| --- | --- |
| `claude/00_START_HERE_handoff.md` | Status, agreed workflow, marketing rules, open items, maintenance routines. Read this first. |
| `claude/photo-ledger.csv` | Tracks every photo in marketing's three source folders and whether it is in the skill. |
| `skill/SKILL.md` | The skill instructions Claude follows when building a flyer. |
| `skill/brand-rules.md` | Typography, color, logo, photo and voice rules from the style guide. |
| `skill/looks.json` | The three looks (colors, type sizes, copy limits, contrast checks). |
| `skill/photo-catalog.md` | Description and shoot year for each approved photo in the skill. |

## What is not in this repo

The full skill package (renderer and checker scripts, HTML template, fonts, logos and the 47 approved photos) lives on the working drive and in the installed skill zip. Photos and licensed fonts are intentionally not stored here.

## Keeping this repo current

Whenever the skill, a rule, a look, the photo catalog, the ledger or the handoff doc changes, push the updated files here in the same session as the project update. Use one commit per change with a short message that includes the skill version, for example `v3: removed individual names from skill text`.

## Sharing

Before sharing with a partner organization, confirm with marketing that the content is fine to release. Do not add member, donor or employee details, photos of people, or font files to this repo.
