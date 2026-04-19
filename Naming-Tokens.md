# Naming tokens

Bindery renames imported files using a template configured under **Settings → General → Naming**. The template is expanded with tokens from the book and author records at import time.

## Defaults

| Scope      | Default template                                           |
|------------|------------------------------------------------------------|
| Ebooks     | `{Author}/{Title} ({Year})/{Title} - {Author}.{ext}`       |
| Audiobooks | `{Author}/{Title} ({Year})`                                |

Templates can contain directory separators (`/`). Each segment is sanitised independently, so path-unsafe characters in author or title values are replaced rather than leaked into the filesystem.

## Available tokens

| Token          | Value                                                                          |
|----------------|--------------------------------------------------------------------------------|
| `{Author}`     | Primary author name as stored on the author record. Falls back to `Unknown Author` when unset. |
| `{SortAuthor}` | Author name in sort order (e.g. `King, Stephen`). Useful for library directory layouts that want last-name-first folders. |
| `{Title}`      | Book title from the metadata record.                                           |
| `{Year}`       | Release year as a 4-digit string, or empty if not known.                       |
| `{ASIN}`       | Amazon Standard Identification Number from the book's metadata. Empty string if not set. |
| `{ext}`        | Original file extension (without the leading dot): `epub`, `mobi`, `m4b`, etc. |

Tokens are case-sensitive — `{Author}` expands, `{author}` does not.

## Examples

Readarr-style layout with year folders:

```
{Author}/{Title} ({Year})/{Title} - {Author}.{ext}
```

Sort-name folders (library browsable by surname):

```
{SortAuthor}/{Title} ({Year})/{Title}.{ext}
```

ASIN-indexed layout (useful for Audible-heavy libraries where the ASIN is the stable identifier):

```
{Author}/{ASIN}/{Title}.{ext}
```

## Sanitisation

Each expanded token has the following characters replaced with `_` before being spliced into the template: `/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, `|`. Leading and trailing whitespace and dots are trimmed from each path segment. This keeps paths portable across Linux, macOS, and Windows-backed volumes without needing per-OS template variants.

## Library scanning

During **Settings → General → Library → Scan Library**, Bindery also parses ASINs out of existing filenames (the 10-character `B0XXXXXXXX` pattern) and strips them from the working title before matching. This prevents Amazon-origin files from polluting title-based matches against the metadata record.
