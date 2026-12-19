---
name: red-letters
description: Review, calculate, validate, and maintain Shepherd Bible red-letter annotations for Portable SQLite Bible editions and their hosted JSON catalogs. Use when adding or repairing exact speech ranges in any translation.
---

# Shepherd Bible red-letter annotations

Red letters mark the exact words attributed to Jesus in a Bible edition. The data is separate from verse text and section headings. Use the bundled KJV annotations as a reference for passages to review. A translation can arrange speech and narration differently, so never copy an English offset, length, or partial-verse boundary into another language.

## Portable SQLite format

Use the target edition's `verses` table. Identify a verse by `osis`, `chapter`, and `verse` and retain its `book` reference. The target's final, exact `content` string is the basis of all annotation offsets.

Add the optional column if missing:

~~~sql
ALTER TABLE verses ADD COLUMN red TEXT;
~~~

The `red` column contains JSON text, an array of spans. The following illustrates the existing format:

~~~json
[{"start_offset":35,"length":76}]
~~~

- `start_offset` is zero-based in UTF-16 code units.
- `length` is the number of UTF-16 code units to highlight. The end is exclusive.
- More than one range is allowed when speech is interrupted by narration.
- Store the ranges in ascending order, with positive lengths and no overlap.
- `[]` explicitly indicates no red-letter range. For an unfinished edition, a null value signifies an unreviewed or unavailable annotation; the WinUI reader may consult the matching hosted catalog when the local value is null. A non-null local array, including `[]`, takes precedence.
- A complete annotated edition should explicitly distinguish reviewed non-speech from unfinished work in its review record.

The Portable schema also includes `meta_data`, `stories`, and other verse fields. Preserve them. Red-letter work must not change verse wording or book identifiers.

## Review procedure

1. Inspect the target SQLite database and its exact edition/license metadata. Work on an identified copy and preserve the original. If whitespace or Unicode normalization is needed, finish it before calculating ranges.
2. Prefer edition-specific, trustworthy red-letter source markup when available. Otherwise, use the KJV list to locate candidates and manually read the corresponding target-language passage and surrounding verses. The KJV dataset currently has 2,027 annotated verses; treat that as a reference inventory, not a universal required count.
3. Identify each exact target-language speech range. Exclude the narrator's introduction, interjections, resumed narration, and speech by other people. Handle interruptions, multiple speakers, editorial glosses, and punctuation individually. A whole-verse KJV span does not establish a whole-verse span in the target translation.
4. Record verse reference, exact target text, reviewed speech, and calculated spans in a review sheet. Mark ambiguous passages unresolved for further review. Do not guess or claim unreviewed ranges are manually reviewed.
5. For large reviews, split work into non-overlapping book/chapter chunks. Each reviewer produces a separate JSON or TSV of verified ranges. Only one merge process writes the SQLite database; validate the chunks before merging. Keep review status so an interrupted session can resume without repeating completed work.
6. Apply only reviewed spans to `verses.red`, using a transaction and a verse key plus exact-content match. If the verse wording changes later, re-review and recalculate affected offsets. Never use the source language's offsets for the target text.

## Calculate an exact span

The index returned by Python string operations counts Unicode code points. Convert the prefix and speech substring to UTF-16 code units before writing the JSON.

~~~python
import json

def utf16_length(text: str) -> int:
    return len(text.encode("utf-16-le")) // 2

# start and end are manually identified Python string indices,
# with end exclusive. Select the occurrence in context.
def span_for(content: str, start: int, end: int) -> dict:
    assert 0 <= start < end <= len(content)
    return {
        "start_offset": utf16_length(content[:start]),
        "length": utf16_length(content[start:end]),
    }

red = json.dumps(
    [span_for(content, start, end)],
    ensure_ascii=False,
    separators=(",", ":"),
)
~~~

For a confirmed entire-verse speech range, use offset 0 and the UTF-16 length of the exact content. For multiple speech sections, calculate each span independently. Never assume UTF-8 byte counts or Python `len(content)` are correct UTF-16 lengths.

## Hosted JSON catalog

The host repository keeps optional red-letter catalogs in `data/red_letters/<lowercase-version-code>.json`. Consult the existing [KJV catalog](../../data/red_letters/kjv.json) for the actual structure. WinUI reads:

~~~json
{
  "schema_version": 1,
  "version_code": "kjv",
  "offset_encoding": "utf-16",
  "verses": {
    "Matt 3:15": {
      "content_sha256": "<SHA-256 of the exact verse content>",
      "red": [{"start_offset": 35, "length": 76}]
    }
  }
}
~~~

Hash the exact target `content` as UTF-8, using `hashlib.sha256(content.encode("utf-8")).hexdigest()`. Do not trim or normalize again while hashing. Use the SQLite `book` value as the entry key. Use the actual database translation code (lowercase in the JSON catalog and filename). When available, retain source name, release, URL, archive hash, annotation revision and scope as metadata.

Hosted URL:

`https://raw.githubusercontent.com/shepherdbible/host/refs/heads/main/data/red_letters/<lowercase-version-code>.json`

The WinUI reader first uses a non-null local `red` value; otherwise it can load a hosted catalog. A hosted entry is applied only when its reference and exact-content SHA-256 match and its spans validate. This prevents stale offsets from highlighting the wrong words.

## Verification and release

- Compare the original and annotated verse sets by reference; verify verse text is unchanged from the finalized target text.
- Parse every written JSON array. Check sorted non-overlapping spans, positive lengths, valid bounds, and no split UTF-16 surrogate pairs.
- Decode each range from the UTF-16-LE bytes and compare the extracted words with the reviewed speech.
- Verify `PRAGMA integrity_check` returns `ok`, unique verse anchors remain intact, and a distributed SQLite file is self-contained (checkpoint/close the database, use DELETE journal mode if needed, and exclude WAL/SHM files).
- Record annotated count, unresolved references, and the source of the annotations. Incomplete drafts must be identified as such.
- When publishing is requested, verify the edition's distribution terms, package the reviewed SQLite file or catalog, and update the appropriate translation index if the edition or download changes. Check the published URL only after the push. Do not silently replace a different edition.

## App implementation reference

In the Shepherd Bible app repository, the KJV source database is `Bible.Maui/WinUI/Libraries/Bible.Engine/Data/kjv.sqlite3`. The WinUI reader implementation is `Bible.Maui/WinUI/UniversalProject2.WinUI/BibleViews/RedLetters/RedLetterCatalog.cs`. The Portable adapter maps the optional `red` field to `RedLettersJson`. The reader's Show Red Letters setting determines whether the spans are displayed. Always verify a representative full and partial speech range against the target edition when checking app rendering.
