# De-identified questionnaire and EEG derived data for manuscript analyses

This repository contains de-identified derived questionnaire and EEG data sufficient to reproduce the main analyses reported in the associated manuscript.

## Associated manuscript
**Title:** Gum chewing after cognitive load: Sex differences in EEG and subjective responses over time

## Repository contents
- `derived_questionnaire_data.csv`  
  De-identified derived questionnaire data used for the main questionnaire analyses.

- `questionnaire_codebook.csv`  
  Codebook describing the variables, coding scheme, and response scale used in `derived_questionnaire_data.csv`.

- `derived_eeg_data.csv`  
  De-identified derived EEG data used for the main EEG analyses.

- `eeg_codebook.csv`  
  Codebook describing the variables, coding scheme, EEG channels, frequency bands, and metric used in `derived_eeg_data.csv`.

## Questionnaire data
The questionnaire dataset contains de-identified repeated-measures responses collected during the experiment.

### Included variables
The questionnaire dataset includes participant identifier, sex, questionnaire item code, measurement time point, and questionnaire response score.

### Questionnaire items
- `1 = Unpleasant–Pleasant`
- `2 = Drowsy–Alert`

### Time point definitions
- `1 = Tb`: baseline before task
- `2 = Ts`: immediately after the cognitive task
- `3 = T5`: after 5 minutes of gum chewing
- `4 = T10`: after 10 minutes of gum chewing
- `5 = T15`: after 15 minutes of gum chewing

### Questionnaire score
Questionnaire responses were recorded on an 11-point bipolar scale ranging from `-5` to `5`.

## EEG data
The EEG dataset contains de-identified derived EEG values used in the manuscript analyses.

### Included variables
The EEG dataset includes participant identifier, sex, measurement time point, EEG channel, frequency band, metric, and observed value.

### EEG channels
- `Fp1`
- `Fp2`
- `F3`
- `F4`
- `F7`
- `F8`

### EEG frequency bands
- `theta = 4–8 Hz`
- `alpha = 8–12 Hz`
- `midbeta = 15–20 Hz`
- `beta = 12–30 Hz`
- `highbeta = 20–30 Hz`
- `gamma = 30–50 Hz`

### EEG metric
The released EEG dataset includes relative power values only.

Relative power was calculated by dividing the absolute power of each frequency band by the total power across `4–50 Hz` after frequency analysis using Welch’s method with a 3-s Hamming window and 50% overlap.

## Data processing note
The files in this repository contain de-identified derived data prepared for research transparency and reproducibility. These files are intended to support reproduction of the main analyses reported in the manuscript.

## Data availability note
This repository includes de-identified derived data sufficient to reproduce the main analyses. Raw EEG data and the full dataset are not publicly available due to institutional restrictions and the sensitivity of human participant data.

**Repository DOI:** https://doi.org/10.5281/zenodo.19464427
