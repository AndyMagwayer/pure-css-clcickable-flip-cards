# pure-css-clcickable-flip-cards

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## Keyboard access caveat

The state lives in a checkbox, but the current `.more` rule is `display: none`, and the inputs are marked `aria-hidden`. Clicking the visible labels is not evidence that the same control works with Tab and Space. Before reusing the cards, expose a keyboard-operable toggle and test switching both ways without a mouse.
