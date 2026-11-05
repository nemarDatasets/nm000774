VERIFY: RESOLVED
Verifier: lane 7 code A, 2026-11-05T07:40Z. Tree R6/work/zenodo_21033498/bids, STATE gated_ok (fb-l7a-a4-0711), snapshot 778b30764e (commit 778b307). Converter: merge_source_channels on (source, detector, wavelength) (source names S1-D1 for both wavelengths), participants.json Levels/Units from the source participants.json (the source's own column entry wins over gender -> sex), config optodes_from_source.
P1-1 RESOLVED sub-01 channels.tsv has units V and a short_channel column from the source (64 short rows; channels_from_source 268 in all 450 runs); nirs.json ShortChannelCount 64, no ShortChannelCountNote; the known_gaps line "does not yet carry those columns" removed.
P1-2 RESOLVED sub-01_optodes.tsv is the source optodes.tsv: x/y/z n/a, template_x/y/z hold the template positions (S1 template 0.181, 89.249, -7.826); coordsystem.json from the source (MNI152NLin2009aSym, mm).
P1-3 RESOLVED participants.json sex = {"Description": "biological sex (assigned at birth), self-reported by the participant", "Levels": {"1": "female", "2": "male"}}; handedness Levels {"1": "left", "2": "right", "3": "ambidextrous"}; head_size and *_complete entries carried from the source participants.json.

--- previous ---
VERIFY: UNRESOLVED
P1-1 UNRESOLVED bids/sub-01/nirs/sub-01_task-emotion_channels.tsv header = name,type,source,detector,wavelength_nominal,units,status (units n/a, no short_channel column); sub-01_task-emotion_nirs.json:26 still "ShortChannelCountNote": "...which channels are short is not stated in the source" (false: source channels.tsv has short_channel), :19 still says 64 short channels. Code of snapshot 855021f909 unchanged: bids_writer.py:91-112 merge_source_channels still requires set(names) equal (S1-D1 vs "S1_D1 760" -> 0 merged); convert.py:692-698 then writes the false note. Only a known_gaps line in README:57 was added.
P1-2 RESOLVED sub-01_coordsystem.json now NIRSCoordinateSystem MNI152NLin2009aSym, mm, description "Template optode positions as given by the source BIDS release ... individual positions were not measured" (config coord_system/coord_description applied); the contradiction is gone. Residual (not blocking): sub-01_optodes.tsv still has template values under x/y/z (no template_* columns, bids_writer.py:115-135 unchanged); disclosed in README:58 known_gaps.
P1-3 UNRESOLVED bids/participants.json "sex": {"Description": "Sex as given in the source"} -- no Levels for sex/handedness, no Units for head_size, no source descriptions for *_complete. The coding is only in README:33 (participants_note). A machine reader still cannot decode sex 1/2.

## Gate
STATE last line: 2026-11-05T05:44:10Z STATE gated_ok (commit 855021f909; summary.json n_ok 450/450, subjects 57, rt_all true).

## Concrete fixes still needed
1. P1-1 (converter, bids_writer.merge_source_channels): when names differ, match source rows on (source, detector, wavelength_nominal) (source names "S1-D1" per S-D pair; row order matches, 268 rows); carry units (V) and short_channel; keep ShortChannelCount 64 and do not emit ShortChannelCountNote when short_channel is carried. Until then at least remove the false clause "which channels are short is not stated in the source" for sources whose channels.tsv has short_channel.
2. P1-3 (converter, dataset_text participants.json): copy Description/Levels/Units from the source participants.json for carried columns (sex Levels {"1":"female","2":"male"}, handedness {"1":"left","2":"right","3":"ambidextrous"}, head_size Units cm). If a config key for participants.json overrides exists, it is not used in configs/zenodo_21033498.json (keys: subjects_expected, subjects_evidence, coord_system, coord_description, participants_note, known_gaps).
3. P1-2 residual (optional): carry source optodes.tsv template_x/y/z columns with x/y/z n/a.

## Noted (P2, not required)
P2-5 still present: bids/README:7 DOI "10.64898/2026-06.728412" (correct value on README:17).
