# Conga Composer — Report-to-Query Migration Guide

A static website providing three pathways for migrating Salesforce Report data sources to Conga Queries.

## What's in this repo

```
index.html        ← The full site (single file, no dependencies)
README.md         ← This file
playbook.docx     ← Add your complete playbook document here
```

## How to publish on GitHub Pages

1. Create a new repository on GitHub (public)
2. Upload all files from this folder into the repository root
3. Go to **Settings > Pages**
4. Under **Source**, select **Deploy from a branch**
5. Select **main** branch and **/ (root)** folder
6. Click **Save**
7. Your site will be live at `https://yourusername.github.io/your-repo-name` within a minute or two

## Adding the playbook download

The "Download the Complete Playbook" button on Option 3 links to `playbook.docx`.

To enable it:
1. Rename your playbook file to `playbook.docx`
2. Add it to the repository root alongside `index.html`
3. The download button will work automatically

## Updating content

All content lives in `index.html`. It is a single self-contained file with no build process, no dependencies, and no framework. Open it in any text editor to make changes.

## Notes

- No backend required — this is a fully static site
- No tracking, no cookies, no third-party scripts (fonts load from Google Fonts)
- Works offline if you download the fonts locally
- Mobile responsive out of the box
