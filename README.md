# RadUo
<p align="center">
<img width="128" height="128" alt="raduo-256" src="https://github.com/user-attachments/assets/e3a3e1e7-a28a-4664-968e-f2eb12ebd155" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/66c45bff-a39b-4052-8557-a0c00effcf13">
    <img width="420" alt="RadUo" src="https://github.com/user-attachments/assets/66c45bff-a39b-4052-8557-a0c00effcf13">
  </picture>
</p>


<p align="center">
  <b>RadUo is a desktop internet radio player with song recognition and a
  saved-song playlist. Browse thousands of stations, find out what song is
  playing, save it, and play or download it later.</b>
</p>
<p align="center">
  <a href="https://github.com/ismailallali/RadUo-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/ismailallali/RadUo-releases?style=for-the-badge&label=DOWNLOAD&logo=github&color=2ea44f" alt="Download">
  </a>
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-20bbe4?style=for-the-badge" alt="Platform">
  <a href="https://github.com/ismailallali/RadUo-releases/releases/latest">
    <img src="https://img.shields.io/github/downloads/ismailallali/RadUo-releases/total?style=for-the-badge&color=bf0fff" alt="Downloads">
  </a>
</p>



<img width="1086" height="811" alt="Screenshot From 2026-12-03 17-54-42" src="https://github.com/user-attachments/assets/3b86931b-ae45-48d5-9ecb-1f1be996f570" />

<img width="1089" height="813" alt="Screenshot From 2026-12-03 18-14-11" src="https://github.com/user-attachments/assets/1f5c6ce0-bf5c-48a2-8c0a-064534aee5ed" />


<img width="1085" height="713" alt="Screenshot From 2026-12-03 17-59-40" src="https://github.com/user-attachments/assets/3b0da7ae-c771-406c-a2ad-fd798fe75fab" />



## Features

- **Internet radio**: browse stations from the community
  [Radio Browser](https://www.radio-browser.info/) directory by country,
  language or popularity. Keep favorites, jump back to recent stations from the
  dock, and add your own stations.
- **Song recognition**: identify the song playing on a station with AudD or
  ACRCloud. You use your own account token, which is stored on your computer.
- **Saved songs**: save songs into a playlist with folders, then play them
  later through the built-in music engine (powered by yt-dlp, with YouTube
  Music, YouTube and SoundCloud as sources).
- **Downloads**: keep a saved song as an m4a or MP3 file, tagged with artist
  and title.
- **Album covers** for saved songs, fetched after a song has been played or
  downloaded.
- Sleep timer, compact mode and accent color themes.
- Optional update checks, and export/import of your data.
  
<img width="1086" height="811" alt="Screenshot From 2026-12-03 17-56-04" src="https://github.com/user-attachments/assets/bcdae01a-4566-4514-b172-236a16732cf8" />


## Download

Get the latest version from the
[Releases page](https://github.com/ismailallali/RadUo/releases/latest).

| System | File | How to install |
| --- | --- | --- |
| Windows 10+ (x64) | `RadUo-Setup-<version>-x64.exe` | Double-click the installer and follow the prompts |
| Windows 10+ (x86, 32-bit) | `RadUo-Setup-<version>-x86.exe` | Double-click the installer and follow the prompts |
| Ubuntu 22.04+ (x86_64) | `raduo_<version>_amd64.deb` | `sudo apt install ./raduo_<version>_amd64.deb` |
| Other Linux (x86_64) | `RadUo-<version>-x86_64.AppImage` | `chmod +x` the file, then run it |

Each release includes a `SHA256SUMS` file. To verify a download on Linux:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

The packages include the music engine. You can update it later in
**Settings > Music**.

## Setting up song recognition

To use song recognition, create an account with AudD or ACRCloud, then paste
your token in **Settings > Song detection**. The page for each provider explains
where to find it. Tokens stay on your computer and are not included when you
export your data.

## Where your data is stored

RadUo keeps its database in the Qt `AppDataLocation` folder, normally
`~/.local/share/RadUo/raduo.db`. Set the `RADUO_DB_PATH` environment variable to
use a different database file.

Album covers are saved as JPEG files in the `covers/` folder next to the
database. They are looked up only for saved songs, after successful playback or
a download. You can turn online cover lookups off in **Settings > Music**.

<img width="1093" height="812" alt="Screenshot From 2026-12-03 18-07-36" src="https://github.com/user-attachments/assets/2177c727-a648-4dbd-9551-ce4d6f4e7f7b" />


## Privacy

RadUo has no account and no analytics. It contacts these services only when the
matching feature is used:



- **Radio Browser** for station lists and search.
- **Your chosen recognition provider** (AudD or ACRCloud) when you identify a
  song. A short audio sample of the stream is sent for matching.
- **YouTube Music, YouTube or SoundCloud** (through yt-dlp) when you play or
  download a saved song.
- **Album cover sources**, when cover lookups are enabled.
- **github.com**, to check for new RadUo versions. No personal data is sent, and
  you can turn it off in **Settings > About**.

## Legal

RadUo does not host or distribute any audio. Saved-song playback and downloads
fetch audio from third-party services through yt-dlp. You are responsible for
following those services' terms and the copyright law where you live.
