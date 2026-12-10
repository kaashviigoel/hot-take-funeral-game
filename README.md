# Hot Take Funeral

A dramatic, pass-the-phone music party game for friends. Everyone responds to the same absurd situation with a secret song choice; tracks are shown anonymously, then the group votes one person at a time.

Live game: [hot-take-funeral-game.vercel.app](https://hot-take-funeral-game.vercel.app)

## How a game works

1. Choose the number of players and rounds.
2. Pass the phone so everyone enters their own name once.
3. The game deals a random situation from a pool of 45 prompts.
4. Each player privately enters a song for that situation.
5. The phone is passed again: each player votes privately for the anonymous track that fits the situation the least.
6. After every vote, the chosen track and player are revealed.
7. A new random situation begins without re-entering names.

The game deliberately keeps the consequence flexible: water, a snack, a dance, a skip, or any consensual house rule.

## Local development

Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://127.0.0.1:5173`).

To create a production build:

```bash
npm run build
```

The static production files are generated in `dist/`.

## Deployment

This repository is linked to Vercel. Deploy the current project with:

```bash
vercel --prod
```

The production alias is `https://hot-take-funeral-game.vercel.app`.

## Project structure

```text
src/
  main.js    Game state, flow, categories, pass-the-phone voting
  style.css  Core visual system
  rooms.css  Game-screen and interactive-prop styling
index.html   Vite entry page
```

## Current categories

There are 45 situation-based categories, including: the alimony ending, becoming CEO of a glitter company, being chased through IKEA by a tiny horse, getting a 1 a.m. “hey stranger” text, discovering a note in the shared fridge, a company-van student-loan windfall, and sprinting for a closing airport gate. Every round randomly deals one situation for all players to answer.

## Notes

- The game is designed for one shared device in pass-the-phone mode.
- Names and song picks are stored only in the browser during the current game.
- The lobby props are interactive: tap cards, the record, cups, and incense for little visual responses.
