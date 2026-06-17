# Deployment Receipt

> **Project:** simple-minds | **Deployed:** 2026-06-16

| Field | Value |
|-------|-------|
| Platform | Netlify |
| URL (production) | https://simple-minds-115.netlify.app |
| URL (preview) | https://6a31b059851bb82ad724478c--simple-minds-115.netlify.app |
| Project ID | 7bb237b1-8426-4771-9e0b-649df9f235e9 |
| Deploy ID | 6a31b07190f37a6b8eba02b0 |
| Project type | Static (single index.html) |
| Source path | /Users/davidolsson/WORKSONA/simple-minds |
| Custom domain | — |

## Configuration Used

```toml
[build]
  publish = "."

[[headers]]
  for = "/*"
  [headers.values]
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
```

## Notes

`simple-minds.netlify.app` was already claimed by another Netlify user. Site created as `simple-minds-115.netlify.app`. To rename, use the Netlify dashboard or `npx netlify-cli sites:update --name "new-name"`.
