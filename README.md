# OCULUS — Smart Crowd Intelligence System

OCULUS is a real-time smart crowd monitoring and intelligence web application designed for a Smart City hackathon. It utilizes a device webcam and AI (TensorFlow.js + COCO-SSD) fully within the browser to detect and count people in real-time, compute safety thresholds, log anomalies, and dynamically warn about crowd density levels.

## Features
- **Zero Backend**: Fully clientside using TensorFlow.js and WebGL. No server configuration required.
- **Deep Space UI**: A slick, glowing Cyberpunk/Deep Space dark theme with color-coded safety indicators.
- **Real-Time Analytics**: See metrics like active crowd count, session peak, FPS, processing frames, and more.
- **Dynamic Alert System**: Configure WARNING and DANGER thresholds using sliders. System automatically triggers visual alerts when limits are exceeded.
- **Live Thermal Heatmap**: An aesthetic visual representation of where crowd density is concentrating.
- **Security Event Log**: Keeps a running log of system states and alerts, which can be exported directly to CSV.

## Tech Stack
- HTML5 / CSS3 / Vanilla JavaScript
- Font: Orbitron & Exo 2
- Model: `@tensorflow/tfjs` + `@tensorflow-models/coco-ssd` (Loaded via CDN)

## Usage
Since the application requires accessing the webcam via `navigator.mediaDevices.getUserMedia()`, it generally needs to be accessed via a secure context (`HTTPS`) or `localhost`. 

1. Start a simple local server in the project directory:
   ```bash
   python -m http.server 8000
   ```
2. Open your browser and navigate to:
   [http://localhost:8000](http://localhost:8000)
3. Grant permissions for webcam access when prompted by your browser.
