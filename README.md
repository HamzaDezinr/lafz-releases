<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="logo-on-dark.svg"><img src="logo.svg" alt="Lafz" height="120"></picture></p>

# Lafz

> Word-by-word animated captions for your videos, made on your own computer.

Lafz listens to your video, writes down every word with its exact timing, and puts animated captions on the video. It works in Urdu, Hindi, English, Punjabi, Pashto, Sindhi, Bengali, Tamil and other languages, and handles videos that switch between languages. Everything runs on your own computer: your videos never leave it.

**[⬇ Download Lafz for Windows](https://github.com/HamzaDezinr/lafz-releases/releases/latest/download/Lafz-Setup.exe)** (Windows 10 / 11, 64-bit) · [all versions](https://github.com/HamzaDezinr/lafz-releases/releases)

![The Lafz editor: a video with a word-by-word caption, the style library on the left, the inspector on the right and the timeline below](screenshots/1-editor.jpg)

## Features

- **Speech to captions on your computer.** OpenAI Whisper (whisper.cpp), with the model that suits your computer, chosen in Setup. NVIDIA graphics cards make it faster.
- **Urdu in Urdu script or Roman letters**, Hindi in Devanagari, English, and mixed-language speech. **Song mode** for music videos.
- **50 caption styles and 57 templates:** karaoke highlight, pop, neon, typewriter, cinematic, Urdu Nastaliq and more. Each caption can have its own look.
- **Edit everything:** words, timing, line layout (one, two or more lines), position, size, colours, key words and animation with its direction.
- **Safe-zone guides** for TikTok, Reels and YouTube Shorts.
- **Export** the finished video (MP4), captions only on a transparent background (MOV, ProRes 4444, for your editor), green screen, or subtitle files (SRT, VTT, ASS, TXT, JSON).
- **Private:** no account, no upload, no tracking. See the [privacy policy](PRIVACY.md).

## Screenshots

| | |
|---|---|
| ![Choosing the Big Pop style: the caption SET KAR DO in pink, white and yellow](screenshots/2-styles.jpg) | ![The animation picker with Pop selected and the Direction buttons](screenshots/3-animation.jpg) |
| **50 styles and 57 templates**, one click each | **Animation** for every word, with its direction |
| ![Caption anchor, line layout and alignment in the Placement tab](screenshots/5-placement.jpg) | ![The Export screen: captioned video, transparent overlay, green screen or subtitle file](screenshots/4-export.jpg) |
| **Placement:** anywhere on the frame, one or more lines | **Export** MP4, transparent MOV, green screen or subtitles |

![The Transcribe step: choose the language, Talking or Song, and Native or Roman script](screenshots/6-languages.jpg)

## Getting started

1. Download **[Lafz-Setup.exe](https://github.com/HamzaDezinr/lafz-releases/releases/latest/download/Lafz-Setup.exe)** and open it.
2. Windows may show **"Windows protected your PC"**. This is because Lafz is new and not yet signed with a paid certificate; it does not mean anything was found. Click **More info → Run anyway**.
   Your browser may also say the file is "not commonly downloaded": choose **Keep**.
3. On the first start, choose dark or light, and a short **welcome guide** shows you around (open it again any time: Settings → About → Welcome guide).
4. **Setup** then checks your computer and downloads the speech model that suits it (about 0.5–1.6 GB, once). No internet? Choose **Import from file** in Setup and give it a model file.
5. Drop a video on the home screen and follow the four steps: **Video → Transcribe → Edit → Export**.

**Needs:** Windows 10 (1809) or 11, 64-bit, and about 3 GB of free disk space.

## Try it, then get a key

Your first **3 video exports are free**, with every feature. Subtitle files (SRT, VTT, ASS, TXT, JSON) are always free. For more video exports you need a serial key, for a number of **days**, **months**, a **year**, or **lifetime**. Enter it in **Settings → License**. Activating needs the internet once; after that Lafz works offline. A key works on one computer at a time.

Questions or a key: **lafz@hamzadezinr.com**

## Updates

Lafz looks for updates by itself and installs them when you say **Restart now** (or when it closes); your projects stay. After each update, a **What's new** window tells you what changed. You can turn automatic downloads off in Settings → About.

To remove Lafz: Windows Settings → Apps → Lafz → Uninstall.

## Problems?

Open an [issue](https://github.com/HamzaDezinr/lafz-releases/issues) or write to lafz@hamzadezinr.com. Say what you did, what happened, and your Windows version. Settings → About → Open logs folder has a log you can attach.

---

Lafz includes open-source components (whisper.cpp, FFmpeg, fonts under the SIL Open Font License); their licences are in the app under Settings → About → Licences.
