# SAM Downloader

**Download Everything** — video, audio and images from YouTube, Facebook,
Instagram, TikTok, X (Twitter) and Pinterest, in a clean Apple-style design.

## ⬇️ Download

Get the latest APK from the
[**Releases**](https://github.com/sakibkibrias/SAM-Downloader/releases) page
and install it on your Android phone. New versions can also be installed
from inside the app (Settings → Check for updates) once published here.

## 📱 Screenshots

Design previews of every page (the app's approved UI design):

| Home | Choose format | Downloads |
|---|---|---|
| ![Home](images/home.webp) | ![Choose format](images/format.webp) | ![Downloads](images/downloads.webp) |

| Library | Settings | Notifications |
|---|---|---|
| ![Library](images/library.webp) | ![Settings](images/settings.webp) | ![Notifications](images/notifications.webp) |

## ✨ What's new in 3.3

- Turbo connections raised from 50 to **100**
- Customize connections in Settings → Download → Connections: type any
  value from 1 to 100, use − / + to move 5 at a time, use the slider,
  or tap a quick value (15, 21, 32, 59, 100)
- Progress line segments adapt to your chosen connection count
  (100 tiny segments, 32 segments, and so on)
- More connections is not always faster — server, range support and
  your network decide; small files use fewer parts automatically

## Version 3.2

- Facebook video download fixed: video/reel/share links never return
  thumbnail-only anymore — routes race in parallel (reel route first),
  share and fb.watch links resolve to the real video, and the Video
  option with qualities shows again
- Share popup is instant: sharing from Facebook (or any app) shows the
  sheet immediately with a skeleton, options fill in fast, download
  runs in the background while you stay in the app
- Faster extraction: gzip pages and shorter per-route timeouts

## Version 3.1

- Instagram downloads work **without login**: direct anonymous routes
  first, then an embed-fixer fallback to the real Instagram CDN video.
  No Instagram login anywhere in the app; old stored sessions are cleared
- Downloads list now shows the actual video thumbnail, with a small
  platform icon badge in its corner — no more big platform logo

## Version 3.0

- Simpler: only Home and Settings tabs — Downloads now live on Home
  where Platforms used to be; Library, Account and Privacy & Browser
  sections removed
- Settings profile: big round photo + name + Edit profile; scrolling
  smoothly collapses it into a small pinned card, scrolling back to
  the top expands it again. Photo/name saved only on your phone
- Snow on the SAM Downloader title kept, smooth Apple-style animation
  everywhere

## Version 2.9

- In-app browser fixed: YouTube, Facebook, Instagram, TikTok, X, Google
  and Telegram pages load again — the ad blocker no longer blocks whole
  platform domains by mistake
- No more ghost/double text when scrolling Settings or switching pages
- "Device fingerprint" label shows in full, value underneath
- Account pages are proper sub-pages; Logout really logs out and the
  row flips to "Not logged in" immediately
- Light splash screen on launch

## Version 2.8

- VPN connect fixed: configs missing the optional tls-crypt block no
  longer fail with a raw parser error; a bad server automatically
  falls through to the next server for the same country
- Apple-smooth page switching: tab pages fade gently (no abrupt jump,
  no left/right slide); sub-pages slide in from the right and slide
  back out to the right with the back button

## Version 2.7

- Page transitions cleaned up (slide removed from tab switching)

## Version 2.6

- Snow toggle now truly pinned to the extreme right on every Android
  screen size (root-cause layout fix), QR below it right-aligned

## Version 2.5

- VPN locations show instantly (bundled server list, works offline),
  then refresh in the background with automatic fallback
- Snow toggle pinned to the extreme right of the Home header, QR below it

## Version 2.4

- Home grid: Google, Telegram and Add link now always visible on screen
- Gentle medium snowfall, snow blended thinly on the title letters,
  small snow toggle, QR button matches Night theme
- Library search dark in Night mode, cleaner Settings scrolling
- VPN servers: 15-second timeout with Retry, saved servers shown offline

## Version 2.3

- Snow gyro: tilt the phone and title snow slides/falls that way; shake sheds it down
- VPN loading is inline only (no popups), with retry on failure
- Telegram + Add link back on Home beside Google
- Cleaner page transitions, fixed Library tab contrast, About page

## ✨ Features

- **Video / Audio / Image** — download each separately from every platform
- **All qualities** — up to 8K where available, highest quality preselected
  as *Recommended*
- **Turbo download** — up to 50 connections in one progress line,
  pause/resume, live speed, no artificial speed limit
- **Fast sound-adding** — YouTube video + audio merged in seconds
- **In-app browsing** — open YouTube, Facebook, Instagram, TikTok, X,
  Pinterest and Google Search inside the app and download from there
- **Accounts** — optional login for every platform, inside the app
- **Library** — grid of your downloads, bulk select & delete with confirmation
- **Notifications** — live percent, MB, speed and time while downloading
- **Wi-Fi / mobile data** — choose which network downloads may use
- Apple-style light design, smooth iOS-like animations
- **Share popup** — share from any social app and pick format/quality in a
  popup over that app; the download runs in the background
- **Day / Night knob** in Settings, **Winter snow mode** on Home
  (swipe the title or shake the phone to drop the snow)
- **QR scan** button and **custom link tiles** with the site's own logo
- Exact free + used storage shown in Settings
- **Privacy & Browser** — ad blocker (EasyList + EasyPrivacy, inside the
  app's browser), VPN (choose a country, OpenVPN), device fingerprint
  (148 Android / iPhone / Windows / Mac / Tablet profiles + your own
  custom profiles) and incognito mode

## 🆕 Version 2.2

New **Privacy & Browser** section in Settings: ad blocker for the in-app
browser (EasyList + EasyPrivacy filter lists), VPN with country choice
(VPN Gate servers, OpenVPN engine), device fingerprint with 148 profiles
(Android, iPhone, Windows, Mac, Tablet) plus custom profiles, and
incognito mode. Settings choices now open as clean Apple-style sub-pages
instead of popups, with Library/download timer and toggle fixes.

## Version 2.1

Settings alignment rebuilt, Day/Night knob, Winter snow mode, QR button,
custom link tiles (Telegram included), share popup over social apps,
exact storage display, new app icon.

## Notes

- Download only content you own or have permission to download.
- Some platforms may ask you to log in (inside the app) before a video
  can be fetched.
- Speed depends on your internet line and the platform's server; the app
  itself sets no speed limit.

---

© 2026 SAM Downloader / Sami. All rights reserved.
