1.	**Create a database**: click `New Database` in the [Menu bar](https://github.com/strohne/Facepager/wiki/Layout#menu-bar).
2.	**Login to Facebook**: In the Facebook tab of the [Query Setup](https://github.com/strohne/Facepager/wiki/Layout#query-setup) click on `Login to Facebook` to get a valid access token. Notice: the access token is like a password to Facebook. Since it may be printed in the status log and saved in the application settings don't give anyone untrusted access to your computer or to the status log.
3.	**Add nodes**: Add Facebook IDs by clicking `Add Nodes` in the menu bar. Enter the last part of a Facebook page, e.g. enter "Uni.Greifswald.de" for the page "https://www.facebook.com/Uni.Greifswald.de/". Alternatively, you can enter "me" as reference to yourself.
4.	**Setup query**: Type `https://graph.facebook.com/v2.12/` into the Base path field of the Query Setup. Type `<Object ID>` into the Resource field.	Delete any parameters. Then add just one parameter: the term `fields` goes into the left side, the term `name,category,fan_count,birthday` goes into the right side. See https://developers.facebook.com/docs/graph-api/reference/page/ for other fields if you like.
7.	**Fetch data**: select one or more nodes in the [Nodes View](https://github.com/strohne/Facepager/wiki/Layout#nodes-view) and click "Fetch data". Look at the status log (make sure "Log all requests" was enabled) to see how the URL is assembled from your settings.
8.	**Inspect data**: Expand your node or click `Expand nodes` in the menu bar to open all nodes. Select one of the new child nodes. The raw data is shown in the [Data View](https://github.com/strohne/Facepager/wiki/Layout#data-view) to the right.
9.	**Setup columns**: Change the column setup according to your needs by adding keys found in the raw data into the "Custom Table Columns" area. You can use `Add Column` after you clicked on the specific key or just use `Add All Columns`. Don't forget to click `Apply Column Setup` in the [Column Setup](https://github.com/strohne/Facepager/wiki/Layout#column-setup) to add them in the Nodes View.
10. **Export data**: Click `Export Data` to get a CSV file. You can open this file with Excel oder any statistics software you like.

**What is next?**
- Learn about the [Basic Concept, Placeholders and Keys](https://github.com/strohne/Facepager/wiki/The-Basic-Concept.-Working-with-Placeholders-and-Keys)
- Try out the [default presets](https://github.com/strohne/Facepager/wiki/Presets) by clicking the `Presets`button
- For further information click the `Help` button
