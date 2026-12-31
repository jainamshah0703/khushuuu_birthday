# Khushuuu Birthday Website

## Files
- `index.html` — complete birthday website.
- `pics/` — place your photos here. Subfolders are supported.

## Update the website
1. Replace the repository's existing `index.html` with this file.
2. Keep your existing `pics` folder and its subfolders in the repository root.
3. Commit and push the changes to the `main` branch.

## Photo wall behaviour
The photo wall loads image files from `pics/` and nested folders through the GitHub Contents API. Supported extensions: JPG, JPEG, PNG, GIF, WebP, AVIF and BMP. Photos retain their original aspect ratios; they are not forced into fixed-height crops.

The GitHub repository and photo files must be publicly readable for the browser-side photo discovery to work. Do not publish private or sensitive photos in a public repository.
