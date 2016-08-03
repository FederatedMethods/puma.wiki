# Institution Location
There are 3 steps to getting an institution location.

1. Institution Cleaning - Get a clear institution name using first author email address or affiliation.
2. Wikidata Lookup - Carry out a wikidata query to look up the coordinate location for the clean institution name.
3. Google Address Lookup - Use google maps API to look up the approximate address (City and country) of the coordinates.

## Institution Cleaning
The cleaning code is in `/source/clean/clean.py`. Clean insititution names need to be added manualy. The cleaning file is `/config/institute_cleaning.csv`. There is a section for email addresses and for institution names. The clean names are in the right hand column.
## Wikidata Lookup
The wikidata lookup uses a SPARQL query to get the coordinates of an institution. The name of the institution on wikidata must exactly match the clean institution name for it to be found. The SPARQL returns the wikidata id for the institution. This is then used to do an API request to get all the data for the object. The property of interest is P625 which is the coordinate location of the wikidata item. Sometimes the location of the institution is not its own statement and instead the P625 property is part of the headquaters location statement. New wikidata item can be added through a link on the left sidebar. Coordinates can be added by scrolling to the bottom of the statements section on the item page. If the institution has a headquaters location it might be better to add the coordinates to the headquaters statment.
## Google Address Lookup

# Author Network

# Stop Words
The stop words file path is `/config/stopwords`. To add a word just type the word onto a new line. Comments can be created using the `|` symbol.