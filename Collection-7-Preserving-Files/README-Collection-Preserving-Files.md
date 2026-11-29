# Preserving the Files

Draft method, 2026-11-28. Stage 7 of the [Collection Plan](https://theo-armour.github.io/collection/#Collection-0-Plan/README-Collection-Plan.md). Follows [Preserving the Originals](https://theo-armour.github.io/collection/#Collection-6-Preserving-Originals/README-Collection-Preserving-Originals.md) and comes before [Access and Succession](https://theo-armour.github.io/collection/#Collection-8-Access/README-Collection-Access.md), to be revised with the archivist.

Once the originals are released, the files are the collection. This stage keeps them safe, unchanged, and readable for decades. It starts with the first batch that comes back from a service, not after scanning is finished. Format guidance is in [Resources for Choosing Archival File Formats](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/7-Resources-for-Choosing-Archival-File-Formats.md), and the file formats for scans are set out in [Collection Scanning](https://theo-armour.github.io/collection/#Collection-4-Scanning/README-Collection-Scanning.md).

## Where the files live

* **Primary copy:** to be decided. Every other copy is made from it.
* **Copies:** Dropbox, Google Drive or Photos, and local drives or a NAS, which together meet the 3-2-1 rule: three copies, on two kinds of media, with one off-site.
* **Public copy:** Internet Archive, only for material cleared for open sharing.
* **Long-term copy:** Permanent.org, for selected files and viewing copies. At about $10 per GB, it does not suit every master.
* **In GitHub:** the survey sheet, the sorting log, the batch records, descriptions, any transcribed text as Markdown, and links to the files. Scans are not stored in GitHub.

The services are compared in [Repositories and Access](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/8-Repositories-and-Access.md).

## Method

1. **Copy each batch on arrival.** When a batch passes its quality check, copy it to the primary copy and then to each of the other copies. Record the date in [batches.csv](https://theo-armour.github.io/collection/#Collection-4-Scanning/batches.csv).
2. **Make checksums.** Create a checksum for every file when it arrives, and keep the list with the files. A checksum shows whether a file has changed or been damaged since. This is called fixity; see [Archiving Terminology](https://theo-armour.github.io/collection/#Notes-to-the-Reader/Reference/Archiving-Terminology.md).
3. **Keep masters unchanged.** Preservation masters are never edited. Cropped, corrected, or restored versions are saved as new files and labeled as such, with the tool and date recorded.
4. **Keep open formats.** TIFF for image masters, PDF/A for documents, WAV for audio, MP4 for video, and plain text, Markdown, and CSV for records.
5. **Check every year.** Compare the checksums in every copy, and replace any copy that fails from a good one.
6. **Move every three to five years.** Copy everything to new storage before drives or services age out.
7. **Keep sensitive files private.** Sensitive records stay in the private copies only, never in the public copy or in this repository.

## Still to decide

* Which storage place holds the primary copy
* Which tool makes and checks the checksums
* Who runs the yearly check
* How much storage the collection needs, measured from the pilot in gigabytes per box
