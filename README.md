# Nylén Lab website

Plain HTML + CSS. No frameworks, no build step.

```
my-site/
├── index.html   ← all content (research, group, publications, contact)
├── style.css    ← all styling
├── .nojekyll    ← only matters if you deploy from a branch instead of Actions
├── .github/workflows/deploy.yml  ← deploys the site on every push to main
└── images/      ← put photos here (optional)
```

## Deploy to GitHub Pages

1. Create a repository on GitHub (e.g. `nylen-lab`) with `main` as the default branch.
2. Push the *contents* of `my-site/` to the root of the repository, including the hidden `.github` folder.
3. In the repository go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. Every push to `main` now deploys automatically (see the **Actions** tab). The site is live at
   `https://<your-username>.github.io/<repo-name>/`.

## Editing

- **Add a group member:** copy one `<li class="person">…</li>` in the Group section and change the name, title and initials.
- **Add a photo:** save it in `images/` and replace the initials inside the `avatar` div with
  `<img src="images/name.jpg" alt="Name">`.
- **Add a publication:** copy one `<li class="pub">…</li>` block. Keep the newest year at the top; add a new
  `<div class="year-group">` for a new year. Badge classes: `first`, `last`, `shared`, `corr`.
