# Motion Project — security baseline

- This repository renders its own local HTML scene; it is not a public URL screenshot service.
- Capture duration is limited to 120 seconds and 7,200 frames per run; FPS is limited to 1–60.
- Output directories must remain under the project root to avoid accidentally writing render frames to arbitrary locations.
- HTTP/HTTPS requests triggered by the page are blocked during capture. The scene should use local project assets only.
- Playwright runs without explicitly adding `--no-sandbox` or `--allow-file-access-from-files` command-line flags.
- Keep generated frames/video out of Git and do not place API keys, credentials or private source media in public commits.
- Review third-party assets and fonts for license/attribution before publishing rendered media.

## Verification
Run `npm ci` and `npm run check` for syntax validation. A successful syntax check does not prove the visual render is correct; render a short preview and inspect the video in Playwright/FFmpeg before release.
