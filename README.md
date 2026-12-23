<div align="center">

<img src="assets/logo.png" width="120" alt="Mazaj">

# مزاج · Mazaj

**A 24/7 Arabic lo-fi station in one Discord voice channel.**

<img src="assets/panel.png" width="100%" alt="Mazaj's control panel in Discord: the track's own artwork, a gold progress bar, the track list and who switched last">

Join the channel and the music is already on: Fairuz, George Wassouf, Kadim Al
Saher, Elissa and more, slowed into jazz and lo-fi, on a shuffle that never
stops. Anyone in the room can pick the next track from the panel.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-short-dark.png"><img src="assets/divider-short-light.png" width="440" alt=""></picture>

<p>
<img src="https://img.shields.io/badge/Python-3.12-201F1D?style=for-the-badge&logo=python&logoColor=EDE9E2&labelColor=201F1D" alt="Python 3.12"><img src="https://img.shields.io/badge/discord.py-2.7-201F1D?style=for-the-badge&logo=discord&logoColor=EDE9E2&labelColor=201F1D" alt="discord.py 2.7"><img src="https://img.shields.io/badge/Lavalink-v4-201F1D?style=for-the-badge&logoColor=EDE9E2&labelColor=201F1D" alt="Lavalink v4"><img src="https://img.shields.io/badge/FFmpeg-201F1D?style=for-the-badge&logo=ffmpeg&logoColor=EDE9E2&labelColor=201F1D" alt="FFmpeg"><img src="https://img.shields.io/badge/React-18-201F1D?style=for-the-badge&logo=react&logoColor=EDE9E2&labelColor=201F1D" alt="React 18"><img src="https://img.shields.io/badge/TypeScript-201F1D?style=for-the-badge&logo=typescript&logoColor=EDE9E2&labelColor=201F1D" alt="TypeScript">
</p>

**[Live →](https://trippixn.com/mazaj)**

</div>

<div align="center">

Mazaj is a private bot for [discord.gg/syria](https://discord.gg/syria). This is
a preview of what it does and how it feels. The source stays private.

**~18,000 lines Python** · **~1,900 lines TypeScript** · **190+ tests** · zero slash commands

</div>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-play-dark.png"><img src="assets/icon-play-light.png" width="22" align="top" alt=""></picture> &nbsp;See it in action

| | |
|:-:|:-:|
| <img src="assets/tile-selector.png" width="440" alt="The track list open, each title in English and Arabic with its length"> | <img src="assets/tile-profile.png" width="440" alt="Mazaj's Discord profile with the server's live banner"> |
| **The library.** Every title in English and Arabic, one switch per person every ten minutes | **The profile.** Its banner follows the server's own live one |
| <img src="assets/tile-welcome.png" width="440" alt="A welcome message in the channel's chat"> | <img src="assets/tile-status.png" width="440" alt="The voice channel's status line in English and Arabic"> |
| **Arrivals.** A welcome on the way in, gone after ten minutes | **The mood.** Sixteen lines in two languages, on the channel and the bot at once |

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-spark-dark.png"><img src="assets/icon-spark-light.png" width="22" align="top" alt=""></picture> &nbsp;Highlights

- **It never goes quiet.** Every 30 seconds it checks that sound is really
  leaving, not just that everything says "connected", and repairs what broke.
- **Every track at the same volume.** Each mix is measured and levelled, then
  faded in and out, so a change of track is a change of mood and nothing else.
- **It knows the hour.** Late nights lean to lo-fi, mornings to Fairuz.
- **Restarts pick up the song.** The track carries on from where it was.
- **The room's own chat.** Only the people listening can read and write in it.
- **Minimum privilege.** It knows somebody spoke; it cannot read a word of it.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-bolt-dark.png"><img src="assets/icon-bolt-light.png" width="22" align="top" alt=""></picture> &nbsp;How it works

```
  Discord  ◄────►  Mazaj  ────►  Lavalink
                     │           plays the sound
                     │
                     └────►  trippixn.com/mazaj
                             live, with the station's sound
```

The page shows what the channel hears, as it happens, and plays it too. One rule
shapes it: **a page that blanks when something breaks is worse than one showing
a stopped clock.** When the station stops, the last real values stay, the colour
drains from them, and the page says since when.

**Built with:** Python and discord.py for the bot · Lavalink for the channel's
sound · FFmpeg for the page's · React and TypeScript for the page · pytest.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.png"><img alt="Trippixn" src="assets/mark-light.png" width="30"></picture>

Built by **[Trippixn](https://trippixn.com)** &nbsp;·&nbsp; [discord.gg/syria](https://discord.gg/syria)

<sub>Mazaj is a private bot. This repository is a preview — the source, its configuration and its audio library are not published.</sub>

</div>
