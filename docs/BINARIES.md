# 📦 Piper Binary Distribution

This document explains how to build and use standalone Piper binaries that don't require Python installation.

Built with modern [uv](https://github.com/astral-sh/uv) package management for fast, reliable builds.

## Standalone Binary
- **Size**: ~42MB
- **Startup**: Fast
- **Compatibility**: Highest
- **Dependencies**: None (fully self-contained)

```bash
# Build
script/build_piper

# Use
./dist/piper --model voice.onnx --output-file output.wav "Hello world"
```

## Building the Binary

```bash
# Setup development environment with uv
script/setup

# Build standalone binary (uses uv environment + PyInstaller)
script/build_piper

# Demo the binary
script/demo_piper
```

## Using Binaries

### Download Voice Models
```bash
# Setup environment (add your Hugging Face token)
cp .env.example .env

# Download voices automatically
script/download_voices          # Download recommended voice
script/download_voices --all    # Download multiple voices
```

### Basic Usage
```bash
# Text to speech
./dist/piper --model voices/en_GB-alan-low.onnx --output-file hello.wav "Hello, world!"

# From file
echo "This is a test." > input.txt
./dist/piper --model voices/en_GB-alan-low.onnx --input-file input.txt --output-file output.wav

# Streaming to stdout
./dist/piper --model voices/en_GB-alan-low.onnx --output-raw "Hello!" | aplay

# Multiple options
./dist/piper \
  --model voices/en_GB-alan-low.onnx \
  --output-file speech.wav \
  --length-scale 1.0 \
  --noise-scale 0.667 \
  --speaker 0 \
  "This is a longer text to synthesize."
```

## Distribution

### GitHub Releases
The `.github/workflows/build-binaries.yml` workflow automatically builds binaries for:
- **Linux**: `piper-linux`
- **macOS**: `piper-macos`
- **Windows**: `piper-windows.exe`
- **Universal**: `piper.pyz` (cross-platform zipapp)

### Manual Distribution
```bash
# After building, distribute the files
tar -czf piper-$(uname -s)-$(uname -m).tar.gz -C dist piper
# or
zip piper-$(uname -s)-$(uname -m).zip dist/piper
```

## Technical Details

### Standalone Binary
- Built with **uv + PyInstaller** for reliable, reproducible builds
- Bundles Python interpreter, all dependencies, and data files
- Includes espeak-ng data and tashkeel models
- Single executable file (~42MB)
- Uses uv's fast dependency resolution and isolated environment

### Benefits Over pip install
- ✅ No Python knowledge required for users
- ✅ No dependency conflicts
- ✅ Consistent versions across environments
- ✅ Easy distribution and deployment
- ✅ Works on systems without pip/internet access

### Voice Model Compatibility
The binary supports the same voice models as the regular Python package:
- ONNX format voice models
- JSON configuration files
- Multi-speaker models
- Custom trained voices

## Troubleshooting

### Binary Size
- The binary includes the full espeak-ng dataset (~15MB)
- Voice models are downloaded separately (recommended)
- Total size is ~42MB which is reasonable for a full TTS system

### Permission Denied
```bash
chmod +x piper  # Make executable on Unix systems
```

This addresses the GitHub issue #56 request for standalone Piper binaries!