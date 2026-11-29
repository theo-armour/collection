# Collection Sorting

Draft method, 2026-11-28. Stage 3 of the [Collection Plan](https://theo-armour.github.io/collection/#Collection-0-Plan/README-Collection-Plan.md). Comes between the [Collection Appraisal](https://theo-armour.github.io/collection/#Collection-2-Appraisal/README-Collection-Appraisal.md) and [Collection Scanning](https://theo-armour.github.io/collection/#Collection-4-Scanning/README-Collection-Scanning.md), to be revised with the archivist.

Most of the scanning will be done by outside services, and each kind of material needs a different service or different handling. Sorting gathers material from the boxes into batches by kind, so that each batch can go to the right service. The kinds of material in the collection are listed in [Types of Sources](https://theo-armour.github.io/collection/#Collection-1-Survey/source-material-types.md).

## Decisions so far

* **Everything is sorted by kind,** not sent out in whole boxes.
* **The survey comes first.** Every box is logged and photographed as found before anything is moved. Sorting is a second pass.
* **Published material is listed, and scanned only selectively.**
* **Digital carriers go first,** in one batch to a specialist service.
* **Sensitive records go to a vetted service** that signs a confidentiality agreement, and their scans are kept private.

## Sort by physical form, not by subject

The scanning route depends on an item's physical form, not on what it is about. A tax return and a typed letter can go through the same scanner. A letter on onionskin and a 1980s fax cannot, because both are fragile, and fax paper fades. So material is sorted into nine handling groups. The subject (financial, legal, letters, and so on) is recorded in the sorting log as a description.

| Group | Code | Examples | Likely route |
|---|---|---|---|
| Sound single sheets | `sheets` | Business documents, financial records, forms, certificates, legal and property records, typed letters | Document service, sheet-fed |
| Fragile or odd-sized | `fragile` | Clippings, postcards, business cards, faxes, onionskin and folded letters, small notes | Flatbed |
| Bound | `bound` | Notebooks, scrapbooks, albums of papers, books, magazines, manuals, publications | Overhead scanner and book cradle |
| Oversized | `oversized` | Architectural drawings and plans, maps, full newspapers, posters | Large-format scanner or camera |
| Photographic | `photo` | Prints, photo albums, slides, negatives, cased images such as daguerreotypes | Photo specialist |
| Audio and video | `av` | Audio cassettes, reel-to-reel tape, VHS, film reels | Transfer service |
| Digital carriers | `digital` | Floppy disks, Zip disks, CDs, DVDs, hard drives, old computers | Data-recovery or digital-archiving service |
| Art and objects | `art-object` | Paintings, drawings, prints, sculpture, memorabilia, artifacts, furniture | Photography or 3D scanning |
| Existing scans | `existing-scans` | Material already scanned, such as by Shoebox | Gather the files; no new scanning unless the old scans are poor |

Some groups break down further when a batch is made up. For example, `photo` splits into prints, slides, negatives, and cased images, which may go to different specialists.

## Two piles that cut across the groups

* **Sensitive:** medical records, ID documents, tax, insurance, financial, and legal records, and other people's private letters. These go to the vetted service, whatever their handling group. They are packed and labeled separately.
* **Published:** books, magazines, manuals, newspapers, and publications. Each is listed with title, author, and date, and its cover is photographed. Only items with annotations, inscriptions, or family authorship, or rare items not found online, join a scanning batch. Every published item is checked for loose papers tucked inside before it is set aside.

## Thermal paper and other fading copies

Some copies fade or darken until the text is lost, and cannot be repaired, only copied. They go in the `fragile` group, with "thermal" or the copy type in the notes column of the sorting log, and join the early at-risk batch.

* **Thermal fax paper,** common in the 1980s and early 1990s: thin, smooth, slightly shiny on one side, often curled from the roll, with faint gray or brownish text or a darkened background. To tell it apart from a plain-paper fax, rub a fingernail firmly along a blank margin: thermal paper shows a dark line.
* **Thermal till receipts,** the same paper.
* **Thermofax copies** from the 1950s and 1960s, which darken badly.
* **Purple "ditto" copies** from spirit duplicators, which fade in light.
* **Carbon copies on onionskin,** which are thin and tear easily.

Until they are scanned:

* Keep them out of light and heat.
* Keep them away from plastic sleeves, "magnetic" albums, tape, glue, rubber bands, and paper clips.
* Separate each one from other papers with a sheet of plain acid-free paper.
* Never flatten curled sheets with heat, and never laminate them.
* Handle them by the edges, with nitrile gloves.

The volume is likely small, a few folders rather than boxes, so they can go to a service as a small batch of their own as soon as they turn up, rather than waiting for a larger batch.

## Keep the original order on record

Sorting takes items out of their original order, which archivists treat as evidence. A letter's meaning can depend on what was filed next to it. The sorting log keeps that order on paper:

1. **Work one box at a time,** from front to back, or top to bottom.
2. **Take out each run of items of one kind as a bundle.** A bundle may be one item or a whole folder.
3. **Give each bundle an ID:** its box ID, then a two-digit number in the order taken out. For example, `U1-014-03` is the third bundle taken from box `U1-014`.
4. **Leave a separation sheet** in the box where the bundle was, with the bundle ID and its handling group.
5. **Label the bundle** with its ID, in pencil on a folder or on a paper band. Never write on the item itself.
6. **Add a row to the sorting log.**
7. **Place the bundle** in the box for its handling group.

When a bundle comes back from scanning, it returns to its separation sheet, so the box can be restored to its original order.

## The sorting log

[sorting-log.csv](https://theo-armour.github.io/collection/#Collection-3-Sorting/sorting-log.csv) has one row per bundle:

| Column | What goes in it | Example |
|---|---|---|
| bundle_id | Box ID and bundle number | U1-014-03 |
| from_box | Survey ID of the box it came from | U1-014 |
| handling_group | One of the nine codes above | fragile |
| description | Subject and a few words on the contents | letters, airmail, onionskin |
| items | Number of items or pages, roughly | about 40 |
| dates | Rough date range | c. 1960–1965 |
| sensitive | Yes or blank | |
| published | Yes or blank | |
| batch | Scanning batch ID, added when it is sent | |
| sorted_by | Initials | |
| sorted_on | Date, `YYYY-MM-DD` | |
| notes | Anything else | |

## Order of batches

1. **Digital carriers,** because old media fail with age. Each disk and its label is photographed first.
2. **Audio and video,** because tape decays.
3. **Anything flagged at risk** in the survey, whatever its group, including thermal paper and other fading copies.
4. **Fragile and photographic material.**
5. **Bound, oversized, and art and objects,** as services are found.
6. **Sound single sheets,** the bulk, in large batches.

The published list can be made at any time, since it needs no outside service.

## Bring for sorting

* Archival folders and boxes, one or more per handling group, labeled with the group code
* Separation sheets, printed with spaces for bundle ID and group
* Soft pencils, paper bands, and nitrile gloves
* The survey sheet for the boxes being sorted

## Still to decide

* Who sorts, and who checks the sorting log
* How existing scans are judged, and what makes one too poor to keep
* Which items in the `published` pile are rare enough to scan
* Where the sorted batches wait before they go to a service
