# musik-player-app

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## The label can get ahead of actual playback

[index.js](index.js) changes the icon, title and `isPlaying` before calling `music.play()`, without handling rejection. If audio fails to start but the control still says Pause, check the play promise or the media’s actual events before tracking progress. When adapting it, restore the stopped UI on failure.
