# Imagery

## Portrait

- Black and white, with the subject facing the camera. Calm light and a plain studio background.
- Place the subject in the right third of a wide crop (about 2.36:1) and keep the left two thirds empty for text.

## Seamless background (required)

The photo must never show its edges. Prepare each portrait like this:

1. Separate the subject from the background. Keep hair edges soft, and correct the background color that shows between hair strands too.
2. Replace the background with one flat value. Light mode uses #dddddd (221). Dark mode uses RGB 44,45,47 (#2c2d2f). There is no gradient and no grain far from the subject.
3. Set `--yk-surface-hero` to that exact value. Then check a rendered page: the photo background and the surrounding surface must be the same pixel value.
4. Cache-bust the image URL (`?v=n`) whenever the file changes.

## Dark variant

- Use a separate dark-background portrait. Align it to the light one, with the same scale and position, so that toggling the theme doesn't move the subject.
- Add a very slight cool tint to the mid-tones only. Keep blacks and highlights neutral.
- Don't let cleanup touch skin. Check arms and the face edge for lines left by background correction.
