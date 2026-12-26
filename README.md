# Audio player UI

## Check whether the progress click lands on the correct reference

In [index.js](index.js), `setProgressBar` divides `e.offsetX` by `playerProgress.clientWidth`. But clicking a child such as the filled `.progress` or a duration label may make the event offset relative to a different element. In a test with authorized audio loaded, compare clicks at identical horizontal positions on filled and unfilled areas. A future adaptation can calculate the position from `e.clientX` and the progress wrapper's bounding rectangle instead.
