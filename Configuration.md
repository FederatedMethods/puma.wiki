All configuration is done by editing the config file. 

# Config File

The config file is called something like config.ini has several variables that need to be changed. This allows the script to run for different studies. The path of the config file to be used can be changed in `/source/config/config.py`.

## Project Details

The project `name` sets the main title on the html pages. The `short_name` sets the file paths for the cache and html outputs.

The `colour_hex_primary` and `colour_hex_secondary` allows the sites colour scheme to be changed in one place. The primary colour is the main colour used for the sites top bar and other headings. The secondary colour is used on some charts.

`header_image_url` is the address of the image in the top header bar.  
`header_institution` is the title that is displayed when a user hovers over the image.  
`header_institution_url` is the address the user is taken to when they click on the image.

`side_image_url` is the address of the image on the left below the navigation menu.  
`side_image_link` is the address the user is take to when they click on the image.

## Scopus

`scopus_force_citation_update` forces the script to ignore the cache and get new citation data.  
`scopus_api_key` is the API key used for getting citation data from Scopus.  
`scopus_citation_max_age_days` is the maximum age in days that a citation count will not be overridden (This value applies to Scopus and EuropePMC citation counts).  
`scopus_run_citation` is a flag that decides whether or not to allow the add.citations.citations script to run (The EuropePMC citations are retrieved as part of the add.citations.citations script so that is also affected by this flag).

## Google APIs

It might make sense to use different API keys for different studies depending on the request quotas for the different APIs. For some APIs, e.g. google maps, the quota is for your google account not individual API keys so having separate API keys on the same account will not help (Look at the [Maintenance Instruction](https://github.com/OllyButters/papers/wiki/Maintenance-Instructions) page for instructions on how to get google API keys).

### Google Maps API Key Setup

To setup and edit Google API keys you must use the google developers console [https://console.developers.google.com](https://console.developers.google.com).  

After creating an account click the "project" dropdown in the top left and create a new project. After creating a project select `library` from the menu on the left. In the Google Maps APIs section select `Google Maps Geocoding API` and then click on `enable` at the top. The select `Credentials` from the menu on the left and click on `Create credentials` and then `API Key`. Create a new browser key and follow through the options. The API Key should not actually be used on a browser but that options allows you to create a key without specifying an IP address or website address which makes running the script from different IP addresses a problem. 

If this system is later changed to run on a single server then a server API key can be created with the appropriate IP address set and it can just replace the old browser key in the config file.

## Logging

`loglevel` set the log level.

## Metrics

For some calculations on the metrics page the `metrics_study_start_year` and `metrics_study_current_year` need to be set appropriately.

## Pages

You may choose to hide or display certain pages. The options in this section let you hide specific ones. It does not prevent the page from being generated. It just doesn't show the page on the navigation menu.



VVV TO MOVE VVV
**Need to check if these have been added elsewhere.**

# Institution Location (Geocode)
There are 3 steps to getting an institution location.

1. Institution Cleaning - Get a clean institution name using first author email address or affiliation.
2. Wikidata Lookup - Carry out a wikidata query to look up the coordinate location for the clean institution name.
3. Google Address Lookup - Use google maps API to look up the approximate address (City and country) of the coordinates.

## Institution Cleaning
The cleaning code is in `/source/clean/clean.py`. Clean insititution names need to be added manualy. The cleaning file is `/config/institute_cleaning.csv`. There is a section for email addresses and for institution names. The clean names are in the right hand column.

## Wikidata Lookup
The wikidata lookup uses a SPARQL query to get the coordinates of an institution. The name of the institution on wikidata must exactly match the clean institution name for it to be found. The SPARQL returns the wikidata id for the institution. This is then used to do an API request to get all the data for the object. The property of interest is P625 which is the coordinate location of the wikidata item. Sometimes the location of the institution is not its own statement and instead the P625 property is part of the headquarters (P159) statement.

New wikidata items can be added through a link on the left sidebar ([New Wikidata Item](https://www.wikidata.org/wiki/Special:NewItem)). A lot of the Wikidata items that have been added have been removed this might be because admins do not think that the descriptions and aliases are good enough so make sure the description is complete. Wikidata items are made up of statments, e.g. Coordinate location. Statements can be added by scrolling to the bottom of the statements section on the item page and clicking "add" and then type "coordinate location" or "P625" into the property box. If the institution has an existing headquarters statement it might be better to add the coordinates to the headquarters statement. This is also a good idea if the institute is spread out over a city rather than being on one campus. In the big papers data object the coordinates can be accessed using the index `['Extras']['LatLong']`.

There can be problems when the names of institutions are different in different languages. For example, the Technische Universität München was originally listed on wikidata under its German name but on English google is is referred to as Technical University of Munich. This is a problem because the query attempts an exact match with the English label. The script should be able to handle the special characters, such as ü, but you need to be careful when deciding what name to put into the institute cleaning file.

### Coordinates Backup

A problem with Wikidata is that after adding items they are moderated and can be deleted. This happened a lot of times during development and they do not give a reason for doing it. The is especially true for some of the old institutes that don't exist anymore and is therefore difficult to reference. The Wikidata route is the preferred data because it ensures data is up to data and can easily be corrected, but if adding an institute to Wikidata just isn't possible the coordinate data can be added to the `institute_coordinates.csv` file in the config folder. (Wikidata will override the csv file)

## Google Address Lookup
The coordinates need to be converted to cities and countries to be plotted on the different maps on the html pages. The google maps API takes in the coordinates and returns a breakdown of the address. The country and city are set in the big data object at the following indexes `['Extras']['country_code']` and `['Extras']['postal_town']`.

# Author Network
The best looking and easiest network graphs for this problem are force directed graphs. You put in the node data and connections data and it should arrange itself without having to give any position values for the nodes. Initially it was done in real time on the webpage using the d3 library. But with 2000+ author and 40000+ connections it became far to slow. The only solution to solve the time constraints is to pre-calculate the graph and provide a static image to the users. A very good program to do this with is [Gephi](https://gephi.org/).

The script outputs 2 csv files that are in the correct format for Gephi to use. They can be found at `/html/authornetwork/nodes.csv` and `/html/authornetwork/connections.csv`

## Gephi graph creation process
Once Gephi is installed and you have created a blank graph, import the csv files by going to File > Import spreadsheet. You will need to import both and ensure you select the correct option from the nodes and connections drop down menu. Make sure you untick the "Create missing nodes" option on the second page when you import the connections file.

To transform it into a force directed graph go to the overview tab and in the bottom left pane select "Force Atlas" as the layout type and press `run`. You will need to then leave it to run until it has a reasonable layout. When it looks ok press `stop`.

There are lots of customisation options.

To export it as a image got to `File > Export > SVG/PDF/PNG file`. Select PNG and then in options you need to make is sufficently large that the text can actually be read. I went for something about 15000x15000 pixels. The should be changed depending on how wide the graph is compared to its height.

This then needs to be placed as `/config/<short study name>_author_network.png` in order to be copied into the html pages.