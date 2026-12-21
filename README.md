# neale.dev

Personal portfolio and CV website for David Neale: Chief Architect, AWS/GCP specialist and glider pilot. Built with Hugo and deployed to GitHub Pages.

**Live site:** [https://neale.dev](https://neale.dev)

## Tech Stack

- **Generator:** [Hugo Extended](https://gohugo.io/) v0.115.4
- **Design:** Fully custom: warm paper background, red underlines and a flight trace (no theme dependency)
- **CSS:** Custom (`static/css/site.css`), no CSS framework
- **Fonts:** Inter and Space Grotesk, self-hosted
- **Hosting:** GitHub Pages via GitHub Actions
- **Analytics:** Google Analytics 4

## Editing the site

| What to update | File |
|---|---|
| Homepage introduction | `content/_index.md` |
| Census, gliding club and work sections | `layouts/index.html` |
| Career history, tools and qualifications | `content/cv.md` |
| Flying introduction and logbook entries | `content/aviation/_index.md` |
| Flight trace and logbook layout | `layouts/aviation/list.html` |
| Gallery and training posters | `content/aviation/gallery.md` and `content/aviation/posters.md` |
| Project descriptions, screenshots and demos | `content/projects/creations/*.md` |
| Navigation and contact links | `layouts/partials/nav.html` and `layouts/partials/footer.html` |
| Typography, colours and responsive layouts | `static/css/site.css` |

The project list uses each page's title, description and optional image. Hugo generates thumbnails from `static/img` and leaves the original URLs available for the full-size images.

To regenerate the flight trace, run the following command and replace the flight trace section in `layouts/aviation/list.html` with its output.

```bash
node scripts/igc-trace.js scripts/data/20260719-300km-gold-diamond.igc --title "Gold distance &amp; Diamond goal" --flown 317 --weglide 1163633
```

## Local Development

### Prerequisites

- [Hugo Extended](https://gohugo.io/installation/) v0.115.4+

### Setup

```bash
git clone https://github.com/nealedj/neale.dev.git
cd neale.dev
```

### Run dev server

```bash
hugo server
```

Site will be available at [http://localhost:1313](http://localhost:1313) with live reload.

**Windows note:** On machines with Device Guard / WDAC restrictions, use the included wrapper instead:

```cmd
hugo-server.cmd
```

### Build for production

```bash
hugo --gc --minify
```

Output goes to `public/`.

## Deployment

Pushes to `main` automatically trigger the GitHub Actions workflow (`.github/workflows/hugo.yaml`), which builds and deploys to GitHub Pages.
