# AI-Transcription

<div align="center">

# 🎹🩸 AI Transcription & Horror Sound Studio
### **AI Audio-to-MIDI Engine • 24-Bit SFZ Synthesizer • Dark Sound Design Suite**

![Python](https://img.shields.io/badge/Python-3.13+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-CUDA%20%2F%20CPU-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-crimson?style=for-the-badge)

**Turn any YouTube link, audio track, or MIDI file into dark, atmospheric, game-ready 24-bit WAV & OGG soundscapes in seconds.**

[⬇️ Download Portable Windows Build](#-portable-download-plug--play) • [✨ Features](#-key-features) • [🛠️ Run From Source](#️-running-from-source-developers) • [🚀 Roadmap](#-future-updates--roadmap)

</div>

---

## 🔥 Overview

**AI Transcription & Horror Sound Studio** is a standalone desktop audio workstation built for game developers, sound designers, and composers. It combines ByteDance's high-precision neural piano transcription model with the **sfizz** SFZ engine and an automated **FFmpeg** dark post-processing chain—wrapped in a sleek, DAW-inspired interface powered by **FastAPI** and **pywebview**.

Whether you are crafting eerie psychological horror ambience for **Unreal Engine 5**, re-voicing melodies through realistic acoustic/electric SFZ instruments, or humanizing robotic MIDI tracks, the entire pipeline runs locally on your machine.

---

## 📦 Portable Download (Plug & Play)

No Python, CUDA toolkit, or coding setup required!

1. 👉 **[Download Portable `.zip` (Windows x64)](#)** *(Replace `#` with your Google Drive / Mega / GitHub Release link)*
2. Extract the archive anywhere on your PC (e.g., `Desktop` or `D:\AudioStudio`).
3. Double-click **`app.exe`** and start rendering.

> **⚡ Hardware Note:**  
> - **NVIDIA GPU (CUDA):** Transcribes audio to MIDI in ~3–5 seconds.  
> - **No NVIDIA GPU (AMD / Intel):** Automatically falls back to **CPU mode** (~20–45 seconds per track) with zero extra setup.

---

## ✨ Key Features

- 🎥 **Multi-Source Input:** Paste a **YouTube URL**, load local audio (`.wav`, `.mp3`, `.flac`), or import existing `.mid` files directly.
- 🧠 **Neural AI Transcription:** Powered by ByteDance's CRNN transcription model (`F1 = 0.9677`) with full sustain-pedal detection.
- 🎸 **Multi-Instrument SFZ Engine (`sfizz` 48kHz / 24-bit):**
  - **Grand Piano:** *Salamander Grand Piano V3*
  - **Electric & Acoustic Guitar:** *Karoryfer Shinyguitar* with live MIDI CC articulation controls (**Tone CC101**, **Vibrato CC1**, **Palm Mute CC110**) and smart 6-string polyphony voice-leading.
- 👻 **Horror Sound Design & FFmpeg FX Chain:**
  - **MIDI Humanizer:** Subtle timing (`±12 ticks`) and velocity (`±10`) randomization for organic human feel.
  - **Dark Horror Pitch-Down:** `-18%` sample-rate pitch & speed drop for unsettling, heavy atmospheric textures.
  - **Cavernous Low-Pass Reverb:** Custom FFmpeg algorithmic echo & warm low-pass filtering (`3.2 kHz`).
  - **Game-Engine Export:** Automatic `-1.0 dB` peak normalization, DC-offset removal, and optional **Unreal Engine 5-ready `.ogg`** export.
- 🌊 **Interactive Waveform Dock:** Real-time audio preview via **WaveSurfer.js** with live terminal logging.

---

## 🏗️ Architecture & Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Desktop Shell** | `pywebview` | Native borderless OS window & file dialog bridge |
| **Backend API** | `FastAPI` + `Uvicorn` | Async task worker & local audio streaming |
| **AI Inference** | `PyTorch` + `librosa` | GPU/CPU neural audio-to-MIDI transcription |
| **Synth Engine** | `sfizz_render` + `mido` | High-precision SFZ sample rendering & MIDI patching |
| **DSP & Mastering** | `FFmpeg` + `NumPy` + `SoundFile` | Pitch/time manipulation, reverb, normalization & OGG encoding |
| **Frontend UI** | `HTML5` / `CSS3` / `Vanilla JS` + `WaveSurfer.js` | Dark studio interface & interactive waveform player |

---

## 🚀 Future Updates & Roadmap

Planned upgrades and architectural milestones to evolve **AI Transcription & Horror Sound Studio** into a complete indie game audio & sound design workstation:

### 🟢 Phase 1: Workflow & Batch Automation *(v1.1)*
- [ ] **📂 Batch Folder Processing:** Drag-and-drop an entire directory of audio (`.wav`/`.mp3`) or `.mid` files to transcribe, humanize, and render complete horror ambience packs unattended.
- [ ] **⚡ Dynamic Hardware Badge & Auto-Tuning:** Live detection in the top status bar showing `CUDA (GPU)` vs. `CPU` mode, automatically adjusting thread/batch workers for optimal speed on any machine.
- [ ] **💾 Custom FX Preset Manager:** Save, load, and share custom JSON sound-design presets (e.g., *Abandoned Asylum*, *Subterranean Drone*, *Music Box Nightmare*) storing SFZ CC values and FFmpeg chain settings.
- [ ] **🪟 Responsive Window & Fullscreen Dock:** Auto-scaling layout with persistent user window size and one-click folder reveal (`Open Output Folder`) directly from the transport bar.

### 🟡 Phase 2: Multi-Instrument Synthesis & DSP *(v1.2)*
- [ ] **🎛️ A/B Dual-Instrument Stem Layering:** Render a single MIDI performance simultaneously through two engines (e.g., *Salamander Grand Piano* + *Shinyguitar Drone*) and blend them via a real-time Balance/Crossfade fader.
- [ ] **🎸 Custom `.sfz` Bank Loader:** Browse and load any third-party SFZ library (orchestral strings, dark choirs, analog synths, bowed metal) with automatic `$sample_dir` path resolution.
- [ ] **🔁 Seamless Game-Loop Generator:** Automated zero-crossing detection and equal-power crossfade tail wrapping to export click-free looping `.wav`/`.ogg` cues for **Unreal Engine 5**.
- [ ] **🔊 Convolution Reverb (Impulse Responses):** Load real-world `.wav` Impulse Responses (cathedrals, underground tunnels, metallic cisterns) via FFmpeg's `afir` filter for hyper-realistic spatial depth.

### 🔴 Phase 3: Interactive MIDI & Stem Separation *(v2.0)*
- [ ] **🎹 Built-In Interactive Piano-Roll Editor:** Inspect, transpose, delete stray AI notes, or tweak individual note velocities inside the UI before triggering the SFZ render.
- [ ] **✂️ AI Source Separation (Demucs Integration):** Extract isolated piano, guitar, or melody stems from full mixed songs/YouTube tracks before running ByteDance MIDI transcription.
- [ ] **🎼 Scale Quantizer & Dark Mode Remapper:** Automatically snap transcribed notes into unsettling scales (*Phrygian Dominant*, *Harmonic Minor*, *Diminished / Whole-Tone*) to instantly transform any melody into a horror theme.
- [ ] **🔌 Unreal Engine 5 MetaSounds Bridge:** One-click export with structured naming conventions (`SC_`, `SW_`) and JSON metadata ready for direct UE5 Content Browser import.

## 🛠️ Running From Source (Developers)

If you want to modify the code or build the executable yourself:

### 1. Clone & Install Dependencies
```bash
git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
cd YOUR_REPO_NAME
python -m venv venv
venv\Scripts\activate
pip install fastapi uvicorn pywebview python-multipart torch librosa soundfile mido numpy yt-dlp piano-transcription-inference
