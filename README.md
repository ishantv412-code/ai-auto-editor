# 👑 AI Auto Editor — v15 GOD LEVEL

**Ek upload, sab automatic, 100% FREE. Koi paid API nahi, koi watermark nahi.**

- 🎬 **Video se Video** — purani video ko naya upgraded version banao
  (Trending / Romantic / Attitude / Cinematic + GitHub se aaye naye styles)
- 📸 **Photo se Video** — 6 templates upar hi: Lovely Couple, Trending
  Reel, Birthday, Wedding, Attitude, Travel
- 🔊 **Sound se Video** — gaane ya voice recording se seedha video
- 🤖 **Avatar Video** — apni photo + script, avatar bolega, voice effects
- 🎵 **Latest Song picker** — Latest Auto / Phone Latest / Online Free
  Latest / Trending Style, ek tap mein gaana chuno
- 🆓 **Sab free alternatives** — SFX, hashtags, GIF, cover, compress,
  enhance, blur background, SRT+VTT+EDL export, scene detection
- ✂️ Silence/mistake auto-cut • 🎧 voice cleanup • 💬 **Hinglish captions**
  (Roman Hindi, AI awaaz sun kar khud likhta hai — whisper.cpp, on-device)
- 🎵 Latest song khud lagta hai (phone ka latest / online free CC /
  trending-style free tracks) • 🔍 smooth zooms, smooth cuts

## 🔄 Self-Improve system (ye repo isiliye hai)

App is repo se connect hota hai aur khud better hota rehta hai:

| Kya | Kaise |
|---|---|
| Naya version check | App `config.json` + GitHub Releases check karta hai, naya version ho toh bata deta hai, ek tap download |
| Same-time bug fix | `config.json` mein toote feature ko `false` kar do — sab phones par turant band, bina naya APK |
| Naye styles/templates | `config.json` ke `stylePresets` / `captionTemplates` app mein khud jud jate hain |
| Defaults badlo | Music volume, caption size, default style/song, announcement banner |
| App seekhta hai | Tumhari pasand phone par hi seekhta hai (server par kuch nahi jata) |
| Self-healing | Feature 3 baar fail = app khud band karke bata dega, edit rukega nahi |

**Sach:** Android app apna code khud badal kar install nahi kar sakta
(security). Naya code/feature ke liye naya APK lagega — app bata dega aur
download ek tap mein hoga. Baaki sab upar wala bina APK ke khud hota hai.

## 🚀 Repo setup (5 minute)

1. Ye folder ki saari files apne public GitHub repo `ai-auto-editor` mein upload karo.
2. App mein **Advanced → Self-Improve** mein repo URL daalo:
   `https://github.com/tumhara-username/ai-auto-editor`
3. **Repo Save Karo + Update Check Karo** dabao. Bas!
4. Naya version: Release banao (tag `v15` jaisa), APK attach karo, aur
   `config.json` mein `latestVersionCode` badha do.

⚠️ **Password/token app mein kabhi mat daalna** — sirf repo URL chahiye.
App sirf public files padhta hai.

## 📁 Files / Layout

- `config.json` — live remote config (app yahi padhta hai)
- `presets.json` — styles/templates library (config mein copy karke live karo)
- `docs/EXECUTION-PLAN.md` — Phase 1-5 plan + commit messages
- `android/README.md`, `shared/README.md` — layout notes
- `.env.example` — koi API key nahi, sirf repo URL
- `CHANGELOG.md`, `.gitignore`

## ▶️ One-command setup
Repo banao → is folder ki files upload karo → app Advanced mein repo URL
daalo → "Repo Save Karo + Update Check Karo". Bas, app khud better hoga.

## 📚 Free open-source jo app mein use hue

- [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT) — auto Hinglish captions
- [rsms/inter](https://github.com/rsms/inter) (OFL) — Inter font
- AndroidX Media3 (Apache-2.0) — export/effects • ML Kit (free, on-device)
- Archive.org Creative Commons — online free songs

Copyrighted film gaane auto-download nahi hote (illegal hai) — app phone ke
latest songs, online free songs ya trending-style free tracks khud lagata hai.
