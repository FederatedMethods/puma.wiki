Pretty much everything is based on the data object we build early on. It is this that gets passed from function to function. It is a list of dictionaries, each list item (i.e. each dictionary) containing all the metadata for a single paper. 

    [
        {
            "IDs" : {
                "hash":
                "DOI":
                "PMID":
                "zotero":
             }
             "Extras" : {
                "CleanInstitute":
                "Citations":
                "LatLong": {
                    "Lat":
                    "Long":
                 }
             }
             all the other fields... 
        },
        {next paper},
        {next paper}
    ]


-----------------

    [
        {
            IDs:
            {
                hash:
                PMID:
                zotero:
                DOI:
            }
            clean:                   <- Cleaned, gold standard data that gets used in analysis and webpages
            {
                first_author:
                {
                    name
                    institute
                }
                full_author_list
                location:
                {
                    clean_institute
                    latitude
                    longitude
                    postal_town
                    country_code
                }
                year_published
                title
                abstract
                citations:
                {
                    scopus:
                    {
                        count
                        age                <-- Need to keep track of how old the citation are
                    }
                    PMC:
                    {
                        count
                        age
                    }
                }
                keywords:
                {
                    mesh:                 <-- Structure in mesh terms, not in general keywords
                    {
                        term
                        major
                    }
                    other
                }
                journal
            }
            merged:                   <-- Entire output of collate
            {
                author
                abstract
                zotero_extra:
                {
                    whatever_1
                    whatever_2
                    etc
                }
                <rest of the expected fields>
                <all of the other fields from the raw data>
             }
             raw:                      <-- Place holder showing where could be added in future
             {
                 zotero
                 pubmed
                 doi
             }
         }
    ]
