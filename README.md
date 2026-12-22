# لعبة تعليمية للأطفال — Kids Learning Game

An Arabic, right-to-left learning game for primary and preparatory students: English, German
and programming lessons with mini-games, a short placement test, stars and a character shop
that unlocks new avatars.

One static page. No backend, no accounts server: a player's name, avatar and progress are kept
in the browser's own storage on that device.

**Live:** https://ahmedsaakr2007-arch.github.io/kids-learning-game/

## Run it locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## What is in here

```
index.html          the game (single page, inline CSS + JS bundle)
assets/char-*.webp  26 character images, 512x512, transparent
shots/              screenshots at phone and desktop width
```

The shop lists 25 characters, unlocked by the stars a player earns. The images are Ahmed's own
characters, cut from his character sheet and saved here without loss. See [CREDITS.md](CREDITS.md).
