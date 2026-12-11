# Install SubShelf for YouTube in Chrome

SubShelf is an independent browser extension for YouTube. Organize your YouTube subscriptions with one latest upload per channel.

SubShelf is distributed as a ZIP through GitHub Releases. It is not a Chrome Web Store installation and does not update automatically.

1. Download **SubShelf-1.20.0.zip** from https://github.com/bool100e/SubShelf/releases/latest. Do not download GitHub's automatically generated “Source code” archives; this repository contains the website, not the extension source tree.
2. Extract the ZIP into a permanent folder, such as `Documents/SubShelf`. Keep this folder after installation.
3. Open `chrome://extensions` in desktop Chrome.
4. Turn on **Developer mode**.
5. Click **Load unpacked** and select the extracted folder containing `manifest.json`.
6. Open or refresh https://www.youtube.com/feed/subscriptions and sign in to YouTube to load your subscriptions.

If you previously installed another copy, avoid running both copies at once. Export a backup from the old copy before migrating; a different folder or extension ID may use separate local data. Do not remove the old copy until you have checked your backup and new installation.

## Update manually

Export a backup of supported settings and playback history first. Download the new release, extract it elsewhere, then replace the files inside the existing installation folder with the new version. Keep the same installation folder and Chrome profile. Click **Reload** on SubShelf in `chrome://extensions`, then refresh YouTube tabs. Do not remove the extension to update it: removal can erase its local data. Backup does not include every possible browser or YouTube account state.

## Troubleshooting

- “Manifest file is missing”: select the folder containing `manifest.json`, not the ZIP or a parent folder.
- Extension disappears or stops loading: restore the extracted installation folder to its original location.
- Managed browser blocks Developer mode: contact your administrator; do not bypass organization policy.
- Website changes or rate limits can break features. Report reproducible issues at https://github.com/bool100e/SubShelf/issues without cookies, tokens, or personal account data.

## Current integration limitations

Version 1.20.0 uses YouTube page data, XML feeds, and internal account commands. It has not been migrated to the official YouTube Data API. GitHub distribution does not resolve the previously identified YouTube terms risks or imply approval by YouTube or Google. Account-changing features can create or edit playlists, change subscriptions, or remove likes when requested.

Privacy: https://bool100e.github.io/SubShelf/privacy.html
Official Chrome installation reference: https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked
