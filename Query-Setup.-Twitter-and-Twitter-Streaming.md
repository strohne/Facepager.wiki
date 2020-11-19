The [Getting Started section](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Twitter) gives you a quick introduction. For detailed information on specific options of the Twitter API have a look at the [documentation](https://developer.twitter.com/en/docs) provided by Twitter. Some information from the documentation also shows up in tooltips when hovering with the mouse cursor over options in the query settings or even over keys in the Data View.

In addition to the normal search API there is a “Twitter Streaming” tab, which allows you to fetch data from Twitter in real-time. See the documentation provided by Twitter for further information: https://developer.twitter.com/en/docs/tweets/filter-realtime/api-reference/post-statuses-filter

## Object types
Starting nodes for fetching data from Twitter usually are search terms, user ids or user names. For example, if you want to get the most recent tweets of someone, you would add his or her username as a node. Once you fetched some tweets, take a look at the detail data. Every tweet has a unique numerical id, which subsequently may serve as starting point or otherwise be used in the parameters.

[[/images/query_twitter.png|Query Twitter]]<br>_**Please remind**: This screenshot was taken on 25th of June in 2018. If you try this out yourself, remind that APIs are changing constantly, so this approach may be outdated by the time you read this text._

## Query Settings

|Query settings|Explanation|
|---|---|
|Base path|The base path should always be filled with the URL of the most current version of the API. Compared to other APIs the basebath of the Twitter API is very stable, it didn't change for years. But since nothing lasts forever, regularly check the documentation and look out for new versions. In case of an update of the base path, change it in the Query Setup, e. g. from `https://api.twitter.com/1.0/` to `https://api.twitter.com/1.1/`. |
|Resource|The most basic resources are `statuses/user_timeline` to get the tweets of a specific user and `search/tweets` for searching tweets by terms, hashtags or mentioned users. Tooltips with detailed explanations are showing up when you hover an item in the drop down list.|
|Parameters|When selecting a resource, the drop down lists are filled automatically with possible parameters. Look out for tooltips. Some parameters are mandatory, depending on the selected resource. For example, you have to provide the parameter `q` when searching tweets. Simply add search terms or hashtags as nodes and set the parameter to `<Object ID>`. For getting tweets from a specific user, you either have to specify the `user_id` or the `screen_name`. Look below for some useful parameters.|
|Maximum pages|You can’t get all tweets of all times in a single request. But you may get bunches of tweets one after another, which is called pagination. Increase the maximum pages to get more results. Twitter provides different kinds of pagination and Facepager tries to automatically detect the best way. See the [documentation](https://developer.twitter.com/en/docs/tweets/timelines/overview) of Twitter for further information.
|Access Token|Crawling data from Twitter requires a login with your user credentials. Before starting your data collection process, you have to complete the login via the corresponding button. A login page directly served by Twitter will open and once the login is successful, Facepager gets an Access Token. With this Access Token Facepager acts on behalf of the logged in user. <br><br> _Note: The Access Token is stored locally on your computer. No personal data is submitted to the developers or any other authority._|

## Access restrictions
Access to historical data is very limited in the free search API. At the time of this writing you only get data for the last seven days. A workaround ist to request tweets of specific users instead of searching, see https://developer.twitter.com/en/docs/tweets/timelines/api-reference/get-statuses-user_timeline.html. To limit the request to a certain time period use the parameter `max_id` or `since_id`:

- **max_id:** Twitter normally gives you the most recent tweets. To access older tweets you need to know, that IDs for tweets are counted up in the order of the time posted. With the max_id parameter you can then restrict the results to contain only tweets posted before a given ID (plus the tweet with the given ID).
- **since_id:** In analogy to max_id you may restrict the result by specifying a since_id. Notice that there are limits to the number of tweets accessible by the API. You can’t always go back in time as far as you want.

Alternatively, you can try out the Premium APIs, see https://developer.twitter.com/en/docs/tweets/search/overview. You then have to register an own App on Twitter and enter the Consumer Key and Consumer secret into the corresponding fields of Facepager.

## Terms of services
Please read the following terms of services from Twitter to get more information about

* the developer agreement and policies: https://developer.twitter.com/en/developer-terms/agreement-and-policy
* and the Twitter terms of service (here you have to look for your specific region): https://twitter.com/en/tos

**Searching for more answers and explanations? Just read our [FAQ](https://github.com/strohne/Facepager/wiki/FAQ).**