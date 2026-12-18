# musik-player-app

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## The scrubber depends on loaded duration

[index.js](index.js) converts a position on the progress bar to seconds by multiplying it by the audio duration. When adapting the player, defer seeking until duration is finite, and test clicking near each end of the bar after metadata loads as well as before.
