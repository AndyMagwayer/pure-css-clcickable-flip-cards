# pure-css-clcickable-flip-cards

Open [index.html](index.html) to inspect the browser demo.

## Separate front tint from image

In [main.css](main.css), `.front:after` paints a translucent two-color gradient over the face independently of the inline background image in [index.html](index.html). If replacing an image produces a different color than the original file, inspect the gradient first. Test the heading contrast with bright and dark photos before changing the whole card's opacity.
