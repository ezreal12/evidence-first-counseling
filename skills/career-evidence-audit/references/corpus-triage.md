# Corpus triage

Do this before reading evidence. The goal is to know which files can be trusted, which are stale, and which are duplicates.

## 1. Trust order

Read in this order and stop when the current file answers the question:

1. authoritative errata / corrections
2. latest handoff
3. latest investigation
4. worklog
5. current research (v2/v3)
6. integration map with its caveats section
7. partially superseded research (v1)
8. primary source records (raw postings, raw transcripts)
9. derived corrections + match data
10. plans and portfolio documents

If a file declares another file authoritative, follow the declaration.

## 2. Stale detection

A file is stale when any of these is true:

- its `generated_at` predates the latest correction date
- it lacks the `_regenerated` marker that sibling files have
- its note disagrees with the current file's own values (range, count, grade)
- a newer document says the old one is superseded

Record stale files and exclude them from the ledger. Do not silently use them.

## 3. Duplicate detection

Two copies of the same document are common. Compare by hash and size:

```powershell
Get-FileHash -Algorithm SHA256 path\to\a.md
Get-FileHash -Algorithm SHA256 path\to\b.md
```

If identical, cite one canonical path and say so. If not identical, find which copy the design used and state the canonical one.

## 4. Do-not-use list

Never use as evidence:

- an archive of rejected verification reports
- a file the errata declares untrustworthy
- a file whose own text says its numbers are unverified
- a plan, spec, or research document

These can be cited only as "a claim exists here", never as "this was done".

## 5. Reproduction limits

If the corpus has no git history and no baseline directory, the documented reproduction commands cannot run.
Say so. Use the committed outputs only, and mark the reproduction limitation in the final document.

## 6. Coverage limits

Compute and state:

- total files vs files actually read
- valid sample size after duplicates and noise
- missing sections (e.g. preferred qualifications not collected, image-only postings)

A sample of 59 is not the market. Write the number every time.

## 7. Private vs public

Count how many work artifacts are private. If the ratio is 100% private, the audit's finding is about visibility, not capability. Say it in those words.

## 8. Summary vs table

If a document's summary sentence disagrees with its own table, use the table and add a footnote. Do not average them.
