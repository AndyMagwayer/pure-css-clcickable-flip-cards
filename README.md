# pure-css-clcickable-flip-cards

Open [index.html](index.html) for the standalone CSS demo.

## Independent toggles and future single-open mode

Each `.more` input in [index.html](index.html) is a checkbox, not a radio button. Even with identical names, checkboxes can stay checked at the same time; the sibling selector in [main.css](main.css) has no rule to close a different card. This is fine for comparing apartments side by side. If adapting to a single-open display, choose and document an explicit shared state model rather than assuming the layout enforces it.
