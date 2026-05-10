# Multiplayer Rock, Paper, Scissors

This project is a multiplayer Rock, Paper, Scissors game built for a web browser.
It uses WebSocket communication through Socket.IO to connect players to a Node.js game server.

## Overview

Players join the game with a name, wait in the lobby, mark themselves as ready, and then choose a hand sign.
When everyone has chosen a sign, the server ends the round and sends the result to all players.

The game supports up to 4 concurrent players.

## Features

- Join the game with a player name
- See all connected players in real time
- Mark yourself as ready before the game starts
- Choose one of three signs: rock, paper, or scissors
- Automatically finish the round when everyone has chosen

## Requirements

- Node.js
- npm

## Installation

Install the dependencies with:

```bash
npm install
```

## Run the Game Server

Start the server with:

```bash
node game_server.js
```

After the server starts, open this URL in your browser:

```text
http://localhost:8000
```

## How to Play

1. Enter your name on the start page and click **Join**.
2. Wait in the lobby until other players join.
3. Click **Get Ready!** when you are ready to start.
4. When the game begins, choose **rock**, **paper**, or **scissors**.
5. After all players have chosen, the result will be shown to everyone.
6. The game resets after the round finishes, so you can play again.

## Project Structure

- `game_server.js` - Node.js server and WebSocket game logic
- `package.json` - Project dependencies
- `public/index.html` - Browser entry page
- `public/style.css` - Page styling
- `public/scripts/hand_game.js` - Browser-side game logic

## Notes

- The browser files are provided for the lab and usually do not need to be changed.
- The main task is to complete the server-side logic in `game_server.js`.