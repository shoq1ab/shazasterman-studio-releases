# Privacy

Shazasterman Studio runs on your own PC. It has no account of its own and no telemetry: nothing about how you use it is sent to us, unless you turn on problem reports yourself (last row of the table).

## What stays on your PC
- **Your VODs and recordings:** they are read, never modified.
- **Your edits:** videos, thumbnails and text.
- **Your how-to scripts and the AI voice audio.**
- **All AI processing:** speech-to-text, the language model, the voice and the image models.
- **Your account keys and sign-ins**, kept in the app's private folder on your PC.
- **Your Twitch sign-in, only if you connect Twitch.** You sign in on Twitch's own page, so the app never sees your password. What it keeps can open your whole Twitch account, so it is encrypted for your Windows user and used only to download VODs. **Disconnect** deletes it from your PC.
- **The numbers on the Analytics page** (views, likes, followers and so on), kept in the same folder.

## When the app uses the internet
| When | What it contacts | Why |
|---|---|---|
| Setup and updates | GitHub, Hugging Face, PyPI and each tool's official download page | To download the pinned tools and models, with checksum checks |
| Once a day | This GitHub page | To see if there is a new version |
| You paste a VOD link | Twitch, Kick, YouTube or the site you named | To download the video and its chat replay |
| You paste a Twitch link after you connected Twitch | Twitch | To check your sign-in and download the VOD as you, in the quality your account can watch. Nothing is posted or changed there |
| You press **Send** | The platform you chose (YouTube, TikTok, Instagram or Facebook) | To upload that one video to your own account |
| You connect an account | The platform you chose | To sign you in and check that uploads will work |
| About every 6 hours while the app is open, and when you press **Refresh** on the Analytics page, once an account is connected | The platforms you connected | To read your own posts' numbers. Nothing is posted or changed there |
| Only after you entered a reporting code in **Feedback**: when something goes wrong, when you send feedback, and about every 30 minutes for answers | A private GitHub repository of the developer | To send the error, its logs, the app's version and settings and your PC's parts. Keys, sign-ins, account names, e-mail addresses and the Windows user name are taken out first. The names and links of your videos, and text the app wrote for them, can be in the logs. Others who test the app with a code could open the reports too. Turn it off in **Feedback** at any time |

Nothing else is sent anywhere. Posting happens only when you press **Send**, and only to accounts you connected yourself.
