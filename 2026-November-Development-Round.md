
Changes made in November 2026 development round.

## Indexer switch

There is a process that runs on Airflow every 2 minutes that does the following:
- Updates facets descriptions in the index if they have changed in Fyllo
- Updates data source descriptions in the index if they have changed in Fyllo
- Updates the oldest 500 taxa in the index.

The first two of these things are sensitive to changes in Fyllo. The taxon indexing isn't sensitive because it doesn't know how to work out which taxa have changed and which haven't (with inheritance it gets very complicated). This just ploughs through and indexes all the taxa every 15 hours or so. This is wasteful if we haven't changed anything in Fyllo for days or weeks!

<img width="497" height="74" alt="image" src="https://github.com/user-attachments/assets/5e001324-b81a-447c-a9e7-785bb9248068" />

The new feature in Fyllo is a switch for taxon indexing. If any data associated with a name WFO ID is changed in Fyllo then the switch turns on for 24 hours thus triggering a minimum of a complete re-index of taxa. If nothing has changed then it turns off. So the index is always on for 24hrs after the last modification in Fyllo but otherwise off.

<img width="497" height="74" alt="image" src="https://github.com/user-attachments/assets/944542b3-c1b3-4030-bc13-59cdbb0772fc" />

You can override the switch by clicking on it and thus force 24 hrs of indexing or prevent the indexing till the next change is made.




