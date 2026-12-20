# NaviGazer app — put it online and install it (about 15 minutes)

You do this once. After that, NaviGazer is an app on your phone with its own icon, it works with no signal, and it updates itself.

## The 7 files in this package
Upload all 7, exactly as named, all in the same place (no folders):

| File | What it is |
|---|---|
| index.html | The app itself |
| sw.js | Lets the app work offline and update itself |
| manifest.webmanifest | Makes it installable (name, colours, icon) |
| icon-192.png, icon-512.png, maskable-512.png | App icons |
| apple-touch-icon.png, favicon-32.png | Small icons for iPhone and browsers |

## 1. Make a free GitHub account
Go to github.com and sign up (free). Remember your username.

## 2. Create the repository
1. Tap **+** (top right) → **New repository**.
2. Name: `navigazer`
3. Choose **Public**. (Free GitHub Pages needs a public repository. Only the app’s code is visible; your jobs, crew and notes stay on your phone and in your own Supabase account, protected by your sign-in.)
4. Tick **Add a README file** → **Create repository**.

## 3. Upload the files
1. In the repository: **Add file** → **Upload files**.
2. Choose all 7 files (on Android: unzip the package first in Files, then select them).
3. Tap **Commit changes**.

## 4. Switch on GitHub Pages
1. **Settings** → **Pages** (left menu; on a phone, scroll the settings list).
2. Source: **Deploy from a branch**. Branch: **main**, folder **/(root)** → **Save**.
3. Wait 1–2 minutes. Your app address appears at the top: `https://YOUR-USERNAME.github.io/navigazer/`

## 5. Install it
- **Android (Chrome):** open the address → menu **⋮** → **Install app** (or **Add to Home screen**). NaviGazer also shows an install card under **More**.
- **Windows laptop (Chrome or Edge):** open the address → the install icon at the right of the address bar.
- **iPhone (Safari):** Share → **Add to Home Screen**.

Open it once while online so it saves itself for offline use. After that it works at sea.

## 6. Bring your data across (important)
The installed app starts empty, because it lives at a new address. Do one of these:
- **Sync (easiest):** in the old copy, check **More → Sync** shows you are signed in and synced. In the new app, sign in to Sync with the same email: everything comes down.
- **Backup file:** old copy → **More → Backup** → save the file. New app → **More → Backup** → restore that file.

## Updating later
When Claude makes a new version, you get a new `index.html` and a new `sw.js`.
1. Repository → **Add file** → **Upload files** → choose both → **Commit changes**.
2. Next time the app is opened with internet, it shows **“A new NaviGazer version is ready” → Update now**. Your data stays.

## Good to know
- Keep using the claude.ai NaviGazer for building and testing new features; the installed app is the one you use on board.
- An Android APK can be made later from this same app if you want phone notifications or a Play Store listing.
