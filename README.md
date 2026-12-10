<div align="center">

# 🎹🩸 AI Transcription & Horror Sound Studio
### **AI Audio-to-MIDI Engine • 24-Bit SFZ Synthesizer • Dark Sound Design Suite**

![Status](https://img.shields.io/badge/Release-Portable%20v1.0-crimson?style=for-the-badge)
![AI Engine](https://img.shields.io/badge/AI-PyTorch%20CUDA%20%2F%20CPU-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Audio](https://img.shields.io/badge/Output-24--Bit%20WAV%20%2F%20OGG-009688?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white)

**Turn any YouTube link, audio track, or MIDI file into dark, atmospheric, game-ready 24-bit WAV & OGG soundscapes in seconds.**

<a href="https://drive.google.com/file/d/1ZZ_svg5DTGICmTC2zBWNCgLr-YUn6l_w/view?usp=sharing" target="_blank" rel="noopener noreferrer">⬇️ Download Portable <code>.zip</code> (Google Drive)</a> • [✨ Features](#-key-features) • [🎛️ How to Use](#️-quick-start-guide) • [🚀 Roadmap](#-future-updates--roadmap)

</div>

---

## 🔥 Overview

**AI Transcription & Horror Sound Studio** is a standalone, portable desktop audio workstation built for indie game developers, sound designers, and composers. It combines ByteDance's neural piano transcription model with the **sfizz** SFZ sample engine and an automated **FFmpeg** dark post-processing chain inside a sleek, DAW-inspired studio interface.

Whether you are crafting eerie psychological horror ambience for **Unreal Engine 5**, re-voicing melodies through realistic SFZ instruments, or humanizing robotic MIDI tracks, everything runs **100% locally and offline** on your machine—no installation required.

---

## 📦 Portable Download (Plug & Play)

Everything is pre-packaged inside the archive (AI model, SFZ soundbanks, `sfizz` engine, and `FFmpeg`). No Python, CUDA toolkit, or setup is needed!

1. 👉 <a href="https://drive.google.com/file/d/1ZZ_svg5DTGICmTC2zBWNCgLr-YUn6l_w/view?usp=sharing" target="_blank" rel="noopener noreferrer"><strong>Download Portable <code>.zip</code> via Google Drive</strong></a>
2. Extract the `.zip` archive to any user folder on your PC (e.g., `Desktop` or `D:\AudioStudio` — *avoid `C:\Program Files` so the app can write rendered audio to its `downloads` folder*).
3. Open the extracted folder and double-click **`app.exe`**.

> **⚡ Hardware Compatibility:**  
> - **NVIDIA GPU (CUDA):** Transcribes audio to MIDI in ~3–5 seconds.  
> - **No NVIDIA GPU (AMD / Intel):** Automatically switches to **CPU mode** (~20–45 seconds per track) with zero configuration.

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
- 🌊 **Interactive Waveform Dock:** Instant audio preview via **WaveSurfer.js** with live terminal console logs.

---

## 🎛️ Quick Start Guide

1. **Choose Input Source:** Select **YouTube URL**, **Audio**, or **MIDI** in the top-left module.
2. **Select Instrument:** Pick **Grand Piano**, **Electric Guitar**, or **Acoustic Guitar** (adjust Tone, Vibrato, and Palm Mute sliders for guitar).
3. **Configure FX Chain:** Toggle **MIDI Humanizer**, **Dark Pitch-Down**, **Cavernous Reverb**, or **Extra `.OGG` Export**.
4. **Render:** Click **RENDER WAV**. Once complete, preview the waveform at the bottom or grab your `.wav` / `.ogg` / `.mid` files from the **`downloads/`** folder inside the app directory.

---

## 🚀 Future Updates & Roadmap

Planned upgrades and milestones to evolve **AI Transcription & Horror Sound Studio** into a complete indie game audio workstation:

### 🟢 Phase 1: Workflow & Batch Automation *(v1.1)*
- [ ] **📂 Batch Folder Processing:** Drag-and-drop an entire directory of audio (`.wav`/`.mp3`) or `.mid` files to transcribe, humanize, and render complete horror ambience packs unattended.
- [ ] **⚡ Dynamic Hardware Badge & Auto-Tuning:** Live detection in the top status bar showing `CUDA (GPU)` vs. `CPU` mode, automatically adjusting workers for optimal speed on any machine.
- [ ] **💾 Custom FX Preset Manager:** Save, load, and share custom JSON sound-design presets (e.g., *Abandoned Asylum*, *Subterranean Drone*, *Music Box Nightmare*) storing SFZ CC values and FFmpeg chain settings.
- [ ] **🪟 Responsive Window & Quick Folder Access:** Auto-scaling layout with persistent user window size and one-click `Open Output Folder` button directly on the transport bar.

### 🟡 Phase 2: Multi-Instrument Synthesis & DSP *(v1.2)*
- [ ] **🎛️ A/B Dual-Instrument Stem Layering:** Render a single MIDI performance simultaneously through two engines (e.g., *Salamander Grand Piano* + *Shinyguitar Drone*) and blend them via a real-time Balance/Crossfade fader.
- [ ] **🎸 Custom `.sfz` Bank Loader:** Browse and load any third-party SFZ library (orchestral strings, dark choirs, analog synths, bowed metal) with automatic sample path resolution.
- [ ] **🔁 Seamless Game-Loop Generator:** Automated zero-crossing detection and equal-power crossfade tail wrapping to export click-free looping `.wav`/`.ogg` cues for **Unreal Engine 5**.
- [ ] **🔊 Convolution Reverb (Impulse Responses):** Load real-world `.wav` Impulse Responses (cathedrals, underground tunnels, metallic cisterns) for hyper-realistic spatial depth.

### 🔴 Phase 3: Interactive MIDI & Stem Separation *(v2.0)*
- [ ] **🎹 Built-In Interactive Piano-Roll Editor:** Inspect, transpose, delete stray AI notes, or tweak individual note velocities inside the UI before triggering the SFZ render.
- [ ] **✂️ AI Source Separation (Demucs Integration):** Extract isolated piano, guitar, or melody stems from full mixed songs/YouTube tracks before running ByteDance MIDI transcription.
- [ ] **🎼 Scale Quantizer & Dark Mode Remapper:** Automatically snap transcribed notes into unsettling scales (*Phrygian Dominant*, *Harmonic Minor*, *Diminished / Whole-Tone*) to instantly transform any melody into a horror theme.
- [ ] **🔌 Unreal Engine 5 MetaSounds Bridge:** One-click export with structured naming conventions (`SC_`, `SW_`) and JSON metadata ready for direct UE5 Content Browser import.

---

## 📜 Credits & Acknowledgments

- **ByteDance** — *High-Resolution Piano Transcription with Pedals by Regressing Onset and Offset Times*
- **SFZ Tools (`sfizz`)** — Open-source SFZ sampler engine
- **Alexander Holm** — *Salamander Grand Piano V3*
- **Karoryfer Samples** — *Shinyguitar SFZ*

---

<div align="center">
  <sub>Built with 🖤 for Dark Sound Design & Indie Game Development.</sub>
</div>
