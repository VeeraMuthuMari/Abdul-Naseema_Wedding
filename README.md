# Abdul Ajeez & Naseema Parveen — Wedding Invitation

A responsive Muslim wedding invitation website built with Vue 3 and Vite. It includes an animated invitation, wedding countdown, venue details, a downloadable invitation poster, and optional background music.

## Requirements

- Node.js 18 or newer
- npm

## Getting started

```sh
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

## Build and preview

```sh
npm run build
npm run preview
```

The production build is written to `dist/`.

## Customize the invitation

Update the wedding details, countdown target, Google Maps destination, and audio path in [`src/data/wedding.js`](src/data/wedding.js). The countdown target includes the wedding time and Chennai timezone offset (`+05:30`).

Replace the supplied artwork in `public/images/` to change the couple illustration or downloadable invitation poster. Keep the corresponding paths in `src/data/wedding.js` and `src/components/CoupleSection.vue` in sync.

To change the optional background music, place an audio file in `public/audio/` and update `musicSrc` in `src/data/wedding.js`. Music starts only after the visitor presses the music control.

## Project structure

```text
public/
  audio/                  Optional local background music
  images/                 Couple illustration and invitation poster
src/
  components/             Invitation, couple, countdown, venue, and music UI
  data/wedding.js         Central wedding configuration
  styles/                 Main styles and animations
  views/                  Main invitation page
  App.vue
  main.js
```
