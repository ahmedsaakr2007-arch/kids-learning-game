# Credits

**Page.** `index.html` was made by Muse, Meta's AI agent, for Ahmed Sakr, and is published here
unchanged apart from the two additions noted below.

**Character images.** The 25 files in `assets/` that the shop uses (`char-*.webp`) are Ahmed's
own characters, supplied as 512x512 transparent PNGs. Each one is the character on its pale blue
circle, with everything outside the circle transparent, exactly as supplied.

The page loads a 256px copy of each one (`assets/char-*.webp`): same picture, same framing, only
smaller, because the largest place a character appears is 131 CSS px. The untouched 512px masters
are in `assets/master/`. Nothing was redrawn, restyled, recoloured, retouched or generated:

- no image-generation service was used for any of them;
- no stock characters, clip-art or third-party artwork was added;
- the drawn flat-vector set that earlier occupied `assets/` has been removed, along with its
  `art/` generator and SVGs.

`assets/char-robot-teal.webp` is the one image not in the shop: it is the artwork on the
programming subject card and the programming bubble, kept from the earlier set for that use.

**Nothing is cropped or re-framed.** An earlier build trimmed each PNG to its visible edge and
re-padded it to a square, which shrank every character by 2.4% and moved it about a pixel. That
is gone: each file is his PNG as supplied, scaled down, so the character sits exactly where he
put it.

**Additions to the page.** The shop lists the 25 characters with their star prices, the top bar
is slimmer and slides away while scrolling down, the navigation and subject icons are drawn as
SVGs in the page rather than left to the device's emoji font, and the shop's locked characters
are shown readable with their price.

**Typeface.** The page renders in the reader's system UI font; no font files are bundled.
