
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

## You can now sort snippets by various feels

<img width="798" height="414" alt="image" src="https://github.com/user-attachments/assets/1b7ce10e-679b-4d84-afee-6c77db163e32" />

## The GitHub browser remembers the last folder

I've also added the full path to the head of the folder picker. 

<img width="578" height="616" alt="image" src="https://github.com/user-attachments/assets/39d235ba-16aa-4092-978f-6916370928a5" />

There is an edgecase where it might appear to fail. If you open the browser on a page, browse around then close it without picking a new file then open it again it will default to the value stored on that page you launched it from not the one you last looked at in the browser. Is this a bug or feature? It would be hard to sort out so I'm calling it a feature! 

Generally it should be easier to use.
