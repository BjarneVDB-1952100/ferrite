# Ferrite

A web browser for Windows that uses very little memory, with the features of a gaming browser: limiters for RAM, CPU and network, Chromecast mirroring at 1080p 60 fps, a built-in ad blocker and 2FA codes. There is also a first version for Android.

**[Download for Windows](https://github.com/BjarneVDB-1952100/ferrite/releases/latest/download/Ferrite.exe)** (one 2 MB file, Windows 10 or 11, 64-bit) · **[Download for Android](https://github.com/BjarneVDB-1952100/ferrite/releases?q=Android&expanded=true)** (94 MB, Android 8 or newer, 64-bit ARM)

**Ten tabs with music playing: about 112 MB of RAM. Ten sleeping tabs: 4 MB.** [How that was measured](#memory)

- [What it is made of](#what-it-is-made-of)
- [Memory](#memory)
- [Features](#features)
- [Casting](#casting)
- [Android](#android)
- [Privacy and security](#privacy-and-security)
- [Limits](#limits)
- [Install](#install)

## What it is made of

Everything around the page is written in Rust: the window, tabs, panels, ad blocker, memory manager, screen capture, sound, and the Chromecast protocol. That whole interface takes about 5 MB of RAM. There is no Electron and no web page behind the interface.

The pages themselves are shown by WebView2, the Chromium engine that is part of Windows. Ferrite is not a new browser engine, and it does not claim to be. The savings come from how it runs that engine: what stays loaded, what goes to sleep, and what is given back.

## Memory

Whole browser, all processes together, without extensions. RAM is the private working set, the number Task Manager shows. "Committed" also counts memory that Windows compressed or moved to disk, so it is the less flattering number.

| Situation | RAM | Committed |
|---|---|---|
| 10 tabs, all asleep | 4 MB | 5 MB |
| 10 tabs, one playing music in the background, 9 asleep | about 112 MB | about 237 MB |
| 10 tabs, watching one 720p YouTube video, 9 asleep | 180 to 230 MB | 270 to 340 MB |
| 10 tabs, all playing a video at once | about 320 MB on average, 520 MB at the peak | 1030 MB |
| 1 normal page (Wikipedia), Fastest graphics | 143 MB | 257 MB |
| YouTube Music in view, song playing | 233 MB | not measured |
| *For comparison: the same engine with standard settings, 1 full YouTube page* | *606 MB* | *903 MB* |

How to read these numbers:

- They were measured by the developer on one Windows 11 PC with 16 GB of RAM, not by an independent party. Yours will differ with the sites you use.
- The comparison is not like for like: Ferrite opens YouTube videos in YouTube's lighter embedded player, and that is a large part of the difference. One click switches to the full page, which uses more.
- Sleeping tabs are unloaded, so they load again when you click them.
- Casting takes about 150 to 300 MB.
- Extensions cost the most. YouTube Music went from 233 MB to 442 MB with thirteen of them.

How it stays low:

- **Sleeping tabs.** Silent background tabs unload after 15 seconds (you choose, from 5 seconds to 15 minutes) and come back at the same scroll position or video time. Tabs that play sound, or where you typed something, stay loaded.
- **Pages give memory back.** Hidden pages do so by themselves, and so does the page in view after 30 seconds without input, unless it shows a video. In a long YouTube Music session this took the page from 538 MB to about 115 MB in view, and from 311 MB to about 80 MB hidden.
- **Light YouTube player**, with a button for the full page.
- **A memory budget** that you set. Over budget, background tabs sleep within seconds.

## Features

Everything here is in the current Windows version, 0.2.4.

**Performance**
- RAM limiter, CPU limiter and network limiter
- Hot tabs killer: shows what each tab uses, so you can stop the heavy ones
- Cleaner for cache, cookies, history, site storage and form data
- Three graphics modes: Balanced, Fastest and Least memory

**Tabs**
- Four workspaces, tab islands (groups), pinned tabs, split screen and tab search
- A tab strip that scrolls when you have many tabs
- Separate windows: drag a tab out to give it its own window, and drop it on the tabs of another window to put it back. The page is not loaded again, so music keeps playing and typed text stays. A second window adds about 6 MB (measured with two simple pages), and all windows come back after a restart
- Private tabs, with cookies of their own and nothing kept in the history
- Reopen closed tabs with Ctrl+Shift+T, at their old place, also after a restart
- Asks before closing a tab that plays sound or has a form you filled in
- A line on each tab that shows whether it is loaded or asleep

**Getting around**
- An address bar that completes the sites you visit most and lists open tabs and recent pages
- Bookmark bar with folders
- Sidebar with Discord, WhatsApp, Telegram, X, Twitch, a music player and an AI assistant. Remove what you do not use, or hide the whole bar
- Mouse gestures, and a panic button (F12)
- Search with Google, DuckDuckGo, Bing, Brave Search or Startpage
- A button to make Ferrite the default browser

**Media**
- Chromecast mirroring, see [Casting](#casting)
- Pop-out video
- The light YouTube player and the full page share the time, so you can switch in the middle of a video
- YouTube Music that plays songs instead of videos and keeps playing in the background
- Snapshots of a page, and PDFs from sites or from your PC

**Blocking and privacy**
- Ad and tracker blocker with the EasyList and EasyPrivacy lists
- Pop-up blocker for clicks: when you press play, a site cannot open another site. Only a visible link that you click may do that, or a window to sign in, pay or share. A notice lets you open a blocked site anyway, or always allow it
- Your own proxy, or Tor if it runs on your PC
- Saved passwords and form data

**2FA codes**
- A built-in authenticator: scan the QR code on a page or paste the key, and click a code to copy it
- The keys are encrypted by Windows for your user, and copied codes stay out of the clipboard history
- Sync with Ferrite on your phone, directly over your Wi-Fi, encrypted and without a server

**Moving in**
- Import from Opera GX: bookmarks, history, passwords, form data, sign-ins, extensions and open tabs
- Import bookmarks from other browsers
- Chromium extensions, from an unpacked folder

**Other**
- Upload pop-up with your clipboard and newest files, showing only the kinds a page accepts
- Eight colour themes, dark mode for any page and keyboard sounds
- AI apps such as Claude Code can use the browser through MCP. Off by default. They get tabs of their own without your sign-ins, and cannot type passwords, upload files or save downloads
- Signed updates that are only installed when you say so

## Casting

Ferrite speaks the Chromecast protocol itself and mirrors a tab or the whole screen with sound. A video that is playing fills the TV, also on sites other than YouTube.

| Mode | Picture | Delay |
|---|---|---|
| Performance | 720p, 60 fps | 150 ms |
| Balanced (default) | 1080p, 60 fps, drops to 720p if the TV cannot keep up | 350 ms |
| Quality | 1080p, 60 fps, highest bitrate | 800 ms |

On a real projector with Chromecast, it showed 59 to 60 of the 60 frames sent each second in all three modes. Sound and picture were within about 12 ms of each other, measured on a simulated receiver. The TV can also play a plain video file by itself. Older Chromecasts may not manage 1080p at 60 fps, and services with copy protection, such as Netflix, will probably show a black picture.

## Android

The Android version is new, and it uses Firefox's engine (GeckoView).

- Tabs, private tabs, bookmarks, history, downloads and suggestions while you type
- uBlock Origin, installed from Mozilla with one tap
- Music keeps playing with the screen off, with controls in the notification
- 2FA codes, one tap from the address bar, with screenshots blocked
- Syncs 2FA codes with Ferrite for Windows
- Tells you about new versions

**So far it has only been tested on a virtual phone**, so expect rough edges. It is not tuned for low memory the way the Windows version is. There is no version for iPhone.

## Privacy and security

- No account, and no usage statistics are sent to the maker of Ferrite.
- On Windows, Ferrite itself only contacts `easylist.to` for the block lists and GitHub for updates, plus your TV when you cast. On Android, it contacts GitHub for updates. The sites you open, your search engine, and the engine from Microsoft or Mozilla make their own connections.
- Updates are signed. Ferrite refuses a file that does not have the right signature.
- **A trade-off you should know:** the "lean engine" saves memory by running graphics code without a sandbox of its own. You can turn it off in Settings.
- Security updates for the Windows engine come from Microsoft, with WebView2.

## Limits

- **The source code is not public**, so you cannot check these claims in the code. You can check the memory numbers in Task Manager.
- The program has no paid certificate, so Windows may warn that it does not know it.
- No free VPN, RGB lighting, mods or crypto wallet, which Opera GX does have.
- No store button for extensions, no extension buttons in the toolbar, and no screen to view saved passwords.
- The pop-up blocker does not stop everything: a site can still send the tab you are in to an advertiser that is not on the block list.
- The Balanced graphics mode uses more CPU for video than Fastest does. Pick Fastest for games and 3D pages.

## Install

**Windows:** there is nothing to install. Save `Ferrite.exe` in a folder such as Documents and open it. On Windows 10 you may have to install [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) first. Your data is kept in `%LOCALAPPDATA%\Ferrite`.

**Android:** download the APK, open it, and allow installing from that source when Android asks.

### Shortcuts on Windows

| Keys | Action |
|---|---|
| Ctrl+T, Ctrl+W, Ctrl+Shift+T | New, close and reopen a tab |
| Ctrl+Shift+N | Private tab |
| Ctrl+Space | Search tabs |
| Ctrl+Shift+1 to 4 | Workspace |
| Ctrl+Shift+B, Ctrl+Shift+S | Show or hide the bookmark bar, the sidebar |
| Ctrl+Shift+G | Limiters and hot tabs |
| Ctrl+Shift+C | Cast |
| Ctrl+Shift+P | Pop out the video |
| Ctrl+Shift+5 | Snapshot |
| Ctrl+O | Open a file |
| F12 | Panic button |
