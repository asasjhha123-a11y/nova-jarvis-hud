# NOVA JARVIS AR HUD

A single-file, standalone AR-style HUD web app (`index.html`). It runs entirely in the browser — no build step, no backend — and is served over HTTPS via GitHub Pages so it can be opened on iPhone Safari and Android Chrome with camera and motion sensors available.

**Live:** https://asasjhha123-a11y.github.io/nova-jarvis-hud/

## Features

- **Camera passthrough** — live rear-camera feed as the HUD background, with front/rear camera flip and snapshot capture.
- **4 filters** — Normal (일반), Night Vision (야간투시), Thermal-like (열화상 느낌), and IR Boost (IR 강조) filters applied to the camera feed.
- **Spatial Cache** — keeps the center live while caching the surrounding scene (with edge-outline scan) and overlaying it in the HUD.
- **Gyro parallax** — device-orientation driven horizon, compass readout and parallax reticle.
- **Pinned notes** — pin up to a short text note in space at your gaze position; notes are kept for the current session.
- **Stereo VR (SBS)** — side-by-side stereoscopic mode for cardboard/VR viewers, with its own filter/spatial/zero controls.
- **MediaPipe Hands & Object Detection** — hand landmark tracking and EfficientDet-Lite0 object detection overlays (loaded on demand from CDN).
- **Qwen3-VL-2B WebGPU** — on-device vision-language Q&A via Transformers.js on WebGPU (loaded on demand from CDN).
- **Extras** — snapshot capture/download, a timer, and voice briefing via the browser's speech synthesis.

## Usage

Open the live URL on a phone, tap **START**, and grant camera and motion access.

## Notes

- Third-party libraries (MediaPipe Tasks Vision, Transformers.js) and models are loaded from public CDNs only when the related feature is enabled.
- The HUD itself has no backend and does not upload your camera feed; all processing stays on the device.
