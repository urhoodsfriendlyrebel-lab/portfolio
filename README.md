# Julianne Leonard's portfolio website

A static one-page site: `index.html` (layout and design), `projects.js` (all project content), `img/` (images). No build step. GitHub Pages serves it as-is.

## Add a project

1. Make a folder for its images, for example `img/tarot-deck/`. Use JPG or PNG under about 300 KB each (around 1600 px wide is plenty).
2. In `projects.js`, copy an existing project block, paste it where you want it in the list (order = order on the page), and edit:
   - `title`, `summary`, `did` (your part), `help` (AI tools or collaborators)
   - `type`: `pro`, `personal`, `product` or `demo`
   - `status`: optional, such as "Coming soon"
   - `area`: the filter group. A new area name creates a new filter button automatically
   - `images`: `["img/tarot-deck/cover.jpg", "Caption"]` lines; the first is the card cover
   - `credit`: optional image credits (required for NASA/ESA images)
3. Save and upload both the images and `projects.js` to the repository. GitHub Pages updates in a minute or two.
4. Browsers keep an old copy of `projects.js` for up to 10 minutes. To make changes show immediately, also change the date after `projects.js?v=` near the bottom of `index.html` (any new text works).

To hide a project without deleting it, set `show: false`. To change your email or links, edit `SITE` at the top of `projects.js` (a link with an empty `url` is hidden).

## Editing on github.com (no software needed)

Open the file in the repository, click the pencil icon, edit, then "Commit changes". To add images, open the `img` folder and use "Add file" > "Upload files".

## What must never go in this repository

This repository is public. Keep these out: unpublished source code (including Astrology Interpretation Lab builds), the interpretation framework and its drafts, research reports, the Excel build engine and fulfillment documents, full product PDFs, customer or employer files, and anything with personal birth data or contact details. Use listing graphics and screenshots only.

## Rules for content

- No invented clients, results, testimonials or experience.
- Label every project honestly and say where AI tools or collaborators helped.
- Show employer work only with permission.
