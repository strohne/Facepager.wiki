This article explain the [general settings](https://github.com/strohne/Facepager/wiki/Query-Setup.-General-Settings,-Placeholders-and-Keys#general-settings) of the query setup and how to use [placeholders](https://github.com/strohne/Facepager/wiki/Query-Setup.-General-Settings,-Placeholders-and-Keys#placeholders) and [keys](https://github.com/strohne/Facepager/wiki/Query-Setup.-General-Settings,-Placeholders-and-Keys#keys) in the parameters.

### General Settings
The settings on the right side of the Query Setup apply to all the different modules for fetching data.

|Field|Explanation|
|---|---|
|Node level	|This setting works like a filter. If you select a parent node and increase node level by one, data is fetched for all child nodes. When selecting multiple nodes, always check the level.|
|Object types	|Every node has an object type. For example, manually added nodes are called seeds and downloaded nodes are called data. Here you control the types of nodes considered when fetching data. Node types are separated by comma.|
|Parallel Threads	|If you increase the thread count, data is fetched in parallel. This results in faster speed when dealing with thousands of nodes. Be aware that API providers may ban you if you are going too fast. You should use this option very carefully.|
|Requests per minute	|Some providers limit the amount of data you are allowed to fetch in a certain time. In this case it might be useful to decrease the requests per minute and slow down fetching.|
|Log all request	|This tick is normally set. All your requests will show up in the Status View right next to it. If you don’t want this, just delete this tick here.|
|Clear settings when closing	|Set a tick here, if you want do clear all your settings when you close Facepager. Especially do this, when you’re working at a public computer. Please consider, that otherwise your access token will be still available when somebody open the program again.|

### Placeholders

One of the main features of Facepager is that it helps you with assembling URLs for an API. Placeholders are very useful for this, because they allow you to use data of your nodes. Thus, you don’t need to manually formulate URLs for every single node. In the query setup, every text in angle brackets (like `<Object ID>`) is handled as a placeholder.
You may use these placeholders in the URL path field (or the resource field respectively) as well as in the parameter values. There are three types of placeholders:
1.	The placeholder `<Object ID>` is always replaced by the Object ID of the node Facepager is currently fetching data for.
2.	Placeholders may contain keys addressing specific values in the data of a node. For example, the placeholder `<cover.source>` is replaced by the corresponding value. You can look up the value in the Data View.
3.	Furthermore, placeholders used in the URL path may be defined in the parameters. The name of the placeholder is given on the left side, the value it should be replaced with on the right side. For example, if the URL path is set to `<page>/feed` you should define the placeholder `<page>`, so that it is replaced with the Object ID. See the example below.

### Keys

**This site is still in progress.**

We will publish articles little by little. Please come back regularly to see the updates.


