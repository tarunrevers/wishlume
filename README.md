# 💌 Wishlume

**A 3D New Year letter you can send as a link, with your song, your words and fireworks.**

🔗 Live site: `https://YOUR-USERNAME.github.io/wishlume/`

---

## ✨ Features

| Feature | What it does |
|---|---|
| 🌌 3D particle sky | Forms “2027”, a galaxy, a heart and names |
| 🏡 Three worlds | Gold for family, pink for love, blue for friends |
| 🏮 Family lanterns | Names float up on lanterns, each with a blessing |
| 🕰️ Time apart | Starts your message based on when you last talked |
| 🎭 Moods | Four moods for each world |
| ✉️ 3D envelope | ❤️ seal for love, 💙 seal for friends |
| 🎵 Your song | A YouTube link with start and end times |
| 🔤 Word show | Words fly in letter by letter |
| 🎆 Fireworks | Play at the end, and tapping adds more |

## 📤 How to send a wish

1. Choose **My family**, **My friend** or **My love**. For family, pick who it is for and add everyone’s names, separated by commas.
2. Pick how long since you talked.
3. Pick your mood.
4. Enter your name and their name.
5. Edit the message (up to 400 characters).
6. **Optional:** paste a YouTube link.
   - Start and end accept `0:45` or `45`.
   - Press **▶ Test song part** to check it.
   - With no end time, the show lasts 60 seconds. With no song, it lasts 30 seconds.
7. Press **Preview** to see what they will see.
8. Press **Copy magic link** or **WhatsApp**.

## 📥 What your person sees

1. A floating envelope. They tap it to open.
2. Your letter, with their name in 3D.
3. After a short reading time (or **🎵 Start now**), the letter spins away.
4. The song and the word show begin.
5. Fireworks. They can tap the sky, press **Play again** or **Send one back**.

💡 Tapping the background scatters the particles.

## 🚀 Setup on GitHub Pages

1. In `index.html`, `sitemap.xml` and this file, replace every `YOUR-USERNAME` with your GitHub username.
2. Create a **public** repository named `wishlume`.
3. Upload `index.html`, `sitemap.xml` and `README.md`.
4. Go to **Settings → Pages → Deploy from a branch**.
5. Choose `main` and `/ (root)`, then **Save**.
6. Wait a few minutes and open your live site.

**Optional:** add the site to [Google Search Console](https://search.google.com/search-console) and submit `sitemap.xml`. This helps Google find it but does not guarantee a ranking.

## 🛠️ Troubleshooting

| Problem | Try this |
|---|---|
| Grey box with a sad page icon | Open the live site directly, turn off ad blockers or change network |
| Video does not start | Tap ▶ on the video |
| Error 153 | Use the `github.io` address, not a downloaded file |
| Video unavailable | Use another upload of the song |
| Words run ahead of the song | Press **Play again** |
| No 3D effects | Check your internet and try an updated browser |
| Old version still showing | Wait a few minutes, then refresh |

## 🔒 Privacy

Your names, message and song choice are stored inside the link. Anyone who has the link can read them, so don’t include passwords or private details.

## 🧩 Built with

HTML, CSS, JavaScript, [Three.js](https://threejs.org), Google Fonts and the YouTube player. No server or sign-up is needed.
