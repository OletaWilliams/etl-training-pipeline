
## Modular ETL learning project focusing on API ingestion, transformation and data pipeline design.

### Pipeline stages

**Stage 1:** API ingestion layer (UKRI & Semantic Scholar)
Focus:
- API calls
- rate limits
- raw data handling

**Stage 2:** Parsing & Structure
- flattening JSON
- extracting fields
- normalising schema differences (UKRI vs Semantic Scholar)

**Stage 3:** Cleaning layer
- missing values
- type fixing
- consistent naming conventions

***Stage 4:*** Transformation
- aggregations
- derived fields (citations, counts, trends)
- simple enrichment logic

***Stage 5:*** Output Layer
- writing to CSV / database
- reusable outputs
- versioned datasets

***Stage 6:*** Combine full workflow
- combine everything
- run one full ETL flow cleanly

### Pipeline goal

Build a reusable ETL system that evolves from API ingestion -> SQL backed pipeline

## Repo structure

```
etl-training-pipeline/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── config/
│   ├── settings.py
│
├── src/
│   ├── ingestion/
│   │   ├── ukri_api.py
│   │   ├── semantic_scholar_api.py
│   │   └── base_client.py
│   │
│   ├── transform/
│   │   ├── clean.py
│   │   └── parse.py
│   │
│   ├── pipeline/
│   │   └── run_pipeline.py
│   │
│   ├── utils/
│   │   ├── logging.py
│   │   ├── retry.py
│   │   └── helpers.py
│
├── data/
│   ├── raw/
│   ├── processed/
│
├── notebooks/
│   └── exploration.ipynb
│
└── tests/
    └── test_ingestion.py
```
