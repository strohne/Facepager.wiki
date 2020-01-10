The main work Facepager is doing for you consists of three steps for every node (see the process model below).
Firstly, it assembles URLs from node data and the Query Setup. Secondly, data is requested from the web by using these URLs. You can see the URLs in the Status Log. In the third step, the downloaded data is sliced up and put into the database as new nodes – ready for [export](https://github.com/strohne/Facepager/wiki/Export-Data) or as new starting points for fetching data.

To get an basic understanding of Facepager you should learn about [placeholders](https://github.com/strohne/Facepager/wiki/The-Basic-Concept#placeholders) and [keys](https://github.com/strohne/Facepager/wiki/The-Basic-Concept#keys)! These concepts are crucial for setting up the parameters.

[[/images/process_model.png|Processmodel]]

## Placeholders

One of the main features of Facepager is that it helps you with assembling URLs for an API. Instead of using the full URLs the whole time, placeholders are used. These are very useful, because they allow you to use data of your nodes. Thus, you don’t need to manually formulate URLs for every single node. In the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout), every text in angle brackets (like `<Object ID>`) is handled as a placeholder.
You may use these placeholders in the Base path field (or the Resource field respectively) as well as in the parameter values. There are three types of placeholders:
1.	The placeholder `<Object ID>` is always replaced by the Object ID of the node Facepager is currently fetching data for. The Object ID is given in the first column of the [Nodes View](https://github.com/strohne/Facepager/wiki/Layout).
2.	Placeholders may contain keys addressing specific values in the data of a node. For example, the placeholder `<cover.source>` is replaced by the corresponding value. You can look up the value in the Data View.
3.	Furthermore, placeholders used in the Base path may be defined in the parameters. The name of the placeholder is given on the left side, the value it should be replaced with on the right side. For example, if the Base path is set to `<page>/feed` you should define the placeholder `<page>`, so that it is replaced with the Object ID. See the example below.

**Power user hint:** Angle brackets (`<` and `>`) have a special meaning in Facepager. If you literally need these brackets, escape them with a backslash (`\<`). If you need the backslash as well, escape it with another backslash (`\\<`).

Imagine you just added a new node "BobMarley" and you want to fetch the last 10 posts before the current date from the corresponding Facebook page. There are different equivalent ways to achieve this. One option would be to just type the URL with all needed parameters into the Resource field:

[[/images/placeholder_1.png|Placeholder 1]]

_**Please remind**: These screenshots were taken on 25th of May in 2018. If you try this out yourself, adapt the date.  The parameters `since` and `until` do not always work reliable. They’re used here to demonstrate the meaning of placeholders. Furthermore, the APIs are changing constantly, so this approach may be outdated by the time you read this text._

While this works, it will always give you posts from the BobMarley page, even if you add other nodes to the Nodes View. The very same URL would be assembled with the following options, because the placeholder `<Object ID>` is replaced with the Object ID of the node under consideration:

[[/images/placeholder_2.png|Placeholder 2]]

**`<Object ID>` is replaced by BobMarley**

In contrast to this way, the suggestions in the dropdown list of the resource field do contain completely different placeholders like `<page>` or `<user>`. So if you select `<page>/feed` as resource, you have to choose a value, which replaces the placeholder `<page>`. Usually this will be `<Object ID>`:

[[/images/placeholder_3.png|Placeholder 3]]

**`<Object ID>` is replaced by BobMarley. `<page>` is replaced by `<Object ID>`. So `<page>` is replaced by BobMarley.**

The final URL generated to fetch the data for the three example settings is always "https://graph.facebook.com/v2.12/BobMarley/feed?until=2018-05-25&limit=10".

## Keys

Another useful concept of Facepager is addressing node data by keys. With keys you pull out data from the nodes. You can use this concept in placeholders or to define the columns of the [Nodes View](https://github.com/strohne/Facepager/wiki/Layout#nodes-view). The starting point is the data shown in the [Data View](https://github.com/strohne/Facepager/wiki/Layout#data-view). These data are formatted as JSON, which follows a quite simple logic of key-value pairs. To get the value on the right side you use the key to the left. Data may be arranged as a nested hierarchy. Nested key-value pairs are addressed by chaining the keys separated by a dot, e.g. `comments.data`. 

To quickly get a specific key you can select it in the Data View and click `Add Column`. This will add the corresponding key to the Custom Table Columns ([Column Setup](https://github.com/strohne/Facepager/wiki/Layout#column-setup)) field right below the Data View. You can click `Add All Columns` to add keys for all values at once. Nested data will be output as a JSON string containing all the data. For example, the key `comments.data` gives you all items pasted together:

[[/images/keys_1.png|Keys 1]]

To get a single value you can use a key addressing deeper values. For example, the key `comments.data.0.message` will give you the message content of the first comment only. For addressing multiple values, you may use the asterisk-operator *. Replace a key with the asterisk to address all keys on the same level. All values will be concatenated by semicolons. While `comments.data.0.message` will only address the first comment, `comments.data.*.message` will give you the messages of all comments, separated by semicolons.

[[/images/keys_2.png|Keys 2]]

This works the same way for other fields, e.g. `comments.data.*.created_time`.

Remember, that only columns defined in the Column Setup are exported by Facepager. So keys relate to columns in the resulting Excel sheet, while values are the row-values in a single column.

## Files
A special kind of placeholders is used for working with file contents: `<Object ID|file>`. By using the pipe operator | in conjunction with the file modifier the value of the placeholder is interpreted as a file name. You can use other keys instead of `Object ID`. The placeholder is then replaced by the contents of the file. The filename is relative to the folder specified in the input field below the payload field (only visible in the Generic and Files Modules, set method to POST).

To upload the file you insert the placeholder into the payload field. If you need to upload files with base64-encoding feed the contents to the base64-modifier using another pipe: `<Object ID|file|base64>`.

See the presets coming with Facepager for an example or read the [Getting Started with Google Cloud Platform](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Google-Cloud-Platform).

## Webscraping with CSS and XPath
**The webscraping feature is very experimental. We are working on a better documentation.**

If you set the response format to "text", after downloading HTML files you will find the HTML source code of pages in the text property. You can use CSS selectors and XPath to scrape data using the pipe & modifier syntax inside of keys. Values can be passed to further functions using the pipe `|` operator followed by the modifiers `css:` or `xpath:`.

For example, `text|css:div.article` will first select the text key and second pass the value to an XML parser in order to select all elements matching the CSS selector `div.article` (=all div elements containing "article" in the class attribute).

The same may be achieved using XPath: `text|xpath://div[@class='article']` will first select the text key and second pass the value to an XML parser in order to select all elements matching the given XPath expression (=all div elements with class attribute "article").  

You can even chain functions. For example, `text|css:div.article|xpath://text()` will first select the text key, then select div elements with class "article", and finally extract all text in the elements. 

If the extracted HTML or XML elements contain JSON, you can convert it from text to JSON with the modifier `json:`. Add a key if you are only interested in specific values of the object.

The pipe & modifier syntax can be used inside of keys at different places: 

1. You can extract elements and values when downloading data using the fields `Key to extract` and `Key for Object ID` in the Generic Module. New child nodes are created from the extracted data.
2. In order to show HTML data in the data view and export it as a CSV file you can scrape data in the column setup. 
3. The function `Extract data` right above the Detail View lets you extract data after downloading. This function follows the same logic like in the downloading step. New child nodes are created from the extracted data.
