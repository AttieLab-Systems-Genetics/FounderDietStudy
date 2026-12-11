# Founder Diet Study Data Harmonization

This repository uses [foundrHarmony](https://github.com/byandell-sysgen/foundrHarmony) to take raw data from the Attie Lab Founder Diet Study and produce harmonized datasets for downstream analysis and interactive Shiny apps.

## Repository Layout

- [`DataHarmony.Rmd`](DataHarmony.Rmd): Primary driver script that harmonizes raw datasets and binds them into RDS objects for Shiny tools.
- [`R/`](R/): Study-specific harmonization functions (`PhysioHarmony`, `MetHarmony`, `LivRnaHarmony`, `LipidHarmony`, `EnrichHarmony`, `Enrich3Harmony`, `LivEnrichHarmony`) called by `DataHarmony.Rmd`.
- [`data/`](data/): Data manifests and documentation:
  - [`data/RawData/source.csv`](data/RawData/source.csv) and [`data/RawData/ReadMe.md`](data/RawData/ReadMe.md)
  - [`data/HarmonizedData/ReadMe.md`](data/HarmonizedData/ReadMe.md)
- [`modules/`](modules/): WGCNA module construction scripts ([`WGCNA.Rmd`](modules/WGCNA.Rmd), [`WGCNAmixed.Rmd`](modules/WGCNAmixed.Rmd), [`WGCNAmixed_Data.Rmd`](modules/WGCNAmixed_Data.Rmd)) used to build `traitModule.rds`.
- [`deploy/`](deploy/): Active Posit Connect Shiny app deployment bundles:
  - [`deploy/FounderDietStudy/`](deploy/FounderDietStudy/) — deployed at <https://connect.doit.wisc.edu/FounderDietStudy/>
  - [`deploy/FounderLiverDietStudy/`](deploy/FounderLiverDietStudy/) — deployed at <https://connect.doit.wisc.edu/FounderLiverDietStudy/>
- [`inst/chats/`](inst/chats/): Working notes and prompts for repository maintenance and harmonization runs.
- [`archive/`](archive/): Legacy 2023–2024 exploratory scripts (`analysis/`), standalone Shiny/SQLite prototypes (`shiny/`), and frozen v1.4 deployment bundles (`deploy/`).

## Archived Data

Raw and harmonized data files are archived on
[UW-Madison ResearchDrive](https://it.wisc.edu/services/researchdrive/)
(Attie Lab access)
and
[Shared Google Drive](https://drive.google.com/drive/u/1/folders/0AGugqlk2Del8Uk9PVA)
(limited invitations):

- `RawData`: Data collated by Mark Keller (much copied from the [Founder diet data Google Drive](https://drive.google.com/drive/u/1/folders/1v2xyz0s0ELYkEwMdEOMjAvLVWJA1OkGG)).
- `HarmonizedData`: Harmonized datasets produced via `DataHarmony.Rmd`.

See
[founder_diet_study](https://github.com/AttieLab-Systems-Genetics/founder_diet_study)
for details on the data.

## Contact

Brian S. Yandell <brian.yandell@wisc.edu>
