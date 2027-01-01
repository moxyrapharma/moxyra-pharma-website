# Changelog: restructure package (Task 1)

## Added
- `site/`: the only folder that is deployed. It holds byte-identical copies of the files that are public today, at the same URLs:
  `ar/ en/ assets/ index.html home.html en.html 404.html robots.txt sitemap.xml _headers _redirects favicon.png cover.jpg logo.jpg`
  plus `maintenance/index.html` and `maintenance/404.html` (public copies so `/maintenance/` and `/maintenance/404.html` keep working).
- `source/build.py`, `source/verify.py`, `source/baseline.sha256` (SHA-256 of every file in `site/`), this changelog, and `README.md`.

## Changed (the only change to deployment files)
- `wrangler.jsonc`: `"directory": "./"` becomes `"directory": "./site"`. Nothing else in that file changed.

## `source/build.py` cleanup (no functional change)
Line numbers refer to the previous version of the file. Each removed block was assigned and then overwritten before it was ever read, so it could not affect the output:
| Removed | Why it was dead |
|---|---|
| line 29 `PRAR = {...}` | variable never used |
| lines 237-248 first `JS = """..."""` | re-assigned at old line 289 before any use |
| lines 262-270 first `vm()` and `slider()` | both functions are redefined later; only the last definition is called |
| lines 289-306 second `JS = r"""..."""` | re-assigned at old line 440 before any use |
| old lines 462, 480, 492, 504 `VER = ...` | intermediate cache-bust hashes; only the final `VER` (computed after all CSS/JS is built) is read when pages are written |
Also changed: a documentation header; output folder is now `../site` (override with `MOXYRA_OUT`). CSS/JS blocks, copy, product data and templates are untouched, and their order is preserved because it is the cascade.
Result: building with the cleaned file reproduces all 12 generated files **byte-for-byte** (SHA-256 identical).

## Not changed
Every file in the repository root (`ar/ en/ assets/ cover.jpg logo.jpg maintenance/ .assetsignore _headers _redirects ...`) is left exactly as it is. Nothing is deleted. After the switch they are simply no longer deployed. Cleanup is a separate, later Pull Request.

## Image replacement (review copy, Nov 23 2026)
- Replaced the 14 product images in `site/assets/img/` (480 and 900 px WebP, same file names) with derived copies of the owner's newer marketing images. Conditioner was padded at the sides to 4:5 (no bottle cropping). Baseline regenerated.
- Fit correction: brand cards now use the owner's brand group images (new files `brand-*.webp`, card image ratio 16:9 so nothing is cropped); conditioner card uses contain (original 2:3 image, no padding or edit).

## Mobile menu and the how-we-grow walk (Jan 1 2027)
Requested: the homepage had no navigation at all on a phone (the five links are `display:none` below 768px and there was no menu button), and the "How we grow" list should open stage by stage on scroll, the way the reference site does.

- `source/concept-src/App.tsx`
  - `menuOpen` state and a `.mx-burger` button in `nav.mx-nav`, after the language button: `aria-expanded`, `aria-controls="mx-links"`, `aria-label` in the current language. The menu closes on a link tap, on the language switch, on Escape, and when the window grows past 768px.
  - `Counter` component for the four hero figures: counts up once from 0 when the figure first comes into view. A 2s guard writes the true figure if the count never runs, so the numbers on screen are always the real ones. With `prefers-reduced-motion: reduce` it renders the figure and never animates.
  - the steps list gets `--walk` (0 to 1) from a passive, rAF-throttled scroll listener; reduced motion pins it at 1.
- `source/concept-src/style.css` (round 8): burger and open-panel styles inside the existing `max-width:767px` block (`order:3` keeps the panel under the logo and buttons, `border-radius:26px` on the open nav), and the walk itself — a connector line that fills with `--walk`, each step fading in at its own threshold, all inside `prefers-reduced-motion:no-preference`. `--walk` defaults to 1, so with no JS and with motion reduced the list is fully lit and readable.
- `source/concept-src/index.html`: the entry was `src="/src/main.tsx"` (a leftover from another project layout); this project keeps `main.tsx` at its root, so the build could not run. Now `src="./main.tsx"`. No effect on output.
- `site/`: rebuilt. New bundle `app/index-DFZaI2iJ.js` and stylesheet `app/index-qyZkg9KP.css`; `en/index.html` and `ar/index.html` point at them. Product pages, images, PDFs and the legacy files are untouched.
- `source/baseline.sha256`: regenerated. It had drifted before this change — `verify.py` was reporting 13 changed files and 60 files missing from the baseline (the product pages, the PDFs, `app/`), so it could not pass. It now covers all 111 files in `site/` and passes.
- To rebuild: the images the source imports must be present in `source/concept-src/photos/`. They are not tracked here (size rule). The built copies in `site/app/` are byte-identical to the originals and can be renamed back: `logo-4wvwLmu7.png` → `logo.png`, `conditioner-hero-SYjYH7_Q.webp` → `conditioner-hero.webp`, and so on.

## Page-wide motion (Jan 1 2027, same branch)
Second pass, after he approved the menu and the step walk and asked for the rest of the reference site's movement.

- Hero headline arrives word by word (70ms apart), in both languages; the Arabic line splits on its own words and reads right to left.
- One shared reveal: anything marked `data-rv` rises 18px and fades in the first time it is reached, with a 90ms stagger through `--i`. Applied to section headings, the value and what-we-do tiles, the brand cards, the certifications, the why tiles and the two partnership cards, and the contact form. The hidden state only exists under `.mx-mo`, which the script adds when motion is allowed, so no JavaScript means the page is simply visible.
- The three certifications draw a small seal (circle, then tick) once their card is in view.
- The four hero figures get a hairline above them that draws across, and they still count up when reached. The count now starts from the true figure on screen rather than from zero, so a reader who never reaches them never sees a false number.
- Products become a swipeable shelf on phones: horizontal, snapping, next card peeking, full bleed to the screen edge. Right to left follows the page direction.
- The header moved out of the hero into a sticky bar: dark over the hero, white with a shadow once you scroll, so the menu is always one tap away.
- All of it sits inside `prefers-reduced-motion:no-preference`. With reduced motion there is no class, no animation and no hidden element: every reveal is already at rest, the seals are drawn, the hairline is full width and the step list is fully lit. Verified at phone width in both languages.
