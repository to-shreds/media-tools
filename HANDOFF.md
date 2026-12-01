# Media Tools handoff

## Production application

GitHub Pages serves the web converter at https://to-shreds.github.io/media-tools/. The web application lives in index.html on main. The separate native Video to GIF app has its own build under android/video-to-gif.

## AI setup and conversion

The AI setup button sends the typed instruction and current conversion controls to the personal gateway. Provider keys stay on Vercel. Selected media, names, and file contents stay on the device. Review AI settings before filling the form. Run starts conversion explicitly.

The FFmpeg UMD wrapper and matching worker are shipped together. The engine uses a complete local core when available and the existing pinned CDN cores otherwise. Decimal seconds and colon timestamps use the same parser for validation and conversion.

## Verification

Chromium verified the settings review, local file privacy, trimmed AAC output, resized and trimmed H.264 MP4 output, and reuse of the live conversion engine. The AI response was intercepted, and matching upstream FFmpeg assets were supplied from the pinned package. The gateway provider state is tracked in Misc/SharedAI/HANDOFF.md.
