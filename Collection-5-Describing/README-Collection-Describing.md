# Collection Description

Draft method, 2026-11-28. Stage 5 of the [Collection Plan](https://theo-armour.github.io/collection/#Collection-0-Plan/README-Collection-Plan.md). Follows [Collection Scanning](https://theo-armour.github.io/collection/#Collection-4-Scanning/README-Collection-Scanning.md) and comes before [Preserving the Originals](https://theo-armour.github.io/collection/#Collection-6-Preserving-Originals/README-Collection-Preserving-Originals.md), to be revised with the archivist.

Describing is the work of writing down what the collection holds, so that a stranger can find a particular letter without opening every box. The standards are explained in [Describing a Collection](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/5a-Describing-a-Collection.md), and the general steps in [Creating a Finding Aid](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/5b-Creating-a-Finding-Aid.md). This page applies them to this collection.

## Decisions so far

* **Describe after scanning.** Descriptions are drafted from the scans, not from the paper, so the originals need not come out again.
* **AI drafts, a person checks.** AI reads the scans and the sorting log and drafts titles, dates, names, and summaries. A person checks every description before it is published.
* **Bundle level by default.** Each bundle gets a description. Item-level description is kept for high-value material, such as letters from a key family member or identified photographs.
* **Standard:** DACS, the United States standard for archival description.

## What it starts from

* [survey.csv](https://theo-armour.github.io/collection/#Collection-1-Survey/survey.csv): what each box held, before sorting
* [sorting-log.csv](https://theo-armour.github.io/collection/#Collection-3-Sorting/sorting-log.csv): each bundle, its box, and a short description
* The scans, named by bundle ID
* Voice memos recorded during sorting, named by bundle ID, such as `U1-014-03-story.m4a` (see Stories in the [Collection Plan](https://theo-armour.github.io/collection/#Collection-0-Plan/README-Collection-Plan.md))

## Method

1. **Describe the whole collection first.** A collection-level description from the survey: whose papers, the date span, the extent in boxes and gigabytes, and the main kinds of material. This is useful long before the rest is done.
2. **Group by person or family.** The family tree is the natural way to group the sources: each person's or household's papers form a group, following the principle of _respect des fonds_. See [Genealogy](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Genealogy/README-Genealogy.md).
3. **Draft bundle descriptions.** For each scanned bundle, AI drafts a title, dates, the people and places named, and a one-line summary, from the scans and the sorting log.
4. **Check every draft.** A person confirms or corrects each description, and marks guesses as guesses, such as _[probably Aunt Jean]_.
5. **Hold identification sessions.** Look through the scanned photographs with people who knew the family, and record names, places, and stories as they come up, with who said them and when.
6. **Keep one list of names.** Each person's full name, with maiden name and life dates, spelled the same way everywhere. The genealogy site already holds much of this.
7. **Describe sensitive records in general terms only,** such as "financial records, 1985", without names, numbers, or amounts.
8. **Write the finding aid,** top-down, as set out in [Creating a Finding Aid](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/5b-Creating-a-Finding-Aid.md).

## Where things live

* **Descriptions and the finding aid:** Markdown, in this repository, so every change is recorded.
* **Transcribed text and voice-memo transcripts:** Markdown, next to the description of their bundle.
* **Names list:** linked to, or shared with, the [genealogy site](https://theo-armour.github.io/genealogy/).

## Still to decide

* The list of groups and series, with the archivist
* Whether bundle descriptions live in one CSV file, or one Markdown file per group
* Which AI tools draft descriptions, and how their output is labeled
* Whether the finding aid is also exported to EAD for a repository
