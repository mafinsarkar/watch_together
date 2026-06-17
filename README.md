# 🎬 WatchTogether — Free Sync Movie App for Long Distance Couples

Watch movies in perfect sync with your partner, no matter where you are. Free forever, no sign-up required.

## ✨ Features
- 🔄 **Real-time sync** — play, pause, and skip stay in sync automatically
- 🎬 **Works with Google Drive, Dropbox, or any direct video URL**
- 💑 **Room system** — create a room, share the code, done
- 🔒 **Private** — only playback position is synced, video never uploads anywhere
- 📱 **Mobile friendly**

## 🚀 Deploy for Free on GitHub Pages (5 minutes)

1. **Create a new GitHub repository** (e.g. `watchtogether`)
2. **Upload `index.html`** to the repository root
3. Go to **Settings → Pages**
4. Under "Source", select **Deploy from a branch → main → / (root)**
5. Click **Save**
6. Your app will be live at: `https://YOUR-USERNAME.github.io/watchtogether/`

That's it! Share the link with your partner. 🎉

## 🎬 How to Use

### Step 1 — Create a Room
- Open the app, enter your name, click **Create Room**
- A room code like `MOON-42` is generated
- Share the code with your partner

### Step 2 — Your Partner Joins
- Partner opens the same URL
- Enters their name + your room code
- Clicks **Join Room**

### Step 3 — Load a Movie
- Paste a video URL in the URL bar and click **Load**
- Works with:
  - **Google Drive**: share link (the app converts it automatically)
  - **Dropbox**: change `?dl=0` to `?raw=1` in the link
  - Any direct `.mp4` link

### Step 4 — Watch Together ❤️
- Press Play — it syncs automatically!
- Skip, pause — all synced in real-time

## 📁 Google Drive Instructions

1. Upload your movie to Google Drive
2. Right-click the file → **Share** → set to **"Anyone with the link"**
3. Copy the share link (`https://drive.google.com/file/d/FILE_ID/view`)
4. Paste in the app — it auto-converts to a direct link!

> ⚠️ Note: Google Drive has download quotas for large files. For large movies, Dropbox or a direct link works better.

## 💡 Tips

- Both of you need to have the **same video file** loaded
- If sync drifts, just press play/pause — it re-syncs
- Works best on Chrome or Firefox

## 🛠 Tech Stack

- Pure HTML/CSS/JavaScript — no framework, no build step
- [Gun.js](https://gun.eco) — free decentralized real-time sync (no server needed!)
- GitHub Pages — free static hosting

## 💜 Made with love for long-distance couples
