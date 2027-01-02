# Changelog

Every version of Shazasterman Studio, newest first. The app shows these notes in its **What's new** window after an update.

## [0.14.0] - 2027-01-01

### Added
- **Tell the AI what to change.** Type what you want in your own words, such as "cut the first 5 seconds and zoom in on the knockout". The box is above your clips, above the long video and in the Editor, for one clip, every clip or the long video.
- **You decide what is used.** The AI on your PC answers with a list of changes in plain words, with their times. Untick what you don't want. Nothing changes before you press Make these changes, and one Undo in the Editor takes back the timeline changes.
- **It tells you what it can't do.** Music, speed, and things that are only seen and not said are not possible. The box says so instead of guessing.

## [0.13.2] - 2027-01-01

### Added
- **Edit a clip with one click.** Every clip card has an Edit button that opens that clip in the Editor. Done brings you back to your clips.

## [0.13.1] - 2027-01-01

### Fixed
- **Free up footage really deletes your videos.** Videos you uploaded yourself, instead of sending them from the app, can now be deleted too: tick Other finished videos. Videos waiting in the posting plan stay.
- **An open video no longer stops Free up footage.** A video loaded in the app's own player could keep everything from being deleted. If another program still has a file open, the app now names it and deletes the rest.
- **See what is still on your PC.** After freeing up, the app says what is left and how big it is. The downloaded VOD is usually the largest part and is only deleted when you tick it.
- **No Send button without a video.** A clip whose file was freed no longer offers Send.

## [0.13.0] - 2027-01-01

### Added
- **A new window.** Everything is now a page in the menu on the left: Home, Edits, Posting plan, Comments, Analytics, Intro and style, Accounts and Settings. Home shows your newest edit and what is waiting for you. "Intro, outro & style" is now called Intro and style. While the app starts you see its logo.
- **Check your clips one by one.** Each clip plays large and you press Keep or Skip (or the K and S keys). A skipped clip is not deleted: it only stays out of the posting plan, and you can change your mind.
- **Manage your edits.** Search, filter and sort your edits, and rename or delete them with the … button. Deleted edits wait in a list at the bottom of the Edits page, where you can restore them or delete them for good.
- **Posting plan (new, please try it).** Press Add to posting plan in an edit, and the app suggests a day and time for every video and clip. You change what you like and confirm the list; nothing goes out before that. YouTube and Facebook get the file at once and publish it at its time. For Instagram the app must be open at that time. TikTok gets a draft that you post in its app.
- **Comments (new, please try it).** The comments on your YouTube videos, Instagram Reels and Facebook Page in one list, with reply ideas written on your PC. Nothing is sent until you press Send. Turn it on for each platform under Accounts; it needs one more permission there.
- **Label videos as made or changed with AI.** A switch next to each video and clip sets the platform's AI label when you post. It is off unless you turn it on.

### Fixed
- **Why a video has no intro.** A video without your intro did not say why. Now it does, next to the video: no intro chosen, its file is gone, or switched off for this video. Add it now puts your intro in.
- **An error when opening the Editor again.** Leaving the Editor before it had loaded and coming back could show an error and an empty panel. That no longer happens.

The posting plan, comments and the AI label were tested with stand-ins, not yet with real accounts. Tell us with **Feedback** how they work for you.

## [0.12.0] - 2026-12-31

### Added
- **Connect Twitch (new, please try it).** Twitch shows VODs in more than 1080p, and subscriber-only VODs, only to viewers who are signed in. Under Accounts, press Connect Twitch and sign in on Twitch's own page; the app then downloads those VODs from their link. It is optional and not yet proven on a 1440p VOD, so tell us with Feedback if it works for you. Test shows whether the sign-in works, and Disconnect deletes it from your PC.
- **Every step to connect your accounts.** The guides for YouTube, TikTok, and Facebook & Instagram now go step by step from the very beginning. Names, addresses and permissions are there to copy, and the app makes the icon file that TikTok and Meta ask for.

### Fixed
- **Facebook and Instagram posts only you could see.** The old guide said to keep your Meta app in Development mode. Meta shows posts from such an app only to you. Connected already? Open the guide under Accounts and do its last step, Publish the app.

## [0.11.2] - 2026-12-31

### Added
- **VODs in their full quality.** The app now downloads a VOD at its own resolution, 1440p and 4K too, and makes the long video in it. YouTube links get their full quality instead of 360p or nothing. Bigger VODs need more disk space and take longer to edit.

### Fixed
- **VODs that came without a picture.** Twitch shows more than 1080p only to signed-in viewers, so for some VODs the app got just the sound and stopped with "has no video stream". It now says why, and how to use the file you download yourself. Trying again no longer reuses the sound-only file.
- **Long videos without a highlight.** A playthrough or tournament in which the app found no highlight stopped with an error after the video was made. It now gets its thumbnails, titles and description too.
- **The window could open empty.** Now and then the middle of the window stayed empty after the start. That no longer happens.

## [0.11.1] - 2026-12-29

### Fixed
- **A missing VOD is downloaded again.** If the VOD the app downloaded for an edit is no longer on your PC, starting the edit again from its link now downloads it once more and carries on. Before, the edit stopped with a long ffmpeg error. If the VOD is gone from the site too, the app says so plainly.
- **Playthroughs of VODs without chat.** A playthrough of a video without a chat replay always stopped with an error. It now works.

## [0.11.0] - 2026-12-28

### Added
- **Feedback inside the app.** Press Feedback at the bottom of the left panel to write what went wrong or what should be better, with a screenshot (Ctrl+V). Without a reporting code, save it as a file and send it yourself.
- **Automatic problem reports, only if you turn them on.** Got a reporting code from the developer? Enter it in Feedback. When an edit stops, an upload or setup fails or the app has an error, the error, its logs and your PC's parts are sent on their own. Keys, sign-ins, account names and your Windows user name are taken out first. Turn it off at any time.
- **Answers from the developer.** With reports turned on, answers to your feedback show in the same window, with the version that fixes the problem.

### Fixed
- **Setup keeps its messages.** What the setup window shows is now also saved in work\logs, so the reason of a problem is still there after the window closes. A Python step that fails is tried a second time.
- **Errors are no longer silent.** Some unexpected errors in the Studio showed nothing at all. They now show a message.

## [0.10.0] - 2026-12-25

### Added
- **Analytics for all your platforms.** Views, followers gained, likes, comments and shares for YouTube, TikTok, Facebook and Instagram side by side, with views per day and your top posts. It only reads your accounts. Press Show sample data to see it before you connect one.
- **How far you are from getting paid.** The Monetization tab shows what each platform asks before it pays, how far along you are and your pace, with a link to the platform's own rules.
- **A calendar of your posts.** See what is public, what is scheduled and which drafts still wait for you, month by month.
- **Your best posting times.** The Studio works out the time of day your own posts do best, once enough of them show it. It also lists finished clips you haven't sent yet.
- **TikTok and Instagram numbers.** Open Accounts and tick Read my TikTok numbers or Read my Instagram numbers. Each needs one more permission in your own app and a new sign-in; the steps are shown there. YouTube and Facebook need nothing extra.

### Fixed
- **Bars show the right length.** In Analytics, the longest bars were cut off at the same length, so different numbers looked equal.

## [0.9.2] - 2026-12-23

### Fixed
- **A full graphics card no longer ends your edit.** When the graphics card had no memory left for the AI model, the edit stopped with an error. The Studio now waits a moment and tries again, then keeps part of the model in normal memory. It is the same model, only slower.
- **A clear message when nothing fits.** If there is still no room, the Studio says so and what to do: close games, OBS and other programs that use the graphics card, then start the same edit again. It goes on where it stopped.

## [0.9.1] - 2026-12-23

### Fixed
- **Long GIFs play to their end.** A GIF you add as a meme used to stop after 3 seconds. A long one now plays to its end, and a short one loops a whole number of times. For a GIF you already added, set its Ends time, or add it again.
- **The preview shows the GIF in step.** The Editor let a GIF run on its own clock, so it could show another moment than the finished video. It now follows the playhead.

## [0.9.0] - 2026-12-23

### Added
- **Zoom in on something.** In the Editor, press + Zoom in and click what you want to see closer. Choose how close, up to 4 times, and when. It glides in and out, or cuts straight in.
- **Change the colours.** Press + Colours for Vivid, Warm, Cold, Black & white, Dark or Old film, or set your own brightness, contrast, colour and warmth. Use it on one piece, any stretch or the whole video.
- **Add a meme.** Press + Meme to put in a picture, GIF, video or sound of yours, or big words. Drag it into place and set its size, volume and time. A green-screen background can be removed. No memes come with the app.
- **See the finished clip while you edit.** For a clip, the Editor now shows the vertical picture next to the VOD, with your zooms, colours and memes in it. Green-screen removal and the automatic effects show after the Render.

### Fixed
- **A way out of the Editor.** The dark area around a clip's crop box covered the whole Editor, so it looked stuck. It now stays on the picture. Press Done or Esc to leave; your changes are saved as you make them.
- **Opening a folder can't start a program.** When a program or shortcut had the same name as a folder and sat next to it, Open folder could start that program instead. If the Studio still opens other programs, tell us which one and what you clicked just before.

## [0.8.1] - 2026-12-22

### Fixed
- **K.O. no longer breaks a sentence.** Descriptions and captions could lose half a sentence that had K.O. in it, and keep a piece such as "happen without knowing who won." The dots in K.O. now only end a sentence when a new one follows.
- **Names and the AI voice around K.O.** "Toxic got the K.O. and he laughed" now keeps Toxic as they, not my opponent. The AI voice no longer pauses in the middle of a sentence after K.O.

## [0.8.0] - 2026-12-22

### Added
- **Cut anything in a tournament video.** The Matches page now lists everything in the video, also the talk between matches, which used to stay in without being shown. Every row has a clear button: Cut it, or Keep it to bring it back. Tick Only the matches to cut everything between them at once. To cut part of a match, play to it and press Starts here, Ends here and Cut this part.
- **Choose how long your video is.** For highlights, pick a Video length in the Drop Zone, from 5 to 60 minutes. The best moments go in first, and it is never padded, so a quiet stream can give less.
- **Make a finished video shorter.** Open an edit's long video and choose Best 5, 10 or 15 min, or type your own length. You get a new video with its best moments, and the first one stays.
- **Two videos from one stream.** Split into 2 videos cuts the long video between two moments or two matches, near the middle. Each half gets its own title, description, chapters and thumbnails. The first video and its clips stay.

## [0.7.3] - 2026-12-22

### Fixed
- **Connect YouTube without a website or domain.** Google's Publish app step can ask for a website on a domain you own, which left people stuck. The guide now uses Google's Personal mode, for apps only you use: nothing to publish and no weekly sign-in. It is 3 steps instead of 5. Google doesn't say whether Personal mode covers YouTube uploads, so press the test at the end of the guide and try one private upload first.
- **If you were stuck at Publish app.** Open Accounts and start the YouTube guide again from step 1. It makes a new Google project, because the old one can't be switched. Use the Google account that owns your channel. Each person makes their own key.
- **Clearer TikTok, Instagram and Facebook steps.** The guide now says to keep the TikTok app in Sandbox and the Meta app in Development mode, and not to submit or publish them. TikTok may still ask for a website address when you create the app.

## [0.7.2] - 2026-12-21

### Fixed
- **Named people stay named on covers too.** Thumbnail and cover words are written in capitals, so a name used to look like any other word and his became "my opponent's". The Studio now takes the names from the clip's transcript, so "TOXIC WANTS HIS RANK" reads "TOXIC WANTS THEIR RANK". "I GOT HIM" still reads "I GOT MY OPPONENT".

## [0.7.1] - 2026-12-21

### Fixed
- **Named people stay named.** When a title or chapter is about someone you were watching or talking about, their he or his no longer turns into "my opponent". "Toxic Is Fighting to Get His God Six Back" now reads "Toxic Is Fighting to Get Their God Six Back". The other player in your own matches is still "my opponent".

## [0.7.0] - 2026-12-21

### Added
- **The Studio looks at the video.** A local vision model now checks frames from each moment for K.O. and PERFECT banners, Rage Arts, Heat, menus and loading screens. Names and chapters can use what is on screen as well as what was said, but a claim that nobody said or saw is still rejected. Thumbnails prefer clear frames with a banner and skip menus and blurred frames. On first start the Studio downloads the model (a few GB) in its model check.
- **Picks that learn from your edits.** When you keep, trim, rename or remove moments in the Editor, the Studio remembers it. After about 20 such changes it starts moving the kinds of moments you keep higher up. It only changes the order, never adds or drops a moment, and you can reset it under Intro, outro & style, Moment picks.
- **Step-by-step account setup.** Accounts now has a guided setup with one screen per step, the exact page to open, and a check after each step. The Studio finds the downloaded key file by itself, and when something goes wrong it tells you which step to fix. Each platform shows Connected, Needs sign-in, Needs setup or Token expired, with Test, Reconnect and Disconnect.
- **Analytics page.** A new Analytics page shows your YouTube channel's views, watch time, average view duration and subscribers, with Shorts and long videos compared. Each upload links back to the edit it came from, and What works shows which kinds of edits, moments, thumbnails and titles do best. It only reads your channel. Press Reconnect on YouTube once and turn on the YouTube Analytics API to see watch time and subscribers per video.

## [0.6.2] - 2026-12-21

### Fixed
- **No fake facecam in vertical clips.** On streams without a facecam, a character portrait next to the health bar could be taken for your camera and shown large at the top of Shorts. Portraits in the game's health-bar area are now ignored, so those clips follow the action. A real facecam is still found.

## [0.6.1] - 2026-12-21

### Changed
- **Sharper thumbnail pictures.** Thumbnails now use a sharp gameplay frame: blurry, smeared, dark, flashed and blocky frames are skipped, and so are menus and result screens. When the moment itself has no clean frame, a clean one from just before is used.
- **A cleaner, pro layout.** One consistent look for every thumbnail and cover: the fighter on one side, bold words on the other over a soft shade, one highlighted word, nothing tilted, and YouTube's time corner kept clear.
- **Clip covers from the real frame.** Clip covers now show the real moment by default. The AI "cinematic" look is still an option, but it can redraw poses and numbers.
- **"My opponent" on thumbnails too.** Thumbnail and cover words no longer say he, she, him or her.

## [0.6.0] - 2026-12-21

### Added
- **Topic videos.** Talk about a topic over gameplay from your own videos. Give your text (a local AI voice reads it) or your own recording, and add the videos to take clips from. You check every part and clip before rendering, and can swap, trim or choose any moment.
- **Honest about what matches.** Clips are found by what you said on stream, not by the picture. Each clip says if it is about the topic or just general gameplay, and the Studio tells you when nothing in the footage matches.
- **Tournament videos.** Every match whole, from its first round to its result, with only the loading, menus and waiting between matches cut. Talk and reactions between matches stay. The matches are found from the fight HUD in the picture, one chapter each, and you check them (and keep any cut stretch) before the long video is rendered.
- **Montages.** Gameplay clips cut to your own music, for stream openings or a best-plays video. The beats and drops of your track are found on this PC; every cut lands on a beat and the biggest moments go on the drops. Clips come from the game itself, so no commentary is needed. You see the clips on the beat grid and can swap, move or trim them before rendering. A vertical copy for Shorts is optional.

## [0.5.1] - 2026-12-18

### Changed
- **Chapter and moment names match the video.** A moment could get a name for something that never happened in it. Each name is now checked against what is said in that moment; if it does not fit, your own words from that moment are used.
- **Better descriptions.** A video with several matches is described as a session, not as "this match". Repeated sentences and filler such as "wild ride" are gone, and a title no longer joins two different moments.
- **"My opponent" instead of he or she.** Titles, descriptions, chapters and captions written by the AI no longer guess a gender. Quotes of what you said, and text you type yourself, stay as they are.
- **Tags as hashtags.** The YouTube text file now has the tags twice: the list for YouTube's Tags box, and as hashtags to copy and paste.

## [0.5.0] - 2026-12-18

### New
- **The Editor.** A timeline over your VOD for any finished edit or clip, with a preview of exactly what will render.
  - Trim to the frame, split, delete, reorder, and add ranges from the VOD; undo and redo go back 60 steps.
  - Per-clip framing (follow the action, a fixed crop, wide, or the whole frame) and caption words and timing.
  - **Render changes** re-renders only what you edited; chapters follow your parts.
- **Your outro**, for YouTube edits, how-to videos and clips, fitted to each video with matched sound. With no outro video, an optional end card with your channel name.
- **Editing style: Off, Subtle or Punchy.**
  - Colour grade, vignette, punch-ins, whip pans and dips at chapter starts, and pop captions with the key word in orange.
  - Punchy adds shake, a flash and a slow-motion replay of the key moment.
  - All effects are placed from what the edit measured, never at random.
  - **Make a sample** previews a style on one part.
- **Choose where videos are saved.** **Change…** next to *Saved in*; earlier edits stay where they are.
## [0.4.0] - 2026-12-18

### New
- **AI models are checked every time you open the Studio.** Each model must be complete and match the checksum of the version the app was tested with. The left panel shows the result, and the new **AI models** window opens on its own if something is missing or damaged.
- **Download and repair in one click.**
  - Only what's needed is downloaded, and interrupted downloads resume.
  - Every file is checked against its checksum, and the old version of an updated model is removed.
  - Free disk space is checked before anything is downloaded.
- **Check every file** re-reads all models and compares their checksums.
- **Not used on this PC** lists models of another hardware profile, with **Remove** to free the space.

### Changed
- An edit no longer starts while a model it needs is missing or damaged. The AI models window opens instead.
- The speech-to-text model (Whisper) is now checksum-checked too.

## [0.3.0] - 2026-12-17

### New
- **How-to videos.** Choose How-to, drop in a gameplay recording and paste a rough script. The local AI turns it into timed steps with a voice-over that fits each one and keeps to your facts. You check and change the steps, listen to the voice, then render. Dead time is cut, the game sound dips under the voice, and captions, step titles, chapters, text and a thumbnail are made for you.
- **A local AI voice.** 12 natural English voices (US and UK) run on your PC. Nothing is sent anywhere. Or keep your own recorded voice.
- **Re-make a thumbnail with a prompt**, on any YouTube thumbnail or clip cover: "darker, lightning behind", "headline 'NO WAY'", "one second later". It is made again from the real frame of the video. **Back to previous** undoes it.
- **Sound effects in clips:**
  - a pop with the opening text;
  - a riser into the peak, and an impact on it;
  - a whoosh on cuts.

  They are made on your PC, so there is nothing to license. Turn them off per clip in **Edit**, or for all clips in **Intro & sounds**, where you can also add your own effects and music.
- **Playthrough videos.** The whole session in order, with dead time and slow parts cut, plus chapters.
- **Your own intro, thumbnail and covers.**
- **Edit any text.** Every title, description, caption, chapter and tag has an Edit button. You can also ask the local AI for small changes.
- **VODs from Kick and YouTube** as well as Twitch, with chat replay for all three.
- **What's new window** after each update.

### Changed
- A new look that matches the logo.

### Note
- The update downloads the voice model for how-to videos once (354 MB).

## [0.2.0] - 2026-12-16

### New
- **Updates in one click.** The app tells you when a new version is out and installs it for you. Your settings, accounts, models and videos are kept.
- **Cinematic clip covers**, made from each clip's real game frame, with a fact-checked headline.
- **Opening hooks.** Every clip opens on its peak moment, then rewinds to the build-up.
- **Free up footage.** Once an edit is posted, free up the disk space it no longer needs.
- **Easier account setup.** A step-by-step guide for each platform, with copy buttons and smart paste. You can move your keys to another PC with one file.

### Changed
- **More exciting titles.** Several title ideas per clip; the local AI picks the one people most want to click. Bland filler is rejected, and every number, time and result must match what you said.
- **Titles in your voice, written for search.** Written in first person, with the game first.

### Fixed
- YouTube chapters no longer repeat a name.
- The description is written as sentences.
- The installer removes old code files when it updates.

## 0.1.0 - 2026-12-16

- The first version. It was not published on this page; run any newer installer over it.

[0.14.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.14.0
[0.13.2]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.13.2
[0.13.1]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.13.1
[0.13.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.13.0
[0.12.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.12.0
[0.11.2]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.11.2
[0.11.1]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.11.1
[0.11.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.11.0
[0.10.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.10.0
[0.9.2]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.9.2
[0.9.1]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.9.1
[0.9.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.9.0
[0.8.1]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.8.1
[0.8.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.8.0
[0.7.3]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.7.3
[0.7.2]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.7.2
[0.7.1]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.7.1
[0.7.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.7.0
[0.6.2]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.6.2
[0.6.1]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.6.1
[0.6.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.6.0
[0.5.1]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.5.1
[0.5.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.5.0
[0.4.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.4.0
[0.3.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.3.0
[0.2.0]: https://github.com/shoq1ab/shazasterman-studio-releases/releases/tag/v0.2.0
