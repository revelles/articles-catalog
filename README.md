# Articles Catalog

This repository tracks published and draft articles.

## Structure

```
articles-catalog/
├── catalog.xlsx
├── catalog.md
├── published/
├── drafts/
└── metadata/
```
- Use Markdown (`.md`) for each article.
- Export PDFs when publishing to `metadata/pdfs/`.
- Keep both `catalog.xlsx` (sortable) and `catalog.md` (readable).

## PDF Export (when publishing)

- From your editor or browser print-to-PDF.
- Save as `metadata/pdfs/<slug>.pdf` and commit.

## Authorship Security (optional)

- Consider storing SHA-256 hashes in `metadata/sha256_hashes.txt`.
