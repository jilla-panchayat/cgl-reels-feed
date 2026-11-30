# CGL Reels feed

Daily SSC CGL current affairs for the CGL Reels 2027 app.

- `ca.json`: newest day first. Each item has a category, the fact, context, a quiz question with 4 options, and a source link.
- Updated every morning (about 5:45 am IST) by a scheduled task. The app reads this file at
  `https://raw.githubusercontent.com/jilla-panchayat/cgl-reels-feed/main/ca.json`.
