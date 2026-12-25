<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="logo-on-dark.svg"><img src="logo.svg" alt="Lafz" height="120"></picture></p>

# Lafz

> Word-by-word animated captions for your videos, made on your own computer.

Lafz listens to your video, writes down every word with its exact timing, and puts animated captions on the video. It works in Urdu, Hindi, English, Punjabi, Pashto, Sindhi, Bengali, Tamil and other languages, and it is made for the way people really talk: Urdu and English in one sentence. Everything runs on your own computer: your videos never leave it.

**[⬇ Download Lafz for Windows](https://github.com/HamzaDezinr/lafz-releases/releases/latest/download/Lafz-Setup.exe)** (Windows 10 / 11, 64-bit) · [what's new](https://github.com/HamzaDezinr/lafz-releases/releases/latest) · [all versions](https://github.com/HamzaDezinr/lafz-releases/releases)

![The Lafz editor: a video with a word-by-word caption, the style library on the left, the inspector on the right and the timeline below](screenshots/1-editor.jpg)

## Features

- **Speech to captions on your computer.** OpenAI Whisper (whisper.cpp), with the model that suits your computer, chosen in Setup. NVIDIA graphics cards make it faster.
- **Roman Urdu with real English words:** "Mujhe confidence chahiye", not "kanfeednas". Lafz decides from the whole sentence and flags words it is not sure about, with the other reading one click away.
- **Four ways to write Urdu and English:** Roman Urdu + English, Urdu script, English, or both scripts together. Switching between the Urdu ones later takes a moment; the speech is not transcribed again.
- **Hindi in Devanagari** and other languages in their own letters. **English captions for Urdu speech**, translated on your computer. **Song mode** for music videos.
- **My words:** add names and brands, and Lafz writes them your way.
- **117 caption styles:** karaoke highlight, pop, neon, typewriter, cinematic, Urdu Nastaliq and more. Each caption can have its own look.
- **Always on one line:** at most 3 words on vertical, square and 4:5 videos and at most 5 on wide ones. Long text gets smaller instead of wrapping.
- **Edit everything:** words, timing, words per caption, position, size, colours, key words and animation with its direction.
- **Safe-zone guides** for TikTok, Reels and YouTube Shorts, and title safe lines for wide videos.
- **Export** the finished video (MP4, H.264 or HEVC), captions only on a transparent background (MOV, ProRes 4444, for your editor), green screen, or subtitle files (SRT, VTT, ASS, TXT, JSON).
- **Private:** no account, no upload, no tracking. See the [privacy policy](PRIVACY.md).

## Screenshots

| | |
|---|---|
| ![Choosing the Big Pop style: the caption SET KAR DO in pink, white and yellow](screenshots/2-styles.jpg) | ![The animation picker with Pop selected and the Direction buttons](screenshots/3-animation.jpg) |
| **117 styles**, one click each | **Animation** for every word, with its direction |
| ![The Transcribe step: Roman Urdu + English, Urdu script, English or Auto mixed, and the list of all languages](screenshots/6-languages.jpg) | ![The Export screen: captioned video, transparent overlay, green screen or subtitle file](screenshots/4-export.jpg) |
| **Urdu and English**, written four ways | **Export** MP4, transparent MOV, green screen or subtitles |

## Getting started

1. Download **[Lafz-Setup.exe](https://github.com/HamzaDezinr/lafz-releases/releases/latest/download/Lafz-Setup.exe)** and open it.
2. Windows may show **"Windows protected your PC"**. This is because Lafz is new and not yet signed with a paid certificate; it does not mean anything was found. Click **More info → Run anyway**.
   Your browser may also say the file is "not commonly downloaded": choose **Keep**.
3. On the first start, choose dark or light, and a short **welcome guide** shows you around (open it again any time: Settings → About → Welcome guide). A one-minute **guided tour** on a small sample is in Settings → General.
4. **Setup** then checks your computer and downloads the speech model that suits it (about 0.5–1.6 GB, once). No internet? Choose **Import from file** in Setup and give it a model file.
5. Drop a video on the home screen and follow the four steps: **Video → Transcribe → Edit → Export**.

**Needs:** Windows 10 (1809) or 11, 64-bit, and about 3 GB of free disk space.

## Try it, then get a key

Your first **3 video exports are free**, with every feature. Subtitle files (SRT, VTT, ASS, TXT, JSON) are always free. For more video exports you need a serial key, for a number of **days**, **months**, a **year**, or **lifetime**. Enter it in **Settings → License**. Activating needs the internet once; after that Lafz works offline. A key works on one computer at a time; enter it on a new computer and it moves there.

Questions or a key: **lafz@hamzadezinr.com**

## Updates

Lafz looks for updates by itself and installs them when you say **Restart now** (or when it closes); your projects stay. After each update, a **What's new** window tells you what changed. You can turn automatic downloads off in Settings → About.

To remove Lafz: Windows Settings → Apps → Lafz → Uninstall.

## Good to know

Speech recognition is never perfect. In fast or unclear speech Lafz can mishear words, most often English words inside Urdu, so look through the captions before you export. Correcting a word takes a double-click.

## Problems?

Open an [issue](https://github.com/HamzaDezinr/lafz-releases/issues) or write to lafz@hamzadezinr.com. Say what you did, what happened, and your Windows version. Settings → About → Open logs folder has a log you can attach.

---

Lafz includes open-source components (whisper.cpp, FFmpeg, fonts under the SIL Open Font License); their licences are in the app under Settings → About → Licences.
