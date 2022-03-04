In the Menu Bar you will find a button to open a list of presets. These presets will help you to simplify your Facepager experience. Every preset includes a short description and an overview about its functionality.

See the [Getting Started tutorial](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Presets "Presets") to get a basic understanding about how to use the default presets. In the following sections you will find an introduction to editing and sharing presets.

Presets marked with an asterisk are included by default. They are downloaded from GitHub automatically and stored inside the application directory everytime you start Facepager. Your own presets are stored in your user directory as shown in the Status Bar of the preset window (e.g. `C:\Users\username\Facepager\Presets`). They may be copied, distributed and shared with other users. Click the Status Bar to open the directory.

<!-- [[/images/presets.png|Preset window]] -->

**We encourage you to share your presets with us – do so by mailing the .json-file to [the authors of Facepager](https://github.com/strohne/Facepager/wiki#citation) and provide a short description of your preset!**


## Meaning of the buttons in the preset window
|Buttons|Function|
|---|---|
|Apply|Load the selected preset. This transfers the preset options into the query settings and the column setup.|
|New preset|Creates a new preset and stores the current column setup and query settings. Adjust these settings before creating the new preset.|
|Edit preset|Edit the currently selected preset. You can change the name and description or the settings as well. If you want to edit the settings, adjust the column setup and the query settings before editing the preset. Then click on `Edit preset` and set a tick on `Overwrite parameters with current settings`. Presets marked with an asterisk are default presets and cannot be edited.|
|Delete preset|Deletes the currently selected preset from the list. Presets marked with an asterisk are default presets and cannot be deleted.|
| Reload|Reloads the presets from GitHub and from your custom preset folder.|
| Cancel|Close the preset window.|

## Create a preset
Use presets to store and load your settings for certain API calls. These presets store your custom table column setup, the selected query module and its settings. No data or private access tokens are stored!

[[/images/new_presets.png|New preset]]

## Edit a preset
To edit presets, load an existing one, make changes in the description and/or overwrite the current settings. Alternatively you can go to the presets folder and edit the preset with a text-editor.

[[/images/edit_presets.png|Edit_Presets]]

## Load a preset
You can load presets provided by other users. Open the preset folder by clicking onto the path in the status bar of the preset window. Then copy the preset into this folder. Click `Reload` in the preset window or restart Facepager.

In the following list you find some additional presets. You can save them into you preset folder (download by right mouse click).

- [Twitter: Get old tweets](presets/Twitter-Get_tweets_in_date_range.fp4.json "Preset")
- [Twitter: Get replies](presets/Twitter-Get_conversations_replies.fp4.json "Preset")
- [Instagram: Search](presets/Instagram-1_Search_Instagram.fp4.json "Preset")
- [Instagram: Get profile data](presets/Instagram-2_Get_profile_data.fp4.json "Preset")
- [Instagram: Get posts](presets/Instagram-3_Get_posts.fp4.json "Preset")
- [Instagram: Get Comments](presets/Instagram-4_Get_Comments.fp4.json "Preset")
