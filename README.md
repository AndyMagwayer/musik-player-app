# musik-player-app

An audio-player UI and playlist control exercise. [HTML](index.html) · [CSS](main.css) · [JS](index.js).

## Keyboard control checkpoint

The previous, play and next controls are `<i>` elements with Font Awesome classes and title attributes. Their handlers in `index.js` listen for clicks, but the elements are not native buttons or given keyboard handlers. If reusing this UI, wrap the decorative glyphs with labeled native buttons that are reachable by Tab and activated with Enter or Space. Preserve IDs (`prev`, `play`, `next`) so the existing event binding continues to locate them, and make the play/pause name reflect actual playback. This describes a recommended accessibility check; no player code was changed.
