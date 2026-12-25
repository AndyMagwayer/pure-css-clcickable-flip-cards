# pure-css-clcickable-flip-cards

Open [index.html](index.html) for the standalone CSS demo.

## Keep each flip control bound to its own card

The three listings in [index.html](index.html) use distinct checkbox IDs `card1`, `card2`, and `card3`. Each pair of Details and return labels must point at its own ID; [main.css](main.css) rotates the following `.content` when that checkbox is checked. When duplicating a listing, assign a fresh ID in all three places. Suggested check: open two cards independently, then close one and confirm the other stays open.
