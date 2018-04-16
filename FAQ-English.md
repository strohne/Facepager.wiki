Don't be afraid to have questions. Everyone has them. Here you find the frequently asked questions. 
For the German version: [click here](https://github.com/strohne/Facepager/wiki/FAQ-German) and in case you still have more:
Check out our [Facebook User Group](https://www.facebook.com/groups/facepagerusers). 


1. [General](https://github.com/strohne/Facepager/wiki/FAQ-English#general)
2. [Facebook](https://github.com/strohne/Facepager/wiki/FAQ-English#facebook)
3. [Twitter](https://github.com/strohne/Facepager/wiki/FAQ-English#twitter)

## General

**Q: What kind of operating systems does Facepager support?**

A: You can use Facepager with Mac and Windows devices out of the box.
Linux-Users please have a look at the instructions for running from code: https://github.com/strohne/Facepager/tree/master/src

**Q: Is it necessary to be registered at Facebook or other platforms to use Facepager?**

A: Yes, it is necessary. You log in to Facebook or other platforms via Facepager. Facepager itself doesn’t get any information about you.
When you log in via Facepager, you will get an access token. This token gives you access to the API of the provider.
This procedure is called Open Authorization. This works until you delete the access token from the input field in Facepager.
If you set a tick at `Clear settings when closing` the token will automatically be deleted when you close Facepager.

**Q: What is an access token?**

A: When you log in to Facebook or the other platforms via Facepager , you will get an access token.
It is a newly generated password that you will get from the provider of the specific API.
In the query setup, this token will be encoded, whereas it will be visible in the status view.
If you ask for help, you should black it in screenshots or in the messages from the status view to prevent data misuse.
If you work on public devices, you should delete your access token before closing Facepager or just set a tick at `clear settings when closing`, because this token is available until you will delete it yourself.

**Q: For what are the fields `Client Id` and `Scope`?**

A: There are to different ways to get an access to Facebook, Twitter and YouTube via Facepager in the OAuth-process. 
Firstly, you can log in yourself with Facepager on this different websites and you will get an access token. 
Secondly, it is also possible to create an own application, to register it at the different websites and handing it for a review in.
This is necessary, because the provider has to know, that this application has the permission to fetching data. 
(At begin of Facepager, the programm went through the same procedure.)
If your application get the access permission, you will also get a `Client Id` and can use it in the query setup.
In this case, Facepager will be an intermediary program between your own application and the API.
Depending on the API, the `Client Id` is termed differently:

Facebook: `Client Id`

YouTube: `Client Id` and `Client Secret`

Twitter: `Consumer Key` and `Consumer Secret`

This second way of the OAuth-process is necessary, if you need special authorizations to fetch the requested data.
The same works for the `Scope` field. Use this field to determine which additional permissions Facepager should get.

**Q: Is it possible to automate the extraction of data temporal?**

A: Right next to the `fetch` button, you will find the timer function.

**Q: I want to download information about other people. Why do I get different amounts of data for different people?**

A: You only can download data about users on Facebook, Twitter or YouTube which the platform and the users give you access to.
Facepager will not overcome privacy settings of users.

**Q: How high are the rate limits at Facebook, Twitter and YouTube?**

A: There are rate limits to control the traffic from of a provider and to prevent an overloading of the data web.
These are different between the APIs. Please look in the documentations of the providers:

Facebook: https://developers.facebook.com/docs/graph-api/advanced/rate-limiting

Twitter: https://developer.twitter.com/en/docs/basics/rate-limiting and https://developer.twitter.com/en/docs/basics/rate-limits

YouTube: https://developers.google.com/youtube/v3/getting-started

**Q: Is it possible to run a paginated query?**

A: Yes, it is. For this you use the combination of the `limit` parameter and the number of `maximum pages`.
However, it depends on the specific API, how high you can set the `limit` parameter.
For example, if you extract posts from a  Facebook page, you will have a limit of 100.
Please regularly look at the documentation of the API. There you find information about which queries are allowed and possible.

**Q: Is it possible to accelerate the download progress in case of a big amount of data?**

A: Yes, it is. Increase the number of `parallel threads` and the `requests per minute` in the query setup.
Please note, that most platform providers limit the amount of queries in a specific time window. 

**Q: Which export-settings should I use?**

A: If you export your database, you have already different possibilities to create the csv-file as you want.
E. g., you can choose with which symbol you want separate your columns or if you want export selected nodes or all of them.
There is always a tick at the `Use a BOM` field in the basic settings.
BOM means “Byte Order Mark” and is an identity mark for the used character encoding in UTF-format.
In this specific format, data lengths are visualized with two bytes. There are different ways in which order they will be shown.
To mark such of one cases a BOM will be used. Not in every csv-file will be a BOM.

You can also select to export your database in `wide-format`.
If you choose this, the single nodes level will be shown next to each other instead among each other.
There is also a different way to work with your database without exporting: just open your SQLite-database with another program like SQLite-Browser or R and work there with all the data.

**Q: Settings, parameters or presets I usually use do not work anymore. Why?**

A: One explanation could be that the API of the used platform changed.
Regularly look at the documentation of the specific API.
Another explanation could be that you use an outdated version of Facepager.
Look out for the newest program version: https://github.com/strohne/Facepager/releases

**Q: I receive error reports. How I can find out, what they mean?**

A: Most errors are common HTTP status codes and not specific Facepager errors.
You can see them in the status view and in the data view as well. The data view explains more detailed, what went wrong.
Just click on the relevant node and you will get more information than just the error code.
If the explanation is not completely readable, just copy this line to a common text program.
Next to the general codes (look here: https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) the documentations of the providers will also help you to understand the error reports:

Facebook: https://developers.facebook.com/docs/

Twitter: https://developer.twitter.com/en/docs

YouTube: https://developers.google.com/youtube/v3/

**Q: Why does it take so long to delete all the nodes?**

A: Well, the focus is on getting data, not on deleting it. ;)
In case of doubt: Delete the whole database in your windows explorer or edit the created SQLite-database with a different program (e.g. SQLiteBrowser).

**Q: Are there also other tools about Facepager than this FAQ?**

A: Yes, of course. Just click through all the articles of this [wiki] (https://github.com/strohne/Facepager/wiki/Facepager) to learn more about the program.
In the [Facebook User Group] (https://www.facebook.com/groups/facepagerusers/) you find also a [compilation] (https://www.facebook.com/notes/facepager/resources-for-working-with-facepager/1795323323834780/) of different manuals that have been written in the past years.
Furthermore, this group is the first contact point for every question.
If you find a bug in Facepager itself, please report it in the [GitHub Issuses] (https://github.com/strohne/Facepager/issues).
Most important are the documentations of the APIs.
Take a look here, to know which data queries are possible and which not.
APIs are changing regularly, that’s why you take a look in these documentations in case something doesn’t work anymore:

Facebook: https://developers.facebook.com/docs/

Twitter: https://developer.twitter.com/en/docs

YouTube: https://developers.google.com/youtube/v3/



## Facebook

**Q: Is it possible do extract data about group members from private groups?**

A: No, it is not. As of late, it is not possible to get data of group members, whether the group is private or open.
Look here: https://developers.facebook.com/docs/graph-api/reference/v2.12/group/members

**Q: Can I get the mail address from other Facebook users with Facepager?**

A: No, the API does not allowed this.

**Q: Is it possible to extract data from Facebook by using key words?**

A: Unfortunately not, because the API does not allowed this.
However, you can fetch the data you want, like posts, export your results and filter the created csv-file by key words.
Look also here: https://developers.facebook.com/docs/graph-api/reference

**Q: Is it possible to fetch all the posts and comments of one Facebook page or group?**

A: It depends how much there is. The API does not allow the extraction of very old posts or comments.
And it will take a lot of time to fetch huge amounts of data because of rate limits by Facebook.
Facepager itself doesn't allow you to set the “maximum pages” parameter to infinity. This normally isn't necessary or useful.

**Q: Can I also fetch the reactions to a Facebook post or comment?**

A: Yes. Look here: https://developers.facebook.com/.../v2.11/object/reactions.
Please note, that you have to adapt the resource field in `<Object Id>/reactions`.
If you want a overview about all reactions, you have to add a `summary` parameter which you set to `total count`.

**Q: Can I get the date of the likes or reactions?**

A: Unfortunately not, because the API doesn't allow this.

**Q: When I extract comments the emoticons do not look like as they should look like. Why is that?**

A: Not every website and device is using the same codes for emoticons.
That is why your results can look different compared to the original post or comment.
Look here to understand these differences in the graphic representation: https://stackoverflow.com/questions/41541138/translation-and-mapping-of-emoticons-encoded-as-utf-8-code-in-text and
https://github.com/today-is-a-good-day/emojis 

## Twitter

**Q: Why are there differences when I fetch data from Twitter and Facebook, even if I use the same parameters?**

A: Twitter and Facebook have completely different APIs.
Not everything that is possible with the Facebook API is also possible with the one from Twitter - and vice versa.
Please note the different types of APIs. Some queries are for free, for other you have to pay. Look here: https://developer.twitter.com/en/docs


