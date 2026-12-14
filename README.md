# TreeGraph 3D

A 14-day build log and modular Python pipeline for 3D spatial LED mapping and graph-driven light animations, developed alongside IB Mathematics AA HL and computer science fundamentals.

## Architecture & Phase Constraints

- **Days 1–10 (Digital Simulation Sandbox):** Pure Python, NumPy, OpenCV, NetworkX, and SciPy—covering Gray-code bit planes, background subtraction and blob decoding, pinhole camera rays and two-view triangulation, spatial/wire graphs, outlier rejection, and sparse graph Laplacian interpolation before touching hardware.
- **Days 11–14 (Calibration, Hardware & Animations):** Real camera calibration, ESP32 + 5V WS2812B LED strip integration, full 3D scan reconstruction, and 3D/graph-distance animations.

## Repository Layout

- `days/day_XX_*/`: Daily proof-of-concept scripts organized one folder per day.
- `src/treegraph3d/`: Reusable library modules promoted from daily experiments.
- `firmware/`: Microcontroller code for driving addressable LEDs (Days 12–14).
- `data/`: Camera calibration files, scan captures, and exported `(N, 3)` LED coordinate arrays.
- `tests/`: Automated unit checks for core math, encoding, and graph routines.

## Progress Log

- [ ] **Day 1:** Bitwise Math & Gray Code in Python
- [ ] **Day 2:** 2D Matrices as Images & Thresholding
- [ ] **Day 3:** Finding Blobs & Decoding LED IDs Across Frames
- [ ] **Day 4:** IB Vectors & Lines in 2D/3D Space
- [ ] **Day 5:** Pinhole Camera Model & Matrix Multiplication
- [ ] **Day 6:** Two-View Triangulation (Intersection of Rays)
- [ ] **Day 7:** Graphs as Data Structures & Spatial Neighbors
- [ ] **Day 8:** Handling Flicker, Blur & Missed Detections
- [ ] **Day 9:** Outlier Rejection with Wire Distance Constraints
- [ ] **Day 10:** Graph Laplacian & Smooth Interpolation for Hidden LEDs
- [ ] **Day 11:** Real Camera Calibration & Multi-Angle Capture
- [ ] **Day 12:** Hardware Link (Microcontroller + Addressable LEDs)
- [ ] **Day 13:** End-to-End Scan on a Real Object or Tree
- [ ] **Day 14:** 3D & Graph-Driven LED Animations
