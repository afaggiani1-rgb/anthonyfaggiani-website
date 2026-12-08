# Replacing your photos

Upload this package’s index.html, favicon.svg, and assets folder into your GitHub repository root. Keep CNAME. The first upload needs both index.html and assets; do not upload the ZIP itself.

After that, replace a photo by uploading a new file with exactly the same name into assets, then commit the change. Keep the same file format: renaming a JPG to WEBP does not convert it. GitHub must finish deploying before visitors see the change. The page refreshes image URLs on load to help avoid stale cached photos.

| Where the photo appears | File to replace |
| --- | --- |
| Main hero portrait | assets/anthony-hero.webp |
| Green-polo headshot | assets/anthony-headshot.jpg |
| Computer learning center | assets/anthony-computer-lab.jpg |
| My Story / flag portrait | assets/anthony-my-story.jpg |
| Childhood toys | assets/anthony-childhood-play.jpg |
| Childhood milestone | assets/anthony-childhood-milestone.jpg |

Use photos with similar proportions for the existing crops. Keep filenames lowercase. If a new photo changes the subject or setting, update its alt description in index.html as well.

To add an entirely new photo, upload it to assets and add an img element in the desired section of index.html, for example:

<img src="assets/new-photo.jpg" alt="A short description of the photo" loading="lazy">

All six current photos are extracted without recompression, so their quality is unchanged. The remote-assistance tools, video lightbox, resume download, and contact links are preserved. The previous app.js and styles.css are not required: the current page embeds its styles and scripts.
