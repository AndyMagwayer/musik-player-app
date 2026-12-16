# musik-player-app

## Why the artwork appears twice

[index.js](index.js) uses the same `song.cover` for the player cover and the separate background image. [main.css](main.css) crops the player art with `object-fit: cover` and blurs the full-page background. A portrait cover can therefore be legible on the card but look very different behind it; review both before changing the artwork.
