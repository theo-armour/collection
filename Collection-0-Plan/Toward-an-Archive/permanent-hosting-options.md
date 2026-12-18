# Permanent Hosting for a Family Archive

*Where to put an archive so your descendants can read it for free, without a domain name, long after you're gone.*

Prepared 2026-12-18. Prices and limits change, so check each service's site before committing.

---

## The short version

Nobody can honestly promise "forever." The best you can do is make many copies, in several places, run by different kinds of organizations. If one place fails, the others carry on. Librarians call this **LOCKSS**: *Lots Of Copies Keep Stuff Safe.*

**Recommended setup:**

| Role | Service | Cost | Why |
|---|---|---|---|
| Primary copy | **Internet Archive** | Free | Nonprofit built for permanence; huge capacity; free to read |
| Second copy | **Zenodo** (CERN) | Free | Backed by a major research lab; permanent citable links (DOIs) |
| Third copy + heirs | **Permanent.org** | 1 GB free, then $10/GB once | Endowment model; legacy contact and steward settings |
| Front door | **GitHub Pages** | Free | A friendly, browsable website that links to the other copies |
| Optional | **Arweave** | Pay once (price floats) | Different technology entirely; good diversification |
| Optional, for some media | **Wikimedia Commons** | Free | Extremely durable, but only for openly licensed, educational media |

---

## The options in detail

### 1. Internet Archive (archive.org) ⭐ Top pick

**What it is:** A U.S. nonprofit library, running since 1996, whose whole mission is keeping things available permanently. It runs the Wayback Machine.

**Cost:** Free to upload and free to read. No account needed to view.

**Limits:** Up to 1 TB per "item," with a recommended ceiling of 500 GB and about 1,000 files per item. A large archive can be split across many items and grouped into a collection.

**Why it's good:**
- Permanence is the mission, not a side business.
- Keeps copies in more than one location.
- Each item gets a stable `archive.org/details/...` address.
- Searchable by anyone, so relatives can find it without knowing where to look.

**Watch out for:**
- It has faced costly lawsuits over copyrighted books and music. Your own family material isn't at risk from those cases, but the organization's finances could be.
- Avoid uploading encrypted or executable files, which may be removed.
- Anything you upload is public. Don't include private details about living people.

### 2. Zenodo (zenodo.org)

**What it is:** A free open repository run by CERN, the European physics lab, with EU support.

**Cost:** Free.

**Limits:** 50 GB per record (you can ask for more). Any file format is accepted.

**Why it's good:**
- CERN has committed to keeping records for the lifetime of the repository, and its research program is planned for at least the next 20 years.
- If Zenodo ever shuts down, its policy is to make "best efforts" to move content to other repositories.
- Every record gets a **DOI**, a permanent link that keeps working even if the website moves.
- A completely different organization, country, and funding model from Internet Archive, which is the whole point of diversification.

**Watch out for:**
- It's aimed at research. A family archive fits if you frame it as a historical or genealogical collection, with a good description.
- You must own the rights to what you upload.

### 3. Permanent.org

**What it is:** A service run by the Permanent Legacy Foundation, a nonprofit with no shareholders, built specifically for personal and family archives.

**Cost:** Accounts are free and come with 1 GB. Extra storage is a **one-time $10 per GB**, no subscription. Your fee goes into the Foundation's endowment, and the earnings pay for storage over time.

**Why it's good:**
- The pay-once model matches your goal exactly: you pay now, your heirs pay nothing.
- **Legacy contact and steward settings** let you name who takes over the archive after you. That's the feature the other services lack.
- You can make chosen material public in their Public Gallery and allow downloads.
- You can also keep some material private, which the free public options don't allow.

**Watch out for:**
- It's a small organization, so it carries more risk of disappearing than Internet Archive or CERN.
- At $10/GB, a big archive gets expensive. 100 GB costs $1,000. Consider putting the most precious items here rather than everything.

### 4. GitHub Pages (username.github.io)

**What it is:** Free static website hosting from GitHub (owned by Microsoft). You already use it.

**Cost:** Free.

**Limits:** About 1 GB per site and repository, and roughly 100 GB of visitor traffic per month (a soft limit).

**Why it's good:**
- Gives you a free web address with no domain name to renew.
- Perfect as the **front door**: a readable home page that explains the archive and links to the full copies on Internet Archive, Zenodo, and Permanent.org.
- Public repositories also get picked up by **Software Heritage**, a nonprofit (backed by UNESCO) that archives public source code. So the front door itself gets a backup.

**Watch out for:**
- It's a company service. Terms can change, and the account has to stay in good standing.
- Too small for the photos, audio, and video themselves. Keep it to the website and indexes.

### 5. Arweave (via ArDrive or similar)

**What it is:** A blockchain-based storage network designed so that one payment stores data permanently. The fee goes into an endowment that pays storage providers over time, on the bet that storage keeps getting cheaper.

**Cost:** Pay once. The price floats with the AR token's value, so check the live calculator at [ardrive.io/pricing](https://ardrive.io/pricing/). Uploads under 100 KB are currently free through ArDrive. You can pay with a credit card, so no crypto knowledge is needed.

**Why it's good:**
- No single organization owns your data. If ArDrive the company vanished, the files remain on the network.
- Anyone can read the files free through public gateways.
- A totally different technology from the other options, which is real diversification.

**Watch out for:**
- It's newer (since 2018) and depends on crypto economics holding up for decades. It's the riskiest bet on this list.
- Everything uploaded is public and **cannot be deleted**. Be sure before you upload.
- Gateway addresses could change over time, though the data's ID stays the same.

### 6. Wikimedia Commons

**What it is:** The media library behind Wikipedia, run by the Wikimedia Foundation.

**Cost:** Free.

**Why it's good:** Extremely durable and widely mirrored. Things here tend to last.

**Watch out for:**
- You must release the files under an **open license** (such as CC BY-SA), meaning anyone can reuse them.
- Files must be "educationally useful." Historic photos of places, events, or notable people fit. Snapshots of Aunt Edna's birthday party probably don't.
- Best for a handful of historically interesting items, not the whole archive.

---

## Options I left out, and why

- **Google Drive, Dropbox, OneDrive, iCloud.** They need ongoing payment or an active account. When the account holder dies, the files usually go too.
- **IPFS on its own.** Files stay only as long as someone pays to "pin" them. It isn't permanent by itself.
- **Filecoin.** Storage deals expire and must be renewed.
- **Your own domain.** It needs yearly renewal, which is exactly what you want to avoid.

---

## Practical tips that matter as much as the host

1. **Use durable file formats.** The list is in section 4 of [How to Organize a Family Archive](https://theo-armour.github.io/collection/#Collection-0-Plan/Toward-an-Archive/how-to-organize-an-archive.md): the formats most likely to open in 50 years.
2. **Include a README in every copy.** Explain who you are, what's in the archive, and where the other copies live. A future reader may find only one copy.
3. **Add checksums.** A simple list of file fingerprints (e.g. SHA-256) lets anyone confirm the copies are complete and unchanged.
4. **Write down the map.** Keep a printed letter with your will or family papers listing every location and link. A paper trail outlives passwords.
5. **Think about privacy.** Free public hosts are public. Leave out sensitive details about living people, or keep those items only on Permanent.org with privacy settings.
6. **Revisit every few years.** Check that links still work, and move copies if a service looks shaky.

---

## Sources

- Internet Archive: [Uploading tips](https://help.archive.org/help/uploading-tips/), [What is OK to upload](https://help.archive.org/help/uploading-what-is-not-ok-or-not-ok-to-upload/)
- Zenodo: [General policies](https://about.zenodo.org/policies), [Size limits](https://support.zenodo.org/help/en-gb/1-upload-deposit/80-what-are-the-size-limitations-of-zenodo)
- Permanent.org: [Why Permanent?](https://permanent.org/why-permanent/), [How storage fees work](https://permanent.zohodesk.com/portal/en/kb/articles/how-our-storage-fees-work)
- GitHub: [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- Arweave / ArDrive: [Pricing](https://ardrive.io/pricing/)
- Wikimedia Commons: [Maximum file size](https://commons.wikimedia.org/wiki/Commons:Maximum_file_size)
