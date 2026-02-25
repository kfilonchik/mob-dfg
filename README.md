# Analysis Lisbon Metropolitan Area with Process Mining

This repository contains a reproducible pipeline for transforming Call Detail Records (CDRs) into structured event logs and analyzing them using process mining techniques.

> ⚠️ Raw CDR data are not publicly available due to privacy regulations.

---

## Repository Structure

The workflow consists of six Jupyter notebooks executed sequentially:

- `01-CDR2Trips.ipynb` – Transform CDR data into trips  
- `02-OD-Flows.ipynb` – Generate origin–destination flows  
- `03-Transport-Mode.ipynb` – Transport mode detection  
- `04-EventLog.ipynb` – Construct case-centric event log  
- `05-Log-Analysis.ipynb` – Process mining analysis (e.g., DFGs)  
- `06-OD-Statistics.ipynb` – OD statistics and entropy analysis  

---

## Reproducibility

While raw CDR data cannot be shared, the **final event log** is publicly available on Zenodo.

The analysis can be reproduced by running:

- `05-Log-Analysis.ipynb`  

Zenodo DOI: *(insert link here)*

---

## Event Log Structure

- **Case ID:** Trip ID  
- **Activity:** Municipality  
- **Timestamp:** Event time  
- **Attributes:** Transport mode and flow-related features  

---

## Dependencies

Main packages:

- `pm4py`
- `pandas`
- `geopandas`
- `networkx`
- `numpy`
- `matplotlib`
- `trackintel`
- `infostop`

---

## Data Availability

The original CDR dataset is not publicly accessible.  
Only derived event logs are shared to ensure reproducibility while preserving privacy.