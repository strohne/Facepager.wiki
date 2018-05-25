This article explain the [general settings](https://github.com/strohne/Facepager/wiki/Query-Setup.-General-Settings,-Placeholders-and-Keys#General-settings) of the query setup and how to use [placeholders and keys](https://github.com/strohne/Facepager/wiki/Query-Setup.-General-Settings,-Placeholders-and-Keys#About-Placeholders-and-Keys) in the parameters.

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

### About Placeholders and Keys


**This site is still in progress.**

We will publish articles little by little. Please come back regularly to see the updates.


