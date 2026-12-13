# Greenfields Lodge website

The whole site is one page: `index.html`. Photos and the logo are in `assets/`.

## Editing

- Change words by editing the text in `index.html`. Each part of the page is a `<section>` with an id: `about`, `team`, `sales`, `gallery`, `graduates`, `news`, `services`, `contact`.
- The yearling cards are under the "Our draft" label in the `sales` section. Each card has a "Photo coming soon" tile, a lot line, the sire x dam heading and the selling points.
- To add a photo, put the file in `assets/` and point an `<img src="assets/your-file.jpg">` at it.
- The Services section is hidden until its four cards are written. Remove the word `hidden` from the `<section id="services" ...>` tag and from the Services menu link to show it.

## Rules for the wording

- A Greenfields graduate is only ever named under its dam, never credited to its sire.
- Hong Kong horses are described as "successful Hong Kong export (name)", with no Hong Kong dollar figures.
- Earners are written as "dam of Name ($284,000 in prizemoney)".

## Publishing

The site is served by GitHub Pages from the `main` branch. A change merged to `main` is live in about a minute.
