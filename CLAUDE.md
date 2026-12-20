# cv-barbetti

Repository storing all versions of Matteo Barbetti's CV: professional (actively maintained) and academic (legacy, frozen).

The repository is **public on GitHub** (`mbarbetti/cv-barbetti`) and this file is committed with it. Never store client names, vendor/product names, unpublished figures, contact details beyond what the CVs already show, or any machine-specific path here.

## Purpose

Keep the professional CV aligned with one career goal: grow as an **AI consultant** in industrial contexts, moving from senior consultant towards **tech lead**, with a visible **R&D / innovation** thread. Content work (summary, experience, skills) must serve this positioning; layout work is secondary.

## Positioning brief (professional CV)

Core message: *Matteo turns expensive, expert-only simulation software into decision-making products.* Three layers, each mapped to work actually delivered at Accenture (oil & gas, plus Utilities):

| Layer | What is built | Client value |
|---|---|---|
| **Enable** | Cloud/SaaS applications exposing licensed simulation software | Wider, governed access without local setup |
| **Optimize** | Data-driven calibrators and production optimizers on top of the simulator | Models matching field data; better operating decisions |
| **Accelerate** | AI surrogate models and a simulation orchestrator that generates training data | Optimization loops that are affordable to run |

Supporting threads:

- **Continuity with research:** the PhD (GAN surrogates for LHCb detector simulation, orchestration across on-premise/cloud/HPC) is the same pattern applied to a different simulator. Earlier roles should be worded to reinforce this, not to stand apart.
- **Leadership:** coordinates a small team (data scientists and software engineers), acts as Accenture-side project lead and client entry point for requests and delivery, mentors junior colleagues. There is no formal management title: say "coordinate", "act as project lead", never "manager".
- **R&D / emerging tech:** HPC and quantum scalability of optimization problems (internal PoC), GenAI and agentic AI (including a document-retrieval + geospatial-data assistant for risk assessment on public utility networks; confirm its status before wording it as delivered).
- **Business and communication:** designs project offers for AI/GenAI initiatives: sizes the delivery team (Data Scientists, Full-Stack Developers, ML Engineers), safeguards the project margin for Accenture, proposes alternative options to match client requirements, and defends the offer with clients; crafts project narratives for technical and non-technical audiences. Confirm the exact name of the third role ("dmle", read as ML Engineer) before it is treated as settled. State it as experience, not outcomes: no win counts, no pricing or budget figures, no claims on estimation methods that Matteo has not described.
- **Official title** is "Senior Data Scientist" under the Accenture entry (both CVs); only the headline/tagline changes. Headline: "AI Consultant" in both CVs (visual: job title; ATS: "AI Consultant | Data Scientist | ..." to keep the title recruiters search for). Not "AI Engineer": it reads as software/MLOps and blurs the line with the Full-Stack and ML Engineers sized in the offers. The scientific-ML depth and the focus on client value creation live in the Summary, not in the title.
- **Visual CV is the brief version** of the ATS narrative: same claims and numbers, fewer bullets (offers and narratives merged, R&D merged, training dropped). Since it is edited on Overleaf, changes are delivered as snippets to paste, not by editing `professional-cv/main/src/main.tex` locally, unless asked.

## Content rules

- **Confidentiality:** describe clients' domain generically ("oil & gas", "public utility networks"). No client, vendor, product or project names; no figures that could identify a client.
- **No invented facts.** Team sizes, project counts and impact figures come from Matteo. Quantified results are written as "up to" and must keep their meaning (state what was measured against what, when known). If a number is unclear (e.g. estimated vs measured in the field), ask before using it.
- **Do not claim wins that did not happen** (e.g. report contributions to proposals, not outcomes).
- **GenAI claims** only for work actually built; otherwise "exploring" or omit.
- **Tense:** current role in present tense, past roles in past tense, in both CV variants.
- **Visual CV and ATS CV must stay content-consistent:** same claims, same numbers, same role titles. The ATS version carries the longer wording and the keyword-rich skills list.
- Keep the visual CV within 2 pages; when adding content, trim lower-priority items (earlier roles, outreach) instead of shrinking fonts or spacing.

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

Each CV variant has a `src/` directory with LaTeX sources and a compiled PDF (`cv-barbetti.pdf`) at the variant root. The visual professional CV also has `img/` (profile photo, flag icons).

### Academic CVs (`academic-cv/`)
Legacy, frozen, kept for historical reference. `main/` is the most complete one, modularised into section files; the application-specific variants are self-contained snapshots. The INFN variant also holds publication-list sources under `papers/`, with compiled outputs at the `infn-applications/` root. Do not edit unless asked.

### Professional CV, visual (`professional-cv/main/`)
Based on the **Forty Seconds CV** template (`fortysecondscv.cls`, bundled in `src/`). Two-column layout with sidebar, profile photo, icon-based skills. Image paths are relative to the Overleaf project root (`professional-cv/main/img/...`).

### Professional CV, ATS (`professional-cv/ats-version/`)
Single-column, `article` class, plain selectable text in logical reading order, no tables or graphics for content, and a few decorative FontAwesome icons that never carry essential information. Built to pass applicant-tracking screening.

**Style mirrors `academic-cv/main`** (same layout: small-caps headings with rule, content indented under each section, institution/role entry macros, running header, "page x of y" footer). Differences are deliberate: accent color is the visual CV's navy blue `#024374` (not the academic red `#990000`) so the two professional CVs look like one family; 10pt body to fit 2 pages, bullets instead of the academic prose entries, no skill/language tables (some ATS parsers read table columns out of order), `glyphtounicode` for clean text extraction and microtype font expansion off (it can make parsers merge words). Everything under a section is aligned on the same 0.5cm indent: `cvcontent` sets it with `\leftskip`, which lists ignore, so `itemize` gets the same value through `labelindent` (keep the two in sync). Do not reintroduce `lmodern` (no bold small caps, so headings lose their style). Keep it at 2 pages.

## Workflow

- **Visual CV:** edited on Overleaf; changes arrive via a merge from Overleaf's auto-generated branch (`overleaf-YYYY-MM-DD-HHMM`) into `main`. **Do not compile it locally.** When asked for changes, provide LaTeX snippets to paste into Overleaf, or edit the source and tell the user to sync.
- **ATS CV:** edited locally in `professional-cv/ats-version/src/main.tex` and compiled with `pdflatex`. When content changes in the visual CV, mirror them here manually (and vice versa for content decisions). Build (two passes, for the page-count footer), from `professional-cv/ats-version/src/`:
  ```
  pdflatex -interaction=nonstopmode -jobname cv-barbetti -output-directory .. main.tex
  ```
  This writes `../cv-barbetti.pdf`; delete the `cv-barbetti.aux/.log/.out` it leaves in `ats-version/`. After building, check the page count (2), that there is no orphaned entry header at a page bottom, and that the extracted text has no merged words (e.g. with macOS PDFKit or `pdftotext`; look for tokens of 20+ letters). A bullet whose first line is justified very tightly can extract as `Prepareprojectoffers...`: reword it rather than ignoring it. Ghostscript's `txtwrite` produces false positives, so do not rely on it alone.
- **English level:** stated as "Fluent (professional)" in the ATS CV. Keep the visual CV consistent with it (its dot rating must not read as intermediate). The frozen academic CVs say "Advanced"; leave them as they are.
- **Commits:** never commit unless explicitly asked.

## Setup

- LaTeX distribution with `pdflatex` (a full TeX Live/MacTeX install; the ATS CV needs `fontawesome5`, `microtype`, `titlesec`, `enumitem`, `soul`, `fancyhdr`, `lastpage`, `datetime`, `needspace`, `helvet`). On macOS the binaries live in the TeX distribution's `bin` folder, which may not be on `PATH` in non-login shells: record its location in `.claude/local.md`.
- Machine-specific settings (paths, TeX binaries) go in `.claude/local.md` at the repo root; it is gitignored and must never be committed.

## Conventions

- PDF and source are always committed together; the PDF is the canonical output of the current source.
- PDFs use hyphens in filenames. The canonical CV of each variant is `cv-barbetti.pdf` (the directory disambiguates); application CVs embed institution and program (`cv-{city}-{program}.pdf`).
- Build artifacts (`*.aux`, `*.log`, `*.bbl`, etc.) are gitignored.
- `README.md` is the public navigation index linking every PDF and source on GitHub. Keep it in sync whenever a CV is added, renamed or moved; it lists the professional CV first, then the legacy academic CVs. Avoid "latest"-style labels for the legacy entries.
- Positioning notes, strategy and unverified figures live in this file only as principles, never as client-specific detail or numbers.
