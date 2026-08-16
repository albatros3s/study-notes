# Jinsan's Study Notes

My personal study website — visual lessons and notes I can open from any device
(iPhone, iPad, laptop). Hosted for free with GitHub Pages.

## Why a website?

Opening a local `.html` file on iPhone/iPad shows it in a preview mode where
**JavaScript is blocked**, so interactive lessons don't work. Served from a real
web address, everything runs normally in Safari.

## How the site is organized

```
study-site/
  index.html            ← the home page (list of all lessons)
  algorithms/
    heaps.html          ← one lesson = one self-contained .html file
```

One folder per subject, one `.html` file per lesson.

## How to add a new lesson

1. Put the lesson file in a subject folder, e.g. `algorithms/quicksort.html`.
2. Open `index.html` and follow the `HOW TO ADD A LESSON` comment — copy an
   existing card, change the link and text.
3. Commit and push (or upload the files on github.com). The site updates itself
   in about a minute.

## Publishing updates

```
git add -A
git commit -m "Add quicksort lesson"
git push
```

## Rules for this repo

- **Never upload the textbook PDF** (or any copyrighted material) — this site is
  public. `.gitignore` blocks PDFs as a safety net.
- Lesson pages should be self-contained single files when possible, so they
  work offline once loaded and never break.
