# Canterbury School Registration - Play Store package

Files: index.html (the form), manifest.webmanifest, sw.js, icons/, privacy.html, .nojekyll,
feature-graphic-1024x500.png (Play Store feature graphic).

## 1. Put it online (HTTPS, at the ROOT of a domain)
Best: a subdomain such as https://register.canterburyschools.com (ask your web vendor, Rynow Infotech,
to point it to a host, or use GitHub Pages with a custom domain).
Quick test: upload these files to a GitHub repo, Settings > Pages > deploy from main branch.
(Play Store needs the app at a domain root, so use a custom domain or a <username>.github.io repo.)

## 2. Make the app bundle
1. Go to https://www.pwabuilder.com and enter your form's address.
2. Click Package for stores > Android > Google Play.
3. Package ID e.g. com.canterburyschools.admission ; App name: Canterbury School Registration.
4. Choose "Create new signing key". DOWNLOAD and BACK UP the key + password - you cannot update the app without it.
5. Download the zip: it contains the .aab (upload this), the signing key, and assetlinks.json.
6. Place assetlinks.json at https://<your domain>/.well-known/assetlinks.json (removes the browser address bar).

## 3. Play Console (play.google.com/console)
- Developer account (one-time US$25; school/organisation account recommended).
- Create app > upload the .aab to Production (or testing first).
- Store listing: icon icons/icon-512.png, feature-graphic-1024x500.png, at least 2 phone screenshots (take on a phone).
- Privacy policy URL: https://<your domain>/privacy.html
- Data safety form: declare name, email, phone, address, date of birth collected for app functionality; not sold; sent to the school.
- Target audience: 18+ (parents). Content rating questionnaire. Contact email.
