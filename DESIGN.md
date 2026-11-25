# Trajan's Column: design rules

The history must come from the monument itself (the frieze, the inscription,
the coins, the photographs), never from styling that signals "Ancient Rome".

## Base
- The layout is modelled on the British Museum's site: black page, charcoal
  panels, hairline rules, left-aligned text, square corners.
- One page, with its sections in a fixed order.
- Two font families only: Helvetica Neue for everything, EB Garamond only for
  actual Latin text (including transcriptions of carved letters).
- White and greys on black, plus one accent (`#b4432f`), used only for what is
  selected and for what Trajan added on the map. The accent is a fill or a
  rule, never a text colour.

## Never
- Imitation Roman fonts (Cinzel, Trajan Pro), giant uppercase, wide letterspacing.
- Latin phrases or Roman numerals used as decoration or as interface labels.
- Gold or metallic interface elements, ornamental borders, frames.
- Parchment, sepia, fake stone, artificial ageing.
- Drawn or modelled wreaths, eagles, weapons or statues where a photograph exists.
- Gradients, glows, vignettes, sheen effects, blurred shadows, glass effects.
- Badges, pills and decorative labels above headings.
- Centred hero blocks, cards around everything, rounded corners.
- Animation that does not help navigation or understanding; nothing that loops.
- Theatrical button text. Labels name the action: "Play the tour", "Next scene".
- Middle dots and long dashes as separators in interface text. (The dots
  between words of a Latin inscription are part of the Latin and stay.)
- Any new colour, font, size or effect not already in this file.

## Decisions for each part
- **Hero:** the photo and a solid text panel. No boxed date label, no Latin
  line under the title.
- **Climb readout:** plain English and ordinary numbers: "Height 9", "Turn 2
  of 23", "Scene 7 of 155".
- **3D column:** the view stays on the shaft, which is the real frieze. The
  pedestal, eagles, capital and statue are not modelled; the cylinder runs on
  as plain stone past both ends. (`js/ornament.js` holds the old modelled
  parts and is no longer loaded.)
- **Inscription lens:** a plain circle with a thin white outline. No rim, no
  handle, no sheen across the stone.
- **Coins:** titles in white. Photos on plain black, captions underneath.
- **Trajan's life and name slider:** no Latin label above the name. A title
  newly added to his name is underlined in the accent.
- **Expanded Latin:** the letters supplied to fill out an abbreviation are grey.
- **Bridge:** intro text in white; captions on a solid strip.
- **Map:** black sea, dark grey land, lighter grey for the empire of AD 98,
  the accent for what Trajan added, white pins, modern English place names.
- **Latin texts and quiz:** titles in white. A right answer turns white, a
  wrong one gets an accent outline.

## Images
- Only real photographs, plans and engravings of the column or the thing being
  explained. Label reconstructions as reconstructions.
- No filters, frames or rounded corners. Every image has a plain caption and a
  credit.

## Checking
Screenshot every section at desktop and phone width and compare each one
against the "Never" list before publishing. Respect reduced-motion settings.


2026-11-25: buttons and menu links no longer carry the round arrow, and the map's back button reads "Back to the empire" (the owner's checklist of AI design tells: arrows on every button).
