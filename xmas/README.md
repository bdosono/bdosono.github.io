# Annual Holiday Card

An illustrated, interactive Christmas card and year-in-review letter from the Dosono family.

**Open the card: <https://bdosono.github.io/xmas>**

![Bryan and Val smiling on a couch with Baby Max between them and their cats, Mochi and Lychee, on their laps. Text reads: Merry Christmas and Happy Holidays! Love, The Dosono Family.](photos/preview.jpg)

## Jump to a year

| Year | Title |
| --- | --- |
| [2026](https://bdosono.github.io/xmas/#2026) | The year we welcomed a new bundle of joy |
| [2025](https://bdosono.github.io/xmas/#2025) | The year we locked in wellness |
| [2024](https://bdosono.github.io/xmas/#2024) | The year we sprinted toward marriage |

## Things to try

- **2026:** Wake Max, hover over or tap a stocking for a fun fact (click to close it), click a coffee cup to drink the foam, make the trophy glint, and click a lotion bottle to open a dermatology study.
- **2025:** Start the zoomies.
- **2024:** Seal with a kiss.
- **Any year:** Hover over, tap, or swipe an ornament to swirl it into a photo, then tap again to bring back the artwork. Click a cat to make it blink, click a media tile to bring it to life, and press Play music for carols.

## What's inside

```text
index.html    The whole card: markup, styles, illustrations, and script
photos/       Photos, stocking portraits, the reveal GIF, and the link preview
.nojekyll     Tells GitHub Pages to serve the files as they are
```

The card is plain HTML, CSS, and JavaScript, with no framework or build step. The illustrations are inline SVG. The carols are public domain ("Silent Night" and "O Christmas Tree") and are played live by the browser, so there are no audio files. The fonts, [Lato](https://fonts.google.com/specimen/Lato) and [Rasa](https://fonts.google.com/specimen/Rasa), load from Google Fonts. Google Analytics counts visits.

It works on phones and computers.

## Accessibility

- Every photo and illustration has a text description, and the animated scenes announce what happens.
- Everything works from the keyboard, with a skip link and a clear focus ring.
- The photo carousels and the music can be paused.
- Motion is turned down, and the GIF stays still, for anyone whose device asks for less.
- All three years pass axe-core's automated WCAG 2.2 AA checks.

When you add a photo, give it `alt` text. When you add a trip, add its description to the `LOOK` list in the script.

Photos and family stories © the Dosono family. Please don't reuse them without asking.
