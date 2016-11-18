The initial list of publications comes from Zotero, so that needs to be set up first.

## Create a group
Call it whatever you want, add some blurb/images if you want. Note this should be a group library and not a personal library.

## Create some collections
Make a hierarchy of collections in the group library. We have gone with:
- Abandoned
- Published
    - Refereed
    - Not refereed
- Submitted

The logic here is that the pipeline can then deal with the refereed and not refereed publications separately. The Abandoned and Submitted folders can just be ignored by the pipeline and serve as a reference for whoever manages the publications lists.

## Create an API key
Go to Settings > Feed/API

Create a key that has read only access to the group library. Make sure not to give access to anything else - your personal library or any other groups you may belong to.


## Putting information into zotero
Probably need to write a section on this!
One point to note is that exporting/importing the data doesn't work with the zotero RDF file format - use BiBTex instead.

The best way to use zotero is with the firefox plugin, so install that first. This will give access to features like adding a publication by just using the DOI.

It is important to add the publication my PMID if you can - that adds the PMID to the notes field, if you add it by DOI then it will not get the PMID from anywhere, so the lookup to PubMed later will fail.
