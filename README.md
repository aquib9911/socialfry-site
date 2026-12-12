# SOCIALFRY — social-first creative studio website

**Live site:** https://aquib9911.github.io/socialfry-site/

One-page studio site with a scroll-driven intro, a 3D iridescent "form study", a pinned work showcase, a draggable partner cube and a swing-aside menu.
All branding, copy, partner names and artwork are original placeholders. Nothing is taken from real brands.

## Run
No build step. Serve the folder over HTTP (the 3D library loads as an ES module, which browsers block from `file://`):
```
python3 -m http.server 5173
```
Open http://localhost:5173

## Update the live site
1. Open the repository on GitHub and choose **Add file → Upload files**.
2. Drop in the changed files (usually just `index.html`) and press **Commit changes**.
3. GitHub Pages republishes from the `main` branch in a minute or two.

## Files
- `index.html` – the whole site: markup, styles and scripts. The Form Study star image is embedded in it, so it works even if `assets/` is missing.
- `assets/star-form.png` – the source image for the Form Study star (fallback copy).
- `assets/star-intro.png` – the star used in the opening animation and as the "O" in the wordmark.
- `vendor/` – libraries, kept local so the site has no outside dependencies:
  - `gsap.min.js` + `ScrollTrigger.min.js` (GSAP 3.12.5) – timelines and scroll-linked animation
  - `lenis.min.js` – smooth scrolling
  - `three.module.js` – WebGL renderer for the Form Study star

## Sections
`#top` hero · `#about` studio + Form Study · `#caps` capabilities · `#work` selected work · `#friends` partner cube · `#contact` footer

## Motion details
- **Intro:** the iridescent star grows in on a dark screen and floats while a loader counts up. Then the dark screen wipes up and the star flies down into the SOCIALFRY wordmark, where it takes the place of the "O" and rocks gently, leaning into the scroll. The letters slice together around it. "Skip intro" jumps straight to the page.
- **Form Study:** a 3D iridescent star built from `assets/star-form.png`. It starts small and grows to full size as you scroll it into view, breaking out of the black panel. No cursor effects.
- **Capabilities:** on hover a dark fill sweeps up through the row and the text flips to sand.
- **Work:** the section pins while the project cards fan and slide past a scrolling marquee.
- **Friends:** a 3D cube of partner names over a sand tile grid. Drag to spin it; it snaps back to the nearest face. On scroll the panel grows to fill the screen and merges into the footer.
- **Menu:** clicking the menu button swings the whole page half a screen to the left and tips it 12°, uncovering the menu underneath (dark over light sections, sand over dark ones). Close, Esc, or a tap on the page swings it back; a menu link swings back first, then scrolls to its section.
- **Theme:** the page shifts from sand to dark as you scroll into the work and friends sections.

## Smoothness
- Animations that run every frame (marquees, pixel band, globe, cube, footer star, the star in the "O") pause while they are off screen.
- The Form Study star only redraws when its size changes, and uses a lighter resolution on phones.
- Phones don't re-measure the page when the address bar slides in and out, and the grain overlay stays still there.

## Phones
- The Form Study panel is short and wide so the star still breaks out of it.
- The partner cube is sized to the screen width and pops up over the "Meet the crew" banner.
- The menu swings the page further (80% of the screen, 9°) so the links have room, and the page can't be scrolled while the menu is open.
