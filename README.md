# musik-player-app

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## Track changes resume playback

In [`index.js`](index.js), next, previous and the audio `ended` event all run `changeMusic`. It wraps the playlist index with modulo arithmetic and calls `playMusic` after loading, including when the player was paused before pressing Next. If adapting the player, decide separately whether manual navigation should preserve pause.
