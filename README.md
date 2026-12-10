# Multiplayer Tic-Tac-Toe

A browser-based, two-player Tic-Tac-Toe prototype using Node.js, Express, and Socket.IO for room-based multiplayer communication.

## Features in the checked-in code

- Players enter a room name in the browser.
- The server pairs two connected players in a room.
- Moves are broadcast to both players in real time.
- A player disconnecting notifies the remaining player.
- The browser includes a nine-cell board and restart control.

## Technology

- Node.js
- Express
- Socket.IO
- HTML, CSS, and client-side JavaScript

## Project layout

- Index.html — browser game page.
- script.js — Socket.IO client and board interactions.
- styles.css — board styling.
- .replit/index.js — Express and Socket.IO server.
- .replit/package.json — server dependencies and start script.

## Setup

The package manifest and server are inside the .replit directory:

~~~bash
cd .replit
npm install
npm start
~~~

The server uses PORT when provided, otherwise port 3000.

## Known setup issue

The server currently serves files from .replit/public, while the checked-in browser files are at the repository root. The HTML page also needs to be placed in the served directory (and its filename/path aligned) or the server's static directory must be corrected before the game can be tested end-to-end. The restart control emits a server event, but the checked-in server code does not currently handle restartGame. This repository should be treated as a prototype until those issues are fixed and tested.
