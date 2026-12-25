<div align="center">

![Shazasterman Studio: turn a Twitch VOD into a YouTube video, Shorts, TikToks and Reels with local AI](images/banner.png)

# Shazasterman Studio

**A free Windows app that turns a long Twitch, Kick or YouTube stream into a YouTube highlight video, vertical clips for Shorts, TikTok and Reels, thumbnails and SEO text. The AI runs on your own PC.**

[![Latest release](https://img.shields.io/github/v/release/shoq1ab/shazasterman-studio-releases?style=for-the-badge&label=Download&color=2f7dff)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/shoq1ab/shazasterman-studio-releases/total?style=for-the-badge&color=0b3fc0)](../../releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0a1120?style=for-the-badge&logo=windows&logoColor=white)
![Price: free](https://img.shields.io/badge/Price-Free-0a1120?style=for-the-badge)
![AI: 100% local](https://img.shields.io/badge/AI-100%25%20local-0a1120?style=for-the-badge)

[**Download**](../../releases/latest) · [Features](#features) · [Screenshots](#screenshots) · [Install](#install) · [Getting started](docs/getting-started.md) · [How-to videos](docs/how-to-videos.md) · [FAQ](#faq) · [Changelog](CHANGELOG.md)

</div>

---

## Why Shazasterman Studio

Editing a 4-hour stream by hand takes a whole evening. Shazasterman Studio does the first pass for you:

- it watches the VOD;
- it picks the moments a stranger would enjoy;
- it cuts them into a YouTube video and vertical clips;
- it writes titles and descriptions that people search for.

You check the result and press **Send**, or post the files yourself.

- **Free and private.** No subscription, no watermark, no cloud upload. Speech-to-text, the language model, the voice and the image models all run on your own graphics card.
- **No made-up claims.** Every title, headline and description is checked against what was actually said in the stream. Numbers, names and results must be in the video.
- **You stay in control.** Every pick, title, caption and thumbnail can be changed, by hand or by asking the local AI.

![How it works: your VOD, local AI finds the moments, ready to post](images/how-it-works.png)

## Features

### New video types *(new in 0.6.0)*
- **Topic videos:** talk about a topic (your script read by a local AI voice, or your own recording) over gameplay clips found in your own videos.
- **Tournament videos:** every match kept whole, from the first round to the result; only the loading, menus and waiting between matches are cut. One chapter per match.
- **Montages:** gameplay clips cut to your own music, every cut on a beat, for stream openings or a best-plays video.

### Make it yours *(new in 0.5.0)*
- **The Editor:** a timeline over your VOD for any edit or clip. Trim to the frame, split, reorder, add any range, and set each clip's framing and caption lines. **Render changes** re-renders only what you edited.
- **Editing style: Off, Subtle or Punchy:** colour grade, punch-ins, whip pans at chapter starts, pop captions, and on Punchy shake, flash and a slow-motion replay. Every effect is placed from what the edit measured, never at random.
- **Your outro** (or a simple end card) on YouTube edits, how-to videos and clips.
- **Choose where videos are saved.**

### Edits from a stream
- **A YouTube video (16:9).** Choose one of three styles:
  - **Highlights:** about 10 minutes of the best moments;
  - **Playthrough:** the whole session in order, with dead time cut;
  - **Full playthrough.**

  Cuts fall on sentence edges. You get a teaser, chapters, and loudness set for YouTube.
- **Vertical clips (9:16)** for YouTube Shorts, TikTok, Instagram Reels and Facebook Reels, 20-60 seconds each:
  - each opens on its peak moment (a flash-forward hook), then rewinds to the build-up;
  - burned-in captions sit clear of the like, comment and share buttons;
  - sound effects are made on your PC: a pop with the opening text, a riser into the peak, an impact on it and a whoosh on cuts. You can add your own effects and music.
- **VODs from Twitch, Kick and YouTube.** Paste a link, or drop in a downloaded video. The chat replay is read for all three.

### How-to videos *(new in 0.3.0)*
- Record your gameplay, write a rough script (bullet points are fine) and choose **How-to**.
- The local AI turns your script into timed steps on the recording and writes a voice-over for each one. It keeps to your facts: no new tips, names or numbers.
- **12 natural AI voices** (US and UK English) run on your PC. Or keep your own recorded voice.
- When you render:
  - dead time and loading screens are cut;
  - the game sound dips under the voice;
  - captions and step titles are added;
  - chapters, text and a thumbnail are made for you.

[Read the how-to guide →](docs/how-to-videos.md)

### Thumbnails and covers
- **Three YouTube thumbnails** to A/B test, and a **cinematic cover** for every clip. Each is made from the real game frame, graded and lit, with a fact-checked headline.
- **Re-make any of them with a prompt** *(new in 0.3.0)*. Type what you want, such as "darker, lightning behind", "headline 'NO WAY'" or "one second later", and it is made again from the real frame. **Back to previous** undoes it.
- **Use your own picture** for any thumbnail or cover.

### Text that gets found
- **SEO titles, descriptions, tags and hashtags**, written in your own voice. The game and the key move come first, so search finds them.
- **A caption per platform**, plus a question that invites comments.
- **Edit any text**, by hand or by asking the local AI for a small change.

### Posting and housekeeping
- **One-click posting** to YouTube, TikTok (drafts), Instagram Reels and Facebook Reels, only when you press **Send**. A step-by-step guide connects each account.
- **Analytics** for YouTube, TikTok, Instagram and Facebook side by side: views per day, top posts, a posting calendar, your best posting times, and how far you are from each platform's monetization.
- **Your own intro** before every YouTube edit.
- **Free up footage:** after you post an edit, removes the files it no longer needs.
- **Updates itself:** the app tells you when a new version is out, installs it in one click, and shows what is new.
- **Keeps its AI models healthy** *(new in 0.4.0)*: every start checks each model against its checksum. **Download and repair** resumes interrupted downloads, and **Remove** frees models this PC doesn't use.

## Screenshots

| A finished edit with its vertical clips | The YouTube edit with titles and chapters |
|---|---|
| ![A finished Tekken 8 edit with its vertical clips](screenshots/studio-clips.png) | ![The YouTube edit: player, title options, description and chapters](screenshots/studio-youtube.png) |
| **Clip covers in the "Cinematic Impact" style** | **Clip details and ready-to-post captions** |
| ![Cinematic clip covers made from the real game frames](screenshots/covers.jpg) | ![A vertical clip with its title, opening hook and per-platform captions](screenshots/studio-clip-text.png) |
| **How-to: your recording and a rough script** | **How-to: steps and voice-over to check** |
| ![Choosing How-to and pasting a rough script](screenshots/howto-start.png) | ![The drafted steps with timing, narration and a Listen button](screenshots/howto-script.png) |
| **How-to: the finished video** | **Sound effects and your own music** |
| ![The rendered how-to video with its text](screenshots/howto-video.png) | ![The Intro and sounds settings](screenshots/sounds.png) |
| **Connect your accounts, step by step** | **What's new after each update** |
| ![The account setup guide with copy buttons](screenshots/accounts-guide.png) | ![The What's new window](screenshots/whats-new.png) |
| **AI models, checked on every start** | |
| ![The AI models window: every model ready](screenshots/ai-models.png) | |

## Install

1. Download **`Shazasterman-Studio-Setup-<version>.exe`** from [Releases](../../releases/latest). It is under 1 MB.
2. Double-click it. You don't need administrator rights.

   Windows SmartScreen may say "unknown publisher", because the installer is not code-signed. Choose **More info**, then **Run anyway**.
3. The setup downloads the tools and AI models for your graphics card from their official sources. It checks every file's checksum, then runs a self-test.

   Allow 20-40 minutes and about 30 GB of free disk space.
4. Open **Shazasterman Studio** from the desktop. Finished videos go to `Videos\Shazasterman Studio`.

Then follow [Getting started](docs/getting-started.md) for your first edit.

### System requirements

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| GPU | Any (CPU-only works, slower, smaller models) | NVIDIA with 16 GB VRAM or more (8-12 GB uses smaller models) |
| Disk | 30 GB free for the app and models | Plus room for your VODs and edits |
| Internet | Needed for setup, VOD downloads and updates | |

AMD and Intel GPUs work through Vulkan. Keep your GPU drivers up to date.

### Updates

The app checks this page once a day. When a new version is out, a button appears in the left panel. **Update** installs it and keeps your settings, accounts, models and videos. You can also click **Check for updates** at any time.

## FAQ

**Is it really free?**<br>
Yes. There is no subscription, no paid API and no watermark. The AI models are open models that run on your own hardware.

**Does it upload my videos anywhere?**<br>
Only when you press **Send** in the Accounts area, and only to your own YouTube, TikTok, Instagram or Facebook account. See [PRIVACY.md](PRIVACY.md).

**How long does an edit take?**<br>
About an hour for a 4-hour stream on a 16 GB NVIDIA GPU. Smaller GPUs and CPU-only PCs take longer.

**Which games does it work with?**<br>
Any game. It is tuned for fighting games such as Tekken 8 and for shooters.

**Can I change the picks?**<br>
Yes. **Fine-tune** lets you swap moments, edit any text and re-render a single clip.

**Does it change my original video?**<br>
No. Your VOD is only read, never modified.

**Something went wrong. Where do I report it?**<br>
[Open an issue](../../issues/new/choose) and attach the edit's `report.md` and the **Log** tab text.

## Components and licences

Shazasterman Studio downloads open-source tools and models from their official sources, each at a pinned version with SHA-256 checks:

| Component | Used for | Licence |
|---|---|---|
| FFmpeg | Video and audio | GPL-3.0 |
| llama.cpp + Qwen3 | The local language model | MIT + Apache-2.0 |
| faster-whisper + Whisper large-v3 | Speech-to-text | MIT |
| Kokoro-82M + kokoro-onnx | The AI voice | Apache-2.0 + MIT |
| eSpeak NG data | Pronunciation for the voice | GPL-3.0 |
| stable-diffusion.cpp + SDXL-Lightning | AI thumbnail styles | MIT + CreativeML Open RAIL++-M |
| BiRefNet | Finding the players in a frame | MIT |
| TwitchDownloader + yt-dlp | VOD and chat downloads | MIT + Unlicense |
| Anton font | Headlines | SIL Open Font License 1.1 |

The app shows the full list, with exact versions, after install.

## Licence

Shazasterman Studio is free to download and use. Its code is not open source: see [LICENSE](LICENSE). Each third-party component keeps its own licence, listed above.

---

<sub>Keywords: Twitch VOD editor, Kick VOD editor, Twitch highlights maker, auto clip Twitch streams, stream highlight generator, YouTube Shorts maker, TikTok clip maker, Instagram Reels from Twitch, vertical video converter, AI video editor for streamers, AI thumbnail generator, AI voice-over, how-to video maker, gaming tutorial maker, auto captions, free local AI, offline video editor, Windows, NVIDIA.</sub>
