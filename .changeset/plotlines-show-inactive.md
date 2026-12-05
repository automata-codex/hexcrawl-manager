---
'@achm/web': minor
---

Add a "View inactive" checkbox to the plotlines index page.

Plotlines marked `campaignStatus: inactive` are still hidden by default. Checking
the box shows them with an `inactive` badge. The checkbox state persists in the
`show-inactive` URL param, the same as on the encounters and clues lists.

- New `PlotlineCardList.svelte` renders the card grid client-side so it can filter.
  It copies the `Card.astro` styling, so the cards look the same as before.
- The checkbox label shows how many plotlines are inactive.
