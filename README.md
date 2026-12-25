# personal-website

Kaitlyn Ooi's personal site. One interactive page in plain HTML, CSS and JavaScript, with no build step. Deploys to GitHub Pages from `main`.

## Structure

```
index.html          the whole site: hero, skills, engineering, film, writing, about
assets/home/        fonts, pictures, video and sound used by index.html
blog/posts/         full essays, linked from the Writing section
css/style.css       styles for the essay pages
engineering/, film/, blog/index.html    send old links to the matching section
```

## Editing

- **Engineering projects:** add an entry to the `emb` or `swe` list in the script at the bottom of `index.html`, a one-line summary in `short`, and a small drawing in `ic`, both under the same title.
- **Project demos:** add the project to `media` in the same script to give it a wide card with a video. An `.mp4` in `assets/home/` plays on the page; any other link opens in a new tab.
- **Films and screenplays:** add an entry to `films`, or to the list that fills `pages`.
- **Skills:** edit the `skills` object: tabs, then rows, then skills separated by `|`. Film skills are in the HTML of the `#skills` section.
- **Essays:** copy a page in `blog/posts/`, then link it in the `#writing` section.

## Running locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
