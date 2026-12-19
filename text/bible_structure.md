# SQLite format reference

This reference describes the bundled KJV SQLite file available through **Save KJV to local**. It contains translation metadata, verse text, and section headings. The separate Bible study database has its own structure.

- **meta_data** identifies the translation.
- **stories** anchors section headings to verses.
- **verses** stores scripture text and its references.
- **osis** is the book identifier used in queries. Use it with chapter and verse to locate a passage.

### Example

```sql
SELECT verse, content
FROM verses
WHERE osis = 'John' AND chapter = 3
ORDER BY verse;
```

SQLite manages internal tables such as sqlite_sequence.
