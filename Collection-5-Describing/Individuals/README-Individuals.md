# Cataloging Individuals

Draft, 2026-12-25. Part of [Collection Description](https://theo-armour.github.io/collection/#Collection-5-Describing/README-Collection-Describing.md).

How to record the facts of a person's life so that a future historian can find each one, and see where it came from. This is a record, not a biography: residences, schooling, jobs, titles, and family events, one line each.

## In short

1. Each person has one folder, with a short README and one **facts file**.
2. The facts file is a plain table: one line per fact, each with its date, place, source, and certainty.
3. When sources disagree, every version keeps its own line.
4. Each fact is written in one place. Everything else links to it.

## What goes where

| What | Where |
|---|---|
| Portrait, names and spellings, life dates, close family, a paragraph or two | The person's README |
| Every fact | `facts-<folder-name>.csv`, in the same folder |
| A clipping, photograph, or document about an event | Its own folder in [Life Events](https://theo-armour.github.io/collection/#Collection-5-Describing/Life-Events/README-Life-Events.md), with one line in the facts file linking to it |
| A timeline | Nothing typed by hand; it is a view of the facts file |

The person's folder name is their ID, such as `Sergei-Vladimirovich-Kudashev-1863-1933`. It tells apart people who share a name.

## The facts file

A CSV file is plain text with commas between the columns. It opens in any text editor or spreadsheet, and shows as a table on GitHub and on this site. Start from [facts-template.csv](https://theo-armour.github.io/collection/#Collection-5-Describing/Individuals/facts-template.csv).

| Column | What to write |
|---|---|
| `type` | One word from the list below |
| `date` | `YYYY-MM-DD`, stopping at the part that is known. `before 1904` and `about 1884` are fine |
| `end_date` | Only for something that lasted |
| `fact` | A few plain words |
| `place` | Town and country, or the address |
| `source` | Title, date, and page, so it can be found again without the link |
| `link` | Full web address of the source, or of the Life Events record |
| `certainty` | One word from the list below |
| `notes` | Conflicts, calendar questions, and which version is preferred |

A directory or almanac shows that something was true in that year, not when it began or ended. Give the year of the source, and say so in the notes.

**Types:** birth, baptism, marriage, death, burial, residence, property, education, military, occupation, title, nationality, emigration, religion, other.

**Certainty:**

| Word | Meaning |
|---|---|
| `record` | Made at the time, and someone working on this collection has read it |
| `later` | Written afterward, such as a published genealogy, and read |
| `reported` | A source is named, but nobody here has read it yet |
| `doubtful` | No source, or a better source disagrees |

### Three rules

- **Never delete the losing version.** Mark it `doubtful` and say why. The next researcher will meet the same wrong date and need to know it was considered.
- **Copy Russian dates before February 1918 as printed.** If the source says Old Style or New Style, put that in the notes. If it does not, say that.
- **Public facts only.** Leave out living people and anything sensitive.

## Example

Ten lines for [Prince Serge Koudacheff](https://koudacheff.github.io/#Wiki/Sergei-Vladimirovich-Kudashev-1863-1933/README-Sergei-Vladimirovich-Kudashev-1863-1933.md) (1863–1933). They are shown here as a table, with the link folded into the source and the empty `end_date` column left out.

| type | date | fact | place | source | certainty | notes |
|---|---|---|---|---|---|---|
| birth | 1863-09-14 | Born | Kiev | [Ikonnikov, *La Noblesse de Russie*, p. h 129, no. 91](https://koudacheff.github.io/WordPress-Posts/Documents-Gallery/images/image-0016.jpg) | later | Preferred. Cites his birth record. Calendar not stated |
| birth | 1863-12-14 | Born | | Given on [his page](https://koudacheff.github.io/#Wiki/Sergei-Vladimirovich-Kudashev-1863-1933/README-Sergei-Vladimirovich-Kudashev-1863-1933.md); no original source found | doubtful | Three months later, so not a calendar difference |
| education | 1884 | Graduates from the Aleksandrovsk Military School | Moscow | History of the school, 1863–1901 (1901) | reported | From Erik van der Graaf's chronology |
| property | before 1904 | Buys the Villa Granduchessa | Florence | Survey report, heritage directorate of Tuscany, 2006-10-11 | reported | From Erik van der Graaf's chronology. Exact date unknown |
| other | 1903-02-24 | Goes to the costume ball at the Winter Palace | St. Petersburg | [Life Events record](https://koudacheff.github.io/#Life-Events/1903-02-24-winter-palace-costume-ball/README-1903-02-24-winter-palace-costume-ball.md) | record | New Style; 11 February Old Style. The ball had a second evening, two days later |
| occupation | 1913 | Chamberlain of the Imperial Court; State Councillor | St. Petersburg | [*Almanach de St-Pétersbourg* 1913/14, p. 298](https://koudacheff.github.io/WordPress-Posts/Documents-Gallery/images/image-0005.jpg) | record | Year of the almanac, not of the appointment |
| residence | 1913 | Lives at Morskaya 57 | St. Petersburg | [*Almanach de St-Pétersbourg* 1913/14, p. 298](https://koudacheff.github.io/WordPress-Posts/Documents-Gallery/images/image-0005.jpg) | record | Also lists Levkóvo, in Volhynia, and the Villa Granduchessa |
| marriage | 1922-04-23 | Marries Olga von Pistohlkors | Florence | [Ikonnikov, p. h 129, no. 91](https://koudacheff.github.io/WordPress-Posts/Documents-Gallery/images/image-0016.jpg) | later | Printed as 10/23 April, which gives both calendars |
| death | 1933-02-27 | Dies | Florence | [Ikonnikov, p. h 129, no. 91](https://koudacheff.github.io/WordPress-Posts/Documents-Gallery/images/image-0016.jpg) | later | Preferred. Cites his death record |
| death | 1933-02-28 | Dies | | [Ikonnikov, p. h 129, no. 90](https://koudacheff.github.io/WordPress-Posts/Documents-Gallery/images/image-0016.jpg) | doubtful | Printed under his cousin Nikolai, beside Serge's own birth date, so probably Serge's dates out of place |

In the file itself, the first of these is a single line of text:

```csv
birth,1863-09-14,,Born,Kiev,"Ikonnikov, La Noblesse de Russie, p. h 129, no. 91",https://koudacheff.github.io/WordPress-Posts/Documents-Gallery/images/image-0016.jpg,later,Preferred. Cites his birth record. Calendar not stated
```

## Fitting in with what exists

- **Life Events stays as it is.** Its records hold the clippings, photographs, and transcriptions. The facts file adds one line that points to each.
- **Serge's [timeline file](https://koudacheff.github.io/#Wiki/Sergei-Vladimirovich-Kudashev-1863-1933/chronology/koudacheff-timeline.json) is his facts file for now.** It already holds 73 dated events with sources. Do not start a second file beside it. If this format suits, convert it once, add the `type` and `certainty` columns, and have the timeline page read the new file.
- **READMEs get shorter only after the facts file is checked.** Then the long lists of posts, addresses, and conflicting dates can be replaced by a link.
- **Most people need no facts file.** Where only a few dates are known, the README is enough. Start one when it becomes hard to read.

One caution: spreadsheet programs may rewrite dates when they save a CSV file. Check that they still read `YYYY-MM-DD`, or edit in a text editor.

## Standards behind this

Nothing here requires special software, but the pieces follow published standards, so an archive can convert them later.

| Standard | What it is for | What is used here |
|---|---|---|
| [DACS, Part II](https://saa-ts-dacs.github.io/dacs/08_part_II/04_chapter_11/00_description_of_the_person_family_or_corporate_body.html) | The United States rules for archival records about people. DACS is already this collection's standard | What to cover: life dates, historical summary, places, occupations and activities, related people, sources, and a unique ID |
| [EAC-CPF](https://eac.staatsbibliothek-berlin.de/schema/v3/EAC-CPF3-TL-eng.html) | The XML format archives use for the same kind of record | Nothing directly. It is what an archive could convert these files into |
| [GEDCOM 7](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html) | The format genealogy programs use to exchange family trees | Most of the type words, and the idea of four certainty levels, though the levels here are defined differently |
| [Wikidata](https://www.wikidata.org/wiki/Help:Qualifiers) | A public database of facts | Keeping competing values, each with its source, and marking the preferred one |
| [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) | Describing things, such as a letter or photograph, by title, creator, date, and so on | Better suited to the items in Life Events than to people |

## Still to decide

- CSV, as proposed, or a Markdown table. A Markdown table has links that can be clicked, but it is harder to sort and to feed to a timeline. In a CSV file on this site, links show as plain text.
- Whether to convert Serge's timeline file as the first real test.
