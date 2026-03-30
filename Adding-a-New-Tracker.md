# Why a Guide?
While I don't belong to *every* tracker out there, I would like to extend this UserScript to as many of them as possible.

In that effort, I have written the script itself and this guide in such a way as to allow anyone to have a shot at contributing new trackers, even those who know nothing about programming.

If you know how to copy-paste, you're qualified to add or maintain a tracker 👍

# The 3 Steps*

1) Add the relevant `@match` lines to the script so that quiCKIE will activate on the new site *[Alphabetical]*

2) Add the tracker to the settings panel *[Alphabetical]*
    * *Search for the `@quickieSettingsPanelEntries` section for examples and placement*

3) Add tracker specific handling for the torrent page(s) of the new tracker *[Alphabetical]*
    * *Search for the `@trackerSpecificHandling` section for examples and placement*
    * *If you are adding a ***UNIT3D*** tracker, be sure to use the special `unit3dTrackerHandler()` as explained below*
 
# Example: Adding PassThePopcorn
Here is a working example of how one would add **PassThePopcorn** to quiCKIE

### 1) Add the relevant `@match` lines
Near the top of the script, add all the relevant `@match` lines for the new site *[Alphabetical]*. The script will only run when you are on a page that matches these URL's, so if the site has download buttons on various pages, you'll want to find them all.

⚠️ Do NOT just blanket the entire website with a catch-all match such as `https://passthepopcorn.me*`. Take the time to find the URLs for which quiCKIE is actually relevant.

ℹ️ Tampermonkey and Greasemonkey do not support as many `*` wildcards as ViolentMonkey. To maintain cross-compatibility between managers, try to only use the wildcards at the tail-end of the URL unless otherwise necessary

```javascript
// @match   https://passthepopcorn.me/torrents.php?id=*
```

### 2) Add the Tracker to the Settings Panel
Using the unique part of the site domain, add the tracker and a TitleCase label as an entry in the settings panel *[Alphabetical]*

Here is the `@quickieSettingsPanelEntries` section of the script for placement and examples. By simply adding a new line for the tracker, quiCKIE will include it in the settings panel.

This unique *tracker domain* will be used again in *step 3*

```javascript
const settingsPanelEntries = {
    // Each entry below uses the tracker's unique domain (lowercase) as the property, followed by the row label (TitleCase) as the value.
    // Keep the list alphabetical, as these entries will be used to generate a row for each tracker in the settings panel.
    // Example: https://broadcasthe.net/ --> broadcasthe
    // Example: https://www.myanonamouse.net/ --> myanonamouse 

    ...
    'passthepopcorn': 'PassThePopcorn',
    ...
}
```

### 3) Add Tracker Specific Handling
We now need to let quiCKIE know how it can find all the download buttons for this particular tracker so that it can generate a BunnyButton for each one. This is done using an `else if` chain in the `@trackerSpecificHandling` section of the code.

Using the same unique tracker domain from *step 2*, we will add a new `else if` block to the existing chain *[Alphabetical]*. The simplicity of this allows for easy contributions and maintenance, so we don't want to over-complicate this...


<details>
<summary>UNIT3D Tracker Handling</summary>

If the tracker you are adding is running on ***UNIT3D***, first try using the special `unit3dTrackerHandler()` function, as demonstrated in the `Oldtoons` block.

This special `unit3dTrackerHandler()` function is based on the layout of `Oldtoons`, so isn't guaranteed to work on **all** UNIT3D trackers. However, the reason you should use it on UNIT3D trackers is because it has some specific functionality to make quiCKIE more reliable...

```javascript
} else if ( trackerDomain == 'oldtoons' ) {
    // ----------------------------------- OldToons -----------------------------------
    // Browse | Details | Homepage | Playlists | Similar

    unit3dTrackerHandler('a[href^="https://oldtoons.world/torrents/download/"]')

} 
```

***
</details>


```javascript
} else if ( trackerDomain == 'passthepopcorn' ) {
    // ----------------------------------- PassThepopcorn -----------------------------------
    // Film
    
    let trackerHandlingOptions = {
        downloadElementsSelector: 'a[href^="torrents.php?action=download&id="]',
    }

    quickieTrackerHandler(trackerHandlingOptions)

}
```

If you know some basic JavaScript, this `if` block is pretty self-explanatory and you can probably figure it out from here. If not, let me explain...
 
The only thing you **must** edit is the [*CSS selector*](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Attribute_selectors#substring_matching_selectors) that will be used to find all the download buttons at once...
```javascript
    downloadElementsSelector: 'a[href^="torrents.php?action=download&id="]',
```

To determine this CSS selector, first inspect the site's HTML to get an idea of how each download button is structured. In this `PassThePopcorn` example, upon inspecting the site's HTML, we see that all the download buttons look like this...

  ```html
<a href="torrents.php?action=download&id=123&authkey=abc123&torrent_pass=abc123" title="Download">DL</a>
```
  
Now that we know how they all look, we need to identify a pattern that is **unique** to the download buttons. In this case, the pattern I see is that the download buttons are all `a` elements who's `href=` attribute starts with `torrents.php?action=download&id=`.

Therefore, the *CSS selector* I will be using to find all these download buttons will be `'a[href^="torrents.php?action=download&id="]'`, which can be read as...
>All `a` elements that have an `href` attribute whose value **starts** with `torrents.php?action=download&id=`

Once you have determined a CSS selector that will **only** match the download buttons, you should see BunnyButtons being generated for each download button. You can now try clicking a BunnyButton and if it gets added to qui then you know it's working! The only thing left is to test it on the different `@match` urls from *step 1* and make sure it works without looking too janky.

---

ℹ️ Other than the required `downloadElementsSelector` line, there are more *optional* lines you can include in the `trackerHandlingOptions` to make your BunnyButtons either look better or for troubleshooting. I have listed them all and explained their usage in the `AnimeBytes` block...

```javascript
if ( trackerDomain == 'animebytes' ) {
    // ----------------------------------- AnimeBytes -----------------------------------
    // Bookmarks | Browse | Collages | Company | Series

    let trackerHandlingOptions = {

        // ---------- REQUIRED ----------

        // A valid CSS selector that is unique to ONLY the download elements (download buttons)
        downloadElementsSelector: 'a[href^="/torrent/"][title="Download torrent"]', 

        // ---------- OPTIONAL ----------

        // The font-size of the bunnyButton, for re-sizing the displayed bunnyButton
        bunnyButtonfontSize: 'inherit', // Default == 'inherit' || Options == Any percentile

        // The text that will be displayed by this bunnyButton
        bunnyButtonText: ' 🐰 ', // Default == ' 🐰 ' || Options == Any string (text) (Usually this is just used to remove the surrounding spaces when the other buttons on the tracker don't have any; '🐰')

        // If the bunnyButton should be placed after the downloadElement.parentElement, which may result in the bunnyButton being on the same row as the downloadElement
        bunnyButtonParentPlacement: false, // Default == false || Options == true|false

        // The separator used between the bunnyButton and the download button
        separator: 'automatic', // Default == 'automatic' || options == 'automatic' | Any string (text) | false

        // If quiCKIE should repeatedly check for new download elements, which works as a simple approach to handling pagination (Only use this on pages that actually contain pagination)
        // Example: trackerURL.match(/pageURLRegex/) ? trackerHandlingOptions.enablePaginationLooping = true : null
        enablePaginationLooping: false, // Default == false || Options == true|false

        // The css style properties that will be applied to this bunnyButton
        bunnyButtonAltStyles: '', // Default == '' || Options = Additional style properties to apply to the bunnyButtons (Useful when doing a torrentURL.match() on certain pages because they have large bar\text buttons and you want to make the bunnyButton fit in better on that page)

        // Additional classes that will be added to each bunnyButton (Useful for advanced styling)
        bunnyButtonAddClasses: [], // Default == [] || Options = An array of class names, each of which will be added to the bunnyButtons

        // The attribute name that contains the torrentURL
        torrentURLAttribute: 'href', // Default == 'href' || Options == Any string corresponding to a attribute name of the download element

        // If quiCKIE should ALWAYS download the .torrent file through the browser before sending it to the torrent client (Useful if the torrentURL authentication doesn't actually work)
        // Magnet links are ALWAYS sent directly to the torrent client, as they are not proper http links that can be downloaded through the browser
        forceTorrentFile: false, // Default == false || Options == true|false

        // If quiCKIE should mark already processed downloadElements (Only useful when dealing with advanced pagination)
        trackProcessedDownloadElements: false, // Default == false || Options == true|false

        // If quiCKIE should attach the right-click PresetsMenu to the new bunnyButtons
        callAttachPresetsMenu: true, // Default == true || Options == true|false

    }

    quickieTrackerHandler(trackerHandlingOptions)


}

```

# Contributing Your Code
If your new tracker is working, you have tested it on all the `@match` urls, and it doesn't look too janky, you can submit a **pull request** so your code can be merged into quiCKIE, that way everyone benefits and your edits doesn't get deleted whenever the script updates.

**I am not accepting forums based submissions**, except for reputable and well-known trackers at my own discretion... or when I feel like it... quiCKIE can handle just about any tracker and there are a **ton** of niche ones out there. I don't want to keep manually copy-pasting code into the script whenever someone wants to add a tracker that I've never heard of.

⚠️ **Keep your code clean and follow the existing formatting** ⚠️

ℹ️ Clean code comes from writing it so that the **next** person can quickly read and understand what's going on. Using short and obscure names and squishing lines together makes it harder for others to interpret and therefore contribute\maintain, which will affect the longevity\stability of a program. This can be especially bad for UserScripts, which can break with site updates and thus require periodic maintenance. That said, as you have just seen, quiCKIE uses the absolute minimum in terms of site-specific code (Just that one CSS Selector), so each tracker we add should be quite stable for the long-term 👍

---

\* The first 2 steps are consistent, but step #3 works for *most* trackers. *MyAnonaMouse* for example requires a special approach because it loads torrents dynamically only *after* the page itself is already loaded. This means that when the script first runs, there are no torrents on the page yet, so nothing appears to happen. If your tracker does this, step #3 can be much more involved and you will likely need to know more JavaScript than I have briefly explained in this guide. You may find the `else if` block of *MyAnonaMouse* to be helpful.