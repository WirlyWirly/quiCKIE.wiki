# Why a Guide?
quiCKIE aims to be flexible enough to support as many trackers as possible.

In that effort, this guide and the UserScript itself have been written in such a way as to allow anyone to contribute a new tracker, even those who know nothing about programming. If you know how to copy-paste, then you're qualified to add or maintain a tracker 👍

If during this process you run into something unexpected and need help, start a [discussion](https://github.com/WirlyWirly/quiCKIE/discussions/new/choose). Be aware that private trackers are behind closed doors, so without access to the site itself, the amount of support you can receive is limited.

<br>

# The 3 Steps to Adding a New Tracker

1) Add the relevant `@match` lines to the script so that quiCKIE will activate on the new site *[Alphabetical]*

2) Add the tracker to the settings panel *[Alphabetical]*
    * Search for the `@settingsPanelTrackers` section for examples and placement

3) Add tracker specific handling for the torrent page(s) of the new tracker *[Alphabetical]*
    * Search for the `@trackerSpecificHandling` section for examples and placement
    * If you are adding a **UNIT3D** tracker, be sure to first trye the special `unit3dTrackerHandler()` as demonstrated below

<br>

# Example: Adding PassThePopcorn
Here is a working example of how one would add **PassThePopcorn** to quiCKIE, though this process can be applied to most trackers*

<br>

## 1) Add the Relevant `@match` Lines
> Near the top of the script, add all the relevant `@match` lines for the new site *[Alphabetical]*.

```javascript
//          PassThePopcorn
// @match   https://passthepopcorn.me/torrents.php?id=*
```

The script will only run when you are on a page that matches one of these URL's, so if the site has download buttons on various pages, you'll want to include a `@match` for each of those URL's.

⚠️ Do **NOT** blanket the entire website with a catch-all match such as `https://passthepopcorn.me*`. This is a waste of resources, will display confusing console errors, increases the chances of vulnerabilities, and is just lazy practice. Take the time to find the URLs for which quiCKIE is **actually** relevant.

ℹ️ Tampermonkey and Greasemonkey do not support as many `*` wildcards as ViolentMonkey, so to maintain cross-compatibility between managers, try to only use the wildcards at the tail-end of the URL unless otherwise necessary.

ℹ️ For more advanced URL matching, you may instead use `@include`, which has [regex](https://violentmonkey.github.io/api/matching/#include--exclude) support. See the `@include` line of `iptorrents` for an example.


<br>

## 2) Add the Tracker to the Settings Panel
> Add a block to the `@settingsPanelTrackers` section of the code, which will add the tracker as an entry in the quiCKIE settings panel *[Alphabetical]*

```javascript
// @settingsPanelTrackers
// Each entry below will be appear as a tracker row in the quiCKIE settings panel
const settingsPanelTrackers = [
    ...

    {
        trackerName: 'PassThePopcorn', // @yourUsername
        homepageURL: 'https://passthepopcorn.me',
        primaryDomain: 'passthepopcorn', 
    },

    ...

]
```

By simply adding a new block for the tracker, quiCKIE will include it in the settings panel. Each entry requires 3 things; A TitleCase `trackerName`, the `homepageURL`, and the `primaryDomain` of the tracker. Keep these entries alphabetical, as this is the order they will be listed in the quiCKIE settings panel.

ℹ️ The `primaryDomain` is extracted from the `homepageURL` of a tracker and it should be unique among **all** registered trackers. It will be used again in *step #3* and is vital throughout the quiCKIE process. Here are examples of identifying the `primaryDomain` of a tracker...
```
https://passthepopcorn.me/ --> passthepopcorn
https://broadcasthe.net/ --> broadcasthe
https://www.myanonamouse.net/ --> myanonamouse
https://sukebei.nyaa.si/ --> nyaa
```


ℹ️ If the tracker has more than one domain that it can be accessed from (common for public trackers), you may also include the `otherDomains` property, which should consist of an array of different domains. This will make it so that these domains all share the same tracker settings from within the quiCKIE settings panel
```javascript
        otherDomains: ['domain1', 'domain2', 'domain3']
```


<br>

## 3) Add Tracker Specific Handling
> Add a block to the `else if` chain in the `@trackerSpecificHandling` section of the code, which tells quiCKIE how to find all the download buttons for this particular tracker *[Alphabetical]*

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

Using the same `primaryDomain` from *step #2*, we will add a new `else if` block to the existing chain. The simplicity of this allows for easy contributions and future maintenance, while still providing opportunities for more advanced options.

### UNIT3D Tracker Handling

<details>
<summary>Click here if you are adding a UNIT3D Tracker</summary>

If the tracker you are adding is a [**UNIT3D**](https://github.com/HDInnovations/UNIT3D) based tracker, you should first try using the special `unit3dTrackerHandler()` function, as demonstrated in the `Oldtoons` block...

```javascript
} else if ( primaryDomain == 'oldtoons' ) {
    // ----------------------------------- OldToons -----------------------------------
    // Browse | Details | Homepage | Playlists | Similar

    let trackerHandlingOptions = {
        downloadElementsSelector: 'a[href^="https://oldtoons.world/torrents/download/"]',
    }

    unit3dTrackerHandler(trackerHandlingOptions)

}

```

This special `unit3dTrackerHandler()` function was written based on the HTML layout of `OldToons`, so it isn't guaranteed to work on **all** UNIT3D based trackers. That said, since all UNIT3D based trackers share a similar if not identical HTML layout, I'm confident in saying that this function is quite reliable and will more than likely work as intended on most UNIT3D trackers.

If this function **does** work with the UNIT3D tracker you are adding, it will provide a much more reliable and seamless experience than you can easily achieve using the universal `quickieTrackerhandler()` function.

ℹ️ Besides the required `downloadElementsSelector`, there are **optional** properties that can be included in the `trackerHandlingOptions`, they have been listed and explained in the `OldToons` block of the script

ℹ️ Under the hood, this function is *very* similar to the `quickieTrackerHandler()` function. The main reason to have a dedicated UNIT3D tracker handler is because all UNIT3D sites use **pagination**, which requires a more advanced understanding of JavaScript in order to support using [`MutationObservers`](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)... It also takes care of BunnyButton styling and Emojiography, so that everything not only works but looks good too 😘

***
</details>
<br>

ℹ️ Be sure to include the comment header for this tracker, which is useful for both navigating the code and for future contributors\maintainers to know what pages are supported\missing.<br>

If you know some basic JavaScript, this `else if` block is pretty self-explanatory and you can probably figure it out from here. If not, let me explain...

The key component here is the [*CSS selector*](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Attribute_selectors#substring_matching_selectors) that will be used to find all the download buttons...
```javascript
    downloadElementsSelector: 'a[href^="torrents.php?action=download&id="]',
```

To determine this CSS selector, first inspect the site's HTML to get an idea of how each download button is structured. In this `PassThePopcorn` example, upon inspecting the site's HTML, we see that all the download buttons look like this...

```html
<a href="torrents.php?action=download&id=123&authkey=abc123&torrent_pass=abc123" title="Download">DL</a>
```
  
Now that we know how they all look, we need to identify a **pattern** that is **unique** to the download buttons. In this case, the pattern I see is that the download buttons are all `a` elements who's `href=` attribute starts with `torrents.php?action=download&id=`.

Therefore, the *CSS selector* I will be using to find all these download buttons will be `'a[href^="torrents.php?action=download&id="]'`, which can be read as...
>All `a` elements that have an `href` attribute whose value **starts** with `torrents.php?action=download&id=`

Once you have determined a valid CSS selector that will **only** match the download buttons, you should start seeing working BunnyButtons. The last thing you should do is check each `@match` url from *step #1* to make sure the BunnyButtons are working and don't look too janky.

<br>

# Other Tracker Handling Options

Besides the required `downloadElementsSelector` line from *Step #3*, there are *optional* properties you may include in the `trackerHandlingOptions` to make your BunnyButtons either work or look better. I have listed and explained their usage in the `AnimeBytes` block of the `@trackerSpecificHandling` section.

For the optional properties available to UNIT3D trackers, see the `OldToons` block

⚠️ quiCKIE is a **non-destructive** UserScript that does **not** break or destroy the default site elements. This ensures quiCKIE is friendly\compatible with other UserScripts. Always adhere to this principle by only manipulating the bunnyButtons created by quiCKIE itself

```javascript
// @trackerSpecificHandling
// Using the unique primaryDomain of a registered tracker in the settingsPanelTrackers[] array, define the site-specific options necessary to create BunnyButtons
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

        // The text that will be displayed by EVERY bunnyButton, useful for removing the surrounding whitespace included with the default setting or when performing advanced styling
        bunnyButtonText: ' 🐰 ', // Default = ' 🐰 ' || Options = Any string

        // The font-size of EVERY bunnyButton, useful for re-sizing them to better fit the page
        bunnyButtonfontSize: 'inherit', // Default = 'inherit' || Options = Any percentile | A valid 'font-size' css value

        // Additional CSS style properties that will be applied to EVERY bunnyButton, useful for advanced styling (see the BakabT\HDBits\MyAnonaMouse\Nyaa blocks for examples)
        bunnyButtonAddStyles: '', // Default = '' || Options = A string containing css style properties

        // Additional class names that will be applied to EVERY bunnyButton, useful for advanced styling (to match the CSS used by the site)
        bunnyButtonAddClasses: [], // Default = [] || Options = An array of strings, each of which will be applied as a class to the bunnyButton

        // Clone all the class names of a downloadElement onto its corresponding bunnyButton, useful for advanced styling (such as when the site is using TailwindCSS)
        bunnyButtonCloneClasses: false, // Default = false || Options = true | false

        // Style properties that will be removed from EVERY bunnyButton, useful for advanced styling (search @defaultBunnyButtonStyles to see the default style properties that will be applied to a bunnyButton)
        bunnyButtonRemoveStyles: [], // Default = [] || Options = An array of strings, each of which is the name of a style property that will be removed from the bunnyButton

        // Class names that will be removed from EVERY bunnyButton, useful for advanced styling (such as when needing to remove some of the cloned classes)
        bunnyButtonRemoveClasses: [], // Default = [] || Options = An array of strings, each of which is a class name that will be removed from the bunnyButton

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
        // Options that allow you to add "Emojiography" support to a tracker. This is done by providing a JavaScript conditional that will search for a certain element on the page. If that element is found it indicates the torrent has the status of seeding\snatched\featured\freeleech.

        // Typically, the conditional string will start with 'downloadElement' (representing a DL button) then be followed by a chain of '.closest()' and\or '.querySelector()' methods in order to hone-in on the 'targetElement', which is the element in the HTML indicating the torrent has a certain status. If the targetElement is found, the conditional resloves as 'true' and the bunnyButton emoji will be updated accordingly.

        // See the AnimeBytes\BroadcasTheNet\Empornium\Orpheus\PassThePopcorn\Redacted blocks for examples
        // ℹ️ Tip: When inspecting the page from your browser, right-click the DL button HTML element and select the 'Use in Console' option. This will create a variable in your console that you can use to test your chaining. Once you have a working chain that to locate the targetElement, you can use it for these options.
        // ℹ️ Tip: If the targetElement has a unique .textContent, one option is to perform a `targetElement.textContent.match(/regex/)`. If the regex match is found, the check is considered to be 'true' (see the MyAnonaMouse\Redacted block for examples)

        // A string representing a JavaScript comparison, that if 'true' indicates a torrent has the status of 'seeding', so the bunnyButton emoji will be changed to '🌱'
        seedingStatusSelector: null, // Default = null || Options = 'downloadElement...'

        // A string representing a JavaScript comparison, that if 'true' indicates a torrent has the status of 'snatched', so the bunnyButton emoji will be changed to '🍁'
        snatchedStatusSelector: `downloadElement.closest('td').querySelector('a.snatched-torrent')`, // Default = null || Options = 'downloadElement...'

        // A string representing a JavaScript comparison, that if 'true' indicates a torrent has the status of 'featured', so the bunnyButton emoji will be changed to '📢'
        featuredStatusSelector: null, // Default = null || Options = 'downloadElement...'

        // A string representing a JavaScript comparison, that if 'true' indicates a torrent has the status of 'freeleech', so the bunnyButton emoji will be changed to '💎'
        freeleechStatusSelector: `downloadElement.closest('td').querySelector('img[alt^="Freeleech"]')`, // Default = null || Options = 'downloadElement...'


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

```

<br>

# Contributing Your Code
If your new tracker is working, you have tested the BunnyButtons on all the `@match` urls, and it doesn't look too janky, you may submit a **pull request** so that your code can be merged into quiCKIE, that way the whole community benefits from your changes and they don't get deleted whenever the script updates. As you have just seen, quiCKIE aims to use the absolute minimum when it comes to site specific code, so each tracker we add should be quite stable going forward 👍

⚠️ **Keep your code clean and follow the existing formatting** ⚠️

**I am not accepting forums based submissions**, except for reputable and well-known trackers at my own discretion... or when I feel like it 😁

ℹ️ Writing clean and readable code starts with considering that someone **else** will be looking at the code and trying to follow along. Using short\obscure names that only you understand or squishing lines together makes it more difficult for others to comprehend, which can be frustrating and doesn't promote new contributions. When in doubt, prefer human readability over a few saved bytes.

---

\* The first 2 steps are consistent, but step #3 works for *most* trackers. The most common issue is that some trackers are using *pagination*, which is when the page loads *first* and after a slight delay the torrents themselves are loaded. This behavior results in there not being any DL buttons when quiCKIE first runs, so nothing appears to happen. If your tracker does this, you can either setup proper [`MutationObservers`](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) for a more seamless experience (as demonstrated in the `MyAnonaMouse` and `Redacted` blocks), or for a simple approach use the optional `enablePaginationLooping` property as explained in the `AnimeBytes` block.