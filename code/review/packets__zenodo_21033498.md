# Review packet: zenodo_21033498

- cid: zenodo:21033498 | family: snirf | census format: snirf | device: NIRx | licence: CC-BY-NC-4.0 | census hours 39.91 | census participants 57
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/zenodo_21033498/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/778b30764e/scripts/fnirs_bids (commit 778b30764e)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/778b30764e/scripts/fnirs_bids/configs/zenodo_21033498.json

## Gate report
```json
{
 "id": "zenodo_21033498",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 2415,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1844,
   "warning:JSON_KEY_RECOMMENDED": 571
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 450,
  "ok": 450,
  "data_exact": 450,
  "n_times_ok": 450,
  "time_equal": 450,
  "mne_ok": 450
 },
 "events": {
  "expected": 12855,
  "tsv": 12855,
  "src_stim_rows": 12855,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 450
 },
 "warnings": [],
 "privacy": {
  "n_files": 1926,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 1926,
 "bytes": 9400070223,
 "subjects": 57,
 "hours": 40.006,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 450, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 450; ok 450; fail 0; subjects 57 (census measured 57); hours 40.006; subject rules {'bids': 450}
- errors: 0
- first and last recordings (of 450):
  - {"bids": "sub-01/nirs/sub-01_task-emotion_nirs.snirf", "n_times_src": 7097, "n_times_out": 7097, "n_ch_src": 268, "data_exact": true, "time_equal": true, "events_src": 39, "events_tsv": 39, "events_from": "source_events_tsv", "fs": 12.6008, "duration_s": 563.218, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 268}}
  - {"bids": "sub-01/nirs/sub-01_task-motoraction_nirs.snirf", "n_times_src": 4309, "n_times_out": 4309, "n_ch_src": 268, "data_exact": true, "time_equal": true, "events_src": 21, "events_tsv": 21, "events_from": "source_events_tsv", "fs": 12.6008, "duration_s": 341.962, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 268}}
  - {"bids": "sub-01/nirs/sub-01_task-motorimagery_nirs.snirf", "n_times_src": 4179, "n_times_out": 4179, "n_ch_src": 268, "data_exact": true, "time_equal": true, "events_src": 21, "events_tsv": 21, "events_from": "source_events_tsv", "fs": 12.6008, "duration_s": 331.645, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 268}}
  - {"bids": "sub-57/nirs/sub-57_task-motorimageryfreqchange_nirs.snirf", "n_times_src": 4465, "n_times_out": 4465, "n_ch_src": 268, "data_exact": true, "time_equal": true, "events_src": 21, "events_tsv": 21, "events_from": "source_events_tsv", "fs": 12.6008, "duration_s": 354.342, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 268}}
  - {"bids": "sub-57/nirs/sub-57_task-restingstate_nirs.snirf", "n_times_src": 3993, "n_times_out": 3993, "n_ch_src": 268, "data_exact": true, "time_equal": true, "events_src": 2, "events_tsv": 2, "events_from": "source_events_tsv", "fs": 12.6008, "duration_s": 316.884, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 268}}
- aggregates over recordings: {'data_exact': 450, 'time_equal': 450, 'mne_ok': 450, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 450, 'events_from_source_events_tsv': 450}

## Tree (top level + first subject; tree total 1926 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17
- sub-18
- sub-19
- sub-20

## dataset_description.json
```
{
  "Name": "The MULtiple PAradigms (MULPA) dataset (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-NC-4.0",
  "Authors": [
    "Sophie Raible",
    "João Pereira",
    "Foivos Kotsogiannis",
    "Bruno Direito",
    "Teresa Sousa",
    "Manu da Cunha Seiffert",
    "Rik Lavicka",
    "Vendija Skeltona",
    "Daniëlle Evenblij",
    "Assunta Ciarlo",
    "Armin Heinecke",
    "Jacqueline Gädtke",
    "Zeus Tipado",
    "Miguel Castelo-Branco",
    "Rainer Goebel",
    "Michael Lührs",
    "Bettina Sorger"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.5281/zenodo.23163739",
    "https://zenodo.org/doi/10.5281/zenodo.21033498",
    "https://doi.org/10.64898/2026.06.06.728412"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "778b30764e",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.5281/zenodo.23163739",
      "URL": "https://zenodo.org/doi/10.5281/zenodo.21033498"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.64898/2026.06.06.728412)."
}

```
## participants.tsv
```
participant_id	age	sex	handedness	head_size	questionnaires_complete	task-emotion_complete	task-motoraction_complete	task-motorimagery_complete	task-motorimageryfreqchange_complete	task-music_run-1_complete	task-music_run-2_complete	task-restingstate_complete	task-visual_complete
sub-01	23	1	2	56	true	true	true	true	true	true	true	true	true
sub-02	26	1	2	56	true	true	true	true	true	true	true	true	true
sub-03	21	1	1	56	true	true	true	true	true	true	true	true	true
sub-04	27	1	1	56	true	true	true	true	true	true	true	true	true
sub-05	26	2	2	58	true	true	true	true	true	false	true	true	true
sub-06	24	2	2	58	true	true	true	true	true	false	true	true	true
sub-07	25	1	2	58	true	true	true	true	true	true	false	true	true
sub-08	36	2	2	58	true	true	true	true	true	true	true	true	true
sub-09	27	2	2	58	true	true	true	true	true	true	true	true	true
sub-10	30	1	2	58	true	true	true	true	true	true	true	true	true
sub-11	27	1	2	58	true	true	true	true	true	true	true	true	true
sub-12	25	1	2	58	true	true	true	true	true	true	true	true	true
sub-13	24	1	2	58	true	true	true	true	true	true	false	true	true
sub-14	79	2	2	58	true	true	true	true	true	true	true	true	true
sub-15	25	1	2	58	true	true	true	true	true	false	true	true	true
sub-16	21	1	2	58	true	true	true	true	true	true	true	true	true
sub-17	23	1	2	58	true	true	true	true	true	true	true	true	true
sub-18	24	2	2	58	true	true	true	true	true	true	true	true	true
sub-19	24	1	2	58	true	true	true	true	true	true	true	true	true
sub-20	22	2	1	58	true	true	true	true	true	true	true	true	true
sub-21	31	2	1	58	true	true	true	true	true	true	true	true	true
sub-22	22	1	2	58	true	true	true	true	true	true	true	true	true
sub-23	27	n/a	n/a	n/a	false	true	true	true	true	true	false	true	true
sub-24	29	1	2	56	true	true	true	true	true	true	true	true	false
sub-25	22	1	2	56	true	true	true	true	true	true	true	true	true
sub-26	30	1	2	56	true	true	true	true	true	true	true	true	true
sub-27	24	2	2	58	true	true	true	true	true	true	true	true	true
sub-28	33	2	2	58	true	true	true	true	true	true	false	true	true
sub-29	27	1	2	58	true	true	true	true	true	true	true	true	true
sub-30	20	1	2	58	true	true	true	true	true	true	true	true	true
sub-31	25	1	2	58	true	true	true	true	true	true	true	true	true
sub-32	24	1	2	58	true	true	true	true	true	false	true	true	true
sub-33	25	1	2	58	true	true	true	true	true	true	false	true	true
sub-34	24	2	2	56	true	true	true	true	true	true	true	true	true
sub-35	24	2	2	58	true	true	true	true	true	true	true	true	true
sub-36	22	2	2	58	true	true	true	tr
```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "age": {
    "Description": "age of the participant",
    "Units": "years"
  },
  "sex": {
    "Description": "biological sex (assigned at birth), self-reported by the participant",
    "Levels": {
      "1": "female",
      "2": "male"
    }
  },
  "handedness": {
    "Description": "handedness of the participant as reported by the participant",
    "Levels": {
      "1": "left",
      "2": "right",
      "3": "ambidextrous"
    }
  },
  "head_size": {
    "Description": "head circumference of the participant (corresponds to cap size used)",
    "Units": "cm"
  },
  "questionnaires_complete": {
    "Description": "indicator of whether all questionnaires were completed",
    "Levels": {
      "true": "all questionnaires were completed",
      "false": "not all questionnaires were completed"
    }
  },
  "task-emotion_complete": {
    "Description": "indicator of whether the emotion task was completed (6 task blocks per condition)",
    "Levels": {
      "true": "emotion task is complete",
      "false": "emotion task is incomplete/missing"
    }
  },
  "task-motoraction_complete": {
    "Description": "indicator of whether the motor action task was completed (9 task blocks)",
    "Levels": {
      "true": "motor action task is complete",
      "false": "motor action task is incomplete/missing"
    }
  },
  "task-motorimagery_complete": {
    "Description": "indicator of whether the motor imagery task was completed (9 task blocks)",
    "Levels": {
      "true": "motor imagery task is complete",
      "false": "motor imagery task is incomplete/missing"
    }
  },
  "task-motorimageryfreqchange_complete": {
    "Description": "indicator of whether the motor imagery frequency change task was completed (9 task blocks)",
    "Levels": {
      "true": "motor imagery frequency change task is complete",
      "false": "motor imagery frequency change task is incomplete/missing"
    }
  },
  "task-music_run-1_complete": {
    "Description": "indicator of whether the music run-1 task was completed (3 task blocks per condition)",
    "Levels": {
      "true": "music run-1 task is complete",
      "false": "music run-1 task is incomplete/missing"
    }
  },
  "task-music_run-2_complete": {
    "Description": "indicator of whether the music run-2 task was completed (3 task blocks per condition)",
    "Le
```
## README
```
# The MULtiple PAradigms (MULPA) dataset (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Overview This dataset was first described in “All signals considered: Data quality partially explains inter-individual task differences in a large, open fNIRS dataset” (Raible and Pereira et al., 2026; https://doi.org/10.64898/2026-06.728412) and contains raw continuous-wave functional [...]

## Source

- Repository: zenodo (zenodo:21033498)
- Dataset DOI: https://doi.org/10.5281/zenodo.23163739
- URL: https://zenodo.org/doi/10.5281/zenodo.21033498
- Creators (repository metadata): Raible, Sophie; Pereira, João; Kotsogiannis, Foivos; Direito, Bruno; Sousa, Teresa; da Cunha Seiffert, Manuela; Lavicka, Rik; Skeltona, Vendija; Evenblij, Daniëlle; Ciarlo, Assunta; Heinecke, Armin; Gädtke, Jacqueline (+7)
- Publication year: 2026
- Licence stated by the source: CC-BY-NC-4.0 (https://creativecommons.org/licenses/by-nc/4.0/legalcode)
- Associated paper: doi:10.64898/2026.06.06.728412 (All signals considered: Data quality partially explains inter-individual task differences in a large, open fNIRS dataset) [paper link (confirmed, repo;title)]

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
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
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


```
## sample sub-01/nirs/sub-01_task-emotion_nirs.json
```
{
  "TaskName": "emotion",
  "SamplingFrequency": 12.6008,
  "NIRSChannelCount": 268,
  "NIRSSourceOptodeCount": 32,
  "NIRSDetectorOptodeCount": 60,
  "RecordingDuration": 563.218,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH",
  "InstitutionName": "Maastricht University",
  "InstitutionalDepartmentName": "Faculty of Psychology and Neuroscience",
  "ManufacturersModelName": "NIRSport2",
  "SoftwareVersions": "Aurora 2023.9.3",
  "CapManufacturer": "EasyCap",
  "CapManufacturersModelName": "actiCAP 64 Ch Standard-2",
  "NIRSPlacementScheme": "10-10",
  "SourceType": "LED",
  "DetectorType": "SiPD",
  "ShortChannelCount": 64,
  "ShortChannelCountDescription": "BIDS channels are wavelength-specific; 32 short-separation source-detector pairs were recorded at two wavelengths, yielding 64 BIDS short channels.",
  "InstitutionAddress": "Maastricht University, Faculty of Psychology and Neuroscience, Oxfordlaan 55, 6229 EV Maastricht, The Netherlands",
  "HeadCircumference": 56,
  "HardwareFilters": "n/a",
  "SubjectArtefactDescription": "n/a",
  "TaskDescription": "Emotion-recognition task in which participants viewed faces that stayed neutral or morphed from neutral to happy or sad expressions, with rest periods between images.",
  "Instructions": "In this experiment, you will see faces of people that start in a neutral emotional state and either stay neutral or transition to a happy or sad emotional state. Your task is to feel the emotions displayed
```
## sample sub-01/nirs/sub-01_task-emotion_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status	short_channel
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	V	good	false
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	V	good	false
S1_D28 760	NIRSCWAMPLITUDE	S1	D28	760.0	V	good	false
S1_D29 760	NIRSCWAMPLITUDE	S1	D29	760.0	V	good	true
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	V	good	false
S2_D2 760	NIRSCWAMPLITUDE	S2	D2	760.0	V	good	false
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	V	good	false
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	V	good	false
S2_D30 760	NIRSCWAMPLITUDE	S2	D30	760.0	V	good	true
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	V	good	false
S3_D4 760	NIRSCWAMPLITUDE	S3	D4	760.0	V	good	false
S3_D31 760	NIRSCWAMPLITUDE	S3	D31	760.0	V	good	true
S4_D2 760	NIRSCWAMPLITUDE	S4	D2	760.0	V	good	false
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	V	good	false
S4_D5 760	NIRSCWAMPLITUDE	S4	D5	760.0	V	good	false
S4_D26 760	NIRSCWAMPLITUDE	S4	D26	760.0	V	good	false
S4_D32 760	NIRSCWAMPLITUDE	S4	D32	760.0	V	good	true
S5_D3 760	NIRSCWAMPLITUDE	S5	D3	760.0	V	good	false
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	V	good	false
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	V	good	false
S5_D33 760	NIRSCWAMPLITUDE	S5	D33	760.0	V	good	true
S6_D4 760	NIRSCWAMPLITUDE	S6	D4	760.0	V	good	false
S6_D34 760	NIRSCWAMPLITUDE	S6	D34	760.0	V	good	true
S7_D3 760	NIRSCWAMPLITUDE	S7	D3	760.0	V	good	false
S7_D5 760	NIRSCWAMPLITUDE	S7	D5	760.0	V	good	false
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	V	good	false
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	V	good	false
S7_D35 760	NIRSCWAMPLITUDE	S7	D35	760.0	V
```
## sample sub-01/nirs/sub-01_task-emotion_events.tsv
```
onset	duration	trial_type
19.05	0.10	Start
19.05	20.00	Baseline
39.05	12.22	Neutral-Sad
51.27	15.00	Baseline
66.27	12.78	Neutral-Sad
79.04	15.00	Baseline
94.04	12.70	Neutral-Sad
106.74	15.95	Baseline
122.69	12.86	Neutral-Sad
135.55	16.98	Baseline
152.53	12.78	Neutral-Sad
165.31	15.00	Baseline
180.31	12.70	Neutral-Happy
193.00	15.00	Baseline
208.00	12.78	Neutral-Happy
220.78	16.98	Baseline
237.76	12.70	Neutral-Neutral
250.46	15.00	Baseline
265.46	12.78	Neutral-Neutral
278.24	15.00	Baseline
293.24	12.70	Neutral-Neutral
305.93	15.95	Baseline
321.88	12.86	Neutral-Happy
334.74	15.00	Baseline
349.74	12.70	Neutral-Sad
362.44	15.95	Baseline
378.39	12.78	Neutral-Neutral
391.17	16.98	Baseline
408.15	12.78	Neutral-Happy
420.93	16.98	Baseline
437.91	12.78	Neutral-Neutral
450.69	16.03	Baseline
466.72	12.78	Neutral-Neutral
479.49	15.00	Baseline
494.49	12.70	Neutral-Happy
507.19	15.00	Baseline
522.19	12.70	Neutral-Happy
534.89	17.06	Baseline
551.95	0.10	End

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	0.181	89.249	-7.826
S2	source	n/a	n/a	n/a	35.272	78.97	16.408
S3	source	n/a	n/a	n/a	54.021	69.084	-17.587
S4	source	n/a	n/a	n/a	-0.235	62.434	65.513
S5	source	n/a	n/a	n/a	51.167	56.349	37.498
S6	source	n/a	n/a	n/a	70.103	43.768	-18.472
S7	source	n/a	n/a	n/a	35.174	28.261	77.967
S8	source	n/a	n/a	n/a	76.997	20.379	19.465
S9	source	n/a	n/a	n/a	-0.461	-8.416	101.365
S10	source	n/a	n/a	n/a	69.701	-9.782	63.617
S11	source	n/a	n/a	n/a	84.621	-14.204	-15.575
S12	source	n/a	n/a	n/a	38.78	-47.709	93.218
S13	source	n/a	n/a	n/a	82.818	-45.959	28.546
S14	source	n/a	n/a	n/a	-0.396	-83.419	84.441
S15	source	n/a	n/a	n/a	58.143	-80.514	56.992
S16	source	n/a	n/a	n/a	74.377	-74.619	-6.956
S17	source	n/a	n/a	n/a	-0.226	-106.72	52.115
S18	source	n/a	n/a	n/a	-30.194	-115.984	6.847
S19	source	n/a	n/a	n/a	30.554	-115.817	7.052
S20	source	n/a	n/a	n/a	0.2	-120.5	-25.8
S21	source	n/a	n/a	n/a	-57.976	-81.286	56.214
S22	source	n/a	n/a	n/a	-73.902	-75.644	-7.512
S23	source	n/a	n/a	n/a	-39.429	-48.345	92.764
S24	source	n/a	n/a	n/a	-82.542	-47.309	27.8
S25	source	n/a	n/a	n/a	-70.634	-11.463	63.077
S26	source	n/a	n/a	n/a	-84.83	-16.239	-16.314
S27	source	n/a	n/a	n/a	-35.971	27.644	77.821
S28	source	n/a	n/a	n/a	-77.435	19.001	18.879
S29	source	n/a	n/a	n/a	-51.83	55.753	37.164
S30	source	n/a	n/a	n/a	-70.55	42.879	-19.263
S31	source	n/a	n/a	n/a	-35.609	78.819	16.092
S32	source	n/a	n/a	n/a	-54.498	68.788	-18.293
D1	detector	n/a	n/a	n/a	29.18
```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "MNI152NLin2009aSym",
  "NIRSCoordinateUnits": "mm"
}

```
