# Student publication website (Georgian)

A static website (HTML + CSS + JavaScript, no build step) ready for **GitHub Pages**.

Pages: `index.html` (home) · `submissions.html` (gallery with search + filter) · `submission.html?id=...` (detail page rendered from data).

All links are **relative**, so the site works under `https://USERNAME.github.io/REPO-NAME/` with no base-path configuration. Do not change links to start with `/`.

## Structure
```
index.html            home page
submissions.html      student works gallery
submission.html       detail page for one work
404.html              redirects unknown URLs to home
.nojekyll             tells GitHub Pages to serve files as-is
css/style.css         all styling (colors are variables at the top)
data/site.json        ALL site text (empty - you fill it)
js/app.js             rendering logic (no need to edit)
data/submissions.json  list of student works
.pages.yml            configuration of the no-code editor (Pages CMS)
assets/uploads/       images/files uploaded through the no-code editor
assets/covers/        cover images
assets/files/         PDFs, presentations, posters to download
```

## 1. Upload to GitHub
**Without installing anything**
1. Sign in at github.com → **New repository** → name it (e.g. `my-site`), keep it **Public** → *Create repository*.
2. Unzip this project on your computer.
3. In the new repo click **uploading an existing file**, drag in *everything inside the unzipped folder* (including the `css`, `js`, `data`, `assets` folders and the hidden `.nojekyll` file), then **Commit changes**.
   `index.html` must be at the repository root, not inside an extra folder.

**With Git**
```bash
cd project-folder
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO-NAME.git
git push -u origin main
```

## 2. Publish with GitHub Pages
Repository → **Settings → Pages** → *Build and deployment* → Source: **Deploy from a branch** → Branch: **main** / folder **/ (root)** → **Save**.
After 1–2 minutes the site is live at `https://USERNAME.github.io/REPO-NAME/`.

## 3. Add your text
Edit `data/site.json` (on GitHub: open the file → pencil icon) or use the no-code editor (section 6).
While a field is empty the page shows a soft grey bar. When finished set `"showPlaceholders": false`.
Logo: put the file in `assets/` and set `"logo": "assets/your-logo.svg"`.

## 4. Add student works
Easiest: use the no-code editor (section 6). By hand: add an object to the list in `data/submissions.json`:
```json
{ "id": "work-1", "type": "essay", "title": "", "student": "", "class": "", "date": "2026-12-01",
  "cover": "assets/uploads/work-1.jpg", "summary": "", "tags": [], "content": "Markdown text",
  "embed": "", "files": [ { "label": "", "url": "assets/uploads/work-1.pdf" } ] }
```
`type` is one of research | essay | presentation | poster | info. `content` is Markdown.

## 5. Update the site later
**In the browser:** open the file on GitHub → pencil icon → edit → **Commit changes**. To add images/PDFs: *Add file → Upload files* inside `assets/...`.
**With Git:**
```bash
git add .
git commit -m "Add new student work"
git push
```
GitHub Pages republishes automatically in about a minute (press Ctrl+F5 to bypass the browser cache).

## Test locally
The site loads its data with `fetch`, so double-clicking `index.html` will not show data. Run `python3 -m http.server 8000` and visit `http://localhost:8000`.

## Troubleshooting
- Blank styling → `css/` folder was not uploaded, or files are inside an extra folder.
- 404 after enabling Pages → wait a couple of minutes; check Settings → Pages shows the branch `main` and `/ (root)`.
- Image not showing → file names are case-sensitive on GitHub (`Photo.JPG` ≠ `photo.jpg`).
- Do not store sensitive personal data of students (full contact details etc.) in a public repository.

## 6. No-code editor for the teacher (Pages CMS)
The file `.pages.yml` already configures forms for works and site texts.
1. Owner: open https://pagescms.org → *Sign in with GitHub* → install the GitHub App on this repository → open the project.
2. Owner: project → **Collaborators** → **Invite collaborator** → teacher's e-mail.
3. Teacher: opens the e-mail link, signs in with the invited address, then adds works through forms (text, images, PDFs). Each save is committed to GitHub and the site updates in about a minute.
