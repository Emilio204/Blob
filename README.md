# Message Archive GitHub Pages Site

Upload everything in this folder to a GitHub repository.

Files included:
- `index.html`
- `data.js`
- `assets/` media folder

## Publish on GitHub Pages

1. Create a new GitHub repo.
2. Upload the contents of this folder, not the ZIP itself.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/root**
5. Click **Save**.

Your site will appear at:
`https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

Archive stats:
- HTML source files: 1
- Messages extracted: 6671
- Media files copied: 351


## Image troubleshooting

After publishing, open:

`https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/asset-check.html`

If the samples fail, the `assets/` folder was not uploaded correctly.

Your repo root must look like:

```
index.html
data.js
asset-check.html
assets/
  image and audio files
```

Upload the extracted files and folders, not the ZIP itself.
