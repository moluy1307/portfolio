# Nguyen Quang Huy — Backend Engineer Portfolio

A lightweight, responsive, zero-build personal portfolio designed for GitHub Pages.

## Preview locally

Open `index.html` in a browser, or run `python -m http.server 8000` in this directory and visit http://localhost:8000.

## Deploy with GitHub Pages (free)

1. On GitHub, create a **public** repository, such as `portfolio`.
2. Upload the contents of this folder to the root of the repository, or use Git:

   ```bash
   git init
   git add .
   git commit -m "Launch portfolio"
   git branch -M main
   git remote add origin https://github.com/moluy1307/portfolio.git
   git push -u origin main
   ```
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, `main`, `/ (root)`, then Save.
5. Site URL will be `https://moluy1307.github.io/portfolio/` if the repository is named `portfolio`.

To use the root URL `https://moluy1307.github.io/`, name the repository `moluy1307.github.io` instead and update the `git remote add origin` command accordingly.

## Before publishing

- Confirm all commercial project descriptions are approved for public disclosure.
- Replace the placeholder LinkedIn link (currently points to LinkedIn homepage) with your own URL or remove the button.
- Add your public email and downloadable CV only if desired.
- Review experience wording and add verifiable details for roles prior to April 2026.
- Add screenshots or diagrams only where they do not expose company information.
- No proprietary repository URLs are included. GitHub repos currently identified for certain projects are private.

## Tech

Static HTML, CSS, and vanilla JavaScript. No dependencies, credentials, backend services, or build step.
