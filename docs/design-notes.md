# Design notes

The choices behind how Chairs looks and reads.

## Reading themes

Seven themes are available on every page from the header: Paper, Neobrutalism, Max brutalism, Claymorphism, Glassmorphism, Blueprint and Risograph. The choice is stored in `localStorage` as `chairs-theme` and applied before first paint, so there is no flash of the wrong theme. The presentation deck keeps its own theme toggle.

Theme accents that would fall below 4.5:1 at small sizes were darkened for the reading surface: Max brutalism, Claymorphism and Risograph use a text-safe accent while keeping the brighter brand colour for fills.

## Typography

Reading copy is set at 1.18rem (about 19px) with a 72-character measure and 1.68 line height. Section headings run from 1.78rem to 2.55rem, and module titles to 3.9rem. The scale is deliberately larger than a marketing site because this is a learning surface read at length.

## Accessibility

One `h1` per page, landmarks, a skip link, visible focus, labelled dialogs and 44px primary touch targets. Theme text colours are checked at 4.5:1 or better at body size, including the darkened accents. Motion respects `prefers-reduced-motion`.

## Images

Eight historical photographs in Module 5, all public domain or CC BY-SA, credited on the slide and sourced from Wikimedia Commons. The deck inlines them; readers load them from `/assets/img/`.

## Notes

- Root deep links are preserved: `/#s42` forwards to `/deck/#s42`.
- The previous root-scope service worker is unregistered when the new home page loads, so returning visitors get the site rather than a cached deck.
- The pre-rebuild single-file deck remains in git history.
