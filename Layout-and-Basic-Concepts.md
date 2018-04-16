<html>
<body>

	<center> ![Layout](https://github.com/strohne/Facepager/blob/master/docs/pictures/Layout.png)</center>

	The main work Facepager is doing for you consists of three steps for every node (see the process model below).
	Firstly, it assembles URLs from node data and the query setup. Secondly, data is requested from the web by using these URLs.
	You can see the URLs in the status log. In the third step, the downloaded data is sliced up and put into the database as new nodes – ready for export or as new starting points for fetching data.

	<center> <img src="processmodel.png" alt="processmodel.png, 37kB" title="processmodel"> </center>

</body>
</html>