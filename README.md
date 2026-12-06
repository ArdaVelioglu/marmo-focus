<img width="100%" alt="Marmo: a cozy focus timer. Mango sleeps while you focus." src="docs/images/banner.png" />

<p align="center"><b>Marmo Focus is a cozy focus timer for iPhone: Mango the marmoset falls asleep while you focus and wakes up happy when you're done.</b></p>

<p align="center">
  <img width="24%" alt="Focus while Mango sleeps" src="docs/images/appstore-1.png" />
  <img width="24%" alt="Pick a time, 5 min to 3 hours" src="docs/images/appstore-2.png" />
  <img width="24%" alt="Travel through 8 eras" src="docs/images/appstore-3.png" />
  <img width="24%" alt="Watch your focus grow" src="docs/images/appstore-4.png" />
</p>

## Features

- **Focus with a companion.** Sessions from 5 minutes to 3 hours. Focus Guard: leave the app mid-session and Mango wakes up grumpy, and that session pays no bonus; locking your phone is fine.
- **Banana Coins and eight eras.** Longer sessions earn more coins. Decorate rooms from the Stone Age's Dino Valley to a post-apocalyptic bunker, and dress Mango in 16 outfits.
- **Streaks, notes and statistics.** Daily bonus, streak rewards and freezes, a short note after each session, weekly charts and a focus calendar.
- **Ambient sounds.** Rain, forest, fireplace and lo-fi, synthesized live with no audio files.
- **Private and fair, in four languages.** No account, no servers, no tracking; export or erase your data anytime. Rewards ignore device clock changes. English, 日本語, Español, Italiano.

<p align="center">
  <img width="360" alt="Poster: Focus with Marmo" src="docs/images/poster.png" />
</p>

## Getting started

The app lives in [`marmo-focus-src/`](marmo-focus-src). You need [Node.js](https://nodejs.org) 18 or newer.

```bash
cd marmo-focus-src
npm install
npm run dev      # start the local dev server
npm run build    # production build in dist/
npm run ios:sync # build and copy into the iOS (Capacitor) project
```

Developer tools (coin injector, era switcher, timer speed-up) are available in `npm run dev` only. See [`marmo-focus-src/README.md`](marmo-focus-src/README.md) for the full feature notes and project structure.

## Credits and privacy

- All artwork (the marmoset, eight era scenes, 88 items, outfits and the app icon) is original SVG drawn for this project. The interface is inspired by Apple's Human Interface Guidelines and built with React and Vite.
- Ambient sounds are generated in the browser with the Web Audio API.
- Fonts: [Nunito](https://fonts.google.com/specimen/Nunito) (SIL Open Font License); on Apple devices the system font is used.
- Libraries: [React](https://react.dev) (MIT), [lucide-react](https://lucide.dev) icons (ISC), [Vite](https://vite.dev) and [Tailwind CSS](https://tailwindcss.com) (MIT).
- Marmo Focus collects no data: no accounts on a server, no analytics, no ads, no tracking. [Privacy Policy](marmo-focus-src/legal/PRIVACY.md) · [Terms of Use](marmo-focus-src/legal/TERMS.md) · Support: ardavelioglu.apps@gmail.com

## License

© 2026 Arda Velioğlu. All rights reserved.
