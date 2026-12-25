# Ludo Legends — Play Ludo Online Free

A complete Ludo board game in the browser, in the style of classic
mobile Ludo: roll a six to come out, capture rivals, hide on safe
stars, build blockades, and race all 4 tokens home.

Original game with original code and artwork.

## Modes

- **Vs Computer** — you (Red) against 3 AI opponents with capture/safety-aware strategy
- **2 Players** — Red vs Yellow, pass and play on one device
- **3 Players / 4 Players** — local pass-and-play

## Offline play 📴

Visit the game link once while online — it saves itself on the device (PWA). After that, disconnect the internet and keep playing, even after closing and reopening the tab. You can also install it to your home screen from the browser menu.

## Rules implemented

- Roll a **6** to bring a token out of base
- **Capture** rivals by landing on them — they return to base
- ⭐ **Safe star** squares (including all start squares)
- **Blockades**: two tokens of one colour can't be passed or landed on
- **Extra turn** for rolling a 6, capturing, or getting a token home
- **Three 6s in a row** forfeits the turn
- Exact roll needed to finish; full rankings (1st–4th) with confetti
- Compact board-first screen: mode-choice window before start, clean board with no player marks
- The dice travels corner to corner to the current player — tap it at your own corner to roll
- Animated dice and token movement, sound effects, last-move ticker
- Fully responsive — mobile and desktop

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

Static site — no build step. Import this repository into
[Vercel](https://vercel.com) with the default settings and deploy.
