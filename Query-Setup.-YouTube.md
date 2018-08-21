In the [Getting Started section](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Youtube) you find a quick introduction. For detailed information on specific options have a look at the reference of the API provided by YouTube: https://developers.google.com/youtube/v3/docs/ The documentation may be confusing at the first time. Look out for methods called `list`. You will want to work with these methods most of the time.

## Object types
The starting points for working with the YouTube API usually are users, channels, playlists or videos:
- The difference between a **user** and a **channel** can be confusing at first sight. In the browser they look the same, but with different URLs. For example the URL for the user Oscars is "https://www.youtube.com/user/Oscars". The channel of Oscars has the URL "https://www.youtube.com/channel/UCb-vZWBeWA5Q2818JmmJiqQ".<br><br> Channels belong to users but you can't query user data directly. If you want to fetch basic information about a user you have to use the resource `channels` and specify the parameter `forUsername`.<br><br>
[[/images/query_youtube.png|Query Setup Youtube]]<br>_Please remind: This screenshot was taken on 25th of June in 2018. If you try this out yourself, remind that APIs are changing constantly, so this approach may be outdated by the time you read this text._
- Every channel contains **playlists** like “Foreign Language Oscar Winners” (https://www.youtube.com/playlist?list=PLJ8RjvesnvDMgHc17AJU0Pgw3vnLKQnpM). Every user at least has a default playlist containing the videos listed on the channel page.
- **Videos** can be contained within playlists. Every video has an ID. Mostly this is the last part of a URL, for example the ID "https://www.youtube.com/watch?v=nvExda62GxI" is "nvExda62GxI".<br>If you search for a video via a playlist this ID is to be found in the middle of URL: https://www.youtube.com/watch?v=nvExda62GxI&list=PLJ8RjvesnvDMgHc17AJU0Pgw3vnLKQnpM. It is the same ID identified by the v-parameter, but the v-parameter is in different positions of the URL.

## Query settings

|Query settings|Explanation|
|---|---|
|Base path|The Base path should match the current version of the API. So check the documentation regularly. In case the API is updated, change the path, e. g. from `https://www.googleapis.com/youtube/v2.9` to `https://www.googleapis.com/youtube/v3`.|
|Resource|The most basic resource is "search" to get a list of results for a specific search term. |
|Parameters|Some parameters are mandatory, depending on the selected resource. For example, you have to provide the parameter `q` when searching videos. Simply add search terms as nodes and set the parameter to `<Object ID>`. <br><br> One of the most common parameters is the `part` parameter. With this parameter you say which data fields you want to get back. See the documentation of the specific resource, e.g. regarding channels see https://developers.google.com/youtube/v3/docs/channels/list#parameters.|
|Access Token|Crawling data from YouTube requires a login with your user credentials. Before starting your data collection, you have to complete the login via the corresponding button. A login page directly served by Google will open and once the login is successful, Facepager gets an Access Token. With this Access Token Facepager acts on behalf of the logged in user. <br><br> _Note: The Access Token is stored locally on your computer. No personal data is submitted to the developers or any other authority._|
|Scope|For some endpoints Facepager needs to get permission to manage your account. For example, if you want to get comments you should add "https://www.googleapis.com/auth/youtube.force-ssl" and login to Google again.|

Be aware that the amount of requests is limited. The more data you request the faster you run into the rate limit, see https://developers.google.com/youtube/v3/getting-started#quota

**Searching for more answers and explanations? Just read our [FAQ](https://github.com/strohne/Facepager/wiki/FAQ).**