**Please note: parts of the text refer to the former Files module. The Files module was replaced by the Generic module with more options. Nevertheless, it works the same way and the explanation still should be valid.**

With the Generic module you can download files and store them on your hard drive. This could be webpages, pictures from Facebook or any other web resource. For example, look at the data fetched for the Facebook page of Bob Marley. The data was fetched with the Facebook-module:

[[/images/facepager_coversource.png|Files cover.source]]<br>_**Please remind**: These screenshots were taken on 25th of June in 2018. If you try this out yourself, remind that APIs are changing constantly, so this approach may be outdated by the time you read this text._

You will find the URL to the cover photo in the key `cover.source` in the Data View. One option would be to copy the URL and paste it into the Base path-field of the Generic module. After specifying a folder and clicking `Fetch Data` you will find the picture on your hard drive in the selected folder. Additionally a child node is created containing information about the file location.

[[/images/query_files_url.png|Query Setup Files URL]]

Another option would be to use a placeholder in the Resource. In this example the placeholder would be `<cover.source>`. Please read the section about [placeholders and keys](https://github.com/strohne/Facepager/wiki/URLs,-Placeholders,-Nodes-and-Keys) for more information.

[[/images/query_files_placeholders.png|Query Setup Files Placeholders]]

The URL of your request (the file to download) is assembled by concatenating the Base path, Resource and Parameters. It is up to you which part of the URL you put into the base path or the resource. You even can put the full URL into the base path and omit resource and parameter setting.

With the Generic module you have the following options:

|Query settings|Explanation|
|---|---|
|Base path|The web address of the file you want to download. You can use placeholders to use node data in the URL, see the help section about placeholders and keys.|
|Resource|The Resource value simply is added to the Base path. You can use placeholders to refer to node data, see the help section about [placeholders and keys](https://github.com/strohne/Facepager/wiki/The-Basic-Concept#placeholders).|
|Parameters|Every URL consists of different parts. One of these parts is called the query string, which consists of name-value pairs concatenated with ampersands. The query string starts with a question mark. For example, the query string of the URL  `https://gdata.youtube.com/feeds/api/videos?q=Facepager&alt=json&v=2` is `?q=Facepager&alt=json& v=2`. By using parameters you define the name-value pairs in the query string. <br><br> You don’t need to use the parameter fields, the full URL may be entered into the URL path field as well. The parameter field is just a convenient way to assemble query strings and to define placeholders. <br><br>You may specify key-value pairs in the query string of the URL or define placeholders.|
|Headers|In addition to an URL you can sent so called headers to a server. Headers are used  to set the preferred language settings, to send cookies and for a lot of other things. See https://en.wikipedia.org/wiki/List_of_HTTP_header_fields for a general explanation. You may need to use headers to authorize. For example, if you want to fetch data from Google APIs you need to send your access token with a header field like explained in the presets.|
|Folder|The folder on your hard drive where the file should be stored.|
|Custom filename|Normally, the filename would be derived from the URL path. Alternatively, you can specify the filename here. Using placeholders like  `<Object ID>` is possible. Files never get overwritten, because the current date and time is always appended by Facepager. If that is not enough, a running number is added to the file name.|
|Custom file extension|Normally, Facepager tries to guess the file extension by the content type of the file. In this case this field must be filled with `<None>`. If you know better, specify the file extension, including the leading dot, e.g. `.jpg`.|

**Searching for more answers and explanations? Read our [FAQ](https://github.com/strohne/Facepager/wiki/FAQ).**