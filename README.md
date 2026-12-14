[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001431-blue)](https://doi.org/10.82901/nemar.nm001431)

# Data from: Stabilizing brain-computer interfaces through alignment of latent dynamics

## What this dataset is

This BIDS `ieeg` derivative dataset contains human intracortical brain-computer interface (iBCI) recordings from participant `sub-T11` enrolled in the BrainGate2 pilot clinical trial (NCT00912041), released on Dryad alongside Karpowicz et al. (2025, *Nature Communications*, doi:10.1038/s41467-025-59652-y).

During two research sessions (`ses-01` and `ses-02`), the participant performed a 2D center-out cursor control task to four targets using 192-channel dual Utah microelectrode arrays.

## Source and license

- **Upstream source**: https://datadryad.org/dataset/doi:10.5061/dryad.q83bk3jtp (`doi:10.5061/dryad.q83bk3jtp`, version `5`)
- **License**: `CC0-1.0`
- **Companion publication**: Karpowicz, B. M., Ali, Y. H., Wimalasena, L. N., et al. (2025). *Stabilizing brain-computer interfaces through alignment of latent dynamics*. Nature Communications, doi:10.1038/s41467-025-59652-y (preprint: doi:10.1101/2022.04.06.487388).

## Converted vs. omitted upstream files

- **Converted**: Both human NWB sessions in the Dryad release (`session1.nwb` -> `ses-01`, `session2.nwb` -> `ses-02`) were converted into continuous 50 Hz `IEEE_FLOAT_32` BrainVision `ieeg` recordings (`acq-neural`: `192` channels `UTAH001`-`UTAH192` of 20 ms binned threshold crossings `spk/20ms`), companion 50 Hz behavioral kinematics in `acq-kin` BrainVision `MISC` channels (`cursor_pos`, `target_pos`, `cursor_vel`, `block_num`, `cond_id`), and `1,116` trial events (`472` in `ses-01`, `644` in `ses-02`) in `*_events.tsv`.
- **Omitted**: The original `.nwb` containers were omitted after extracting all neural, behavioral, and trial arrays into BIDS-iEEG/BrainVision (and synthetic `1900-*` NWB reference timestamps were not carried into `scans.tsv`, where `acq_time` is `n/a`). No non-human primate data are present in this Dryad release.

## Contents

- **Participants**: `1` (`sub-T11`; `age` and `sex` set to `n/a` in `participants.tsv` to protect clinical trial cohort privacy).
- **Sessions & duration**: `2` sessions (`ses-01`: `63,157` samples / `1,263.14 s` / `472` trials; `ses-02`: `86,531` samples / `1,730.62 s` / `644` trials), totaling **0.8316 hours**.
- **Channels**: `192` `SEEG`-typed Utah-array binned threshold-crossing channels per session at `50 Hz` (`20 ms` bins).

## Preprocessing & conversion

Upstream preprocessing downsampled 30 kHz recordings and extracted threshold-crossing spike counts in 20 ms bins (`50 Hz`). During BIDS conversion, `binned_spikes` matrices were written as `IEEE_FLOAT_32` BrainVision `acq-neural` `.vhdr`/`.vmrk`/`.eeg` files, continuous cursor/target kinematics were exported to companion `acq-kin` BrainVision `MISC` channels, and `intervals/trials` were exported to `*_events.tsv`.

## Ethics

> Permission for this study was granted by the U.S. FDA (Investigational Device Exemption #G090003) and the IRBs of Massachusetts General Hospital, Providence VA Medical Center, and Brown University. The participant gave informed consent to the study and the resulting publications. Every experiment involving animals, human participants, or clinical samples have been carried out following a protocol approved by an ethical commission. Each human participant gave informed written consent.

Source: Karpowicz et al. (2025), *Nature Communications*, doi:10.1038/s41467-025-59652-y.
