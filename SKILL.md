---
name: som-dlmp-cv-pdf-review
description: Review faculty CVs in PDF format for conformance to the SOM-DLMP CV template outline (sections, labels, and ordering). Use when asked to check a CV against `SOM-DLMP_CV_template_20260129_outline.md` (or an equivalent outline) and to produce a report listing only the sections needing correction, including required changes. Enforce chronological ordering (oldest → newest) for dated entries within every relevant section/subsection.
---

# SOM-DLMP CV PDF Review

Goal: Produce a **conformance report** for a faculty CV (PDF) against the SOM-DLMP CV outline, listing **only** the sections that need correction and what to change.

## Inputs

- CV in PDF format (path provided by user).
- Template outline in Markdown (prefer user-provided path; if not provided, look for a local file named like `SOM-DLMP_CV_template_*_outline.md`).

## Non-negotiable rules

- Preserve the outline’s **major and minor labels** and **ordering** (e.g., `1.` … `18.`, plus `a)`, `b)`, `a.` where applicable).
- Enforce **chronological order** (oldest → newest) for all **dated** entries, including within tables and lists.
- Output must be a list of **sections needing correction only** (do not list conforming sections).

## Workflow

1. Read the outline and note the expected hierarchy (major sections + subsections).
2. Extract/inspect the PDF content.
   - Prefer rendering all pages to images in one command, then visually inspect:
     - `pdftoppm -png "<cv.pdf>" tmp/pdfs/cv_page`
     - Inspect `tmp/pdfs/cv_page-1.png`, `tmp/pdfs/cv_page-2.png`, etc.
   - Optionally extract text for search/copy/paste:
     - `pdftotext "<cv.pdf>" tmp/pdfs/cv.txt`
3. For each section/subsection in outline order, check:
   - **Presence** (optional sections may be omitted if truly not applicable).
   - **Order** (matches the outline).
   - **Labeling** (matches label style and numbering/lettering).
   - **Placement** (content belongs under the correct heading).
   - **Chronology** (oldest → newest for dated entries).
4. Emit the conformance report using the template in `references/report-template.md`, filling only sections that have issues.

## Output format

- Use the report template in `references/report-template.md`.
- Fill:
  - `Issue:` with what is wrong.
  - `Required change:` with a concrete fix instruction (reorder, relabel, move content, add missing required fields, remove inapplicable sections, etc.).

## Output artifact (required)

- Always write the completed conformance report to a Markdown file.
- Default location:
  - `output/doc/cv-conformance/<cv_basename>_som-dlmp_conformance.md`
    - Example: `output/doc/cv-conformance/CV_FRAZON_26-0112_som-dlmp_conformance.md`
- Create the directory if missing.
- In the chat response, include the output file path (and optionally a 1–3 bullet summary), but treat the **file** as the canonical deliverable.
