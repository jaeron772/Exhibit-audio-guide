# Exhibit Audio Guide (3 exhibits)

This is a free, simple, ad-free static website starter. It has three exhibit slots.
Visitors open the relevant exhibit page and tap Play. Mobile browsers generally block
sound from starting automatically after a QR scan, so a tap is required.

## Add recordings later
1. Convert each recording to MP3.
2. Put the files in the `audio` folder using these exact names:
   - `exhibit-01.mp3`
   - `exhibit-02.mp3`
   - `exhibit-03.mp3`
3. In `index.html`, change the three exhibit titles and descriptions if desired.

## Important next step: publish and create QR codes
The QR codes should be made only after the site is published, because they need the
final public website address. For a free option, publish this folder with GitHub Pages:
1. Create or sign in to a GitHub account.
2. Create a new public repository (for example, `exhibit-audio-guide`).
3. Upload `index.html` and the `audio` folder (the audio files can be added later).
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`,
   then Save.
6. GitHub will provide a public address, usually:
   https://YOUR-USERNAME.github.io/exhibit-audio-guide/

Once the public address exists, create three QR codes pointing to:
- https://YOUR-USERNAME.github.io/exhibit-audio-guide/#exhibit-01
- https://YOUR-USERNAME.github.io/exhibit-audio-guide/#exhibit-02
- https://YOUR-USERNAME.github.io/exhibit-audio-guide/#exhibit-03

For now, these are placeholders. Before printing, the page should be updated with
individual anchor links and tested on both iPhone and Android. Do not print QR codes
until the final hosted URL is confirmed.

## Privacy / ads
This starter contains no advertisements, trackers, or third-party player embeds.
GitHub Pages hosting is free for public repositories, subject to GitHub's terms and limits.
