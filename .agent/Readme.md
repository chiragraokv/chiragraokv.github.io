# Chirag Rao KV — Website Customization Guide

This website uses plain HTML, CSS, and JavaScript, so you can customize it without installing packages or learning a framework.

## 1. Preview your changes

From the repository folder, run:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>. Save a file and refresh the page. If an old version remains visible, use `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (macOS).

Alternatively, install the **Live Server** VS Code extension, right-click `index.html`, and choose **Open with Live Server** for automatic refreshing.

## 2. Know which file to edit

```text
chiragraokv.github.io/
├── index.html              # Home, projects, social links, and contact
├── research.html           # Research topics and discussions
├── blog.html               # Blog index
├── resume.html             # Printable HTML résumé
├── assets/
│   ├── css/style.css       # Colors, fonts, spacing, layout, and images
│   ├── js/main.js          # Mobile menu, year, and résumé printing
│   └── images/             # Hero artwork and your own images
└── .agent/Readme.md        # This guide
```

HTML controls the content, `assets/css/style.css` controls its appearance, and `assets/js/main.js` controls the small interactive features.

## 3. Change your information

Open `index.html` and use search (`Ctrl+F` or `Cmd+F`) to find and replace:

- `Chirag Rao KV` — your name
- `Learning how intelligence works.` — main heading and tagline
- `I’m Chirag...` — introduction
- `AI/ML Student & Researcher` — professional description
- `India` — location
- `chiragrao.kv@gmail.com` — email address
- `github.com/chiragraokv` — GitHub URL
- `linkedin.com/in/chiragraokv` — LinkedIn URL

Links use this pattern:

```html
<a href="https://example.com">Visible link text</a>
<a href="mailto:you@example.com">Email me</a>
```

Update both `index.html` and `resume.html` when changing your name or contact details.

## 4. Add a profile photo

### Prepare the image

1. Open the existing `assets/images` folder.
2. Add your photo, for example `assets/images/profile.webp`.
3. Prefer WebP or JPEG and keep it below roughly 500 KB.
4. A square image around 800 × 800 pixels works well.
5. Use lowercase filenames without spaces, such as `profile.webp`.

In `index.html`, find:

```html
<div class="monogram" aria-hidden="true">CR</div>
```

Replace it with:

```html
<img
  class="profile-photo"
  src="assets/images/profile.webp"
  alt="Portrait of Chirag Rao KV"
  width="800"
  height="800"
>
```

Add this near the `.monogram` rule in `assets/css/style.css`:

```css
.profile-photo {
  display: block;
  width: min(180px, 100%);
  aspect-ratio: 1;
  object-fit: cover;
  object-position: center;
  border: 1px solid var(--line);
  filter: grayscale(20%);
}
```

For a circle, add `border-radius: 50%;`. To avoid cropping, change `object-fit: cover` to `object-fit: contain`.

Meaningful images need useful `alt` text. Decorative images should use `alt=""`.

## 5. Add project images

Save images in `assets/images`, for example:

```text
assets/images/project-llm.webp
assets/images/project-vision.webp
```

Inside a `.project-row` in `index.html`, add:

```html
<img
  class="project-image"
  src="assets/images/project-llm.webp"
  alt="Screenshot of the project interface"
  width="1200"
  height="750"
  loading="lazy"
>
```

Add this to `assets/css/style.css`:

```css
.project-image {
  width: min(240px, 100%);
  aspect-ratio: 16 / 10;
  object-fit: cover;
  border: 1px solid var(--line);
}
```

The project rows currently use a compact layout. For a larger image, put the `<img>` inside the project's main `<div>` and use `width: 100%` with a bottom margin.

### Fix a missing image

GitHub Pages paths are case-sensitive. If the file is `Profile.webp`, then `profile.webp` will not work. Also confirm that:

- the image is inside `assets/images`;
- its filename and extension match exactly;
- the path uses `/`, not `\`;
- you committed and pushed the image;
- you did not use a computer-only path such as `C:\Users\...`.

## 6. Replace the starter projects

Find `class="project-list"` in `index.html`. Each project follows this structure:

```html
<article class="project-row">
  <span class="project-number">01</span>
  <div>
    <p class="project-type">Machine learning · 2026</p>
    <h3>Project title</h3>
    <p>A short explanation of the problem, approach, and result.</p>
  </div>
  <a
    class="project-arrow"
    href="https://github.com/your-name/project"
    target="_blank"
    rel="noreferrer"
    aria-label="View Project title on GitHub"
  >↗</a>
</article>
```

Copy the whole `<article>...</article>` block to add a project. Change its number, type, title, description, URL, and accessible label. Remove the visible `editor-note` paragraph after replacing the starter content.

## 7. Customize research

Open `research.html` and replace the cards inside `class="topic-grid"`:

```html
<article>
  <span>01</span>
  <h2>Your research area</h2>
  <p>A concise explanation of the questions you are exploring.</p>
</article>
```

Copy a card to add another topic. Remove the editor note once the content is yours.

For paper PDFs, create `assets/docs`, put the PDF there, and link it relatively:

```html
<a href="assets/docs/my-paper.pdf">Read paper</a>
```

## 8. Add blog posts

Keep each post as an HTML file:

```text
posts/
├── understanding-transformers.html
└── first-research-project.html
```

Create `posts`, copy `blog.html` as a starting point, and change its title and content. A post is one folder deeper, so asset and home-page paths need `../`:

```html
<link rel="stylesheet" href="../assets/css/style.css">
<script src="../assets/js/main.js" defer></script>
<a href="../index.html">Home</a>
```

Replace the empty state in `blog.html` with a link:

```html
<article class="project-row">
  <span class="project-number">01</span>
  <div>
    <p class="project-type">
      <time datetime="2026-10-25">25 October 2026</time>
    </p>
    <h2>
      <a href="posts/understanding-transformers.html">Understanding transformers</a>
    </h2>
    <p>A one-sentence summary of the article.</p>
  </div>
  <a class="project-arrow"
     href="posts/understanding-transformers.html"
     aria-label="Read Understanding transformers">↗</a>
</article>
```

## 9. Customize the résumé

Open `resume.html` and replace each paragraph with `class="placeholder"`. You can use:

```html
<section>
  <h2>Experience</h2>
  <div>
    <h3>Role — Organization</h3>
    <p>2025–Present</p>
    <p>Describe what you did and the measurable result.</p>
  </div>
</section>
```

Use **Print / save PDF** on the résumé page to generate a PDF. If you already have one:

1. Create `assets/docs`.
2. Add it as `assets/docs/resume.pdf`.
3. In `index.html`, replace the Google Drive placeholder URL with the PDF path, or keep Google Drive as described below.
4. Optionally keep `target="_blank"`.

### Link a résumé from Google Drive

1. Upload the résumé PDF to Google Drive.
2. Open **Share** and change access to **Anyone with the link** (Viewer).
3. Copy the link. It normally looks like `https://drive.google.com/file/d/FILE_ID/view?usp=sharing`.
4. In `index.html`, find `REPLACE_WITH_YOUR_FILE_ID` and replace it with the ID from your link.
5. Test the link in a private/incognito browser window to confirm visitors can open it without signing in.

## 10. Change colors and fonts

The `:root` block at the beginning of `assets/css/style.css` contains:

```css
:root {
  --bg: #090706;       /* Obsidian background */
  --surface: #120d0b;  /* Raised surfaces */
  --text: #efe4ce;     /* Bone-white text */
  --muted: #9d8d78;    /* Secondary text */
  --line: #3a241d;     /* Borders */
  --accent: #d82f22;   /* Ember red */
  --gold: #b9873d;     /* Antique-gold details */
}
```

Change `--accent` to recolor buttons, links, and highlighted words. Check text contrast after changing colors.

The stylesheet's first line imports fonts from Google Fonts. To use another one, select it at <https://fonts.google.com>, replace the `@import`, and update `--sans`, `--serif`, or `--mono`.

## 11. Change navigation

Navigation is repeated in `index.html`, `research.html`, and `blog.html`. Make the same navigation change in all three files. Add `aria-current="page"` to the link for the page being displayed.

## 12. Check before publishing

Review desktop and mobile widths using browser developer tools. Check:

- your name, email, and social URLs;
- no remaining placeholder or editor-note text;
- every navigation and project link;
- image descriptions and loading speed;
- no horizontal scrolling on mobile;
- spelling and dates.

Inspect changes with:

```bash
git status
git diff
```

## 13. Publish with GitHub Pages

```bash
git add .
git commit -m "Customize personal website"
git push
```

In GitHub, open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, then choose the publishing branch (usually `main`) and `/ (root)`.

The deployed website is <https://chiragraokv.github.io>. Updates may take a few minutes.

## Common mistakes

- Editing this guide does not change the website.
- Missing closing tags such as `</div>` can break the layout.
- Spaces and uppercase letters make filenames easier to mistype.
- External links need the complete `https://` address.
- Local links should be relative, such as `assets/images/profile.webp`.
- Large images slow the site; resize and compress them first.
- Changes are not public until committed and pushed to the branch configured in GitHub Pages.
