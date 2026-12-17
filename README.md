# Shazasterman Studio: free Twitch VOD editor that makes YouTube videos, Shorts, TikToks and Reels with local AI

**Turn a long Twitch stream into a YouTube highlight video, vertical clips for YouTube Shorts, TikTok, Instagram
Reels and Facebook Reels, thumbnails, titles and descriptions, automatically, on your own Windows PC.** No
subscription, no cloud upload, no watermark: the AI (speech-to-text, a local language model and image models) runs
on your own graphics card.

[**Download the latest version**](../../releases/latest) · Windows 10/11 · NVIDIA GPU recommended · free

![Shazasterman Studio: a finished Tekken 8 edit with its vertical clips](screenshots/studio-clips.png)

## What it does

Drop in a Twitch VOD (a link or a downloaded video) and press **Start edit**. About an hour later for a 4-hour
stream on a 16 GB GPU, you get:

- **A YouTube highlight video (16:9)**: the best moments, cut on sentence edges, with a teaser, chapters and
  loudness set for YouTube.
- **Vertical clips (9:16) for Shorts, TikTok and Reels**, ready to post:
  - each opens on its peak moment (a flash-forward hook), then rewinds to the build-up;
  - burned-in captions placed clear of the like, comment and share buttons;
  - each clip is 20-60 seconds.
- **Thumbnails and covers**: three YouTube thumbnail options to A/B test, and a cinematic cover for every clip
  (the real game frame, graded and lit, with a fact-checked headline).
- **SEO titles, descriptions, tags and hashtags** written in your own voice, with the game and the key move first so
  search finds them, plus a caption per platform and a question that invites comments.
- **One-click posting** to YouTube, TikTok (drafts), Instagram Reels and Facebook Reels from the app, only when you
  press Send.

| Clip covers in the "Cinematic Impact" style | The YouTube edit, with titles and chapters |
|---|---|
| ![Cinematic clip covers made from the real game frames](screenshots/covers.jpg) | ![The YouTube edit: player, title options, description and chapters](screenshots/studio-youtube.png) |

| Clip details and ready-to-post captions | Connect your accounts, step by step |
|---|---|
| ![A vertical clip with its title, opening hook and per-platform captions](screenshots/studio-clip-text.png) | ![The account setup guide: one step at a time, with copy buttons](screenshots/accounts-guide.png) |

## Why streamers use it

- **Free and private.** Everything runs on your PC. Your VODs, voice and accounts never go to a cloud service.
- **Finds the moments for you.** It listens to what you say, reads chat and watches the action, then a local AI
  picks the moments a stranger would enjoy.
- **No made-up claims.** Every title, headline and description is checked against what was actually said in the clip.
  Numbers, names and results must be in the stream.
- **Made for each platform.** It follows the safe areas, caption limits and hashtag limits of YouTube Shorts,
  TikTok, Instagram and Facebook.
- **Frees up disk space.** After you post an edit, **Free up footage** removes the files it no longer needs.
- **Updates itself.** The app tells you when a new version is out and installs it in one click.

## Install

1. Download **`Shazasterman-Studio-Setup-<version>.exe`** from [Releases](../../releases/latest). It is under 1 MB.
2. Double-click it. No administrator rights are needed. Windows SmartScreen may say "unknown publisher" because the
   installer is not code-signed: choose **More info**, then **Run anyway**.
3. The setup downloads the tools and AI models for your graphics card from their official sources, checks every
   file's checksum and runs a self-test. Allow 20-40 minutes and about 30 GB of free disk space.
4. Open **Shazasterman Studio** from the desktop. Finished videos go to `Videos\Shazasterman Studio`.

**System requirements:** Windows 10 or 11 (64-bit). An NVIDIA GPU with 8-16 GB VRAM is recommended (an RTX 4070 or
better for the full quality profile). AMD and Intel GPUs and CPU-only PCs work too, but are slower and use smaller
models. You also need an internet connection for the setup and up-to-date GPU drivers.

**Updates:** the app checks this page once a day. When a new version is out, a button appears in the left panel:
**Update** installs it and keeps your settings, accounts, models and videos.

## FAQ

**Is it really free?** Yes. There is no subscription, no paid API and no watermark. The AI models are open models
that run on your own hardware.

**Does it upload my videos anywhere?** Only when you press **Send** in the Accounts area, and only to your own
YouTube, TikTok, Instagram or Facebook account. Each platform needs a free developer app in your own account; the
app's guide walks you through it in about 5-10 minutes per platform.

**Which games does it work with?** Any game. It is tuned for fighting games such as Tekken 8 and shooters, and it
reads the game from the Twitch VOD.

**Can I change the picks?** Yes. **Fine-tune** lets you swap moments, edit text and re-render a single clip.

## Components and licences

Shazasterman Studio downloads open-source tools and models from their official sources, each at a pinned version
with checksums. They include:

- FFmpeg (GPL-3.0) and llama.cpp (MIT);
- faster-whisper and Whisper large-v3 (MIT), and Qwen3 (Apache-2.0);
- stable-diffusion.cpp (MIT), SDXL-Lightning (OpenRAIL++-M) and BiRefNet (MIT);
- TwitchDownloader (MIT) and yt-dlp (Unlicense).

The full list is shown in the app's README after install.

---

<sub>Keywords: Twitch VOD editor, Twitch highlights maker, auto clip Twitch streams, stream highlight generator,
YouTube Shorts maker, TikTok clip maker, Instagram Reels from Twitch, vertical video converter, AI video editor
for streamers, AI thumbnail generator, auto captions, free local AI, offline video editor, Windows, NVIDIA.</sub>
