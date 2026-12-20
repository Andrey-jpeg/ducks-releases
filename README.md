# Ducks

*/dɑks/ (or /dɑːks/) in American English, /dɒks/ in British English: said like "docs".*

Ducks is a word processor for macOS and Windows. It is written in Rust on [GPUI](https://gpui.rs), the UI framework behind the Zed editor, and it opens and saves .docx, .odt, Markdown and plain text.

- **Grammar checking in Danish**, by a model that runs on your own computer.
- **Spelling** in US English, UK English and Danish.
- **Offline**: your documents never leave your computer. The only thing Ducks fetches is the list of new versions, so it can update itself.

Ducks is in a closed alpha. Expect rough edges, and keep a copy of anything important.

## Requirements

- macOS 11 or later on Apple silicon (M1 or newer), or Windows 10 or 11 (64-bit).
- 8 GB of memory.
- About 300 MB of disk space.

## Install on macOS

1. Download [ducks-osx-Setup.pkg](https://github.com/Andrey-jpeg/ducks-releases/releases/latest/download/ducks-osx-Setup.pkg) and open it.
2. macOS says it can't check the installer, because Ducks is not signed by Apple yet. Click **Done**, open **System Settings ▸ Privacy & Security**, scroll down and click **Open Anyway** next to the message about Ducks. Then open the installer again and follow it.
3. Ducks is now in your Applications folder. The first time you open it, macOS may ask once more: use **Open Anyway** again.

Prefer no installer? Download [ducks-osx-Portable.zip](https://github.com/Andrey-jpeg/ducks-releases/releases/latest/download/ducks-osx-Portable.zip), unzip it and move Ducks to Applications. It updates itself in the same way.

## Install on Windows

1. Download [ducks-win-Setup.exe](https://github.com/Andrey-jpeg/ducks-releases/releases/latest/download/ducks-win-Setup.exe) and run it.
2. Windows SmartScreen warns about an unrecognised app, because Ducks is not signed yet. Click **More info**, then **Run anyway**.
3. Ducks installs for your user only (no administrator rights needed), adds itself to the Start menu and opens.

To remove it, use **Settings ▸ Apps ▸ Installed apps ▸ Ducks ▸ Uninstall**.

## Updates

Ducks checks for a new version when it starts and once a day, and downloads it in the background. When it is ready, Ducks tells you; the update installs when you quit, or straight away with **Restart Now**. You can check yourself with **Check for Updates…** in the Ducks menu (macOS) or the ☰ menu (Windows), and turn the automatic checks off there too.

Every update is signed, and Ducks refuses one whose signature doesn't match.
