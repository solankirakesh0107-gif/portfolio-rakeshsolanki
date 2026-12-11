# FRAME Video Editing Portfolio

## Project structure

```text
FRAME-Portfolio/
├── index.html
├── css/
│   ├── style.css
│   └── responsive.css
├── js/
│   └── main.js
└── assets/
    ├── images/
    └── videos/
        ├── youtube-edit.mp4
        ├── reel-edit.mp4
        ├── commercial-video.mp4
        └── cinematic-edit.mp4
```

## Add your videos

Copy your MP4 files into `assets/videos/` and use the exact filenames shown in `index.html`.
If your filenames differ, update the matching `<source src="...">` path.

The video files are not included in this starter package. Add your own video files.

## GitHub upload

1. Create a GitHub repository, for example `FRAME-Portfolio`.
2. Upload the project files and folders, preserving the folder structure.
3. Add your MP4 files under `assets/videos/`.
4. Commit and push the changes.
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main` and folder `/ (root)`, then save.
8. Wait for GitHub Pages to publish your site.

## GitHub video file limits

GitHub browser uploads have a 25 MiB per-file limit. Git also warns for files over 50 MiB and blocks files over 100 MiB. For larger video files, host the videos on a video hosting service or use Git LFS with awareness that bandwidth and storage limits may apply. Do not assume a GitHub Release asset URL behaves like a normal streaming video URL in every browser.

## Personalize before publishing

- Replace `Your Name` in the About section.
- Replace `hello@example.com` with your email address.
- Replace the Instagram, YouTube and LinkedIn profile links with your own.
- Replace sample poster images and project descriptions with your real work.
