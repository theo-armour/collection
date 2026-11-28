# Resources for Choosing Archival File Formats

Last reviewed: 2026-11-28 20:19 Pacific Time

I have gathered these resources to help readers assess formats for preserving personal and family papers, photographs, recordings, websites, and data. Widely supported formats with public, well-documented specifications can improve the prospects for future access. The right choice also depends on what needs to survive: appearance, editability, formulas, metadata, or interactive behavior.

Start with the guidance for the relevant content type and the requirements of any receiving archive. Retain original files alongside preservation copies, and check conversions for lost content or functionality before relying on them. Harvard's guidance below discusses conversion risks and repository requirements. Format choice is one part of preservation; storage, metadata, and ongoing checks also need attention.

## Format Selection Guidance

These resources serve different purposes. Institutional preferences and transfer requirements should be read in their collection or repository context.

* [Library of Congress Recommended Formats Statement](https://www.loc.gov/preservation/resources/rfs/) identifies preferred and acceptable characteristics for different categories of content. Use it as a starting point for comparing formats.
* [Library of Congress Sustainability of Digital Formats](https://www.loc.gov/preservation/digital/formats/) provides format descriptions and sustainability factors. Use it to investigate a format's documentation, adoption, and technical dependencies.
* [NARA Transfer Guidance Tables](https://www.archives.gov/records-mgmt/policy/transfer-guidance-tables.html) distinguish preferred, acceptable, and acceptable-for-imminent-transfer formats for transfers to the US National Archives. Their categories and technical conditions are specific to that purpose.
* [Harvard Data Formats for Long-Term Use](https://datamanagement.hms.harvard.edu/collect-analyze/data-formats-long-term-use) offers practical guidance for research data, including format selection, conversion risks, and repository expectations.
* [The National Archives UK Digital Preservation Guidance](https://www.nationalarchives.gov.uk/information-management/manage-information/preserving-digital-records/guidance/) provides technical guidance and resources for preserving digital records.

## Technical Registries and Preservation Support

* [PRONOM](https://pronom.nationalarchives.gov.uk/about), maintained by The National Archives UK, records format details, versions, identifiers, and identification signatures. Use it to investigate what a file is; inclusion in the registry does not itself recommend the format for preservation.
* [Open Preservation Foundation](https://openpreservation.org/) supports preservation tools and professional collaboration. It is a source of software and expertise rather than a preferred-format list.

## Format and Character Encoding Standards

The references below identify particular parts and editions. A standard's existence does not by itself establish that a format suits a collection. Check the required version, profile, and available software support when selecting a format.

Most ISO standards must be purchased, and the ISO links below lead to purchase pages. Where the same specification, or an equivalent text, is published without charge elsewhere, a free source follows the entry.

* [ISO 19005-4:2020 — PDF/A-4](https://www.iso.org/standard/71832.html) specifies a preservation-oriented form of PDF based on PDF 2.0. This is one part of the PDF/A family; it addresses preservation of static page appearance rather than all behavior of the source document. Free: the [PDF 2.0 specification (ISO 32000-2)](https://pdfa.org/sponsored-standards/) that PDF/A-4 builds on is available at no cost from the PDF Association; each copy is stamped with the requester's name.
* [ISO 28500:2017 — WARC](https://www.iso.org/standard/68004.html) specifies a container for captured web resources and associated information. Free: [WARC 1.1](https://iipc.github.io/warc-specifications/specifications/warc-format/warc-1.1/) from the International Internet Preservation Consortium is the specification standardized as ISO 28500:2017.
* [ISO/IEC 15444-1:2024 — JPEG 2000 core coding system](https://www.iso.org/standard/87632.html) defines image coding that supports both lossless and lossy compression. Lossless encoding is generally expected for preservation masters; check the profile a receiving archive requires. Free: [ITU-T T.800](https://www.itu.int/rec/T-REC-T.800) is the ITU edition, published jointly with ISO/IEC.
* [ISO/IEC 26300-1:2015 — OpenDocument 1.2 schema](https://www.iso.org/standard/66363.html) defines the XML schema for that version of OpenDocument. This link covers one part and edition, not the whole ODF standards family. Free: [OASIS publishes the ODF specifications](https://docs.oasis-open.org/office/OpenDocument/v1.3/); the link is to version 1.3.
* [ISO/IEC 10646:2020 — Universal Coded Character Set](https://www.iso.org/standard/76835.html) specifies character coding. Its character codes and encoding forms are coordinated with Unicode, whose standard also supplies character properties and algorithms. The [Unicode Consortium explains the relationship](https://www.unicode.org/faq/unicode_iso.html). Free: [The Unicode Standard](https://www.unicode.org/versions/latest/) is published online.

## Audio and Video Standards

These specifications are open and free to read. A codec defines how the sound or picture is encoded; a container holds the encoded streams together with metadata. A preservation file usually pairs the two, for example FFV1 video with uncompressed LPCM audio inside Matroska, the combination that MediaConch (below) checks. Check the Library of Congress Recommended Formats Statement and any receiving archive for current preferences on encoding settings and containers.

* [RFC 9043 — FFV1 Video Coding Format](https://www.rfc-editor.org/rfc/rfc9043) defines a lossless video codec, versions 0, 1, and 3. Lossless encoding means the decoded picture matches the source exactly.
* [RFC 9559 — Matroska Media Container Format](https://www.rfc-editor.org/rfc/rfc9559) defines an open container for audio, video, subtitles, and metadata.
* [RFC 9639 — Free Lossless Audio Codec (FLAC)](https://www.rfc-editor.org/rfc/rfc9639) defines lossless compressed audio. Files are smaller than uncompressed audio, and decoding restores the original samples exactly.
* [EBU Tech 3285 — Broadcast Wave Format (BWF)](https://tech.ebu.ch/publications/tech3285) extends the WAVE format with a chunk for descriptive metadata, such as originator and origination date. It is commonly used for uncompressed digitized audio.

## Repository Standards

These standards concern preservation systems and their operation, rather than the choice of individual file formats. They matter mainly when depositing with an institution or assessing one.

* [ISO 14721:2025 — Open Archival Information System reference model](https://www.iso.org/standard/87471.html) describes archival responsibilities, information models, and preservation functions. It replaces the 2012 edition. Free: [CCSDS 650.0-M-3](https://public.ccsds.org/Pubs/650x0m3.pdf), the Consultative Committee for Space Data Systems edition, is the source of ISO 14721:2025.
* [ISO 16363:2025 — Audit and certification of trustworthy digital repositories](https://www.iso.org/standard/87472.html) provides a basis for assessing repository trustworthiness. It replaces the 2012 edition.

## Open Source Identification and Validation Tools

Identification determines a file's likely format. Conformance validation checks supported requirements of a format specification. Fixity checking compares checksums to detect changes in file bytes. These checks answer different questions; none alone establishes that a conversion preserved everything that matters.

| Tool | Primary purpose |
| --- | --- |
| [DROID](https://www.nationalarchives.gov.uk/information-management/manage-information/preserving-digital-records/droid/) | Batch format identification using PRONOM signatures. |
| [Siegfried](https://www.itforarchivists.com/siegfried/) | Signature-based format identification using sources including PRONOM. |
| [veraPDF](https://verapdf.org/) | PDF/A and PDF/UA conformance validation. |
| [JHOVE](https://jhove.openpreservation.org/) | Identification, validation, and characterization for formats covered by its modules. |
| [FITS — File Information Tool Set](https://www.fitstool.org/) | Combines tools to identify and validate files and extract technical metadata. |
| [MediaConch](https://mediaarea.net/MediaConch/) | Implementation and policy checks for audiovisual files, with implementation checking focused on Matroska, FFV1, and LPCM. |
| [bagit-python](https://github.com/LibraryOfCongress/bagit-python) | Creates BagIt packages and validates their structure, completeness, and checksums. It does not validate the formats of the files inside them. |
| [BagIt Profiles Validator](https://github.com/bagit-profiles/bagit-profiles-validator) | Checks packages against additional requirements expressed in a supported BagIt profile. |

[BagIt Profiles](https://bagit-profiles.github.io/bagit-profiles-specification/) are specifications for agreed package constraints, such as required metadata and manifests. Profile validation and basic BagIt validation are separate checks; confirm that the chosen validator supports the profile version in use.
