# 2048

The 2048 puzzle in Vue.js, with animated tiles, a choice of board size and theme, and saved games. Play with the arrow keys, or swipe on a phone.

**Live demo:** https://game-2048-vert.vercel.app

![The start menu: board size, Play, Theme and Rate me](docs/screenshot.png)

## Built with

Vue 3 with the Composition API, set up with Vue CLI. The game rules are in [`src/components/games/2048/gameLogic.js`](src/components/games/2048/gameLogic.js), and each board size keeps its own saved game in the browser's local storage, so you can pick up where you left off.

## Run it locally

```bash
npm install
npm start
```
