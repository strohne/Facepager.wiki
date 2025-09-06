This Getting Started provides an introduction for fetching data from GTP3, a language model that can produce human-like text. The [OpenAI API](https://beta.openai.com/overview) provides access to GTP-3 for [text completion](https://beta.openai.com/docs/api-reference/completions), [text classification](https://beta.openai.com/docs/api-reference/classifications), [searching in documents](https://beta.openai.com/docs/api-reference/searches) or [answering questions on the basis of documents](https://beta.openai.com/docs/api-reference/answers). 
In Facepager, the OpenAI API can be used via the [Generic Module](https://github.com/strohne/Facepager/wiki/Query-Setup.-Generic). 

##  Access restrictions & registration 

In order to use OpenAI's API, you need to [register](https://openai.com/api/). 
A secret API key is generated, which can be used in all API requests as an access token. 
*Note*: Open AI uses *tokens* (numeric representation of words) as usage fees. Each model has different [pricing rates](https://openai.com/api/pricing/). As a new user you get free credits, however limited. If you reached the limit of 18$, you have to pay for requests. 

## First steps with Facepager 

1. **Create database:** Click `New Database` in the [Menu Bar](https://github.com/strohne/Facepager/wiki/Layout#menu-bar).

2. **Setup query:** Open the [Generic Module](https://github.com/strohne/Facepager/wiki/Query-Setup.-Generic). Depending on your task, you will need a  different query setup. Facepager provides [Presets](https://github.com/strohne/Facepager/wiki/Presets-and-Pipelines) for text completion and classification, which should be helpful at the beginning. Choose and apply one of those presets by clicking `Presets`  in the Menu Bar. 

3. **Authorize with your access token:** Getting data from OpenAI API requires an access token. You will find your access token in the account settings on the OpenAI page. With Facepager, the access token will be sent as a header. Make sure that `header` is selected at the `Authorization` drop-down menu and that `Authorization` is entered as `Name`. After pasting your secret API key into the `Access token` field, Facepager is ready to fetch data, you don’t have to click any other login buttons.  

4. **Add nodes:** To fetch data, whether you want to complete or classify text, you need to add a seed node. The seed node contains the text that should be completed or classified. Click `Add nodes` in the Menu Bar and add for example "The capital of germany is".
   
   [[/images/gtp3_gettingstarted_addnodes.png|Getting started GTP3]]

5. **Fetch data:** Select the added seed node in the [Nodes View](https://github.com/strohne/Facepager/wiki/Layout#nodes-view) and click `Fetch data`. 

6. **Inspect Data:** Expand the seed node or click `Expand nodes` in the Menu Bar to open all nodes. New childnodes that contain the response were created. The raw data is shown in the [Data View](https://github.com/strohne/Facepager/wiki/Layout#data-view) to the right. 
   
   [[/images/gtp3_gettingstarted_response.png|Getting started GTP3]]

7. **Setup columns:** The columns you see in the Nodes View are defined by the preset you applied. You can change the columns in the Columns Setup. Click `Clear Column Setup` below the Custom Table Columns area. Change the columns according to your needs by adding keys found in the raw data into the Custom Table Columns area. You can use `Add Column` after you clicked on the specific key or just use `Add All Columns` for all keys. Don't forget to click `Apply Column Setup` to add your defined columns in the Nodes View. If the columns don't show up, make sure to scroll right or to resize the columns (click between the headers). 

8. **Export data**: Click `Export Data` to get a CSV file. Notice the options in the export mode field of the export dialog. You can open CSV files with Excel or any statistics software you like.

