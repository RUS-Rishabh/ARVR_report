# AI Coding Agent Instructions: Wind Turbine Anomaly Detection Report

## Project Overview

This is a **LaTeX academic report** documenting a multi-phase machine learning project for **wind turbine predictive maintenance**. The project involves feature engineering, clustering analysis, and anomaly detection using sensor time-series data from multiple turbines.

## Key Architecture Patterns

### Data Processing Pipeline (WP-1: Feature Engineering)

The report describes a systematic data preprocessing workflow critical for reproducibility:

1. **Imputation & Cleaning**:

   - Remove zero-only columns (identified 18 features with no variance)
   - Handle NaN values via Linear Regression imputation (e.g., `power_62_max` imputed from rotor speed)
   - Replace negative temperature values (`sensor_51`, `sensor_52`) with previous valid values
   - Fix outliers in vibration sensors (`sensor_54`, `sensor_55`, `sensor_56`) using IQR method

2. **Status Labeling Corrections**:

   - Original dataset has inconsistent anomaly labels
   - Reassign `status_type_id` to 4 (failure) when: rotor speed < 1% max AND apparent power < 0.4
   - Recognize failure pattern sequence: `0 (normal) → 5 (warning) → 4 (failure) → 1 (derated) → 0`

3. **Time-Windowing for Imbalance**:
   - Apply rolling window (window=6, overlap=3) to compress 60-min periods into single entries
   - Apply **twice**: 1:6 reduction, then 1:9 reduction to handle 93% normal/7% anomaly imbalance
   - Assign values to last timestamp to prevent data leakage

### Feature Selection Strategy

- Retain **max values** from temperature sensors (high failure correlation)
- Drop **min and std-dev** features (low discrimination power)
- Validate via correlation heatmap to remove redundant sensors
- Reference: "Failure Mode Effects and Criticality Analysis for offshore wind turbine systems" (Table 7-17)

### Model Training (Random Forest)

- **Input**: 6 turbines with paired normal/anomaly datasets
- **Output**: Multi-class classification on `status_type_id` (0, 1, 4, 5)
- **Testing**: Stratified sampling on 3 unseen turbines (82.csv, 83.csv, 21.csv)
- **Key metric**: CARE score = Coverage + Accuracy + Reliability + Earliness
- **Performance window**: Valid predictions up to 2-hour horizon; degrades beyond 6 hours

### Clustering & Change-Point Detection (WP-2 & WP-3)

- Use **DBSCAN/H-DBSCAN/OPTICS** for unsupervised anomaly detection (outliers = noise = anomalies)
- Apply **ruptures package** (kernel CPD algorithm) for change-point detection
- Validation: Clustering change points (id=220, 480) match ruptures output and metadata timestamps

## Critical Domain Knowledge

### Dataset Structure

- **Source**: 15 CSV files across 9 wind turbines, 10-minute averaged sensor readings
- **Duration**: 12+ months per turbine
- **Features**: 257 initial features → ~200 after cleaning (max/avg of 50+ sensors)
- **Key sensors**:
  - `power_62_avg/max` (active power, failure indicator)
  - `sensor_25` (rotor speed, power correlate)
  - `sensor_51, 52` (bearing temperature 1 & 2)
  - `sensor_54, 55, 56` (vibration x/y/z)

### Anomaly Definition

- Not just `status_type_id=4` labels; includes temporal patterns
- **Critical insight**: Anomalies preceded by `status_type_id=5` (other operational states)
- Duration: Reported failure on 27.csv from 15-01-2023 (id=220 to 480, ~260 entries)

## Common LaTeX Patterns

### Document Structure

- Uses `ieee` biblatex style with `\cite{}` for citations (with `backref=true` for back-navigation)
- Bibliography configuration includes `backref=true` and `hyperref=true` to enable "Cited on page X" links
- Custom `\renewcommand*{\backrefalt}` formats backref text for single/multiple citations
- Bibliography files: `cpn_all_all.bib`, `selfref.bib`, `embedded.bib`
- Figure captions in `\caption{}` serve as primary documentation
- Commented figures (`%\includegraphics`) indicate placeholders for Jupyter/Python output

### Figures & Tables

- Figures wrapped in `[H]` float specifier for fixed positioning
- Tables use `tabular*{\textwidth}` for consistent width
- Labels follow pattern: `\label{fig:active_power}`, `\label{table:care_score_82}`
- Captions should reference specific datasets (e.g., "27.csv") and metrics (e.g., "3 hour horizon")
- **Back-navigation for URLs**: Use `\href{URL}{\url{URL}} \label{ref:identifier}` pattern (e.g., `\href{https://arxiv.org/...}{\url{...}} \label{ref:care_score}`)

## Editing Guidelines

### When Adding Analysis Results

1. Update `.tex` with descriptive captions matching notebook variable names (e.g., "sensor_54_avg vibration distribution")
2. Uncomment `\includegraphics` line; ensure path is `images/filename.png`
3. Add table entry if introducing new metrics (follow existing table format in WP-1 Results)
4. Reference relevant horizon/threshold if result depends on preprocessing parameters

### Back-Navigation for References

When citing sources or referencing URLs:

- Use `\cite{key}` for bibliography citations (automatically generates "Cited on page X" in bibliography)
- For inline URL references, use: `\href{URL}{\url{URL}} \label{ref:descriptive_name}`
- Examples in document:
  - FMEA reference: `\label{ref:fmea_offshore}`
  - CARE score: `\label{ref:care_score}`
- **PDF Feature**: Clicking "Cited on page" links in bibliography jumps back to where citation appears; clicking reference URL jumps to external link

### When Modifying Data Processing Description

- Update both the narrative section AND any algorithm pseudocode/tables
- If changing window size (currently 6/3 or 9/3), update figure captions and ratio tables
- Note that changes to preprocessing affect downstream clustering/ruptures results

### Validation Checkpoints

- Always cross-reference WP-1 (feature engineering) → WP-2 (clustering) → WP-3 (ruptures)
- Ensure anomaly IDs mentioned (id=220, 480) align across all three work packages
- Check CARE score improvements at each work package stage

## Build & Compilation Notes

- Use `latexmk` for compilation (evidenced by `.fdb_latexmk` file)
- Ensure `\addbibresource{./assets/literature.bib}` path matches actual bib file locations
- Generated files (`.bcf`, `.run.xml`, `.fls`) auto-cleaned after successful compilation

## Key Files to Reference

- **Main document**: `Report_NLP.tex` (534 lines, structured by work packages)
- **Bibliography**: Check specific paper DOI URLs for machine learning references (e.g., CARE score paper at arxiv.org/html/2404.10320v2)
- **Images directory**: `images/` (contains logo and future figure placeholders)
