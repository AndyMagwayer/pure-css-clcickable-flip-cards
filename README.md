# pure-css-clcickable-flip-cards

Open [index.html](index.html) for the standalone CSS demo.

## Track icon styling separately from rating data

The listing text and room counts are present in [`index.html`](index.html), but the stars and return-arrow use empty `<i>` elements with Font Awesome classes. The document only links `main.css`, not an icon library. If the rating row or return arrow is blank, inspect the icon dependency first; the checkboxes and 3D transform can still work. Use a text label for the return control when adapting the design.
