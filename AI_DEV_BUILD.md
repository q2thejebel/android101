# AI Dev Build (Offline / Native AI Ready)

This document defines an **AI-native/offline-ready build profile** for an Android ROM.

> Important: To get *real* AI performance, the critical dependency is the **device’s NNAPI / vendor drivers** and correct HAL integration. ROM build-time flags can help, but the underlying runtime support is what makes on-device inference work.

## 1) Your requested feature goals
- Performance-optimized ROM for on-device AI
- Offline usage
- “Android equivalent of Ollama/vLLM” (typically: run a local LLM/inference server + local model management)
- Clear carrier lock requirement (note: carrier lock is often not fully controllable via AOSP/Lineage config)
- Verify a local native model for AI features built in

## 2) Choose the implementation style
Pick the intended approach:
- **ROM-integrated AI service**: include/whitelist an AI runtime daemon + model download/install logic.
- **User-space AI app**: ship an AI management app that runs the local server (with native binaries) or calls into vendor NNAPI.

This scaffold assumes **user-space AI app + native binaries** are added later (because model packaging/licensing differs widely).

## 3) Build-time knobs (general Android/Lineage “AI performance profile”)
Apply these categories during ROM configuration:

### A) Power / performance defaults
- Set default governor/policies to favor performance (balanced-first if battery matters).
- Enable sustained performance where possible.

### B) Memory & scheduling
- Tune LMKD/LMK/low-memory behavior for fewer OOM kills.
- Ensure zram/swap choices don’t harm sustained inference.

### C) Graphics / compute pipeline
- Ensure GPU driver stack is enabled and properly tuned.
- Keep compositor/renderer settings compatible with low-latency inference.

### D) AI runtime enablement
- Ensure NNAPI is present and vendor NNAPI drivers are enabled.
- Confirm required AIDL/HAL services exist for your device.

### E) Offline model management
- Disable reliance on network downloads in “first run”.
- Provide an offline-first path: USB copy / local storage import / local model verification.

## 4) “Verify local native model” checklist
After booting the ROM:

### A) Confirm AI runtime availability
- NNAPI: verify vendor NNAPI services and that `adb shell` can enumerate devices (exact commands vary by Android version).

### B) Run an offline model
- Copy a test model to device storage.
- Run your offline LLM/server equivalent (your chosen native runtime/app).

### C) Validate inference
- Confirm correct output.
- Confirm no unexpected network calls.

## 5) Carrier lock note (must be verified on device)
ROM configuration alone usually cannot guarantee removal of carrier lock.
You should verify carrier lock state post-flash and document results.

## 6) What to implement next (in repo)
Later steps (after device codename/branch are known):
- Add a section: “Which NNAPI/driver blobs and packages to include”
- Add an example offline model verification script (placeholders)
- Add an optional system app/service definition (if you choose ROM-integrated approach)

