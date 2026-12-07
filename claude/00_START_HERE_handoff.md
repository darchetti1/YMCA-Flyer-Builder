# Flyer Builder: handoff and status (as of December 7, 2026)

Read this first in any new chat. It says what the project is, what is done, what is open, and how to keep working.

## Goal
Let YMCA of Greater Charlotte staff without Canva licenses ask Claude for a brand-compliant flyer. The look of marketing's 2026 Canva designs is built into a Claude skill called `ymca-flyer-builder`. No new Canva templates are needed.

## Agreed workflow (confirmed by marketing, Nov 4, 2026)
1. Staff open Claude and ask for a flyer.
2. Claude asks for every detail in one round (name, audience, date and time, location, cost, how to register, contact, call to action, photo, any partner logos).
3. Claude recommends a look and shows a preview in chat.
4. Staff can change copy only. Layout, color, fonts and logo are fixed.
5. Claude runs the brand and accessibility check.
6. Final output is a PDF, plus a 4-up (four per sheet) on request.

## Rules from marketing (do not break)
- 2026 designs only. Nothing before 2026. Photos from the 2025 shoots are fine (marketing confirmed Dec 2, 2026).
- Greater Happens logo on every piece, black or white only.
- Only brand fonts: Verdana (Verdana Pro files) and Cachet Pro, sparingly.
- Event flyers use event specific photos, program flyers use program specific photos. Approved photos are the ones in the skill (from Canva Brand, Images and marketing's "Claude Marketing Photos" folder). No stock photos.
- **One-off photos (added Dec 2, 2026, version 2):** if no approved photo fits, the skill asks staff to attach an image to the chat. It does not ask where the photo came from, because Claude cannot validate that. The flyer is marked "Draft: pending marketing review (attached photo)" until marketing approves it, the same as flyers with pricing. The attached photo is never added to the skill, the catalog or the ledger.
- Flyers and 4-ups are fine for staff to make. Larger campaign pieces stay with marketing.
- Marketing review only if the flyer has partner logos, pricing, or an attached photo. Reviewer: the marketing department. They respond within 72 hours. Staff send the PDF by email. Until approved, those flyers carry a "Draft: pending marketing review" banner.
- Marketing owns skill and brand updates. Marketing tests new versions. IT installs them. Pilot group: Regional Engagement Directors.
- Keep individual names out of the skill, the guide and this doc. Refer to departments only (Marketing, IT).
- **How skill updates happen:** all updates are made through this project, tested by marketing, and then sent to IT for publication through an IT ticket.
- Default minimum type size and standard color contrast apply (currently 10 pt, 4.5:1 body, 3.0:1 large).

## What is built
Skill folder `ymca-flyer-builder` (also stored as a zip, about 25 MB, currently **version 3**, built Dec 2, 2026, not yet installed by IT). Three looks on one shared layout (photo on top, colored band with headline and date, details on white, circle logo badge bottom right):
- `community_event` (blue)
- `building_connections` (purple, modeled on the MEME391 Coffee Connections flyer)
- `sporting_event` (red, colorway is my proposal and still needs marketing confirmation)

Contents: `SKILL.md`, `references/brand-rules.md`, `references/photo-catalog.md`, `templates/banded.html`, `templates/looks.json`, `scripts/render_flyer.py`, `scripts/check_flyer.py`, `scripts/flyerlib.py`, fonts, black and white logos, 47 resized approved photos, and sample content files and PDFs. The project holds copies of `skill/SKILL.md`, `skill/looks.json`, `skill/brand-rules.md` and `skill/photo-catalog.md`, plus `claude/photo-ledger.csv`. Keep them in step with the working drive and the GitHub backup repo (see "GitHub backup repo" below).

Version 3 (Dec 2, 2026) only removed individual names from the skill text, scripts messages, guide and this doc. Reviewers are now just "marketing". No layout or logic change. Version 2 change (Dec 2, 2026): attached photo support. `flyerlib.py` has `photo_is_attached()` (any photo outside `assets/photos`) and `join_reasons()`, `review_reasons()` now adds "attached photo", `render_flyer.py` and `check_flyer.py` use them, and `check_flyer.py` warns when a photo is under 150 dpi at print size and fails when the photo file cannot be read. `SKILL.md` has a new "Attached photos" section and its photo count is corrected to 47. `brand-rules.md` mentions attached photos in Photography and Marketing review. Tested: the three samples render identical to before and pass the check, and one-off photo cases behaved as expected (attached only, attached plus pricing plus partner logo, low resolution, unreadable file, approved photo, missing path, and `--approved` removing the banner).

Photos (added Dec 2, 2026 from marketing's folder, resized to 2400 px JPEG q85, neutral file names): Group Fitness 9 (`fitness_*`), Membership 7 (`membership_*`), Youth Sports 29 (`basketball_*` 4, `soccer_*` 9, `volleyball_*` 3, `flagfootball_*` 4, `gymnastics_*` 9), Community 2 (`community_jcsu_*`). `references/photo-catalog.md` has a one line description and the shoot year for each. The photo ledger (below) tracks all 126 photos in marketing's three folders. 83 are not in the skill (one is an exact duplicate), kept out to keep the skill small.

Commands (run from the skill folder; needs Playwright with Chromium, pypdf, Pillow, poppler):
```
python3 -I scripts/render_flyer.py content.json flyer.pdf --look <look> [--four-up flyer_4up.pdf] [--approved]
python3 -I scripts/check_flyer.py content.json flyer.pdf --look <look>
```
Preview: `pdftoppm -r 80 -png -singlefile flyer.pdf preview`.

## Where things are
- Working drive on the IT owner's computer (OneDrive): `Designer Source 2026 - Claude Marketing Photos / Claude Skill working drive (do not edit or delete)`. It holds the unpacked skill, the current zip, sample flyers, a Documents folder (workflow proposal PDF, "What Goes Where" PDF, font zips, original logos), a copy of this handoff doc, the Word guide (see below), and two folders added Dec 2:
  - The Word guide "Maintaining the Flyer Builder Skill.docx" sits at the top of the working drive so it is easy to find (for marketing, covers how the skill works, how to update it, photos, IT ticket, backups).
  - `Maintenance`: `photo-ledger.csv`, `VERSION`, `CHANGELOG.md`, and `package-skill.sh`.
  - `Skill Backups`: the two most recent older zips, named `ymca-flyer-builder_v<number>_<date>.zip`. Holds versions 1 and 2 now.
  Sibling folders hold the full-size photos: Group Fitness, Membership, Youth Sports (subfolders Basketball, Flag Football, Gymnastics, Soccer, Volleyball). The same folder is on SharePoint at Designer Source 2026 / Shared Documents / Claude Marketing Photos.
- GitHub backup repo: https://github.com/darchetti1/YMCA-Flyer-Builder (see next section).
- Claude Docs: "Claude and Canva: What Goes Where" and "Claude Flyer Workflow: Proposal and Questions for Marketing" (the second has marketing's answers).
- Outlook: drafts to marketing were created on Nov 4 (open items, and a review request with the three sample flyers). Check whether they were sent. Attachments must be added by hand because the draft tool cannot attach files.

## GitHub backup repo (added Dec 7, 2026)
Repo: https://github.com/darchetti1/YMCA-Flyer-Builder, branch `main`. It is a redundant offline copy that can be shared with partner organizations. The project and the working drive stay the source of truth. Nothing is ever edited in the repo first, and nothing is removed from the project because of the repo.

Layout mirrors the project paths exactly, so every project doc maps to the same path in the repo:
- `README.md` (repo overview, written for outsiders, not a project doc)
- `claude/00_START_HERE_handoff.md`
- `claude/photo-ledger.csv`
- `skill/SKILL.md`, `skill/brand-rules.md`, `skill/looks.json`, `skill/photo-catalog.md`

**Rule for every chat that changes the skill, a rule, a look, a photo, the ledger, or an open item:** after updating the project docs and the working drive, push the same updated files to the repo in the same turn, before finishing the reply. Steps:
1. Attach the repo to the session (`add_repo` for `darchetti1/YMCA-Flyer-Builder` with push access), clone it with `git clone --depth 1`, copy the changed files over the matching paths, and commit and push to `main` with a short message that includes the skill version, for example `v4: added swim photos`. The GitHub connector tools can read the repo but may be refused for writes (403), so use the git clone path if that happens.
2. Push only the files that changed. Do not delete files from the repo unless a project doc was deleted.
3. If the push cannot be done (no access, proxy error), do not skip silently. Say so in the reply and add an open item listing which repo files are out of date.
4. In the reply, tell the person in one line that the project, the working drive and the repo were updated.

Keep out of the repo: photos of people, font files, original logos, member, donor or employee details, and individual names. The repo is currently **public**, so treat everything in it as readable by anyone. The full skill package (scripts, template, fonts, logos, photos) is not in the repo, only the six project docs and the README.

## Open items
1. Marketing sign-off on the three layouts and the red Sporting Event colorway.
2. Confirm the 10 pt minimum type size.
3. Marketing to confirm we may include Verdana Pro and Cachet Pro font files inside the skill.
4. Style guide prints the first teal as #20DDBE but its RGB (32,189,190) gives #20BDBE. The skill uses #20BDBE. Marketing was asked to correct the guide.
5. Add the "GREATER" circle graphic (Canva Brand, Circle Line Graphic). Needs a decision on how it frames the photo.
6. **BLOCKER, found Dec 2 in a live test: the installed skill is incomplete.** A new chat loaded `anthropic-skills:ymca-flyer-builder` and it contained only `SKILL.md`. The renderer, templates, brand rules, fonts, logos and photos were missing, so no flyer could be built. Cause: the skill was installed from the instructions text alone (the "save skill" card saves only SKILL.md). Fix: marketing tests, then submits an IT ticket to install `ymca-flyer-builder.zip` (now **version 3**) from the working drive as a full skill package, replacing the existing one (Settings, Capabilities, Skills, upload a zip, or install it the same way as the PowerPoint skill). The zip is about 25 MB, so check upload limits. After installing, open a new chat and run a test flyer to confirm the scripts and photos are there, including one flyer with an attached photo. If the size is a problem, trim photos or fonts first. Use the IT ticket template in the Maintenance guide.
7. Photos. DONE for Group Fitness, Membership, Youth Sports (Dec 2). Still open from Canva Brand, Images: Lifeguards, Dance, Day Camp, Camp Thunderbird, Camp Harrison, Afterschool, if marketing wants them. Swim was the gap found in a test (no swim photos in the skill), which is why one-off attached photos were added. Look at the Youth Sports Combo and Dance templates for a Sporting Event reference.
8. Later phases: social sizes, signage, schedules, notices.
9. IT must share the "Proposal" doc with marketing with edit rights if marketing should edit it.
10. DONE Dec 2. Marketing said 2025 shoot photos are fine. 12 of the photos are 2025 shoots (marked in the catalog).
11. DONE Dec 2. Marketing approved the Membership photo with the donor recognition wall visible (`membership_desk_6`). Before adding more Membership photos, still glance for donor boards or name lists in the background.
12. Photo file names from marketing include family and photographer names. The skill uses neutral names. Keep it that way for any new photos, and never write original file names into the ledger, catalog or this doc.
13. Ask marketing if some photos need release or usage limits (for example minors, partner jerseys). The skill assumes every photo in the folder is approved for flyers. Attached one-off photos are covered by marketing review instead.
14. Duplicate photos inside the skill, found by the Dec 2 ledger: `soccer_4` and `soccer_9` are the same source photo, and `gymnastics_2` and `gymnastics_7` are the same source photo. Remove one of each at the next skill update (the Dec 2 delete permission was only granted for packaging, so ask again), then fix the catalog, the photo count in `SKILL.md` and the ledger notes. Also P123 in the ledger is an exact duplicate of P122 in marketing's folder (ask marketing to tidy if they like).
15. Youth Spring Soccer 2027 test flyer (Dec 2): draft built in the Sporting Event look with a team photo and the review banner for pricing. Open questions for the requester: is Dowd the right site for grades 1 to 5 (one listing says Dowd is 16 and up), the $75 price starts after Jan 30 but the deadline is Feb 1, and season dates and practice times are missing.
16. Test finding: the test chat asked a long list of questions, and then the person gave only five answers. The skill should keep asking one round, then build a draft with what it has and list what is missing, instead of stopping. Consider adding that to `SKILL.md`.
17. DONE Dec 2 (version 2). `SKILL.md` photo count corrected from 46 to 47.
18. Marketing handoff. IT wants marketing to maintain the skill. The Maintenance guide is written. Still to do: walk marketing through it, confirm marketing or IT will own the zip upload and ticket step, and confirm marketing can sync the working drive folder and connect it in the Claude desktop app. Skill and project instructions say marketing owns updates.
19. Photo ledger caveats: it was built from the folder as of Dec 2, 2026 using a picture fingerprint, not file names. A re-saved or edited photo will show as new. The 2 Canva only community photos (C001, C002) have no source file.
20. DONE Dec 2. IT replaced the project instructions with the updated text (attached photo rule, review rule, IT ticket path, packaging script, project copies kept in step). Instructions now say marketing owns updates, and individual names were removed from the skill, guide and this doc (Dec 2, version 3).
21. Ask marketing to confirm the attached photo rule (IT set it Dec 2). Marketing should know every attached photo will show up in review, and that the skill does not check the photo's source or release.
22. GitHub backup repo (Dec 7). DONE: the six project docs and a README were pushed. TODO for IT: add the repo sync sentence to the project instructions (text is in the Dec 7 chat and in the section above). Decide whether the repo should stay public or move to a private repo under a YMCA GitHub organization (it is under a personal account now), and ask marketing to confirm the content is fine to share with partner organizations. Decide whether to add the scripts and `banded.html` (no photos or fonts) so partners can see how the renderer works. The working drive copy of this doc was not updated on Dec 7 because no device folder was connected. Copy this version over by hand or in the next chat that has the folder connected.

## Maintenance routines (how to keep working, also for marketing staff)
The full human version is the Word guide at the top of the working drive. These are the steps for Claude.

**"Review new photos and update the skill"**
1. Make sure the marketing photo folder and the working drive are reachable. If no folder is connected, ask the person to use Add folder in the Claude desktop app and pick the synced `Claude Marketing Photos` folder (the OneDrive path varies, for the IT owner it is under `~/Library/CloudStorage/OneDrive-YMCAofGreaterCharlotte`). Request access once, for the minimal folder.
2. Read `Maintenance/photo-ledger.csv` from the working drive (copy in the project at `claude/photo-ledger.csv`).
3. Fingerprint every photo in Group Fitness, Membership and Youth Sports and its subfolders: SHA-256 of the file (first 16 characters are the ledger key) plus size and pixels. Many files are cloud only. Reading them in the device shell fails until they are downloaded, so stage them with `device_stage_files` (500 MB and 50 files per call, tell the person about big downloads) and hash in the workspace. Files already on the Mac can be hashed in place.
4. Any fingerprint not in the ledger is new. Flag exact duplicates. Also compare a small picture hash (dHash) against existing photos to catch re-saved copies.
5. Show a contact sheet of the new photos and ask the person to approve each one. Before adding, check for donor boards or name lists in the background and remind them about the open release question (item 13).
6. For approved photos: resize to about 2400 px wide JPEG quality 85, give a neutral name that does not already exist (list `assets/photos/` first), add it to `assets/photos/`, add a line to `references/photo-catalog.md` with a one line description and shoot year, and add a row to the ledger (next free ID, status "Added to skill", skill file name). Add "Not added" rows for new photos the person did not approve so they do not show as new again.
7. Update `SKILL.md` photo counts. Re-render the three samples and run `check_flyer.py` on each.
8. Update the project copies, the working drive copy and the GitHub backup repo, then package (below).

One-off photos attached to a flyer chat are not part of this routine. They never enter the skill or the ledger.

**Package a new version** (after any change to the skill folder)
1. Run `bash Maintenance/package-skill.sh "short note"` from the working drive (or have Claude run it in the device shell). It builds the zip, checks it has the renderer, templates, brand rules, catalog and photos, moves the old zip into `Skill Backups`, keeps only the two newest backups, bumps `VERSION` and adds to `CHANGELOG.md`. The device shell blocks deletes by default and the zip step needs to replace a file, so ask for delete permission first (`device_request_delete_permission`). On Dec 2 a failed run left an empty `.new.zip` and a partial temp file, which were cleaned up after permission was granted.
2. Test the working copy: render the three samples, run the check, build one real looking flyer, and confirm the pricing banner appears. If photos or the attached photo logic changed, test a flyer with an attached photo.
3. **After marketing has updated and tested the skill themselves, they submit a ticket to IT to install it.** Use the template in the Maintenance guide: replace the existing skill (do not add a second one), attach the new zip, give the version number and a one line change summary, ask IT to confirm the whole package installs and not only `SKILL.md`.
4. After IT confirms, test in a brand new chat. Then update this doc.

**Backups and rollback.** Each new version moves the previous zip to `Skill Backups`. Only the two newest backups are kept, so three versions exist at most (current plus two). To roll back, submit an IT ticket with the backup zip attached and log it in `CHANGELOG.md`. The GitHub repo keeps the history of the six docs, but it does not hold the skill zip.

## How to do common tasks
- **Add a photo from the marketing folder:** see "Review new photos" above. Keep names neutral and update the ledger.
- **Add a photo from Canva:** Canva, Brand, Images, open the folder, click the photo, the three dots, Download. Get IT's OK before each download. Add a ledger row with source "Canva Brand, Images".
- **Add a look:** add an entry to `templates/looks.json` (colors, sizes, required fields, max_chars, contrast pairs) using `banded.html`, then add it to the table in `SKILL.md` and render and check a sample.
- **Update after marketing feedback:** edit `looks.json` or `banded.html`, re-render all three samples, run the check, package a new version (zip and backup), update the working drive, the project copies and the GitHub repo.
- **Write back to the working drive:** put files under `/mnt/user-data/outputs/`, then use `device_commit_files`. To replace an existing file (like the zip or SKILL.md), stage it first with `device_stage_files` and pass its mtime as `expectedMtimeMs`. Small edits can be done with `device_bash` directly in the mounted folder.

## Tool notes and lessons
- The Canva connector cannot see Brand, Images and cannot read brand templates by ID. Use Claude in Chrome on the IT owner's signed-in Canva (canva.com is now allowed in the org policy). Brand templates page: https://www.canva.com/brand/kAFSI03mS-c/brand-templates.
- Chrome downloads land in the IT owner's Downloads folder, not the workspace. Ask for access to that folder, copy the file in, then shrink it. Only touch the file you downloaded.
- Sandbox network cannot download from Canva directly.
- The Microsoft 365 connector can search the marketing SharePoint folders, but the OneDrive sync is faster for images.
- The device shell is a Linux VM. It can read files already downloaded to the Mac but fails with "Resource deadlock avoided" on cloud only OneDrive files. Staging downloads them. It has no Playwright, so render and check flyers in the cloud workspace (stage the needed files first) and commit the results back.
- The device shell cannot delete files unless the person grants delete permission.
- The packaging script uses `zip -D` so the zip has no folder entries.
- In `render_flyer.py` the color `cta` and the size `cta` share a name. The color is exposed as `cta_bg`. Keep that.
- The page needs `overflow: hidden` on html and body or Chromium shrinks the PDF.
- The checker fails copy that exceeds max_chars (for example subtitle over 70). Shorten copy, do not shrink type.
- Brand palette (light, medium, dark): Blue #00AEEF #0089D0 #0060AF. Teal #20BDBE #01A490 #006B6B. Purple #C6168D #92278F #5C2E91. Orange #FCAE17 #F47920 #DD5828. Red #F15922 #ED1C24 #A92B31. Use one tonal group per piece. Contrasting hues are for CTAs and icons.
- Org rules: never repeat member, donor or employee details. Keep sample content fictional.
- Dec 2 check (version 2): the three samples were rendered before and after the change and the pictures were identical, all three passed `check_flyer.py`, and the attached photo test cases behaved as listed above. The packaging script was tested on a scratch copy first, then used to build version 2 (version 1 moved to `Skill Backups`).
- Version 3 (Dec 2) changed only text (names removed). The three samples were not re-rendered because the cloud render workspace was not staged. The three scripts were syntax checked. Marketing's test before the IT ticket should include a normal render and check run. Versions 1 and 2 are in `Skill Backups`.
- GitHub (Dec 7): the GitHub connector could read the backup repo but a write returned 403 "Resource not accessible by integration". Attaching the repo with `add_repo` (push access) and pushing with git from a shallow clone worked. The first push to an empty repo needs a normal `git push -u origin main`.
