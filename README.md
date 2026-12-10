# My website

This folder is my personal website. It's built with [Quarto](https://quarto.org)
and published for free on GitHub Pages. Every time I save a change here,
the site updates itself in about two minutes.

## What's where

| Page | File to edit |
|---|---|
| Home | `index.qmd` |
| About / CV | `about.qmd` |
| Projects list | `projects/` (one folder per project) |
| Notes list | `notes/` (one folder per note) |
| Site title, menu | `_quarto.yml` |

## Add a new note (all in your web browser, nothing to install)

1. On your repository page on GitHub, open the `notes` folder.
2. Click **Add file → Create new file**.
3. In the name box, type `my-new-note/index.qmd`. Typing the `/` makes a new folder.
   Use a short name with dashes, no spaces.
4. Paste this at the top, and change the parts in quotes:

   ```
   ---
   title: "My Problem Title"
   description: "One sentence about it."
   date: 2026-12-10
   categories: [probability]
   ---

   Write here. Use $x^2$ for math inside a sentence, and

   $$
   \int_0^1 x^2\,dx = \frac{1}{3}
   $$

   for math on its own line.
   ```

5. Click **Commit changes**, then **Commit changes** again.
6. Wait about two minutes and refresh your website. The note shows up on the Notes page by itself.

A new **project** works the same way, inside the `projects` folder.

## Add a picture or a PDF

1. Open the folder of the post (for example `notes/my-new-note`).
2. Click **Add file → Upload files**, drag in the image, and commit.
3. In the post, write `![A caption](my-image.png)`.

For a CV, upload `cv.pdf` next to `about.qmd`, then add the line
`[Download my CV (PDF)](cv.pdf)` to `about.qmd`.

## Writing tips

- `**bold**`, `*italic*`, `# Heading`, `- bullet point`
- Code goes between lines of three backticks: ```` ```python ```` … ```` ``` ````
- Any LaTeX math you'd write in a paper works between `$ ... $` or `$$ ... $$`.
- The sample project and note are there to copy from. Delete their folders when you don't need them.

## If something breaks

Open the **Actions** tab on GitHub. A red ✗ means the last change had a mistake
(usually a missing `---` or quote at the top of a file). Click it to see which file,
fix it, and commit again. The old version of the site stays up until it's fixed.

## Optional: preview on your own computer

Install [Quarto](https://quarto.org/docs/get-started/) and open this folder in
VS Code or RStudio. Run `quarto preview` to see the site update as you type.
