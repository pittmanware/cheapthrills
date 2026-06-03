# Cheap Thrills static replica

This package is a static, hostable rebuild of the archived GeoCities site:

- Original archived root: `http://www.geocities.com/Athens/9065/`
- Main page capture used: October 8, 1999
- Some interior pages were only available through nearby 1999/2000 captures.

## What is included

- `index.html` and `index.htm`
- Original-style `.htm` pages matching the old navigation
- `styles.css`
- Static placeholders for old CGI/Java/guestbook features

## Notes

1. The original images are loaded directly from Internet Archive Wayback image URLs.
2. The original Java chat, guestbook, counters, and form handlers no longer work, so these are represented as static/mailto versions.
3. `aboutme.htm` existed in the archive but returned a Unicode decoding error when accessed; this package includes a placeholder page so navigation remains complete.
4. Visitor-submission pages were rebuilt as excerpts, not full database exports.

## Hosting

You can upload the folder contents to:

- Netlify
- Vercel
- GitHub Pages
- Nearly any basic shared web host

For GitHub Pages, upload the contents of this folder to a repository and enable Pages from the root branch.

## Make images self-contained

To avoid depending on Wayback image URLs:

1. Open each Wayback image URL from the HTML in your browser.
2. Save it into a new local `/assets` folder.
3. Replace the `src="https://web.archive.org/...` values with `src="assets/filename.gif"` or `src="assets/filename.jpg"`.

