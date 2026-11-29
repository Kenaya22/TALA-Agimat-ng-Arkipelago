# Developer Prompt — TALA: Agimat ng Arkipelago (v36)

## Context
You are working on **Tala: Agimat ng Arkipelago**, a pixel-art adventure RPG by **K & A Studios**.
The whole game is one file, `index.html` (current build v35.1). All art is embedded as base64 WebP.
It runs in any modern browser on desktop and phone, with touch controls and English and Tagalog.

The current boot flow is:
1. **K & A splash** (`#ka`): background image `#kaBgImg`, studio logo `#kaLogoImg`, tagline `#kaTag`
   ("Stories of the Islands" / "Mga Kuwento ng Kapuluan"), and the word "presents" (`#kaPre`).
   It closes after 3.2 s or on tap (`kaSplash()`).
2. **Loading screen** (`#ldg`): a random background (`AS2` / `LDP`), a "DID YOU KNOW?" tip card,
   a progress bar (`#ldFill`) and a percent (`#ldPct`) (`loading13x()`).
3. **Home / title screen** (`#title`): the TALA logo, then Continue, Load Game, New Game, Settings,
   Credits · K&A, an English/Tagalog switch, and the footer "v35 · © K & A Studios".

There are three tasks below. Do them in order and don't break anything that already works.

---

## Task 1 — Make the game downloadable and installable (same as HNK)
Players must be able to **download and install the game on their phone or PC and play it offline**,
the same way our HNK game does.

1. **PWA install**
   - Add `manifest.webmanifest` with name "Tala: Agimat ng Arkipelago", short_name "TALA",
     `display: "fullscreen"` (fallback `standalone`), `orientation: "portrait"`,
     and theme/background colors that match the K & A splash.
   - Icons: 192×192, 512×512, a 512×512 maskable icon, and a 180×180 `apple-touch-icon`.
     Make all of them from **IMG-6 (app icon)**.
   - Add `sw.js`, a service worker that caches `index.html`, the manifest and the icons on install
     (cache-first, versioned cache name such as `tala-v36`, old caches deleted on activate)
     so the game runs fully **offline** after the first visit.
   - Link the manifest and register the service worker from `index.html`.
2. **"Download / I-download" button on the home screen**
   - Android/Chrome/Edge/desktop: catch `beforeinstallprompt` and show the install prompt when the button is tapped.
   - iPhone/iPad (Safari has no install prompt): show a small popup in the game's own frame style:
     "Tap **Share** → **Add to Home Screen**" (also in Tagalog).
   - Hide the button when the game is already installed (`display-mode: standalone` / `fullscreen`).
   - Fallback for everyone: an "offline file" option that saves a copy of `index.html`
     (`Tala-Agimat-v36.html`) to the device via a Blob download.
3. **Android APK (optional but preferred, like HNK)**
   - Wrap the hosted PWA as a TWA with Bubblewrap, or use Capacitor, and produce a signed
     `Tala-Agimat-ng-Arkipelago-v36.apk`. Write the build steps in the README.
4. **Hosting:** deploy on GitHub Pages (HTTPS is required for install and offline).
   Put the play/download link at the top of the README.

---

## Task 2 — New K & A Studios splash and loading page
Rebuild the splash and loading screens with the images I'm providing.

**Splash (`#ka`)**
- Full-screen background **IMG-2**, `object-fit: cover`, no stretching, and it respects phone
  notches (`env(safe-area-inset-*)`).
- Centered **IMG-1 (K & A Studios logo)**: fades and scales in (0.9 → 1.0) over about 0.8 s,
  with a soft glow or light sweep across it once.
- Under the logo: the tagline "Stories of the Islands" / "Mga Kuwento ng Kapuluan".
  Near the bottom: "presents" / "nagtatanghal".
- Length: about 3 s. Tapping skips it. It cross-fades into the loading screen (no black flash).
- Optional: a short studio sound (a gong or kulintang hit), played only after the first user tap
  because browsers block autoplay. It must respect the Music/SFX settings.

**Loading (`#ldg`)**
- Background **IMG-3** (one or more images; if more than one, pick at random and don't repeat the last).
- **IMG-4 (TALA game logo)** at the top.
- Keep the "DID YOU KNOW?" / "ALAM MO BA?" tip card in the current frame style.
- A progress bar styled to match the art (gold or wood), with a percent, and a small animated
  icon (a spinning agimat or a sailing balangay) riding the bar.
- It must fade out into the home screen. Keep the behavior where `loading13x()` resolves when the
  fade-out starts.

---

## Task 3 — New home page (`#title`)
- Background **IMG-5**, with slow, light motion (parallax drift, waves or fireflies) that doesn't
  hurt performance on low-end phones.
- **IMG-4 (TALA logo)** at the top with a gentle float animation.
- Button order: **Continue** (only if a save exists, shows save info) → **New Game** → **Load Game** →
  **Download / I-download** (from Task 1) → **Settings** → **Credits · K&A**.
  Buttons use the existing `.btn.frame` style, or **IMG-7** as a 9-slice button frame if provided,
  and have press/hover states.
- Keep the English/Tagalog switch. Every new text must have both languages.
- Footer: "v36 · © K & A Studios" with the small K & A logo (IMG-1).
- Thumb-friendly on phones (portrait first) and still looks good on desktop and landscape.

---

## Images I will provide
| Slot  | What it is                         | Used in                      |
|-------|------------------------------------|------------------------------|
| IMG-1 | K & A Studios logo (transparent PNG) | Splash, home footer, credits |
| IMG-2 | Splash background                  | `#ka`                        |
| IMG-3 | Loading background(s)              | `#ldg`                       |
| IMG-4 | TALA game logo (transparent PNG)   | Loading, home                |
| IMG-5 | Home page background               | `#title`                     |
| IMG-6 | App icon (square, 1024×1024)       | PWA icons, APK icon          |
| IMG-7 | Button frame (optional)            | Home buttons                 |

Convert every image to **WebP** (quality around 80, max 1080 px on the long side for backgrounds)
and embed it as base64 in `index.html` like the existing art, so the offline HTML copy still works.
Icons can be separate PNG files in `/icons/`.

---

## Rules
- **Do not break saves.** Keep all `localStorage` keys and the save format as they are.
- Keep the game working when `index.html` is opened directly from the file system (no service worker there; just skip it).
- No external CDNs or fonts that need the internet. Everything must work offline.
- Keep the existing Settings (Music, SFX, Language) working on all new screens.
- Splash + loading + home must reach an interactive state in under about 5 s on a mid-range phone.
- Bump the version to **v36** everywhere (title footer, cache name, README).
- Update the README with: play link, how to install (Android / iPhone / PC), APK download, and what changed in v36.

## Done when
- [ ] Chrome on Android shows "Install"; the installed game opens fullscreen with the new icon.
- [ ] iPhone shows the Add to Home Screen popup, and the game works from the home screen.
- [ ] With airplane mode on, the installed game still opens and plays.
- [ ] The offline HTML download opens and plays.
- [ ] The APK installs and runs (if Task 1.3 is done).
- [ ] The splash shows the K & A logo on IMG-2, can be skipped by tap and cross-fades to loading.
- [ ] The loading screen shows IMG-3, the TALA logo, tips and an animated progress bar.
- [ ] The home page shows IMG-5, all buttons work, and EN/TL text switches correctly.
- [ ] Old v35 saves still load in Continue/Load Game.
