# Recreation report — wporg-news-runner-test

Source: https://wordpress.org/news · Routes: /2003-04-publicity-and-validation, /2003-04-welcome, /

## Proof: original vs the site imported into WWS
The repo was imported into WWS (Import from GitHub, public repo, no token), the draft's saved pages were rendered with WWS's own exporter
(the same build Publish runs) and compared with the live original at 1440, 1280, 768, 390 px. Cells are the share of differing pixels
(and the full-page height difference). Side-by-side images (original | WWS | difference) are kept with the migration runner under
`runner/state/proof/`.

| Route | 1440px | 1280px | 768px | 390px |
|---|---|---|---|---|
| /2003-04-publicity-and-validation | 2.3% (h -0.1%) | 2.8% (h -0.1%) | 2.7% (h +0%) | 4.4% (h +0%) |
| /2003-04-welcome | 1.8% (h +0%) | 2.3% (h +0%) | 2.1% (h +0%) | 3.5% (h +0%) |
| / | 3.3% (h -1%) | 12.1% (h +1.1%) | 1.3% (h +0%) | 3.4% (h -0.6%) |

Largest height difference: 1.1%. Worst pixel difference: 12.1% (/ at 1280px).

## Checks beyond pixels
- Every link and button clickable over its box and its text, with the pointer cursor; menu items navigate: **21 failing** (Previous
Style Updates not clickable /2003-04-publicity-and-validation@1440; Next
The .7 Release not clickable /2003-04-publicity-and-validation@1440; get involved not clickable /2003-04-publicity-and-validation@1440; Previous
Style Updates not clickable /2003-04-publicity-and-validation@390; Next
The .7 Release not clickable /2003-04-publicity-and-validation@390; Next
Comments and Template not clickable /2003-04-welcome@1440)
- Every link on the original exists in WWS: **112 failing** (wordpress.org/ /2003-04-publicity-and-validation@1440; /2003-04-publicity-and-validation /2003-04-publicity-and-validation@1440; www.x.com/WordPress /2003-04-publicity-and-validation@1440; bsky.app/profile/wordpress.org /2003-04-publicity-and-validation@1440; mastodon.world/@WordPress /2003-04-publicity-and-validation@1440; www.threads.net/@wordpress /2003-04-publicity-and-validation@1440)
- Every text block on the original is present in WWS: pass
- Hover states match the original: pass
- Editor view (not run): not run

## Settings applied to the imported draft (not yet set by the importer)
- Page background: transparent (full-width backdrops sit at negative z and an opaque page background hides them). The editor shows its dark stage through a transparent page, so the generator also paints the page colour as the lowest backdrop object of every section.
- Desktop scale-up: 1.25 (the generator emits the 1440 design at 0.8x so WWS's 1024-px column scales back to the original size).
- Menu: hamburger set per breakpoint where the original shows one.
- Hover states (button fill/text swaps) are rebuilt as a transparent hover button laid over the element, taken from the hover capture in the dump.

## Known differences (WWS limitations, not content problems)
- Buttons with a border are rebuilt as a bordered box with the label as linked text (WWS's Button has no border), so they are no longer WWS Button objects.
- The hamburger icon is WWS's own: set to a dark 3-bar icon at about the original size and position, but the bars are thinner.
- Between 1024 and 1199 px WWS shows the desktop design where the original has its own layout.
- Form submission is not wired (no endpoint).
