# Quality Profiles

Quality profiles tell Bindery which file formats to accept and what the minimum acceptable quality is (the _cutoff_).

## Default profiles

Bindery ships with three profiles created at first run:

| Name | Cutoff | Use case |
|---|---|---|
| **Any** | any | Accept whatever arrives first — useful if you just want the book |
| **E-Book** | epub | Ebook profile; if you switch upgrades on, they stop once an EPUB is on disk |
| **Audiobook** | audiobook | Dedicated profile for audiobook-only authors |

You assign a profile to each author when you add them (or change it later from the author detail page). All books under that author inherit the profile.

## Format quality order

Each profile holds an ebook list and an audiobook list, best first. Only ticked formats are grabbed, and the highest ticked match wins. The table below is only the fallback when a profile lists no formats for that media type:

| Rank | Format | Type |
|---|---|---|
| 0 | unknown | — |
| 1 | txt | Ebook |
| 2 | rtf | Ebook |
| 3 | pdf | Ebook |
| 4 | mobi, azw | Ebook |
| 5 | epub | Ebook |
| 6 | azw3 | Ebook |
| 7 | mp3 | Audiobook |
| 8 | m4a | Audiobook |
| 9 | m4b | Audiobook |
| 10 | flac | Audiobook |

## Upgrades and the cutoff

Upgrades are off by default and apply to ebooks only (profiles that existed before v1.47.0 were switched off on update). Tick **Upgrade ebooks that rank below the cutoff** and pick a cutoff such as EPUB: an imported ebook whose best file ranks below it is searched again, and the better file is imported. The old file is kept next to the new one unless you also tick **Delete the old file after a verified upgrade**. The cutoff only matters for this upgrade sweep.

## Limitations

Create, edit and delete profiles under **Settings → Quality Profiles**. Audiobooks are not upgraded.
