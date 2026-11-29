# Collection Scanning

Draft method, 2026-11-28. Stage 4 of the [Collection Plan](https://theo-armour.github.io/collection/#Collection-0-Plan/README-Collection-Plan.md). Follows [Collection Sorting](https://theo-armour.github.io/collection/#Collection-3-Sorting/README-Collection-Sorting.md), to be revised with the archivist and with the scanning services. Comes before [Collection Description](https://theo-armour.github.io/collection/#Collection-5-Describing/README-Collection-Describing.md).

Scanning is stage 4 of [Archiving a Family Collection](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/0-Archiving-a-Family-Collection.md). It applies to every bundle whose appraisal decision is "Keep and scan" or "Scan and release". Background on scanning standards is in [Digitization](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/4-Digitization.md), and on file formats in [Resources for Choosing Archival File Formats](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/7-Resources-for-Choosing-Archival-File-Formats.md).

## Decisions so far

* **Who scans:** outside services only, chosen by handling group. All scanning is done by a service. The project's own work is sorting, handing batches over, checking what comes back, and describing the results.
* **Quality:** each service's standard output, decided case by case. Each handling group below has a short minimum, so that quotes can be compared and returned work can be checked.
* **What is captured at scan time:** depends on the handling group, as set out below.
* **Sensitive records:** a vetted service only, with private storage. See below.
* **Published material:** listed, and scanned only selectively. See [Collection Sorting](https://theo-armour.github.io/collection/#Collection-3-Sorting/README-Collection-Sorting.md).
* **Where the files go:** several copies in independent places (Dropbox, Google Drive or Photos, local drives or a NAS, and Internet Archive for material cleared for public sharing). GitHub holds the descriptions and links, not the image files.

## How a batch moves

1. **Make up the batch.** Bundles of one handling group, going to one service, chosen from the sorting log. Record the batch ID in the log, and add a row to [batches.csv](https://theo-armour.github.io/collection/#Collection-4-Scanning/batches.csv): batch ID (such as `B-001`), service, group, bundle and item counts, dates sent and returned, files received, quality-check result and who checked it, and cost.
2. **Prepare.** Remove staples, paper clips, and rubber bands where the service asks for it. Keep the items within each bundle in order.
3. **Hand over.** Give the service a batch list of bundle IDs and the file-naming rule: the bundle ID, then a four-digit sequence, such as `U1-014-03-0001.tif`.
4. **Check the return.** Every bundle comes back, in order, undamaged. Tick each ID off the batch list.
5. **Check the files.** See "Quality check" below.
6. **Store.** Copy the files to every storage place, and record a checksum for each file so that silent corruption can be detected later.
7. **Describe.** AI drafts captions, dates, and descriptions from the scans, and a person checks them.
8. **Carry out the appraisal decision.** The bundle goes back to its separation sheet in its original box, or is released.

## The nine handling groups

The groups and their codes are defined in [Collection Sorting](https://theo-armour.github.io/collection/#Collection-3-Sorting/README-Collection-Sorting.md).

### 1. Sound single sheets (`sheets`)

The bulk of the collection: business documents, financial records, forms, certificates, legal and property records, and typed letters.

* **Service:** a document scanning service with a sheet feeder.
* **Minimum:** 300–400 ppi, color, as searchable PDF (text recognized by OCR). Both sides of any page with writing on the back.
* **Captured at scan time:** file names by bundle ID only. Descriptions come later.

### 2. Fragile or odd-sized (`fragile`)

Clippings, postcards, business cards, faxes, onionskin and folded letters, and small notes.

* **Service:** a service that scans on a flatbed or overhead scanner, never a sheet feeder.
* **Minimum:** 400 ppi, color. Both sides of postcards and business cards.
* **Captured at scan time:** file names by bundle ID. Envelopes are scanned with their letters.
* **Take care with:** newspaper clippings, which are acidic and brittle. Handwriting, which OCR reads poorly and is transcribed later.

**Thermal paper and other fading copies.** Thermal faxes and receipts, Thermofax copies, and ditto copies fade or darken until the text is lost. How to recognize and store them is in [Collection Sorting](https://theo-armour.github.io/collection/#Collection-3-Sorting/README-Collection-Sorting.md). To scan them:

* Early, as a small batch of their own, by a service that scans on a flatbed. Never in a sheet feeder, which jams on curled sheets and rubs the coating.
* 400 ppi, in color or grayscale, never black-and-white, which drops faint gray text.
* The master is left unretouched. A contrast-enhanced copy is made for reading faded sheets.
* Badly faded sheets can go to a specialist for infrared or ultraviolet imaging, which sometimes recovers faint text.
* Afterwards, the scan is the record. The original is kept cool and dark, or released, according to its appraisal decision.

### 3. Bound (`bound`)

Notebooks, scrapbooks, albums of papers, and the published items selected for scanning.

* **Service:** a service with an overhead scanner or camera and a book cradle, which images a volume without flattening or unbinding it.
* **Minimum:** each full page at 400–600 ppi, so that layout, handwriting, and captions are recorded together.
* **Captured at scan time:** the whole page first. For scrapbooks, close-ups of individual photos where the page image is not detailed enough, and captions typed into the file's metadata, either by the service or later by AI with a person checking.
* **Take care with:** loose items tucked between pages, which are scanned where they were found and their position noted. Nothing is removed from a scrapbook or unbound without a separate decision.

**Scanning methods.** Non-destructive scanning places the volume face-up in a V-shaped cradle, opened only 120–180 degrees, and captures each page from above. It is the method for anything that matters as an object. Destructive scanning cuts off the spine and feeds the loose pages through a sheet feeder. It is cheap, but the book is gone afterwards, so it suits only a common printed book that would otherwise be recycled.

**Kinds of service,** as found in November 2026:

| Kind | Examples | Fits |
|---|---|---|
| Family and consumer | [EverPresent](https://everpresent.com/photos-to-digital/scrapbook-scanning/): scrapbooks, albums, journals, and handmade books, by mail anywhere in the U.S. | Family scrapbooks and albums |
| Commercial imaging firms | [Crowley Company](https://thecrowleycompany.com/digitization-services/book-large-format-scanning-services/), [Reynolds](https://reynolds-nextjs.vercel.app/document-solutions/scanning/books), [Microform](https://microform.digital/heritage/bound-volume-collections/non-destructive-and-destructive-book-scanning), [MetaSource](https://www.metasource.com/document-scanning-services/books): overhead and V-cradle scanning, mostly for institutions and businesses | Long runs of ledgers, journals, and bound records |
| Preservation nonprofit | [NEDCC](https://nedcc.org/imaging-services/overview) (Northeast Document Conservation Center): rare, fragile, and oversized material to FADGI standards. Serves private and family collections, quoted per project | Fragile or important volumes, especially those that may also need conservation |
| Internet Archive | [Internet Archive Digitization Services](https://digitization.archive.org/pricing/): non-destructive scanning with a published rate card | Published books cleared for public sharing |

Internet Archive's published rates: $3.50 setup per item, and bound pages at $0.16 each as JPEG 2000 or $0.29 each as TIFF. A 200-page book as TIFF comes to about $62. Scrapbooks, pamphlets, and loose material are priced specially. Its model is built around institutional partners and putting items online at archive.org, so ask whether it takes individual clients and whether items can stay private.

**Before scanning a published book,** check whether it is already online at Internet Archive, HathiTrust, or Google Books. If it is, list the copy and scan only its annotations or inscriptions.

### 4. Oversized (`oversized`)

Architectural drawings and plans, maps, full newspapers, and posters.

* **Service:** a service with a large-format scanner or camera.
* **Minimum:** the service's standard for large-format work, with a scale reference for drawings.
* **Take care with:** rolled items, which are not flattened by force. Blueprints and drawings on tracing paper, which fade and tear easily.

### 5. Photographic (`photo`)

Prints, photo albums, slides, negatives, and cased images. Each kind may go to a different specialist.

* **Service:** prints and albums to a photo scanning service. Slides and negatives to a film specialist. Daguerreotypes and other cased images to a specialist only, unopened and uncleaned.
* **Minimum:** prints at 600 ppi, saved as TIFF, with a JPEG copy for viewing. Slides and negatives at the service's highest standard resolution for film.
* **Captured at scan time:** the back of every print that has writing on it, and any notes on sleeves, envelopes, or album pages, scanned or photographed with the image.
* **Take care with:** the order of prints in albums and envelopes, which is evidence of how the owner kept them.

**35 mm slides in detail.** A 35 mm frame is 36 × 24 mm. Sizes for one slide as an uncompressed TIFF:

| Resolution | Pixels | 8 bits per channel | 16 bits per channel |
|---|---|---|---|
| 2,000 ppi | 2,835 × 1,890 | 16 MB | 32 MB |
| 3,000 ppi | 4,252 × 2,835 | 36 MB | 72 MB |
| 4,000 ppi | 5,669 × 3,780 | 64 MB | 128 MB |

A common archival master is 4,000 ppi at 8 bits per channel: about 64 MB, or roughly 15 slides per gigabyte. Choices to settle with the service:

* **Scanning method:** a dedicated film scanner (high quality, slow), a flatbed with a film adapter (often only about 2,000 ppi in practice, whatever the setting says), camera scanning with a macro lens over a light source (fast and high quality), or a bulk slide feeder (cheap, uneven, and can jam on old mounts).
* **Bit depth:** 16 bits per channel doubles the size but leaves more room to correct faded color, such as old Ektachrome turned magenta.
* **Dust and scratch removal:** infrared cleaning ("ICE") saves retouching but fails on Kodachrome and black-and-white film. Ask for a master without cleanup, with a cleaned copy alongside it if wanted.
* **Color restoration:** done on a copy, never on the master.
* **Cropping:** the full frame or slightly beyond it, never into the picture.
* **The mount:** both sides photographed or scanned, because mounts often carry handwritten notes and the lab's processing date.
* **Order:** the tray or box and slot number recorded with each file.
* **Delivery:** many consumer services deliver JPEG only, at 2,000–3,000 ppi, and charge extra for TIFF. Check this in every quote.

**JPEG proofs, then selective TIFF.** The proposed way to send all slides and negatives out while paying for TIFF only where it is worth it:

1. The service scans every slide once, at full resolution, and keeps the full scan data.
2. It delivers JPEGs of everything.
3. The JPEGs are downloaded and reviewed locally. AI flags blurry frames, near-duplicates, and likely treasures, and a person makes the final choice.
4. The service exports TIFFs of the chosen images from the scan data it kept, without rescanning, and returns the slides.

This works because a JPEG and a TIFF are two ways of saving the same scan. Several services already scan everything and let customers delete unwanted images online before paying (ScanCafe, GoPhoto, Larsen Digital, and DigMyPics, as reported in 2026). Choosing TIFF image by image is an extension of that, to be arranged with each service. Smaller professional labs are often more flexible than the large consumer services.

Prices as listed in November 2026, to be confirmed:

* ScanCafe: about $0.48 per scan, plus about $0.20 for 4,000 ppi slides and about $0.30 for an edited TIFF
* ScanMyPhotos: about $0.65 per slide at 2,000 ppi and $0.85–0.95 at 4,000 ppi, with no TIFF price listed
* Archivalworks: about $1.49 per slide, with uncompressed TIFF included

At ScanCafe's rate, TIFF for 10,000 slides adds about $3,000, and TIFF for the best 20% adds about $600.

Questions for each service:

1. Are the JPEG proofs at full resolution, from the same scan that would produce the TIFF?
2. Can TIFFs be exported later from the original scan data, not converted from the JPEGs? A TIFF made from a JPEG is only a larger JPEG.
3. How long are the scan data and the slides kept after the proofs are delivered?
4. Can the TIFF be unedited (no cleanup or color correction), or both unedited and edited?
5. Is TIFF priced per image?
6. Is 16 bits per channel available, and what scanning method is used?
7. Do the slides come back in their original trays and order, with the order recorded in the file names?

These questions are drafted as a message to services in [Scanning Service Inquiry](https://theo-armour.github.io/collection/#Collection-4-Scanning/2026-11-28-scanning-service-inquiry.md).

### 6. Audio and video (`av`)

Audio cassettes, reel-to-reel tape, VHS, and film reels.

* **Service:** a transfer service, early, because tape decays. Film reels go to a film specialist rather than a tape service.
* **Minimum:** audio as WAV, video as MP4, with the service's notes on the condition of each carrier.
* **Captured at transfer time:** a photo of each carrier and its case, including any labels.

### 7. Digital carriers (`digital`)

Floppy disks, Zip disks, CDs, DVDs, hard drives, and old computers. These are copied, not scanned.

* **Service:** a data-recovery or digital-archiving service, as the first batch of all.
* **Minimum:** a complete copy of each disk (a disk image) as well as the files on it, and a list of what could not be read.
* **Captured beforehand:** a photo of each carrier and its label, taken during sorting.

### 8. Art and objects (`art-object`)

Paintings, drawings, prints, sculpture, memorabilia, artifacts, and furniture.

* **Service:** a photographer, or a 3D scanning service where shape matters.
* **Minimum:** photographed with a color reference card in the frame, front and back, including any labels and inscriptions. Objects from several sides. 3D files kept in several formats, such as STL, OBJ, and glTF.
* **Captured at the time:** the item's ID in every file name, and its measurements.

**Large paintings.**

* **Method by size:** a 48 × 36-inch painting at 300 pixels per inch is about 14,400 × 10,800 pixels, or 155 megapixels, beyond a single shot from most cameras. The options are a single shot with a 50–100+ megapixel camera for viewing and modest prints, tiled capture stitched into one image, or a large-format art scanner where a service has one.
* **Lighting:** cross-polarized light to remove glare from varnish and thick paint. One or two raking-light shots, lit from a low angle, to record brushwork, cracks, and repairs. A color card in every shot.
* **On site:** large paintings are not moved. The photographer works at the art storage facility, with space to light a large canvas.
* **Glazing:** glass or acrylic is removed first by a framer or art handler, not photographed through.
* **The back and the frame:** gallery labels, exhibition stickers, stamps, stretcher marks, and inscriptions are often the best evidence of where a painting came from. The back is photographed, and the frame on its own if it is notable.

**Etchings and other prints** (engravings, lithographs, and similar).

* **Resolution:** at least 600 ppi, so that fine etched lines are sharp.
* **The whole sheet:** unframed and unmatted by a framer, so the margins are captured. They usually hold the pencil signature, the edition number (such as "12/50"), the plate mark pressed into the paper, and sometimes a blind stamp, an embossed mark with no ink.
* **Raking light:** one shot to show the plate mark and blind stamps, which a flat image misses.
* **Transmitted light,** optionally, to show the paper's watermark, which helps with dating and authentication.
* **The back:** collectors' stamps, gallery labels, and inscriptions.
* **Method:** a fine-art flatbed or copy-stand camera for small and medium prints, the photographer for large ones.
* **Condition:** old mats and backing boards are often acidic, and cause browning ("mat burn") and brown spots ("foxing"). Unframing is the moment to rehouse prints in acid-free mats, and to show a conservator any badly affected print.

**In practice,** one fine-art photographer can handle both, at the art storage, with a framer or art handler to unframe and reframe. It is also the moment to document condition for insurance and to update the appraisal of the art.

**Small objects** (objets d'art such as netsuke, enamel boxes, watches, lighters, and silver).

For all of them:

* **Standard views:** front, back, both sides, top, and underside, plus open and closed for boxes.
* **Marks in close-up:** signatures, hallmarks, maker's marks, serial numbers, and inscriptions, which identify and date an object and often carry the family story.
* **Focus stacking:** several frames at different focus points, merged so the whole object is sharp.
* **Diffused light** from a light tent or large soft lights, so metal, enamel, and glass show no hot spots or reflections.
* **A scale bar and color card** in the first shot, and measurements and weight in the record.
* **An ID tag** tied loosely or on a card beside the object, never stuck to it, shown in the first shot.
* **No cleaning or polishing,** which removes patina and can lower value. Cleaning is a conservator's decision.
* **Paperwork kept with the object:** original boxes, receipts, and certificates, photographed with it.

By kind:

* **Netsuke:** carved all the way round, so a full set of views, and suited to photogrammetry on a turntable for 3D models. The carver's signature (*mei*) and the cord holes (*himotoshi*) are usually on the underside and need close-ups. The material (ivory, boxwood, lacquer) is recorded, because federal and California law restrict selling ivory, which affects any decision to find a new home. That is a question for the appraiser.
* **Enamel boxes,** such as Battersea: diffused or cross-polarized light so the painted scenes are not hidden by glare. The lid, the inside of the lid (often a picture or mirror), and the base are all photographed, with close-ups of chips, cracks, and the hinge. "Battersea" is often used loosely for English enamel boxes from Bilston, Birmingham, and elsewhere, and for later reproductions, so the photos need enough detail for an appraiser to tell.
* **Watches, lighters, and silver:** a light tent, and a polarizer to see through a watch crystal to the dial. Case backs are photographed for hallmarks (on gold and silver, often giving maker, place, and year), serial numbers, and engraved inscriptions. A watch movement is opened only by a watchmaker, as part of an appraisal or service. 3D scanning does not work on shiny objects without a coating, which is not acceptable for valuable pieces, so these are photographed only.

**In practice,** the 2024 photographer proposal counted about a hundred minor items. That suits one or two sessions with a still-life or product photographer, who sets up a light tent and photographs object after object, keeping the cost per object low. Photogrammetry can follow for the netsuke if 3D models are wanted.

### 9. Existing scans (`existing-scans`)

Material already scanned, such as by Shoebox.

* **Work:** gather the files into storage, name them by bundle ID where the originals can be matched, and check them against the minimum for their group. Rescan only where the old scans fall short.

## Which service for each source type

Each entry in [Types of Sources](https://theo-armour.github.io/collection/#Collection-1-Survey/source-material-types.md), matched to the kind of service it needs. Group codes are from [Collection Sorting](https://theo-armour.github.io/collection/#Collection-3-Sorting/README-Collection-Sorting.md).

### Needs a specialty service

| Source type | Group | Why it is special | Kind of service |
|---|---|---|---|
| Paintings, prints, mixed media | `art-object` | Glare, texture, works under glass, true color | Fine-art reproduction photographer, with a color card, cross-polarized light, and raking light for texture |
| Drawings | `art-object` | Often oversized, fragile, or framed | Fine-art photographer, or large-format scanning |
| Sculptures, artifacts, memorabilia, physical objects | `art-object` | Three-dimensional. Small objects such as lighters, watches, and netsukes need close-up photography | Object photographer, or photogrammetry and 3D scanning where shape matters |
| Furniture | `art-object` | Large, and photographed in place | Photographer, possibly with 3D capture |
| Audio recordings | `av` | Many carriers: cassette, microcassette, reel-to-reel, vinyl, perhaps lacquer discs. Old reel tape may need baking before it can be played | Audio transfer specialist |
| Video recordings | `av` | VHS, Betamax, Hi8, MiniDV, and others, each needing its own machine | Video transfer service |
| Home movies on film (8 mm, Super 8, 16 mm), if any | `av` | Film is scanned frame by frame, not played like tape | Motion-picture film scanning specialist |
| Photos, slides, negatives | `photo` | Cellulose nitrate negatives, from before about 1950, are a fire risk. Acetate film that smells of vinegar is deteriorating | Photo or film specialist. Nitrate needs special handling and shipping |
| Architectural drawings and plans | `oversized` | Rolled. Blueprints and diazo prints fade. Tracing paper, vellum, and linen tear easily | Large-format scanning, and a conservator to flatten tightly rolled sheets |
| Maps | `oversized` | Oversized, often folded | Large-format scanning |
| Newspapers (full sheets) | `oversized` | Oversized and brittle | Large-format or newspaper digitization service. Check first whether the paper is already on microfilm or online |
| Books, notebooks, magazines, publications | `bound` | Bound | Overhead V-cradle book scanning. See section 3 |
| Faxes | `fragile` | Thermal paper fades | Flatbed service, early. See section 2 |
| Certificates, legal and property records | `sheets` or `fragile` | Some are oversized, carry wax seals, ribbons, or embossing, or are on parchment, as old deeds often are | Flatbed with care. Preservation imaging, such as NEDCC, for parchment |
| Medical records | `photo` or `sheets` | May include X-ray films, which are large transparent film, not paper. Sensitive | Film specialist that scans by transmitted light, vetted for confidentiality |
| Microfilm and microfiche | `photo` | Reels of 16 mm or 35 mm film, or flat fiche cards, with tiny images that need magnification. Older acetate film can develop vinegar syndrome | Microfilm scanning service with dedicated reel and fiche scanners. Check first whether the same records are already digitized |

### Ordinary document or photo services

Articles and clippings (flatbed if brittle), business cards, business documents, financial records, forms, ID documents, taxes, insurance documents, instructions, manuals, letters and cards, papers, and postcards. Sensitive items still go to the vetted service.

### Digital capture, not scanning

| Source type | What is needed |
|---|---|
| Data, databases, spreadsheets, presentations, source code, software | If on old disks, a data-recovery or digital-archiving service copies the disks (group `digital`). Old file formats may then need converting, and software may need emulation |
| Emails | Exports from the services that hold them, such as Google Groups and groups.io |
| Websites | Web archiving, such as Webrecorder or the Wayback Machine's "Save Page Now", including the sites still on Dreamhost and Bluehost |
| Social media, text messages, chat logs | Platform exports and phone-backup tools |
| 3D models | Already digital. Kept in several formats |
| Scans | Group `existing-scans`. Gathered and checked |

### Possibly in the boxes, not yet on the list

Home movies on film, vinyl records, X-ray films, and glass-plate negatives. Each needs its own specialist if found.

## Sensitive records

Medical records, ID documents, tax, insurance, financial, and legal records, and other people's private letters, whatever their handling group.

* **Service:** only a service that signs a confidentiality agreement.
* **Storage:** private copies only. Never on Internet Archive or in this public repository.
* **Description:** in general terms only, such as "financial records, 1985", without names, numbers, or amounts.

## Image file formats

### TIFF, the default master

TIFF is a container with many options, so "TIFF" alone is not a specification. Ask every service for:

> Baseline TIFF, one image per file, RGB at 8 or 16 bits per channel, uncompressed or LZW/ZIP lossless, embedded color profile, no layers, no JPEG compression.

* **Compression:** uncompressed is the most conservative. LZW or ZIP is lossless and usually saves 30–50%, less on grainy film. JPEG compression inside a TIFF is lossy, even though the file still ends in `.tif`.
* **Color profile:** Adobe RGB or sRGB, embedded, so colors display consistently.
* **Metadata:** captions, dates, and IDs can be embedded as XMP.
* **Variants not needed here:** multi-page TIFF, layered Photoshop TIFF, and BigTIFF (for files over 4 GB). GeoTIFF adds map coordinates and may matter later for maps, but not at scan time.

### DNG, for camera scanning

DNG (Digital Negative) is Adobe's openly published format for raw camera data: the sensor readings before color, white balance, and sharpening are applied. It keeps the most information a camera scan can give, so color and exposure can be reworked later without rescanning. But it is not a finished image: it has to be developed in software, and programs render it slightly differently. A DNG is about 25–30 MB from a 24-megapixel camera.

**Use:** accepted alongside a TIFF from any service that scans with a camera. Never on its own.

### JPEG 2000

JPEG 2000 (ISO/IEC 15444, files ending `.jp2`) stores a finished image, like TIFF, with compression that can be lossless or lossy. Lossless files are about half the size of uncompressed TIFF, and the format holds several resolutions at once for smooth zooming online. The Library of Congress uses it for many digitized collections, and Internet Archive stores scanned pages as JP2. Everyday software barely supports it, and a master must be specified as lossless, because a lossy JP2 looks the same at a glance.

**Use:** a space-saving format for public copies, such as scanned pages uploaded to Internet Archive, which makes its own JP2 versions of them. Not the master.

### Viewing copies

A JPEG for each image and a searchable PDF for each document, about 3 MB per slide. These are the copies to share, and to store where space is charged by the gigabyte.

## Quality check

Check every batch before the originals go back to storage or are released:

* The file count matches the item count, and no pages are missing.
* Backs are present where they were required.
* Text is readable, and the image is not cropped, skewed, or out of focus.
* Color looks true. Black-and-white material may be scanned in color.
* File names follow the rule, and the PDFs are searchable.
* TIFFs match the specification above and pass a validator such as JHOVE.

Open every file for the first batch from each service, and a sample of each later batch, such as every twentieth file. A batch that fails goes back to the service.

## Storage

Where the files are kept, and how they are checked over time, is set out in [Preserving the Files](https://theo-armour.github.io/collection/#Collection-7-Preserving-Files/README-Collection-Preserving-Files.md).

## Still to decide

* Which service for each handling group, and their quotes
* Which service is vetted for sensitive records
* Whether staples and clips are removed during sorting or by the service
