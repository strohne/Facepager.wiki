1.	**Create a database**: click `New Database` in the [Menu Bar](https://github.com/strohne/Facepager/wiki/Layout#menu-bar).
2.	**Login to Facebook**: In the Facebook tab of the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) click on `Login to Facebook` to get a valid access token. Notice: the [Access Token](https://github.com/strohne/Facepager/wiki/OpenAuthorization-and-Access-Token) is like a password to Facebook. Since it may be printed in the status log and saved in the application settings don't give anyone untrusted access to your computer or to the status log.
3.	**Add nodes**: Add Facebook IDs by clicking `Add Nodes` in the Menu Bar. Enter the last part of a Facebook page, e.g. enter "Uni.Greifswald.de" for the page "https://www.facebook.com/Uni.Greifswald.de" or enter "TheAcademy" for the page "https://www.facebook.com/TheAcademy". 
4.	**Setup query**: Type `https://graph.facebook.com/v3/` into the Base path field of the Query Setup. Type `<Object ID>` into the Resource field.	Delete any Parameters. Then add just one parameter: the term `fields` goes into the left side, the term `name,category,fan_count,birthday` goes into the right side. See https://developers.facebook.com/docs/graph-api/reference/page/ for other fields if you like.

[[/images/query_facebook.png|Query Setup Facebook]]

7.	**Fetch data**: select one or more nodes in the [Nodes View](https://github.com/strohne/Facepager/wiki/Layout#nodes-view) and click `Fetch data`. Look at the Status Log (make sure "Log all requests" was enabled) to see how the URL is assembled from your settings.
8.	**Inspect data**: Expand your node or click `Expand nodes` in the Menu Bar to open all nodes. Select one of the new child nodes. The raw data is shown in the [Data View](https://github.com/strohne/Facepager/wiki/Layout#data-view) to the right.
9.	**Setup columns**: Click `Clear Column Setup` below the "Custom Table Columns" area. Change the Column Setup according to your needs by adding keys found in the raw data into the "Custom Table Columns" area. You can use `Add Column` after you clicked on the specific key or just use `Add All Columns`. Don't forget to click `Apply Column Setup` in the [Column Setup](https://github.com/strohne/Facepager/wiki/Layout#column-setup) to add them in the Nodes View. If the columns don't show up make sure to scroll right or to resize the columns (click between the headers).
10. **Export data**: Click [`Export Data`](https://github.com/strohne/Facepager/wiki/Export-Data) to get a CSV file. Notice the options in the export mode field of the export dialog. You can open CSV files with Excel oder any statistics software you like.

**What is next?**
- Learn about the [Basic Concept, Placeholders and Keys](https://github.com/strohne/Facepager/wiki/The-Basic-Concept.-Working-with-Placeholders-and-Keys).
- Try out the [default presets](https://github.com/strohne/Facepager/wiki/Presets) by clicking the `Presets`button. Here you find examples about how to get comments of a post and posts of a Facebook page.
- For further information just click through this wiki.
