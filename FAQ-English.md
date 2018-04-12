1. [General](https://github.com/strohne/Facepager/wiki/FAQ-English#general)
2. [Facebook](https://github.com/strohne/Facepager/wiki/FAQ-English#facebook)
3. [Twitter](https://github.com/strohne/Facepager/wiki/FAQ-English#twitter)

## General

**Q: What kind of operating systems does Facepager support?**

A: You can use Facepager with Mac and Windows devices. There is also an instruction for Linux-User. Look here: https://github.com/strohne/Facepager/tree/master/src

**Q: Is it necessary to be registered at Facebook or other platforms for the using of Facepager?**

A: Yes, it is necessary. You log in to Facebook or other platforms via Facepager. Facepager itself doesn’t get any information about you. When you log in via Facepager, you will get an access token. This token gives you access to the API of the provider. This procedure is called Open Authorization. This works until you delete it yourself from the input field in Facepager. If you set a tick at “Clear settings when closing” the token will automatically be deleted when you close Facepager.

**Q: What is an access token?**

A: When you log in via Facepager in to Facebook or the other platforms, you will get an access token. It is a new generated password that you will get from the provider of the specific API. In the query setup, this token will be encoded, whereas it will be visible in the status view. If you ask for help, you should black it in screenshots or in the messages from the status view to prevent data misuse. If you work on public devices, you should delete your access token before closing Facepager or just set a tick at “clear settings when closing”, because this token is available until you will delete it yourself.

**Q: Is it possible to automate the extraction of data temporal?**

A: Right next to the fetch-button, you will find the timerfunction.

**Q: I want to download information about other people. Why get I about some people more information than about other?**

A: You just can only download all the information from other people you can see as a user of Facebook, Twitter or YouTube. Facepager does not give you more authorization that will come over the private settings other users.

**Q: Is it possible to run a paginated query?**

A: Yes, it is. You have to change the limit parameter and also the number of the “maximum pages”. However, it dependent on the used API, how high you can set the limit parameter per page. For example, if you extract a Facebook page-feed, you will have a limit of 100. Just look regularly in the documentation of the used API, which queries are allowed and possible.

**Q: Is it possible to accelerate the download progress in case of a big amount of data?**

A: Yes, it is. You have to increase the number of “parallel threads” and the “request per minute” in the query setup. Please note, that the amount of queries, which running at the same time, are limited. 

**Q: Settings, parameters or presets I usually use do not work anymore. Why?**

A: One explanation could be that the API of the used platform changed. Look regularly in the documentation of the specific API. Another explanation could be that you use a version of Facepager, which become obsolete. Look here for the newest program version: https://github.com/strohne/Facepager/releases

**Q: I receive error reports. How I can find out, what they means?**

A: These error reports are common http status codes of the used providers and no specific Facepager errors. You can read them in the status view and in the data view as well. The data view explain more detailed, what went wrong. Just click on the relevant node and you will getting more information than just the error code. If the explanation is not completely readable, just copy this line in a usual text program.
Next to the general codes (look here: https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) the documentations of the providers will also help you to understand the error reports:

Facebook: https://developers.facebook.com/docs/

Twitter: https://developer.twitter.com/en/docs

YouTube: https://developers.google.com/youtube/v3/

**Q: Why takes it so long to delete all the nodes?**

A: Well, the focus is on getting data, not on deleting it. ;) In case of doubt: You should delete the whole database in your windows explorer or edit the created SQLite-database with a different program (e.g. SQLiteBrowser).

## Facebook

**Q: Is it possible do extract data about group members from private groups?**

A: No, it is not. As of late, it is not possible to get data of group members, whether the group is private or open. Look here: https://developers.facebook.com/docs/graph-api/reference/v2.12/group/members

**Q: Can I get the mail address from other Facebook users with Facepager?**

A: No, the API does not allowed this.

**Q: Is it possible to extract data from Facebook of just using key words?**

A: Unfortunately not, because the API does not allowed this. However, you can fetch the data you want, like posts, export your results and filter in the created csv-file by key words. Look also here: https://developers.facebook.com/docs/graph-api/reference

**Q: Is it possible to fetch all the post and comments of one Facebook page or group?**

A: There is no way to set the “maximum pages” –parameter on infinity. This is normally not necessary or useful, because the API does not allowed the extraction of very old posts or comments. On the other hand it will also take a lot of time to fetch all the data. You can change the speed of the fetching, but also not in the infinity because the API has set here also a limit.

**Q: Can I also fetch the reaction of a Facebook post or comment?**

A: Yes. Look here: https://developers.facebook.com/.../v2.11/object/reactions. Please note, that you have to adapt the resource field in „<Object Id>/reactions“. If you want a overview of all reactions, you have to add a “summary” parameter which you set on “total count”.

**Q: Can I get also the date of the likes or reactions?**

A: Unfortunately not, because the API does not allowed this.

**Q: When I extract comments the emoticons does not look like as they should look like. Why is that? **

A: Not every website and device are using the same codes for emoticons, that is why your fetch result can look different than the original post or comment. Look here to understand these differences in the graphic representation: https://stackoverflow.com/questions/41541138/translation-and-mapping-of-emoticons-encoded-as-utf-8-code-in-text and
https://github.com/today-is-a-good-day/emojis 

## Twitter

**Q: Why are there differences when I fetch data from Twitter and Facebook, even if I use the same parameter?**

A: Twitter and Facebook are using different APIs. That is why not everything what is possible with the Facebook API is also possible with the one from Twitter. Please note, that there are also difference in the API of Twitter itself. Some queries are for free, for other you have to pay. Look here: https://developer.twitter.com/en/docs


