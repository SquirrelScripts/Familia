# Familia 🌳

A quick, static family tree. No build step, no backend — just an `index.html` that reads
`data.json` and draws a descendant tree. Part of the [SquirrelScripts](https://squirrelscripts.github.io/) stash.

**Live:** https://squirrelscripts.github.io/Familia/

## Editing your tree

Everything lives in [`data.json`](data.json). Each person can have:

| field      | meaning                                  |
|------------|------------------------------------------|
| `name`     | required                                 |
| `born`     | birth year (string), optional            |
| `died`     | death year (string), optional            |
| `note`     | short blurb shown under the name         |
| `partner`  | a single spouse object (same fields)     |
| `children` | array of child nodes (each same shape)   |

```json
{
  "title": "The Doe Family Tree",
  "subtitle": "roots and branches",
  "root": {
    "name": "John Doe",
    "born": "1932", "died": "2011",
    "partner": { "name": "Jane Doe", "born": "1935" },
    "children": [
      { "name": "Robert Doe", "born": "1958" }
    ]
  }
}
```

Edit, commit, push — GitHub Pages redraws it. To preview locally, run a tiny server
(opening the file directly won't load JSON):

```powershell
python -m http.server 8000
# then open http://localhost:8000
```

## Publishing

Enable **Settings → Pages → Deploy from branch → main / root** on this repo and it goes live at
`https://squirrelscripts.github.io/Familia/`.
