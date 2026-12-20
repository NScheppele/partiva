# Partiva public site and model artifacts

This repository powers the public Partiva documentation site at
<https://nscheppele.github.io/partiva/> and hosts the project-controlled
`models-v1` GitHub release used by the Android app.

## Site

The site is intentionally static and dependency-free:

- `index.html` — product overview and factual v1 scope
- `privacy.html` — privacy policy
- `support.html` — support entry point and troubleshooting
- `licenses.html` — model attribution, licensing evidence, and rights copy
- `models-v1.json` — small machine-readable manifest for the model mirror
- `third-party/` — preserved upstream licenses, NOTICE, and licensing rationale

No custom domain, JavaScript tracker, cookie banner, build step, or external
web asset is used. GitHub Pages serves the site from the `main` branch root.

## Model release

The release is <https://github.com/NScheppele/partiva/releases/tag/models-v1>.
Stable asset URL template:

```text
https://github.com/NScheppele/partiva/releases/download/models-v1/<stem>.fp16.onnx
```

The four artifact hashes are in the release notes, on the site, and in
`models-v1.json`. The total payload is 78,856,560 bytes.

## Issue contact

Public support and privacy questions:
<https://github.com/NScheppele/partiva/issues>. Do not post secrets, purchase
tokens, or copyrighted audio in public issues.
