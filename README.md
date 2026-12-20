# A Little Christmas Magic

An interactive, privacy-friendly Christmas experience built with vanilla HTML, CSS, and JavaScript.

## Features

- Animated winter scene with snowfall and a sleigh
- Ten decorative Christmas bells for personal photos
- Add photos in one batch to fill empty tree bells; overflow photos are included as extra album memories
- Personalized recipient, sender and opening greeting
- Cinematic slideshow or Polaroid-style memory wall
- Previewable Christmas-themed PNG collages containing all uploaded photos, with per-photo crop, zoom and rotation controls
- Downloadable slideshow videos with the bundled Santa music
- Photo slideshow with navigation and automatic playback
- Bundled Jingle Bells background music with a prominent Play/Pause control
- Bell chimes and Santa's surprise delivery experience
- Responsive layout and reduced-motion support
- Start over to revise photos without reloading
- Uploaded photos remain on the user's device

The bundled synthesizer recording of Jingle Bells is by Pracchia-78 and is marked public domain on [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Anonimo_-_Jingle_Bells_(sintetizzatore).ogg).

## Live Demo

The project is hosted on GitHub Pages:

<https://prafulkarn.github.io/Christmas_gallery/>

## Run Locally

Run it through a local server so the bundled audio asset loads correctly:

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
5. Use **Play Santa's music** if your browser blocks autoplay.
6. Select **Send to Santa**.
7. Open the gift to view the cinematic slideshow or memory wall.
8. Download the slideshow video, or preview the collage and use **Adjust photo framing** to crop, zoom or rotate each photo before downloading.

Uploaded photos are processed locally using browser APIs and are never uploaded. The bundled background track is served with the site; include the `assets` folder when deploying.

## Deployment

GitHub Pages is configured to publish the repository root from the `main` branch. Changes pushed to `main` are published automatically.

To change the publishing source, open the repository's **Settings** > **Pages** page, select **Deploy from a branch**, then choose the branch and folder to publish.
