*Reading time: 5 minutes*

In this Getting Started you will learn how to fetch a list of musical artists and their respective sex or gender as provided by Wikidata using Facepager.

[Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) is an open, collaborative knowledge base that serves as a central repository of structured data for [Wikimedia](https://www.wikimedia.org/) projects, such as Wikipedia. It stores factual information about a wide range of topics and entities such as people, places, events etc. in a machine-readable format. Data is organised into items, each with a unique identifier (Q number) as well as reasonable properties (P number), and can be accessed, updated, and queried by anyone. When retrieving data from Wikidata, *always* ensure to comply with their [User-Agent policy](https://foundation.wikimedia.org/wiki/Policy:User-Agent_policy) and be mindful of their [query limits](https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual#Query_limits).

This tutorial makes central use of [SPARQL](https://en.wikipedia.org/wiki/SPARQL), a semantic query language used to access and retrieve data stored in RDF (Resource Description Framework) databases, such as Wikidata. If you want to learn more about SPARQL, check out our grounds-up introduction over at [Getting Started with SPARQL](https://github.com/strohne/Facepager/wiki/Getting-Started-with-SPARQL). Making an effort to learn the basics of its functionality or to dive deeper into its syntax, will not only allow you to literally read any SPARQL triplet query but equip you with the skills necessary to transfer your knowledge to many useful applications. If you plan on working with Wikidata more often in the future, you might want to have a look at [Wikidata's own introduction to SPARQL](https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial) as well.

Before you start, please, make sure to install the latest release of [Facepager](https://github.com/strohne/Facepager/releases). Depending on your previous experience, it will take some time to familiarise yourself with the software. Eventually, getting accustomed to its many features will enable you to fetch all kinds of intriguing data. In that sense, learning about the [basic concepts](https://github.com/strohne/Facepager/wiki/Basic-Concepts) will certainly make it easier to proceed from here on.
# How to fetch a musicians or band member's gender

The step-by-step guide below will briefly take you through the beginner-friendly process of fetching a solo artist's or band member's gender as stored in Wikidata. Naturally, you could search for the same information on Wikidata, however, Facepager allows you retrieve the information of several artists in one go, ready for exporting and further processing. Let's dive right in:

1. **Create a database:** Click *New Database* in the [Menu Bar](https://github.com/strohne/Facepager/wiki/Layout#menu-bar) of Facepager to create a blank database. Save it in a directory of your choice.
2. **Setup the Generic module:** From the *Presets* tab in the Menu Bar select and *Apply* the *Knowledge Graph* preset "Wikidata: gender of solo artist/band members". The [SPARQL module](https://github.com/strohne/Facepager/wiki/Getting-Started-with-SPARQL#finding-your-way-around-facepagers-sparql-module) in the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) will refresh automatically. Notice that the base path is now set to call Wikidata's SPARQL endpoint. Further the following SPARQL query will be installed within the *Query box*.

```SPARQL
SELECT distinct ?entityLabel ?genderLabel WHERE {
# Search for solo artist or band
?entity rdfs:label "<Object ID>"@en.
# Check if ?entity is solo artist or band (musical group)
{
# If solo artist, get sex or gender
?entity wdt:P31 wd:Q5.
?entity wdt:P21 ?gender.
}
UNION
{
# If band (musical group), first get all members then their sex or gender
?entity wdt:P31 wd:Q215380.
?entity wdt:P527 ?member.
?member wdt:P21 ?gender.
?member rdfs:label ?entityLabel.
FILTER(LANG(?entityLabel) = "en")
}
SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
  ```
   
   It includes the standard `<Object ID>` seed node placeholder and features detailed comments (marked by `#`) explaining each of its sections. Head to our [Getting Started with SPARQL](https://github.com/strohne/Facepager/wiki/Getting-Started-with-SPARQL) to fully understand the syntax used. In short, the query first attempts to match any seed node with a Wikidata entity and checks if the entity represents a human. Based on the result, it either directly returns the entity's gender or verifies if the entity is a musical group. In the latter case, it retrieves all associated band members and returns their respective genders.

[[images/wikidata/artists_gender/query_setup.png]]

3. **Add nodes:** Before fetching data, you will need to provide one or more seed nodes which will fill in said placeholder upon fetching. To do so, select *Add Nodes* in the Menu Bar. In the open dialogue box enter a solo artist's or band's English name or 'label' (e.g., "Tyler, the Creator" or "Coldplay"). Include as many nodes as you like.

[[images/wikidata/artists_gender/add_nodes.png]]

4. **Fetch data:** Select one or more seed nodes, then hit *Fetch Data* at the bottom of the Query Setup. Facepager will now fetch data based on your setup. Once finished, you can inspect the data by expanding your seed node or clicking *Expand nodes* in the Menu Bar. For more detail, select a child node and review the raw data displayed in the [Data View](https://github.com/strohne/Facepager/wiki/Layout#data-view) to the right. If you want to fetch other information about a musician or band such as, for example, their birth name, find the respective P number on Wikidata and adjust the *Query* accordingly.
5. **Export data:** Expand all nodes and select the ones you want to export. Hit [*Export Data*](https://github.com/strohne/Facepager/wiki/Export-Data) to get a CSV-file. Notice the options provided by the export dialogue. You can open CSV files with Excel or any statistics software you like.   
# What's next?

- If you want to turn your Facepager and Wikidata journey up a notch. Check our advanced [Getting-Started-with-Wikidata (writers network)](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Wikidata-(writers-network)) 

- to give you some advanced ideas about how to combine OpenAlex and Facepager, we have prepared a total of six presets for you to try and mess around with. All their descriptions contain step-by-step instructions just as detailed as the one at hand. Simply, open the *Presets* tab in Facepager, find the "Bibliometrics" category, and get going.
- Under the "Bibliometrics" category you will also find presets for [Open Library](https://openlibrary.org/) and the [OpenCitations Index](https://opencitations.net/index).
- If you want to dive deeper into the vast realm of computational methods more generally and German does not scare you off, make sure to check out Jünger and Gärtner's (2023) comprehensive introduction to [Computational Methods for the Social Sciences and Humanities](https://doi.org/10.1007/978-3-658-37747-2). It is open-access too!
- Figured OpenAlex and Facepager is not the right combination for you? Do not hesitate to have a look into our diverse [Getting Started series](https://github.com/strohne/Facepager/wiki/Getting-Started). Learn, for example, [how to prepare a basic network analysis](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Wikidata) by using Facepager to retrieve data from Wikidata.