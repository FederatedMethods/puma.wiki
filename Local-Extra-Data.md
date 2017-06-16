There are several parts of the script that require additional local data. This is actual data (i.e. not configuration) that is either used for decision making, or is needed as it cannot be gotten from external APIs.

These may require some small additions in order to get the script to work properly for all papers. If you can't see the way to resolve an issue on this page click [here](Fixing-errors) where you will be able to see what to do when data is missing for online abstract libraries (e.g. publication date).

# Institution Cleaning

Affiliation names need to be "cleaned" so that wikidata queries can be performed. The cleaning code is in `/source/clean/clean.py`. Clean institution names need to be added manually. The cleaning file is `/config/institute_cleaning.csv`. There is a section for email addresses and for institution names. The clean names are in the right hand column.

# Institute Coordinates Backup

A problem with Wikidata is that after adding items they are moderated and can be deleted. This happened a lot during development and they do not give a reason for doing it. This is especially true for some of the old institutes that don't exist anymore because is therefore difficult to reference. The Wikidata route is the preferred data because it ensures data is up to date and can easily be corrected, but if adding an institute to Wikidata just isn't possible the coordinate data can be added to the `institute_coordinates.csv` file in the config folder. (Wikidata items will override the csv file)

# Stop Words

Stop words are used for the abstract word analysis to filter out irrelevant words such as "and" and "the". The stop words file path is `/config/stopwords`. To add a word just type the word onto a new line. Comments can be created using the `|` symbol.

# Executive Committee

On the lists of papers a message will appear to notify a user that at least one author for a publication was on the cohort executive committee when it was published. To edit the list of committee members the file is located in `/config/<short name>_exec_members.csv`. The first column is the start date, the second is end date and the final column is the name which should be surname and first initial to match the clean name. If the person is currently on the committee then you should leave the second column blank. You can have multiple rows for a single person if they were on the committee on two separate occasions.

If you do not want to use this feature you will still need to create a blank csv file otherwise the script will fail.