# pure-css-clcickable-flip-cards

Open [index.html](index.html) for the standalone browser demo.

## Keep the first row reachable when cards wrap

The wrapping `.wrapper` is vertically centered by a column-flex body whose height is exactly `100vh`. On a short or narrow screen the listing rows may exceed that height; centered overflow can extend above the initial viewport. Test top-of-page access with multiple wrapped cards, and use a min-height and overflow-safe vertical alignment in a derivative rather than just resizing the description scroller.

Source-level review; browser behavior not tested.
