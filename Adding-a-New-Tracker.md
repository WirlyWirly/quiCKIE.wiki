# Why a Guide?
While I don't belong to *every* tracker out there, I would like to extend this UserScript to as many of them as possible.

In that effort, I have written the script itself and this guide in such a way as to allow anyone to have a shot at contributing new trackers, even those who know nothing about programming.

If you know how to copy-paste, you're qualified to add or maintain a tracker 👍

<br>

# The 3 Steps

1) Add the relevant `@match` lines to the script so that quiCKIE will activate on the new site *[Alphabetical]*

2) Add the tracker to the settings panel *[Alphabetical]*
    * Search for the `@quickieSettingsPanelTrackers` section for examples and placement

3) Add tracker specific handling for the torrent page(s) of the new tracker *[Alphabetical]*
    * Search for the `@trackerSpecificHandling` section for examples and placement
    * If you are adding a **UNIT3D** tracker, be sure to use the special `unit3dTrackerHandler()` as demonstrated below

<br>

# Example: Adding PassThePopcorn
Here is a working example of how one would add **PassThePopcorn** to quiCKIE, though this process can be applied to most trackers*

<br>

### 1) Add the relevant `@match` lines
Near the top of the script, add all the relevant `@match` lines for the new site *[Alphabetical]*.

The script will only run when you are on a page that matches one of these URL's, so if the site has download buttons on various pages, you'll want to include a `@match` for each of those URL's.

⚠️ Do **NOT** blanket the entire website with a catch-all match such as `https://passthepopcorn.me*`. This is a waste of resources and will display confusing console errors. Take the time to find the URLs for which quiCKIE is actually relevant.

ℹ️ Tampermonkey and Greasemonkey do not support as many `*` wildcards as ViolentMonkey, so to maintain cross-compatibility between managers, try to only use the wildcards at the tail-end of the URL unless otherwise necessary.

ℹ️ For more advanced URL matching, you may instead use `@include`, which has [regex](https://violentmonkey.github.io/api/matching/#include--exclude) support. See the `@include` line of `iptorrents` for an example.

```javascript
// @match   https://passthepopcorn.me/torrents.php?id=*
```

<br>

### 2) Add the Tracker to the Settings Panel
Using the unique part of the site domain, add the tracker as an entry in the settings panel *[Alphabetical]*

Here is the `@quickieSettingsPanelTrackers` section of the script for placement and examples. By simply adding a new entry for the tracker, quiCKIE will include it in the settings panel.

**Optional**: If the tracker has more than one domain that it can be accessed from, you may also include the `otherDomains` property, which should consist of an array (list) of different domain names. This will make it so that these domains all share the same tracker settings.

ℹ️ The *primaryDomain*, which should be unique among all trackers, will be used again in *step #3* and throughout the script

```javascript
const settingsPanelTrackers = {
    // Keep this list alphabetical, as each tracker here will appear as a row in the quiCKIE settings panel
    
    // Each tracker requires 3 things; A TitleCase name, the URL of the homepage, and the primaryDomain of the tracker
    
    // Here are examples of identify the domain of a tracker...
    //  https://broadcasthe.net/ --> broadcasthe
    //  https://www.myanonamouse.net/ --> myanonamouse
    //  https://sukebei.nyaa.si/ --> nyaa

    // If the tracker has more than one domain that it can be accessed from, you may also include the `otherDomains` property, which should consist of an array (list) of different domain names. This will make it so that these domains all share the same tracker settings.
    // otherDomains: ['domain1', 'domain2', 'domain3'],

    ...
    {
        trackerName: 'PassThePopcorn',
        homepageURL: 'https://passthepopcorn.me',
        primaryDomain: 'passthepopcorn', 
    },

    ...

}
```

<br>

### 3) Add Tracker Specific Handling
Add a block to the `else if` chain in the `@trackerSpecificHandling` section of the code, which tells quiCKIE how to find all the download buttons for this particular tracker *[Alphabetical]*

Using the same `primaryDomain` from *step #2*, we will add a new `else if` block to the existing chain. The simplicity of this allows for easy contributions and future maintenance, while still providing opportunities for more advanced options.

ℹ️ Be sure to include the comment header for this tracker, which is useful for both navigating the code and for future contributors\maintainers to know what pages are supported\missing

#### UNIT3D Tracker Handling

<details>
<summary>Click here if you are adding a UNIT3D Tracker</summary>

If the tracker you are adding is a [**UNIT3D**](https://github.com/HDInnovations/UNIT3D) based tracker, you should first try using the special `unit3dTrackerHandler()` function, as demonstrated in the `Oldtoons` block.

This special `unit3dTrackerHandler()` function was written based on the HTML layout of `Oldtoons`, so it isn't guaranteed to work on **all** UNIT3D based trackers. That said, as all UNIT3D based trackers share a similar if not identical HTML layout, I'm confident in saying that this function is quite reliable and will more than likely work as intended on UNIT3D sites other than just `Oldtoons`.

For the UNIT3D trackers that this function **does** work on, it will provide a much more reliable and seamless experience than you can easily achieve from using just the universal `quickieTrackerhandler()` function.

ℹ️ Under the hood, this function is *very* similar to the `quickieTrackerHandler()` function. However, the primary reason to have a dedicated UNIT3D function is because both the **homepage** and **search page** on UNIT3D trackers use **pagination**, which requires a more advanced understanding of JavaScript in order to properly support using just the `quickieTrackerHandler()` function. Therefore, this function aims to remove that barrier and allow folk to easily add a UNIT3D tracker, without needing to know about pagination and how to implement [`MutationObservers`](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)... It also implements BunnyButton styling and Emojiography, so that everything not only works well but also looks good while doing it 😘

```javascript
} else if ( primaryDomain == 'oldtoons' ) {
    // ----------------------------------- OldToons -----------------------------------
    // Bookmarks | Browse | Details | Homepage | Playlists | Similar

    unit3dTrackerHandler('a[href^="https://oldtoons.world/torrents/download/"]')

} 
```

***
</details>

<br>

```javascript
} else if ( primaryDomain == 'passthepopcorn' ) {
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

Once you have determined a valid CSS selector that will **only** match the download buttons, you should then start seeing BunnyButtons. The last thing you should do is test the BunnyButtons on each `@match` url from *step #1* to make sure they're working and don't look too janky.

<br>

# Optional `trackerHandlingOptions`

Other than the required `downloadElementsSelector` line, there are *optional* properties you may include in the `trackerHandlingOptions` to make your BunnyButtons either look better or for troubleshooting. I have listed and explained their usage in the `AnimeBytes` block.

⚠️ quiCKIE is a **non-destructive** UserScript that does **not** break or destroy the default site elements. This ensures quiCKIE is friendly\compatible with other UserScripts. Always adhere to this principle by only manipulating the bunnyButtons created by quiCKIE itself

```javascript
if ( primaryDomain == 'animebytes' ) {
    // ----------------------------------- AnimeBytes -----------------------------------
    // Bookmarks | Browse | Collages | Company | Seeding\Snatched\Leeching | Series

    let trackerHandlingOptions = {

        // ------------------------- REQUIRED -------------------------

        // A valid CSS selector that is unique to ONLY the download elements (download buttons) on the page
        downloadElementsSelector: 'a[href^="/torrent/"][title="Download torrent"]',

        // --------------------------OPTIONAL -------------------------
        // The following properties are all optional and can be applied on a per-tracker basis or when appropriate to do so depending on the page of the tracker

        // ℹ️ Tip: To apply options on a per-page basis, use an 'if' statement to determine the current page based on the pageURL. From there, you can apply the options relevant to that page (See the BroadCasTheNet\Empornium\IP-Torrents\MyAnonaMouse\Nyaa blocks for examples)


        // - - - - - - - - - PRESENTATION - - - - - - - - -
        // Options to assist with the visual presentation\styling of bunnyButtons

        // The text that will be displayed by EVERY bunnyButton, useful for removing the surrounding whitespace included with the default setting, or when performing advanced styling
        bunnyButtonText: ' 🐰 ', // Default = ' 🐰 ' || Options = Any string

        // The font-size of EVERY bunnyButton, useful for re-sizing them to better fit the page
        bunnyButtonfontSize: 'inherit', // Default = 'inherit' || Options = Any percentile | A valid 'font-size' css value

        // Additional CSS style properties that will be applied to EVERY bunnyButton, useful for advanced styling (see the BakabT\HDBits\MyAnonaMouse\Nyaa blocks for examples)
        bunnyButtonAddStyles: '', // Default = '' || Options = A string containing css style properties

        // Additional class names that will be applied to EVERY bunnyButton, useful for advanced styling
        bunnyButtonAddClasses: [], // Default = [] || Options = An array of strings

        // If EVERY bunnyButton should be placed alongside its respective downloadElement.parentElement, which may result in the bunnyButton appearing on the same row as the downloadElement
        bunnyButtonParentPlacement: false, // Default = false || Options = true | false

        // If the downloadElement.parentElement should be hidden When '🙈 Hide Download Button' (settings panel) and the above 'bunnyButtonParentPlacement' option are both enabled. Some sites, but not all, will show a noticable gap when both those options are enabled, so this options exists to try preventing that gap.
        downloadElementHideParentElementGap: false, // Default = false || Options = true | false

        // The separator used between EVERY bunnyButton and the downloadElement
        elementsSeparator: 'automatic', // Default = 'automatic' || options = 'automatic' | Any string | false

        // A function that will be called after all the bunnyButtons have been created, useful for advanced styling when certain bunnyButtons on the page have individual styling needs (see the BakaBT\Empornium\MyAnonaMouse blocks for examples)
        // The provided 'elements' parameter will be an object consisting of three arrays: elements = { bunnyButtons: [], downloadElements: [], pairedElements:[] }
        // ⚠️ quiCKIE is a NON-DESTRUCTIVE UserScript that does NOT break or destroy the default site elements. This ensures quiCKIE is friendly\compatible with other UserScripts. Always adhere to this principle by only manipulating the bunnyButtons created by quiCKIE itself
        afterBunnyButtonCreation: false, // Default = false || options = false | function(elements) {...}


        // - - - - - - - - - EMOJIOGRAPHY - - - - - - - - -
        // Options that allow you to add "Emojiography" support to a tracker by providing a string representing a JavaScript comparison. If that check completes successfully and is 'true', it indicates a torrent is seeding\snatched\freeleech and as a result will have its bunnyButton emoji updated to reflect this

        // The string may start with 'downloadElement' (representing a DL button) then be followed by a chain of '.closest()' and\or '.querySelector()' methods in order to locate a 'targetElement' (which refers to a element in the HTML indicating the torrent has a certain status). If the targetElement is found, the check is considered to be 'true'
        // See the AnimeBytes\BroadcasTheNet\Empornium\Orpheus\PassThePopcorn\Redacted blocks for examples
        // ℹ️ Tip: If the targetElement has a unique .textContent but not attributes, one option is to perform a `targetElement.textContent.match(/regex/)`. If the regex match is found, the check is considered to be 'true' (see the MyAnonaMouse\Redacted block for examples)
        // ℹ️ Tip: When inspecting the page from your browser, right-click the DL button HTML element and select the 'Use in Console' option. This will create a variable in your console that you can use to test your chaining. Once you have a working chain that to locate the target element, you can use it for these options.

        // A string representing a JavaScript comparison, that if 'true' indicates a torrent has the status of 'seeding', so the bunnyButton emoji will be changed to '🌱'
        seedingStatusSelector: null, // Default = null || Options = 'downloadElement...'

        // A string representing a JavaScript comparison, that if 'true' indicates a torrent has the status of 'snatched', so the bunnyButton emoji will be changed to '🍁'
        snatchedStatusSelector: `downloadElement.closest('td').querySelector('a.snatched-torrent')`, // Default = null || Options = 'downloadElement...'

        // A string representing a JavaScript comparison, that if 'true' indicates a torrent has the status of 'freeleech', so the bunnyButton emoji will be changed to '💎'
        freeleechStatusSelector: `downloadElement.closest('td').querySelector('img[alt^="Freeleech"]')`, // Default = null || Options = 'downloadElement...'

        // A string representing a JavaScript comparison, that if 'true' indicates a torrent has the status of 'featured', so the bunnyButton emoji will be changed to '📢'
        featuredStatusSelector: null, // Default = null || Options = 'downloadElement...'


        // - - - - - - - - - PAGINATION - - - - - - - - -
        // Options that can assist when the tracker has pagination, which is when the page does not perform a full refresh for new DL buttons, which results in those new DL buttons that are loaded into the page not having bunnyButtons
        //⚠️ You should not enable or use these options unless the tracker you are adding actually has pagination, in which case the URL's with pagination should be filtered through an if check so as to not apply these options to the entire site: pageURL.match(/pageURLRegex/) ? trackerHandlingOptions.enablePaginationLooping = true : null

        // If quiCKIE should repeatedly check for new download elements, which works as a simple approach for handling pagination
        enablePaginationLooping: false, // Default = false || Options = true | false


        // - - - - - - - - - OTHER - - - - - - - - -
        // Options to perform a vareity of tasks that may or may not apply to certain trackers

        // The element that will be used as the root when performing .querySelectorAll(downloadElementsSelector) to find all the downloadElements
        queryFromElement: document, // Default = document || Options = document | A specific element (node)

        // The name of the downloadElement attribute that contains the torrentURL
        downloadElementsTorrentURLAttribute: 'href', // Default = 'href' || Options = A string matching a attribute name of the download element

        // If quiCKIE should ALWAYS download the .torrent file through the browser before sending it to the torrent client, useful if the torrentURL authentication doesn't actually work
        // Magnet links are ALWAYS sent directly to the torrent client, as they are not proper http links that can be downloaded through the browser
        forceTorrentFile: false, // Default = false || Options = true | false

        // If quiCKIE should attach the right-click presetsMenu to the new bunnyButtons, useful for advanced presetsMenu manipulation
        bunnyButtonAttachPresetsMenu: true, // Default = true || Options = true | false

    }

    quickieTrackerHandler(trackerHandlingOptions)

}

```

<br>

# Contributing Your Code
If your new tracker is working, you have tested it on all the `@match` urls, and it doesn't look too janky, you may submit a **pull request** so that your code can be merged into quiCKIE, that way everyone benefits and your edits don't get deleted whenever the script updates. As you have just seen, quiCKIE uses the absolute minimum in terms of site-specific code (Just that one CSS Selector), so each tracker we add should be quite stable for the long-term 👍

⚠️ **Keep your code clean and follow the existing formatting** ⚠️

**I am not accepting forums based submissions**, except for reputable and well-known trackers at my own discretion... or when I feel like it...

ℹ️ Clean code comes from writing it so that the **next** person can quickly read and understand what's going on. Using short and obscure names and squishing lines together makes it harder for others to interpret and therefore contribute\maintain, which will affect the longevity\stability of a program.

---

\* The first 2 steps are consistent, but step #3 works for *most* trackers. The most common issue is that some trackers are using *pagination*, which is when the page loads *first* and after a slight delay the torrents themselves are loaded. This behavior results in there not being any DL buttons when quiCKIE first runs, so nothing appears to happen. If your tracker does this, you can either setup proper [`MutationObservers`](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) for a more seamless experience (as demonstrated in the `MyAnonaMouse` and `Redacted` blocks), or for a simple approach use the optional `enablePaginationLooping` property as explained in the `AnimeBytes` block.