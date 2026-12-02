# MyScape — scape architecture

A single-file page that redraws the hand-drawn MyScape schema as an interactive diagram.

- **One HTML file, zero external requests.** No CDN, no fetched fonts, no runtime fetch.
- **Honest labelling.** Each node is tagged VERIFIED (term confirmed in the project's mythos),
  INFERRED (word read from the sketch, meaning read from its position), or OPEN (word read,
  meaning not given — not invented).
- Verified at 390px and desktop: no horizontal overflow, no label collisions,
  labels render at ~12px effective size.

Source sketch: `Myscape Skema.jpeg` (pencil, 1600x1200).
