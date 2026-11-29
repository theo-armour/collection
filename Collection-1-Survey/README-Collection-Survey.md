# Collection Survey

Draft method, 2026-11-28. Stage 1 of the [Collection Plan](https://theo-armour.github.io/collection/#Collection-0-Plan/README-Collection-Plan.md), followed by [Collection Appraisal](https://theo-armour.github.io/collection/#Collection-2-Appraisal/README-Collection-Appraisal.md). For the first visits to the storage units, to be revised with the archivist.

A survey is the first stage of the work described in [Archiving a Family Collection](https://theo-armour.github.io/collection/#Reference/0-Archiving-a-Family-Collection.md). It records what is there, where it is, and what condition it is in, before anything is read closely, moved, or reordered. It works at the level of the box or shelf, not the item. Item-level work comes later, once the whole picture is known; [Processing Guidelines](https://theo-armour.github.io/collection/#Reference/1-Processing-Guidelines.md) explains why.

## What the photos show so far

[An album of 13 photos](https://photos.app.goo.gl/wtbCBGQZkpsRBS6v6) of the main unit, taken between November 2020 and February 2026, so some may not show its current state. They show:

* About ten wire shelving units, most of them full
* Banker's boxes and white plastic crates, on shelves and stacked on the floor
* Labeled binder boxes of 1980s papers, such as "1985 Tax & Portfolio", "85-86 Banking", "Personal" and "Letters"
* Books, magazine files, and loose papers on open shelves
* Framed and unframed art, and items wrapped in brown paper
* Furniture, including a chair, folding tables, and small drawer units
* Objects such as old computer circuit boards, a gilt frame, and a wooden box with a hasp
* A dust cover hanging over one rack

The collection is spread across three units. These photos cover one of them. A second album, [photos of some of the boxes](https://photos.app.goo.gl/pSppx88yhDShrBjh9), is not yet described here.

The kinds of material expected in the boxes are listed in [Types of Sources](https://theo-armour.github.io/collection/#Collection-1-Survey/source-material-types.md).

## Method

1. **Map the unit.** Sketch the floor plan. Number each shelving unit (R01, R02, …) and name each floor area (Floor-A, Floor-B, …). Take one photo of each shelving unit from the front.
2. **Give everything an ID.** Number containers in sequence within each unit: `U1-001`, `U1-002`, and so on. Loose material on an open shelf gets one ID for the whole shelf. Write the ID on painter's tape on the outside of the container. Do not open anything beyond a look inside, and do not change the order of anything.
3. **Take two photos per ID.** One of the outside, with the label visible, and one from above with the lid open. Name the files with the ID: `U1-001-out.jpg` and `U1-001-in.jpg`.
4. **Add one row per ID** to [survey.csv](https://theo-armour.github.io/collection/#Collection-1-Survey/survey.csv). The columns are described below.
5. **Flag risks and sensitive material.** Risks are mold, water damage, insects, brittle paper, magnetic tape, film and negatives, and hard drives. These are dealt with first. Sensitive material includes financial, medical, and legal records, and other people's private letters. It is noted, not described in detail, because this repository is public.
6. **Draft, then check.** AI can read the inside photos and draft the "whose", "what" and "dates" columns. A person then confirms or corrects each row and adds their initials under "checked_by".
7. **Review each unit when it is done.** Total the boxes by type, list the risks, and decide what needs item-level attention, what goes to outside services, and what can be released.

## Columns in survey.csv

| Column | What goes in it | Example |
|---|---|---|
| id | Unit and sequence number | U1-014 |
| unit | Which storage unit | 1 |
| location | Shelving unit and shelf, or floor area | R03, shelf 2 |
| container | Banker's box, crate, binder box, bin, carton, wrapped, shelf, loose | binder box |
| size | Count of containers, or linear feet for a shelf | 5 binder boxes |
| type | Papers, photographs, books, art, objects, media, digital, furniture, or mixed | papers |
| handling_group | One or more of the nine handling groups in [Collection Sorting](https://theo-armour.github.io/collection/#Collection-3-Sorting/README-Collection-Sorting.md), separated by semicolons | sheets; photo |
| whose | Person or household the material belonged to | Theo |
| what | A few words on the contents, from labels or a look inside | tax, banking, personal, letters |
| dates | Rough date range, with "circa" where unsure | 1985–1986 |
| condition | Good, fair, or poor | good |
| risk | Any risk from step 5, or blank | |
| sensitive | Yes or blank | yes |
| photo_out | Link to the outside photo | |
| photo_in | Link to the inside photo | |
| surveyed_by | Initials | |
| surveyed_on | Date, `YYYY-MM-DD` | 2027-01-05 |
| checked_by | Initials of the person who confirmed the row | |
| notes | Anything else | labeled binder boxes, 1980s |

## Where things live

* **The survey sheet** is [survey.csv](https://theo-armour.github.io/collection/#Collection-1-Survey/survey.csv), here in GitHub, so every change is recorded and anyone can read it.
* **The photos** stay in Google Photos or Drive, in one album or folder per unit, and each row links to its photos. Hundreds of boxes with two photos each would make the repository too large.

## Bring on a visit

* Phone, with the camera lens cleaned
* Painter's tape and a marker for IDs, and a soft pencil
* A flashlight, because the units are dimly lit
* Nitrile gloves
* A printed copy of the unit map, if one exists yet

## Still to decide

* Who surveys and who checks the rows: the archivist, an assistant, or both
* Whether the photos live in Google Photos or in Drive
* Whether AI drafts from the inside photos are good enough to keep, judged from the pilot
* What the second photo album shows, once it is described
