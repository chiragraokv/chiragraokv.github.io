# Chirag Rao KV — personal website

A static HTML/CSS website for GitHub Pages. No build step or JavaScript is required.

## Preview

Run `python3 -m http.server 8000` in this directory, then open http://localhost:8000.

## Customize

- `index.html`: introduction, tagline, projects, social links, and the single résumé link.
- `blog.html`: blog index and links to posts.
- `projects.html`: project index.
- `assets/css/style.css`: shared layout, responsive rules, colors, and typography.
- `assets/`: supplied artwork. Keep image paths relative and provide empty alt text for decoration.

Navigation is repeated on all pages. Update each copy when adding a page; set `aria-current="page"` only on the current page link. Colors are defined in CSS variables. Space Mono loads from Google Fonts with a monospace fallback when offline.

Replace the project empty state with real project titles, descriptions, and repository links. Avoid publishing sample achievements as real work.

## Add a post or research note

Create a `posts/` directory and copy `blog.html` into it with a descriptive filename, for example `posts/first-note.html`. Replace its title, description, heading, and empty state with your article. Change asset paths to `../assets/…` and navigation links to `../index.html`, `../blog.html`, and `../projects.html`. Remove the navigation's current-page attribute on article pages. Link the post from `blog.html` with a title, date, and summary. Add projects to `projects.html` and link each to a detail page.

## Update the résumé

The résumé URL exists only in `index.html`. To keep that URL unchanged, upload a new version of the same PDF in Google Drive using Manage versions. Deleting it and uploading a new file produces a different URL; in that case update the one link in `index.html`. Ensure sharing permits Anyone with the link to view, and test in a signed-out browser.

## Publish

Commit these files and push them to your chosen GitHub publishing branch. In the repository's Settings → Pages, select deployment from that branch and the root folder. The site is intended for https://chiragraokv.github.io/. All local links are relative. Publishing and Drive access are managed separately from this code.

Before publishing, check all pages on mobile and desktop, keyboard focus, images, social URLs, and résumé access.
