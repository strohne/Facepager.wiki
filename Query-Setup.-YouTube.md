For detailed information on specific options have a look at the reference of the API provided by YouTube: https://developers.google.com/youtube/v3/docs/ The documentation may be confusing at the first time. Look out for methods called `list`. You will want to work with these methods most of the time.

The starting points for working with the YouTube API usually are channels, playlists or videos:
-	A channel is e. g. “Oscars” for "https://www.youtube.com/user/Oscars". If you want to query data about a user, you can get it by requesting channel data with the parameter `forUsername`, see the preset `Channel Details` <br><br>
![Query Setup YouTube](https://github.com/strohne/Facepager/blob/master/docs/images/Query_Setup_YouTube.png)<br>_**Please remind**: This screenshot was taken on 25th of June in 2018. If you try this out yourself, remind that APIs are changing constantly, so this approach may be outdated by the time you read this text._
-	Every channel contains playlists like “Foreign Language Oscar Winners” (https://www.youtube.com/playlist?list=PLJ8RjvesnvDMgHc17AJU0Pgw3vnLKQnpM).
-	Videos can be contained within playlists. Every video has an ID. Mostly it’s the last part of URL, for example from: “ "La Strada" Wins Foreign Language Film: 1957 Oscars” with the URL "https://www.youtube.com/watch?v=nvExda62GxI" is the ID **"nvExda62GxI"**.<br>If you search for a video via a playlist this ID is mostly contain in the middle of URL: https://www.youtube.com/watch?v=nvExda62GxI&list=PLJ8RjvesnvDMgHc17AJU0Pgw3vnLKQnpM. It’s the same ID, but positioned in different parts of the URL.

In comparison to e. g. Facebook your new `Object ID` nodes don't have to be just the last part of the page URL. You can also work with search terms. Add them as nodes. Just write the search terms like you would type them on the YouTube website.


|Query settings|Explanation|
|---|---|
|Base path|The base path is always filled with the actual version of the Graph API in the Query Setup. But the Graph API changes from time to time. So check the documentation regularly which version is the latest released. Because in case you use older base paths your fetch-results won’t be complete or the fields you use are not available anymore and your fetch process will be end with an error. In case of a modification of the base path, just change it in the Query Setup, e. g. from `https://www.googleapis.com/youtube/v2.9` to `https://www.googleapis.com/youtube/v3`.|
|Resource|The most basic resource is search to get a list of the search results of a specific search term. |
|Parameters|Some parameters are mandatory, depending on the selected resource. For example, you have to provide the parameter q when searching videos. Simply add search terms as nodes and set the parameter to `<Object ID>`. <br><br> One of the most common parameters is the `part` parameter. With this parameter you say which data fields you want to get back. See the documentation of the specific resource, e.g. regarding channels see https://developers.google.com/youtube/v3/docs/channels/list#parameters.|

Be aware that the amount of requests is limited. The more data you request the faster you run into the rate limit, see https://developers.google.com/youtube/v3/getting-started#quota

Searching for more answers and explanations? Just read our [FAQ](https://github.com/strohne/Facepager/wiki/FAQ-English).