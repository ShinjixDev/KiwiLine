# KiwiLine

**English** · [Italiano](README.it.md)

An Android browser with stacked tabs, pure black and Firefox extensions. It's in English and Italian, runs on Mozilla's engine and updates itself.

**[Download the latest version](https://github.com/ShinjixDev/KiwiLine/releases/latest)** · Android 10 or later, arm64 phones

| Home page | Stacked tabs | Dark sites |
|:---:|:---:|:---:|
| <img src="immagini/en/home.png" width="250" alt="Home page with favourites"> | <img src="immagini/en/tabs.png" width="250" alt="Open tabs stacked on top of each other"> | <img src="immagini/en/dark-site.png" width="250" alt="A Wikipedia page turned dark"> |

| Video on TV | Menu | Settings |
|:---:|:---:|:---:|
| <img src="immagini/en/tv.png" width="250" alt="Strip with controls while casting"> | <img src="immagini/en/menu.png" width="250" alt="KiwiLine menu"> | <img src="immagini/en/settings.png" width="250" alt="KiwiLine settings"> |

- [What it does](#what-it-does)
- [Install](#install)
- [Getting started](#getting-started)
- [Privacy](#privacy)
- [Updates and security](#updates-and-security)
- [Known limits](#known-limits)
- [FAQ](#faq)
- [Third-party components](#third-party-components)

## What it does

### Tabs and home page
- Full-width tabs stacked on top of each other: swipe sideways to close them, and reopen them if you change your mind.
- Private tabs, which don't end up in history and aren't saved.
- Favourites on the home page: press, hold and drag to reorder them. You can also pick a site as your home page.
- A bar at the bottom, within thumb's reach, with suggestions as you type.
- Pull the page down to reload.
- Search with Google, DuckDuckGo, Bing, Brave Search or Startpage.

### Protected favourites
- A separate list that only opens with your fingerprint, your face (if Android considers it secure) or your phone PIN.
- Sites open in private tabs and don't appear in history, suggestions or saved tabs.
- They lock themselves when you switch apps, go to the Home screen or turn the screen off. Protected tabs disappear and come back after you unlock.
- Their content isn't visible in recent apps or in screenshots.

### Popups, ads and extensions
- Silently blocks popups to other sites and jumps to other apps, even when they hijack a real tap. If a site needs them, you can allow them just there.
- uBlock Origin installs from the menu and also works in private tabs.
- You can add other Firefox for Android extensions.
- You choose which apps can open their own links: YouTube, YouTube Music and Google Maps to start with.

### Reading
- Dark sites: also darkens pages that only have a light theme, with a switch for each site.
- A translator that works on your phone, without sending the page to anyone.
- Text size, zoom even on sites that prevent it, find in page and desktop version.

### Video on TV
- Casts to Chromecast and compatible TVs, from the button in the site's own player.
- A strip above the bar shows the title and progress, with pause and close. It stays even if you change page.

### Everything else
- Passwords saved and filled in by the manager you chose in Android.
- Downloads with confirmation, a folder of your choice and progress in notifications.
- If you swipe KiwiLine away from recent apps, private tabs are closed. A download you already confirmed can finish.
- Permissions for each site: location, camera, microphone, notifications and local network devices.
- Returns from the CieID app to the same tab, for sign-ins with the Italian electronic identity card.

## Install

1. On your phone, open the [latest version](https://github.com/ShinjixDev/KiwiLine/releases/latest) and download the file ending in `-arm64.apk`.
2. Open the file. The first time, Android asks you to allow installing apps from that source.
3. Confirm the installation.

Almost all recent phones are arm64. If Android says the app isn't compatible, your phone isn't.

## Getting started

| To | Do this |
|---|---|
| Block ads | ⋮ menu > Extensions > Install uBlock Origin |
| Use it for all links | Settings > Default browser |
| Add a favourite | ⋮ menu > Add to favourites |
| Protect a favourite | ⋮ menu > Add to protected favourites (needs a screen lock) |
| Open a private tab | ⋮ menu > New private tab |
| Make a site that uses popups work | ⋮ menu > Allow popups on that site |
| See a site in its own colours | ⋮ menu > untick Dark site |
| Translate a page | ⋮ menu > Translate page |
| Watch a video on TV | Tap the cast icon in the player, with phone and TV on the same Wi-Fi network |

## Privacy

- History, favourites and tabs stay on your phone. KiwiLine has no account or sync and doesn't include them in Android backups.
- The list of protected favourites is encrypted with a key held by Android. If you remove your phone's screen lock, the list can't be recovered.
- Translation happens on your phone: only the languages are downloaded from the internet.
- The update check reads a file from GitHub once a day, without sending your data. You can turn it off.
- In settings you can turn on strict tracking protection and HTTPS only mode.

As with any browser, the sites you visit, the search engine and the extensions you install follow their own rules. Casting to TV uses Google's services.

## Updates and security

KiwiLine looks for a new version once a day and always asks before installing it. Your data and normal tabs are kept; private ones are closed.

Every day an automatic check looks for a new engine from Mozilla. When there is one, KiwiLine is built, tested, signed and published here, so security fixes arrive quickly.

Before installing an update, the app checks that the downloaded file matches the published one. Android then only accepts a file with the same signature. This is the certificate's SHA-256 fingerprint:

```
01d74b14fa119d94da336ab5365dc51ed9aa1eaf89f98d392557d3e4fc440ded
```

To check it from a computer with the Android tools:

```
apksigner verify --print-certs KiwiLine-<version>-arm64.apk
```

## Known limits

- Site notifications only arrive while KiwiLine is running.
- The cast icon depends on the site: if the player only shows it to Chrome, it won't appear here.
- While casting, the phone's volume buttons don't control the TV.
- Frames from other sites inside a page may stay light even with Dark site on.
- The protected section doesn't lock if you move to the other app in split screen.
- Files you download from protected sites, and their notifications, stay visible. The network and your provider can see which sites you connect to, as with any browser.

## FAQ

**Why isn't it on the Play Store?**
For now KiwiLine is only distributed from this page.

**Why does Android show `dev.pila.browser`?**
It's the internal name, left over from when the app was called Pila. Changing it would break updates.

**A site doesn't work, what should I try?**
In this order: allow popups for that site, turn off Dark site, disable uBlock Origin. If the problem remains, [report it](https://github.com/ShinjixDev/KiwiLine/issues) with the site, your KiwiLine version and your Android version.

**How do I change the language?**
KiwiLine follows Android's language: Italian if your phone is in Italian, English otherwise. From Android 13 you can also choose it just for KiwiLine, under app languages in Android settings.

**Where is the source code?**
KiwiLine's code isn't public: only the APKs are here.

## Third-party components

- [GeckoView](https://mozilla.github.io/geckoview/) by Mozilla, under the [MPL 2.0](https://www.mozilla.org/MPL/2.0/) licence. Its sources are unmodified; the build removes its detailed log messages, which would write the addresses you open to the Android log. The source code is at [github.com/mozilla-firefox/firefox](https://github.com/mozilla-firefox/firefox).
- [Dark Reader](https://github.com/darkreader/darkreader), unmodified, under the MIT licence, © Dark Reader Ltd.
- AndroidX libraries, under the [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) licence.
- Google Play services, for casting to TV.

uBlock Origin isn't included: it's downloaded from Mozilla's extensions site only if you choose to install it.

In the screenshots: text from Wikipedia, under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); kiwifruit photo by Luis Miguel Bugallo Sánchez (Lmbuga), from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kiwis_006eue.jpg), under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/); Big Buck Bunny poster, © Blender Foundation, under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

KiwiLine is an independent project, not affiliated with Mozilla, Google, Dark Reader or uBlock Origin. The trademarks mentioned belong to their respective owners.
