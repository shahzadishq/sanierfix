# Sanier Fix

Premium website for Sanier Fix (Landau in der Pfalz) with a cinematic, scroll-controlled film hero, built in the Sanier Fix brand (navy #002458, blue #05A5E3, IBM Plex Sans, Yellowtail).

## Highlights

- **Scroll-controlled film, one scene per gesture.** The hero is pinned and every scroll position maps to a frame of the construction film. Each scroll gesture glides to the next *complete* scene (plot → blueprint → structure → façade → entrance → living → kitchen → bedroom → dusk) and stops there — never mid-transition. Rest frames are set by `data-frame` on each chapter in `index.html`.
- **Smooth playback.** The film is an all-intra H.264 MP4 (every frame a keyframe) that is fully downloaded before the site opens, then seeked by scroll with easing — hardware-decoded, so there is no memory pressure or stutter. GSAP Observer turns each wheel/touch gesture into one animated step.
- **Video files** (mastered from the 4K film *Modern Home Transformation*, 453 frames): `film-1440.mp4` (2560×1440, large/retina screens), `film-1080.mp4` (1920×1080, desktop), `film-portrait.mp4` (960×1440 crop, phones). Light `*-preview.mp4` versions (5 MB / 3 MB) open the site fast; the HD file is swapped in seamlessly once downloaded.
- **Brand assets** (logo, team & reference photos, brush icons) are loaded directly from sanier-fix.com/wp-content/uploads.
- **Chapters synced to scenes:** Ground → Structure → Form → Threshold → Living → Kitchen → Retreat → Home, each with masked word reveals, plus a chapter rail and a frame counter.
- **Full site:** studio statement (words light up as you read), stats, services (with a cursor-following image preview), a pinned horizontal residence gallery, philosophy, process timeline, contact form and footer.
- **Accessibility:** works without JavaScript (static poster + content), respects `prefers-reduced-motion`, includes a skip link, keyboard focus styles and semantic markup.

## Stack

Static HTML, CSS and JavaScript with no build step. GSAP 3.15 and ScrollTrigger are vendored in `js/vendor/`.

```
index.html
css/style.css
js/main.js                 # film renderer, timelines, interactions
js/vendor/                 # gsap.min.js, ScrollTrigger.min.js
assets/frames/{lg,md,sm}/  # 0001.webp … 0302.webp
assets/img/                # stills, poster, social image
scripts/build-film.sh    # regenerates frames/stills from the source video
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

The site is fully static, so any host works.

- **GitHub Pages:** Settings → Pages → deploy from branch `main`, folder `/ (root)`.
- **Netlify / Vercel / Cloudflare Pages:** no build command; the publish directory is `/`.

## Replacing the film

```bash
./scripts/build-film.sh path/to/new-video.mp4
```

If the frame count changes, update `FRAME_COUNT` in `js/main.js`. Each chapter's `data-from` and `data-to` attributes in `index.html` are frame numbers; adjust them to match the new scene cuts.

## Before launch

- **Contact form:** by default it opens the visitor's email app addressed to info@sanier-fix.com. To receive submissions directly, add `data-endpoint="https://formspree.io/f/your-id"` (or similar) to the `<form>`.
- Images are hotlinked from sanier-fix.com — if media files there are renamed or deleted, update the URLs in `index.html`.

## V2 (portrait film) — `/v2/`

A second version of the homepage built around the vertical film *Modern Home Transformation* (2160×3840, 453 frames).
On landscape screens the film is shown in a tall rounded frame on the right over a blurred live backdrop; on phones it plays full-screen.
Seven scenes stop at frames 48, 110, 180, 266, 310, 348 and 452 (`data-frame` in `v2/index.html`).
Files: `v2/index.html`, `v2/v2.css` (layout overrides on top of `css/style.css`), `v2/main-v2.js`, `v2/assets/video/film-{preview,hd}.mp4`.

## V3 (renovation film) — `/v3/`

Hero film: Google Flow, 1080p, made from 16:9 versions of the before/after photos; no people, the house is renovated piece by piece in daylight with all lights off, then dusk and lights on, then the camera goes through the front door into the living room. Edited to 188 frames (living room held, the fast pull-back outside replaced by a dissolve, Flow watermark removed). Stops at frames 72 (renovation almost done, last scaffold), 131 (lights on), 170 (living room), 187 (finished house) — `data-frame` in `v3/index.html`, `FRAME_COUNT` in `v3/main-v3.js`.
Files (all-intra H.264): `film-1080.mp4` + `film-preview.mp4` (1280×720), `film-portrait.mp4` + `film-portrait-preview.mp4` (centred crop for phones).
V3 sections below the hero use their own "AI studio" design: `v3/v3.css` + `v3/sections-v3.js` (manifest scrub, bento with tilt/spotlight, stacking service cards, pinned before/after scan using `v3/assets/img/vorher.webp` + `nachher.webp`, drawn process path, kinetic gallery rows, glass contact form, light-filled footer wordmark).

## Previews (awaiting client approval) — `/v3-preview/` and `/main-preview.html`

`/v3-preview/` = V3 plus: the main page's service band under the hero, the main page's three "Hauptleistung" cards (no tilt, corners stay rounded), "Warum Sanier Fix?" on the main page's navy background with the heading on the right, the main page's process timeline, and a contact section with a fixed background image and a 6-step request funnel (modelled on Böllinger design 2; sends via mailto to info@sanier-fix.com).
`/main-preview.html` = main page with the V3 process path instead of the vertical timeline.
Both reuse the live assets (`../v3/assets`, `assets/site`). The v3-preview changes are now live in `/v3/` and `/v3b/` (files `preview.css` / `preview.js` in each folder); the main-page process swap is still preview-only.

## V3b — `/v3b/`

Copy of V3 with a different Flow renovation film (old stone cottage → modern white house with solar roof; no people, lights on at dusk, into the living room). Edited to 201 frames (living room held, cut back outside replaced by a dissolve, watermark removed); five chapters at frames 28 (scaffolding on the old house), 98 (renovated, daylight), 122 (lights at dusk), 176 (living room), 200 (back outside). Own files in `v3b/assets/video`.

## V3c — `/v3c/`

Copy of V3 with the worker renovation film (Flow 1080p, from the 16:9 before/after images; crew on scaffolding, lights on at dusk, into the living room). Edited to 192 frames: the two hard cuts (scaffold → finished, living room → outside) are dissolves and the living room is held. Stops at 70 (workers on the scaffold), 111 (lights on), 173 (living room), 191 (finished house).

## V4 — `/v4/`

Copy of V3 with a 5-scene renovation film (Flow 1080p, no people): scaffolding & insulation → finished facade → lights at dusk → living room → camera back outside. Edited to 200 frames (living room held, watermark removed). Five chapters at frames 33, 54, 72, 152, 199.

## V4b — `/v4b/`

Copy of V4 with the Kling one-shot renovation film (17.9 s, 429 frames at 24 fps, no people): scaffolding goes up → the vertical SANIER FIX banner with QR code unrolls on two poles beside the house → scaffolding and banner go, the house is renovated → dusk and lights on → through the front door into the living room and back outside. Five chapters at frames 118 (scaffolding + banner), 178 (finished facade), 208 (lights, last frame before the camera starts to move), 330 (living room), 428 (outside). Portrait screens use their own film without the banner (354 frames, stops in `data-frame-port`); it shows the whole house at the top of the screen, the text sits below on navy. The light `*-preview.mp4` (H.264, keyframe every 8 frames) opens the site fast, then the all-intra 1080p film is swapped in if the measured download speed is at least 8 Mbit/s. At each stop a full-quality still (`assets/stills/{land,port}-{0…5}.webp`) fades over the film.
