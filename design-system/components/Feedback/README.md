A tinted message that answers what the student just did.

Supply the message and a state: neutral, `is-good` or `is-bad`. Set `aria-live="polite"` on the element so screen readers hear changes.

**Do**
- Let the words carry the result. Color only supports them.
- Say what to try next.

**Don't**
- Don't scold. “Not quite. Try another answer.” is the tone.

**Markup:** copy it from `components/Feedback/preview.html`. Styles are in `components/bundle.css`; put `class="asc"` on the page body.
