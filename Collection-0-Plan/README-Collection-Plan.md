# Collection Plan

Draft, 2026-11-28. An overview of how the work on the storage units could be organized, to be revised with the archivist.

This is a working draft, not a commitment. The current request to archivists is narrower: a paid initial assessment, with a phased plan and cost estimate. This page and the stage pages it links to are background for that assessment.

The whole plan on one page, as a printable poster: [Building the Collection](https://theo-armour.github.io/collection/Collection-0-Plan/collection-poster.html).

A general guide for any family archive, organized by the 5 Ws and an H, is in [Toward an Archive](https://theo-armour.github.io/collection/#Collection-0-Plan/Toward-an-Archive/README-Toward-an-Archive.md).

## The stages

| Stage | Page | What it produces |
|---|---|---|
| 1. Survey | [Collection Survey](https://theo-armour.github.io/collection/#Collection-1-Survey/README-Collection-Survey.md) | One row per box or shelf in [survey.csv](https://theo-armour.github.io/collection/#Collection-1-Survey/survey.csv), with two photos each |
| 2. Appraise | [Collection Appraisal](https://theo-armour.github.io/collection/#Collection-2-Appraisal/README-Collection-Appraisal.md) | A decision for each row: keep and scan, scan and release, release, or refer |
| 3. Sort | [Collection Sorting](https://theo-armour.github.io/collection/#Collection-3-Sorting/README-Collection-Sorting.md) | Bundles grouped by physical form, recorded in [sorting-log.csv](https://theo-armour.github.io/collection/#Collection-3-Sorting/sorting-log.csv) |
| 4. Scan | [Collection Scanning](https://theo-armour.github.io/collection/#Collection-4-Scanning/README-Collection-Scanning.md) | Batches sent to services and checked on return, recorded in [batches.csv](https://theo-armour.github.io/collection/#Collection-4-Scanning/batches.csv) |
| 5. Describe | [Collection Description](https://theo-armour.github.io/collection/#Collection-5-Describing/README-Collection-Describing.md) | Descriptions and a finding aid, drafted by AI and checked by a person |
| 6. Preserve the originals | [Preserving the Originals](https://theo-armour.github.io/collection/#Collection-6-Preserving-Originals/README-Collection-Preserving-Originals.md) | Kept originals rehoused and stored; the rest placed with institutions or family, or released, and listed |
| 7. Preserve the files | [Preserving the Files](https://theo-armour.github.io/collection/#Collection-7-Preserving-Files/README-Collection-Preserving-Files.md) | Every file in three copies, with checksums, checked every year |
| 8. Access and succession | [Access and Succession](https://theo-armour.github.io/collection/#Collection-8-Access/README-Collection-Access.md) | The collection published and findable, with a named successor |

The stages follow the eight in [Archiving a Family Collection](https://theo-armour.github.io/collection/#Reference/0-Archiving-a-Family-Collection.md). They overlap in practice: preserving the files starts with the first batch back from a service, and stages 1 to 4 repeat for each shelving unit and each stream of material.

## Principles

* **The storage unit is the bottleneck.** Services can work in parallel, but surveying, sorting, packing, and checking returns happen in the unit, by people paid by the hour. The work is planned around visit days.
* **Streams by material, not stages for the whole collection.** Each kind of material moves at its own pace, with its own service. Urgent material does not wait for the whole survey.
* **Test small first.** One shelving unit before the whole collection, and a small test batch before any bulk order with a new service.
* **People confirm what AI drafts.** Every survey row, decision, and description that AI drafts is checked by a person.
* **Everything is recorded.** In plain CSV and Markdown files in this repository, so that someone else could pick up the work.

## The pilot

Before anything is scaled up, one shelving unit goes through every stage:

1. Survey the shelving unit: IDs, photos, and rows.
2. Appraise its rows.
3. Sort its boxes into bundles.
4. Send one small batch to one service, and check what comes back.
5. Describe the results.

_2026-11-30 Theo: I'm not sure, step 4. is the best way. It seems to me it's going to be more dependent on the type of media. Perhaps different media should have separate pilot batches._

What to measure along the way:

* Minutes per box for the survey, and for sorting
* Bundles and items per box
* Cost per item at the service, and turnaround time
* Files and gigabytes per box
* What went wrong, and what the pages should change

Multiplied out across the collection, these figures give an honest estimate of cost and time for the rest of the work.

## Material streams

In order of urgency. Each stream starts as soon as its material has been sorted from the first surveyed unit.

| Stream | Group | Why this order | Notes |
|---|---|---|---|
| Digital carriers | `digital` | Old disks and drives fail with age | Disks at home and in storage, each copied whole by a data-recovery or digital-archiving service; see Old hard disks, below |
| Audio and video | `av` | Tape decays | Transfer service; film reels to a film specialist |
| At-risk paper | `fragile` | Thermal faxes and other copies fade | Small early batch to a flatbed service |
| Photographs, slides, negatives | `photo` | Color fades; nitrate and acetate film deteriorate | JPEG proofs first, TIFF for selected images |
| Fragile paper | `fragile` | Brittle and odd-sized items | Flatbed service |
| Bound volumes | `bound` | Scrapbooks, journals, notebooks | Overhead V-cradle service |
| Oversized | `oversized` | Drawings, plans, maps | Large-format service, with a conservator for rolled sheets |
| Art and objects | `art-object` | At the art storage facility | Fine-art and still-life photographers working on site |
| Sound single sheets | `sheets` | The bulk, and the least urgent | Large batches to a document service |
| Websites and GitHub | — | Hosting lapses when payments stop | Listed and captured, then moved or retired; see Websites and GitHub, below |
| Existing scans | `existing-scans` | Any time | Gather and check files already scanned |
| Published list | — | Any time | Titles listed and covers photographed; no service needed |

## Born-digital material

Two streams start out digital rather than on paper. Both are later phases, not part of the current request for an assessment of the papers. They are listed here so the plan covers the whole collection. Background and sources are in [Born-Digital Material](https://theo-armour.github.io/collection/#Reference/4b-Born-Digital-Material.md).

### Old hard disks

Decades of backups sit on old hard disks, some at home and some in the storage units. Together they hold hundreds of gigabytes, much of it duplicate copies of the same files made over the years. Getting it organized and online is a large job of its own.

1. **Survey.** Gather the disks from home and from storage. Give each one an ID and a row in the survey, with its type, rough capacity, and any label.
2. **Copy each disk whole.** A data-recovery or digital-archiving service makes a disk image of each one: a bit-by-bit copy of the whole disk, checked against a checksum. Old drives may not run for long, so this is the urgent step. Disk imaging is a standard early step for old media in archives; see [Disk Imaging for Preservation](https://blogs.lib.umich.edu/bits-and-pieces/disk-imaging-preservation-part-1) from the University of Michigan Library. Each disk is kept until its copy has been checked.
3. **Find the duplicates.** Identical files have identical checksums, wherever they sit, so duplicates can be found by comparing checksums, as the [University at Buffalo Libraries](https://research.lib.buffalo.edu/digitalpreservation) describe. These are the same checksums planned for [Preserving the Files](https://theo-armour.github.io/collection/#Collection-7-Preserving-Files/README-Collection-Preserving-Files.md). One copy of each file is kept. The rest are listed, and deleted only once the archivist agrees.
4. **Appraise what is left,** with the same decisions as for the papers. Personal files, writing, and photographs come first. Program files and system files are usually not kept.
5. **Arrange, describe, preserve, and publish** as for the scans, under stages 3 to 8.

### Websites and GitHub

Many websites built over the decades, some still on Dreamhost and Bluehost servers, and a large body of work on GitHub are part of the collection too. Most of it is online already, but being online is not the same as being preserved: hosting lapses when payments stop, and an account outlives its owner only with a plan. The sites are described in [The Wider Collection](https://theo-armour.github.io/collection/#Background/the-wider-collection.md).

1. **List everything.** Every domain, host, and site, with what it runs on and when it renews, and every GitHub account and organization. The GitHub part is done: see [Collection GitHub](https://theo-armour.github.io/collection/#Collection-GitHub/README-Collection-GitHub.md).
2. **Capture the sites.** The Wayback Machine's [Save Page Now](https://help.archive.org/help/save-pages-in-the-wayback-machine/) saves single pages on request, but does not crawl a whole site. [Webrecorder](https://webrecorder.net/developer-tools)'s free tools record whole sites as WACZ files, which are kept with the other digital files and can be replayed offline.
3. **Move or retire the old hosting.** Sites still on Dreamhost and Bluehost move to GitHub Pages, or are captured and then closed.
4. **Check the code archives.** [Software Heritage](https://en.wikipedia.org/wiki/Software_Heritage), a nonprofit initiative launched by Inria in collaboration with UNESCO, archives publicly available source code, including from GitHub. Check that the public repositories are in [its archive](https://archive.softwareheritage.org/), and request any that are missing.
5. **Plan the handover.** Name a GitHub successor, and list the domains and their renewal dates for the successor, as set out in [Access and Succession](https://theo-armour.github.io/collection/#Collection-8-Access/README-Collection-Access.md).

## Stories

_2026-11-30 Theo: Very unlikely for this to happen, since it would have to be me. In any case, this is what's going to take the rest of my life to accomplish._

The people who knew the material can say who is in a photo, where a letter was written, and why something was kept. That knowledge is recorded as the work goes on:

* **During sorting,** a short voice memo for any bundle that brings back a memory, named with the bundle ID, such as `U1-014-03-story.m4a`.
* **When scans come back,** sessions to look through photographs and identify people and places.
* **Afterwards,** AI transcribes the memos, a person checks the text, and it is added to the bundle's description as Markdown.

## Visit days

Each visit to the storage units has one stated goal, such as "survey shelving units R01 to R03" or "pack the digital-carrier batch", and ends with the CSV files updated. The equipment list is in [Collection Survey](https://theo-armour.github.io/collection/#Collection-1-Survey/README-Collection-Survey.md).

**Workspace.** From the photos, the main unit has little room to sort material into nine groups. Options are a second, empty unit nearby, with folding tables, good light, and shelves for outgoing batches, or a service that collects boxes and sorts them under the archivist's rules.

## Roles

| Role | Does |
|---|---|
| Archivist (judgment rate) | Survey and sorting rules, appraisal recommendations, quality-check sign-off, descriptions and finding aid |
| Assistant (hourly rate) | Labeling, photographing boxes, packing and unpacking batches |
| Owner | Final appraisal decisions, stories and identifications, budget |
| AI | Drafting survey rows and descriptions, flagging duplicates and possible treasures, weekly status reports. A person checks everything |
| Services | All scanning, transfer, and photography |

## Tracking

Three CSV files in this repository record the whole process:

* [survey.csv](https://theo-armour.github.io/collection/#Collection-1-Survey/survey.csv): one row per box or shelf
* [sorting-log.csv](https://theo-armour.github.io/collection/#Collection-3-Sorting/sorting-log.csv): one row per bundle
* [batches.csv](https://theo-armour.github.io/collection/#Collection-4-Scanning/batches.csv): one row per batch sent to a service

From these, AI can produce a weekly status: what is out, what is back, what is overdue, and spending against the monthly budget. No project-management software is needed.

## Budget and pace

* **A monthly budget,** paid from cash flow, covers visit hours and batches. Batches are sized to fit it.
* **A test batch of 10 to 20 items** for each new service, checked in full, before any bulk order.
* **Local services for fragile and valuable items,** preferably Bay Area services that collect and deliver.
* **Shipping** only with insurance and a photographed inventory.

## Where this comes from

This plan builds on earlier papers in [Background](https://theo-armour.github.io/collection/#Background/README-Background.md). Most of it follows them directly. In a few places it has moved on, and those places are listed here so that the papers and the plan can be read together. The papers are kept as written, as a record of how the thinking developed.

### What carries over

* **From [Goals](https://theo-armour.github.io/collection/#Background/Goals/README-goals.md):** a free, open, lasting archive, in open formats, with metadata for each item, public wherever possible.
* **From [Long-Term Outcome](https://theo-armour.github.io/collection/#Background/Documents/2026-10-16-long-term-outcome.md):** the digital copies are the main outcome, and most originals find new homes. It names institutions that may want certain papers and objects: Princeton University Library for Norman Armour and Walter Lowrie, the Art Institute of Chicago for George Armour, and a Hermitage institution for the Koudacheffs. These are the first candidates for the "Refer" decision in [Collection Appraisal](https://theo-armour.github.io/collection/#Collection-2-Appraisal/README-Collection-Appraisal.md).
* **From [The Patterns of Archiving](https://theo-armour.github.io/collection/#Background/Documents/2026-10-22-the-pattern-of-archiving.md):** call upon an expert, which is the archivist, and use established systems and services, which is why all scanning goes to outside services.
* **From [My Core Tools](https://theo-armour.github.io/collection/#Background/My-Core-Tools/README-My-Core-Tools.md):** Markdown, CSV, and GitHub for every record of the work.

### Where the plan differs

| Paper | Earlier view | This plan | Why |
|---|---|---|---|
| Goals | Everything is scanned | Each part is appraised: keep and scan, scan and release, release, or refer | Duplicates, blank pages, and generic printed matter are not worth the cost of scanning |
| Goals | Everything is public | Sensitive records go to a vetted service and stay private | Medical, financial, ID, and legal records, and other people's private letters |
| Goals | Hosted on GitHub and archive.org, with no fees | GitHub holds the records and text; images live elsewhere, and some storage may cost money for the uploads | Master scans run to terabytes, beyond GitHub's limits. Where the primary copy lives is still to decide |
| Long-Term Outcome | JPG, PNG, and PDF/A | TIFF masters, with JPEG for proofs and viewing copies | TIFF is the common standard for masters; JPEG discards detail when saved |
| Long-Term Outcome | Dublin Core or METS for metadata | DACS for the finding aid, as in [Describing a Collection](https://theo-armour.github.io/collection/#Reference/5a-Describing-a-Collection.md) | DACS is the United States standard for archival description. Dublin Core may still suit item records online |
| The Patterns of Archiving | Take human decision making out of the loop; scan everything that can be kept | AI drafts, and a person confirms every decision | Once an original is released, a wrong decision cannot be undone |
| My Core Tools | Images in PNG or JPG | TIFF masters, with JPEG for proofs and viewing copies | As for Long-Term Outcome |

## Still to decide

* Which archivist, after the first meetings
* When the pilot runs, and which shelving unit
* Whether to rent a sorting room
* Which storage place holds the primary copy of the files
* The monthly budget
* How the disks at home are given IDs, since survey IDs follow the storage units
* Which service images the old disks, and who runs the duplicate check
