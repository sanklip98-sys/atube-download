# ATube 1.4.56 — user guide

This release includes a user manual in the installed Documentation folder
and removes the three old bundled technical documents during an update.
Personal documents and settings are preserved. You can choose an audio
description provider during installation; the first-run dialog helps set
up an API key, while existing configuration is kept. Changing result filters
during loading and sorting videos by publication date have also been fixed.

[Download and checksum](README.md#pobieranie) ·
[Polski przewodnik](PRZEWODNIK.md)

## Who ATube is for

ATube is a Windows app designed primarily for blind people. Its main feature
is AI-assisted audio description of YouTube videos: the selected provider
creates short descriptions of the picture, which a screen reader reads on
demand or automatically during playback. When downloading a video with audio
description, ATube can also save the descriptions as SRT and TXT files beside
the MP4.

ATube also supports searching and playing videos, downloading MP4 or MP3,
and reading and exporting subtitles. Audio description requires a configured
AI provider that can process images and may incur charges.

## Requirements and installation

ATube runs on Windows 10 and 11 and needs an internet connection. VLC is
included, along with yt-dlp and a dedicated Node.js runtime; no separate installation is required.
Chrome or Edge is needed to connect an account in the playlist manager.

Download `atube-Setup.exe` from [release 1.4.56](https://github.com/sanklip98-sys/atube-download/releases/tag/v1.4.56)
and run it. Choose desktop and Start Menu shortcuts during installation.
The default location is `C:\Program Files\ATube`; approve the UAC prompt.
The Start folder contains ATube, a read-only changelog, and Uninstall.
User settings and data stay in `%LOCALAPPDATA%\atube`.
Windows may warn about an unknown publisher because the installer has no
Authenticode signature. The SHA-256 checksum is in the [README](README.md#pobieranie).

The public release contains one installer with an uninstaller. There is no
separate portable package. The installer's internal `--portable` switch is used
for isolated installation tests; the app still stores data in the Windows
user profile.

## Getting started and keyboard controls

1. Enter a title or subject in the **Szukaj** (Search) field. Searching starts
   when you leave the field.
2. Press `Tab` to reach the filter, sorting control and results list.
3. Use Up/Down in the list and press `Enter` to play the selected video.
4. `Space` pauses or resumes. Left/Right changes video volume; `Ctrl +
   Left/Right` seeks backward or forward.

| Key | Action |
| --- | --- |
| `F1` | In-app help with the full shortcut list |
| `F4` | Settings |
| `[` / `]` / `=` | Slower / faster / normal speed, outside text fields |
| `Left Alt` | Application menu |
| `Ctrl + P` | Download manager |
| `Ctrl + Shift + D` | Download dialog for the current video |
| `Ctrl + Shift + M` | The same dialog with MP3 selected |
| `Ctrl + Alt + D` | MP4 dialog with audio description selected |
| `Ctrl + Shift + W` | Subtitle history |
| `Ctrl + D` | Describe the current scene after configuring AI |
| `Ctrl + Shift + H` | Message history for this session |
| `Ctrl + 7` | Toggle the privacy screen |

Custom shortcuts, display contrast, scaling and switch access can be
configured in `F4` settings. The current interface labels remain mostly Polish.
Volume and playback speed settings are under `F4 → Odtwarzanie` (Playback).

## Downloads and subtitles

`Ctrl + Shift + D` opens the MP4/MP3 choice for the selected or playing video.
`Ctrl + P` opens a download manager where you can paste individual YouTube
video URLs, one per line, and queue them. A single queue task does not download
an entire playlist. The default destination is `Documents\atube pobrane`;
change it under `F4 → Pobieranie` (Downloads).

Enable spoken current subtitles in `F4 → Napisy` (Subtitles). `Ctrl + Shift + W`
opens their history. The application menu under Left Alt offers full subtitle
export to TXT or DOCX. Files go into `napisy export` under the download folder.

## AI audio description and privacy

In `F4 → Audiodeskrypcja` (Audio description), enable text descriptions,
choose a provider and enter the configuration it requires. Version 1.4.52
offers these choices:

- OpenAI
- Google Gemini
- Grok (xAI)
- Claude (Anthropic)
- Azure OpenAI
- Other OpenAI-compatible server (Chat Completions or Responses API)

The selected model must accept images. Azure OpenAI needs your endpoint and
deployment name. For another compatible server, enter its API address, model
and API format; a key is optional if that server does not require one.
`Ctrl + D` describes the current scene. Automatic descriptions require a
separate setting. Downloading an MP4 with audio description also creates SRT
and TXT files. ATube shows an estimate of API requests before this operation;
your provider may charge for them. The selected provider receives video frames
needed for descriptions.

Settings, logs and other app data are stored under `%LOCALAPPDATA%\atube`.
Under `F4 → Google` you can import a Netscape-format text cookies file. ATube
stores an encrypted copy tied to your Windows account. Your original export
stays where you saved it. Do not attach cookies to a bug report.

## Help and feedback

Press `F1` for in-app help. To report an installation or app problem,
[open a GitHub issue](https://github.com/sanklip98-sys/atube-download/issues).
Include your Windows and ATube versions, steps to reproduce and the exact
error message. Do not include cookies or API keys. English translation of the
interface and remaining documentation is still incomplete.
