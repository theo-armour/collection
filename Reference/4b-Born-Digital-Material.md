# Born-Digital Material

Born-digital material was created on a computer, not on paper: files on old hard disks, websites, and source code. It does not need scanning, but it needs capturing, because disks fail, hosting lapses, and accounts close. These sources cover copying old disks, finding duplicate files, saving websites, and archiving code. For the first steps with personal digital files, see the Library of Congress section of [Processing Guidelines](1-Processing-Guidelines.md). This collection's plan for this material is in the Born-digital material section of the [Collection Plan](https://theo-armour.github.io/collection/#Collection-0-Plan/README-Collection-Plan.md).

## Disk Imaging

* [University of Michigan Library: Disk Imaging for Preservation, Part 1](https://blogs.lib.umich.edu/bits-and-pieces/disk-imaging-preservation-part-1)
* [University of Michigan Library: Adapting the Disk Imaging Workflow](https://blogs.lib.umich.edu/bits-and-pieces/adapting-disk-imaging-workflow)

**What it is.** Two posts from the University of Michigan Library's blog on processing born-digital collections. A disk image is a bit-by-bit copy of a whole storage device, made into a single file. The library's workflow first labels and photographs each disk, then images it, then checks the copy against a checksum. Imaging with checksum verification is the baseline for old media that may fail.

**Why it matters here.** The old hard disks, at home and in the storage units, are copied whole before anything else is done with them. An image keeps everything on the disk, so nothing is lost if the disk stops working the next time it is plugged in. It is a job for a data-recovery or digital-archiving service.

## Finding Duplicate Files

* [University at Buffalo Libraries: Digital Preservation](https://research.lib.buffalo.edu/digitalpreservation)

**What it is.** A University at Buffalo Libraries guide to processing digital collections. It explains that identical files produce the same checksum, so duplicates can be found by comparing checksums rather than file names or dates. Its method makes a list of every file and its checksum with DROID, a free file-identification tool, sorts the list in a spreadsheet, and moves duplicates to a separate folder.

**Why it matters here.** Decades of backups mean the same files appear on many disks, under different names and in different folders. Comparing checksums finds the copies wherever they sit. The checksums are the same ones made for fixity in [Archiving Terminology](Archiving-Terminology.md), so the duplicate check costs little extra. Moving duplicates aside, rather than deleting them at once, leaves room for the archivist to check.

## Saving Web Pages: the Wayback Machine

* [Internet Archive Help: Save Pages in the Wayback Machine](https://help.archive.org/help/save-pages-in-the-wayback-machine/)
* [Internet Archive Blog: Save Page Now is new and improved (2019)](https://blog.archive.org/2019/10/23/the-wayback-machines-save-page-now-is-new-and-improved/)
* [Archive-It](https://www.archive-it.org/)

**What it is.** The Wayback Machine's Save Page Now captures a single web page on request, with its images and style sheets, and adds it to the public archive. The help page says it does not crawl a whole site, and points to Archive-It for that. The 2019 blog post describes an option to also save the pages a page links to, one step away. Archive-It is the Internet Archive's paid web-archiving service, used by more than 1,200 organizations such as universities, libraries, and governments.

**Why it matters here.** Save Page Now is free and quick, and suits key pages: a home page, an about page, a page about to change. A capture is public, so it suits only public sites. Archive-It is built for institutions; a family collection is more likely to use the tools below for whole sites.

## Recording Whole Sites: Webrecorder

* [Webrecorder: Developer Tools](https://webrecorder.net/developer-tools)
* [ArchiveWeb.page](https://archiveweb.page/)
* [ReplayWeb.page](https://replayweb.page/)
* [WACZ format specification](https://specs.webrecorder.net/wacz/latest/)

**What it is.** Webrecorder makes free, open-source tools for archiving websites. ArchiveWeb.page is a Chrome extension that records pages as they are browsed, including interactive parts. ReplayWeb.page plays the recordings back in a browser, with no server. Recordings are saved as WACZ files (Web Archive Collection Zipped), a single file per collection.

**Why it matters here.** The sites built over the decades, including those still on Dreamhost and Bluehost, can be recorded before their hosting is closed. A WACZ file is kept with the other digital files, under the same copies and checks as the scans, and can be opened offline long after the site is gone.

## Archiving Code: Software Heritage

* [Wikipedia: Software Heritage](https://en.wikipedia.org/wiki/Software_Heritage)
* [GitHub Archive Program: Partners](https://archiveprogram.github.com/partners)
* [Software Heritage Archive](https://archive.softwareheritage.org/)

**What it is.** Software Heritage is a nonprofit initiative launched by Inria, a French research institute, in collaboration with UNESCO. It collects and preserves publicly available source code, including code from GitHub. Its archive can be searched to see whether a repository is held. The Software Heritage site itself refused the automated check when this page was written, so details of how to request an archive are not given here.

**Why it matters here.** Public repositories on GitHub may already be held by Software Heritage, independently of GitHub. Searching its archive for each account shows what is covered and what is missing.

## The GitHub Arctic Code Vault

* [GitHub Archive Program: Arctic Code Vault](https://archiveprogram.github.com/arctic-vault/)

**What it is.** In 2020 GitHub stored a snapshot of active public repositories, taken on 2020-02-02, on film reels in the Arctic World Archive, a vault in a former coal mine in Svalbard. It covers about 21 TB of code on 186 reels. Not every repository was included, and the public cannot access the stored copies.

**Why it matters here.** Repositories active in early 2020 may have a copy in the vault, but it is a one-time snapshot for the very long term, not a working backup. It does not replace the collection's own copies, or Software Heritage.

## How they fit together

For old disks: image each disk through a service, then find duplicates by checksum, then appraise what is left. For websites: Save Page Now for key public pages, Webrecorder for whole sites, kept as WACZ files. For code: check Software Heritage for each public repository; the Arctic Code Vault is a bonus, not a plan. Everything captured then joins the scans under [Resources for Choosing Archival File Formats](7-Resources-for-Choosing-Archival-File-Formats.md) and the copies-and-checks routine of stage 7.
