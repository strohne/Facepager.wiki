![menubar](https://github.com/strohne/Facepager/blob/master/docs/pictures/layout_menubar.png)
![nodes view](https://github.com/strohne/Facepager/blob/master/docs/pictures/layout_nodes_view.png) ![data view](https://github.com/strohne/Facepager/blob/master/docs/pictures/layout_data_view.png)

![query setup](https://github.com/strohne/Facepager/blob/master/docs/pictures/layout%20_query_setup.png) ![status view](https://github.com/strohne/Facepager/blob/master/docs/pictures/layout_status_view.png)




[![Layout](https://github.com/strohne/Facepager/blob/master/docs/pictures/layout_full.png)](https://github.com/strohne/Facepager/wiki/Layout---Pieces)

The main work Facepager is doing for you consists of three steps for every node (see the process model below).
Firstly, it assembles URLs from node data and the query setup. Secondly, data is requested from the web by using these URLs.
You can see the URLs in the status log. In the third step, the downloaded data is sliced up and put into the database as new nodes – ready for export or as new starting points for fetching data.

![Processmodel](https://github.com/strohne/Facepager/blob/master/docs/processmodel.png)