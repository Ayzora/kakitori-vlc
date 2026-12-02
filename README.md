# Kakitori for VLC

Japanese subtitles for your own videos, made from inside VLC.

Play a video, click Start, keep watching. Kakitori sends the audio to
[ElevenLabs](https://elevenlabs.io) Scribe v2 and writes the result back into the same
video file, so the subtitles travel with the file: VLC, QuickTime, the Apple TV app,
Films & TV.

Needs [VLC 3.0.x](https://www.videolan.org/vlc/) and an
[ElevenLabs API key](https://elevenlabs.io/app/settings/api-keys), which is what gets
billed. Works on macOS, Windows x64 and Ubuntu x64, for MP4, M4V, MOV and MKV files on a
local drive. On Ubuntu, VLC must come from `sudo apt install vlc`.

## Install

```sh
curl -fsSL https://github.com/Ayzora/kakitori-vlc/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/Ayzora/kakitori-vlc/releases/latest/download/install.ps1 | iex
```

Use `wget -qO- <url> | sh` on Ubuntu if curl isn't installed. When it prints "Done",
quit VLC completely and open it again. Run the same command to upgrade; your key is
kept. Swap in `uninstall.sh` or `uninstall.ps1` to remove it.

## Using it

Play a video, open VLC > Extensions > Kakitori (View > Kakitori on Windows and Ubuntu)
and click Transcribe this video. Paste your key the first time. Keep watching; you'll
get a notification in a minute or two. Open Kakitori again and click Reload video, and
it picks up where you were with subtitles on.

A video that already has Japanese subtitles shows Transcribe again instead, which
replaces Kakitori's track and is billed again. Other subtitle tracks are kept.

On Windows, VLC locks the file while it plays, so the window says "Ready to reload" and
Reload video does the swap. Nothing is charged twice. On macOS the notification comes
from Script Editor; allow it if asked.

## Good to know

- Kakitori rewrites your video in place. It keeps the picture, every audio and subtitle
  track, the title and the modified date, and checks the new file is complete before
  replacing the old one. On macOS, Finder tags, comments and the creation date are lost,
  and some iPhone videos lose camera data. It tells you when that happens.
- Only the audio is uploaded, never the picture. See the ElevenLabs
  [privacy policy](https://elevenlabs.io/privacy-policy).
- Your key is stored in plain text in Kakitori's folder, readable only by your user on
  macOS and Ubuntu.
- Moving or renaming the video mid-run fails it, and it is still billed. So is a run
  that passes the 15-minute ElevenLabs timeout.
- iCloud Drive, network shares and exFAT drives aren't supported yet.

## Development

The extension (Lua) only starts the work and reopens the video, passing the request
through `job.json` rather than a command line, because `cmd.exe` mangles Japanese paths
and the key must stay out of the process list. The core (TypeScript, compiled with
[Bun](https://bun.com) into one binary per platform, ffmpeg bundled) does the rest:
extract audio, call Scribe v2, build cues, mux a working copy, check it has every stream
the original had, then rename it over the top.

```sh
cd core
bun install
bun run fetch-ffmpeg        # ffmpeg and ffprobe for the tests
bun test
bun check                   # type check
bun run build               # compiled program in core/dist
bun src/index.ts video.mp4  # transcribe from the terminal
```

Tests drive the runner the way the extension does, with real sample videos and real
ffmpeg against a fake ElevenLabs. CI runs them on macOS, Windows and Ubuntu. Pushing a
tag such as `v1.1.0` builds all four platforms and publishes a release.

## Licence

MIT, see [LICENSE](LICENSE). Bundles ffmpeg, which is GPL; see
[THIRD_PARTY.md](THIRD_PARTY.md).
