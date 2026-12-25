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

- **2026:** Wake Max, hover over or tap a stocking for a fun fact, and click a lotion bottle to open a dermatology study.
- **2025:** Start the zoomies.
- **2024:** Seal with a kiss.
- **Any year:** Play the music. Browsers hold sound until you click or tap.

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

## Preview it on your computer

Open `index.html` in a browser, or start a small local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Add next year's card

1. In `index.html`, copy one of the `<main id="v2025">` sections and give it the new year's ID, such as `v2027`.
2. Add the year to the `#years` menu, the year cards in `#more`, and the `Y` list in the script. The first page people see is the fallback year in `show`.
3. Add the year's trips with another `hang(...)` call, which draws the ornaments.
4. Put new photos in `photos/`. Resize them to about 1,500 pixels wide so the page stays quick.

## Credits

Card by Bryan Dosono, designed and built with [Claude](https://claude.ai).

Photos and family stories © the Dosono family. Please don't reuse them without asking.
