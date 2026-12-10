# Morphic

Cross-platform desktop studio for AI portrait and video workflows (macOS Apple Silicon and Windows 64-bit).

Download the latest release here: https://github.com/aaronvstory/morphic-releases/releases/latest

## macOS install (Apple Silicon M1 / M2 / M3 / M4)

1. Download `Morphic-<version>-mac-arm64.dmg` from the latest release.
2. Open the DMG and drag **Morphic** into **Applications**.
3. This build is unsigned / ad-hoc signed. If macOS Gatekeeper blocks the first launch:
   - Open **System Settings -> Privacy & Security**, scroll down, and click **Open Anyway**, **or**
   - Run this once in Terminal:
     ```bash
     xattr -dr com.apple.quarantine /Applications/Morphic.app
     ```

## Windows install (64-bit x64)

1. Download `Morphic-<version>-win-x64.exe` (or the portable `Morphic-<version>-win-x64.zip`) from the latest release.
2. Run the installer. If Windows SmartScreen appears, click **More info -> Run anyway**.

## First launch

- Click **Install engine automatically** inside Morphic to set up its self-contained Python 3.11 + PyTorch runtime (auto-detects Apple Silicon MPS, NVIDIA CUDA, or CPU). No terminal required.
- `uv`, `ffmpeg`, `ffprobe`, `rPPG` (OG + v6), `Oldcam`, `DeAI`, and the MediaPipe face landmarker are bundled.
- Add your API keys in **Settings -> API Keys** (or import a shared settings bundle).

## Auto-updates

Morphic checks this release feed automatically and installs updates in-app with SHA-256 verification against `SHA256SUMS.txt`.
