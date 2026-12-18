# How the Big Archives Keep Things Safe

*What major archiving organizations use beyond their own servers, and what a family archive can learn from them.*

Prepared 2026-12-18. Companion to [permanent-hosting-options.md](https://theo-armour.github.io/collection/#Collection-0-Plan/Toward-an-Archive/permanent-hosting-options.md).

---

## The short version

No serious archive trusts a single building, company, or technology. They all follow the same three rules:

1. **Many copies.** Usually three or more.
2. **Different places.** Different cities, countries, sometimes continents.
3. **Different media.** Spinning disk, tape, film, paper, and the cloud. A flaw in one won't hit the others.

---

## Who does what

| Organization | Beyond its own servers | Verified? |
|---|---|---|
| **Internet Archive** | Physical archive of books, film, and records in Richmond, California. Past Wayback Machine mirror at the Bibliotheca Alexandrina, Egypt. | ✅ |
| **UK National Archives** | Preservica's managed cloud digital preservation service (since 2023). | ✅ |
| **Library of Congress** | Multiple copies on tape and disk at more than one site, including the Packard Campus in Culpeper, Virginia, for audio-visual material. | ✅ (partial, see note) |
| **University libraries** | Shared networks where members hold each other's copies: LOCKSS, CLOCKSS, MetaArchive, APTrust, Chronopolis. | ✅ |
| **GitHub, Vatican Library, national governments** | Arctic World Archive in Svalbard, on special film. | ✅ |
| **Many libraries and archives** | Microfilm. | Well established |
| **Research labs** | Glass (Microsoft Project Silica) and DNA storage. | Experimental |

---

## The details

### Internet Archive
- Keeps a **Physical Archive** in Richmond, California, holding millions of donated items: books, magazines, film, records, VHS tapes, and more. Many of these are the originals behind its scans.
- A copy of the Wayback Machine was placed at the **Bibliotheca Alexandrina** in Egypt around 2002 and refreshed in 2006. That mirror has since stopped working, a useful reminder that even mirrors need upkeep.
- A volunteer project (INTERNETARCHIVE.BAK) tried to spread backups across volunteers' computers around 2015, but was abandoned.

**Lesson:** Even the world's best-known digital archive keeps physical originals and has struggled to maintain outside copies.

### UK National Archives
- Has worked with **Preservica**, a commercial digital preservation company, since 2001.
- In 2023 it moved from running Preservica's software in-house to Preservica's **fully managed cloud service**.
- Preservica's customers also include many other government and university archives.

**Lesson:** Big institutions happily pay a specialist to manage preservation. Permanent.org plays a similar role for families.

### Library of Congress
- Runs its own large storage system with copies on both **disk and tape**, spread across more than one site.
- Its **Packard Campus for Audio Visual Conservation** in Culpeper, Virginia, handles film, video, and sound.
- It hosts a yearly meeting, *Designing Storage Architectures for Digital Collections*, where archives compare notes.

**Note:** An earlier summary said the Library uses AWS for some collections. I couldn't confirm that from the Library's own pages, so I've left it out.

### University library networks
These are co-ops where each member keeps copies of the others' collections:
- **LOCKSS** ("Lots Of Copies Keep Stuff Safe") from Stanford. Each library runs a box that holds copies and checks them against the other boxes.
- **CLOCKSS** ("Controlled LOCKSS"). A dark archive of scholarly journals, released only if a publisher disappears.
- **MetaArchive**, **APTrust**, and **Chronopolis**. Similar shared networks run by groups of universities.

**Lesson:** Copies held by *different organizations* protect against one organization failing. That's why the hosting guide spreads your archive across Internet Archive, Zenodo, and Permanent.org.

### Arctic World Archive (Svalbard, Norway)
- A vault in a former coal mine deep in the Arctic permafrost, near the Global Seed Vault.
- Data is written as tiny barcodes on **piqlFilm**, a special photographic film. It's offline, needs no power, and is rated to last **500 to 2,000 years**.
- Depositors include **GitHub** (21 TB of public code in 2020, on 186 reels), the **Vatican Library** (Dante's *Divine Comedy*), the **National Museum of Norway** (*The Scream*), and the governments of **Brazil, Mexico, and Norway**.

**Lesson:** For the truly irreplaceable, an offline, analog-style copy beats anything that needs electricity and a company to keep running.

### Microfilm
- Still widely used by libraries, newspapers, and records offices.
- Properly stored, it lasts for centuries and can be read with **just a light and a magnifier**. No software, no file formats, no passwords.

**Lesson:** For a few key documents (family tree, letters, the "map" of where everything is), **acid-free paper or microfilm** is a perfectly serious preservation choice.

### Experimental: glass and DNA
- **Microsoft Project Silica** writes data into quartz glass with lasers. Microsoft says it could last 10,000 years. As of 2026 it's still research, not a product you can buy.
- **DNA storage** packs huge amounts of data into tiny volumes, but it's slow and expensive and remains lab work.

**Lesson:** Interesting to watch, but not something to plan around today.

---

## What this means for your archive

| What the big archives do | Your version |
|---|---|
| Copies at partner institutions | Internet Archive + Zenodo + Permanent.org |
| Pay a specialist to manage preservation | Permanent.org, with a named steward |
| Offline film in a vault | M-DISC or archival DVDs kept by relatives |
| Microfilm and paper | Print the essentials on acid-free paper; give copies to family members |
| Regular checking | Checksums, plus a look every few years to make sure links still work |

---

## Sources

- Internet Archive: [A Peek Inside the Physical Archive](https://blog.archive.org/2025/10/29/a-peek-inside-the-physical-archive-where-the-past-finds-a-future/), [Archive Team wiki on Internet Archive](https://wiki.archiveteam.org/index.php/Internet_Archive)
- UK National Archives: [Preservica customer story](https://preservica.com/resources/customer-stories/sustainable-scalable-digital-preservation-at-the-national-archives-uk)
- Library of Congress: [Designing Storage Architectures meetings](https://digitalpreservation.gov/meetings/storage25.html), [Packard Campus](https://digitalpreservation.gov/series/challenge/packard.html)
- Library networks: [Safety in Numbers: Distributed Digital Preservation Networks](https://core.ac.uk/works/80072097)
- Arctic World Archive: [Wikipedia](https://en.wikipedia.org/wiki/Arctic_World_Archive), [arcticworldarchive.org](https://arcticworldarchive.org/), [GitHub Archive Program](https://github.blog/open-source/maintainers/github-archive-program-the-journey-of-the-worlds-open-source-code-to-the-arctic/)
- Project Silica: [Microsoft Research blog](https://www.microsoft.com/en-us/research/blog/project-silicas-advances-in-glass-storage-technology/)
