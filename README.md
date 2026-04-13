# Wavelength

A mood-to-playlist tool with an arcade-cabinet aesthetic. Type how you feel, get a playlist that matches.

Type any word that describes a mood — formal vocabulary like "happy", "lonely", "melancholy", or informal slang like "meh", "bleh", "agh". The tool looks up the real dictionary definition (with an Urban Dictionary fallback for slang), uses the meaning to find a playlist whose vibe overlaps with what you typed, and lets you preview each song with a 5-second clip.

## Features

- **Real dictionary lookup** for both formal words and slang
- **Per-track previews** via the iTunes Search API (no auth required)
- **Live spectrum analyzer** that reacts to the actual frequency content of whatever song is playing
- **Galaga-inspired visuals**: deep black background, scrolling starfield, sharp arcade colors, hard offset shadows
- **No backend, no build step, no API keys** — single static `index.html` with everything inline

## Stack

- HTML / CSS / vanilla JavaScript
- Tailwind CSS via CDN
- GSAP for entrance animations
- Phosphor Icons
- Google Fonts (Press Start 2P, Space Grotesk, Inter, VT323)
- Free public APIs: `dictionaryapi.dev`, `api.urbandictionary.com`, `itunes.apple.com`

## Running locally

Just open `index.html` in a browser. No build step, no install.

## Deploying

Any static host works. Currently deployed via Vercel.
