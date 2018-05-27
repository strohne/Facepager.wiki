This article explain the [general settings](https://github.com/strohne/Facepager/wiki/Query-Setup.-General-Settings,-Placeholders-and-Keys#general-settings) of the [query setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) and how to use [placeholders](https://github.com/strohne/Facepager/wiki/Query-Setup.-General-Settings,-Placeholders-and-Keys#placeholders) and [keys](https://github.com/strohne/Facepager/wiki/Query-Setup.-General-Settings,-Placeholders-and-Keys#keys) in the parameters.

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

Imagine you just added a new node "BobMarley" and you want to fetch the last 10 posts before the current date from the corresponding Facebook page. There are different equivalent ways to achieve this. One option would be to just type the URL with all needed parameters into the Resource field:

![placeholder_1](https://github.com/strohne/Facepager/blob/master/docs/images/placeholder_1.png)

_**Please remind**: These screenshots are taken on 25th of May in 2018. If you try this out youself, adapt the date.  The parameters "since" and "until" do not always work reliable. They’re used here to demonstrate the meaning of placeholders. Furthermore, the APIs are changing constantly, so this approach may be outdated by the time you read this text._

While this works, it will always give you posts from the BobMarley page, even if you add other nodes to the Nodes View. The very same URL would be assembled with the following options, because the placeholder `<Object ID>` is replaced with the Object ID of the node under consideration:

![placeholder_2](https://github.com/strohne/Facepager/blob/master/docs/images/placeholder_2.png)

**`<Object ID>` is replaced by BobMarley**

In contrast to this way, the suggestions in the dropdown list of the resource field do contain completely different placeholders like `<page>` or `<user>`. So if you select `<page>/feed` as resource, you have to choose a value, which replaces the placeholder `<page>`. Usually this will be `<Object ID>`:

![placeholder_3](https://github.com/strohne/Facepager/blob/master/docs/images/placeholder_3.png)

**`<Object ID>` is replaced by BobMarley. `<page>` is replaced by `<Object ID>`. So `<page>` is replaced by BobMarley.**

The URL path generated to fetch the data for the three example settings is always "BobMarley/feed?until=2018-05-25&limit=10".

### Keys

Another useful concept of Facepager is addressing node data by keys. You can use this concept in placeholders or to define the columns of the Nodes View. The data underlying the Data View is formatted as JSON, which follows a quite simple logic of key-value pairs. Furthermore, data may be arranged as a nested hierarchy. Nested key-value pairs are addressed by chaining the keys separated by a dot, e.g. “user.name”. To quickly get a specific key you can select it in the Data View and click “Add Column”. This will add the corresponding key to the Custom Table Columns field right below the Data View.
For addressing multiple values, you may use the asterisk*-operator. Replace a key with the asterisk to address all keys on the same level. All values will be concatenated by semicolons. For example “comments.data.0.message” will only address the first comment, while “comments.data.*.message” will give you the messages of all comments, separated by semicolons:

How the fetched result will show up:
![keys_1](https://github.com/strohne/Facepager/blob/master/docs/images/keys_1.png)

Use the keys function for a more sorted view:

![keys_2](https://github.com/strohne/Facepager/blob/master/docs/images/keys_2.png)
Remember, that only columns defined in the Column Setup are exported by Facepager. So keys relate to columns in the resulting Excel sheet, while values are the row-values in a single column.


