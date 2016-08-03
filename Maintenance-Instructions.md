# Institution Location
There are 3 steps to getting an institution location.

1. Institution Cleaning - Get a clear institution name using first author email address or affiliation.
2. Wikidata Lookup - Carry out a wikidata query to look up the coordinate location for the clean institution name.
3. Google Address Lookup - Use google maps API to look up the approximate address (City and country) of the coordinates.

## Institution Cleaning
The cleaning code is in `/source/clean/clean.py`. Clean insititution names need to be added manualy. The cleaning file is `/config/institute_cleaning.csv`. There is a section for email addresses and for institution names. The clean names are in the right hand column.
## Wikidata Lookup

## Google Address Lookup

# Author Network

# Stop Words
The stop words file path is `/config/stopwords`. To add a word just type the word onto a new line. Comments can be created using the `|` symbol.