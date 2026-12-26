[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001806-blue)](https://doi.org/10.82901/nemar.nm001806)

# IAF, Sleep and Memory (Cross et al., 2020)

This derivative contains eyes-closed resting-state EEG from 22 healthy adults, recorded to estimate individual alpha frequency (IAF) in a study of sleep and declarative memory with emotional and neutral pictures. The design had a sleep session and a wake session one week apart (the paper reports that one participant did not return for the second). A 2-minute eyes-closed rest recording was made before the learning task.

The authors published a reduced export of four parieto-occipital derivations (P3-M2, P4-M1, O1-M2, O2-M1) at 512 Hz. The paper describes a polysomnography set-up with more electrodes, sampled at 1064 Hz. It does not separately state the amplifier or sampling rate of the rest recordings.

## Source
- OSF record: [IAF, Sleep and Memory](https://doi.org/10.17605/OSF.IO/4M5HR), CC BY 4.0. The snapshot date is **2026-10-29**, the project modification date recorded by OSF and DataCite.
- The top-level `Resting_EEG/` folder contains all 84 EEGLAB files (42 pairs). The separate top-level `Raw_Data/` folder contains only four CSV tables.
- Paper: Cross et al. (2020), Neuropsychologia 148, 107660, https://doi.org/10.1016/j.neuropsychologia.2020.107660

## Files and labels
- Each participant has a `sub-*/eeg/` directory. For each `task-rest` recording (eyes closed), a `.set` header points to a `.fdt` signal file. The accompanying EEG JSON and channels TSV describe the recording and its four channels.
- 22 participants, 42 recordings (EEGLAB `.set`/`.fdt`), at most 2 minutes each.
- The recordings are discontinuous because segments were cut out before the authors published them. Each cut is marked by a `boundary` event inside the `.set` file (894 in total), whose duration gives the removed length. The removed time ranges from approximately 0.75 s to 85.34 s per recording. The remaining signal is joined together, so do not analyse across boundaries.
- `acq-sleep`: recorded in the sleep-condition session (upstream `S` files). `acq-wake`: recorded in the wake-condition session (upstream `W` files). The order of the two sessions was counterbalanced.
- Not available upstream: the wake recording of `sub-04` and the sleep recording of `sub-08`.
- The paper's behavioural analysis has 21 participants. All 22 with a rest recording are kept here.

## Changes made to the upstream files
`.fdt` signal files are byte-identical. In each `.set` header the signal-file name and file name were updated to the BIDS names, and the comment field (a local Windows path of the original export) was cleared. Event markers inside the `.set` files are as published. There are no separate events.tsv files. The upstream `history` field records that ERPLAB continuous artifact detection was run (75 µV threshold) for 41 of the 42 recordings.

## Not converted
The four CSV tables, the five files in `Scripts/` (analysis scripts and MATLAB data) and the original HTML README remain on OSF. This OSF snapshot contains neither sleep polysomnography nor eyes-open rest recordings.

## Ethics
The paper states, "Ethics for this study was granted by the University of South Australia's Human Research Ethics committee (I.D: 0000032556)." All participants provided informed consent.
