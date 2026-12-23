# Poster Card Studio

A browser tool for making Instagram film-recommendation posts. Load a 2:3 poster and it builds a post around it:

- a blurred, colour-boosted backdrop taken from the poster
- the title, credits, a star rating and a short paragraph, all editable
- an accent colour pulled from the poster

## Modes

- **Single post:** one postcard.
- **Carousel:** a cover followed by up to 20 postcards. Each postcard has its own poster and words, and the look is shared across the deck. The cover is either a film still or a "colour essence": a swirl made from the colours of every poster in the deck. Exports as a zip.

## Features

- Post shapes: 3:4, 4:5, 1:1, 9:16 and 3:2
- Layouts: Stacked, Split and Triptych, each with a landscape and a portrait version
- Type styles: Criterion, Marquee, Arthouse and Zine (chrome lettering)
- Export as PNG or JPG at 1080, 1440 or 2160 px wide
- Cover type style: the carousel cover can keep its own type style (say Criterion, to match the rest of your feed) while the slides use another.
- Scene mode (Film postcard): under Picture, switch Poster (2:3) to Scene to use a frame from the film instead, in one of cinema's shapes: Scope 2.39:1, IMAX digital 1.90:1, Flat 1.85:1, IMAX GT 1.43:1 or Academy 1.33:1. It's one setting for the whole carousel. The picture uses the slide's framing, so drag and scroll to choose what shows. In a portrait post the wide frame sits on top (Split becomes Stacked), and the words stay grouped under it when the paragraph is short. Other templates keep the 2:3 poster.
- Poster framing, per slide and in every template: drag the poster in the preview to move the picture inside its frame, scroll or pinch to zoom at the cursor, double-click to reset (also as sliders under Poster frame). The whole upload is kept, so a wide film scene can stand in for a poster. Posters saved before this keep their old 2:3 crop, so they can zoom but not reach past it. The cover's film still takes the same drag, scroll and double-click.
- Everything runs in the browser. Images are never uploaded anywhere.
- Motion (colour essence cover): the colours drift, swirl and breathe while the grain and glitter stay put. "Shuffle colours" re-deals which poster colours lead the swirl. It exports a seamless 1080 px H.264 MP4 loop (5, 8 or 12 s) using a vendored WebAssembly encoder, [mp4-h264](https://github.com/mattdesl/mp4-h264) (MIT; minih264 and minimp4, CC0), at a constant quality, so every browser makes the same file. The vendored glue is patched to avoid `new Function`, so the CSP only adds `'wasm-unsafe-eval'`.
- Work autosaves in the browser (localStorage for words and settings, IndexedDB for images).
- **Save project** downloads the whole carousel as one `.json` file: slides, posters, backdrops, cover and look. **Open project** (or dropping the file on the page) loads it back, replacing what's open. Use it for backups, for moving between devices, and for keeping one file per carousel.

## Swap template

Any slide can be a **Swap** instead of a film postcard ("if you liked X, watch Y"). Pick it under Template. The main pick is the slide's own poster and Words; the shows you liked, and any extra picks, get their own posters there.

- **1 v 1:** both posters at the same size, the pick marked with an accent ring, a label under each, what they share as chips, then the paragraph.
- **Grid:** the shows you liked in a row, the picks below, every poster the same size, set by the longer row. Up to four in each row.
- **List:** the pick cards over a still of the show you liked (the slide's Backdrop still) that fades into the backdrop. Drag the preview, or use the sliders, to frame it. The cards blur what's behind them.

Swaps never show stars. Their posters go into project files with everything else.

## Plot twist template (new)

A slide can also be a **Plot twist**: the poster on the left, and on the right a dimension rail (the |<->| marks from the "level of drunk" bottle meme) that splits the poster's height into three sections. Pick it under Template.

- **Three sections, free text:** typically the setup, the plot, then the twist. Each has an optional heading ("The setup", "The plot", "The twist" by default, editable, or switch all headings off) and its own text. Put \*stars\* around a phrase to colour it.
- **Big type anywhere:** any section can be set in big type (the type style's title face) for the WTF moments, so a playful post can run WTF / WTF / I don't know what's real anymore. Its colour is picked to read on the background, or set it to Accent, White or Black.
- **Fits itself:** long text shrinks to fit, big type scales down together if needed, and the marks move so each section gets the room its words need.
- **Three backgrounds:** the blurred poster (as on film postcards), paper (clean off-white with dark ink), or a solid colour from the poster (its leading colour by default, or any swatch or a custom colour). "Next background" cycles through them. On light grounds the ink turns dark and the accent is darkened until it reads.

The title block (eyebrow, title, credits, accent rule), the type styles, the poster upload, the handle and the carousel cover all work as they do for film postcards.

A first visit opens a plot twist carousel (`public/default-project.js`, the same format as a saved project file). A browser that still holds only the stock example slides gets it once too; anything a visitor has made is never replaced.

## Song rec template (new)

A slide can be a **Song rec**: a song and the film to watch with it, drawn as a music player whose album art is the film's poster. Pick it under Template.

- **The player:** "Playing from album" and the album at the top, the poster, the song title with a heart, the artist, a seeker with elapsed and remaining time, and the controls.
- **Reused fields:** the eyebrow is the album. New slides copy it, so a carousel keeps one album and any slide can change it. Title, year, director and cast stay the film's (captions and the Kit use them). Director and cast make the grey line between the seeker's times ("dir. Michel Gondry · Jim Carrey, Kate Winslet"), shrinking and then dropping names to fit.
- **The song's own fields:** song, artist (also copied to new slides), length (m:ss) and the seeker. Each slide picks its own seeker spot so a carousel never repeats one timestamp. Set it with the slider or Shuffle, and the times follow the song's length.
- **Optional paragraph:** "Why watch it", set as on the stacked postcard (centred, full width, above the handle). Leave it empty for the full-size player. With text, the poster shrinks so the player moves up to make room.
- Works in every post shape. In landscape, the poster runs down the left and the player sits beside it.

## Kit (experimental)

In Carousel mode, the Kit panel turns the finished project into posts that point back to it:

- Spotlight reels (9:16 MP4), one per starred film: a reel title, the film's poster or a clip of it with three reasons, the whole list, and a follow call. Quick (up to 30 s) or Long (up to 1 min), timed by the amount of text, or Fit clip (experimental), which plays the whole trimmed clip once and runs as long as that takes.
- Clips: add a video per film, trim it, and drag to frame it in a phone-shaped preview. The clip's sound is kept (AAC in Chrome and Edge on Windows and Mac). Clips are stored in the browser, not in project files.
- A recap reel cut to a tempo, five story frames with room for stickers, captions with alt text and hashtags, a Letterboxd import file and a week plan.
- Export one asset, or the full kit as a zip.

## Run locally

Open `public/index.html` in a browser. There's no build step. Fonts load from Google Fonts, so you need to be online.

## Deploy

The site is static, and `public/` is the whole thing.

- **Cloudflare Pages:** connect this repo, leave the build command empty and set the output directory to `public`.
- **Cloudflare Workers:** run `npx wrangler deploy`. It uses `wrangler.jsonc`.

`public/_headers` sets a strict Content-Security-Policy and other security headers.
