The side list of steps in a lesson, with ticks for finished ones.

Supply the steps in order and which are done. It sticks 16px from the top on wide screens and moves above the lesson below 860px.

Lay the page out like this. The list goes after the lesson in the markup:

```html
<div class="asc-wrap">
  <div class="asc-cols">
    <div>Lesson cards</div>
    <nav class="asc-nav" aria-label="On this page">Steps</nav>
  </div>
</div>
```

**Do**
- Mark finished steps “✓ Done”.
- Match each link to the card heading.

**Don't**
- Don't add links that leave the lesson.

**Markup:** copy it from `components/LessonNav/preview.html`. Styles are in `components/bundle.css`; put `class="asc"` on the page body.
