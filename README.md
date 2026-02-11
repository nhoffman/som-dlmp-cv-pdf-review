# SOM-DLMP CV PDF Review (Codex Skill)

Review faculty CVs (PDF) for conformance to the SOM-DLMP CV template outline and produce a conformance report that lists **only** the sections needing correction.

## Install to Codex

Codex discovers skills from `~/.codex/skills/`.

### Option A: Copy (recommended)

```bash
cp -R /path/to/som-dlmp-cv-pdf-review ~/.codex/skills/
```

### Option B: Symlink (keeps repo as source of truth)

```bash
ln -s /path/to/som-dlmp-cv-pdf-review ~/.codex/skills/som-dlmp-cv-pdf-review
```

Restart Codex (or reload skills) after installing.

## Use

In Codex, ask something like:

- “Review `MyCV.pdf` for SOM-DLMP CV template conformance and write the report file.”

This repo includes the SOM-DLMP template files for reference:

- `assets/SOM-DLMP_CV_template_20260129_outline.md`
- `assets/SOM-DLMP_CV_template_20260129.docx`

The skill:

- Renders all pages for visual inspection with `pdftoppm -png ...`
- Optionally extracts searchable text with `pdftotext ...`
- Enforces **chronological order** (oldest → newest) for dated entries
- Writes the report to `output/doc/cv-conformance/<cv_basename>_som-dlmp_conformance.md`

## Requirements (for best results)

- Poppler tools: `pdftoppm`, `pdftotext`
  - macOS (Homebrew): `brew install poppler`
