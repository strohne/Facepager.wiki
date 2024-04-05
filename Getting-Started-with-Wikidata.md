[*This file is currently work in progress*]

This tutorial introduces you to the steps necessary to construct a basic network linking German writers of several literary movements through cities relevant to their lives and work using freely available data from Wikidata. Any emerging spatial clusters potentially tell us about mutual influences of writers and possibly even movements. Does the emergence of new literary movements, for example, coincide with geographical shifts mirroring the beginning of a new zeitgeist? Ideally, keeping this aim in mind will not only help you comprehend the following undertaking more easily but make you think of your own (advanced) questions. 

[[images/wikidata/writers_network.png]]

Starting of, you will learn how to obtain all data needed using Facepager. After successfully exporting the data, in the second part of this tutorial, you will find a R script that will allow you to prepare a node and an edge list ready to be imported into Gephi. Finally, we provide a short overview how to visualise the network using Gephi.

To follow along, you will need to install the following software:   
- [Facepager](https://github.com/strohne/Facepager/releases)  
- [R](https://www.r-project.org/) and [RStudio Desktop](https://posit.co/download/rstudio-desktop/)  
- [Gephi](https://gephi.org/)   
  
Depending on your previous experience, it will take some time to familiarise yourself with these applications. However, getting to know them step-by-step will eventually enable you to create the kind of networks you are interested in.  
# Part 1: Facepager  

A network consists of nodes and edges. The latter represent the relations between individual nodes. Always think about how you want your network to look in the end before collecting any data. Here, for example, nodes are supposed to display the names of writers, places, and literary movements all coloured distinctively. Let's start by extracting the data we are interested in from Wikidata and exporting it using Facepager:

1. **Create a database:** Click *New Database* in the [Menu Bar](https://github.com/strohne/Facepager/wiki/Layout#menu-bar) of Facepager to create a blank database and save it into the directory of your choice.
2. **Setup the Generic module:** From the *Presets* tab, again to be found in the Menu Bar, choose and apply the Wikidata preset "Writers Network". This will fill out the [Generic module](https://github.com/strohne/Facepager/wiki/Query-Setup.-Generic) in the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) automatically. The presents contains the URL of the [Wikidata Query Service](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service), dictates the output format, and, most notably, includes a SPARQL query. The query determines what information Facepager will fetch from Wikidata. Although it might look daunting at first, understanding its syntax (SPARQL) is necessary if you plan on customising the preset. Fortunately, Wikidata provides a great [introduction to SPARQL](https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial) and its query service. Further, Wikidata's own [query builder](https://query.wikidata.org/querybuilder/?uselang=en) serves as a beginner-friendly starting point should you want to build your own query from scratch. Also, following [Wikidata's access best practices](https://www.wikidata.org/wiki/Wikidata:Data_access#Access_best_practices), please, make sure to keep including the preset headers. 

[[images/wikidata/query_setup.png]]

3. **Add nodes:** Now you are ready to add one or more literary movements as a node. You can do so by selecting *Add Nodes* in the Menu Bar. You can find the identifier of a literary movement by [searching](https://www.wikidata.org/wiki/Special:Search "Special:Search") for it on Wikidata. Simply copy the Q-number of the result into the open dialogue box in Facepager.

[[images/wikidata/q_number.png]]
[[images/wikidata/add_nodes.png]]

4. **Fetch data:** Fetch the data by selecting one or more seed nodes and hitting *Fetch Data* afterwards. You can inspect the data by expanding your node or clicking *Expand nodes* in the Menu Bar. For more detail, select a child node and review the raw data displayed in the [Data View](https://github.com/strohne/Facepager/wiki/Layout#data-view) to the right.  
5. **Export data:** Expand the nodes and select all the nodes you want to export. Hit [*Export Data*](https://github.com/strohne/Facepager/wiki/Export-Data) to get a CSV file. Notice the options provided by the export dialog. You can open CSV files with Excel or any statistics software you like.   
  
# Part 2: R script  

As a next step, you will need to prepare the data in RStudio. The R script below allows you to create a nodes list and an edges list both needed for the network analysis later on.
  
1. Begin by creating a new RStudio project.  
2. Move the CSV file (writers_network.csv) into the project directory.   
3. Create a new R script, paste the following code, then run the script to produce two new CSV files containing nodes and edges. Make sure to set the working directory to the source file location via the *Session* tab in the menu bar.
  
``` r
# Load packages and data
library(tidyverse)

data <- read_csv2("writers_network.csv")

# Prepare data
# - filter out irrelevant rows  (filter)
# - select relevant columns (select)
data <- data %>%
  filter(object_type == "data") %>%
  select(id,
         parent_id,
         object_id,
         writer=writerLabel.value,
         place=placeLabel.value,
         movement=movement.value
         )

# edges
# - select relevant columns (select)
# - keep only one mention per data point (distinct)
edges_writerPlace <- data %>% 
  select(source=writer,target=place) %>% 
  distinct(source,target)
edges_writerMovement <- data %>% 
  select(source=writer,target=movement) %>% 
  distinct(source,target)
data_edges <- bind_rows(edges_writerPlace,edges_writerMovement)

# nodes
# - select relevant columns (select)
# - keep only one mention per data point (distinct)
# - add column to determine type (for use in Gephi)
nodes_writers <- data %>%
  select(id=writer) %>%
  distinct() %>% 
  mutate(type="writer")
nodes_places <- data %>%
  select(id=place) %>%
  distinct() %>% 
  mutate(type="place")
nodes_movements <- data %>%
  select(id=movement) %>%
  distinct() %>% 
  mutate(type="movement")
data_nodes <- bind_rows(nodes_writers,nodes_places,nodes_movements)


# Save nodes and edges for Gephi
write_csv2(data_edges,"writers_edges.csv",na = "")
write_csv2(data_nodes,"writers_nodes.csv",na = "")
```    
  
# Part 3: Gephi

If you made it this far, you should now be ready to start visualising the data in Gephi and perform a rudimentary network analysis. Gephi is of course not your only option. R and RStudio, for example, let you build network graphs as well.

1. **Import data:** Find the *Import spreadsheet* button in the *Data Laboratory* tab to first load the nodes list and then the edges list. When navigating  the dialogue box, make sure that you import the nodes list as a *Nodes table* and the edges list as an *Edges table*. Also select *Appending to existing workspace* at the end of the import.   
2. **Organise network:** Head back to the *Overview* tab to see your nodes distributed randomly. Choose the layout algorithm *Force Atlas 2* to start off your network visualisation. Don't forget to *Run* the selected simulation. In this layout, connected nodes are positioned closer to each other. Take some time to play around with the settings. You can pull nodes apart by using a higher scaling or avoid overlapping nodes by checking *Prevent Overlap*. Further exploration of the network might require you to calculate network measures in the *Statistics* section to the right or alter the colour or size of nodes in the *Appearance* section. Some parameters are easily adjusted in the *Preview* tab right before exporting your network.
3. **Export network graph:** Select the *Preview* tab to export your network graph either as SVG, PDF, or PNG. Here, you will also find some additional options to finalise the appearance of your graph.

[[images/wikidata/gephi_layout.png]]

To get a more profound idea of the available features in Gephi, start to look for [tutorials on YouTube](https://www.youtube.com/playlist?list=PLk_jmmkw5S2BqnYBqF2VNPcszY93-ze49) about network visualisation and analysis.

**What's next?**  
- Learn about the [basic concepts](https://github.com/strohne/Facepager/wiki/Basic-Concepts) of Facepager.  
- Look at similar tutorial showing how to prepare a [network analysis of related YouTube videos](https://github.com/strohne/Facepager/wiki/Getting-Started-with-YouTube-Networks).