[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000774-blue)](https://doi.org/10.82901/nemar.nm000774)

# The MULtiple PAradigms (MULPA) dataset: fNIRS recordings of 57 healthy adults across seven paradigms (emotion, visual, motor action, motor imagery, frequency-change motor imagery, music, resting state)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Overview and scope

Raw continuous-wave fNIRS recordings of 57 participants in seven tasks (emotion, visual, motor action, motor imagery, motor imagery with frequency change, music, resting state), acquired at Maastricht University. This copy holds the 449 unique SNIRF recordings and their BIDS sidecars. The `phenotype/` questionnaires, the task-presentation code and the stimulus files of the source release are not included; they remain available from the source record.

Citation: Raible, S. et al. (2026). The MULtiple PAradigms (MULPA) dataset (v1.1). Zenodo. https://doi.org/10.5281/zenodo.23163739. Please also cite the associated paper, https://doi.org/10.64898/2026.06.06.728412.

## Source

- Record: https://zenodo.org/records/23163739 (version v1.1)
- DOI: https://doi.org/10.5281/zenodo.23163739
- Creators: the 19 creators of the source record, as listed under `Authors` in dataset_description.json
- Associated paper: "All signals considered: Data quality partially explains inter-individual task differences in a large, open fNIRS dataset", https://doi.org/10.64898/2026.06.06.728412

## Licence

CC-BY-NC-4.0, as stated by the source record. The full text is in `LICENSE`.

## Ethics

The source record states: "Ethical approval for data collection was obtained from the Ethics Review Committee Psychology and Neuroscience at Maastricht University, the Netherlands (ERCPN-255_99_07_2022)."

## At a glance

- 57 participant(s); 449 SNIRF recording(s); task(s): emotion, motoraction, motorimagery, motorimageryfreqchange, music, restingstate, visual; device (sidecar): NIRx Medizintechnik GmbH NIRSport2; 268 channels per recording; sampling 12.6008 Hz (12.6 Hz) (see Conversion below).

## Contents of this copy

- Recordings converted: 449 of 450 selected (1 duplicate recording `sub-24_task-motorimagery` removed); subjects: 57; total duration: 39.90 h.
- Three recordings are almost empty: `sub-52_task-music_run-1` (5 samples, 0.3 s), `sub-54_task-emotion` (12 samples, 0.9 s) and `sub-51_task-emotion` (51 samples, 4.0 s). They are kept for completeness; leave them out of analyses.
- fNIRS recording files found by the census, by format: {'snirf': 450}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'png': 16, 'wav': 10, 'csv': 9, 'psyexp': 7, 'xlsx': 5, 'py': 4, '': 2, 'html': 2, 'flow': 1, 'jpeg': 1, 'js': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): emotion, motoraction, motorimagery, motorimageryfreqchange, music, restingstate, visual.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type: channels.tsv type/units/status of 449 runs are those stated by the source BIDS channels.tsv (the SNIRF dataType is kept as exported by the authors).

## Participants

- participants.tsv lists the 57 converted subjects. Columns age, sex, handedness, head_size, questionnaires_complete, task-emotion_complete, task-motoraction_complete, task-motorimagery_complete, task-motorimageryfreqchange_complete, task-music_run-1_complete, task-music_run-2_complete, task-restingstate_complete, task-visual_complete come from the source participants.tsv or the recording file headers (57 subjects).
- Source participants.json codes: sex 1 = female, 2 = male; handedness 1 = left, 2 = right, 3 = ambidextrous; head_size in cm (head circumference, equals cap size). The source column gender (identical to sex for all 57 participants) is not carried.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate set to the fixed placeholder 1985-01-01, which is not a recording date, and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: BIDS labels are as listed in participants.tsv.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 449 of 449 converted files open with mne.io.read_raw_snirf (MNE-Python).
- The original source files are not included in this copy; they remain available from the source record.

## Optode positions

- optodes.tsv and coordsystem.json are copied from the source BIDS sidecars (coordinate system and units as stated there). The probe positions inside the SNIRF files are in another frame and are left as released; use the BIDS sidecars for the positions.
- Census position class: (a) MNI / template 3D.

## Events

- 12855 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 449 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- Condition labels found by the census (in the release files; not necessarily in events.tsv): Baseline; Control; Non-Threatening; Threatening; Start; End; MotorAction; MentalImageryFreqChange; MentalImagery; NegValence_LowArousal; NegValence_HighArousal; PosValence_HighArousal.

## Known gaps

- source per-run events.json files (trial_type Levels, PsychoPy StimulusPresentation) and the root README.md, CHANGES and LICENSE are not carried; see the source release.

## Channel and detector counts

The source record describes 28 regular and 32 short-distance detectors (60 in total) and 102 regular plus 32 short-separation channels (134 source-detector pairs). Each pair was measured at two wavelengths, so `channels.tsv` lists 268 channels, 64 of them short.

## Channel status

1,176 of the 120,332 channel rows are marked `bad` in `*_channels.tsv`, in 176 recordings of 28 participants. For at least half of the recording they receive less than 1 % of the typical light (the median of all channels of that recording), and two tests find no heartbeat: none visible in the spectrum, and none in step with the bright channels. Most belong to `S17_D19` and `S17_D12`. The signals are unchanged.

985 more rows are as dark but stay `good`: 284 show a heartbeat, 129 of them only a weak one, and 701 lie in 35 recordings where the heartbeat cannot be tested reliably. Check them before use.

## Quality checks

- In `code/qc/`, 4 of the 12855 events fall after the end of their recording and none before the start.
- The channel layout is the same in all recordings; 59 recordings were flagged as signal-quality outliers and were kept as released.
- `code/processing/` holds an example fNIRS processing script.

## Directory layout
- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-emotion_events.json`, `task-motoraction_events.json`, `task-motorimagery_events.json`, `task-motorimageryfreqchange_events.json`, `task-music_events.json`, `task-restingstate_events.json`, `task-visual_events.json`: BIDS root metadata and official CC-BY-NC-4.0 license text.
- `sub-*/nirs/`: 57 subject directories containing 449 unique continuous-wave SNIRF recordings (268 optical channels (332 total channels) per recording at 12.6008 Hz (12.6 Hz) across 7 tasks: `emotion`, `motoraction`, `motorimagery`, `motorimageryfreqchange`, `music`, `restingstate`, `visual`) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `code/`: BIDS-NIRS conversion, QC, and paper-match scripts/reports.
- `derivatives/fnirs-montage/`: optode and channel positions mapped to fsaverage space.
- `derivatives/neuralreport/`: 4-file automated signal-quality report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).

- Note: `sub-24_task-motorimagery_nirs.snirf` (and its sidecars) was removed because its `dataTimeSeries` array duplicated `sub-24_task-motoraction_nirs.snirf` at the source.
