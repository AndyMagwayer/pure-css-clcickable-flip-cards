# Clickable property cards

Open [index.html](index.html) for the standalone prototype. Styles: [main.css](main.css).

## Review the semantic state of both faces

The front and back are both present in the markup while `backface-visibility: hidden` controls only their visual rendering. Rotating `.content` does not automatically expose the current side or remove the other side's content from a screen reader's reading order. For a reusable card, coordinate the visible face with semantic disclosure state and verify the accessibility tree before and after changing the card. The current checkbox/label implementation does not provide that state management. Source-level review; browser behavior not tested.
