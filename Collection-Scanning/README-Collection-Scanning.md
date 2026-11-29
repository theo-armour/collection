# Collection Scanning

Draft method, 2026-11-28. Follows the [Collection Appraisal](https://theo-armour.github.io/collection/#Collection-Appraisal/README-Collection-Appraisal.md), to be revised with the archivist and with the scanning services.

Scanning is stage 6 of [Archiving a Family Collection](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/Archiving-a-Family-Collection.md). It applies to every survey row whose appraisal decision is "Keep and scan" or "Scan and release". Background on scanning standards is in [Digitization](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/Digitization.md), and on file formats in [Resources for Choosing Archival File Formats](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/Resources-for-Choosing-Archival-File-Formats.md).

## Decisions so far

* **Who scans:** mostly outside services, chosen by kind of material. The in-house work is preparing batches, handing them over, checking what comes back, and describing the results.
* **Quality:** each service's standard output, decided case by case. Each kind of material below has a short minimum, so that quotes can be compared and returned work can be checked.
* **What is captured at scan time:** depends on the kind of material, as set out below.
* **Where the files go:** several copies in independent places (Dropbox, Google Drive or Photos, local drives or a NAS, and Internet Archive for material cleared for public sharing). GitHub holds the descriptions and links, not the image files.

## How a batch moves

1. **Choose the batch.** A set of survey rows of one kind of material, going to one service.
2. **Prepare.** Photograph each box before it leaves. Remove staples, paper clips, and rubber bands where the service asks for it. Keep everything in its original order.
3. **Hand over.** Give the service a batch list of survey IDs and the file-naming rule: the survey ID, then a four-digit sequence, such as `U1-014-0001.tif`.
4. **Check the return.** Every box comes back, in its original order, undamaged. Tick each ID off the batch list.
5. **Check the files.** See "Quality check" below.
6. **Store.** Copy the files to every storage place, and record a checksum for each file so that silent corruption can be detected later.
7. **Describe.** AI drafts captions, dates, and descriptions from the scans, and a person checks them. Then the appraisal decision is carried out: the original goes back into storage, or is released.

## Loose papers and letters

The largest part of the collection by volume: banker's boxes and binder boxes of letters, financial records, and personal papers.

* **Service:** a document scanning service. Sheet feeders suit sound, single sheets. Thin, fragile, folded, or odd-sized papers need a flatbed or overhead scanner, and the service should say which it will use.
* **Minimum:** 300–400 ppi, color, as searchable PDF (text recognized by OCR). Both sides of any page with writing on the back.
* **Captured at scan time:** file names by survey ID only. Descriptions come later.
* **Take care with:** envelopes, which stay with their letters and are scanned with them. Handwritten letters, which OCR reads poorly; handwriting is transcribed later.

## Photographs, slides, and negatives

* **Service:** prints can go to a general photo scanning service. Slides and negatives need a specialist. Daguerreotypes and other cased images go only to a specialist, unopened and uncleaned.
* **Minimum:** prints at 600 ppi, saved as TIFF, with a JPEG copy for viewing. Slides and negatives at the service's highest standard resolution for film.
* **Captured at scan time:** the back of every print that has writing on it, and any notes on sleeves or envelopes, scanned or photographed with the image.
* **Take care with:** the order of prints in albums and envelopes, which is evidence of how the owner kept them.

## Scrapbooks and bound volumes

Family scrapbooks and albums, where captions must stay with the photos, and bound books that cannot go through a sheet feeder.

* **Service:** a service with an overhead scanner or camera and a book cradle, which images a volume without flattening or unbinding it.
* **Minimum:** each full page at 400–600 ppi, so that the layout and captions are recorded together.
* **Captured at scan time:** the whole page first. Close-ups of individual photos where the page image is not detailed enough. Captions are typed into the file's metadata, either by the service or later by AI with a person checking.
* **Take care with:** loose items tucked between pages, which are scanned where they were found and their position noted. Nothing is removed from a scrapbook or unbound without a separate decision.

## Oversized, audiovisual, art, and objects

* **Oversized drawings and maps:** a service with a large-format scanner or camera. Rolled items are not flattened by force.
* **Audio and video tapes:** a transfer service, and early, because tapes decay quickly. Audio as WAV, video as MP4, with the service's notes on condition.
* **Art:** photographed by a photographer with a color reference card in the frame, front and back, including any labels and inscriptions.
* **Objects:** photographed from several sides, or 3D scanned where shape matters. 3D files are kept in several formats, such as STL, OBJ, and glTF.
* **Captured at scan time:** the item's survey ID in every file name, and measurements.

## Quality check

Check every batch before the originals are released or returned to storage:

* The file count matches the item count, and no pages are missing.
* Backs are present where they were required.
* Text is readable, and the image is not cropped, skewed, or out of focus.
* Color looks true. Black-and-white material may be scanned in color.
* File names follow the rule, and the PDFs are searchable.

Open every file for the first batch from each service, and a sample of each later batch, such as every twentieth file. A batch that fails goes back to the service.

## Storage

* **Primary copy:** to be decided. Every other copy is made from it.
* **Copies:** Dropbox, Google Drive or Photos, and local drives or a NAS, which together meet the 3-2-1 rule (three copies, two kinds of media, one off-site).
* **Public copy:** Internet Archive, only for material cleared for open sharing.
* **In GitHub:** the survey sheet, descriptions, any transcribed text as Markdown, and links to the files.

## Still to decide

* Which service for each kind of material, and their quotes
* Whether staples and clips are removed in-house or by the service
* Which storage place holds the primary copy
* Whether the survey sheet gains columns for batch, service, date sent, and date returned
