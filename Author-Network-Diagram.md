The best looking and easiest network graphs for this problem are force directed graphs. You put in the node data and connections data and it should arrange itself without having to give any position values for the nodes. Initially it was done in real time on the webpage using the d3 library. But with 2000+ author and 40000+ connections it became far to slow. The only solution to solve the time constraints is to pre-calculate the graph and provide a static image to the users. A very good program to do this with is [Gephi](https://gephi.org/).

The script outputs 2 csv files that are in the correct format for Gephi to use. They can be found at `/html/authornetwork/nodes.csv` and `/html/authornetwork/connections.csv`

# Gephi graph creation process

Once Gephi is installed and you have created a blank graph, import the csv files by going to File > Import spreadsheet. You will need to import both and ensure you select the correct option from the nodes and connections drop down menu. Make sure you untick the "Create missing nodes" option on the second page when you import the connections file.

To transform it into a force directed graph go to the overview tab and in the bottom left pane select "Force Atlas" as the layout type and press `run`. You will need to then leave it to run until it has a reasonable layout. When it looks ok press `stop`.

There are lots of customization options.

To export it as a image got to `File > Export > SVG/PDF/PNG file`. Select PNG and then in options you need to make is sufficiently large that the text can actually be read. I went for something about 15000x15000 pixels. The should be changed depending on how wide the graph is compared to its height.

This then needs to be placed as `/config/<short_name>_author_network.png` in order to be copied into the html pages.