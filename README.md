# 🎛️ Master Pro Audio Analyzer Suite

[![Live App](https://img.shields.io/badge/LIVE%20APP-CLICK%20HERE-00f3ff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://varunmaurya-git.github.io/Master-Pro-Audio-Analyzer/)
[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-22c55e?style=for-the-badge)](LICENSE)
[![Language](https://img.shields.io/badge/LANGUAGE-VANILLA%20JS-eab308?style=for-the-badge&logo=javascript&logoColor=black)](#%EF%B8%8F-technical-architecture--dsp-highlights)
[![Privacy](https://img.shields.io/badge/PRIVACY-100%25%20CLIENT--SIDE-9d72ff?style=for-the-badge)](#-100-client-side-privacy)

## 🚀 Live Application

### 👉 [https://varunmaurya-git.github.io/Master-Pro-Audio-Analyzer/](https://varunmaurya-git.github.io/Master-Pro-Audio-Analyzer/)

> **What is it and where is it used?**  
> A **Spectrum Analyzer (RTA)**, **Spectrogram**, and **Goniometer / Phase Scope** are essential visual metering and diagnostic tools used in audio engineering, mastering, broadcasting, telecommunications, and digital signal processing (DSP). They let you inspect an audio signal's frequency balance over time, transient energy distribution, peak loudness, and stereo phase health.

**Master Pro Audio Analyzer Suite** is a zero-dependency, professional-grade real-time audio analysis studio that runs **100% inside your web browser**. Engineered from scratch using **Vanilla JavaScript, Web Audio API, Canvas 2D, and Multi-Threaded Web Workers**, it brings desktop-class metering speed, visual clarity, and ultra-low CPU/GPU efficiency straight to the web, completely free and private.

### 📸 Interface Preview

![Dashboard — Waveform, Goniometer, RTA & Peak dBFS Meter](./screenshot-1.png)

![Ultra-HD 8192-FFT Dual-Channel Spectrogram & Studio Guide](./screenshot-2.png)

---

## 👤 Created By

**VARUN MAURYA**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect%20with%20Varun-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maurya-varun)

---

## 🚀 Key Features

- ### 📊 Interactive Ultra-HD Spectrogram (8192-Point FFT)
  - **8192-Point FFT Resolution:** Computes 4,096 frequency bins (~5.38 Hz/bin at 44.1 kHz) for razor-sharp separation across sub-bass, midrange, and upper harmonics.
  - **4-Term Blackman-Harris Windowing:** Delivers -92 dB sidelobe suppression to eliminate spectral leakage and frequency smearing.
  - **True-Time Window-Centered Rendering:** Up to 12,000 high-density time columns with half-window temporal alignment, Catmull-Rom cubic interpolation at deep magnification, and incremental dirty-strip scrolling—smooth and crisp up to **64× horizontal zoom**.
  - **Interactive Crosshair Inspection:** Hover anywhere on the Left or Right channel spectrogram for instant readouts of exact **Frequency (Hz)**, **Gain (dBFS)**, and **Timestamp**.
  - **Perceptual Scales & Brightness Gain:** Switch between **Mel Scale** and **Linear Scale**, customize Min/Max Hz bounds (with quick presets), and adjust brightness gain (`0.5×` to `3.5×`).

- ### 📈 Logarithmic Spectrum Analyzer (RTA) & PEAK dBFS Meter
  - **Calibrated 0 dBFS to -90 dBFS Scale:** Clean linear 6 dB grid spacing across the full dynamic range.
  - **Shared Central dBFS Axis:** A single centered dB column sits between the RTA graph and Stereo Peak Meter, serving both meters simultaneously.
  - **Pro RTA Display Boost:** Selectable `+0 dB`, `+6 dB`, `+12 dB (Default)`, and `+18 dB` display offsets matching industry-standard plugins like FabFilter Pro-Q and Voxengo SPAN.
  - **Collision-Free Logarithmic Frequency Axis:** Dynamic label spacing prevents overlapping frequency readouts on Full Range while revealing detailed ticks when zoomed into **Bass**, **Mids**, **Highs**, or custom Hz bounds.
  - **Peak-Bin Aggregation & Dedicated Stereo Peak Meter:** Preserves fast harmonic spikes with smooth decay ballistics, white peak-hold bars, numeric L (Cyan) / R (Magenta) dBFS boxes, and `CLIP` warnings.

- ### 🎛️ Goniometer & Phase Scope
  - **Real-Time 2D Lissajous Plot:** Visualizes stereo width, pan distribution, and an **In-Phase Zone** reference ellipse.
  - **Live Phase Correlation Meter (`Φ`):** Continuous readout from `-1.000` (anti-phase) to `+1.000` (in-phase) with a GPU-accelerated indicator bar.
  - **Dual Pro Scope Modes:** Toggle between **Raw Track View** (unfiltered stereo source) and **Post Mono ON Routing View**—enabling the classic mastering-engineer workflow of auditioning in Mono while inspecting either the raw stereo image or the collapsed mono sum.

- ### ⚡ Stereo Width & Phase Waveform Overview
  - **Whole-Track Stereo Phase Health:** RMS amplitude bars color-coded by stereo phase correlation:
    - 🟢 **Green:** In-Phase / Mono-Safe Stereo
    - 🟡 **Yellow:** Wide Stereo
    - 🔴 **Red:** Anti-Phase (high risk of mono cancellation)
  - **Sample-Accurate Scrubbing & Zoom:** Click or drag anywhere to seek with up to **25× horizontal zoom** and playhead center-lock.

- ### 🔀 Channel Routing & Sample-Accurate Playback
  - **Instant Auditioning Modes:** Switch between **Stereo**, **Left Only**, **Right Only**, and **Mono: ON** (`(L + R) / 2` true mono summing).
  - **Drift-Free Timeline Sync:** Built on `AudioBufferSourceNode` with output-latency compensation so playheads stay locked to the audio even on VBR MP3s and high zoom levels.

- ### 🎨 Modern Widescreen Studio UI & Built-In Mixing Reference
  - **High-Contrast Dark Obsidian/Slate Theme:** Expansive widescreen layout (up to 1850px) designed for long studio sessions with zero visual clutter.
  - **Quick Reference & Frequency Guide:** Includes a balanced 3×2 module guide and a color-coded **Studio Mix & Frequency Spectrum Reference Table** covering Sub-Bass through Brilliance.

---

## 🔒 100% Client-Side Privacy

Your audio files are **never uploaded to any server or cloud database**.  
All audio decoding, multi-threaded Web Worker FFT analysis, and canvas rendering execute locally on your own device's CPU and GPU. Unreleased tracks, client stems, and confidential masters stay 100% private and never leave your machine.

---

## ⚙️ Technical Architecture & DSP Highlights

- **Zero External Dependencies:** 100% standalone Vanilla JavaScript, HTML5 Canvas 2D, Web Audio API, and Web Workers—no frameworks, chart libraries, or build tools required.
- **Multi-Threaded 8192-Point FFT Pipeline:** Custom zero-allocation Radix-2 Cooley-Tukey FFT split across up to 4 parallel Web Workers with zero-copy `ArrayBuffer` transfers and an automatic main-thread watchdog fallback for restricted environments.
- **Ultra-Low CPU & GPU Footprint (~8% CPU / ~5% GPU on Apple Silicon Retina):**
  - **GPU-Composited CSS Playheads:** 2px `translate3d` playhead overlays glide across the Waveform and Left/Right Spectrograms so those three large Retina canvases are **never modified or re-uploaded to the GPU** during playback.
  - **Offscreen Static Background Caching:** RTA gridlines/labels, Goniometer graticule, and Level Meter troughs/gradients are cached offscreen and only rebuilt on resize or range changes.
  - **Precomputed Typed-Array RTA LUT:** Frequency-to-bin mappings are precomputed into typed arrays, eliminating `Math.pow()` calls from the hot render loop and skipping isolated-channel FFTs when soloed.
  - **Drift-Corrected 20 FPS Engine & Smart Culling:** Runs on a lightweight 20 FPS timer (avoiding 60–144 Hz compositor wakeups), automatically pauses when switching tabs (`visibilitychange`), and skips off-screen visualizers via `IntersectionObserver`.
  - **Zero-Allocation Hot Loop & Opaque Canvases:** Reuses `Float32Array` buffers across frames, uses `{ alpha: false }` opaque canvas contexts, and rAF-coalesces hover crosshairs with dirty-rect slice restoration.
- **Cold-Drop Safe Drag & Drop:** Full-page drag-and-drop works immediately even on a freshly opened tab without triggering browser `AudioContext` autoplay deadlocks.

---

## 💻 How to Use

1. Open the **[Live Web Application](https://varunmaurya-git.github.io/Master-Pro-Audio-Analyzer/)**.
2. Click **Choose File** or simply **Drag & Drop** any audio file (`.wav`, `.mp3`, `.flac`, `.ogg`, `.m4a`, `.aac`) anywhere on the screen.
3. Press **Spacebar** or click **Play** to start real-time playback and metering.
4. Click or drag across the **Waveform** or **Spectrogram** to seek, adjust zoom/frequency bounds, hover for exact Hz/dBFS/time readouts, and use **Mono: ON** + **Scope View** to check stereo phase health.

---

## 🌐 Browser Compatibility

Tested and supported across all modern evergreen desktop browsers:

- ✅ Google Chrome
- ✅ Mozilla Firefox
- ✅ Apple Safari
- ✅ Microsoft Edge
- ✅ Opera / Opera GX

---

## 📜 License

Distributed under the **MIT License**. Free for personal, commercial, and educational use.  
See [`LICENSE`](LICENSE) for more information.
