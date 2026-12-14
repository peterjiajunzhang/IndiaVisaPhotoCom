# IndiaVisaPhotoCom — marketing site

Live site: **https://india.visaphoto1tap.com/**

| Path | Purpose |
|------|---------|
| `index.html` | Landing with App Store (iPhone) and Google Play (Android) downloads |
| `privacy.html` | Privacy policy (linked from App Store Connect) |
| `sitemap.xml` / `robots.txt` | SEO |
| `VisaPhotoApps/Marketing/India/xiaohongshu/` | Xiaohongshu post previews & export scripts |
| `VisaPhotoApps/Marketing/India/appstore/` | App Store screenshot campaign previews & export scripts |
| `screenshots/` | Real device screenshots (1170×2532), all 6 canonical shots captured |
| `demos/` | Real before/after export pairs (`demo-0N-original.jpg` / `demo-0N-result.jpg`), all 6 captured |


**iOS app repo:** [VisaPhotoApps](https://github.com/peterjiajunzhang/VisaPhotoApps) — scheme `IndiaVisaPhoto`.

Clone on a new machine:

```bash
git clone https://github.com/peterjiajunzhang/IndiaVisaPhotoCom.git
git clone https://github.com/peterjiajunzhang/VisaPhotoApps.git
```

Open **`VisaPhotoApps/README.md`** for full workstation setup.

## Static CSS, icons and images

The homepage and privacy policy no longer load Tailwind or Lucide at runtime. The only third-party script left is the Cloudflare Web Analytics beacon.

- **CSS**: `assets/tailwind.css` is prebuilt with Tailwind CSS v3.4.17 from `index.html` and `privacy.html`, using `tailwind.config.cjs` (the theme that used to be inline in the page) and `assets/tailwind.input.css`. After changing any class in `index.html` or `privacy.html`, rebuild it and commit the output:

  ```bash
  npx tailwindcss@3.4.17 -c tailwind.config.cjs -i assets/tailwind.input.css -o assets/tailwind.css --minify
  ```

- **Icons**: Lucide icons are inline `<svg>` in `index.html`. Licence: `assets/licenses/lucide.txt` (ISC).
- **App icons**: `assets/icons/*.webp` are resized copies of each app's `AppIcon.png`, the same files the US site uses; see `assets/icons/provenance.json`. `AppIcon.png` stays as the favicon and social image.
- **Images**: PNG or JPG files over about 300 kB have a WebP copy next to them, and the page uses the WebP. The originals stay in the repo. Images below the fold use `loading="lazy"` and have their real `width`/`height`.

## 2026-11-17 website update

The previous homepage treated 1000 px and 300 KB as e-Visa portal photo ceilings. The official instructions give a 1 MB JPEG ceiling and the official upload example gives a 350×350 px minimum. The new copy labels the 1000 px and 300 KB figures as app export settings. Preview and retries are free. A JPEG export is a single purchase; the U.S. storefront price is $1.99 USD and local storefronts may differ.

The iPhone download buttons share the App Store Connect campaign `india-website-20261117` with the matching Visa Photo 1-Tap links. The provider token is the one issued for this developer account. The structured app listing URL remains clean.

## Page-level store attribution

Coverage includes 1 pages with existing store actions. Guide indexes, policy and support pages without store links retain their original navigation.

Website attribution uses one campaign for each canonical page and destination app. Repeated links to the same app on a page share its campaign. iPhone links retain the developer's existing provider token. Google Play uses its supported campaign parameter for eligible US links. The previous shared campaigns remain in deployment history and existing campaign records.

Direct store links still work if the counter cannot load. A real store link click sends the canonical page path and store/app target to a first-party counter. It uses no cookies or user/device identifiers, sends no photos, and stores aggregate counts. Automated checks use a separate QA flag. The counter records supported browser activations of direct store links. Store reports provide downloads when their reporting thresholds are met. Choosing a country site attributes the eventual download to the page that links directly to the store. [Website analytics disclosure](https://us.visaphoto1tap.com/privacy.html#website-analytics)

## 2026-12-13 homepage desktop QR

On screens 1024 px and wider, the bottom download section shows a QR code (`assets/qr-home.png`) to the right of the store badges, captioned "Scan with your phone". It opens `https://india.visaphoto1tap.com/get/?p=home`. The new `/get/` page sends iPhone and iPad visitors to the App Store and Android visitors to Google Play with campaign `web-in-en-home-india` (Google Play source `in_website`, `utm_medium=qr`); any other `p` uses `web-in-get-india`. WeChat, QQ and Weibo in-app browsers and desktop browsers see both store badges. The page is `noindex` and not in the sitemap. Below 1024 px the QR is hidden and the section is unchanged. The markup matches the China site: one `.home-qr` wrapper plus a small rule in the page's `<style>`.
