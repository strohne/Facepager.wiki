### General Settings
The settings on the right side of the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) apply to all the different modules for fetching data.

![General Settings](https://github.com/strohne/Facepager/blob/master/docs/images/General_Settings.png)


|Field|Explanation|
|---|---|
|Node level	|This setting works like a filter. If you select a parent node and increase node level by one, data is fetched for all child nodes. This way you can fetch data for a lot of nodes in deeper levels without selecting them by hand. |
|Object types	|Every node has an [object type](https://github.com/strohne/Facepager/wiki/Layout#nodes-view). For example, manually added nodes are called "seeds" and downloaded nodes are called "data". Here you control the types of nodes considered when fetching data. Node types are separated by comma.|
|Parallel Threads	|If you increase the thread count, data is fetched in parallel. This results in faster speed when dealing with thousands of nodes. Be aware that API providers may ban you if you are going too fast. You should use this option very carefully.|
|Requests per minute	|Some providers limit the amount of data you are allowed to fetch in a certain time. In this case it might be useful to decrease the requests per minute and slow down fetching.|
|Log all request	|This tick is normally set. All your requests will show up in the [Status View](https://github.com/strohne/Facepager/wiki/Layout). If you want a less verbose output uncheck this option.|
|Clear settings when closing	|Set a tick here, if you want to clear all your settings when you close Facepager. Especially do this, when you’re working at a public computer. Otherwise your [access token](https://github.com/strohne/Facepager/wiki/OpenAuthorization-and-Access-Token) will still be available when somebody opens the program again.|



