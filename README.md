### Manan Chothani

3rd-year CSE @ VIT Chennai | Building local-first AI systems, real-time audio/vision pipelines & Linux-native apps on constrained hardware (4 GB VRAM).  
**Open to Summer 2027 AI/ML & SWE internships** · [Email](mailto:MananChothani12@outlook.com) · [LinkedIn](https://www.linkedin.com/in/manan-chothani)

| Project | Problem | Core Stack | Key Metric / Constraint | Status |
| :--- | :--- | :--- | :--- | :--- |
| **[scaletoyou](https://github.com/mananchothani2006/scaletoyou)** | Practice any song in your natural vocal range without pitch-shifting audio artifacts | Python, FastAPI, React 19, TypeScript, PyTorch (`htdemucs`), Web Audio API | `<20 ms` Web Audio YIN tracking · 60fps Canvas HUD · SHA-256 stem cache | Active (CI ✓) |
| **[local-voice-agent](https://github.com/mananchothani2006/local-voice-agent)** | Offline desktop voice & CLI OS control without cloud APIs or raw shell risk | Python, Ollama (`ibm/granite4`), Kokoro-ONNX, PipeWire, Linux | 4 GB VRAM GPU handoff (`keep_alive: 0`) · CPU-only TTS · Allowlisted JSON tools | Complete (CI ✓) |
| **[wake_word_arch](https://github.com/mananchothani2006/wake_word_arch)** | Real-time custom wake-word (`"arch"`) detection rejecting phonetic trap words | Python, PyTorch, `torchaudio`, `sounddevice` | `158,626` params · `0.9716` test ROC-AUC · `3.98 ms` CPU chunk latency | Complete (CI ✓) |
| **[Oil-Spill-Detection](https://github.com/mananchothani2006/Oil-Spill-Detection)** | Pixel-level marine oil spill segmentation vs. look-alikes in satellite SAR (LEAP-Net) | Python, PyTorch, `DeepLabV3+`, `EfficientNetV2-S`, CBA-Loss | `70.36%` test mIoU · `58.77%` Oil IoU · `20.67M` params (`79.74 MB`) | Complete (Paper + `src/`) |
| **[levelup](https://github.com/mananchothani2006/levelup)** | Local-first, keyboard-driven RPG focus tracker, audio mixer & CLI for Linux | C++17, Qt 6 Quick / QML, SQLite, Linux (`PKGBUILD`) | Single native binary · 5 C++ modules + 7 QML views · 95 headless QtTests | v1.0 (CI ✓) |
| **[slidejump](https://github.com/mananchothani2006/slidejump)** | 100% local, zero-LLM semantic page-jumper for dense PDFs & PPTXs on Linux | Python, SQLite (`FTS5` + `sqlite-vec`), `fastembed`, `FlashRank` ONNX | 2-stage hybrid IR + cross-encoder · `0.860` MRR / `100%` R@5 · CPU-only | Active (CI ✓) |
