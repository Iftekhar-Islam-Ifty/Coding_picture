# ✨ Animated ASCII Portrait

Turn any photo into a **living portrait made of glowing ASCII characters**: it breathes,
blinks, follows your cursor with its eyes, and its hair blows in the wind, strand by strand.

Plain HTML + CSS + JavaScript on a `<canvas>`. No libraries, no build step, no install, or
server required; the app processes your photo locally and does not upload it.

Follow [@pranjal.samaiya](https://www.instagram.com/pranjal.samaiya/) on Instagram for more builds like this.
Original project by [@aiwithaarzoo](https://github.com/aiwithaarzoo/animated-ASCII-portrait).

---

## 1. Try it in 30 seconds

1. Download this repo (**Code → Download ZIP**, then unzip) or `git clone` it.
2. Double-click **`index.html`** to open it in Chrome, Edge, Firefox or Safari.
3. Click **Choose a photo** (or drop a photo onto the page).
4. Press **`C`**, then click **the eye on the left of the screen**, **the eye on the right**, and
   **the bottom of the chin**. Blinking and eye-tracking switch on.

That's the whole portrait, live in your browser. Read on to make it permanent and fine-tune it.

## 2. Use or replace your portrait photo

The page reads the photo directly from `photos/my-photo.jpg`. Replace that file with another
JPG using the same name and reload `index.html`; the new photo appears without regenerating
`my-portrait.js`. The page reloads the photo without using a stale browser cache.

To copy a differently named JPG, PNG, WebP or GIF into `photos/` and configure it in one step,
run this from the project folder (requires [Node.js](https://nodejs.org), no packages):

```bash
node tools/embed-photo.js path/to/your-photo.jpg
```

This keeps your settings and stores only the photo path in `my-portrait.js`. To set eye and face
coordinates, open `index.html`, press **`C`**, and click both eyes and the bottom of the chin.
Paste the displayed `eyes: … face: …` settings into `my-portrait.js`.

The photo is processed locally by the page. If you commit or push the photo file to GitHub,
anyone who can access that repository may be able to see it.

## 3. Fine-tune it (optional)

All settings live at the top of `my-portrait.js` (or `portrait.js`). Positions are fractions of
the photo: `x` 0 = left edge → 1 = right edge, `y` 0 = top → 1 = bottom.
Press **`D`** to see every setting drawn as green shapes over your photo.

| Setting | What it does | Example |
|---|---|---|
| `eyes` | Eye centres and sizes, for blinking and gaze | set by pressing `C` |
| `face` | Face oval; dark areas outside it are treated as hair | set by pressing `C` |
| `wind` | Direction the hair blows: `x: 1` right, `x: -1` left, `y: -0.2` slightly up | `{ x: 1, y: -0.2 }` |
| `body` | Dark clothing areas, so they breathe instead of blowing like hair | `[[[0.05,0.88],[0.2,0.87],[0.25,1],[0.05,1]]]` |
| `hand` | Outline of a visible hand (polygon) | `[[0.23,0.55],[0.28,0.45],…]` |
| `fingers` | Each finger as a line from knuckle to fingertip | `[[[0.23,0.55],[0.26,0.49],[0.29,0.46]], …]` |

To find coordinates for `body`, `hand` and `fingers`: open your photo in any image viewer that
shows the cursor position, and divide by the photo's width/height. Or guess, press `D`, adjust.
Leave them as `[]` if you don't need them.

In `animated-ascii.js` you can also change:

| Constant | Default | Effect |
|---|---|---|
| `CHAR_SIZE` | `9.5` | Desktop character height in px. Mobile uses smaller characters for more detail |
| `RAMP` | `" .:-~=+*?!7%8@0"` | Characters from lightest to densest |
| `REVEAL_SECONDS` | `3.4` | Length of the opening reveal |

## Tips for the best result

- **Background:** a plain white/light backdrop or a cut-out PNG with transparency works best.
  The background is removed automatically, and loose flyaway hairs over it are kept as faint strokes.
- **Lighting:** an evenly lit face with a clear contrast against the hair.
- **Framing:** head and shoulders, face roughly in the upper middle. Landscape or portrait both work.
- **Size:** around 700–1200 px wide is plenty.

## Controls

| Do this | What happens |
|---|---|
| `+` / `-` or zoom controls | Zoom in and out; **Fit** shows the whole portrait |
| `0` | Fit the whole portrait to the screen |
| Move the mouse | Gentle ripples and a soft spotlight follow the cursor; the eyes follow you |
| Click / tap | A ripple spreads through the portrait |
| `C` | Set-up: click eyes and chin |
| `D` | Show the photo and all settings as green shapes |
| `T` or the theme button | Switch between dark (colour on black) and paper (colour ink on white) |
| `S` | Save the current frame as a PNG |
| `R` | Replay the reveal |
| Drop a photo | Load a different photo instantly |
| **Music controls** | Music tries to start on page load; use Play/Pause, `-` / `+` volume, or Mute |

Add or replace `voice.mp3` beside `index.html`, or change `VOICE_SRC` in `voice.js` to the music
file's relative path. The file stays local and is not uploaded by the app. Refresh the page after
changing the track. Music starts when the page opens if the browser allows sound autoplay. If the
browser blocks it, the first click or keypress on the page starts it; Play also works. Pause stops
automatic restart, and Mute keeps it silent until you unmute.

On desktop the portrait starts at the maximum zoom level. On phones it starts zoomed out enough
to show the face clearly while keeping the ASCII characters readable. Use the zoom buttons to
adjust the crop, or Fit to show the whole portrait.

## What's alive

- **Cinematic, borderless scene**: fills the window, fades in from black, starts close on the
  eyes and pulls back; the portrait's edges feather into a drifting ASCII backdrop with a beam
  of light, vignette, film grain and a soft glow
- **Decoding reveal**: characters scramble, then settle, from the face outwards
- **Breathing**: the lower body rises, widens slightly and sways
- **Hair in the wind**: only some strands catch the wind (plus loose flyaways), pushed in the
  `wind` direction and settling back, like real hair
- **Flyaway hairs**: thin strands over the background drawn as faint `- / | \ ~` strokes
- **Blinking** and **eyes that follow** your cursor
- **Fingers**: each finger gets a bright core, a dark gap from its neighbour and a glint
- **Shimmer**, dust, cursor ripples and click ripples; respects "reduce motion"

## Share your portrait

- **Privately:** zip the folder (including `my-portrait.js` and the photo in `photos/`) and send it. The receiver just
  double-clicks `index.html`.
- **As a public web page (GitHub Pages):** only if you're happy for your photo to be public,
  commit `my-portrait.js` and the photo in `photos/`, push to GitHub, then go to
  *Settings → Pages* and deploy from the main branch.

## Files

| File | What it is |
|---|---|
| `index.html` | The page |
| `style.css` | Layout, welcome screen and messages |
| `animated-ascii.js` | Everything else: photo → characters, animation, interaction (commented) |
| `portrait.js` | Default settings, no photo (safe to commit) |
| `my-portrait.js` | Your settings and the path to your photo |
| `photos/my-photo.jpg` | The photo used by default; replace it to change portraits |
| `tools/embed-photo.js` | Copies a photo into `photos/` and updates its path |
| `voice.js` | Music file path |

## How it works

1. The photo is drawn onto a tiny hidden canvas, one pixel per character.
2. Each pixel's brightness (with a local-contrast boost) picks a bold character from
   ` .:-~=+*?!7%8@0`: hair becomes light strokes, skin becomes solid `8 @ 0`. Each character
   takes the photo's own colour, and a blurred copy on top makes it glow.
3. The background (transparent, or white connected to the photo's edge) is removed, and the
   characters near the edge fade out over ~60px so there's no visible border.
4. Every frame, each character gets small offsets for breathing, hair, cursor and ripples; eye
   characters are swapped to move the pupils and close the lids.

## License

[MIT](LICENSE): free to use, change and share.
