[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001744-blue)](https://doi.org/10.82901/nemar.nm001744)

# Residual visual responsivity and network reactivity in Retinitis Pigmentosa - SSVEP

**Source:** https://zenodo.org/records/24104007
**DOI:** 10.5281/zenodo.24104007
**License:** CC BY 4.0

This dataset contains steady-state visual evoked potential (SSVEP) EEG recordings collected from 9 patients with Retinitis Pigmentosa (RP) and 19 healthy control participants (total N=28).

## Conversion scope

All 28 raw EEGLAB .set files (files without `_FIR` suffix) from https://zenodo.org/records/24104007 were converted to BIDS. The 28 FIR-filtered preprocessed files (`*_FIR_SSVEP.set`) were not included in this deposit; they are available at the source record.

Approximately 25.3 h of EEG recorded across 28 participants.

## Paradigm

A circular dartboard-like checkerboard divided into 16 sectors arranged in three concentric rings was presented. Each sector was stimulated in a separate block at a steady-state frequency. Event marker codes are two-digit numbers: the first digit indicates the ring (1=inner, 2=middle, 3=outer) and the second the sector position within that ring.

## Task labels

| task | description |
|------|-------------|
| ssvep | SSVEP recording across all ring/sector blocks |

## Recording setup and layout

Each recording has 64 channels (59 EEG, 4 EOG, and LM, for which the source gives no type) sampled at 1000 Hz and is stored in EEGLAB format. The source record states no amplifier or reference.

Files: `sub-<C01..C19 | P01..P13>/eeg/sub-<label>_task-ssvep_eeg.set` with a matching `_eeg.json`; `participants.tsv` gives the group (HC = healthy control, RP = patient with Retinitis Pigmentosa). Event markers are stored inside the `.set` files.

## Ethics

"Data were collected in accordance with protocols approved by the local ethics committee (CARP - Comitato di Approvazione della Ricerca sulla Persona; 08.R1/2024). All subjects gave written informed consent in accordance with the Declaration of Helsinki." Quoted from the authors' preprint on the same cohort (Siviero et al., https://doi.org/10.64898/2026.08.18.745442). The Zenodo record itself holds no ethics statement.

## Citation

Siviero, I., Mazzi, C., Savazzi, S. (10.5281/zenodo.24104007). Residual visual responsivity and network reactivity in Retinitis Pigmentosa - SSVEP. Zenodo. https://doi.org/10.5281/zenodo.24104007

## Source

Zenodo, version record 24104007: https://zenodo.org/records/24104007 (doi:10.5281/zenodo.24104007), CC BY 4.0.
