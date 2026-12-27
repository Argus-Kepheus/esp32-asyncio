# Evaluate a Chinese version of the documentation

- **Added:** 2026-12-27
- **Priority:** low; not part of the 2026-12-29 work
- **Next review:** end of March 2027, then about every three months

## Why

The ESP32 has a large community in China, so a Simplified Chinese version could
bring more readers. English, Portuguese and Spanish are enough for now: every
additional language must be kept in step with each documentation change.

This item is a periodic **evaluation**, not a decision to translate.

## At each review

Look at:

- visits and referring sites in the repository's **Insights > Traffic** page on
  GitHub, which covers only the last 14 days;
- stars, forks, issues or messages from Chinese-speaking readers;
- how much work the three current languages have needed since the last review;
- whether someone who reads Chinese can check the translation.

Then record the date and conclusion below, and set the next review date.

## If it becomes worthwhile

1. Start small: translate only the project overview (`docs/<LANG>/README.md`)
   if the maintainer agrees. The validator currently requires every registered
   language to have all four documents, so that rule would need to change first.
2. For a full version, follow "Adding another language" in
   [`docs/README.md`](../docs/README.md) and add the Chinese labels to
   `tools/generate_docs.py`.

## Review log

| Date | Conclusion |
| --- | --- |
| 2026-12-27 | Not now; keep EN, PT and ES |
