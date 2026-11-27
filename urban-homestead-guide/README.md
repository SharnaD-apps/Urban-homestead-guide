# Urban Homestead Guides

Two interactive, single-file checklist guides for urban homesteading. No build step, no dependencies, no tracking. Checklist progress is saved in your browser's local storage.

- **Apartment and rental edition** (`apartment/index.html`): windowsills, balconies, containers, community plots.
- **Homeowner edition** (`homeowner/index.html`): yard, orchard, home energy, animals, and long-term planning.

## Use it locally

Open `index.html` in any browser. That's it.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `urban-homestead-guide`).
2. From this folder, run:

   ```bash
   git init
   git add .
   git commit -m "Add urban homestead guides"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/urban-homestead-guide.git
   git push -u origin main
   ```

3. In the repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
4. The included workflow (`.github/workflows/pages.yml`) deploys the site on every push to `main`. Your site will be at `https://YOUR-USERNAME.github.io/urban-homestead-guide/`.

## Customize

Each guide keeps its content in a `TABS` array near the bottom of its `index.html`. Edit the sections and items there; the page builds the tabs, checklists, and progress bars from it. If you change the content a lot, also change `STORE_KEY` so old saved progress doesn't mismatch.

## Disclaimer

General guidance only. Codes, permits, climate, and incentives vary by location. Confirm with your city, utility, and licensed trades before building, wiring, plumbing, keeping animals, or canning. Use tested recipes for home canning.

## License

MIT. See `LICENSE`.
