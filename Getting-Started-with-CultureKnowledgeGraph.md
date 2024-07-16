[*This file is currently work in progress*]

This Getting-Started demonstrates how to fetch data from the Culture Knowledge Graph, how to collect subsequent data from the German National Library, and how to combine and visualise the data, cumulating in a basic network visualisation. From a content perspective, we will look at the letters of Ferdinand Gregorovius. The letters unveil Gregorovius' connections to his scientific peers in 19th century Europe and thus allow for a unique peek into the history of European science. Our goal here will be to visualise Gregorovius' network sorted by certain years. Of course, the preserved corpora only serves as an exemplary dataset to showcase the workflows possible by querying the Culture Knowledge Graph from within Facepager and linking the results with information from further databases.

INSERT NETWORK GRAPH HERE

The [Culture Knowledge Graph](https://nfdi4culture.de/services/details/culture-knowledge-graph.html) connects research data produced within the [NFDI4Culture](https://nfdi4culture.de/index.html) research landscape, improving the findability, accessibility, interoperability and reusability of cultural heritage data. It brings together data from the Culture Research Information Graph and the Research Data Graph (for more information see this [presentation](https://zenodo.org/records/7748740)). Data is provided as Linked Open Data and in part accessible via the [NFDI4Culture Metadata RESTful API](https://nfdi4culture.de/resource/about.html), but mainly via its [SPARQL endpoint](https://nfdi4culture.de/resources/knowledge-graph.html). The latter can be queried using the [NFDIcore ontology](https://ise-fizkarlsruhe.github.io/nfdicore/) as well as the [NFDI4Culture ontology (cto)](https://nfdi4culture.de/ontology) (which increasingly replaces the [Culture Graph Interchange Format (CGIF)](https://nfdi4culture.de/go/E3712 "https://nfdi4culture.de/go/E3712")) in combination with further community standard ontologies.

To follow along, you will need to install the following software:   
- [Facepager](https://github.com/strohne/Facepager/releases)  (part 1)
- [R](https://www.r-project.org/) and [RStudio Desktop](https://posit.co/download/rstudio-desktop/) (part 2)
- [Gephi](https://gephi.org/) (part 3)

Depending on your previous experience with the software, learning about Facepager's [basic concepts](https://github.com/strohne/Facepager/wiki/Basic-Concepts) will certainly make it easier follow.

**DISCLAIMER:** The Culture Knowledge Graph is work in progress. Currently, only a handful of datasets are accessible through its SPARQL endpoint using the NFDI4Culture Ontology. To get an up-to-date overview of the already integrated data feeds, please, see the [Culture Knowledge Graph's public online dashboard](https://superset.adwmainz.net/superset/dashboard/culture-kg-kitchen/?standalone=true&native_filters_key=6vNvfEpzYkCXMKYPFZxb7d3YoOsYARfKBMyjxGhQ-KjqSdsYzXe-UHDQKS1q3TEj). 
Furthermore, there will be user-friendly SPARQL Endpoint Explorer eventually. Yet, until published, a query containing only the url of a resource will result in a table describing all available metadata (see this [example](https://nfdi4culture.de/resources/knowledge-graph.html#query=PREFIX%20rdf%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0ASELECT%20%3Fpred%20%3Fobj%20WHERE%20%7B%0A%20%20%3Chttps%3A%2F%2Fgregorovius-edition.dhi-roma.it%2Fletters%2FG067797%3E%0A%20%3Fpred%20%3Fobj%20.%0A%7D%20&endpoint=https%3A%2F%2Fnfdi4culture.de%2Fsparql&requestMethod=POST&tabTitle=Example-Letter-Gregorovius&headers=%7B%7D&contentTypeConstruct=application%2Fn-triples%2C*%2F*%3Bq%3D0.9&contentTypeSelect=application%2Fsparql-results%2Bjson%2C*%2F*%3Bq%3D0.9&outputFormat=table)). 
The User-Policy and guidelines of the Culture Knowledge Graph are being worked on as well. For the time being we advise you to be mindful of potential query limits.
# Part 1: Get GND IDs of Ferdinand Gregorovius' addressees by years

We begin by fetching detailed information about the letters of Ferdinand Gregorovius from a specific year(s) stored in the Culture Knowledge Graph. The benefit of using Facepager to issue the query instead of the online SPARQL endpoint will reveal itself once we want to complement our initial fetch with data from other databases. Let's dive in:

1. **Create a database:** Click *New Database* in the [Menu Bar](https://github.com/strohne/Facepager/wiki/Layout#menu-bar) of Facepager to create a blank database. Save it in a directory of your choice.
2. **Setup the Generic module:** From the *Presets* tab in the Menu Bar select and *Apply* the *NFDI4Culture* preset "1 Get GND IDs of Ferdinand Gregorovius' letter addressees". The [Generic module](https://github.com/strohne/Facepager/wiki/Query-Setup.-Generic) in the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) will refresh instantly. Notice that the base and resource paths are now set to call the [SPARQL endpoint](https://nfdi4culture.de/resources/knowledge-graph.html) of NFDI4Culture. Additionally, two *Headers* have been placed. *Accept* specifies the data format returned by our query. We want the results to be returned in JSON-format. *Content-Type* prepares the query by requesting an unencoded SPARQL query string. As we will query via POST directly, it is crucial to set the *Method* to *POST*. For a more detailed explanation of all adjustments, check the [SPARQL chapter from the Triply API documentation](https://docs.triply.cc/triply-api/#sparql). At the heart of our data collection lies our SPARQL query itself. It can be pasted into the *Payload* box. The prepared query at hand contains a seed node placeholder (see next step). Making an effort to learn the basics of SPARQL's syntax will allow you to literally understand any such query and, more crucially, let's you write your own queries, thus empowering you to answer (research) questions of your interest. A great resources to start with is, for example, [Wikidata's introduction to SPARQL](https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial).

![[images/nfdi4culture/gregorovius/1_querysetup_ckg.png]]

3. **Add nodes:** Before fetching data, you will need to provide one or more seed nodes which will fill in the placeholder mentioned above during the actual request. To do so, select *Add Nodes* in the Menu Bar. In the open dialogue box enter one or more years (e.g. 1851, 1853, etc.). If you have a closer look at the SPARQL query, you will find that your seed nodes will fill in a placeholder within a filter restricting the results to the years specified. Include as many nodes (years) as are of interest to you.

![[images/nfdi4culture/gregorovius/1_add_nodes.png]]

4. **Fetch data:** Select one or more seed nodes, then hit *Fetch Data* at the bottom of the Query Setup. Facepager will now fetch data based on your setup. Once finished, you can inspect the data by expanding your seed node or clicking *Expand nodes* in the Menu Bar. For more detail, select a child node and review the raw data displayed in the [Data View](https://github.com/strohne/Facepager/wiki/Layout#data-view) to the right. The information here can be a little messy. To get a comprehensive overview of only the data interesting to you, play around with the [Column Setup](https://github.com/strohne/Facepager/wiki/Layout#column-setup) to define what information will be displayed in the [Nodes View](https://github.com/strohne/Facepager/wiki/Layout#nodes-view).

![[images/nfdi4culture/gregorovius/1_columnsetup.png]]

Because we are interested in the addressees of Ferdinand Gregorovius, what we want to be displayed is the date of any given letter from the specified year, the letter's label, and the names of all persons addressed or mentioned by Gregorovius. However, these names are glaringly missing. They are not contained within the data we fetched. Instead, what we do find are GND IDs of Gregorovius' relations. GND IDs refer to the "Gemeinsame Normdatei" (Integrated Authority File) ID. It is used in Germany primarily for the unique distinction of entities in library catalogs and allows to manage and link bibliographic records. Fortunately for us, the German National Library provides Entity-Fact sheets which we can use to quickly translate the GND IDs stored in the Culture Knowledge Graph by applying a second preset. This is where Facepager's strong suit comes into play.  

5. **Apply second preset:** To do so, from the *Presets* tab in the Menu Bar select and *Apply* the *NFDI4Culture* preset "2 Translate GND ID to a person's name". The [Generic module](https://github.com/strohne/Facepager/wiki/Query-Setup.-Generic) in the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) will refresh instantly. Now, the base and resource paths are set to call the [Entity Facts API](https://www.dnb.de/EN/Professionell/Metadatendienste/Datenbezug/Entity-Facts/entityFacts_node.html#doc250704bodyText8) of the German National Library (DNB). Further, a new placeholder as been introduced as a parameter. The *key* parameter specifies what information will be returned. The preset at hand only asks for the *preferredName* associated with a GND ID. Please, see this [overview](https://wiki.dnb.de/pages/viewpage.action?pageId=134055670) to get an idea of the data provided by the Entity Facts API. Please, mind the German National Library's [Terms of Use](<a href="https://www.dnb.de/EN/Professionell/Metadatendienste/Datenbezug/geschaeftsmodell.html">https://www.dnb.de/EN/Professionell/Metadatendienste/Datenbezug/geschaeftsmodell.html</a>).

![[images/nfdi4culture/gregorovius/2_querysetup_dnb.png]]

6. **Add nodes:** Before fetching data, usually you would have to provide one or more seed nodes which would then fill in the placeholder mentioned above during the actual request. However, this time this is not to be done manually. Notice that the Object IDs of all child nodes from our first data collection already match the GND IDs we are interested in. 

![[images/nfdi4culture/gregorovius/2_add_nodes_dnb.png]]

7. **Fetch data (again):** Therefore, simply select all child nodes instead and *Fetch Data* again. Facepager will fetch data based on your setup once more. Once finished, you can inspect the data by expanding your child node or clicking *Expand nodes* in the Menu Bar. For more detail, select one of the new child nodes and review the raw data displayed in the [Data View](https://github.com/strohne/Facepager/wiki/Layout#data-view) to the right. Again, the information here can be overwhelming. For now, we are only interested in the preferred name of a person. The preset has already adjusted the [Column Setup](https://github.com/strohne/Facepager/wiki/Layout#column-setup) accordingly. You have now successfully translated the GND IDs into more meaningful names. Our dataset is complete.
8. **Export data:** Expand all nodes and select the ones you want to export. Hit [*Export Data*](https://github.com/strohne/Facepager/wiki/Export-Data) to get a CSV-file. Notice the options provided by the export dialogue. You can open CSV files with Excel or any statistics software you like.   

If you want to prepare and clean the data to eventually visualise them in a network graph, continue to follow the last two sections of this Getting-Started.
# Part 2: R script

If you wish to continue by visualising the data you just collected, the next step is all about data preparation in RStudio. The R script below provides a jump-start by instantly creating a nodes list and an edges list both needed for the network analysis later on.
  
1. Begin by creating a new RStudio project.  
2. Move the CSV file (ckg_gregorovius.csv) into the project directory.   
3. Create a new R script, paste the following code, then run the script to produce two new CSV files containing nodes and edges. They will be saved in your project directory. Make sure to set the working directory to the source file location via the *Session* tab in the menu bar.
  
``` r
# load packages and data
library(tidyverse)

data <- read_csv2("ckg_gregorovius.csv")

# prepare data
# - convert parent_id from string to numeric to enable left_join (as.numeric)
data$parent_id <- as.numeric(data$parent_id)

# - filter out irrelevant rows  (filter)
# - merge rows where id and parent_id match across rows (left_join)
# - combine values, rename & select relevant columns (mutate & select)
# - remove redundant rows by dropping NAs (drop_na) 
data <- data %>%
  filter(object_type == "data") %>%
  left_join(data, by = c("id" = "parent_id"), suffix = c("", ".y")) %>%
  mutate(
    year = year(date.value),
    addressee = coalesce(preferredName, preferredName.y)
    ) %>%
  select(
    id,
    parent_id,
    gnd=object_id,
    year,
    addressee,
    letter=letterLabel.value
    ) %>% 
  drop_na()

# edges
# - join parent row to every row  (left_join)
# - select and rename columns  (select)
# - remove duplicates  (distinct)
edges <- data %>%
  left_join(data,by="letter") %>% 
  filter(gnd.x != gnd.y) %>% 
  select(source=gnd.x,target=gnd.y) %>%
  distinct() %>%
  na.omit()

# nodes
# - select and rename columns (select)
# - remove duplicates (distinct), omit if frequency is of relevance
nodes <- data %>%
  select(ID=gnd,Label=addressee, year) %>% 
  distinct()

# save nodes and edges for Gephi
write_csv2(edges,"gregorovius_edges.csv",na = "")
write_csv2(nodes,"gregorovius_nodes.csv",na = "")
```
# Part 3: Gephi

You are now ready to visualise the data in Gephi and get an intuitive idea of Ferdinand Gregorovius' social network of the 19th century. Gephi is of course not your only option. R and RStudio, for example, let you build network graphs as well.

1. **Import data:** Find the *Import spreadsheet* button in the *Data Laboratory* tab to first load the nodes list and then the edges list. When navigating the dialogue box, make sure that you import the nodes list as a *Nodes table* and the edges list as an *Edges table*. Select *Append to existing workspace* at the end of the import.
2. **Organise network:** Head back to the *Overview* tab to see your nodes distributed randomly. *Run* the layout algorithm *Force Atlas 2* to kick-start your network visualisation. In this layout, connected nodes are positioned closer to each other. Take some time to play around with the settings. You can pull nodes apart by using a higher scaling or avoid overlapping nodes by checking *Prevent Overlap*. Further exploration of the network might be enable by altering the colour or size of nodes in the *Appearance* section.
3. **Export network graph:** Select the *Preview* tab to export your network graph either as SVG, PDF, or PNG. Here, you will also find some additional options to finalise the appearance of your graph.

PICTURE NEEDS REPLACEMENT ![[images/wikidata/gephi_layout.png]]

There is a wealth of resources available online to get a more profound idea of the available features in Gephi. Start by looking up [tutorials on YouTube](https://www.youtube.com/playlist?list=PLk_jmmkw5S2BqnYBqF2VNPcszY93-ze49) about network visualisations as well as analyses and check out [briatte's Awesome Network Analysis resource list on GitHub](https://github.com/briatte/awesome-network-analysis). Or, if German does not scare you off, have a look at Jünger and Gärtner's (2023) open-access introduction to [Computational Methods for the Social Sciences and Humanities](https://doi.org/10.1007/978-3-658-37747-2) (Chapter 3 focusses on data formats, Chapter 10 on network analyses).
# What's next?

- If you are intrigued by network graphs, look into our [Getting Started with YouTube Networks](https://github.com/strohne/Facepager/wiki/Getting-Started-with-YouTube-Networks) or [Getting Started with Wikidata](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Wikidata#part-2-r-script) to gain more inspiration of the analyses possible with Facepager. 
- For an overview of what other data can be fetch using Facepager, browse through our diverse [Getting Started series](https://github.com/strohne/Facepager/wiki/Getting-Started). Learn, for example, [how to obtain detailed information about scholarly works](https://github.com/strohne/Facepager/wiki/Getting-Started-with-OpenAlex) stored in OpenAlex' free and open online repository of the world's research system.