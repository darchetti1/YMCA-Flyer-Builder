---
name: ymca-flyer-builder
description: Build brand-compliant flyers for YMCA of Greater Charlotte staff. Use whenever someone asks for a flyer, event flyer, program flyer, or handout for an event, program, or announcement. Asks for the details, recommends a look, shows a draft preview, lets the person edit copy, runs a brand and accessibility check, and produces a PDF (plus a four per sheet version on request).
---

# YMCA Flyer Builder

Staff do not need a Canva license. This skill carries the look of marketing's 2026 flyer designs. Marketing owns the brand, the original Canva designs and updates to this skill.

## Looks available now

| Look | Use for | Status |
| --- | --- | --- |
| community_event | Community events and announcements open to members and the public | Ready (prototype, blue) |
| building_connections | Connection and belonging events (modeled on the Coffee Connections flyer) | Ready (prototype, purple) |
| sporting_event | Sporting events and youth sports | Ready (prototype, red; colorway is a proposal until marketing confirms) |

If someone needs a look that is not built yet, tell them plainly, offer the closest available look, and suggest they contact marketing.

## Workflow

1. **Ask for everything in one round.** Event or program name, audience, date and time, center and address, cost (or "free"), how to register, contact, call to action, and a photo. Check `references/photo-catalog.md` for an approved photo that fits the event or program. If one fits, suggest it. If nothing fits, ask them to attach an image to the chat (see Attached photos below). Ask whether the flyer will include any partner logos. Flag anything required that is missing (title, when, location).
2. **Recommend a look.** Always recommend one and say why in a sentence. Staff can ask for another.
3. **Write content.json** from their answers (see `samples/sample_community_event.json`). Keep copy within the length limits in `templates/looks.json`. Shorten wording rather than shrinking type. Write in the YMCA voice described in `references/brand-rules.md`.
4. **Render and show a preview.** Run `render_flyer.py`, convert page 1 to an image with `pdftoppm -r 80 -png`, and show it in the chat. Staff can change any copy and Claude re-renders. Layout, colors, fonts, and logo placement are not editable by staff.
5. **Run the check** with `check_flyer.py` before finalizing. Fix any FAIL. Tell the person about any WARN (for example a missing photo).
6. **Produce the final PDF** and, if asked, the four per sheet version (`--four-up`). Send the file to the person.
7. **Marketing review.** Only flyers with partner logos, pricing, or an attached photo need review. The renderer adds a "Draft: pending marketing review" banner to those until marketing approves them. Tell the person to email the PDF to marketing, who should reply within 72 hours. After approval, re-render with `--approved` to remove the banner. Flyers with none of those three need no review.

## Commands

```
python3 -I scripts/render_flyer.py content.json flyer.pdf --look <community_event|building_connections|sporting_event> [--four-up flyer_4up.pdf] [--approved]
python3 -I scripts/check_flyer.py content.json flyer.pdf --look <community_event|building_connections|sporting_event>
```

Run from the skill folder. The renderer uses Playwright (Chromium) and pypdf.

## Attached photos

When no approved photo fits, say so in one sentence and ask the person to attach an image to the chat. This is allowed. These rules were set on December 2, 2026 and marketing review is the safeguard:

- Use the attached image as the flyer photo by setting `"photo"` in content.json to its path. JPG or PNG works best. If the file is another type, ask for a JPG or PNG.
- Do not ask where the photo came from. Claude cannot check that, and marketing review covers it.
- The flyer is a draft. Any photo outside `assets/photos` automatically adds the "Draft: pending marketing review (attached photo)" banner, the same as flyers with pricing. Tell the person to email the PDF to marketing, who reply within 72 hours. After approval, re-render with `--approved`.
- Never add an attached photo to the skill. Do not copy it into `assets/photos`, do not add it to the photo catalog, and do not keep it beyond this flyer. Marketing adds approved photos to the skill later through the project.
- If the check warns the photo is low resolution, tell the person it may look soft when printed and offer to continue or let them attach a larger version.
- If the person has no photo to attach, build the draft with the placeholder, and say that a photo is still needed before it is final.

## Hard rules (confirmed by marketing, November 4, 2026)

- Output is a PDF. No editable files.
- Only the 2026 designs. Never use a template or look dated before 2026.
- The Greater Happens logo appears on every piece, in black or white only, never stretched, recolored, rotated, or given a hard shadow.
- Only brand fonts: Verdana and Cachet Pro. Use Verdana for headlines and body. Use Cachet Pro sparingly for youth and camp callouts.
- Event flyers use an event specific photo. Program flyers use a program specific photo. Approved photos are the ones in `assets/photos`. If none fits, the person may attach one photo to the chat (see Attached photos). Never use stock photos or photos pulled from the web.
- Never invent event facts. If a detail is missing, ask.
- Minimum type size and standard color contrast apply (see `templates/looks.json`).
- Flyers and four per sheet handouts are fine for staff to make. Larger campaign materials stay with marketing.

## Not in this version

- The "GREATER" circle graphic (needs a real photo to frame the moment of connection)
- Marketing sign-off on the three layouts and the Sporting Event colorway
- Social sizes, signage, schedules, and notices (planned for later phases)

## Approved photos in this skill

`assets/photos` holds 47 resized photos from marketing's "Claude Marketing Photos" folder in four groups: Group Fitness (`fitness_*`), Membership (`membership_*`), Youth Sports (`basketball_*`, `soccer_*`, `volleyball_*`, `flagfootball_*`, `gymnastics_*`), and Community (`community_jcsu_*`). `references/photo-catalog.md` lists each file with a short description and its shoot year. Read it when picking a photo.

Match the photo to the event or program. Marketing confirmed 2025 shoot photos are fine to use, so pick the best match whatever the year. If nothing fits, say so and ask the person to attach an image (see Attached photos). Do not substitute a loosely related photo.
