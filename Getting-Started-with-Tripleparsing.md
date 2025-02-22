*Reading time: 3 minutes*

In this Getting Started you will learn how to utilise the new RDF triple parsing feature in Facepager. As a showcase we will collect turtle triples from the [Getty Thesaurus of Geographic Names Online (TGN)](https://www.getty.edu/research/tools/vocabularies/tgn/).

The TGN is a structured vocabulary as well as a knowledge base created and maintained by the [Getty Research Institute](https://www.getty.edu/research/). It provides information on geographic places, including current and historical names, locations, and place types with a focus on art, architecture, and material culture. It targets researchers and educational as well as historically interested projects alike while aiming to standardise geographic data, support cultural heritage projects, and improve search capabilities. See their [guide on how to use the TGN](https://www.getty.edu/research/tools/vocabularies/tgn/help.html) to understand the database's capabilities.

Disclaimer: This Getting Started will focus on illustrating Facepager's triple parsing feature from a technical perspective which is why the usual application example remains deliberately superficial in the following. 

The triple parsing feature was introduced in [Facepager version 4.6.0](https://github.com/strohne/Facepager/releases). Please, make sure to install the latest release of Facepager to be able to follow along.
# How to fetch triple stores of geographical names 

In this brief example, we will fetch all information the TGN holds about the city of Milan. Naturally, you can (and must) look for this information using the TGN's web interface. As usual, however, Facepager's central placeholder-feature allows you to conveniently fetch data for several places at once and export them as you deem fit. Let's start:

1. **Create a database:** Click *New Database* in the [Menu Bar](https://github.com/strohne/Facepager/wiki/Layout#menu-bar) of Facepager to create a blank database. Save it in a directory of your choice.
2. **Setup the Generic module:** From the *Presets* tab in the Menu Bar select and *Apply* the *Tripleparsing* preset "TGN: Fetch triples of geographical names". The [Generic module](https://github.com/strohne/Facepager/wiki/Query-Setup.-Generic) in the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) will refresh automatically. Notice that the base path is now set to call the TGN's vocabulary and a seed node placeholder has been installed. At this point no further parameters are required. Importantly, however, depending on what triple format you want to fetch, ensure to select the respective format in the *Response* drop-down menu. As we are fetching turtle triples (note the *Ressource path* ends in ".ttl"), the *ttl*-format is preselected.

[[images/getty/query_setup.png]]

3. **Add nodes:** Before fetching data, you will need to provide one or more seed nodes which will fill in said placeholder upon fetching. To do so, select *Add Nodes* in the Menu Bar. In the open dialogue box enter a the ID of any entry of interest to you from the TGN (e.g., "7005903" for Milan). Include as many nodes as you like.

[[images/getty/add_nodes.png]]

4. **Fetch data:** Select one or more seed nodes, then hit *Fetch Data* at the bottom of the Query Setup. Facepager will now fetch data based on your setup. Once finished, you can inspect all subjects, predicates, and objects by expanding your seed node or clicking *Expand nodes* in the Menu Bar. Please, be aware that a large number of new nodes may be generated due to the general nature of the preset.
5. **Export data:** Expand all nodes and select the ones you want to export. Hit [*Export Data*](https://github.com/strohne/Facepager/wiki/Export-Data) to get a CSV-file. Notice the options provided by the export dialogue. You can open CSV files with Excel or any statistics software you like.   

# What's next?

- If German does not scare you off, Jünger and Gärtner's (2023) open access introduction to [Computational Methods for the Social Sciences and Humanities](https://doi.org/10.1007/978-3-658-37747-2) is a great resource to get a first understanding of the Resource Description Framework (RDF) and its underlying triple structure. 
- Or check out a rather application orientated tutorial where you will learn [how to conduct bibliometrics using Facepager on the basis of OpenAlex](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Bibliometrics). 
- Find more inspiration on our [Getting Started landing page](https://github.com/strohne/Facepager/wiki/Getting-Started) and browse through all the content we provide.