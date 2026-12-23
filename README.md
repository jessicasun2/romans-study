# Romans Study website

A static, eight-week Bible study site for GitHub Pages. The reading plan, titles, discussion questions, and meeting details are draft content to customize.

## Publish using GitHub

1. Unzip the download. Open the `romans-study` folder.
2. On GitHub, create a new repository named `romans-study`. For a free GitHub account, use a public repository for GitHub Pages. Initialize it with a README if desired.
3. In the repository, choose **Add file → Upload files**. Upload the contents of the folder, including `index.html`, `styles.css`, and the `weeks` folder. If GitHub created a README, upload this one to replace it or keep the existing one. Make sure `index.html` appears at the top level of the repository.
4. Commit the changes to the default branch.
5. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` (or your default branch) and `/(root)`, then save.
6. Wait for the Pages deployment. The site URL is usually `https://YOUR-USERNAME.github.io/romans-study/`. GitHub says publishing can take up to 10 minutes.

The published site is public, including its study content. Avoid posting private contact details or sensitive group information.

## Edit from GitHub

Open a file in the repository, select the pencil icon, edit the text, and choose **Commit changes**. A commit to the publishing branch triggers a new deployment.

- `index.html` contains the homepage introduction, meeting details, schedule, and resources.
- `weeks/week-1.html` through `weeks/week-8.html` contain the individual readings, discussion questions, and notes.
- `styles.css` controls colors, type, spacing, and mobile layout. Change the color values near the top to restyle the site.

In HTML, text between `<p>` and `</p>` is a paragraph. Text between `<li>` and `</li>` is a list item. To add a link, use `<a href="https://example.com">Link text</a>`.

To change a reading, edit the corresponding passage in both the weekly page and its row in `index.html`. Change the weekly heading and questions in the weekly page. To add a week, copy an existing weekly page, rename it, update its navigation links, and add a schedule row on the homepage.

## Preview locally

Open `index.html` in your browser. To preview via a local server, run `python3 -m http.server 8000` from this folder and visit `http://localhost:8000/`.

## Files

```text
index.html
styles.css
weeks/
  week-1.html
  ...
  week-8.html
README.md
```
