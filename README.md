# Gabriel Lazzaro — Professional website

Static one-page CV website. No frameworks, no build step — plain HTML, CSS and JavaScript.

## Structure

- `index.html` — all page content (edit text here)
- `css/style.css` — styles and responsive layout
- `js/main.js` — mobile menu + image lightbox
- `assets/Gabriel-Lazzaro-CV.pdf` — downloadable short CV (replace this file to update the CV)
- `assets/img/` — profile photo and project images

## How to update

- **Text**: edit `index.html` directly (sections: hero, about, experience, skills, education, contact).
- **CV**: replace `assets/Gabriel-Lazzaro-CV.pdf` with a new PDF using the same file name.
- **Images**: add to `assets/img/` and reference them in `index.html`.

## Publishing (GitHub Pages)

Hosted for free at GitHub Pages. To publish updates:

```bash
git add .
git commit -m "Update content"
git push
```

The site updates automatically a minute or two after pushing.
