# Living Lilies

Interactive WebGL experiment featuring procedural 3D flowers with bloom transitions, wind dynamics, and gyroscopic motion controls.

## Overview
Based on procedural flower rendering concepts, extended with:
- Rising and unfurling bloom animation sequence
- 3-axis gyroscopic motion dynamics and device tilt orientation
- Soft circular point shader rasterization
- Color theme presets and screenshot capture

## Controls
- Mouse drag or device tilt to rotate view
- Space: Pause / resume
- R: Replay bloom sequence
- C: Cycle color themes
- S: Capture snapshot

## Local Preview
```bash
python3 -m http.server 8080
```
Visit http://localhost:8080 in your browser.
