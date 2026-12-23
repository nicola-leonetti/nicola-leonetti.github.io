# Agent Guide for `nicola-leonetti.github.io`

Nicola Leonetti's academic homepage, served by GitHub Pages from `main` at
https://nicola-leonetti.github.io/. It is based on
[Jon Barron's website](https://github.com/jonbarron/jonbarron.github.io).

## Core principles

1.  **Stick to the official template.** Keep Jon Barron's HTML structure, class
    names, `stylesheet.css` and the thumbnail hover script. Change content, not
    design. When unsure how something should look, do what jonbarron.info does.
2.  **Keep the page as fast as possible.** Plain HTML and CSS, no frameworks,
    build steps or third-party scripts. Self-host assets, compress every image
    and video, and give images explicit `width` and `height`.
3.  **Use Nicola's wording.** Use the exact text Nicola gives for the bio,
    titles and descriptions. Do not invent facts, results, links or co-author
    pages.

## Files

*   `index.html`: the whole page (bio, links, "Research and projects", footer).
*   `stylesheet.css`: the template's stylesheet, loading Lato from `fonts/`.
*   `images/`: photo, favicon (`favicon.svg` plus PNG fallbacks), and project
    thumbnails and hover videos. `placeholder.svg` is a grey square for a
    project that has no thumbnail yet.
*   `data/`: the CV (`NicolaLeonetti-CV.pdf`).
*   `.nojekyll`: GitHub Pages serves the files as they are.

## Editing

*   **Bio:** bold only a few key phrases. Link institutions and organizations
    with plain links, as in Jon Barron's bio. The links under the bio are
    separated by `&nbsp;/&nbsp;`.
*   **Projects and papers:** copy an existing `<article class="paper">` block.
    Keep entries in reverse chronological order (newest first). Put Nicola's
    name in `<strong>`. Link co-authors only to homepages you know are right;
    otherwise use `<span class="author">Name</span>`.
*   **Thumbnails:** a 320x320 JPEG shown at 160x160, optionally with a 320x320
    MP4 in the `.two` layer that plays on hover, as on jonbarron.info: H.264,
    yuv420p, 30 fps, a few seconds long, about 50-150 KB, no audio, encoded with
    `-movflags +faststart`. Use real results only. Keep overlays minimal: Lato
    Bold, the site's link blue (`#1772d0`), and only text that is needed to read
    the image. Check that a video has no black or broken frames (e.g. ffmpeg's
    `blackdetect`) before adding it.
*   **CV:** replace `data/NicolaLeonetti-CV.pdf`, keeping the file name.
*   **Photo:** keep it square and small (about 560px, well under 100 KB).

## Before every push

1.  **Update the footer's "Last updated: <Month Year>."** to the current month.
2.  Open the page locally (e.g. `python3 -m http.server`) and check it at
    desktop and phone widths.
3.  Check that new links work and new files are referenced with the right path.
4.  Commit and push to `main`. GitHub Pages republishes the site in about a
    minute; check the live page once the deploy has finished.
