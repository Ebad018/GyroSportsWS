# Gyro Sports website

One-page site for Gyro Sports, served with GitHub Pages.

## Files
- `index.html`: the whole page (styles and script inside)
- `assets/hero.mp4`: hero background video, the main-menu camera recording with no UI (add this yourself)
- `assets/hero-start.jpg`: first frame of the video, shown while it loads
- `assets/bg-idea.jpg`, `assets/bg-roadmap.jpg`: frames from the video behind the lower panels
- `assets/phone-*.jpg`: phone app screenshots
- `assets/share.jpg`: preview image when the link is shared

## Updating
- **Hero video:** stored as `assets/hero.mp4.part0` to `part3` because GitHub's web uploader only takes small files; the page joins them. To replace it, either split a new video the same way, or push a single `assets/hero.mp4` with git and delete the four parts (the page falls back to it).
- **Trailer:** in `index.html`, put the YouTube video ID in `data-youtube=""`. The trailer section stays hidden until then.
- **Downloads:** the buttons fetch the newest release of this repo. Each release needs files named exactly `GyroSports-Windows.zip` and `GyroController.apk`.
