# Gyro Sports website

One-page site for Gyro Sports, served with GitHub Pages.

## Files
- `index.html`: the whole page (styles and script inside)
- `assets/hero.mp4`: hero background video, a silent looping bowling throw
- `assets/hero-music.m4a`: lounge music for the Sound button
- `assets/hero-start.jpg`: first frame of the video, shown while it loads
- `assets/bg-idea.jpg`, `assets/bg-roadmap.jpg`: main-menu frames behind the lower panels
- `assets/phone-*.jpg`: phone app screenshots
- `assets/share.jpg`: preview image when the link is shared

## Updating
- **Hero video:** replace `assets/hero.mp4` with another silent MP4, and `assets/hero-start.jpg` with its first frame.
- **Trailer:** in `index.html`, put the YouTube video ID in `data-youtube=""`. The trailer section stays hidden until then.
- **Downloads:** the buttons fetch the newest release of this repo. Each release needs files named exactly `GyroSports-Windows.zip` and `GyroController.apk`.
