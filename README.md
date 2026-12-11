[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001304-blue)](https://doi.org/10.82901/nemar.nm001304)

# Cross-modal Distractor-Induced Deafness (Distractor-evoked ERPs)

## Overview

This BIDS dataset (`DatasetType = "raw"`) contains all `26` raw continuous scalp EEG recordings (`21.9340 hours` total at `500 Hz`) from the cross-modal distractor-induced deafness (DID) event-related potential (ERP) study by Hanke & Niedeggen (2026, *Brain and Cognition*, `10.1016/j.bandc.2026.106458`), converted from the version-pinned Mendeley Data release (`10.17632/33swrjzp5g.1`, Version `1`, `CC-BY-4.0`).

Participants performed a rapid serial auditory/visual presentation (RSAP/RSVP) task in which a visual cue signaled the onset of an auditory target embedded in a stream of `0`, `1`, `3–4`, or `5–6` preceding auditory distractors at a `0 ms` or `300 ms` cue–target stimulus-onset asynchrony (SOA).

## Source Provenance, Cohort Reconciliation (`41` Recruited -> `26` Deposited), and Scope

- **Upstream dataset release (exact version converted)**: Hanke, Sophie (2026). *Cross-modal Distractor-Induced Deafness (Distractor-evoked ERPs)*. Mendeley Data, Version `1` (issued `2026-02-04`), `CC-BY-4.0`, `https://doi.org/10.17632/33swrjzp5g.1`.
- **Companion publication**: Hanke, S., & Niedeggen, M. (2026). *Auditory distractor processing under concurrent visual cueing: ERP correlates of cross-modal distractor-induced deafness.* *Brain and Cognition*, 197, 106458 (`https://doi.org/10.1016/j.bandc.2026.106458`). Both Section 2 (*Methods*) and the *Data availability* statement of Hanke & Niedeggen (2026) explicitly cite `https://doi.org/10.17632/33swrjzp5g.1`.
- **Cohort and recording reconciliation (`N = 26` recordings across `sub-05`..`sub-49`)**:
  - In Hanke & Niedeggen (2026, Section 2.1 *Participants*), `41` individuals recruited at Freie Universität Berlin took part in the experiment, and `15` datasets were excluded under pre-specified screening criteria (`2` for `< 60%` target-detection accuracy in the zero-distractor condition, `8` for `> 50%` false-alarm rate in the single-distractor condition, and `5` for excessive electrophysiological artifacts leaving `< 10` artifact-free trials in at least one condition), yielding a final analyzed cohort of **`26` participants** (`21` women; `19–40` years old; `M_age = 23.27`, `SD = 4.53`).
  - Matching Section 2.1, the upstream Mendeley Data v1 archive (`ReadMe_Raw Data.txt`: *"Contains the EEG raw data of the 26 participants included in the final sample in CNT data format"*) deposits `26` raw Neuroscan `.cnt` files with non-contiguous numeric participant codes reflecting the `15` excluded screening sessions: `05`, `06`, `07`, `08`, `09`, `11`, `14`, `17`, `19`, `20`, `21`, `24`, `26`, `28`, `30`, `33`, `34`, `36`, `38`, `39`, `41`, `42`, `43`, `46`, `47`, `49` (`05.cnt` through `49.cnt`).
  - **Converted vs. omitted files**: All `26` raw `.cnt` recordings (`sub-05` through `sub-49`, `task-crossmodaldid`, `21.9340 hours`) are converted to BIDS BrainVision format and paired with the `26` trial-condition marker files from `EEG Marker.zip` (`trav_<id>.txt`). Upstream PsychoPy experiment scripts/binaries (`main.py`, `bitmapplayer.py`, `misc.py`, `parameters.py`, `*.pyc`, `env.bat`, `inpout32.dll`, `preloader.zip`), German instruction slides/screenshots (`Instruktion_Exp1_2_Target_Visuell.pptx`, `*.PNG`/`*.png`), stimulus archives (`Stimuli.zip`), and behavioral/aggregated ERP tables (`Behavioral Data.xlsx`, `Behavioral Data.zip`, `Trial Lists.zip`, `dis_180_280.txt`, `dis_300_380.txt`) remain at `https://doi.org/10.17632/33swrjzp5g.1` and are not duplicated in this BIDS electrophysiological repository.

## Acquisition and Conversion Details

- **Amplifier and montage**: `40`-channel Compumedics Neuroscan `NuAmps` amplifier (`Acquire v4.3`) sampled at `500 Hz` (`0.1–100 Hz` recording bandpass): `29` active Ag/AgCl scalp electrodes in an equidistant `10–20` cap (`EASYCAP`) plus linked earlobe references (`A1`, `A2`; `31` `EEG` channels in `*_channels.tsv`), `4` bipolar EOG electrodes (`HEOL`, `HEOR`, `VEOU`, `VEOO` typed `EOG`), and `5` unused/ground ports (`open`, `Ground`, `38`, `39`, `40` typed `MISC`), with ground at `FCz`.
- **Format conversion**: Original 16-bit Neuroscan `.cnt` recordings were calibrated to microvolts using each channel's `.cnt` header baseline, sensitivity, and calibration factor (`(raw - baseline) * (sensitivity * calib / 204.8)`) and written to 32-bit IEEE float BIDS BrainVision (`IEEE_FLOAT_32`, `.vhdr`/`.vmrk`/`.eeg`) with acquisition dates scrubbed.
- **Event markers**: Hardware triggers from each `.cnt` event table (`18,719` events total across `26` recordings) were matched 1-to-1 against upstream `EEG Marker.zip` (`trav_<id>.txt`) condition codes (`Event 1`–`Event 16` × `t1` trial onset / `t2` probe or final distractor / `t3` visual cue onset for `25/26` recordings; `sub-19` has `719` hardware triggers vs. `720` marker lines and retains raw `stim_1` trigger codes as documented in `events.json`).

## Ethics and Informed Consent

Verbatim from Hanke & Niedeggen (2026, *Brain and Cognition*, `10.1016/j.bandc.2026.106458`, Section 2.1 *Participants*):

- **Ethics Approval**:
  > "The study protocol was approved in advance by the local ethics committee of Freie Universität Berlin (027/2019)."
- **Informed Consent**:
  > "A total of 41 individuals took part in the study and provided written informed consent before participation."

## Derivatives

Automated signal-quality summaries generated by `NeuralReport` are provided in `derivatives/neuralreport/` (`summary.json`, `report.html`, `dataset_description.json`, `README.md`).
