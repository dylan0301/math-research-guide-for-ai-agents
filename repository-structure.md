# How to organize a mathematics repository

## Find the active sources

Identify the main TeX file, included chapters, bibliography, figure sources, and any proof database or certificates. Trace each claim to the file that establishes it. When sources disagree, flag the discrepancy and check which argument is valid before carrying a change forward.

## Directory template

Preserve a working layout. For a new paper, use the entries that fit the project.

| Path | Purpose |
| --- | --- |
| `README.md` | Current result, PDF link, dependencies, and build instructions |
| `AGENTS.md` | Project instructions for AI-assisted work |
| `main.tex` | Manuscript entry point |
| `main.pdf` | Compiled paper when the project tracks it |
| `preamble.tex` | Packages and formatting |
| `macros.tex` | Mathematical notation |
| `chapters/` | Individual sections or chapters |
| `figures/` | Editable drawings and generators |
| `references.bib` | Bibliography |
| `verification/` | Checkers and certificates |
| `data/` | Mathematical input data |
| `reports/` | Dated research notes and reviews |
| `Makefile` | Build and verification commands |
| `.github/workflows/` | Automated checks |
| `.gitignore` | Temporary files excluded from Git |

## Keep versions distinct

- **Active documents.** Record the entry point and output for each live paper, appendix, or set of notes. Correct shared arguments in every affected version within scope, at the appropriate level of detail. Flag affected versions outside scope.
- **Generated files.** Keep editable sources and document how to regenerate figures, data, and PDFs. Rebuild derived files from their inputs.
- **Historical material.** Preserve dated reports, superseded proofs, and archived certificates. Identify the revision each report describes.

For example, a short article and its longer research notes may both need a corrected hypothesis. A report reviewing an earlier commit should retain the statement it reviewed.
