# VYRON — deploy guide

Files in this folder:
- `index.html`  the whole website (one file)
- `og-image.png`  the picture shown when the link is shared on WhatsApp / LinkedIn

## 1) Put it on GitHub Pages (free)
1. Sign in at github.com → **New repository** → name it `vyron` → **Public** → Create.
2. Click **uploading an existing file**, drag in `index.html` and `og-image.png`, then **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After about a minute your site is at `https://rajpandey2024t-star.github.io/vyron/`.

## 2) Share preview
Already set up for the username `rajpandey2024t-star`. Keep the repository name `vyron`, or the preview addresses in `index.html` must be changed to match.

## 3) Receive sign-ups with Formspree
1. Create a free account at formspree.io → **New form** → copy the form address (looks like `https://formspree.io/f/abcdwxyz`).
2. In `index.html` find the line `const FORM_ENDPOINT="";` and paste the address between the quotes.
3. Commit. Both the interest form and "Suggest an opportunity" now send entries to your Formspree inbox. Check Formspree's current free-plan limits.

## 4) Updating listings
In `index.html` search for `EDIT HERE`. Each listing is one line; copy a line, change the text, keep a unique `id`. Keep `link` as the official apply page.
