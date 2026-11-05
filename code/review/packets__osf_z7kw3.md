# Review packet: osf_z7kw3

- cid: osf:z7kw3 | family: snirf | census format: snirf | device: unknown | licence: CC-BY-4.0 | census hours 22.14 | census participants 26
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/osf_z7kw3/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids (commit f39c2bb7ec)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids/configs/osf_z7kw3.json

## Gate report
```json
{
 "id": "osf_z7kw3",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1074,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 703,
   "warning:JSON_KEY_RECOMMENDED": 334,
   "warning:TSV_ADDITIONAL_COLUMNS_UNDEFINED": 37
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 37,
  "ok": 37,
  "data_exact": 37,
  "n_times_ok": 37,
  "time_equal": 37,
  "mne_ok": 37
 },
 "events": {
  "expected": 53318,
  "tsv": 53318,
  "src_stim_rows": 53318,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 37
 },
 "warnings": [],
 "privacy": {
  "n_files": 228,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 228,
 "bytes": 1098542099,
 "subjects": 37,
 "hours": 31.593,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 37, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 37; ok 37; fail 0; subjects 37 (census measured 37); hours 31.593; subject rules {'bids': 37}
- errors: 0
- first and last recordings (of 37):
  - {"bids": "sub-05/nirs/sub-05_task-svwm_nirs.snirf", "n_times_src": 15446, "n_times_out": 15446, "n_ch_src": 232, "data_exact": true, "time_equal": true, "events_src": 1441, "events_tsv": 1441, "events_from": "source_events_tsv", "fs": 5.08626, "duration_s": 3036.81, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 232}}
  - {"bids": "sub-06/nirs/sub-06_task-svwm_nirs.snirf", "n_times_src": 14789, "n_times_out": 14789, "n_ch_src": 232, "data_exact": true, "time_equal": true, "events_src": 1441, "events_tsv": 1441, "events_from": "source_events_tsv", "fs": 5.08626, "duration_s": 2907.64, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 232}}
  - {"bids": "sub-07/nirs/sub-07_task-svwm_nirs.snirf", "n_times_src": 15499, "n_times_out": 15499, "n_ch_src": 232, "data_exact": true, "time_equal": true, "events_src": 1441, "events_tsv": 1441, "events_from": "source_events_tsv", "fs": 5.08626, "duration_s": 3047.23, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 232}}
  - {"bids": "sub-46/nirs/sub-46_task-svwm_nirs.snirf", "n_times_src": 15611, "n_times_out": 15611, "n_ch_src": 232, "data_exact": true, "time_equal": true, "events_src": 1441, "events_tsv": 1441, "events_from": "source_events_tsv", "fs": 5.08626, "duration_s": 3069.25, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 232}}
  - {"bids": "sub-47/nirs/sub-47_task-svwm_nirs.snirf", "n_times_src": 16506, "n_times_out": 16506, "n_ch_src": 232, "data_exact": true, "time_equal": true, "events_src": 1441, "events_tsv": 1441, "events_from": "source_events_tsv", "fs": 5.08626, "duration_s": 3245.21, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 232}}
- aggregates over recordings: {'data_exact': 37, 'time_equal': 37, 'mne_ok': 37, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 37, 'events_from_source_events_tsv': 37}

## Tree (top level + first subject; tree total 228 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-13
- sub-14
- sub-16
- sub-17
- sub-18
- sub-19
- sub-20
- sub-21
- sub-22
- sub-23
- sub-24
- sub-25
- sub-26

## dataset_description.json
```
{
  "Name": "Symmetry and Visual Working Memory (SVWM)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Izabela Maria Sztuka",
    "Simone Kühn"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17605/osf.io/z7kw3",
    "https://doi.org/10.1038/s41598-024-84988-8"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "f39c2bb7ec",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17605/osf.io/z7kw3",
      "URL": "https://doi.org/10.17605/OSF.IO/Z7KW3"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1038/s41598-024-84988-8)."
}

```
## participants.tsv
```
participant_id	age	sex	handedness	included_beh	included_nirs	head_size
sub-05	23	F	r	yes	no	56
sub-06	24	F	r	yes	yes	55
sub-07	19	F	r	yes	yes	56
sub-08	31	F	r	yes	no	55
sub-09	40	F	r	yes	no	55
sub-10	33	F	r	yes	no	58
sub-11	28	F	r	yes	yes	55
sub-13	43	M	r	yes	no	57
sub-14	24	M	r	yes	no	58
sub-16	39	M	r	yes	yes	56
sub-17	38	F	r	yes	yes	53
sub-18	22	M	r	yes	yes	58
sub-19	19	F	r	yes	yes	56
sub-20	25	F	r	yes	yes	55
sub-21	44	F	r	yes	yes	55
sub-22	26	M	r	yes	no	56
sub-23	27	F	r	yes	no	55
sub-24	24	M	r	yes	yes	59
sub-25	24	M	r	yes	yes	57
sub-26	43	M	r	yes	yes	58
sub-27	31	F	r	yes	no	55
sub-28	33	M	r	yes	no	57
sub-29	24	M	r	yes	yes	59
sub-30	22	M	r	yes	yes	56
sub-31	37	M	r	yes	yes	60
sub-33	42	F	r	yes	yes	56
sub-34	24	M	r	yes	yes	56
sub-35	20	M	r	yes	yes	58
sub-36	18	M	r	yes	yes	59
sub-37	38	M	r	yes	no	56
sub-38	21	M	r	yes	yes	55
sub-40	26	F	r	yes	yes	56
sub-42	25	F	r	yes	yes	55
sub-44	35	M	r	yes	yes	57
sub-45	26	M	r	yes	yes	56
sub-46	19	F	r	yes	yes	56
sub-47	18	M	r	yes	yes	56

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "age": {
    "Description": "Age as given in the source (participants.tsv, or the recording file header)",
    "Units": "year"
  },
  "sex": {
    "Description": "Sex as given in the source"
  },
  "handedness": {
    "Description": "Handedness as given in the source"
  },
  "included_beh": {
    "Description": "included_beh as given in the source per-subject table or folder layout"
  },
  "included_nirs": {
    "Description": "included_nirs as given in the source per-subject table or folder layout"
  },
  "head_size": {
    "Description": "head_size as given in the source per-subject table or folder layout"
  }
}

```
## README
```
# Symmetry and Visual Working Memory (SVWM)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Neurocognitive Dynamics and Behavioral Differences of Symmetry and Asymmetry Processing in Working Memory: Insights from

## Source

- Repository: osf (osf:z7kw3)
- Dataset DOI: https://doi.org/10.17605/osf.io/z7kw3
- URL: https://doi.org/10.17605/OSF.IO/Z7KW3
- Creators (repository metadata): Sztuka, Izabela Maria
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1038/s41598-024-84988-8 (Neurocognitive dynamics and behavioral differences of symmetry and asymmetry processing in working memory: insights from fNIRS) [paper link (confirmed, repo;reverse)]

## Contents of this copy

- Recordings converted: 37 of 37 selected (snirf files in the release); subjects: 37; total duration: 31.593 h.
- fNIRS recording files found by the census, by format: {'snirf': 37}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 75, 'tiff': 72, 'png': 4, 'm': 3, 'ipynb': 2, 'pdf': 2, 'ds_store': 1, '': 1, 'cff': 1, 'bib': 1, 'py': 1, 'r': 1, 'xlsx': 1, 'mat': 1, 'tpl': 1, 'pptx': 1}. They stay available from the source repository.
- Behavioural trial tables sub-*/beh/*_task-encoding_events.csv and *_task-recall_events.csv (same sub- labels as this copy), the stimulus images, the montage files and the analysis code stay in the source repository. Manufacturer and model in nirs.json are taken from the paper (two NIRx NIRSport2 systems); the source sidecar named the file format instead.
- Tasks (BIDS task labels): svwm.
- Wavelengths (census, nm): 760; 850.
- Signal type: channels.tsv type/units/status of 37 runs are those stated by the source BIDS channels.tsv (the SNIRF dataType is kept as exported by the authors).

## Participants

- participants.tsv lists the 37 converted subjects. Columns age, sex, handedness, included_beh, included_nirs, head_size come from the source participants.tsv or the recording file headers (37 subjects).
- Columns age (years), sex (F/M), handedness (R/L/A), included_beh, included_nirs and head_size (cm) are copied from the source rawdata/participants.csv; their meaning is defined in the source rawdata/participants.json.
- included_nirs marks the 26 subjects used in the paper's fNIRS analysis; this copy holds all 37 recordings released (31.6 h), which is why the census lists 26 subjects / 22.14 h from the paper.
- Census value, population: Healthy (source: paper (gold)).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 37 of 37 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]); coordsystem.json carries the coordinate system stated by the source BIDS coordsystem.json.
- Census position class: (a) MNI / template 3D.

## Events

- 53318 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 37 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- Condition labels found by the census: Jitter; delay; display4; display2; Symmetry4; Asymmetry2; Asymmetry4; Symmetry2; Symmetry2correct; Asymmetry2correct; Asymmetry4incorrect; Symmetry4incorrect.

## Known gaps

- the dataset_description.json inside the source archive is a template (licence CC0, placeholder DOI and funding); this copy uses the licence stated by the OSF repository (CC-BY-4.0).


```
## sample sub-05/nirs/sub-05_task-svwm_nirs.json
```
{
  "TaskName": "svwm",
  "SamplingFrequency": 5.08626,
  "NIRSChannelCount": 232,
  "NIRSSourceOptodeCount": 32,
  "NIRSDetectorOptodeCount": 46,
  "RecordingDuration": 3036.81,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH",
  "ManufacturersModelName": "NIRSport2",
  "PowerLineFrequency": 50.0,
  "SoftwareFilters": "n/a",
  "EEGChannelCount": 0,
  "EOGChannelCount": 0,
  "ECGChannelCount": 0,
  "EMGChannelCount": 0,
  "MiscChannelCount": 0,
  "TriggerChannelCount": 0
}

```
## sample sub-05/nirs/sub-05_task-svwm_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status	status_description
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	V	good	n/a
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	V	good	n/a
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	V	good	n/a
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	V	good	n/a
S1_D17 760	NIRSCWAMPLITUDE	S1	D17	760.0	V	good	n/a
S1_D17 850	NIRSCWAMPLITUDE	S1	D17	850.0	V	good	n/a
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	V	good	n/a
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	V	good	n/a
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	V	good	n/a
S2_D4 850	NIRSCWAMPLITUDE	S2	D4	850.0	V	good	n/a
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	V	good	n/a
S3_D1 850	NIRSCWAMPLITUDE	S3	D1	850.0	V	good	n/a
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	V	good	n/a
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	V	good	n/a
S3_D4 760	NIRSCWAMPLITUDE	S3	D4	760.0	V	good	n/a
S3_D4 850	NIRSCWAMPLITUDE	S3	D4	850.0	V	good	n/a
S3_D45 760	NIRSCWAMPLITUDE	S3	D45	760.0	V	good	n/a
S3_D45 850	NIRSCWAMPLITUDE	S3	D45	850.0	V	good	n/a
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	V	good	n/a
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	V	good	n/a
S4_D6 760	NIRSCWAMPLITUDE	S4	D6	760.0	V	good	n/a
S4_D6 850	NIRSCWAMPLITUDE	S4	D6	850.0	V	good	n/a
S4_D39 760	NIRSCWAMPLITUDE	S4	D39	760.0	V	good	n/a
S4_D39 850	NIRSCWAMPLITUDE	S4	D39	850.0	V	good	n/a
S5_D3 760	NIRSCWAMPLITUDE	S5	D3	760.0	V	good	n/a
S5_D3 850	NIRSCWAMPLITUDE	S5	D3	850.0	V	good	n/a
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	V	good	n/a
S5_D4 850	NIRSCWAMPLITUDE	S5	D4	850.0	V	good	n/a
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	V
```
## sample sub-05/nirs/sub-05_task-svwm_events.tsv
```
onset	duration	trial_type	value	sample
118.35319999999999	0.0	Baseline	1	602
472.823	0.0	Jitter	2	2405
474.9856	0.0	display4	4	2416
475.18219999999997	0.0	delay	5	2417
477.1482	0.0	Asymmetry4	8	2427
480.0972	0.0	Asymmetry4incorrect	24	2442
480.0972	0.0	Jitter	2	2442
487.96119999999996	0.0	display2	3	2482
488.35439999999994	0.0	delay	5	2484
490.32039999999995	0.0	Symmetry2	7	2494
491.69659999999993	0.0	Symmetry2correct	11	2501
491.69659999999993	0.0	Jitter	2	2501
499.75719999999995	0.0	display4	4	2542
499.95379999999994	0.0	delay	5	2543
502.11639999999994	0.0	Asymmetry4	8	2554
503.68919999999997	0.0	Jitter	2	2562
503.68919999999997	0.0	Asymmetry4falsepositive	20	2562
505.85179999999997	0.0	display4	4	2573
506.04839999999996	0.0	delay	5	2574
508.01439999999997	0.0	Symmetry4	9	2584
510.37359999999995	0.0	Symmetry4incorrect	25	2596
510.37359999999995	0.0	Jitter	2	2596
514.3055999999999	0.0	display4	4	2616
514.5021999999999	0.0	delay	5	2617
516.6647999999999	0.0	Asymmetry4	8	2628
519.6138	0.0	Asymmetry4incorrect	24	2643
519.8104	0.0	Jitter	2	2644
527.6744	0.0	display2	3	2684
528.0676	0.0	delay	5	2686
530.0336	0.0	Asymmetry2	6	2696
531.0165999999999	0.0	Asymmetry2correct	10	2701
531.0165999999999	0.0	Jitter	2	2701
534.9485999999999	0.0	display4	4	2721
535.1451999999999	0.0	delay	5	2722
537.3077999999999	0.0	Asymmetry4	8	2733
539.0772	0.0	Asymmetry4incorrect	24	2742
539.0772	0.0	Jitter	2	2742
545.1718	0.0	display4	4	2773
545.3684	0.0	delay	5	2774
547.3344	0.0	Symmetry4	9	2784
549.10
```
## sample sub-05/nirs/sub-05_optodes.tsv
```
name	type	x	y	z
S1	source	-0.00126631	0.119756	0.02673
S2	source	-0.0560197	0.0989296	0.0174384
S3	source	-0.0370883	0.110824	0.0512002
S4	source	-0.0721639	0.0730645	0.0179371
S5	source	-0.0533869	0.0890464	0.0735446
S6	source	-0.00176274	0.0971384	0.10147
S7	source	-0.0791259	0.0514093	0.05737
S8	source	-0.0376196	0.0632285	0.115728
S9	source	0.0337928	0.110741	0.0515071
S10	source	0.0524997	0.098879	0.0181265
S11	source	0.0496117	0.0892939	0.0738442
S12	source	0.0684915	0.0734965	0.0186764
S13	source	0.0335272	0.0635997	0.115839
S14	source	0.0753101	0.0522688	0.057877
S15	source	0.0679159	0.0246825	0.103666
S16	source	0.0828041	0.0157302	0.0248515
S17	source	0.0368664	-0.0113972	0.135367
S18	source	0.0808973	-0.0134688	0.0706999
S19	source	0.0561054	-0.0462695	0.101057
S20	source	0.0723473	-0.0440629	0.0368778
S21	source	-0.00235726	-0.0725018	0.0976718
S22	source	0.0283811	-0.0842454	0.0531962
S23	source	-0.00199594	-0.0906732	0.0206621
S24	source	0.0525946	-0.0669907	0.00367779
S25	source	-0.0866532	0.0142595	0.024229
S26	source	-0.0724242	0.0234729	0.103222
S27	source	-0.0844666	-0.0142706	0.0700316
S28	source	-0.0413445	-0.0117796	0.13495
S29	source	-0.0759344	-0.0445902	0.0363808
S30	source	-0.0600157	-0.0466713	0.100324
S31	source	-0.0323671	-0.0842077	0.053001
S32	source	-0.0560753	-0.0673531	0.00348696
D1	detector	-0.0306929	0.11544	0.0206075
D2	detector	-0.00150014	0.116144	0.0665073
D3	detector	-0.0310163	0.0947875	0.0934339
D4	detector	-0.0665711	0.0814158	0.047
```
## sample sub-05/nirs/sub-05_coordsystem.json
```
{
  "NIRSCoordinateSystem": "CapTrak",
  "NIRSCoordinateUnits": "m",
  "NIRSCoordinateSystemDescription": "The X-axis goes from the left preauricular point (LPA) through the right preauricular point (RPA). The Y-axis goes orthogonally to the X-axis through the nasion (NAS). The Z-axis goes orthogonally to the XY-plane through the vertex of the head. This corresponds to a \"RAS\" orientation with the origin of the coordinate system approximately between the ears. See Appendix VIII in the BIDS specification."
}

```
