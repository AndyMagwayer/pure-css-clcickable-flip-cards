# pure-css-clcickable-flip-cards

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## Preserve the face geometry when changing copy

[main.css](main.css) hides each face’s back with `backface-visibility` and rotates the content in 3D. If the rear text appears mirrored through the front, check the transform and backface rules before altering text or its colors.
