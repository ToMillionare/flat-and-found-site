# Flat & Found — Website

A single-page website for the Flat & Found YouTube channel, built for GitHub Pages hosting, Google AdSense, and YouTube channel verification.

## Before you publish — fill these in

Open `index.html` and replace:

1. **Your email** — search for `REPLACE-WITH-YOUR-EMAIL@example.com` in the Contact section and swap in your real address.
2. **YouTube channel link** — currently points to `https://www.youtube.com/@Jhoms_Manhwa`. Update if your handle changes.
3. **Episode cards** — in the `#episodes` section, replace the placeholder "Coming soon" cards with real episode titles, descriptions, and links as you upload. You can also swap the SVG play-icon thumbnails for real thumbnail images later.
4. **Privacy Policy date** — update the "Last updated" line whenever you make real changes.

## Deploying with GitHub Pages (step by step)

1. Create a new repository on GitHub — e.g. `flat-and-found-site`. Make it **Public** (required for free GitHub Pages).
2. Upload `index.html` (and this `README.md`) to the repository root.
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment," set **Source** to `Deploy from a branch`.
5. Set **Branch** to `main` (or `master`) and folder to `/ (root)`. Save.
6. GitHub will give you a live URL, usually:
   `https://<your-username>.github.io/flat-and-found-site/`
7. Wait 1–2 minutes for the first deploy, then visit the URL to confirm it's live.

### Optional: custom domain
If you buy a domain (e.g. `flatandfound.com`), add it under Settings → Pages → Custom domain, and create a `CNAME` file in your repo with just the domain name in it. Follow GitHub's DNS instructions from your domain registrar.

## Applying for Google AdSense

Once the site is live:

1. Go to [google.com/adsense](https://www.google.com/adsense) and sign up with your live site URL.
2. AdSense reviewers look for: **original content, a working Privacy Policy, clear navigation, and real contact info** — this site includes all of those, but you should still add a few more real "episode" entries before applying, since a nearly-empty site is often rejected.
3. Approval can take anywhere from a few days to several weeks. Don't apply with placeholder-only content — fill in at least 3–5 real episodes first.

## Connecting to YouTube monetization

YouTube Partner Program eligibility is based on your **channel's** subscriber count and watch hours (currently 500 subscribers + either 3,000 public watch hours in the last 12 months, or 3M Shorts views in 90 days — check YouTube's current requirements in Studio, as these thresholds can change). This website isn't required for YPP itself, but it helps with:

- A professional "Business email" / contact point for brand deals.
- A place to point AdSense at if you want a second income stream beyond YouTube ads.
- Credibility for sponsorships once your channel grows.

## File structure

```
flat-and-found-site/
├── index.html   ← the whole website (sections: Home, Episodes, About, Privacy, Contact)
└── README.md    ← this file
```

Everything is in one file for simplicity — no build step, no dependencies beyond Google Fonts (loaded via CDN link in the `<head>`).
