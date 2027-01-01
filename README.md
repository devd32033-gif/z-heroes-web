# Z Heroes website (GitHub Pages)

This folder is a ready-to-publish static website for **Z Heroes** by
**Aacrazy Enterprises** (`aacrazyenterprises@gmail.com`).

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page with links |
| `privacy.html` | Privacy Policy (device data, Google sign-in + cloud save, AdMob ads, purchases, deletion) |
| `delete-account.html` | Account and data deletion page (required by Google Play for apps with sign-in) |
| `app-ads.txt` | AdMob app-ads.txt verification file (publisher `pub-2698531881286039`) |
| `style.css` | Shared style for all pages |

## Publish on GitHub Pages

1. Create a GitHub repository (for example `z-heroes`) and upload the app
   project with this `docs/` folder inside.
2. On GitHub: **Settings → Pages**.
3. Under **Build and deployment**: Source = **Deploy from a branch**,
   Branch = **main**, Folder = **/docs**. Save.
4. Wait 1–2 minutes. Your site is at:

   `https://<your-github-username>.github.io/z-heroes/`

   - Privacy Policy:    `https://<your-github-username>.github.io/z-heroes/privacy.html`
   - Delete Account:    `https://<your-github-username>.github.io/z-heroes/delete-account.html`

## Put the URL in the app

Open `lib/services/store_links.dart` and set:

```dart
static const String websiteBase =
    'https://<your-github-username>.github.io/z-heroes';
```

The app then opens the Privacy Policy and Delete Account pages from Settings,
and `StoreLinks.isPlaceholder` becomes false.

## AdMob verification (app-ads.txt)

AdMob looks for `app-ads.txt` at the **root** of the developer website domain,
not under `/z-heroes/`. To make verification work:

1. Create a second repository named `<your-github-username>.github.io`.
2. Put `app-ads.txt` in its root (repo **Settings → Pages** from `main` / root).
3. The file already contains the live publisher ID `pub-2698531881286039`.
4. In AdMob: **Apps → Z Heroes → app-ads.txt** and press **Verify app**.
   The site is checked at `https://<your-github-username>.github.io/app-ads.txt`.
5. Use the same domain (`https://<your-github-username>.github.io/`) as the
   **Developer website** in the Google Play listing.
6. In AdMob → **Privacy & messaging** (or the app's privacy policy setting),
   enter the Privacy Policy URL from step 4 above.

## Also enter these URLs

- **Google Play Console → App content → Privacy policy**: privacy.html URL.
- **Google Play Console → App content → Data deletion**: delete-account.html URL.
- **Firebase / Play**: add your Play App Signing SHA-1 if you have not yet.
