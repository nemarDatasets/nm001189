[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001189-blue)](https://doi.org/10.82901/nemar.nm001189)

# Identifying conceptual neural responses to symbolic numerals

## Overview

Raw `68`-electrode BioSemi ActiveTwo BIDS-EEG dataset (`BIDS 1.10.0`, `DatasetType: raw`, `.bdf` at `512.0 Hz`) mirroring the Dryad data release (`https://doi.org/10.5061/dryad.1zcrjdg13`, `Version 7`, `CC0-1.0`) accompanying Retter, Eraßmy, & Schiltz (2024, *Proceedings of the Royal Society B: Biological Sciences*, `291`:`20240589`, `https://doi.org/10.1098/rspb.2024.0589`; preprint `https://doi.org/10.1101/2023.07.04.547627`).

- **Participants (`15` of `15` study & Dryad subjects, none excluded):** `15` healthy adults (`sub-01` through `sub-15`, matching upstream `NumberShape_S01`–`S15`; `13` female, `2` male; `13` right-handed, `2` left-handed; `3`-year age brackets `18-20` to `30-32` years populated in `participants.tsv` from upstream `README.md`).
- **Recordings and task naming (`15` BDFs, `10.116936` hours total):** `1` continuous BioSemi `.bdf` recording per participant (`sub-01`..`sub-15`, `task-numbershape`), all `15` accompanied by `*_events.tsv` (`task-numbershape_events.json`). Upstream file `NumberShape_S05_cutUnusedFirstBlock.bdf` (`sub-05`) had its unused initial block (recorded without glasses) cropped upstream (`263`–`3017 s`) and is named `sub-05_task-numbershape_eeg.bdf` under the unified `task-numbershape` entity.

## EEG acquisition, channel layout, and condition triggers

- **Hardware & channels (`512.0 Hz`, University of Luxembourg, `50 Hz` mains):** Recorded on a **BioSemi ActiveTwo** system (`CMS/DRL` reference/ground loop, `104 Hz` hardware anti-aliasing filter) using `68` active scalp electrodes (`64` standard `10-20` scalp channels `Fp1`..`O2` plus `4` occipitotemporal/inion active electrodes `PO9`, `I1`, `I2`, `PO10` recorded on `EXG1`–`EXG4`, typed `EEG`), `4` unconnected external channels (`EXG5`–`EXG8`, typed `MISC`), and `1` `Status` trigger channel (`TRIG`).
- **Condition triggers (`12` experimental conditions, `3` x `50 s` sequences per condition at `7.5 Hz` base / `3.75 Hz` asymmetry):** `11`–`14` = parity alternation (`1 font`, `10 fonts`, `10 mixed`, `20 drawn`), `21`–`24` = small physical-difference control, `31`–`34` = large physical-difference control. As documented in the upstream `README.md`, raw BDF files preserve four single-trial trigger codes corrected during upstream preprocessing (`sub-06`: `38->34`; `sub-10`: `28->24` plus one missing `21` trigger at `1229.0879 s`; `sub-13`: `37->34`; `sub-15`: `36->32`). Stimulus `.jpg` images (`Stimuli.zip`) remain at `https://doi.org/10.5061/dryad.1zcrjdg13`.

## Citation, licence, and ethics (`2026-12-11`)

- **Source dataset (`SourceDatasets`):** Talia L. Retter, Lucas Eraßmy, & Christine Schiltz (2024). *Identifying conceptual neural responses to symbolic numerals* (`Version 7`). Dryad, `https://doi.org/10.5061/dryad.1zcrjdg13`.
- **Associated publications:** Retter, T. L., Eraßmy, L., & Schiltz, C. (2024). *Proc. R. Soc. B*, `291`:`20240589`, `https://doi.org/10.1098/rspb.2024.0589`; preprint `https://doi.org/10.1101/2023.07.04.547627`.
- **Licence:** `CC0-1.0` (CC0 1.0 Universal Public Domain Dedication; see `LICENSE`).
- **Ethics approvals (`EthicsApprovals`):** `"Each participant was tested individually, following signed, informed consent, with procedures approved by the Ethical Review Panel of the University of Luxembourg (ERP 20-057), and consistent with the Code of Ethics of the World Medical Association (Declaration of Helsinki)."` (verbatim from the Ethics statement of Retter et al., 2024, `https://doi.org/10.1098/rspb.2024.0589`).

## Derivatives

- `derivatives/neuralreport/`: Automated 4-file signal quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`) generated with `NeuralReport`; covered under the repository `CC0-1.0` dedication.
