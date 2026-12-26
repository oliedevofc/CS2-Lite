# Project Branch: CS2 Lite Edition

**English** | [Português](README.pt-BR.md)

A light engine for Counter-Strike 2 style matches on modest PCs. A fan project, still in testing. The game itself is in Brazilian Portuguese.

![Main menu](imagens/menu.jpg)

## What it has

- Matches against bots: competitive, short and deathmatch
- Bots that chat and follow the calls you type
- 19 CS2 maps; you choose which ones to install
- Online matches with a room code, straight from one PC to the other, and LAN matches. Bots fill the empty places
- Voice chat between the players of a match
- Team select, match intro and buy menu with 3D agents
- Friends list with friend codes and invites
- Levels and XP, cases, skins, stickers and charms saved to your account
- A launcher that opens straight into a map, sets the video options, checks and repairs the program
- A light rendering path for weak PCs (**PC fraco** in the launcher)
- Updates itself from the launcher and from the game's menu

From version 26.12.26 on, the game asks for a Discord login to open. Only the first login needs the internet; after it you can play against bots and on LAN offline.

| | |
|---|---|
| ![Play panel](imagens/play.jpg) | ![Loadout](imagens/loadout.jpg) |
| ![Team select](imagens/team_select.jpg) | ![Match intro](imagens/intro.jpg) |
| ![Buy menu](imagens/buy_menu.jpg) | ![Inferno](imagens/inferno.jpg) |

![Anubis](imagens/anubis.jpg)

*Game screenshots: version 22.12.26.*

## Download

1. Install **Counter-Strike 2** from Steam (it is free). Its files are not changed.
2. Get the zip from [**Releases**](https://github.com/oliedevofc/CS2-Lite/releases) and extract all of it to a folder of your own, on a drive with 40 GB free.
3. Open `CS2 Lite.exe`. On a weak PC, turn on **PC fraco** in **Vídeo** first. Click **MONTAR** (build) and choose your maps.
4. When it is done, click **JOGAR** (play).

Building happens once and can take more than an hour: 4 maps took 1h25 on a PC with 16 GB of RAM, before the lighter build for weak PCs existed. Close other programs first, since reading the maps can use up to 10 GB of memory. If it stops halfway, click again and it goes on from there. **Mapas** adds or removes maps later.

| | |
|---|---|
| ![Launcher](imagens/launcher.jpg) | ![Choosing maps](imagens/launcher_maps.jpg) |

> Maps, models and sounds belong to Valve and are not distributed here: the launcher converts them from the CS2 installed on your PC.

## Updating

When a new version is out, the launcher tells you, and its **Atualizar** (update) button downloads only what changed. You must have logged in to the game with Discord once. The game's menu offers the update too. When a version needs new content from CS2, **MONTAR** appears and builds only those parts.

The launcher up to 26.12.26 only opens the download page. If you have it, update from the game's menu or extract the new zip over the folder. From then on, the launcher updates with one click.

Versions 0.1 to 0.3 cannot update themselves: close the game and the launcher and extract the new zip over the same folder (the one with `CS2 Lite.exe`), replacing the files. The content you already built stays.

## Requirements

- Windows 10 or 11, 64-bit
- A DirectX 10 graphics card or newer
- Counter-Strike 2 installed, to build the content

## Known limits

- **Online:** some connections, such as mobile data, cannot reach each other directly, and the game says so. In a direct match, the players' PCs see each other's IP address.
- **Windows warning:** the program has no digital signature, so Windows may warn about it, and Defender has flagged some builds by mistake. The SHA-256 of each zip is in its release notes, so you can check that your download is the original.

## Problems

Open an *issue* describing what happened and attach `bin/lite_log.txt` and `bin/lite_erro.txt`. Copy them right after the problem, because they start over each time the game opens. Check first that the folder path inside them does not show your name.

## Notice

The source code is not in this repository. This is a non-profit project with no connection to Valve. Counter-Strike, CS2 and their content belong to Valve Corporation. It uses [quickjs-ng](https://github.com/quickjs-ng/quickjs), [Opus](https://opus-codec.org), [Source 2 Viewer](https://github.com/ValveResourceFormat/ValveResourceFormat), Python, numpy, Pillow and the Barlow font; the licences are in the zip.
