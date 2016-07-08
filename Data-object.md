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