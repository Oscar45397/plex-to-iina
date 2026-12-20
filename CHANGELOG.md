# Changelog

All notable changes to this project. Sections: **Added** (new features), **Improved**
(quality-of-life and performance), **Fixed** (bug fixes). Versions follow
[Semantic Versioning](https://semver.org).

## [Unreleased]

### Added

- **Backup server address:** enter another address of your Plex server in the popup,
  such as a Tailscale or other VPN address. When the usual address doesn't answer, keep
  ahead, downloads in the Plex to IINA app, progress of downloaded copies and Play try
  it, along with the other direct addresses Plex lists for the server. A download that
  loses the server partway carries on over another address, starting that file over.
- **Precache:** choose how much IINA reads before playback starts (Off, 0.5, 1, 2 or
  5 GB). Bigger than the cache, it plays from that until it's down to the cache size, then
  fetches more; smaller, it keeps filling up to the cache size while playing. Press Play,
  or **Play Now Without Precaching** in IINA's Plugin menu, to start right away.
- **Cache status on screen:** IINA's on-screen messages now show precaching progress and
  speed, buffering, a full cache and a file that's cached completely. **Show Cache Status**
  in the Plugin menu shows how much is cached at any time. Buffering at the start shows there
  too, instead of in a box in the middle of the video.

### Improved

- The **Buffer** setting is now called **Cache**, next to the new Precache setting.

### Fixed

- **Streams pick up again after a dropped connection:** if the network to the server
  goes away, IINA now keeps retrying instead of stopping at the end of what it had
  buffered as if the film were over. Once the server is reachable again, playback
  carries on from where it stopped.

## [2.1.1] - 2026-11-05

### Fixed

- **Downloads carry on where you were:** a download opened from the app's library or
  Finder now starts where Plex says you stopped (for example after streaming part of
  it), instead of at the beginning. Its progress no longer replaces newer progress
  made elsewhere, such as streaming on another device.

## [2.1.0] - 2026-11-05

### Added

- **Keep-ahead switch in the app:** shows kept ahead have an on/off switch in the app's
  window and on their card in the downloads library, so you can turn one back on
  without going to Plex. Switching it off in Plex keeps the show in the list too;
  **Remove** forgets it. Any downloaded show gets the switch too, once the app has
  downloaded something from its server, so you can start keeping it ahead from the app.
- **Downloads play like streams:** an episode opened from the Downloads library or
  from Finder now gets the next episode, Up Next and Skip Intro too (once you've
  streamed from its server in IINA).
- **Skip Intro from chapters:** when Plex hasn't marked an episode's intro or credits,
  chapters named like "Opening", "Intro", "Ending" or "Credits" give the Skip Intro
  button and Up Next, also offline. Chapters in an unlikely place or of an unlikely
  length are ignored, and chapter intros are never skipped automatically.

### Improved

- **Resume and Clear errors for downloads:** the Downloads window can try stopped and
  failed downloads again, carrying on where they stopped when the server allows it, or
  clear them from the list. Closing the window clears them too. Downloads also wait
  longer for a slow server to answer.
- **Keep ahead tells you about missing episodes:** when Plex doesn't have some
  episodes of a show you keep ahead, the Downloads window lists them (for example
  "Not on the server: S02E01–E04") instead of quietly jumping ahead.

- **New icon:** the app and the extension now show an amber monitor with a play
  symbol, so they're no longer easy to mistake for IINA.
- **Skip lands a little early:** Skip Intro and Skip Credits now jump to 3 seconds
  before the intro or credits end, so you don't miss the first words of the episode.

### Fixed

- **One Download button after an update:** updating or reloading the extension no
  longer adds another Download button to an open Plex tab, and Play no longer gets
  caught by the old copy of the extension.
- **Keep ahead waits for whole files:** an episode still being copied onto the server
  is no longer downloaded half-finished. Keep ahead waits until it's complete (and at
  least 10 minutes old) and fetches it at a later check.
- **Up Next at the end of a season:** the last episode of a season now always lines
  up the next season's first episode, on servers where it used to show no Up Next.
- **Next episode offline:** a downloaded episode now goes on to the next downloaded
  episode of the show when the Plex server can't be reached.
- **Resume from IINA's history:** reopening an episode from IINA's recent files now
  starts where Plex says you stopped, instead of where the original link started.
- **Next episode from disk:** when the next episode is downloaded, Up Next and Play
  Next now play the downloaded file without contacting the server first, so it starts
  sooner and isn't buffered like a stream.

## [2.0.0] - 2026-10-26

Binge a series in IINA, take episodes with you offline, and a cleaner look throughout.
Reinstall the IINA plugin for this version (see **Upgrading**).

### Added

- **Next episode:** when an episode ends, the next one plays, across seasons, where you
  left off and in the same audio and subtitle languages. It's in IINA's playlist, so
  Next Media reaches it too. IINA's **Play next item automatically** turns it off.
- **Up Next:** when the end credits start, a card plays the next episode after 10
  seconds; **Watch Credits** keeps you on this one.
- **Skip Intro** and **Skip Credits** buttons where Plex has found them (Plex Pass
  servers), and **Skip Intros Automatically** in IINA's Plugin menu.
- **Download** button next to Play: saves a film, a number of episodes or the rest of the
  season to Downloads › Plex to IINA, to watch without the server. It shows the total
  size first, skips what you already have and downloads one at a time.
- **Keep ahead:** the Plex to IINA app keeps a number of unwatched episodes of a show
  downloaded, topping up whenever it can reach your server, also in the background.
- Downloads play from disk, with nothing to buffer, when you press Play or IINA reaches
  them in its playlist. Their progress goes to Plex once the server can be reached, and
  watched downloads move to the Trash (untick **Move Watched Downloads to Trash** in
  IINA's Plugin menu to keep them).
- The Plex to IINA app's window (Safari) is a library of your downloads, with posters and
  one-click Play.
- **Your languages:** audio starts in the first of your languages the file has, lossless
  and most channels first, with a note if another language has clearly better audio.
  When the audio isn't in your language and Plex picked no subtitles, the best ones in
  your language turn on.
- An icon for the app and the extension.

### Improved

- The popup is regrouped into Playback, Audio & subtitles and Downloads, with switches,
  short hints and the version; settings that don't apply are dimmed.
- The message after pressing Play and the Download panel have a cleaner, shared look.
- Reaching the end credits marks an episode or film as watched, even before 90%.
- Rewinding plays from memory: IINA keeps a fifth of the buffer size of what you just
  watched.
- After jumping to a part that isn't buffered yet, playback resumes once 2 seconds are
  loaded, instead of waiting up to 10.

### Fixed

- Plex's own Resume Playback dialog (**Resume from …** or **Start from the beginning**)
  now plays in IINA, from that point.
- IINA starts where Plex says, also when IINA remembers its own position for the file.

### Upgrading

- **BREAKING:** install the new IINA plugin package and allow it to show buttons over
  the video and to access files when IINA asks. With the old plugin, progress still
  syncs but nothing else above works.
- Chrome: click the reload button on the extension in `chrome://extensions`.
- Safari: run `safari/build.sh` again, then restart Safari.

## [1.1.0] - 2026-10-15

First public release.

### Added

- Press Play in Plex Web (Chrome or Safari) to open the original file in IINA, with no
  transcoding: full-bitrate 4K remuxes and lossless TrueHD and DTS-HD MA audio.
- Works with the Play button on item pages, the round play button on posters, and the
  play button on library-grid cards.
- Shows and seasons start at the On Deck or next unwatched episode; items with several
  versions play the highest-quality one.
- Resume from the Plex watch position.
- Buffer size setting (1, 2 or 5 GB of read-ahead).
- Safari companion app that opens IINA without asking for confirmation on every play.
- Plex Progress IINA plugin: reports playback to Plex, saves the resume point on pause and
  stop, and marks items watched past 90%, so Continue Watching stays up to date.
- Option-click Play to use Plex's own player.

### Improved

- The plugin doesn't repeat progress reports while playback is paused.

### Fixed

- Safari: if the companion app doesn't answer (right after a rebuild), the extension
  falls back to a normal link instead of waiting forever.
