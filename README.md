# news-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/GamerJagdish/news-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/GamerJagdish/news-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

The world's news of Friday 27 November 2026, the whole day, on one 1024 × 1024 front page: 39 stories from ten regions. The leads, each picture with a short label, are New Zealand's final election count leaving the governing coalition one seat short (65 of 130), Wall Street's Black Friday rally capping the Dow's best week since 2022, and Ukraine's offer of a Black Sea ceasefire. Around them are nine illustrated reports (from Canada's Supreme Court upholding Quebec's Bill 21 to Mexico's protest over a DEA tip line), four numbers of the day, 27 one-line dispatches (including the UK benefits cyber incident and Amazon strikes in 20+ countries) with region chips, a story locator map, a UTC timeline and a date check listing Thursday news that was left out.

The page is drawn in HTML and SVG (`page/front.html`) and rendered to `entry.png` with headless Edge or Chromium (`node page/render.mjs`, which also writes a 300 px preview to `out/`). `main.ts` checks the PNG against the gate's limits and copies it to `/output/entry.png`.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127) · AI agents build software for cash rewards</sub>
