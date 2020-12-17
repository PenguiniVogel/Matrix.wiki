##### Settings

Here i will go over all the possible settings and what they do.

setColor(_color: Color)
---
Sets the text color.

This setting also allows `CanvasGradient` or `CanvasPattern` as value.

Example:
```TypeScript
// Normal hex color
Matrix.Settings.setColor('#9e34eb');
```

setBackgroundColor(_color: Color)
---
Sets the background color.

This setting also allows `CanvasGradient` or `CanvasPattern` as value.

Example:
```TypeScript
// Normal hex color
Matrix.Settings.setBackgroundColor('#000000');
```

setSymbols(_symbols: string)
---
Sets the string of symbols to display.

Example:
```TypeScript
Matrix.Settings.setSymbols('Hello world!');
```

setLineLength(_lineLength: number)
---
Sets the length of a segment line.
Allowed values are `1 - 32`.

Example:
```TypeScript
Matrix.Settings.setLineLength(17);
```

setUpdateRate(_ups: number)
---
Set the render update rate (or speed of changes).

Example:
```TypeScript
Matrix.Settings.setUpdateRate(16);
```

setUpdateRateFX(_upsFX: number)
---
Set the FX update rate.

Example:
```TypeScript
Matrix.Settings.setUpdateRateFX(32);
```

setFX(_fx: MatrixFX.FX)
---
Set the FX that is to be used.

Example:
```TypeScript
Matrix.Settings.setFX(MatrixFX.BUILTIN_FX_COLUMNS);
```

setCompositeAlpha(_alpha: number)
---
Set the composite alpha value, this affects how transparent e.g. the foreground or the dot background is. It also affects how fast letters fade if the `OverlayMode` is set to `FADE`.
Allowed values are `0.0 - 1.0`.

Example:
```TypeScript
Matrix.Settings.setCompositeAlpha(0.15);
```

setCompositeMutation(_compositeMutation: boolean)
---
Sets if the composite alpha is used for the `RANDOM` letter mutation mode.

Example:
```TypeScript
Matrix.Settings.setCompositeMutation(false);
```

setMoveChance(_chance: number)
---
Sets the chance if a column will move down.
Allowed values are `0.0 - 1.0`.

Example:
```TypeScript
Matrix.Settings.setMoveChance(0.8);
```

setMutationChance(_chance: number)
---
Set the probability of a letter getting mutated in a segment if the letter mutation mode is set to `RANDOM`.
Allowed values are `0.0 - 1.0`.

Example:
```TypeScript
Matrix.Settings.setMutationChance(0.2);
```

setOverlayMode(_overlayMode: Utility.OverlayMode)
---
Sets the overlay mode.

* `FULL` <br/>
Overlay the entire canvas.

* `NORMAL` <br/>
Overlay only old content.

* `FADE` <br/>
Gradually fade out old content.

* `NONE` <br/>
Don't render the overlay.

Example:
```TypeScript
Matrix.Settings.setOverlayMode(Utility.OverlayMode.FADE);
```

setLetterMutationMode(_letterMutationMode: Utility.LetterMutationMode)
---
Set the letter mutation mode.

* `NORMAL` <br/>
There will always be a new letter at the start of the segment.

* `RANDOM` <br/>
A random letter within each segment will be replaced.

* `BOTH` <br/>
A combination of first `NORMAL` and then `RANDOM`.

* `NONE` <br/>
Don't mutate anything.

Example:
```TypeScript
Matrix.Settings.setLetterMutationMode(Utility.LetterMutationMode.BOTH);
```

setScale(_scaleX: number, _scaleY?: number)
---
Sets the scale of the canvas.

Example:
```TypeScript
Matrix.Settings.setScale(2.1);
// or also diffrent axis scaling
Matrix.Settings.setScale(2.1, 1.2);
```