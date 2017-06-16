Welcome to the papers wiki! Just starting to put this together.

# General Overview
In essence this is a pipeline that takes a list of published academic papers and uses various APIs to add extra metadata to them. This can include numbers of citations, geolocation of first authors etc etc. With this extra metadata we should be able to generate rich pages of lists of publications (grouping things by subject, showing citations etc). Using something like Zotero we can make sure we get a structured clean list of papers to begin with.

# Pipeline overview
- Start with a list of papers in zotero
- Get the metadata for each from PubMed and DOI.org
- Merge the metadata
- Clean it
- Add some extra data to it (citations, geocode etc)
- Analyse it
- Make some web pages showing it
- Build a bibliographic reference of all of them for redistribution


# Docs to do
- combined template (with required and optional fields highlighted)
