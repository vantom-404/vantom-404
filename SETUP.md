# VANTOM-404 GitHub Profile — Setup Guide

## 1. Create the special profile repository
1. Sign in to GitHub as `vantom-404`.
2. Create a **public** repository named exactly `vantom-404`.
3. Initialize it with a README only if you prefer; otherwise create it empty.
4. The repository name must exactly match the account username for GitHub to render it as the profile README.

## 2. Upload the profile files
Upload these files while preserving their paths:
- `README.md`
- `assets/vantom-banner.png`
- `assets/vantom-mark.svg`

Commit to the default branch (normally `main`). The banner path in README is relative, so keep the `assets` folder beside README.

## 3. Set the avatar / brand mark
Use `assets/vantom-mark.svg` as the source for your avatar. GitHub profile avatars are best uploaded as a square PNG/JPG; convert the SVG to a 512×512 PNG before uploading if GitHub does not accept SVG as the avatar source.

## 4. Pin the projects
Open the profile page → Customize your pins, then pin:
1. VocalTune
2. StickerHub
3. MicDroid
4. alhakea-news-maker

Choose order based on which projects are currently most complete and demonstrable.

## 5. Accuracy checks before publishing
- Confirm project descriptions and technology badges match the current source code.
- Do not add follower, star, commit, or contribution counts manually; the stats cards are dynamic.
- Add LinkedIn, website, email, or social links only after confirming the exact public URLs.
- The current MicDroid README appears to reuse VocalTune copy; rewrite it to describe MicDroid's actual implementation and status before promoting it.
- The Alhakea README is currently close to a generic AI Studio starter template; replace it with verified setup, features, screenshots, and deployment details.

## 6. Dynamic stats
The README uses GitHub Readme Stats and Streak Stats public endpoints. These are third-party services, not GitHub-hosted guarantees; if they rate-limit or fail, remove those image lines without affecting the rest of the profile.

## Files
- `README.md`: ready-to-publish bilingual profile README.
- `assets/vantom-banner.png`: generated cyber banner.
- `assets/vantom-mark.svg`: editable vector brand mark.
