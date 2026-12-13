# Greenfields Lodge website

One page per menu heading: `index.html` (home), `about.html`, `team.html`, `sales.html`, `gallery.html`, `graduates.html`, `news.html`, `contact.html`. Photos, the logo and the shared stylesheet (`site.css`) are in `assets/`.

## Editing

- Change words by editing the text in the page's `.html` file.
- Every page repeats the same header (logo and menu) and the same contact footer. A change to the menu or the contact details has to be made in every page.
- The yearling cards are under the "Our draft" label in `sales.html`. Each card has a "Photo coming soon" tile, a lot line, the sire x dam heading and the selling points.
- To add a photo, put the file in `assets/` and point an `<img src="assets/your-file.jpg">` at it.
- There is no Services page yet. The Services menu link is in every page but carries the word `hidden`. Add `services.html` and remove `hidden` from the link to show it.

## Rules for the wording

- A Greenfields graduate is only ever named under its dam, never credited to its sire.
- Hong Kong horses are described as "successful Hong Kong export (name)", with no Hong Kong dollar figures.
- Earners are written as "dam of Name ($284,000 in prizemoney)".

## Publishing

The site is served by GitHub Pages from the `main` branch. A change merged to `main` is live in about a minute.
