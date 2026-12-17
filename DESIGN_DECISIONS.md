# Design decisions

## Objective
Reconstruct Ninth Meridian into a true portfolio website and stop using non-portfolio metaphors.

## Chosen direction
A personal portfolio demonstration with one dominant portrait-led hero, a sticky identity rail on desktop, clear sectioned reading order, editorial but compact writing, and a sharper palette: periwinkle, ultramarine, cherry red and tangerine.

## Disclosure model
The persona copy is fictional placeholder content. The photography is real and openly licensed. That difference is disclosed inside the page and repository.


## Palette correction — 2026-12-04
User rejects recurring cream backgrounds. Ninth Meridian uses saturated periwinkle #B8C2FA, ice-lilac #DFE5FF, indigo ink #171B49, ultramarine #282593, cherry #A51F3D and tangerine #FF986C. All prior cream gradients, beige photo mats and yellow-green accents were replaced. Portrait photography and layout are retained. No universal studio palette: choose a distinct background for each project.


## Visual polish — 2026-12-17
Increase prominence of the opening photograph while preserving original aspect and cinematic frame transitions.
Retain the established palette, font families, source attribution, content and all existing interaction logic. This is a scoped composition revision, not a catalogue identity change.

### Source delivery — 2026-12-17
Owner explicitly requested direct main source commit on 2026-12-17 after being informed of incomplete predeployment QA; not a release-ready certification. Automatic deployment may follow.

- Scoped core geometry and interaction passed at 320, 390, 1440 and 844x390; mobile reverse, text resize, spacing and reduced-motion checks passed.
- Formal predeployment gate incomplete; no independent visual verification or full release sign-off.
- User explicitly instructed direct main source commit despite disclosed gaps.
- Rollback baseline: `2c35d33fcd0fb8b468793ff502bf76a1a83128be`. Revert the polish commit rather than force-push.
