# The MULtiple PAradigms (MULPA) dataset

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25. Statements below about sourcedata/ describe earlier versions.

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Overview This dataset was first described in “All signals considered: Data quality partially explains inter-individual task differences in a large, open fNIRS dataset” (Raible and Pereira et al., 2026; https://doi.org/10.64898/2026-06.728412) and contains raw continuous-wave functional ...


## Citation and contact

Sophie Raible, João Pereira, Foivos Kotsogiannis, Bruno Direito, Teresa Sousa, Manu da Cunha Seiffert, Rik Lavicka, Vendija Skeltona, Daniëlle Evenblij, Assunta Ciarlo, Armin Heinecke, Jacqueline Gädtke, Zeus Tipado, Miguel Castelo-Branco, Rainer Goebel, Michael Lührs, Bettina Sorger. "The MULtiple PAradigms (MULPA) dataset". https://zenodo.org/doi/10.5281/zenodo.21033498. This deposit is a BIDS-NIRS conversion of that release.

## Source

- Repository: zenodo (zenodo:21033498)
- Dataset DOI: https://doi.org/10.5281/zenodo.23163739
- URL: https://zenodo.org/doi/10.5281/zenodo.21033498
- Creators (repository metadata): Raible, Sophie; Pereira, João; Kotsogiannis, Foivos; Direito, Bruno; Sousa, Teresa; da Cunha Seiffert, Manuela; Lavicka, Rik; Skeltona, Vendija; Evenblij, Daniëlle; Ciarlo, Assunta; Heinecke, Armin; Gädtke, Jacqueline (+7)
- Publication year: 2026
- Licence stated by the source: CC-BY-NC-4.0 (https://creativecommons.org/licenses/by-nc/4.0/legalcode)
- Associated paper: doi:10.64898/2026.06.06.728412 (All signals considered: Data quality partially explains inter-individual task differences in a large, open fNIRS dataset) [paper link (confirmed, repo;title)]


## Licence and ethics status (2026-12-15)

- Licence recorded for this deposit: CC-BY-NC-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Ethical approval for data collection was obtained from the Ethics Review Committee Psychology and Neuroscience at Maastricht University, the Netherlands (ERCPN-255_99_07_2022).


## At a glance

- 57 participant(s); 450 SNIRF recording(s); task(s): emotion, motoraction, motorimagery, motorimageryfreqchange, music, restingstate, visual; device (sidecar): NIRx Medizintechnik GmbH NIRSport2; 268 channels per recording; sampling 12.6008 Hz (12.6 Hz) (see Conversion below).

## Contents of this copy

- Recordings converted: 450 of 450 selected (snirf files in the release); subjects: 57; total duration: 40.006 h.
- fNIRS recording files found by the census, by format: {'snirf': 450}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'png': 16, 'wav': 10, 'csv': 9, 'psyexp': 7, 'xlsx': 5, 'py': 4, '': 2, 'html': 2, 'flow': 1, 'jpeg': 1, 'js': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): emotion, motoraction, motorimagery, motorimageryfreqchange, music, restingstate, visual.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type: channels.tsv type/units/status of 450 runs are those stated by the source BIDS channels.tsv (the SNIRF dataType is kept as exported by the authors).

## Participants

- participants.tsv lists the 57 converted subjects. Columns age, sex, handedness, head_size, questionnaires_complete, task-emotion_complete, task-motoraction_complete, task-motorimagery_complete, task-motorimageryfreqchange_complete, task-music_run-1_complete, task-music_run-2_complete, task-restingstate_complete, task-visual_complete come from the source participants.tsv or the recording file headers (57 subjects).
- Source participants.json codes: sex 1 = female, 2 = male; handedness 1 = left, 2 = right, 3 = ambidextrous; head_size in cm (head circumference, equals cap size). The source column gender (identical to sex for all 57 participants) is not carried.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: BIDS labels are as listed in participants.tsv; the source-code crosswalk is not included in this release tree.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 450 of 450 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- optodes.tsv and coordsystem.json are copied from the source BIDS sidecars (coordinate system and units as stated there). The probe positions inside the SNIRF files are in another frame and are left as released; use the BIDS sidecars for the positions.
- Census position class: (a) MNI / template 3D.

## Events

- 12855 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 450 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- Condition labels found by the census (in the release files; not necessarily in events.tsv): Baseline; Control; Non-Threatening; Threatening; Start; End; MotorAction; MentalImageryFreqChange; MentalImagery; NegValence_LowArousal; NegValence_HighArousal; PosValence_HighArousal.

## Known gaps

- source per-run events.json files (trial_type Levels, PsychoPy StimulusPresentation) and the root README.md, CHANGES and LICENSE are not carried; see the source release.

## Source data, code and quality checks (version 1.0.2)

- sourcedata/zenodo_21033498/: the original release files from the upstream release (see sourcedata/README for origin, retrieval date, checksums, licence and the files left out by the privacy screen).
- code/: the conversion code and inputs used for this copy, run.sh to reproduce it from sourcedata/, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK (events outside the recording: 4 after end, 0 before start); channel layout CONSISTENT, 59 outlier recordings.
- Paper (not included as PDF: licence/availability): https://doi.org/10.64898/2026.06.06.728412

## Paper and verification

- Repository record: Raible, Sophie (first author) (2026). The MULtiple PAradigms (MULPA) dataset. https://doi.org/10.5281/zenodo.23163739
- Association with this dataset: no-paper (data statement: Zenodo record of the MULPA dataset (this release), described by the bioRxiv preprint / deposit ReferencesAndLinks doi:10.5281/zenodo.23163739, z ...; N: 57 participants / deposit 57 sub-* folders; task: emotion, visual, motoraction, motorimagery, motorimageryfreqchange, music, restingstate / deposit same 7 task labels; device: two cascaded NIRSport2, 32 sources, 28 + 32 short detectors, 12.6 Hz / deposit NIRSport2, 32 src, 60 det, 268 channels (134 pairs, 64 short rows), 12.60 ...; authors: Raible S., Pereira J., ... Sorger B. (Maastricht University) / deposit same author list).
- Checked against this deposit at commit 711d7b22a9e0 (match in code/paper_match/match.json; every fact with deposit value, paper value, verdict, quote and source/page in code/paper_match/MATCH.md).
- Copy in this deposit: sourcedata/paper/10.5281_zenodo.23163739.txt (CC-BY-NC; see sourcedata/paper/LICENSE.txt).
- Agrees (7): device.make (NIRx); device.model (NIRSport2); device.wavelengths_nm (760, 850); device.sampling_rate_hz (12.6); placement.n_sources (32); device.short_separation (yes); participants.n (57).
- Filled in from the repository record (1): EthicsApprovals = Ethical approval for data collection was obtained from the Ethics Review Committee Psychology and Neuroscience at Maastr ... in dataset_description.json (doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 24).
- Stated by the repository record, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (2): placement.holder (cap (near-whole-head coverage)); placement.regions (near-whole-head coverage).
- Disagrees (3): placement.n_detectors: deposit 60, repository record 28; placement.n_channels: deposit 134, repository record 102; device.n_short: deposit 64, repository record 32. The data were kept; see Known issues.
- Ethics (repository record): "Ethical approval for data collection was obtained from the Ethics Review Committee Psychology and Neuroscience at Maastricht University, the Netherlands (ERCPN-255_99_07_2022)." "Ethics Review Committee Psychology and Neuroscience at Maastricht University, the Netherlands (ERCPN-255_99_07_2022)" (doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 24).

## Known issues

- Paper/report check, placement.n_detectors: the repository record states 28 (doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8); the deposited data show 60 (match note: 28 long-distance detectors plus 32 short-distance detectors (60 detector optodes in total)). The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_channels: the repository record states 102 (doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8); the deposited data show 134 (match note: 102 long + 32 short = 134 channels). The data were kept as released (raw data are the reference).
- Paper/report check, device.n_short: the repository record states 32 (doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8); the deposited data show 64. The data were kept as released (raw data are the reference).

## Directory layout
- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-emotion_events.json`, `task-motoraction_events.json`, `task-motorimagery_events.json`, `task-motorimageryfreqchange_events.json`, `task-music_events.json`, `task-restingstate_events.json`, `task-visual_events.json`: BIDS root metadata and official CC-BY-NC-4.0 license text.
- `sub-*/nirs/`: 57 subject directories containing 450 continuous-wave SNIRF recordings (268 optical channels (332 total channels) per recording at 12.6008 Hz (12.6 Hz) across 7 tasks: `emotion`, `motoraction`, `motorimagery`, `motorimageryfreqchange`, `music`, `restingstate`, `visual`) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `sourcedata/`: upstream Zenodo manifests (`MANIFEST.tsv`, `EXCLUDED.tsv`), provenance notes (`sourcedata/README`, `sourcedata/LICENCE-source.txt`), and `sourcedata/paper/`.
- `code/`: BIDS-NIRS conversion, QC, and paper-match scripts/reports.
- `derivatives/neuralreport/`: 4-file automated signal-quality report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
