# Describing a Collection

Describing is the work of writing down what a collection holds, so that a stranger can find a particular letter without opening every box. Archivists divide the job into three layers: the finding aid is the document itself, DACS is the standard for what goes in it, and EAD is the format for encoding it so computers can share it. The practical steps for our collection are in [Creating a Finding Aid](Claude-Opus55-Creating-a-Finding-Aid.md), and the terms are defined in [Archiving Terminology](Archiving-Terminology.md).

## Finding Aids

* [Archives of American Art Processing Guidelines, Chapter 4: Creating Finding Aids](https://www.aaa.si.edu/documentation/processing-guidelines-chapter-4-creating-finding-aids-at-the-archives-of-american-art)
* [The Museum of Flight Cataloging Guide (PDF)](https://www2.archivists.org/sites/all/files/TMOF%20Cataloging%20Guide_internal.pdf)

**What they are.** Chapter 4 of the Archives of American Art manual sets out how that archive writes finding aids, organized around DACS principles. It covers the standard parts: administrative information, a biographical or historical note, a scope and content note, and the arrangement. The Museum of Flight guide is an internal manual for entering descriptions into Archivists' Toolkit, a cataloging program. It is organized by type of record, from accessions to collection-level descriptions and the folders within them, with an appendix on names and subjects. It follows DACS and aligns with the guidelines of Northwest Digital Archives.

**Why they matter here.** Both show the standard applied by working archives. The Archives of American Art chapter is the better model for papers of individuals and families, and its parts match the table in [Creating a Finding Aid](Claude-Opus55-Creating-a-Finding-Aid.md). The Museum of Flight guide is useful for its field-by-field decisions. Archivists' Toolkit has since been succeeded by ArchivesSpace, so read it for what to record rather than for the software steps.

## DACS

* [DACS on GitHub (SAA)](https://github.com/saa-ts-dacs): the current text of the standard
* [Wikipedia: Describing Archives: A Content Standard](https://en.wikipedia.org/wiki/Describing_Archives:_A_Content_Standard)

**What it is.** Describing Archives: A Content Standard is the United States standard for describing archival materials. The Society of American Archivists adopted it in 2004 and published a second edition in 2013, and its principles were revised in 2019. It has two parts: Part I, Describing Archival Materials, sets the elements of a description, such as title, dates, extent, and scope and content; Part II, Archival Authority Records, covers how to record the people, families, and organizations connected with a collection. The SAA's Technical Subcommittee on DACS maintains it, and the current version is published free on GitHub.

**Why it matters here.** DACS defines what a finding aid should say, not how it should look. Following it means that an archive receiving the collection later will recognize the parts of our description. Part II is the formal version of the name list in [Creating a Finding Aid](Claude-Opus55-Creating-a-Finding-Aid.md): one agreed form for each person, used everywhere.

## EAD

* [Library of Congress: EAD](https://www.loc.gov/ead/)
* [SAA Technical Subcommittee on Encoded Archival Standards: EAD](https://www2.archivists.org/groups/technical-subcommittee-on-encoded-archival-standards-ts-eas/encoded-archival-description-ead)
* [Wikipedia: Encoded Archival Description](https://en.wikipedia.org/wiki/Encoded_Archival_Description)

**What it is.** Encoded Archival Description is a standard for encoding finding aids so that computers can read, search, and exchange them. The first version was released in 1998, a second in 2002, and the current version, EAD3, in 2015, revised in 2018. The Society of American Archivists and the Library of Congress maintain it jointly. It is used by archives, libraries, museums, and historical societies around the world.

**Why it matters here.** We don't need EAD to write a good finding aid; a plain-text file will do and will still open in fifty years. EAD matters at the point of handing the collection to a repository or publishing its description through a shared catalog such as the Online Archive of California. A finding aid that already follows DACS is easier for the receiving archive to convert to EAD.

## How they fit together

Write the finding aid first, in plain text, using the DACS elements as the checklist. Use the Archives of American Art chapter as the model to compare against. Leave EAD for later, when the collection has a repository or a catalog to join.
