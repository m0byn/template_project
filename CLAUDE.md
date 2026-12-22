# CLAUDE.md: code repository

Analysis code of one research project, written in Quarto. In the usual layout this repository is `code/` inside the project folder, next to `data/` (not in git) and `text/` (the writing repository; its `sync.R` copies figures and tables from `output/`).

## Project

Project description, data and research design:

@project.md

## Files and workflow

- File numbering by task and the workflow: README.md.
- Every `.qmd` starts as a copy of `quarto-files/quarto-coding-file-template.qmd` and follows these conventions:

@quarto-files/quarto-coding-file-template.md

- Paths and helpers come from `r-scripts/shared.R` (`path$...`, `save_figure()`, `save_table()`).
- Render with `render('<file-name>')` from `r-scripts/qmd-rendering.R`; output goes to `rendered-files/`.
