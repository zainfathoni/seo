# Hosting: SEO teaching workspace

## Method
GitHub Pages, deploy-from-branch (`main`, root). The public repository
`zainfathoni/seo` is the source of truth; pushing to `main` republishes.

## Base URLs
- Production: https://zainfathoni.github.io/seo/
- Preview/local: `file:///Users/zain/Code/GitHub/zainfathoni/seo/` (lessons are
  fully static and work over `file://`)

## Path mapping
- `index.html` → https://zainfathoni.github.io/seo/
- `lessons/0001-why-google-calls-your-spa-a-duplicate.html` → https://zainfathoni.github.io/seo/lessons/0001-why-google-calls-your-spa-a-duplicate.html
- `assets/*` → https://zainfathoni.github.io/seo/assets/*

## Publish or serve command
```bash
git push origin main   # Pages rebuilds automatically from the main branch
```

## Verification
```bash
curl -sI https://zainfathoni.github.io/seo/lessons/0001-why-google-calls-your-spa-a-duplicate.html | head -1
```

## Notes
- Repository is public (required for Pages on this plan tier).
- Deploys lag pushes by ~1–2 minutes while the Pages build runs.
