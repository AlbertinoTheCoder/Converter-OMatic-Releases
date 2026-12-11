# Changelog

## 1.0.2

- Import multiple local video and audio clips into Word Finder alongside YouTube links.
- Search for words and exact phrases, preview each match, and copy its timestamp. Speech recognition timestamps are estimates.
- Transcribe on your PC with optional CUDA acceleration and CPU fallback. Completed transcripts are cached locally; active transcription shows progress and can be cancelled.
- Check for updates after the app is visible. A small bottom-right button fades in only when there is a new release. The manual check stays in Settings.

## 1.0.1

- Load saved preferences without running hardware diagnostics on app launch.
- Avoid slow local connection retries in fresh Windows installs.
- Keep existing settings, history, and model files when updating.

## 1.0.0

First packaged Windows release.

- Desktop shortcut and local browser interface without a visible console window.
- Universal and batch conversion, video compression, trimming, merging, GIF creation, audio extraction, media inspection, link downloads, and Word Finder.
- Local audio cleanup and AI separation, with before-and-after audio playback.
- Local Real-ESRGAN 2× / 4× image upscaling and a separate pixel art scaler with nearest neighbor, cleanEdge, xBR and Scale2x.
- Signed release manifests, per-package SHA-256 verification, and in-app stable updates.