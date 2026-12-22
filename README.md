# Alikhan — personal website

A light, responsive personal website about Alikhan, with an expandable story section, clickable photo gallery, and an optional music player. It uses plain HTML, CSS, and JavaScript, so it can run directly in a browser without a build step or extra libraries.

## Open the site

Double-click `index.html` or open it in a browser. Keep the `media` folder beside it so the photos and music can load.

## Files

```text
index.html
README.md
media/
  school-commute.jpg
  city-view.jpg
  with-shakh.jpg
  with-aziz-muslimov.jpg
  playlist.mp3
```

## Personalize it

Edit the text in `index.html` to update the introduction, story, photo captions, and alt text. The photo files are named for the scenes: the drive from home to school, the city view, Alikhan with Shakh, and Alikhan with Aziz Muslimov. To add a photo or video, put the file in `media/` and add an `<img>` or `<video controls>` element in the Photo Journal section.

The music player starts after the first click anywhere on the page, or when a music control is clicked. Browsers block sound before a user interaction. To use a different track, replace `media/playlist.mp3` and update the audio filename in `index.html`.

## Publish with GitHub Pages

Create or choose a GitHub repository, add the files in this folder, and push them to the repository's `main` branch. In the repository, open **Settings → Pages**, select **Deploy from a branch**, and choose `main` and `/ (root)`. GitHub Pages will provide the published URL after deployment.

Before using a public repository, make sure you want the personal photos and audio file to be public. The supplied MP3 is about 22 MB, so GitHub may reject a push if the repository already contains a large history or if its file-size limits apply. You can omit `media/playlist.mp3` from a public repository and use a licensed stream/embed instead.
