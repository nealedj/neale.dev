---
title: "Colophon"
description: "How I built neale.dev and plotted the flight from Usk."
---

[Hugo](https://gohugo.io/) builds this site from Markdown, HTML templates and a single stylesheet. The [source is on GitHub](https://github.com/nealedj/neale.dev). GitHub Actions publishes it to GitHub Pages when I push to the main branch.

The typefaces are Inter and Space Grotesk. Both are served from this site.

## Flight data

The [flight from Usk](/aviation/#trace) is plotted from the IGC file my logger recorded on 19 July 2026. A [small script](https://github.com/nealedj/neale.dev/blob/main/scripts/igc-trace.js) reads the declared task and the GPS fixes from the same file. That's how you can see where I meant to go and where I actually went.

The weather report on that page is the latest METAR for Cardiff Airport (EGFF), supplied by the Norwegian Meteorological Institute.
