# The 3 Steps to Adding a New Tracker to quiCKIE*

1) Add the appropriate `@match` lines to the script so that quiCKIE will activate on the new site *[Alphabetical]*

2) Add the **trackerDomain** and **settingsLabel** so that it will appear as an entry in the settings panel. *[Alphabetical]*
    * *Search for the `@trackerSettingsPanelEntries` line for examples and placement*

3) Insert another `if` block to handle the torrent page(s) of the new site. [Alphabetical]
    * *Search for the `@trackerIfBlocks` for examples and placement*

# Why a Guide?
While I don't belong to *every* tracker out there, I would like to extend this UserScript to as many of them as possible.

In that effort, I have written the script itself and this guide in such a way as to allow anyone to have a shot at contributing new trackers, even those who know nothing about programming.

If you know how to copy-paste, you're qualified to add a tracker 👍
 
# Example: Adding Redacted
Here is a working example of how one would add **Redacted** to quiCKIE

### 1) Near the top of the script, add all the appropriate `@match` lines for the new site *[Alphabetical]*
The script will only run when you are on a page that matches these URL's.

* Tampermonkey and Greasemonkey do not support as many \* wildcards as Violenmonkey. To maintain cross-compatibility, only use the wildcards at the tail-end of the URL

* Do NOT just blanket the entire website with a catch-all match such as `https://redacted.sh*`. Take the time to find the URLs for which the script should actually run on.

```javascript
// @match 		https://redacted.sh/artist.php?id=*
// @match 		https://redacted.sh/collages.php?id=*
// @match 		https://redacted.sh/torrents.php*
```

### 2) Using the site domain, add the tracker and a label as an entry in the settings panel *[Alphabetical]*

Search for the `@trackerSettingsPanelEntries` line for examples and placement.

```javascript
const settingsPanelEntries = {
    // Each entry below uses the tracker's unique domain (lowercase) as the property, followed by the row label (TitleCase) as the value.
    // Keep the list alphabetical, as these entries will be used to generate a row for each tracker in the settings panel.
    // Example: https://broadcasthe.net/ --> broadcasthe
    // Example: https://www.myanonamouse.net/ --> myanonamouse 

    ...
    'redacted': 'Redacted',
    ...
}
```

### 3) Using the same domain from step #2, insert and fill-in a new `else if` block at the `@trackerIfBlocks` position [Alphabetical]

* Inspect the site's html to determine a unique [*CSS selector*](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll) for retrieving all the download elements on the page. 
  
  In this Redacted example, upon inspecting the site's HTML, I see that all the download elements look like this...
  `<a href="torrents.php?action=download&id=3270358&authkey=abc123&torrent_pass=abc123" class="tooltip button_dl tooltipstered">DL</a>`
  
  The *CSS selector* I then chose to use in in the `.querySelectorAll()` function below can be read as...
>All `a` elements that have an `href` attribute whose value starts with `torrents.php?action=download&id=`

* The `createBunnyButton()` function ***requires*** at-least a torrentURL, but the other 2 arguments are optional and can help in making the bunnyButton look good...
`createBunnyElement(torrentURL, fontSize, buttonText)`

* The `.insertAdjacentText()` function is used to add a separator between the bunnyButton and the site's download button, which is purely for aesthetics.
  Some sites use a `|` separator, some use a blank space `  `, and some use a combination of both! It doesn't have to be perfect, but play around with this to make it look good.

```javascript
} else if ( trackerDomain == 'redacted' ) {
    // ----------------------------------- Redacted -----------------------------------
    // Album | Artist | Browse

    let allDownloadElements = document.querySelectorAll('a[href^="torrents.php?action=download&id="]')

    for (let downloadElement of allDownloadElements) {

        let bunnyButton = createBunnyButton(downloadElement.href)

        downloadElement.insertAdjacentElement('afterend', bunnyButton)
        downloadElement.insertAdjacentText('afterend', '|')

    }

}
```

After adding a new tracker, do a few test downloads on each `@match` url to make sure your settings are saving/loading and the bunnyButtons are working properly. 

If you'd like to add your new code to this script so that it doesn't get deleted when the script auto-updates, make a pull-request, open an issue with the code, or post it in the forums (assuming I'm a member of the community you're posting in).

 **Keep your code clean and follow the existing formatting**

The code in this script was not written for *me* to understand how it works, it was written so the *next* person could. Lets keep it that way 👍

---
\* The first 2 steps are consistent, but step #3 works for *most* trackers. *MyAnonaMouse* for example requires a special approach because it loads torrents dynamically only *after* the page itself is already loaded. This means that when the script first runs, there are no torrents on the page yet, so nothing appears to happen. If your tracker does this, step #3 can be much more involved and you will likely need to know more JavaScript than I have briefly explained in this guide. You may find the `else if` block of *MyAnonaMouse* to be helpful.