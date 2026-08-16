# Jinsan's CS Study Notes

Lessons and notes on computer science, published with GitHub Pages.

**Live site:** https://albatros3s.github.io/cs-study-notes/

## How the site is organized

```
index.html              ← home page (list of all lessons)
algorithms/
  heaps.html            ← one lesson = one self-contained .html file
```

One folder per subject, one `.html` file per lesson.

## How to add a new lesson

1. Put the lesson file in a subject folder, e.g. `algorithms/quicksort.html`.
2. Open `index.html` and follow the `HOW TO ADD A LESSON` comment — copy an
   existing card, change the link and text.
3. Commit and push. The site updates in about a minute.

## Publishing updates

```
git add -A
git commit -m "Add quicksort lesson"
git push
```

## Repo rules

- This repository is public. Original content only — no copyrighted material
  (`.gitignore` blocks PDFs as a safety net).
- Lesson pages are self-contained single `.html` files whenever possible, so
  they have no dependencies that can break.
