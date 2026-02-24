# Why a Guide?
While I don't belong to *every* tracker out there, I would like to extend this UserScript to as many of them as possible.

In that effort, I have written the script itself and this guide in such a way as to allow anyone to have a shot at contributing new trackers, even those who know nothing about programming.

If you know how to copy-paste, you're qualified to add or maintain a tracker 👍

# The 3 Steps to Adding a New Tracker to quiCKIE*

1) Add the appropriate `@match` lines to the script so that quiCKIE will activate on the new site *[Alphabetical]*

2) Add the **trackerDomain** and **settingsLabel** so that it will appear as an entry in the settings panel. *[Alphabetical]*
    * *Search for the `@quickieSettingsPanelEntries` section for examples and placement*

3) Insert another `if` block to handle the torrent page(s) of the new site. *[Alphabetical]*
    * *Search for the `@trackerSpecificHandling` section for examples and placement*
 
# Example: Adding Redacted
Here is a working example of how one would add **Redacted** to quiCKIE

### 1) Add the relevant `@match` lines
Near the top of the script, add all the relevant `@match` lines for the new site *[Alphabetical]*. The script will only run when you are on a page that matches these URL's.

ℹ️ Tampermonkey and Greasemonkey do not support as many `*` wildcards as ViolentMonkey. To maintain cross-compatibility between managers, only use the wildcards at the tail-end of the URL.

⚠️ Do NOT just blanket the entire website with a catch-all match such as `https://redacted.sh*`. Take the time to find the URLs for which the script is actually relevant.

```javascript
// @match 		https://redacted.sh/artist.php?id=*
// @match 		https://redacted.sh/collages.php?id=*
// @match 		https://redacted.sh/torrents.php*
```

### 2) Add the Tracker to the Settings Panel
Using the unique part of the site domain, add the tracker and a TitleCase label as an entry in the settings panel *[Alphabetical]*

Here is the `@quickieSettingsPanelEntries` section of the script with the examples, adding a tracker in this section will include\generate all the settings for that unique domain.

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

### 3) Add Tracker Specific Handling
We now need to let quiCKIE know how it can find all the download buttons for this particular tracker so that it can generate a BunnyButton for each one. This is done using `if` blocks in the `@trackerSpecificHandling` section of the code. Refer to the `AnimeBytes` block for commenting that explains what each line of the block is doing.

Using the same unique tracker domain from step 2, we will add a new `else if` block to the existing chain *[Alphabetical]*. This simplicity allows for easy contributions and maintenance, so we don't want to over-complicate this...

```javascript
} else if ( trackerDomain == 'redacted' ) {
    // ----------------------------------- Redacted -----------------------------------
    // Album | Artist | Browse

    let allDownloadElements = document.querySelectorAll('a[href^="torrents.php?action=download&id="]')

    let separator = getPageSeparator(allDownloadElements[0])

    for (let downloadElement of allDownloadElements) {

        let bunnyButton = createBunnyButton(downloadElement.href)

        downloadElement.insertAdjacentElement('afterend', bunnyButton)
        downloadElement.insertAdjacentText('afterend', separator)

    }

}
```
<details>

<summary>Adding a UNIT3D Tracker</summary>

***
If the tracker you are adding is running on UNIT3D, try using the special `unit3dTrackerHandling()` function, as you can see in `Oldtoons`... 

```javascript
} else if ( trackerDomain == 'oldtoons' ) {
    // ----------------------------------- OldToons -----------------------------------
    // Browse | Details | Homepage | Playlists | Similar

    unit3dTrackerHandling('a[href^="https://oldtoons.world/torrents/download/"]')

}
```

This special `unit3dTrackerHandling()` function is based on the layout of `Oldtoons`, so isn't guaranteed to work on **all** UNIT3D trackers. However, the reason you should try using it is because it has some more advanced functionality that tries to make BunnyButtons more reliable on the search page.
***

</details>

If you know some basic JavaScript, this block is pretty self-explanatory and you can probably figure it out from here. If not, let me explain what you need to edit...
 
The only thing  you really need to change in this block is the line that finds all the download buttons at once using a [*CSS selector*](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Attribute_selectors#substring_matching_selectors)...
```javascript
    let allDownloadElements = document.querySelectorAll('a[href^="torrents.php?action=download&id="]')
```

To determine this CSS selector, first inspect the site's HTML to get an idea of how each download button is structured. In this Redacted example, upon inspecting the site's HTML, we see that all the download buttons look like this...

  ```html
<a href="torrents.php?action=download&id=123&authkey=abc123&torrent_pass=abc123" class="tooltip button_dl tooltipstered">DL</a>
```
  
Now that we know how they all look, we need to identify a common pattern between all the download buttons that is *only* applicable to the download buttons. In this case, the common pattern I see that is unique to the download buttons is that they are all `a` elements who's `href=` attribute starts with `torrents.php?action=download&id=`.

Therefore, the *CSS selector* I will be using to find all these download buttons will be `'a[href^="torrents.php?action=download&id="]'`, which can be read as...
>All `a` elements that have an `href` attribute whose value **starts** with `torrents.php?action=download&id=`

Edit the CSS selector so that it will **only** match the download buttons. If your CSS selector is correct, you should then see BunnyButtons being generated for each download button. You can now try clicking a BunnyButton and if it gets added to qui then you're done!

---

ℹ️ The `createBunnyButton()` function **requires** at-least a torrentURL, but it can also take 2 other optional arguments that may help in making the BunnyButton look good. Those 2 options are a **font-size** and a specific **text**, such as the `HD-Bits` block uses...

```javascript
        let bunnyButton = createBunnyButton(downloadElement.href, '140%', '🐰')
```

---

If it doesn't work, hover over the BunnyButton and it will tell you what the torrentURL that it is using will be. If it doesn't look right, you may have to edit this line so that it is using the correct attribute of the download button, by default it uses the `href` attribute...

```javascript
            let bunnyButton = createBunnyButton(downloadElement.href)
```

In this case, we're increasing the font to `140%` so that the BunnyButton is the same size as the other buttons on the page and we're replacing the default `<space>🐰<space>` text with `🐰`, which just removes those spaces because the other buttons don't have them so it makes for a weird gap.

# Contributing Your Code

After adding a new tracker, do a few test downloads on each `@match` url to make sure your settings are saving/loading and the BunnyButtons are working properly. 

If your new tracker is working, you can submit a pull request so your code can be added to quiCKIE, that way it doesn't get deleted whenever the script updates. **I am no longer accepting forums based submissions**, except for reputable and well-known trackers at my discretion. quiCKIE can handle just about any tracker and there are a TON of niche trackers out there, so I don't want to keep copy-pasting code where it needs to go.

 ⚠️ **Keep your code clean and follow the existing formatting** ⚠️

Clean code comes from writing it so that **next** person can read and understand what's going on. Using short and obscure names and squishing lines together makes it harder for others to interpret and therefore contribute\maintain, which will affect the longevity\stability of a program. This can be especially bad for UserScripts, as they can break with site updates. That said, as you have just seen, quiCKIE uses the absolute minimum in terms of site-specific code (Just that one CSS Selector in the `else if` block), so each tracker we add should be quite stable for the long-term 👍

---

\* The first 2 steps are consistent, but step #3 works for *most* trackers. *MyAnonaMouse* for example requires a special approach because it loads torrents dynamically only *after* the page itself is already loaded. This means that when the script first runs, there are no torrents on the page yet, so nothing appears to happen. If your tracker does this, step #3 can be much more involved and you will likely need to know more JavaScript than I have briefly explained in this guide. You may find the `else if` block of *MyAnonaMouse* to be helpful.