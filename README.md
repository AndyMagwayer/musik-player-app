# musik-player-app

Source: [entry page](index.html).


## Refresh duration on metadata, not only playback ticks

[index.js](index.js) initializes the source with `loadMusic` and updates the displayed duration only from a `timeupdate` listener. On a test fixture with permitted media, load a paused source and compare the duration label before playback against its metadata. A future UI can reset progress at source changes and refresh duration on metadata events without requiring the track to advance.
