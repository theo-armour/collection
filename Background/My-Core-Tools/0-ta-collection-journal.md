# Journal

## 2026-11-28

* **Reference links** — fixed 11 links in Notes-to-the-Reader/Reference that still pointed to the old `Claude-Opus55-` file names. All internal links now resolve; 66 of 84 web links checked fine, and 18 (Archives of American Art, ISO, pdfa.org, EBU, Harvard) refused the automated check and are still unverified.
* **Reference voice** — removed "I", "we", "us" and "our" from the Reference pages, since the text was written by AI. The pages now describe themselves ("These pages are background reading…", "for this collection").
* **Reference organized by stage** — the Reference README now groups pages under the eight stages of Archiving a Family Collection, and each stage in that guide ends with a "Further reading" link. AGENTS.md voice rule updated: my own writing is first person, AI-written reference pages are neutral.
* **Collection Plan** — new overview page tying the stages together: a pilot on one shelving unit, material streams in order of urgency, recording stories as voice memos, roles without names, tracking in three CSVs, and budget and pace. Linked from the main README. It says plainly that it is background for the paid assessment, not a commitment.
* **Stage pages** — new draft methods for each stage, with empty tracking sheets: Collection-Survey (box IDs, two photos per box, survey.csv), Collection-Appraisal (keep and scan, scan and release, release, refer), Collection-Sorting (nine handling groups by physical form, bundle IDs and separation sheets to keep original order, sorting-log.csv), and Collection-Scanning (one section per handling group, batches.csv).
* **Scanning decisions** — all scanning by outside services, nothing in-house. Slides and negatives: JPEG proofs of everything, then TIFF only for selected images, exported from the same scans. Sensitive records go to a vetted service and stay private. Published material is listed and scanned only selectively.
* **Scanning details** — added a TIFF specification for vendors, notes on DNG and JPEG 2000, 35 mm slide file sizes, thermal fax paper, bound-volume services (including NEDCC and Internet Archive's rates), large paintings, etchings, small objects such as netsuke and enamel boxes, and a table matching every entry in source-material-types.md to the kind of service it needs. Added microfilm to that list.
* **Storage costs** — Permanent.org is $10 per GB once, so it suits viewing copies, not masters. GitHub is for text and links, not images: Git LFS is a monthly bill, and unpaid files are blocked rather than deleted.
* **Scanning inquiry** — drafted a message to slide and negative scanning services asking about JPEG proofs first and TIFF later. Not sent; placeholders for counts still to fill in.
* **Storage unit photos** — reviewed the 13-photo album of the main unit. It shows about ten shelving units, banker's boxes, crates, labeled 1980s binder boxes, books, art, and objects.
* **Repo review** — reviewed the whole repo for organization. The older vision pages (Goals, Long-Term Outcome, Patterns, My Core Tools) still differ from the plan on scanning everything, file formats, and AI decisions; to be reconciled.
* **Recordings private** — the .recordings folder is no longer tracked and is now in .gitignore. It is still in the git history.
* **Reorganized** — stage folders numbered in order (Collection-0-Plan to Collection-4-Scanning). Some-Stuff retired: source types moved to Collection-1-Survey, and both photo albums linked from the survey page. The agenda items file moved to First-Meeting-Agenda. index.bak removed.
* **Links** — fixed three broken links, and added cross-links between the stage pages, the Plan, the Reference README, and Notes to the Reader. The main README has a new What's Here section, and the Journal README lists its entries.
* **Where this comes from** — new section in the Collection Plan: what carries over from Goals, Long-Term Outcome, Patterns, and My Core Tools, and a table of where the plan differs and why. The earlier papers stay as written.
* **Stage numbers** — Archiving a Family Collection reordered so digitizing comes before describing, and its stages 1 to 5 now match the plan. Its Digitize section notes that this collection releases some originals after scanning, on purpose.
* **Name fixes** — in Long-Term Outcome, "Normon" corrected to Norman, and "Kudashevs" to Koudacheffs, matching the RFP.
* **Reference aligned with the plan** — the Reference pages now use the plan's IDs (`U1-014-03-0001.tif`), tracking sheets, and terms. Repositories and Access gained Internet Archive, Permanent.org, and GitHub. Archiving Terminology gained a section of terms used in this collection's plan.
* **Reference renamed by stage** — Reference files now start with their stage number (0-Archiving-a-Family-Collection, 1-Processing-Guidelines, 4-Digitization, 5a, 5b, 7, 8), so they sort in the same order as the stage folders.
* **Eight stages** — the Collection Plan now follows all eight stages of Archiving a Family Collection. New draft pages: Collection-5-Describing, Collection-6-Preserving-Originals, Collection-7-Preserving-Files, and Collection-8-Access. The Storage section moved from Scanning to Preserving the Files. Still to check: secure shredding of released sensitive records, asking family before recycling, the license, and the succession features of GitHub and Permanent.org.
* **Reference at the top** — Reference moved out of Notes-to-the-Reader to its own top-level folder. New pages 2-Appraisal, 3-Arrangement, and 6-Caring-for-Originals, so every stage now has a reference page. Sources were opened and checked; ones that could not be read were left out.
* **Verifiability** — Reference now says it is a guide to sources, not a source itself: as in Wikipedia, every statement should trace to a published source. AGENTS.md has the same rule for AI edits.
* **Storage temperature** — Preserving the Originals now says as cool as practical, ideally 55–65°F, with cold storage for color photos and negatives, following NEDCC and the Library of Congress. The earlier 65–70°F was warmer than they recommend.
* **Background** — Notes-to-the-Reader renamed Background, matching its label in What's Here. Its README is now README-Background.md, and all links were updated.
* **The Wider Collection** — the main README's sections on the wider collection (About Theo through Conclusion) moved word for word to Background/the-wider-collection.md. The README keeps its intro, What's Here, Current Status, and changelog, and its Supplementary Information section now points to the new page, so readers from the RFP email still find it in one click.
* **Agenda questions** — the "Still to decide" lists from the plan and stage pages gathered into a new section of the First Meeting Agenda, grouped by stage, for the meetings with archivists.
* **Documents dated** — Free, Fun, and Forever Findable is now 2026-09-02-free-fun-and-forever-findable.md, from its heading. The Patterns of Archiving is now 2026-10-22-the-pattern-of-archiving.md; it has no date inside, so this is the date it was first committed.
* **Facts checked** — GitHub's successor feature covers personal accounts only: after the owner's death, the successor can archive or transfer the public repositories, not the private ones. The Permanent.org claims held up: Permanent Legacy Foundation, a one-time $10 per GB, private by default, and a Legacy Contact and Archive Steward. Access and Succession and Repositories and Access updated, with sources.
* **Born-digital material** — new section in the Collection Plan. Old hard disks, at home and in storage, hold hundreds of gigabytes of backups, mostly duplicates: copy each disk whole, find duplicates by checksum, then appraise what is left. Websites and GitHub: list every site and account, capture the sites, move or retire the old Dreamhost and Bluehost hosting, check Software Heritage, and plan the handover. Both are later phases.
* **Reference tidy** — removed an empty Uncataloged heading.
* **Born-Digital Material** — new Reference page 4b, with checked sources: the University of Michigan Library on copying whole disks, the University at Buffalo on finding duplicates by checksum, Save Page Now and Archive-It, Webrecorder for whole sites, Software Heritage, and GitHub's Arctic Code Vault. Software Heritage's own site refused the check, so the page says so. Digitization renamed 4a-Digitization.md to pair with it.
* **Still to decide, stages 1 to 3** — the Survey, Appraisal, and Sorting pages now end with open questions, drawn from gaps in their own text, such as where the appraisal decision columns go, since survey.csv has none yet. All three lists added to the agenda.
* **Recording in history** — wrote out the steps to remove .recordings from the git history with filter-branch and a force-push. Not run yet.
* **GitHub catalog** — new folder Collection-GitHub, compiled from the GitHub API: 402 public repositories, 36 in the personal account and 366 in 50 organizations (44 owned, 6 as a member). 371 are not forks, and 209 of those have my commits. github-repos.csv has one row per repository; the README groups them by account, oldest first, with a drafted line on each. Private repositories left out. Still to check: the drafted descriptions, freeflightsim showing no commits, and prediqtiv's very high count.
* **Poster** — one HTML file, Collection-0-Plan/collection-poster.html, showing the whole process on one page: what there is, the eight stages, one ID from box to file, the pilot, the streams, principles, roles, born-digital material, and eight other ways it could be done, each with its trade-off. Prints to PDF at 24 × 36 inches. Linked from the Plan and What's Here. Not yet checked in a browser.

## 2026-11-26

Major update: added the Notes to Reader section with lots of new files and new text.

Created first meeting agenda. Added initial list of agenda items and working together principles.

Sent an email to Andrew Collins with a link to the agenda.

## 2026-11-24

### Messages Sent

* Juliet-Roth: ?? / date set 12/1
* Melissa-Foote: reply with regret
* Laura-Froelke: reply sent and acknowledgement received.
* Louis-Knecht: set date 12/3
* Erin Hurley: reply with regret
* Adrienne: message sent and reply received!
* Daryl Faulkner: reply with regret
* Andrew Collins: set date 12/4?
* Haley-McGlyn: set date ?? @ the Interval

## 2026-11-25

### On Collection: Create Notes Folder and Sub-folders

### Genealogy: started

* “TV is like theater. You can’t enjoy it without a program.” — Walter Annenberg
* The classic, signature cry used by stadium hawkers is "Get your programs! Can't tell the players without a scorecard!"

### AI: started

### GitHub & Markdown: started

* Documentation Format of Choice: Markdown
* Data repository of choice: GitHub
* Images: PNG. JPG
* Data: JSONL, JSON, TOON?, CSV
* PDFs: Ugh
* Deliverables to: GitHub, Archive.org, Permanent.org, ??
