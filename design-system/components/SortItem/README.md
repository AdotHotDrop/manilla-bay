A statement the student sorts into a group.

Supply the statement, the group names as buttons, and a reason to show afterwards. Set `is-right` or `is-wrong` once answered.

**Do**
- Tie the buttons to their statement with `role="group"` and `aria-labelledby`, using a different id for each item.
- Start the reason with “Yes.” or “Not quite.”

**Don't**
- Don't offer more than four groups.

**Markup:** copy it from `components/SortItem/preview.html`. Styles are in `components/bundle.css`; put `class="asc"` on the page body.
