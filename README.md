<p align="center">
  <img src="https://raw.githubusercontent.com/MazenMohamed20/MazenMohamed20/main/assets/21-repo-akama-simple.png" alt="akama-simple" width="100%">
</p>

# Akama Simple (أكمة)

A single-file Arabic web page for prayer times, Quran reading, morning and evening adhkar and a daily wird, with no build step.

This is the simple, single-HTML version of the Akama idea. The full, installable, offline-capable app lives in [akama-app](https://github.com/MazenMohamed20/akama-app).

## الوصف بالعربية

صفحة ويب عربية في ملف واحد: مواقيت الصلاة حسب موقعك، المصحف، أذكار الصباح والمساء، الورد اليومي والمسبحة. بلا إعلانات وبلا خطوة بناء. النسخة الكاملة والمتطورة في مستودع [akama-app](https://github.com/MazenMohamed20/akama-app).

## What it does

- **Prayer times** for the user's location from the Aladhan API, with the Hijri date from the same service.
- **Quran reader:** surah text from AlQuran Cloud, with Uthmani text from the Quran.com API.
- **Morning and evening adhkar** and a **daily wird** page.
- **Tasbih** (digital counter).
- **Location:** detected through IP lookup (`ipapi.co`, falling back to `ip-api.com`) and named with OpenStreetMap Nominatim.
- Right-to-left layout in Cairo font, with a splash screen and mobile viewport settings.
- Settings and progress are stored on the device in `localStorage` under a random per-device id. There are no accounts and no server of its own.

The app needs an internet connection: prayer times, Quran text and location all come from public APIs. There is no service worker, so it does not work offline.

Live: <https://quran-two-orpin.vercel.app/>

## Stack

Plain HTML, CSS and vanilla JavaScript in one file (`index.html`, about 170 KB). Public APIs: Aladhan, AlQuran Cloud, Quran.com, ipapi, ip-api, Nominatim. Fonts from Google Fonts.

## Repository layout

```
index.html                           the whole app
robots.txt, sitemap.xml              search-engine files for the Vercel URL
googleb674a94fd16da913.html          Google Search Console verification file
```

## Run it locally

There is nothing to install. Serve the folder with any static server and open it:

```bash
git clone https://github.com/MazenMohamed20/akama-simple.git
cd akama-simple
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Limitations

- One large file, so it is harder to maintain than the modular app.
- Online only; location accuracy depends on IP geolocation.
- No automated tests.

## Author

Mazen Mohamed Fayez, [@MazenMohamed20](https://github.com/MazenMohamed20)


