# WordPress site backup

- **Source site:** <https://savetigerfirst4.wordpress.com/>
- **Homepage title found in public search:** Save Tiger First 4
- **Backup status:** Not archived yet. The repository's root HTML and image files are a separate static site and have not been verified as a copy of the WordPress site.

## Add an authorized backup

1. From the WordPress account that owns the site, export the site content using WordPress's export tools. Keep the original export file unchanged.
2. Save the export under this directory, for example `backups/wordpress/export-YYYY-MM-DD.xml`.
3. If you also need a browsable, self-contained snapshot, add the publicly available pages and media under `backups/wordpress/snapshot/`, preserving their paths and recording the capture date and source URLs.
4. Update `manifest.json` with the date, files, and coverage. Verify the archive can be opened and that media files are present before treating it as a complete backup.

An XML content export may not include a complete copy of the site's theme, plugins, settings, or all media binaries. Keep a separate authorized copy of any items not included in the export. Do not include passwords, API keys, private/draft content, or personal data unless explicitly authorized.

## Current repository organization

The existing static site remains in the repository root to avoid changing its GitHub Pages paths. Its `index.html` and root-level images are not being presented as a WordPress archive. WordPress content should be added here only after an authorized export or capture is available.
