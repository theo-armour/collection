# Collection Plan

Draft, 2026-11-28. An overview of how the work on the storage units could be organized, to be revised with the archivist.

This is a working draft, not a commitment. The current request to archivists is narrower: a paid initial assessment, with a phased plan and cost estimate. This page and the stage pages it links to are background for that assessment.

## The stages

| Stage | Page | What it produces |
|---|---|---|
| 1. Survey | [Collection Survey](https://theo-armour.github.io/collection/#Collection-Survey/README-Collection-Survey.md) | One row per box or shelf in [survey.csv](https://theo-armour.github.io/collection/#Collection-Survey/survey.csv), with two photos each |
| 2. Appraise | [Collection Appraisal](https://theo-armour.github.io/collection/#Collection-Appraisal/README-Collection-Appraisal.md) | A decision for each row: keep and scan, scan and release, release, or refer |
| 3. Sort | [Collection Sorting](https://theo-armour.github.io/collection/#Collection-Sorting/README-Collection-Sorting.md) | Bundles grouped by physical form, recorded in [sorting-log.csv](https://theo-armour.github.io/collection/#Collection-Sorting/sorting-log.csv) |
| 4. Scan | [Collection Scanning](https://theo-armour.github.io/collection/#Collection-Scanning/README-Collection-Scanning.md) | Batches sent to services and checked on return, recorded in [batches.csv](https://theo-armour.github.io/collection/#Collection-Scanning/batches.csv) |
| 5. Describe | [Creating a Finding Aid](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/Creating-a-Finding-Aid.md) | Descriptions and a finding aid, drafted by AI and checked by a person |

Access and succession come later. See [Repositories and Access](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/Repositories-and-Access.md).

## Principles

* **The storage unit is the bottleneck.** Services can work in parallel, but surveying, sorting, packing, and checking returns happen in the unit, by people paid by the hour. The work is planned around visit days.
* **Streams by material, not stages for the whole collection.** Each kind of material moves at its own pace, with its own service. Urgent material does not wait for the whole survey.
* **Test small first.** One shelving unit before the whole collection, and a small test batch before any bulk order with a new service.
* **People confirm what AI drafts.** Every survey row, decision, and description that AI drafts is checked by a person.
* **Memories are the most perishable part of the collection.** Stories and identifications are recorded as material comes to light, not left until later.
* **Everything is recorded.** In plain CSV and Markdown files in this repository, so that someone else could pick up the work.

## The pilot

Before anything is scaled up, one shelving unit goes through every stage:

1. Survey the shelving unit: IDs, photos, and rows.
2. Appraise its rows.
3. Sort its boxes into bundles.
4. Send one small batch to one service, and check what comes back.
5. Describe the results.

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
| Digital carriers | `digital` | Old disks and drives fail with age | One batch to a data-recovery or digital-archiving service |
| Audio and video | `av` | Tape decays | Transfer service; film reels to a film specialist |
| At-risk paper | `fragile` | Thermal faxes and other copies fade | Small early batch to a flatbed service |
| Photographs, slides, negatives | `photo` | Color fades; nitrate and acetate film deteriorate | JPEG proofs first, TIFF for selected images |
| Fragile paper | `fragile` | Brittle and odd-sized items | Flatbed service |
| Bound volumes | `bound` | Scrapbooks, journals, notebooks | Overhead V-cradle service |
| Oversized | `oversized` | Drawings, plans, maps | Large-format service, with a conservator for rolled sheets |
| Art and objects | `art-object` | At the art storage facility | Fine-art and still-life photographers working on site |
| Sound single sheets | `sheets` | The bulk, and the least urgent | Large batches to a document service |
| Existing scans | `existing-scans` | Any time | Gather and check files already scanned |
| Published list | — | Any time | Titles listed and covers photographed; no service needed |

## Stories

The people who knew the material can say who is in a photo, where a letter was written, and why something was kept. That knowledge is recorded as the work goes on:

* **During sorting,** a short voice memo for any bundle that brings back a memory, named with the bundle ID, such as `U1-014-03-story.m4a`.
* **When scans come back,** sessions to look through photographs and identify people and places.
* **Afterwards,** AI transcribes the memos, a person checks the text, and it is added to the bundle's description as Markdown.

## Visit days

Each visit to the storage units has one stated goal, such as "survey shelving units R01 to R03" or "pack the digital-carrier batch", and ends with the CSV files updated. The equipment list is in [Collection Survey](https://theo-armour.github.io/collection/#Collection-Survey/README-Collection-Survey.md).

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

* [survey.csv](https://theo-armour.github.io/collection/#Collection-Survey/survey.csv): one row per box or shelf
* [sorting-log.csv](https://theo-armour.github.io/collection/#Collection-Sorting/sorting-log.csv): one row per bundle
* [batches.csv](https://theo-armour.github.io/collection/#Collection-Scanning/batches.csv): one row per batch sent to a service

From these, AI can produce a weekly status: what is out, what is back, what is overdue, and spending against the monthly budget. No project-management software is needed.

## Budget and pace

* **A monthly budget,** paid from cash flow, covers visit hours and batches. Batches are sized to fit it.
* **A test batch of 10 to 20 items** for each new service, checked in full, before any bulk order.
* **Local services for fragile and valuable items,** preferably Bay Area services that collect and deliver.
* **Shipping** only with insurance and a photographed inventory.

## Still to decide

* Which archivist, after the first meetings
* When the pilot runs, and which shelving unit
* Whether to rent a sorting room
* Which storage place holds the primary copy of the files
* The monthly budget
