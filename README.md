# ink

**Drop in a photo and watch it draw itself in ASCII, like ink settling on paper.**

ink turns a picture into characters, then draws it in. The heaviest strokes land first, then the washes, then the faint marks, and each one settles into place as it appears. When you like it, copy a link: the whole drawing travels inside the link itself, so whoever opens it watches it draw in for them too. There's no server and no upload. Your photo never leaves your browser.

![ink, with its demo picture: a moon over mountains](docs/preview.png)

![the drawing in progress, and finished](docs/drawing-in.png)

## Use it

Open `index.html` in any modern browser. On a Mac:

```sh
open index.html
```

Then:

- **Choose a photo**, drag one onto the page, or paste one with ⌘V.
- **Style:** `ink` (classic ASCII), `lines` (outlines drawn with `/ \ | _`), `dots` (braille stippling) or `blocks`.
- **Detail** sets how many characters across. **Contrast** and **invert** adjust the tones.
- **Paper:** `paper`, `night`, `sakura` or `moss`.
- **Copy link** to share it, **save png** for a high-resolution image with a red seal in the corner, **copy text** to paste the ASCII anywhere.

![the four styles and papers](docs/styles.png)

## Put it online

It's one HTML file, so any static host works. With GitHub Pages: push this repository, then go to **Settings → Pages → Deploy from a branch → `main` / root**. It will be live at `https://<you>.github.io/ink/`.

## How it works

- **Tones:** the photo is scaled to the grid (each character cell is twice as tall as it is wide), auto-levelled, and mapped to a ramp of characters, ` .,:-=+*#%@` from lightest to heaviest. Dark parts get the most ink on light paper, and bright parts on the night paper.
- **Lines:** a Sobel filter finds edges, and each strong edge is drawn with the stroke that runs along it.
- **Dots:** each braille character is a 2×4 grid of dots, filled with Floyd–Steinberg dithering. The dots are drawn as circles, so they look the same in every font.
- **Drawing in:** every mark gets a moment based on how heavy it is, a little randomness and a slight top-to-bottom drift. Then it fades and settles into place.
- **Links:** the characters are compressed with the browser's built-in `CompressionStream` and stored after the `#` in the URL. The part after `#` is never sent to any server.
