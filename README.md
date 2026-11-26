# Save Tiger First website

This repository contains the static Save Tiger First website and an organized place to keep authorized backups of the WordPress site.

## Repository layout

```text
.
├── index.html              Static website published from the repository root
├── banner.jpg              Hero image used by index.html
├── partnership.jpg         Nature appreciation program image
├── NWPP.png                Bag-awareness program image
├── et1.jpg                 Recycle To Roar program image
├── docs/                   Repository and maintenance notes
└── backups/
    └── wordpress/          WordPress export archive and backup notes
```

The site remains at the repository root so the existing GitHub Pages setup can continue to serve it without a path change. The files currently in the root are the repository's static site; they are not a verified copy of the WordPress site's content.

## WordPress backup

See [`backups/wordpress/README.md`](backups/wordpress/README.md) for the source URL, current backup status, and instructions for adding a WordPress export and its media. Do not commit credentials, private content, or personal data without authorization.

## Preview locally

Open `index.html` in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.
