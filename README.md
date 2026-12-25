# IAF, Sleep and Memory (Cross et al., 2020)

Eyes-closed resting-state EEG recorded to estimate individual alpha frequency (IAF) in a study of sleep and declarative memory with emotional and neutral pictures. The design had a sleep session and a wake session one week apart (the paper reports that one participant did not return for the second); a 2-minute eyes-closed rest recording was made before the learning task.

This is a derivative dataset: the authors published a reduced export, 4 parieto-occipital derivations (P3-M2, P4-M1, O1-M2, O2-M1) at 512 Hz. The paper describes a polysomnography set-up with more electrodes, sampled at 1064 Hz; it does not separately state the amplifier or sampling rate of the rest recordings.

## Source
- Record: https://doi.org/10.17605/OSF.IO/4M5HR (folder `Raw_Data/Resting_EEG`), CC BY 4.0
- Paper: Cross et al. (2020), Neuropsychologia 148, 107660, https://doi.org/10.1016/j.neuropsychologia.2020.107660

## Files and labels
- Each recording has 4 channels.
- 22 participants, 42 recordings (EEGLAB `.set`/`.fdt`), at most 2 minutes each.
- The recordings are discontinuous: segments were cut out before the authors published them. Each cut is marked by a `boundary` event inside the `.set` file (894 in total), whose duration gives the removed length; the removed time adds up to between 0.75 s and 85 s per recording. The remaining signal is joined together, so do not analyse across boundaries.
- `acq-sleep`: recorded in the sleep-condition session (upstream `S` files). `acq-wake`: recorded in the wake-condition session (upstream `W` files). The order of the two sessions was counterbalanced.
- Not available upstream: the wake recording of `sub-04` and the sleep recording of `sub-08`.
- The paper's behavioural analysis has 21 participants; all 22 with a rest recording are kept here.

## Changes made to the upstream files
`.fdt` signal files are byte-identical. In each `.set` header the signal-file name and file name were updated to the BIDS names, and the comment field (a local Windows path of the original export) was cleared. Event markers inside the `.set` files are as published; no events.tsv was written. The upstream `history` field records that ERPLAB continuous artifact detection was run (75 µV threshold) for 41 of the 42 recordings.

## Not converted
The behavioural, sleep-parameter and picture-norm tables and the analysis scripts remain in the source record. Sleep (polysomnography) recordings and the eyes-open rest recordings are not published.

## Ethics
The paper states: "Ethics for this study was granted by the University of South Australia’s Human Research Ethics committee (I.D: 0000032556)." All participants provided informed consent.
