# Living Lilies — Animated ASCII New Tab (Brave / Chrome Extension)

A lightweight **Manifest V3 New Tab extension** and live WebGL experience featuring procedurally generated 3D lilies rendered in real-time animated ASCII characters (or toggleable 3D point-cloud mode), wind physics, 3-axis gyroscopic orbit, an ASCII clock, a liquid-glass search bar, and auto-detected browser shortcuts.

**Live Demo:** [https://gauravpatil2515.github.io/living-lilies-webgl/](https://gauravpatil2515.github.io/living-lilies-webgl/)

---

## Features

- **Real-Time Animated ASCII Renderer:** Converts the 3D WebGL floral simulation into glowing, color-matched ASCII characters (` .,:;+*?%S#@`) at 60 FPS.
- **Instant ASCII / 3D Toggle (`A`):** Switch seamlessly between **Animated ASCII** mode and **Velvet 3D Point-Cloud** mode.
- **Living Bloom & Wind Physics:** Stems rise and petals unfurl from closed buds; click anywhere to send a wind gust through the bouquet.
- **3-Axis Gyroscopic Orbit:** Smooth pitch, yaw, and roll camera physics responding to mouse drag and mobile device orientation sensors.
- **Compact ASCII Clock & Greeting:** Real-time 12-hour monospace clock with a personalized time-of-day greeting (click your name to edit).
- **Liquid-Glass Search & Top Sites:** Switchable Brave Search / Google search bar and automatic top-visited shortcuts via `chrome.topSites`.
- **5 Color Moods (`C`):** Ruby Crimson, Moonlight Cyan, Twilight Gold, Velvet Amethyst, and Matrix Emerald.
- **Snapshot Capture (`S`):** Save a high-resolution PNG of either the ASCII or 3D view.

---

## Install in Brave / Chrome / Edge

1. Clone or download this repository:
   ```bash
   git clone https://github.com/GauravPatil2515/living-lilies-webgl.git
   ```
2. Open your browser's Extensions page:
   - **Brave:** `brave://extensions`
   - **Chrome:** `chrome://extensions`
   - **Edge:** `edge://extensions`
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the `living-lilies-webgl` folder.
5. Open a new tab (`Ctrl + T`) to see your animated ASCII living background!

---

## Controls & Shortcuts

| Control | Action |
| :--- | :--- |
| `Drag` / `Device Tilt` | 3D Gyroscopic orbit |
| `Click` | Trigger wind gust |
| `A` | Toggle ASCII Live / 3D Points |
| `C` | Cycle color mood |
| `R` | Replay bloom animation |
| `Space` | Pause / Resume |
| `S` | Save PNG snapshot |
