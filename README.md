# TripWire — Real-Time Multi-Object Detection & Boundary Crossing Analytics

TripWire is a browser-based computer vision app built for the InternGrow Artificial Intelligence Track (Task 4). It runs real-time object detection on a live webcam feed and tracks how many objects of each class cross a configurable boundary line — the "upgrade" counting-zone feature required by the task.

## Features

- **Live object detection** on webcam video using a pre-trained COCO-SSD model (TensorFlow.js), detecting 80+ common object classes (person, car, bottle, chair, etc.)
- **Adjustable boundary line** — drag the slider to reposition the counting zone anywhere on the frame
- **Crossing detection** — a lightweight centroid tracker follows each detected object frame-to-frame and registers a crossing event the moment its center passes the boundary
- **Live ledger** — a running per-class count of confirmed crossings
- **Terminal-style event log** — timestamped log of every crossing and system event, styled like a security monitoring console
- Fully client-side — no backend, no data leaves the browser

## Tech Stack

- TensorFlow.js + COCO-SSD (pre-trained object detection model)
- Vanilla HTML / CSS / JavaScript — single-file app, no build step
- Canvas API for bounding-box and boundary-line rendering

## How It Works

1. The webcam stream is fed into the COCO-SSD model on every animation frame.
2. Detections are matched to previously tracked objects using nearest-centroid matching, so each object keeps an identity across frames.
3. When a tracked object's center crosses the boundary line's Y position (from either direction), a crossing event fires: the ledger updates, the log records it, and the boundary flashes.
4. Stale tracks (not seen for 1 second) are dropped automatically.

## Running Locally

1. Clone the repo:
   ```
   git clone https://github.com/Arooj-Rizvi/InternGrow_TripWire.git
   ```
2. Open `index.html` directly in a modern browser (Chrome/Edge recommended), or serve it with any static server:
   ```
   npx serve .
   ```
3. Click **Start Camera** and allow camera permissions.
4. Drag the **Boundary Pos** slider to set the counting line, then walk objects across it to see the ledger update live.

## Task Reference

Built for InternGrow AI Track, Task 4: *Real-Time Multi-Object Detection & Analytics*, including the upgrade feature — an automated counting zone that tracks objects crossing a defined boundary line.
