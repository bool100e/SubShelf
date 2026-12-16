# SubShelf

**A Chrome extension for YouTube.**

<p>
<a href="https://www.google.com/chrome/"><img src="images/chrome-logo.webp" alt="Google Chrome" width="40" height="40"></a>
&nbsp;&nbsp; Chrome &nbsp; / &nbsp;
<a href="https://www.youtube.com/feed/subscriptions"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bool100e/SubShelf/main/images/youtube-logo-dark.png"><img src="images/youtube-logo.png" alt="YouTube" width="120"></picture></a>
</p>

[![SubShelf homepage with Chrome and YouTube logos and the new color theme](images/github-brand-hero.png)](https://bool100e.github.io/SubShelf/)

## More channels. Less clutter.

Don’t let one channel’s upload flood bury the rest. See one latest video from each subscription, browse by channel, and build your own queue.

**[Download ZIP for Chrome](https://github.com/bool100e/SubShelf/releases/latest)** · [How to install](INSTALL.md) · [Homepage](https://bool100e.github.io/SubShelf/)

## Install in desktop Chrome

1. Download the named **SubShelf** ZIP asset from Releases and extract it into a permanent folder.
2. Open `chrome://extensions`, enable **Developer mode**, then choose **Load unpacked** and the folder containing `manifest.json`.
3. Refresh [YouTube Subscriptions](https://www.youtube.com/feed/subscriptions) and sign in to load your channels.

Updates are manual. Back up supported settings and playback history, replace files in the same installation folder, reload the extension, then refresh YouTube. Do not remove the extension to update it; removal can erase local data.

This repository contains the static website and documentation. GitHub’s generated **Source code** archives are not installable extension packages. Installable files are attached to Releases. No software license is granted by this README.

## Inside the extension

- **Latest, channel by channel:** find uploads that get buried beneath frequent posters.
- **Your viewing, your order:** select videos, arrange a queue, and save a private YouTube playlist.
- **Keep your place:** playback positions and watched status stay in this browser.

The following screenshots show the actual English panel rendered with fictional sample channels and videos, not a live YouTube account.

![Latest per channel with sample data](images/screenshot-feed-en.png)

![Your queue with sample data](images/screenshot-queue-en.png)

## Integration and independence

This version uses YouTube page data, XML feeds, and internal account commands. Official YouTube Data API migration is pending. YouTube changes and rate limits can affect features. GitHub distribution does not resolve YouTube terms risks or imply platform approval.

SubShelf is an independent Chrome extension for YouTube. Not affiliated with or endorsed by Google, Chrome, or YouTube. Platform logos are unmodified official assets used to identify compatibility. [Asset sources](images/ASSET-SOURCES.txt).

[Privacy policy](https://bool100e.github.io/SubShelf/privacy.html) · [Support](https://github.com/bool100e/SubShelf/issues)
