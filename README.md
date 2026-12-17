# A Little Christmas Magic

An interactive, privacy-friendly Christmas experience built with vanilla HTML, CSS, and JavaScript.

## Features

- Animated winter scene with snowfall and a sleigh
- Ten decorative Christmas bells for personal photos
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
3. Add an optional music file.
4. Select **Generate Santa's surprise**.
5. Open the gift to view the photo slideshow.
6. Use **Start over** in the gallery to revise photos without reloading.

All selected photos and audio are processed locally using browser APIs. The project does not upload or store them on a server.

## Deployment

The project can be hosted directly with GitHub Pages:

1. Open the repository on GitHub.
2. Go to **Settings** > **Pages**.
3. Set **Source** to **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Select **Save**.
