# ScrollStudy on iPhone: free setup

How it works: when you open Instagram (or TikTok), a built-in iPhone automation opens ScrollStudy in Safari first. You answer one study question, then tap **Back to scrolling →** to go back to Instagram. If you've had a question in the last 10 minutes, it lets you straight through.

Everything here is free. You need any iPhone on iOS 17 or later.

---

## Part 1: Put ScrollStudy online (once, free, about 5 minutes)

The app is two files, `index.html` and `icon-180.png`. They need a web address your phone can open. GitHub Pages hosts them for free:

1. Make a free account at **github.com**.
2. Click **+ → New repository**. Name it `scrollstudy`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` and `icon-180.png`, then click **Commit changes**.
4. Go to **Settings → Pages**. Under "Branch", pick **main** and **/(root)**, then click **Save**.
5. Wait about a minute. Your app's address is `https://tomasaisgut.github.io/scrollstudy/`

## Part 2: Set up the app on your iPhone

1. Open your address in **Safari** on your iPhone.
2. Add something to study. Any of these works:
   - **Study material:** paste class notes, tap **📄 Add a PDF**, or tap **▶️ Add a YouTube video** and paste its transcript. ScrollStudy makes free fill-in-the-blank questions from this, with no API key needed.
   - **Flashcards:** one per line, `question | answer`.
   - **AI (optional, paid):** a Claude API key from console.anthropic.com unlocks AI-written questions on any topic, the **🤔 Need help?** tutor, the **🧭 study coach** that helps you work out what to study, and reading scanned PDFs.
3. Tap **Save and quiz me →** to check it works.

> Do the setup in Safari, not in a Home Screen icon. iPhones keep Home Screen web apps' settings separate from Safari's, and the automation opens Safari.

## Part 3: The automation (the part that pops up the quiz)

Open the **Shortcuts** app (it comes with every iPhone) → **Automation** tab → **+** → **App**.

- **App:** choose **Instagram**. You can add TikTok too, or make a second automation for it.
- Tick **Is Opened**.
- Choose **Run Immediately** and turn **off** "Notify When Run".
- Tap **Next** → **New Blank Automation**, then add these actions in order. Search for each action's name in the search bar at the bottom.

| # | Action | Set it to |
|---|---|---|
| 1 | **Get File from Folder** | Folder: **Shortcuts**. File path: `scrollstudy-last.txt`. Turn **off** "Error If Not Found". |
| 2 | **If** | Input: **File** → condition **has any value** |
| 3 | ↳ **Get Dates from Input** | Input: **File** |
| 4 | ↳ **Get Time Between Dates** | From **Dates** to **Current Date**, in **Minutes** |
| 5 | ↳ **If** | **Time Between Dates** · **is less than** · `10` |
| 6 | ↳↳ **Stop This Shortcut** | |
| 7 | ↳ **End If** *(added automatically)* | |
| 8 | **End If** *(added automatically)* | |
| 9 | **Format Date** | **Current Date** → Date Format **ISO 8601** |
| 10 | **Save File** | Save **Formatted Date** to folder **Shortcuts**, subpath `scrollstudy-last.txt`. Turn **on** "Overwrite If File Exists" and **off** "Ask Where to Save". |
| 11 | **Open URLs** | `https://tomasaisgut.github.io/scrollstudy/?app=instagram` |

For TikTok, make the same automation but end the link with `?app=tiktok`.

Change `10` in step 5 to quiz more or less often. For example, `5` means at most one question every 5 minutes.

**Why the 10-minute check matters:** tapping "Back to scrolling" opens Instagram again, which would set off the automation again. The check stops that loop.

---

## What to know
- **It quizzes you when you open Instagram, not mid-scroll.** iPhones don't let any app (free or paid) see scrolling or pop up over Instagram.
- **Free without a key:** questions from your notes, PDFs and YouTube transcripts, plus flashcards. **AI features** use your own Claude API key, which is saved only on your phone.
- **YouTube transcripts** have to be copied from YouTube by hand. YouTube doesn't let other apps download them.
- **Sharing it:** send anyone your link plus this guide and it works for them too, on any iPhone, anywhere. It never touches Instagram's app, servers or your account, so it doesn't break Instagram's rules.
- **Not tested on a real iPhone yet.** If "Back to scrolling" doesn't open Instagram or TikTok, or a Shortcuts step looks different on your phone, tell me what you see.
