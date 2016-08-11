#Set up#

##Environment##
Assuming a linux environment, it shouldn't matter too much which, but we've only developed/tested on recent versions of Ubuntu.

##Additional python modules##
Over and above your base python install you will need to have the following 

- pyzotero
- python-biopython
- jsonpath-rw
- python-requests
- htmlentities  
- unicodecsv

All of which can be installed with pip, e.g.:
sudo pip install pyzotero

###Biopython###
To pull out any PubMed data the biopython library is needed:


main docs here
http://biopython.org/DIST/docs/tutorial/Tutorial.html#sec%3Aefetch

http://www.nlm.nih.gov/bsd/licensee/elements_descriptions.html

maybe useful info on field descriptions
http://www.nlm.nih.gov/bsd/mms/medlineelements.html
