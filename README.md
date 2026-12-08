# Anything Goes Chess

A two-player chess board where **any move is allowed**: legal or not. Made for playing out AI-vs-AI games
(where the AI sometimes suggests illegal moves) with two people on separate laptops.

**Play:** https://feathersmcgraw1.github.io/anything-goes-chess/

- One player presses **Start a game** and sends the link; the other opens it.
- Drag or click pieces anywhere, or type moves like `Nf3`, `exd5`, `O-O`, `g1f3`.
- Illegal moves are played anyway and flagged in red, with a running tally per side.
- Add or remove pieces, promote, undo, flip the board, copy the FEN or move list.

Moves sync through the public HiveMQ MQTT broker; anyone with a game's link can see and move in that game.
Uses [chess.js](https://github.com/jhlywa/chess.js) (BSD-2) to check legality and [MQTT.js](https://github.com/mqttjs/MQTT.js) (MIT).
