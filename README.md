# Landing Page Collection

A set of simple HTML landing page templates.

Pages included

- App Landing Page
- Business Landing Page
- Conference Landing Page
- Personal Landing Page
- Product Launch
- SaaS Landing Page

Brand: `jhanmmer` (placeholder brand added to headers).

Quick preview

1. Open any page directly: open `index.html` in a browser.
2. Or serve locally (recommended) from the repo root:

```powershell
# from the repo folder
python -m http.server 8000
# then open http://localhost:8000/<Page Folder>/index.html
```

Git / publish

- Stage and commit the README:

```powershell
git add README.md
git commit -m "docs: add README"
```

- Push to remote (if your default branch is `main`):

```powershell
git push -u origin main
```

If your repo uses `master` instead, either push `main` to `master` or rename:

```powershell
# push main to remote master
git push -u origin main:master
# or rename local branch to master and push
git branch -M master
git push -u origin master
```

Notes

- Replace the placeholder brand text and icon with your real logo before publishing.
- Files changed: headers on several `index.html` files now use `jhanmmer` as the brand.

If you want, I can commit and push the README for you — say "commit and push README".
