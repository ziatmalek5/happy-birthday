# A Little Book About You ♡

A five-page digital birthday scrapbook. Plain HTML + CSS + JavaScript, no frameworks, no build step.

## Open it
Double-click `index.html`. (Fonts load from Google Fonts, so use it with an internet connection.)
To share it with her, drag the whole folder onto https://app.netlify.com/drop (or use GitHub Pages) and send her the link.

## 1. Change the names (script.js, top of the file)
```js
const CONFIG = { herName: 'Her Name', myName: 'Your Name', ... }
```
Her name appears on the cover, the letter, the Future Dr. note and the driving-club card. Your name signs the letter.
The secret date is `20/12/2003`. She can type `20122003` or `20/12/2003`.

## 2. Music
Put your song at `assets/music/birthday-song.mp3`. It starts when she opens the book (browsers need a tap first),
keeps playing across all pages, and has play/pause + mute buttons (top right).

## 3. Photos — everything lives in `assets/images/`
To swap a picture, save your photo with the SAME file name. If a file is missing, its frame shows the file name it is waiting for.

| File | Where it appears |
|---|---|
| `childhood-01-birthday-hat.jpg` | Page 2 big polaroid + "then" photo |
| `childhood-02-birthday-hat.jpg` | Page 2 gingham polaroid |
| `childhood-03-portrait.jpg` | Page 2 pink wooden frame |
| `childhood-04-baby-chair.jpg` | Page 2 |
| `childhood-05-giggles.jpg` | Page 2 |
| `childhood-06-sunglasses.jpg` | Page 2 |
| `childhood-07-with-cat.jpg` | Page 2 |
| `her-now-01.jpg` | Page 2, the "now" photo |
| `us-01` … `us-09` | Page 4 (see names in index.html) |
| `driving-01.jpg`, `driving-02.jpg` | Page 4 driving-license section — **you still need to add these two** |
| `future-doctor-01.jpg`, `future-doctor-02.jpg` | Page 5 Future Doctor |

Tip: square-ish photos (about 1000 px wide) look best and keep the site fast.

## 4. Edit the words
* Letter: `index.html`, page 3 (`<article class="letter-paper">`).
* The 23 reasons: `REASONS` list in `script.js`.
* Captions: the `<figcaption>` under each photo in `index.html`.
* Colors and fonts: the `:root` block at the top of `style.css`.

## Files
```
index.html   all five pages + the SVG illustration sprite
style.css    design system, backgrounds, layouts, animations
script.js    page turns, date lock, music, confetti, reveals
assets/      images/  music/  textures/
```
