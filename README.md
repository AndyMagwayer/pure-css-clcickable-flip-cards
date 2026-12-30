# pure-css-clcickable-flip-cards

Open [index.html](index.html) for the standalone browser demo.

## Locate the return button in the implicit grid row

The shared `.button` rule in [main.css](main.css) uses `grid-row: -1`. For a grid item this starts at the last explicit grid line and can create an implicit row below the existing tracks. Inspect grid overlays for both `.front .inner` and `.back .inner` when changing row definitions; place the button explicitly inside the intended final row before changing the overall card height.

Source-level review; browser behavior not tested.
