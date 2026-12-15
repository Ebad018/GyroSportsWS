# Gyro Sports website

One-page site for Gyro Sports, served with GitHub Pages.

## Files
- `index.html`: the whole page (styles and script inside)
- `assets/hero.mp4`: hero background video, the main-menu camera recording with no UI (add this yourself)
- `assets/hero-poster.jpg`: shown while the video loads, or if it is missing
- `assets/shot-*.jpg`, `assets/phone-*.jpg`: screenshots
- `assets/og-image.jpg`: preview image when the link is shared

## Updating
- **Hero video:** replace `assets/hero.mp4`. Keep it muted, about 20 to 40 seconds, ending where it starts so the loop is seamless, and ideally under 15 MB.
- **Trailer:** in `index.html`, put the YouTube video ID in `data-youtube=""`. The trailer section stays hidden until then.
- **Downloads:** the buttons fetch the newest release of this repo. Each release needs files named exactly `GyroSports-Windows.zip` and `GyroController.apk`.
