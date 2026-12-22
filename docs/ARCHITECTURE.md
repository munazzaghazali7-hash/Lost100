# Architecture

One static page: index.html, game.js, answers.json, style.css. Vanilla JavaScript, no libraries, no backend. Hosted on GitHub Pages. For local testing run `python -m http.server`, because answers.json will not load from a file path.

## answers.json
`[{ "prompt": "Get dinner tonight", "answers": [{ "names": ["mess", "hostel mess"], "tier": 3 }] }]`

## game.js
- State machine: start, reading, answering, result, end.
- Matching: lowercase, trim, drop punctuation and filler words (a, the, my). Exact alias first, then edit distance 1 for words of 5+ letters.
- Timer uses timestamps, so a background tab cannot freeze it.
- Daily seed from the local date.
- localStorage for best score, wrapped in try/catch.
- The room is one inline SVG in index.html. game.js sets data-mood (full, low, critical) from cash, and style.css shows or hides parts.
- Colours are CSS tokens from DESIGN.md. Fonts load from Google Fonts with fallbacks.
- Player text is inserted with textContent, never innerHTML.
