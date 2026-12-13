# Evidence: renderMd() double entity decode

Images for the upstream PR that removes the second entity-decode pass in
`renderMd()` (`static/ui.js`). This branch exists only to host them; it is not
part of any pull request.

## What was rendered

The same model output, verbatim:

```
Here is the snippet to paste into the template:

&amp;lt;div class="notice"&amp;gt;Saved&amp;lt;/div&amp;gt;

The track is Tom &amp;amp; Jerry, and the tag above should stay visible.
```

`&amp;lt;` is what a model emits when it escapes markup a second time. The
renderer must decode it once, to `&lt;` — visible tag text — and never twice,
to a literal `<` that the browser parses as an element.

## How the images were produced

- `renderMd()` extracted from the real `static/ui.js` and driven through node,
  the same way `tests/test_renderer_js_behaviour.py` drives it.
- Output placed in the app's real transcript markup
  (`.messages > .messages-inner > .msg-row.assistant-turn > .assistant-segment > .msg-body`)
  and styled by the app's real `static/style.css`, dark theme, `slate` skin.
- Captured with headless Chrome at 2x device scale: 900px wide (desktop) and
  390px wide (narrow).
- The coloured strip above each transcript is harness chrome, not app UI, so a
  screenshot says which revision produced it.

| File | Revisions compared |
|---|---|
| `evidence-desktop.png` | `54f9f9a4a` (before) vs. the PR branch (after), 900px |
| `evidence-narrow.png` | same pair at 390px |
| `before.png`, `after.png` | the individual captures |

These are renderer-level captures in a harness page, not screenshots of the
running application; the message area and stylesheet are the real ones, the
surrounding chrome is not.
