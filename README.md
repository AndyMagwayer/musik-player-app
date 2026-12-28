# musik-player-app

Source: [entry page](index.html).

## Gate seek actions until duration is available

[index.js](index.js) initially loads the song source but immediately binds the click handler for `player-progress`. The seek calculation multiplies the clicked ratio by `music.duration`, which can be `NaN` before metadata loads. In a test fixture using authorized media, click immediately after loading and compare with a click after metadata is available. A future adaptation should ignore seeks and avoid invalid duration labels until duration is finite and positive.
