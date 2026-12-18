# How Major Archives Use GitHub

*Who uses it, what for, and why they don't store their collections there.*

Prepared 2026-12-18. Companion to [permanent-hosting-options.md](https://theo-armour.github.io/collection/#Collection-0-Plan/Toward-an-Archive/permanent-hosting-options.md) and [how-major-archives-store-data.md](https://theo-armour.github.io/collection/#Collection-0-Plan/Toward-an-Archive/how-major-archives-store-data.md).

---

## The short version

Plenty of major archives and museums use GitHub, but almost never to hold their actual collections. They use it for two things:

1. **Software.** The tools they build to collect, check, and serve their archives.
2. **Catalog data.** Lists of what's in the collection: titles, creators, dates, and links. The images and recordings themselves live elsewhere.

That's the same split the hosting guide recommends for you: GitHub for the index, other services for the big files.

---

## Who uses it, and for what

### Software

| Organization | Repository | What it is |
|---|---|---|
| **Internet Archive** | [internetarchive/heritrix3](https://github.com/internetarchive/heritrix3) | Heritrix, the web crawler that collects pages for the Wayback Machine |
| **Internet Archive** | [internetarchive/openlibrary](https://github.com/internetarchive/openlibrary) | Open Library, "one webpage for every book ever published" |
| **Internet Archive** | [internetarchive/wayback-machine-webextension](https://github.com/internetarchive/wayback-machine-webextension) | The Wayback Machine browser extension |
| **Library of Congress** | [LibraryOfCongress/bagit-python](https://github.com/LibraryOfCongress/bagit-python) | Tools for **BagIt**, a standard way of packaging files with a checksum list so you can prove nothing changed |
| **UK National Archives** | [digital-preservation/droid](https://github.com/digital-preservation/droid) | **DROID**, which identifies file formats so archivists know what they're holding |
| **Software Heritage** | [SoftwareHeritage](https://github.com/SoftwareHeritage) | Read-only mirrors of its own code. Its main home is elsewhere. |

All of these were still being updated in December 2026.

### Catalog data (open data)

| Organization | Repository | Status |
|---|---|---|
| **The Met** | [metmuseum/openaccess](https://github.com/metmuseum/openaccess) | Actively updated |
| **MoMA** | [MuseumofModernArt/collection](https://github.com/MuseumofModernArt/collection) | Actively updated |
| **Tate** | [tategallery/collection](https://github.com/tategallery/collection) | Last updated 2021 |
| **Cooper Hewitt (Smithsonian)** | [cooperhewitt/collection](https://github.com/cooperhewitt/collection) | Last updated 2018 |
| **Smithsonian** | [Smithsonian/OpenAccess](https://github.com/Smithsonian/OpenAccess) | Archived (read-only) since 2021 |

These repositories hold spreadsheets or JSON files describing each work. They link to images hosted on the museums' own sites.

Notice that three of the five have stopped updating, yet they're **still online and still readable**. A GitHub repo that nobody touches keeps working. That's encouraging for a family archive whose keeper has moved on.

### Software Heritage: going the other way

Software Heritage, a nonprofit backed by UNESCO, doesn't really *use* GitHub. It **archives** it, copying public repositories so the code survives even if GitHub changes or disappears. If your archive's front door is a public GitHub repo, it will likely be preserved there too.

---

## Why they use GitHub

- **It's free and public.** There's no cost to publish open data or open-source code.
- **Full history.** Every change is recorded with a date and an author, which is an audit trail archivists love.
- **Copies spread on their own.** Anyone can "fork" (copy) a repo with one click, and every clone is a full backup.
- **Outside help.** Researchers and the public can spot errors in the catalog and suggest fixes.
- **Plain formats.** CSV, JSON, and Markdown are readable with almost any software, now and later.

## Why they *don't* put the collections there

- **Size limits.** GitHub blocks any file over **100 MB**, warns at 50 MB, and limits browser uploads to 25 MB. It recommends keeping each repository under **1 GB**, and strongly recommends under 5 GB. One archive of scanned photos or home videos blows past that.
- **Large-file add-on costs money.** Git LFS can store bigger files, but it has quotas and paid tiers. That's an ongoing cost, which is exactly what you want to avoid.
- **It's a company, not a library.** GitHub (owned by Microsoft) can change its terms or policies. It has no preservation mission or legal duty to keep your files.
- **Not built for media.** It's designed for text that changes, not for large, unchanging photos, audio, and video.

---

## What this means for your archive

Do what the museums do:

| Put on GitHub | Put elsewhere |
|---|---|
| A home page and README explaining the archive | Photos, scans, audio, video |
| A catalog (CSV or JSON) listing every item, with links | Anything over a few MB |
| Checksums for every file | Private material |
| Small text documents and notes | |
| Links to the copies on Internet Archive, Zenodo, and Permanent.org | |

This keeps the GitHub side small, free, and easy to browse, while the heavy material sits with organizations built to keep it.

---

## Sources

- GitHub: [About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github), [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- Repositories as linked above, with update status checked through the GitHub API on 2026-12-18.
