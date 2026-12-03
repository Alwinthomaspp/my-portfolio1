# Alwin Thomas — Developer Portfolio

A responsive, static personal portfolio built with HTML, CSS, and vanilla JavaScript. No build step or third-party dependencies are required.

## Files
- `index.html` — page structure and resume-based copy
- `styles.css` — responsive styles, editorial dark/light themes, animation and reduced-motion support
- `script.js` — theme toggle, mobile navigation, scroll reveal, and mailto contact form
- `assets/alwin-thomas.webp` — optimized supplied portrait
- `assets/alwin-thomas-resume.pdf` — supplied resume, linked from the hero download button

## Run locally
1. Extract the project folder.
2. Open `index.html` in a browser, or from this directory run `python3 -m http.server 8000`.
3. Visit `http://localhost:8000`.

## Before publishing
- Add project GitHub/live URLs where the page currently says they were not provided.
- Add certification details only if they belong on the portfolio and are accurate.
- The contact form uses `mailto:` and opens the visitor's email app; it does not send data to a server.

## Free deployment
### GitHub Pages
1. Create a public GitHub repository and upload all files while preserving the `assets` folder.
2. In the repository, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Open the URL shown in Pages after deployment completes.

### Netlify
1. Sign in to Netlify and choose **Add new site → Deploy manually**.
2. Drag the extracted `alwin-portfolio` folder into the deploy area, or connect its GitHub repository.
3. No build command is needed; set the publish directory to the project root if prompted.

### Vercel
1. Import the GitHub repository in Vercel (or use its CLI).
2. Select **Other** as the framework preset, with no build command and `.` as the output directory.
3. Deploy; Vercel serves `index.html` as a static site.
