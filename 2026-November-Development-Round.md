
Changes made in November 2026 development round.

## Indexer switch

There is a process that runs on Airflow every 2 minutes that does the following:
- Updates facets descriptions in the index if they have changed in Fyllo
- Updates data source descriptions in the index if they have changed in Fyllo
- Updates the oldest 500 taxa in the index.


