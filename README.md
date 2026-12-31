# pure-css-clcickable-flip-cards

Open [index.html](index.html) for the standalone browser demo.

## Keep back-face text scrollbars local

[main.css](main.css) uses `overflow: auto` on `.back .description` but defines `::-webkit-scrollbar` styles without a component selector. If integrating the card into a full page, these rules may also restyle unrelated scrollable lists and panels. Scope the scrollbar selectors to the description and compare the overflow area with the rest of the page.

Source-level review; browser behavior not tested.
