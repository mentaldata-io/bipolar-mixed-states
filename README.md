# Bipolar Mixed States Synthetic Dataset

**Research-Grade Synthetic Mental Health Data | Version 1.0**

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
[![Privacy: k-anonymity k=12](https://img.shields.io/badge/k--anonymity-k%3D12-green.svg)]()
[![Privacy: DP epsilon<0.8](https://img.shields.io/badge/Differential%20Privacy-%CE%B5%3C0.8-green.svg)]()

## Overview

High-fidelity synthetic longitudinal dataset modeling **bipolar disorder with mixed features** (ICD-10: F31.6x). Generated using CTGAN with differential privacy guarantees for ML/AI research, clinical decision support development, and educational purposes.

| Metric | Value |
|--------|-------|
| Patients | 800 |
| Observations | 5,550 |
| Variables | 35 |
| Time Span | 12 months longitudinal |

## Privacy Guarantees

This dataset meets strict privacy standards:

- **k-Anonymity**: k = 12 (no group smaller than 12 patients)
- **Differential Privacy**: epsilon < 0.8
- **MIA Resistance**: AUC = 0.52 (near random chance)

## Key Features

### Clinical Scales
- YMRS (Young Mania Rating Scale): Mean 29.6
- HAM-D (Hamilton Depression): Mean 18.1
- GAF (Global Assessment of Functioning): Mean 44.6

### Unique Mixed-State Features
- Identity Crisis episodes (38.8%)
- Sleep Aversion patterns (65.1%)
- Stimulant Misuse risk (39.2%)
- Polypharmacy tracking (27.9%)

## Data Formats

Available in multiple formats for different use cases:

| Format | Best For |
|--------|----------|
| CSV | Universal compatibility |
| Parquet | Python/R analytics |
| SQLite | SQL queries |
| FHIR R4 | Healthcare interoperability |
| CDISC ODM | Clinical trial integration |
| Stata DTA | Statistical software |
| REDCap | Research data capture |

## Sample Data

The `/SAMPLE_DATA` directory contains a preview dataset (100 rows) to evaluate structure and quality before purchasing the full dataset.

## Reports

Professional PDF reports in `/REPORTS`:
1. **Executive Summary** - High-level overview for decision makers
2. **Statistical Analysis Report** - Detailed statistical validation
3. **Privacy Guarantees Report** - Privacy audit results
4. **Clinical Validation Report** - Clinical plausibility assessment

## Use Cases

- **ML/AI Development**: Train models for symptom prediction, treatment response
- **Clinical Decision Support**: Develop and test decision support tools
- **Research**: Test hypotheses without IRB delays
- **Education**: Train clinicians on complex mixed-state presentations

## License

This dataset is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

**Attribution-NonCommercial**: Free for research and education. Commercial licensing available.

## Full Dataset Access

To purchase the complete dataset:

- **Website**: [mentaldata.io](https://mentaldata.io)
- **Email**: contact@mentaldata.io

## Citation

```bibtex
@dataset{mentaldata_bipolar_2025,
  title = {Bipolar Mixed States Synthetic Dataset},
  author = {MentalData.io Research Team},
  year = {2025},
  version = {1.0},
  publisher = {MentalData.io},
  url = {https://mentaldata.io/datasets/bipolar-mixed-states}
}
```

---

**MentalData.io** | Research-Grade Synthetic Mental Health Data

*This is fully synthetic data - no real patients were used.*
