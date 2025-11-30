# Sample Data Preview

This folder contains a **limited preview** of the Bipolar Mixed States Synthetic Dataset.

## sample_preview.csv

- **Rows**: 100 (out of 5,550 total)
- **Columns**: Selected key variables
- **Purpose**: Demonstrate data structure and quality

## Important Notice

This is a **small sample** for evaluation purposes only. The full dataset includes:

- 800 unique patients
- 5,550 longitudinal observations
- 35 variables
- Multiple data formats (CSV, Parquet, SQLite, FHIR, CDISC)

## Columns Included

| Column | Description |
|--------|-------------|
| patient_id | Unique patient identifier |
| visit | Visit number (1-7) |
| age | Patient age |
| sex | Patient sex (M/F/Suppressed) |
| diagnosis | ICD-10 diagnosis code |
| ymrs | Young Mania Rating Scale (0-60) |
| hamd | Hamilton Depression Rating (0-52) |
| madrs | Montgomery-Asberg Depression (0-60) |
| cgi_bp | Clinical Global Impression-Bipolar (1-7) |
| bprs | Brief Psychiatric Rating Scale (24-168) |
| gaf | Global Assessment of Functioning (0-100) |
| phq9 | Patient Health Questionnaire (0-27) |
| identity_crisis | Post-diagnosis identity crisis (True/False) |
| identity_crisis_severity | Severity score (0-10) |
| sleep_aversion | Sleep aversion in mania (True/False) |
| average_sleep_hours | Mean daily sleep |
| stimulant_misuse | Stimulant misuse pattern (True/False) |
| polypharmacy_conflict | Stimulant + sedative use (True/False) |
| primary_medication | Primary mood stabilizer |
| adverse_events | Reported adverse events |

## Full Dataset Access

For access to the complete dataset, please contact:

- **Website**: https://mentaldata.io
- **Email**: contact@mentaldata.io

## License

This sample is released under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
