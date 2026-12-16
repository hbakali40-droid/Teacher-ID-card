# Teacher ID Card Maker | اساتذہ کارڈ ساز

A free, single-page web app that makes printable teacher ID cards in the browser: Urdu front, English back.
No login and no server. Everything is saved in the user's own browser.

تیار کنندہ: حمزہ مشتاق حسین بکالی

## Features
- Photo from live camera, phone camera or gallery
- Front: institute name band, logo, address strip, name, father's name, designation (عہدہ), effective date (تاریخ تنفیذ), manager signature line
- Back (English): name, father's name, date of birth, N.I.C, designation, address, phone and email footer
- Designation list: قاری ناظرہ، قاری حفظ، مدرس، مہتمم، ناظم، نائب ناظم، باورچی، خادم، معلم، چمچا (the English title fills in automatically)
- Watermark of the full logo with the institute name, exactly at the center of the card (can be hidden or replaced)
- Design menu: institute names, addresses, phone, email, colors and themes, logo framing, watermark, Thuluth-style name font
- Long names shrink to fit; name and address strip are centered
- Saved records with search, backup and restore file
- Print (CR80 card size on A4) and direct PDF download
- Light and dark theme, works offline after the first visit

## Put it on GitHub Pages (free)
1. Create a new **public** repository (for example `teacher-id-card`).
2. **Add file > Upload files**, add all the files from this folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) and click **Commit changes**. The main file must be named exactly `index.html`.
3. **Settings > Pages > Deploy from a branch > main > / (root) > Save**.
4. After about a minute the app is at `https://<your-username>.github.io/<repository-name>/`.
5. Open it in Chrome or Safari. On a phone use **Add to Home Screen**.

## Notes
- The Urdu and English fonts load from Google Fonts, so open the page online at least once.
- Records and the design are stored only in that browser. Use the backup button regularly.
- GitHub Pages is meant for projects, not for running a paid service.
