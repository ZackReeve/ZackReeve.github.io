# Personal Portfolio

A plain HTML/CSS portfolio with a clean, editorial look. No build step needed.

```
index.html      About, Resume, Projects, Contact (one page, sticky nav)
art.html        Art gallery page
css/style.css   All styling (colors and fonts are variables at the top)
js/nav.js       Highlights the nav button for the section you're viewing
images/         Put headshot.jpg here, plus project images and images/art/
files/          Put resume.pdf here
```

## Filling it in

Search the HTML files for `REPLACE`, `Your Name`, `yourusername` and `you@example.com`.

- **Photo:** save a square photo as `images/headshot.jpg`.
- **Resume PDF:** save it as `files/resume.pdf`.
- **Project images:** in `index.html`, replace `<div class="thumb">image</div>` with
  `<img class="thumb" src="images/my-project.jpg" alt="Short description">`.
- **Art:** in `art.html`, replace `<div class="art" ...>artwork</div>` with
  `<img class="art" src="images/art/my-piece.jpg" alt="Short description">`.
- **Add a project or artwork:** copy an existing `<article class="story">` or
  `<figure class="piece">` block and edit it.

## Previewing locally

Open `index.html` in a browser, or run a small local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Publishing on GitHub Pages (free)

1. Create a new public repository on GitHub named **`yourusername.github.io`**
   (use your actual GitHub username). The site will then be at
   `https://yourusername.github.io`.
2. Upload these files to it, either by dragging them into the GitHub web page
   ("Add file → Upload files") or with git:

   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**, set **Source** to
   "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. Wait a minute or two, then visit `https://yourusername.github.io`.
   The Art page is at `https://yourusername.github.io/art.html`.

Every later `git push` (or upload) updates the live site automatically.
