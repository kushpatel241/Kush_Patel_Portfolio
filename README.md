# Kush Patel | Portfolio website

A one-page static site: plain HTML and CSS, no build step, no JavaScript.
Open `index.html` in a browser to preview it, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Update the content

Everything is in `index.html`.

- **Add an experience or project:** copy one `<article class="entry"> ... </article>` block, paste it where you want it (newest first) and edit the text.
- **Add a link under an entry:** add `<p class="entry-links"><a href="URL" target="_blank" rel="noopener">View report</a></p>` after the bullet list.
  Two commented-out examples are already in place for the JFrog report and the BDO presentation. Fill in the URLs and uncomment them.
- **Case competitions** are listed oldest first. Reverse the `<article>` blocks in the "Case competitions" section to flip the order.
- **Placeholders** (dashed highlight on the page) mark text you still need to fill in: the Snap Inc. date and recommendation. Replace the text and delete `class="ph"`.
- **Change the email:** search for `pate7276@mylaurier.ca` (header links and footer).

## Add a "View presentation" link to a case competition

1. Export the deck as a PDF (PowerPoint or Google Slides: File, then Save/Download as PDF).
2. Save it in `assets/presentations/` with a simple name, for example `snap-inc.pdf`.
3. In `index.html`, find that case competition and add this line after its skill tags:

```html
<p class="entry-links"><a href="assets/presentations/snap-inc.pdf" target="_blank" rel="noopener">View presentation &#8599;</a></p>
```

Ready-to-uncomment versions are already in the file for Snap Inc. and BDO. The same line works for any entry (a report, a live tool or a website). Use the full web address in `href` instead if the file lives elsewhere, such as a Google Drive link set to "Anyone with the link".

## Change colours and fonts

Colours, fonts and widths are variables at the top of `assets/css/styles.css` (`:root`).
The font (Newsreader) is self-hosted in `assets/fonts/`, so the site makes no third-party requests.

## Publish for free (GitHub Pages)

1. Create a repository and upload this folder's contents.
2. In the repository, open Settings, then Pages, and choose the `main` branch and the root folder.
3. The site goes live at `https://<username>.github.io/<repository>/`. A custom domain can be added on the same page.
4. Once it is live, add the address to your resume and uncomment the `canonical` line in `index.html`.
