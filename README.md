<p align="center"><img src="assets/ikarus-banner.svg" alt="IKARUS OS: A new desktop for KDE Plasma and the Steam Deck, in one glass look." width="100%"></p>

<p align="center">
<a href="https://github.com/AyeJayS47DEV/ikarus-releases/releases/latest"><img src="assets/btn-download.svg" alt="Download IKARUS" height="38"></a>
<a href="INSTALL.md"><img src="assets/btn-install.svg" alt="Install guide" height="38"></a>
<a href="CHANGELOG.md"><img src="assets/btn-changelog.svg" alt="Changelog" height="38"></a>
</p>

<p align="center"><b>A new desktop for KDE Plasma and the Steam Deck, in one glass look.</b><br>IKARUS adds a Dynamic Island, a full-screen dashboard, the Magic Dock (or a Magic Panel like KDE's), IKARUS Music and a voice assistant that runs on your own PC.</p>

<p align="center"><sub>Free to use · Closed source · KDE Plasma 6 · Signed by AyeJayS47</sub></p>

<p align="center"><sub>Made by AyeJayS47 [IKARUS Software]. All rights reserved. Closed source. <a href="LICENSE">Licence</a></sub></p>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## What IKARUS puts on your screen

<p align="center"><img src="assets/ikarus-plan.svg" alt="The parts of IKARUS on your screen: Island, Dashboard, IKARUS Music, Voice assistant, Magic Panel" width="100%"></p>

- **Island**: Music, timers and calls in one pill.
- **Dashboard**: Your day, games and PC on one page.
- **IKARUS Music**: Your library and synced lyrics.
- **Voice assistant**: Say IKARUS. It runs on your own PC.
- **Magic Panel**: A KDE-style bar you shape in Edit.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## IKARUS 2.0 is simpler, lighter and yours to shape

<p align="center"><img src="assets/ikarus-2.svg" alt="IKARUS 2.0 is simpler, lighter and yours to shape: Round or Square, Magic Panel, One Edit for everything, One addon format, A simpler Settings, Lighter and faster, A new brain and voice" width="100%"></p>

The biggest overhaul IKARUS has ever had, drawn here part by part.

- **Round or Square**: One choice in Settings › Look & sound › Shape sets every corner at once, Round or Square: the island and its keys, the Magic Dock and Panel, cards and windows.
- **Magic Panel**: Turn the Magic Dock into a glass bar styled like KDE's panel, then make it any width, put it Left, Centre or Right and drag anything anywhere in Edit.
- **One Edit for everything**: Right-click anything for the same short menu, Edit… and Remove: Edit… opens one sheet with Look, Layout and Options, and Remove can always be undone.
- **One addon format**: Buttons, Magic Panel items, widgets, plugins and looks are all one folder with one addon.json, and `ikarus-addon new button` makes a working button in a minute.
- **A simpler Settings**: Settings has 9 pages instead of 16 and 124 rows on show instead of 420, the rest wait under Advanced, and search still finds every one.
- **Lighter and faster**: The island starts 18 MB lighter, the desktop idles at 0.2 % CPU instead of 2.0 %, and 2,000 songs open in 0.05 s instead of 11.9 s, all measured.
- **A new brain and voice**: IKARUS One, a new brain on your own graphics chip, starts talking in under a second once he's warm, nothing you say leaves your PC, and IKARUS Prime is his own deep, calm voice.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Get IKARUS in 3 steps

<p align="center"><img src="assets/ikarus-steps.svg" alt="1 Download, 2 Run Setup, 3 Pick what changes" width="100%"></p>

Download **IKARUS-Setup-Public.run** from the [newest release](https://github.com/AyeJayS47DEV/ikarus-releases/releases/latest), then open **Konsole** and run:

```bash
bash ~/Downloads/IKARUS-Setup-Public.run
```

New to Linux or GitHub? The **[install guide](INSTALL.md)** goes one step at a time. After that IKARUS updates itself with one click, and your settings stay.

### What you need

- A PC with KDE Plasma 6: SteamOS on a Steam Deck (in Desktop Mode), or any other Linux with Plasma 6.
- An internet connection while Setup runs.
- About 5 GB of free space for IKARUS AI's brain and voice (about 19 GB with IKARUS+, for a PC with a 16 GB graphics card).

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## What it changes

Setup asks first. Every part starts ticked; untick one and IKARUS leaves it exactly as it is. The 12 parts:

- Desktop theme: colours, glass Plasma theme, window frames, icons, cursor, fonts, sounds
- Desktop layout: panels, dock, the IKARUS clock and the wallpaper (replaces your current layout)
- Window effects: liquid glass, animations and window rules (KWin)
- Lock screen, login screen (SDDM) and splash screen
- Keyboard shortcuts (replaces your KDE shortcuts; IKARUS's own keys work either way)
- KDE app settings: Dolphin, Spectacle, Kate, Okular, power saving
- Terminal: IKARUS Konsole look and .bashrc (replaces your .bashrc)
- Spotify: IKARUS Music glass theme + Spicetify plugins (replaces your Spicetify setup)
- Discord (Vesktop, Vencord, Equicord): the IKARUS theme (your plugins, themes and settings stay)
- Firefox: IKARUS glass look and low-memory settings
- Prism Launcher: the IKARUS theme (Adwaita in black, on glass)
- Gaming Mode: Decky plugins, Decky settings and the IKARUS Steam theme

**Going back, after the install**

- Every feature has its own switch, and **Settings › System › Modules** lists them all in one place.
- Every Settings page has **Reset to default**, and every option a **Default** key.
- Turn on **Keep restore points** (Settings › System › Restore) and IKARUS keeps dated copies of its settings: open one to see what changed, then Restore.
- If an update can't start, IKARUS puts the version before back by itself and tells you once.

## Before you install

> [!NOTE]
> - IKARUS changes how KDE Plasma looks and works, and a few parts replace your own setup (they say “replaces”). Setup asks “What may IKARUS change?” first.
> - It is made for KDE Plasma 6. GNOME and other desktops are not supported.
> - To take IKARUS off again: Settings › System › Updates › Uninstall IKARUS, or run Setup and pick Uninstall (or `ikarus-uninstall` in a terminal). It shows what goes first; your games and your own files stay. To keep part of your desktop as it is, untick it in Setup.
> - Download IKARUS only from this page. Official builds are signed by AyeJayS47, and Setup labels anything else “unofficial / modified build”.
> - Start Setup with `bash IKARUS-Setup-Public.run` in Konsole. Double-clicking it or “Open with Konsole” does nothing.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## What's new in IKARUS 2.0

**IKARUS 2.0 is simpler, lighter and yours to shape: Round or Square, a Magic Panel, right-click › Edit… for everything, Settings in 9 pages instead of 16, background programs at 149 MB instead of 212 MB, and a new brain and voice on your PC.**

- **Welcome to IKARUS 2.0**: the first time IKARUS starts after an upgrade from any older version (1.0 or later), a full-screen IKARUS Glass welcome says which version you came from and shows …
- **Drag anything onto the Magic Dock**: an app, a folder, a file, a web link or a Flatpak app's id, from Dolphin, Firefox or the desktop …
- **IKARUS Calendar**: a new IKARUS app. The island card has a Calendar tab (Yesterday · Today · Tomorrow, today marked), the dashboard a Calendar page (the month, the day's agenda, Add and …
- **Make the dashboard yours**: in Edit every card has a Style key — a glass tint, its scale (or pinch it / Ctrl + scroll) and a Compact look …
- **Liquid glass on / off**: one switch in Settings › System (also in System › Modules). Off draws your theme's own colours solid everywhere …
- Tap any word in the lyrics and the song jumps right to that word — on the desktop, the dashboard, IKARUS Music, the fullscreen lyrics and the island card (tapping beside …
- Notification stacks (off until you switch them on in Settings › Notifications): several from one app pile up behind the newest on the island …
- **IKARUS Music shows what every song really is**: a small tag on each song and on Now playing — MP3 320, AAC 256, FLAC 24/96 and so on (point at it for the full line: bits, sample rate, channels, bitrate)

Every change in every version is in the **[changelog](CHANGELOG.md)**.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## The IKARUS Store

Buttons, Magic Panel items, widgets, plugins and looks. Install them in **IKARUS Settings › IKARUS Store › Store**: one key installs, updates or removes, with an Undo.

| | Name | What it does |
|---|---|---|
| <img src="assets/store/button-hello-button.svg" alt="" width="132"> | **Stopwatch**<br><sub>Button</sub> | A round key that starts a stopwatch with one tap and says how long it ran with the next. |
| <img src="assets/store/panel_item-activity.svg" alt="" width="132"> | **Current activity**<br><sub>Magic Panel item</sub> | What you are doing now on the Magic Panel: the game, a call, the song or the app in front. |
| <img src="assets/store/panel_item-album-scroll.svg" alt="" width="132"> | **Album scroll**<br><sub>Magic Panel item</sub> | Your albums as covers in the Magic Dock&#x27;s carousel. A click plays one in IKARUS Music; rest on a cover to pick a song. |
| <img src="assets/store/panel_item-claude-code.svg" alt="" width="132"> | **Claude Code**<br><sub>Magic Panel item</sub> | Your Claude Code sessions, working or waiting, and your usage at a glance. A click opens the Now tab of the Hub. |
| <img src="assets/store/panel_item-lyrics-line.svg" alt="" width="132"> | **Lyrics line**<br><sub>Magic Panel item</sub> | The line being sung on the Magic Panel, filling as it is sung. It reads the same lyrics as the desktop lyrics. |
| <img src="assets/store/panel_item-net-speed.svg" alt="" width="132"> | **Network speed**<br><sub>Magic Panel item</sub> | Your download and upload speed right now with a line of the last minute, read from this PC&#x27;s own counters. |
| <img src="assets/store/panel_item-next-event.svg" alt="" width="132"> | **Next event**<br><sub>Magic Panel item</sub> | A countdown to the next event in IKARUS Calendar, on the Magic Panel, the dock, the island or Home. |
| <img src="assets/store/panel_item-now-playing.svg" alt="" width="132"> | **Now playing**<br><sub>Magic Panel item</sub> | The song&#x27;s cover and title on the Magic Panel, with play, pause and skip. |
| <img src="assets/store/panel_item-orb.svg" alt="" width="132"> | **IKARUS orb**<br><sub>Magic Panel item</sub> | The orb as a key. It shows when IKARUS listens, thinks or speaks, and a click talks to him. |
| <img src="assets/store/panel_item-system-monitor.svg" alt="" width="132"> | **System rings**<br><sub>Magic Panel item</sub> | How busy the processor, the memory and the graphics chip are, as small rings with their numbers. |
| <img src="assets/store/panel_item-vinyl.svg" alt="" width="132"> | **Spinning vinyl**<br><sub>Magic Panel item</sub> | The song&#x27;s cover as a record that turns while music plays. A click plays or pauses. |
| <img src="assets/store/plugin-eye-breaks.svg" alt="" width="132"> | **Eye breaks**<br><sub>Plugin</sub> | Every 20 minutes the island asks you to look far away for 20 seconds, and it waits while you play a game. |

Everything in the store, and how to send in your own: [AyeJayS47DEV/ikarus-store](https://github.com/AyeJayS47DEV/ikarus-store).

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Questions

<details><summary><b>Is IKARUS free?</b></summary>

Yes. The official build is free to use. It is not open source: all rights reserved.

</details>
<details><summary><b>Which PCs does it run on?</b></summary>

Any PC with KDE Plasma 6, on SteamOS or another Linux; it is made on a Steam Deck. GNOME and other desktops are not supported.

</details>
<details><summary><b>Does what I say leave my PC?</b></summary>

Not with the brain on your PC: IKARUS One runs on your own graphics chip and nothing you say leaves your PC. IKARUS Online is your choice, and **Private mode** (Settings › IKARUS AI) keeps everything on the PC.

</details>
<details><summary><b>Does IKARUS phone home?</b></summary>

Updates ask GitHub for new releases with no install id and no personal data. You can switch checking off in Settings › System › Updates. Weather, covers and web search send only what they need.

</details>
<details><summary><b>What if an update goes wrong?</b></summary>

If the island can't start after an update, IKARUS puts the version before back by itself and tells you once. Updates keep your settings.

</details>
<details><summary><b>Can I undo it?</b></summary>

Before you install: untick any part in Setup and it stays yours. Afterwards: switch any feature off in Settings › System › Modules, or use Reset to default. To remove IKARUS completely: Settings › System › Updates › Uninstall IKARUS, or run Setup and pick Uninstall. It shows what goes first; your games and your own files stay.

</details>
<details><summary><b>Is my download the real one?</b></summary>

Official builds are signed by AyeJayS47. Setup checks the signature and labels anything else “unofficial / modified build”.

</details>
<details><summary><b>Can I make my own buttons or widgets?</b></summary>

Yes. Every addon is one folder with one addon.json, `ikarus-addon new button` makes a working button in a minute, and `ikarus-addon check` says what's wrong in plain words.

</details>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Every feature

<p align="center"><img src="assets/ikarus-features.svg" alt="What's in IKARUS" width="100%"></p>

Every feature has its own switch in IKARUS Settings. Open an area to see what is in it:

<details><summary><b>Island</b> (35 features)</summary>

- **Island**: The glass pill at the top of the screen: size, place, screen, auto-hide, pin
- **Small island**: Clock, now playing, the lyric line, status faces, widgets, spinning vinyl
- **Big card**: Player, quick keys, tabs and tiles
- **Live cards**: Timers, calls, downloads … live on the small island
- **Search orb**: Round search key beside the island; morphs into Spotlight
- **Slime keys**: Drag the pin or the search key into the island: it melts in and the island gets longer; drag it out again
- **Morph**: The shared morph system: springs, shapes, the goo between windows, pressure; the pill stretching into notifications, peeks and the card, and the dashboard growing out of it
- **Keys**: Every floating key can be dragged to a screen corner, beside the island, into it or onto the Magic Dock, and resized in edit mode. Plugins can add keys
- **Mic key**: A mute key over your apps, with a red slash when muted. Drag it to any corner, beside the island, into it or onto the Magic Dock
- **Pause everything key**: One tap pauses what's playing, quiets alarm sounds, rests the live wallpapers and stops pop-ups for a while. Tap again, or let the time run out, and everything comes back
- **Talk to IKARUS key**: A round key with the IKARUS wing that you click to talk to IKARUS, or hold while you talk. Drag it to any corner, beside the island or anywhere
- **Per-app rules**: Choose per app: never pop up, quiet pop-ups or always pop up, and keep the island away while you use it
- **Quick note**: A Note key on the card's Now tab: one line, then a sticky on your desktop or into your notes
- **Full-screen alarm**: A timer or alarm that ends takes the whole screen with Snooze and Stop. Never over a game or a call
- **Sound quick switch**: Lists this PC and your Bluetooth headphones and speakers on the card. One tap moves the sound there
- **Liquid charging**: While charging, the battery on the island fills like a liquid
- **Charging wave**: Plug in: the island turns into a green liquid wave filling up to your battery %, for a moment
- **Second activity**: With two live things at once (music and a timer …), the second shows as a small circle beside the island. Tap it to swap them
- **Shortcut cheat sheet**: Hold Ctrl + Alt and tap / to see every IKARUS shortcut on one glass sheet. Let go to close it
- **IKARUS Spotlight**: Alt + Space: apps, files, maths, ask IKARUS (the search engine)
- **Claude usage**: Claude Code usage face + the card's Claude button
- **Music**: MPRIS players: pill face, full controls, album art
- **Lyrics**: Synced lyrics from lrclib.net for the lyrics face
- **Volume OSD**: Peek on volume changes
- **Battery**: Charge ring and plug/unplug peeks
- **Notifications**: Mirror notifications as peeks
- **Network**: Connectivity chip and peeks
- **Bluetooth**: Connected device chip and peeks
- **Weather**: Weather tile in the expanded card
- **System stats**: CPU and RAM readout while expanded
- **Quick toggles**: Mute, mic, talk, screenshot, lock
- **Smart notifications**: Steam game started, Minecraft world loaded
- **Calls**: Call mode on the island; a call muffles or pauses the music
- **Capture on the island**: Screenshot a region, window or screen and record from the card's Now tab, then crop, draw, point and blur
- **Send to phone**: One tap on the card's Phone tab sends the clipboard, a link or the last screenshot. Continue moves the song or video to the phone

</details>
<details><summary><b>Dashboard</b> (11 features)</summary>

- **Dashboard**: The full-screen glass home: size, place, look, 3D cards, edit mode
- **Home layouts**: Orb first, Tight bento or Big hero
- **Make it yours**: Make your own tabs and text or image cards, set each one's tint, scale and look, and choose what shows where. All from the dashboard's Edit
- **Vision look**: The dashboard as floating glass, with the page rail floating beside the content
- **Feeds**: Headlines from RSS / Atom feeds on Home
- **IKARUS panel**: The AI panel: chat with IKARUS One, IKARUS+ or IKARUS Online
- **Wallpapers**: Your wallpapers, Wallpaper Engine videos, get more
- **Shopping**: Carts and wishlists with prices. IKARUS can find things for you
- **Connect**: Phone, nearby sharing, Syncthing, NAS, smart home
- **System page**: This device, batteries, storage, care, benchmark
- **Calendar page**: The dashboard's Calendar: the month, the day's agenda, add and edit events

</details>
<details><summary><b>Music</b> (9 features)</summary>

- **IKARUS Music**: Your music library, played inside the island (the dashboard's Music page)
- **Equaliser**: A preset + 5 bands for IKARUS Music, or for every app (Spotify too)
- **Sound versions**: Hear a song another way while it plays: slowed + reverb, sped up, muffled, underwater, rainy night, echo, 8D or your own mix, in IKARUS Music or in every app (Spotify too)
- **Song info**: Audio type and quality on every song, the true-quality check and MusicBrainz info. Your files' own tags come first
- **Spotify playlists**: Your Spotify playlists inside IKARUS Music's Collections (read-only, cached, nothing polls)
- **Records and discs**: Vinyl and CDs you can scratch, with shine and tilt
- **Synced lyrics**: One IKARUS look on the desktop, dashboard, IKARUS Music, card, pill and lock screen, with a now-playing card beside the big lyrics
- **Feel**: Analog / Smooth / Plain volume, song bars and scrolling
- **Smart speakers**: Pebble V3: IKARUS tuning + auto-switch

</details>
<details><summary><b>Games</b> (19 features)</summary>

- **Games**: Every game you own from Steam, GOG, Epic and modpacks
- **Games shelf**: Cases on a glass shelf, the IKARUS player and its sliding door
- **Case facts**: Recently played first, size + drive, controller support, achievements
- **Cases and discs as objects**: Wear, shrink-wrap, holograms, booklets, scratches, a drawer
- **Organised shelves**: By drive, series, colour, A – Z, smart shelves, boards, backlog
- **More inside the cases**: Time to beat, age box, room to install, genres, updates, runner, saves + mods
- **Playing a disc**: Continue where you left off, the launch sleeve, the player's lights, shake the shelf, “I have … time”, boot text
- **Play history + stats**: A 12-week ring on each disc, your rating, milestone stamps, Stats with a play calendar, a year poster and library export
- **Sharing the shelf**: A photo of the shelf, a card for one case: pictures in Pictures › IKARUS, nothing is sent
- **Make the shelf yours**: Another cover from this PC, shelf themes (wood, metal, neon, arcade)
- **Controller + easy reading**: The D-pad walks the shelf, button hints, big text + high contrast
- **Gaming Mode hand-off**: One tap or “IKARUS, back to Gaming Mode”. Your song and open apps are kept, and the desktop asks “Pick up where you left off?”
- **Quiet update window**: Steam's downloads only at a time you set or on the charger, never during a game (desktop + Gaming Mode)
- **Session summary**: When a game exits: how long you played, today's session count, achievements gained and the average fps if MangoHud logged it
- **Game HUD**: The island's game card shows FPS, frame time, temperature and watts from MangoHud's log or the chip's sensors. They're read only while the card shows
- **Per-game power profiles**: Each game can keep its own power limit, GPU level, resting wallpapers and Focus. They're set when it starts and put back when it ends
- **Controller quick menu**: Hold a controller's Guide button for 8 quick keys in a ring. Aim with the stick and let go
- **Save backups**: Your game saves are backed up after every session with Ludusavi (a free app). A game's page can restore yesterday's save
- **Shelf on your phone**: A read-only page of your shelf for a phone on your Wi-Fi, on a secret link that works only on your network. Open it from Shelf ▾ › On my phone…

</details>
<details><summary><b>IKARUS AI</b> (14 features)</summary>

- **IKARUS AI**: IKARUS One / IKARUS+ / Online brain, private mode and the one all-off switch
- **Wake word**: Say “IKARUS, …” to talk. It listens with a light mic check only
- **Hearing you**: Live speech-to-text, smart end of turn, talking over him
- **IKARUS voice**: Answers out loud in his own voice: IKARUS Prime, cold, metallic and calm
- **The orb**: The island becomes a liquid glass sphere while IKARUS talks
- **Answer cards**: Weather, timers, notes … as small cards next to an answer
- **Search my notes**: “What did I write about …?” over notes, stickies and Obsidian vaults
- **Brain vault**: IKARUS's memory as notes you can read and edit in Obsidian. If it isn't in the vault, IKARUS doesn't know it
- **Think boost**: The GPU runs flat out while IKARUS answers
- **Clip that**: “IKARUS clip that” saves the last minutes of a game from Steam's background recording
- **Easter eggs**: Self-destruct, protocol 47, the pod bay doors …
- **IKARUS Remote**: Talk or type to IKARUS from your phone or TV, with his answers, the music and the volume, on your own network. Each device pairs once with a code
- **Home network check**: Ask “what's on my network?”, “any new devices?” or “is my TV online?”. Only your own home network, from what this PC already sees. Name a device by saying “that's my TV”
- **Git for your projects**: “What changed in IKARUS today?”, “git status”, “summarise the last commits”. Pull, push, commit and switch ask you first, and nothing is ever forced

</details>
<details><summary><b>Notifications</b> (5 features)</summary>

- **Notification pop-ups**: On the island: who, how long, private, translated, quiet
- **Reply from the island**: Phone messages through KDE Connect, from the island or the dashboard
- **Message cards**: A chat message opens the island into a card: their picture, what they said, Reply and Open (Discord now)
- **Messages**: Every chat from your notifications in one place, answered from the dashboard
- **Island Messages**: WhatsApp and Snapchat replies through their web apps (off by default)

</details>
<details><summary><b>Your day</b> (7 features)</summary>

- **Welcome back**: When you come back: where you were with one tap to pick it up, what came in, the weather and your day, and IKARUS says it
- **Remember my day**: Apps and games you used (this PC only, 30 days)
- **Scenes**: One tap or one phrase sets several things; off puts them back
- **Automations**: When → if → do rules for away, back, games, battery, time, songs and apps, with no AI needed. Every rule starts off
- **IKARUS Calendar**: Events, repeats, reminders and holidays on the card's Calendar tab, the dashboard's Calendar page and widgets. IKARUS can add events for you
- **Copied on your phone**: A peek when what you copied on the phone arrives here (KDE Connect's clipboard sync)
- **Weather alerts**: Rain within the hour, storms, snow, strong wind, frost or heat show as an island peek, from the forecast it already reads

</details>
<details><summary><b>Desktop</b> (13 features)</summary>

- **Magic Dock**: Your apps along the bottom of the screen
- **Sticky notes**: Notes and pinned pictures on your desktop
- **Desktop vinyl player**: The song playing now spins on a record player you can put anywhere. Drop a song from IKARUS Music on it to play it, tap it to pause
- **IKARUS orb on the desktop**: The orb sits where you put it; tap it to talk, it rests on a still frame
- **Desktop widgets**: A slanted pixel clock, the weather and the song playing now on the desktop, each on the display you pick
- **Lock screen**: The turntable, summary and lyrics over your lock screen
- **Edit**: Right-click a key, an app on the Magic Dock, the dock, the island or a card › Edit…: its own tint and Shape (a key its size too), for that one, all like it or everything
- **Look and feel**: Icons, motion and liquid pressure buttons
- **Themes + day / night**: IKARUS Light Glass, Dark Glass, Full Black + one Global tint; a sun / moon switch swaps Light and Dark Glass
- **UI sounds**: Soft IKARUS sounds for opens, pages, toggles
- **Shortcuts**: Every IKARUS key, rebindable
- **Window places**: Each set of screens keeps its own window places. They come back by themselves on dock or undock, or a scene puts them back
- **Windows back on dock**: When you dock, each app window goes back onto the monitor it was on, in the same place and size

</details>
<details><summary><b>System</b> (26 features)</summary>

- **Lockdown**: The desktop looks normal; the first touch locks the screen and tells your phone
- **Heat guard**: At 95 °C the chip's power goes down a step, before the PC gets hot enough to switch off
- **Battery charge limit**: Stop charging at 80 or 90 % (Steam Deck)
- **Cool mode**: Wallpapers rest, background work waits; by hand, on battery or when hot
- **Freshen Steam**: Reloads Steam's hidden screens when they've grown big
- **Chronos**: IKARUS knows if you're coding, gaming, rendering or chilling. After a long stretch without a break it says so once, and games and renders get full power
- **Room lights follow you**: Cyan while you code, warm amber when you chill, a red pulse for an alert. Needs lights in Settings › Connect
- **Liquid glass**: IKARUS Glass on every surface and app. When off, the theme's colours are solid everywhere and the desktop's glass effect is off, which is faster
- **Updates**: New IKARUS versions from its GitHub page, every hour; What's new
- **Tours**: Welcome after installing, What's new once after each update, and the Grand Tour of everything. Replay any of them from System › Help
- **Arrival intro**: IKARUS flies out of the boot screen into the island
- **Plugins**: Add-ons anyone can make, like Home cards, live cards and Spotlight results. Each stays off until you switch it on
- **Widgets**: Widgets anyone can make for the Magic Dock, the island and Home: the Widget Store, the installer and the edit library's previews
- **Bug reports + ideas**: Report a bug or ask for a feature. You see every word before it goes
- **Count me in**: An anonymous count of IKARUS PCs that sends a random number and the version a few times a day. Off until you say yes
- **Safe mode**: After 2 island crashes in a row it starts without plugins and widgets and says which one was loading
- **Restore points**: Dated copies of IKARUS's settings, like Yesterday 21:40. See what changed, restore one or delete it
- **Volume per app**: A slider for every app playing sound: the Control Centre card and the island card's mixer key
- **Sound outputs**: Each output keeps its own volume, and new headphones play at once with an Undo
- **Battery forecast**: How long the charge lasts, and which app drains it most
- **Charge-limit reminder**: Docked all day at 100 %: the island suggests 80 %
- **Display presets**: Switch to Desk, TV or Deck only with one tap. Press Keep, or it goes back by itself
- **Clean-up by itself**: The safe clean every week or month + how much space IKARUS has saved
- **Plasma's own switches**: KDE's own shake to find the pointer, colour filters, push to talk and auto-brightness, right in IKARUS Settings
- **Accessibility**: Larger text, reduced transparency, high contrast, outlined text, bigger touch targets and text labels on icon keys, on every IKARUS surface
- **IKARUS Connect**: IKARUS drives Prism, Lutris, RetroArch, OBS, Obsidian, qBittorrent, Jellyfin and Immich by name, and can share a game with friends. Only the apps this PC has show up

</details>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

<p align="center"><img src="assets/ikarus-numbers.svg" alt="IKARUS 2.0 by the numbers" width="100%"></p>

<details><summary>The numbers as text</summary>

- **256,763** lines of code written for IKARUS
- **141** features, each with its own switch
- **358** options, every one with Default
- **35** modules
- **13** UIs in one IKARUS Glass look
- **57** UI sounds
- **12** things IKARUS AI can do for you
- **380 MB** unpacked, everything included
- **0.32 s** for the encrypted code to start (measured)

Counted from IKARUS's own files when the installer was built on 29 Nov 2026. Nothing is typed by hand.

**Measured, before and after**

- A Settings change that doesn't touch the look, time on the island: **96 → 0.5 ms**
- A theme or day / night change, before the redraw: **96 → 0.43 ms**
- The island, start to its first frame (a test island): **650 → 548 ms**
- The island's first start after an install or update: **643 → 353 ms**
- Preparing the island's look at start: **20.5 → 3.2 ms**
- 20 settings saves in a row, time on the island: **17.8 → 0.13 ms**

</details>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Get help

<p align="center"><a href="https://github.com/AyeJayS47DEV/ikarus-releases/issues/new?template=bug.yml"><img src="assets/btn-bug.svg" alt="Report a bug" height="38"></a><a href="https://github.com/AyeJayS47DEV/ikarus-releases/issues/new?template=idea.yml"><img src="assets/btn-feature.svg" alt="Request a feature" height="38"></a></p>

**From IKARUS (easiest):** the dashboard › **Help** › **Report a bug** or **Request a feature** (or IKARUS Settings › System › Help). IKARUS fills the form in for you, takes your personal details out, and shows you every word before it goes.

**From here:** the [bug form](https://github.com/AyeJayS47DEV/ikarus-releases/issues/new?template=bug.yml) or the [feature request form](https://github.com/AyeJayS47DEV/ikarus-releases/issues/new?template=idea.yml). Bugs get the **bug** label and ideas the **feature request** label.

Stuck on the install? The [install guide](INSTALL.md) has every step.

## Licence

> [!NOTE]
> IKARUS is proprietary software: **Copyright (c) 2026 AyeJayS47 [IKARUS Software]. All rights reserved.** It is closed source. The public build's code is encrypted and bound to its licence. You may install and use the official build under the [EULA](LICENSE) that comes with it; you may not copy, rebrand, redistribute, decompile or feed its code to AI tools. Official builds are signed by AyeJayS47.

Parts from other projects keep their own licences and credits:

- IKARUS Island is built on Lost Island by Marco Zorn (MIT)
- kwin-effects-glass (GPL-3.0)
- whisper.cpp (MIT)
- Breeze / KDE (GPL / LGPL)
- Phosphor icons (MIT)
- Ollama, Piper, Kokoro, sherpa-onnx, onnxruntime — each under its own licence

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

<p align="center"><sub>IKARUS · made by AyeJayS47 [IKARUS Software]</sub></p>
