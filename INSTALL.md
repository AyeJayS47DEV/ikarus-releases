<p align="center"><img src="assets/head-install.svg" alt="Install IKARUS" width="100%"></p>

# Installing IKARUS

You need a PC with **KDE Plasma 6** — a **Steam Deck** (in Desktop Mode) is perfect — and an internet connection. Most of the wait is IKARUS AI downloading its brain and voice.

## 1. On a Steam Deck: go to Desktop Mode

Press the **Steam** button › **Power** › **Switch to Desktop**. (On any other KDE Plasma PC, skip this.)

## 2. Download IKARUS

Open the [newest release](https://github.com/AyeJayS47DEV/ikarus-releases/releases/latest) and click **IKARUS-Setup-Public.run** under *Assets*. It goes to your **Downloads** folder.

## 3. Start Setup

Open **Konsole** (the terminal: search for it in the app menu), type this and press **Enter**:

```
bash ~/Downloads/IKARUS-Setup-Public.run
```

(Double-clicking the file or *Open with Konsole* does nothing — the line above is the way in.)

## 4. Follow Setup

1. **Licence** — read it, then **I agree**.
2. **What may IKARUS change?** — everything is ticked. Untick anything you want to keep exactly as it is (your look, your dock, your lock screen …).
3. **Apps** — the apps IKARUS themes, from Flathub, for your user only. Untick any you don't want.
4. **Install** — then wait. IKARUS AI downloads its brain and voice (about 6 GB) in the background.

## 5. First start

IKARUS flies out of the boot screen into the **island** at the top of your screen, and a short **Welcome tour** shows you around (**Skip** or **Esc** ends it). The four things to know:

- **The island** (top of the screen): click it; scroll on it for your apps.
- **The Magic Dock:** **Ctrl + Alt + X**, or push the pointer against the bottom edge.
- **The dashboard:** **Ctrl + Alt + Z**.
- **IKARUS, your assistant:** say **“IKARUS”** and ask — or press **Ctrl + Alt + S**.

## Updates

IKARUS checks for new versions by itself and tells you. **IKARUS Settings › System › Updates › Update now** installs it — your settings, memories and choices stay. What changed is in **What's new** and in the [changelog](CHANGELOG.md).

## Going back

Setup's **What may IKARUS change?** screen is the way to keep a part of your desktop exactly as it is. After the install:

- Every feature has its own switch, and **Settings › System › Modules** lists them all in one place.
- Every Settings page has **Reset to default**, and every option a **Default** key.
- Turn on **Keep restore points** (Settings › System › Restore) and IKARUS keeps dated copies of its settings: open one to see what changed, then Restore.
- If an update can't start, IKARUS puts the version before back by itself and tells you once.

## Is it safe?

Every official IKARUS is **signed by AyeJayS47**. Setup checks the signature and marks anything else “unofficial / modified build”. Only download IKARUS from this page.

## Something wrong?

In IKARUS: the dashboard › **Help** › **Report a bug** (or IKARUS Settings › System › Help). It writes the report for you, takes your personal details out, and shows you every word before it goes. If IKARUS won't start, use the [bug form](https://github.com/AyeJayS47DEV/ikarus-releases/issues/new?template=bug.yml) here instead.

*IKARUS · made by AyeJayS47 [IKARUS Software]*
