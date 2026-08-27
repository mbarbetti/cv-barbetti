# cv-barbetti

Repository storing all versions of Matteo Barbetti's CV — academic (legacy) and professional (actively maintained).

## Repository structure

```
cv-barbetti/
├── academic-cv/
│   ├── main/               # Canonical academic CV (modular section files)
│   ├── phd-applications/   # Frozen CVs for PhD applications (Ferrara, Florence)
│   └── infn-applications/  # Frozen CV for INFN job application + standalone publication lists
└── professional-cv/
    ├── main/               # Visual CV (Overleaf, fortysecondscv two-column template)
    └── ats-version/        # ATS-first single-column CV (plain article class, pdflatex)
```

Each CV variant contains a `src/` directory with LaTeX sources and a compiled PDF committed to the repo root of that variant. The visual professional CV also has an `img/` directory with profile photos, institutional logos, and flag icons for language display.

## CV tracks

### Academic CVs (`academic-cv/`)
These are legacy versions, kept for historical reference and no longer actively updated. They were created for PhD and INFN fellowship applications. The `main/` subdirectory holds the most complete academic CV, modularised into section files (`education.tex`, `publications.tex`, `experience.tex`, etc.). The application-specific variants are self-contained single-file snapshots.

The INFN variant includes a dedicated `papers/` subfolder holding the LaTeX sources for standalone publication compilations (`all_papers.tex`, `selected_papers.tex`); the compiled outputs (`all-papers.pdf`, `selected-papers.pdf`) sit at the `infn-applications/` root.

### Professional CV — visual (`professional-cv/main/`)
Actively maintained. Hosted on Overleaf and based on the **Forty Seconds CV** template (`fortysecondscv.cls`, bundled in `src/`). Two-column layout with sidebar, profile photo, icon-based skill display. The compiled PDF (`cv-barbetti.pdf`) is committed alongside the source after each Overleaf sync.

### Professional CV — ATS (`professional-cv/ats-version/`)
Single-column, ATS-friendly version compiled with `pdflatex` using the standard `article` class. No photo, no sidebar, no graphical skill/language bars — pure selectable text in logical reading order. Styled after `academic-cv/main` (small-caps section headings with rules, a restrained blue accent, and a few decorative FontAwesome icons that never carry essential information). Produced to pass automated recruiter screening tools alongside the visual version. Edited locally (not on Overleaf). The compiled PDF (`cv-barbetti.pdf`) should be committed after each rebuild.

## Workflow

### Visual CV
Edited on Overleaf. Changes flow into this repo via a merge from Overleaf's auto-generated branch (e.g. `overleaf-YYYY-MM-DD-HHMM`) into `main`. Local commits are used for housekeeping (updating the README index, link fixes, etc.).

Do not compile the visual CV locally — edits happen in Overleaf.

### ATS CV
Edited locally in `professional-cv/ats-version/src/main.tex` and compiled with `pdflatex`. When content changes in the visual CV (new role, certification, etc.), mirror the relevant updates here manually.

One field requires manual verification before each submission: the English CEFR level (currently marked with a comment in `main.tex` — the visual CV uses a 3/5 dot rating that does not map unambiguously to a CEFR band).

### Academic CVs
Frozen; edits are unlikely.

## Conventions

- PDF and source are always committed together; the PDF represents the canonical output of the current source.
- All PDFs use hyphens in filenames. The canonical CV in each variant directory is named `cv-barbetti.pdf` (e.g. `academic-cv/main/`, `professional-cv/main/`, `professional-cv/ats-version/` each hold their own `cv-barbetti.pdf`); the directory disambiguates them, so filenames are not unique across the repo.
- Application CVs instead embed the target institution and program in the filename (`cv-{city}-{program}.pdf`).
- Build artifacts (`*.aux`, `*.log`, `*.bbl`, etc.) are gitignored.
- The README is the navigation index, linking every PDF and its source on GitHub. It lists the professional CV first (visual and ATS variants, labeled by purpose) and the legacy academic CVs after. Keep it in sync whenever a CV is added, renamed, or moved; avoid "latest"-style labels for the legacy academic entries.
