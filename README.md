# Madhuri Srinivasan — personal site

A three-page static site: Home, Research, Writing &amp; Publications.
No build step, no dependencies. Plain HTML and one CSS file.

## Files

| File | What it is |
|---|---|
| `index.html` | Home — bio, photo, Vonnegut quote |
| `research.html` | Research |
| `writing.html` | Writing &amp; Publications |
| `style.css` | All styling for all three pages |
| `robots.txt` | Asks search engines not to index the site |

## Adding your photo

Upload your picture to this repository named exactly **`photo.jpg`**.
It appears on the home page automatically — nothing else to edit.
A portrait-shaped image (taller than wide) fits best.

## PDFs

Manuscript PDFs live in the `pdfs` folder and are linked from
`writing.html`. To add another paper's PDF:

1. Upload the file into the `pdfs` folder.
2. In `writing.html`, add this next to that paper's status:
   ```html
   <a class="pdf-link" href="pdfs/YOUR-FILENAME.pdf">pdf</a>
   ```

Note that anything in a public repository can be downloaded by anyone
who has the link, including unpublished manuscripts.

## Keeping the site unlisted

Two things keep it out of search results: `robots.txt`, and a
`noindex` tag in the `<head>` of every page. Anyone with the link can
still open it — this hides the site from Google, it does not password
protect it. Don't post the link anywhere public.

## Editing text

All text sits directly in the HTML files. Open a file on GitHub, click
the pencil icon, edit, and commit. Comments in the HTML mark the spots
most likely to need changing.
