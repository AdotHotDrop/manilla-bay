The button, in plain, filled and send styles.

Supply a short verb phrase. Plain is the default. `is-go` is the main action in an activity. `is-send` is the gold, full-width button that sends a prompt. A toggle sets `aria-pressed`, which fills it navy.

**Do**
- Use one filled button per activity.
- Say what happens: “Check my quiz”, “Copy my answers”.

**Don't**
- Don't use the gold button for anything except sending.
- Don't go below `control-height`.

**Markup:** copy it from `components/Button/preview.html`. Styles are in `components/bundle.css`; put `class="asc"` on the page body.
