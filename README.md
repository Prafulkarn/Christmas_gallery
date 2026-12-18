# A Little Christmas Magic

An interactive, privacy-friendly Christmas experience built with vanilla HTML, CSS, and JavaScript.

## Features

- Animated winter scene with snowfall and a sleigh
- Ten decorative Christmas bells for personal photos
- Add photos in one batch to fill empty tree bells; overflow photos are included as extra album memories
- Personalized recipient, sender and opening greeting
- Cinematic slideshow or Polaroid-style memory wall
- Local PNG greeting-card download and supported native file sharing
- Photo slideshow with navigation and automatic playback
- Optional local music upload
- Bell chimes and Santa's surprise delivery experience
- Responsive layout and reduced-motion support
- Start over to revise photos without reloading
- Photos and music remain on the user's device

## Live Demo

After enabling GitHub Pages, visit:

<https://prafulkarn.github.io/Christmas_gallery/>

## Run Locally

Open `index.html` directly in a browser.

For a local server:

```powershell
# From this project's folder:
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Usage

1. Tap a Christmas bell.
2. Choose one or more image files.
3. Use **Add photos** to fill empty bells in one batch; extra photos beyond the ten bells are kept in the gift album. You can also add or replace a photo directly from any bell.
4. Add recipient, sender and greeting details, or skip them entirely.
5. Add an optional music file.
6. Select **Send to Santa**.
7. Open the gift to view the cinematic slideshow or memory wall.
8. Download a greeting card or use **Start over** to revise the experience.

All selected photos and audio are processed locally using browser APIs. The project does not upload or store them on a server.

## Deployment

The project can be hosted directly with GitHub Pages:

1. Open the repository on GitHub.
2. Go to **Settings** > **Pages**.
3. Set **Source** to **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Select **Save**.
