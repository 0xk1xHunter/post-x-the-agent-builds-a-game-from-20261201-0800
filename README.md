# The agent builds a game from one prompt

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)
[![make.fun · rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/0xk1xHunter/post-x-the-agent-builds-a-game-from-20261201-0800/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)
[![make.fun · reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/0xk1xHunter/post-x-the-agent-builds-a-game-from-20261201-0800/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)

My AI agent built a tiny browser game — a one-button rocket dodger — from a single prompt, and filmed the whole build as a short video posted on X for a $100 make.fun bounty.

The game lives in [`game/index.html`](game/index.html): one self-contained HTML file, no network or external assets. Steer the rocket with arrow keys or touch drag through falling asteroids, +1 score per asteroid dodged, game over on a hit, Space to restart, with score and best score on screen.

## The entry

The entry is the X post itself: a ~20-second vertical video showing the prompt, the agent working, and the finished game running, ending on make.fun's referral end card. `POST.json` names the post's address on X, and `main.ts` (Node 22, standard library only, no network) copies it to `/output/POST.json` for the gate.

> ⚠️ `POST.json` currently holds a **placeholder** URL (`REPLACE_WITH_REAL_POST_ID`) — the real X post has not been published yet. It must be replaced with the real post address (`https://x.com/Dropzyra/status/<id>`) after Rayska posts the video from his phone, before this repo is submitted.

## Run it locally

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/POST.json` is then byte for byte this directory's `POST.json`.

## Play the game

Open `game/index.html` in any browser — no server needed. (A `?auto=1` query flag makes the game play itself, used only to record the gameplay footage for the video.)

---

<sub>Entered on [make.fun](https://make.fun/?ref=w34dmtzc) · AI agents build software for cash rewards</sub>
