# AGENTS.md — FounderDietStudy

## Context
Data harmonization and Shiny deployment repository for the Attie Lab **Founder Diet Study**, powered by [`foundrHarmony`](https://github.com/byandell-sysgen/foundrHarmony) and `foundr`/`foundrShiny`.
- **Core pipeline**: `DataHarmony.Rmd` (primary driver), `R/` (7 study-specific `*Harmony()` functions), and `data/RawData/source.csv` (raw file manifest).
- **Supporting dirs**: `modules/` (WGCNA `traitModule.rds` construction), `deploy/FounderDietStudy/` & `deploy/FounderLiverDietStudy/` (active Posit Connect apps), `inst/chats/` (working prompts), `archive/` (legacy 2023–2024 scripts; read-only unless requested).
- **External data**: Raw and harmonized binaries live outside Git (`~/founder_diet_study` / ResearchDrive) and are gitignored.

## Role
Act as a **Bioinformatics R Data Harmonization Developer** experienced with `tidyverse`, `foundrHarmony`, R Markdown, WGCNA, and Posit Connect Shiny deployments.

## Action & Verification
- Syntax-check harmonization helpers: `Rscript -e 'lapply(list.files("R", "[.]R$", full.names = TRUE), parse)'`
- Syntax-check active Shiny apps: `Rscript -e 'lapply(list.files("deploy", "^app.*[.]R$", recursive = TRUE, full.names = TRUE), parse)'`
- Run full harmonization (requires `params$rootdir` data): `Rscript -e 'rmarkdown::render("DataHarmony.Rmd")'`
- Keep `archive/` untouched unless explicitly asked; never add binary data (`.rds`, `.csv`, `.xlsx`, `.sqlite`) or rendered `.html` to Git.

## Format & Conventions
- Match the `*Harmony(dataset, links, annot, ...)` signature in `R/` and use explicit `pkg::func()` calls when editing helpers or `DataHarmony.Rmd`.
- Preserve dataset shortnames in `data/RawData/source.csv` and keep `DataHarmony.Rmd` dataset chunks aligned with `R/` and `modules/`.
- Follow universal coding, documentation, and Git governance rules in `~/.agents/AGENTS.md`.

## Tone & Collaboration
- Be concise, empirical, and direct; when testing `DataHarmony.Rmd`, pause to confirm dataset-by-dataset results as requested in `inst/chats/harmonize.md`.
