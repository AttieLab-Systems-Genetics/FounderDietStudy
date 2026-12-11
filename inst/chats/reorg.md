# Reorganize Repo

**Prompt:**

Create a plan to reorganize the repo:

- The goal of this repo is to use the package
[foundrHarmony](https://github.com/byandell-sysgen/foundrHarmony) to take raw data for the Founder Diet Study and produce harmonized data.
- The primary file to achieve this goal is `DataHarmony.Rmd`.
- This script has not been tested in awhile; that will be the job of another prompt.
- The files in this repo have accumulated over time, and several are legacy.
- Propose better organization of this repo. There are too many files on the top level.

---

## Reorganization Plan

### Goal

Refocus `FounderDietStudy` around its primary purpose—running [`DataHarmony.Rmd`](../../DataHarmony.Rmd) with [foundrHarmony](https://github.com/byandell-sysgen/foundrHarmony) to produce harmonized datasets from raw Founder Diet Study files—while reducing top-level clutter (from 100+ files/folders on disk down to the core files and clear subdirectories).

### Target Structure

```text
FounderDietStudy/
├── README.md                  # Updated overview focused on DataHarmony.Rmd & foundrHarmony
├── DataHarmony.Rmd            # Primary harmonization driver (kept at root)
├── .gitignore                 # Tightened rules (added local_archive/)
├── R/                         # Study-specific *Harmony() functions called by DataHarmony.Rmd
│   ├── Enrich.R
│   ├── Enrich3.R
│   ├── Lipid.R
│   ├── LivEnrich.R
│   ├── LivRna.R
│   ├── Met.R
│   └── Physio.R
├── data/                      # Tracked manifests & data READMEs only (binaries stay gitignored)
│   ├── RawData/
│   │   ├── ReadMe.md
│   │   └── source.csv
│   └── HarmonizedData/
│       └── ReadMe.md
├── modules/                   # WGCNA module construction referenced by DataHarmony.Rmd
│   ├── WGCNA.Rmd
│   ├── WGCNAmixed.Rmd
│   └── WGCNAmixed_Data.Rmd
├── deploy/                    # Active Shiny app deployment bundles (Posit Connect)
│   ├── FounderDietStudy/      # from deployNew/
│   └── FounderLiverDietStudy/ # from deployLiverNew/
├── inst/
│   └── chats/                 # Prompt/session notes (harmonize.md, reorg.md)
└── archive/                   # Legacy 2023–2024 scripts
    ├── analysis/              # Exploratory & superseded Rmds
    ├── shiny/                 # Standalone Shiny/SQLite prototypes & old app*.R
    └── deploy/                # Frozen v1.4 deploy/ and deployLiver/ folders
```

### File-by-File Disposition

#### 1. Keep at Top Level & Core Directories (Active Harmonization)

| Original Path | Destination | Rationale |
| :--- | :--- | :--- |
| `DataHarmony.Rmd` | *(kept at root)* | Primary entry point for data harmonization. |
| `README.md` | *(kept at root, updated)* | Updated to document `DataHarmony.Rmd`, `foundrHarmony`, and the reorganized layout. |
| `.gitignore` | *(kept at root, updated)* | Added `local_archive/`; left `inst/chats/` tracked. |
| `R/Enrich.R`, `Enrich3.R`, `Lipid.R`, `LivEnrich.R`, `LivRna.R`, `Met.R`, `Physio.R` | *(kept in `R/`)* | Study-specific `*Harmony()` callbacks invoked by `DataHarmony.Rmd`. |
| `data/RawData/source.csv`, `data/RawData/ReadMe.md`, `data/HarmonizedData/ReadMe.md` | *(kept in `data/`)* | Tracked data manifest and documentation. |

#### 2. Move to Dedicated Supporting Directories

| Original Path | Destination | Rationale |
| :--- | :--- | :--- |
| `WGCNA.Rmd` | [`modules/WGCNA.Rmd`](../../modules/WGCNA.Rmd) | Referenced in `DataHarmony.Rmd` for building `traitModule.rds`. |
| `WGCNAmixed.Rmd` | [`modules/WGCNAmixed.Rmd`](../../modules/WGCNAmixed.Rmd) | Referenced in `DataHarmony.Rmd` for mixed modules. |
| `WGCNAmixed_Data.Rmd` | [`modules/WGCNAmixed_Data.Rmd`](../../modules/WGCNAmixed_Data.Rmd) | Data prep split from `WGCNAmixed.Rmd` (Mar 2024). |
| `deployNew/` | [`deploy/FounderDietStudy/`](../../deploy/FounderDietStudy/) | Active Posit Connect deployment (`app.R`, `appSetup.R`, `help.Rmd`, `help.md`, `README.md`). |
| `deployLiverNew/` | [`deploy/FounderLiverDietStudy/`](../../deploy/FounderLiverDietStudy/) | Active Liver Posit Connect deployment. |

#### 3. Move to `archive/` (Legacy 2023–2024 Files)

- **`archive/analysis/` (Superseded & Exploratory Rmds):** `FounderDietStudy_Data.Rmd`, `FounderDietStudy.Rmd`, `FounderDietStudy_cor.Rmd`, `Derived.Rmd`, `metab.Rmd`, `skew.Rmd`, `time.Rmd`, `time2.Rmd`, `time_Enrich.Rmd`, `cor_acetoacetate.Rmd`.
- **`archive/shiny/` (Old Standalone Shiny & SQLite Prototypes):** `app.R`, `appOld.R`, `appMixedModule.R`, `foundrDietStudy.R`, `R/shinyMixedModule.R` → `archive/shiny/shinyMixedModule.R`, `metabshiny.Rmd`, `shinyMetab.Rmd`, `WGCNAcontrasts.Rmd`, `WGCNAresponse.Rmd`, `WGCNAshiny.Rmd`, `SQLite.R`, `SQLite.Rmd`, `inst/shinyTester/app.R` → `archive/shiny/shinyTester/app.R`.
- **`archive/deploy/` (Legacy v1.4 Deployments):** `deploy/` → `archive/deploy/deploy_v1.4/`, `deployLiver/` → `archive/deploy/deployLiver_v1.4/`.

#### 4. Local Untracked / Gitignored Root Clutter

- Deleted regenerable root-level `.html`, `.rds`, and `Rplots.pdf` files, as well as root `Enrich/`, `MixMod/`, `Module/`, and `deployNewOld/` RDS directories.
- Quarantined remaining non-HTML/RDS local root files (`auc.csv`, `gene_info.csv`, `PlaMetNames.csv`, `PlaMetNames.xlsx`, `traitData.csv`, `traitData.sqlite`, `traitSignal.csv`, `traitStats.csv`, `NIH RC2 diet grant complete.pdf`, root `rsconnect/`) in gitignored `local_archive/`.

### Decisions & Execution

1. **Legacy files:** Moved to `archive/` (`analysis/`, `shiny/`, `deploy/`).
2. **Deployment folders:** Consolidated under `deploy/` (`FounderDietStudy/` and `FounderLiverDietStudy/`).
3. **Local gitignored clutter:** Deleted regenerable root `.html` and `.rds` files; quarantined remaining local files in `local_archive/`.
4. **`inst/chats/`:** Kept tracked in Git.

All tracked moves were executed with `git mv`, cross-references in [`DataHarmony.Rmd`](../../DataHarmony.Rmd), [`README.md`](../../README.md), and [`deploy/FounderDietStudy/README.md`](../../deploy/FounderDietStudy/README.md) were updated, and the final tree and `git status` were verified.
