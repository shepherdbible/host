---
name: shepherd-bible-sqlite
description: Understand and work with Shepherd Bible portable SQLite editions. Use when inspecting, querying, importing, validating, or integrating Bible SQLite files, verse references, story headings, metadata, and red-letter annotations.
---

# Shepherd Bible SQLite structure

## Reference database

The inspected source is `C:\Users\Robel\Documents\GitHub\github-nextcode\azure.apps\Bible.Maui\Flutter\bible_app.flutter\assets\bible\kjv.sqlite3`. Inspect the target edition before assuming it matches KJV. Open source databases read-only during investigation.

## Tables

### verses

| Column | Declared type | Meaning |
| --- | --- | --- |
| id | INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL | Local row identifier |
| book | VARCHAR | Formatted reference, such as `Gen 1:1` |
| osis | VARCHAR | Book identifier, such as `Gen` |
| human | VARCHAR | Display book name, such as `Genesis` |
| chapter | INTEGER | Chapter number |
| verse | INTEGER | Verse number |
| content | VARCHAR | Exact verse wording |
| code | VARCHAR | Edition code, such as `KJV` |
| is_nt | INTEGER | 0 for Old Testament, 1 for New Testament in the reference |
| tags | VARCHAR | JSON text; reference values are empty arrays |
| red | TEXT | JSON text holding red-letter spans |

Use `osis`, `chapter`, and `verse` together to identify a verse within an edition. Include `code` when querying multiple editions. Do not rely on row IDs as portable references. Preserve exact wording and identifiers. Sort numerically by chapter and verse within a book. For whole-Bible order, use the application's canonical book order or verified reference row order, never alphabetical OSIS order.

### meta_data

| Column | Declared type |
| --- | --- |
| id | INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL |
| code | VARCHAR |
| version | VARCHAR |
| info | VARCHAR |

The reference has one row with code `KJV` and version `King James Version`.

### stories

| Column | Declared type |
| --- | --- |
| id | INTEGER PRIMARY KEY AUTOINCREMENT |
| title | TEXT |
| book | TEXT |
| osis | TEXT |
| chapter | INTEGER |
| verse | INTEGER |

Stories are headings anchored to a verse reference. Example: `The History of Creation`, `Gen 1:1`, `Gen`, 1, 1. Keep headings separate from verse content and red-letter spans.

SQLite also maintains `sqlite_sequence` for autoincrement tables. The inspected file has no explicit verse indexes and has `user_version = 0`.

## Red letters

`red` contains a JSON array of objects with `start_offset` and `length`. Offsets are zero-based UTF-16 code units into the exact `content` string, with an exclusive end. Multiple nonoverlapping spans are possible. `[]` means no local speech span. NULL can mean unreviewed or unavailable, and some readers may consult hosted annotations in that case. Review the existing red-letter skill for annotation procedures. Never transfer offsets between translations. Changing wording requires reviewing its spans again.

## Inspection and queries

Use parameterized SQL in application code. These examples are for inspection.

~~~sql
SELECT name, sql FROM sqlite_master WHERE type = 'table';
PRAGMA table_info(verses);
SELECT * FROM meta_data;
SELECT book, osis, chapter, verse, content, red
FROM verses WHERE osis = 'John' AND chapter = 3 ORDER BY verse;
SELECT title, book, osis, chapter, verse
FROM stories WHERE osis = 'Gen' AND chapter = 1 ORDER BY verse, id;
SELECT osis, chapter, verse, COUNT(*) AS n FROM verses
GROUP BY osis, chapter, verse HAVING COUNT(*) > 1;
SELECT id FROM verses WHERE red IS NOT NULL AND NOT json_valid(red);
~~~

## Validation and changes

- Reference KJV inspection found 31,102 verses, 66 distinct OSIS books, 23,145 Old Testament verses, 7,957 New Testament verses, and 2,873 story rows. These are reference counts, not universal requirements for other editions.
- Check table definitions, missing references, duplicate verse keys, metadata consistency, valid JSON, span bounds and overlaps, and story anchors. Inspect `tags` before assigning semantics beyond the observed empty arrays.
- Work on a backup or copy for migrations. Use transactions, parameterized updates, and verify counts and integrity after changes. Preserve unrelated tables and fields.
- Inspect the consuming app before changing schema or adding indexes. Validate behavior on a copy and report any differences.
