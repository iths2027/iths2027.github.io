# ITHS 2027 website

Static site for the ITHS workshop (Information Theory for Hardware and System Security) at IEEE ISIT 2027.
No build step: `index.html` + `style.css` + `assets/`.

## Local preview

```bash
python3 -m http.server 8000
```

then open http://localhost:8000.

## Deploy on GitHub Pages

A `<name>.github.io` address requires a GitHub **user or organization** called `<name>`,
with a repository named exactly `<name>.github.io`.

1. Create a free GitHub organization, e.g. `iths-workshop` (`iths` alone is probably taken).
2. In it, create a public repository named `iths-workshop.github.io`.
3. Push this folder:

   ```bash
   git init -b main
   git add .
   git commit -m "Initial workshop website"
   git remote add origin git@github.com:iths-workshop/iths-workshop.github.io.git
   git push -u origin main
   ```

4. Repository → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
5. Site goes live at `https://iths-workshop.github.io` within a minute or two.

The empty `.nojekyll` file tells GitHub Pages to serve files as-is.

Alternative: keep the repo under a personal account (e.g. `github.com/<you>/iths2027`) and enable Pages;
the URL will be `https://<you>.github.io/iths2027/`.

## Privacy (GDPR)

- The page makes **no third-party requests**: no CDN, no Google Fonts, no analytics, no scripts, no cookies.
- Fonts (IBM Plex Sans 400/500, IBM Plex Mono 400, Latin subset) are self-hosted in `assets/fonts/`
  under the SIL Open Font License (`assets/fonts/OFL.txt`).
- A `Content-Security-Policy` meta tag (`default-src 'none'`, only same-origin styles, fonts and images)
  makes the browser block any external load, should one be added by mistake.
- GitHub Pages itself logs visitor IP addresses as the hosting provider
  (see GitHub's privacy statement); mention it in a privacy note if your institution requires one.

## Things to fill in

- Important dates (`#dates` section): currently "TBA".
- Submission link (`#cfp`, search for `TBA`).
- Program committee (`#pc`, uncomment the list).
- Link to the official ISIT 2027 site in the footer.
- Verify the regular-paper page limit against the official ISIT 2027 author instructions.
