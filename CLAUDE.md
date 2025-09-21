# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**Repository**: https://github.com/OHF-Voice/piper1-gpl

## Modern Development with uv

This project uses [uv](https://github.com/astral-sh/uv) as the modern Python package manager and project manager. uv provides:
- ✅ **Fast dependency resolution** (10-100x faster than pip)
- ✅ **Lockfile support** for reproducible builds
- ✅ **Virtual environment management**
- ✅ **Tool isolation** with `uvx` for build tools
- ✅ **Modern pyproject.toml** configuration

## Commands

### Development Setup
```bash
# Quick setup with uv (recommended)
script/setup

# Or manual setup:
uv sync --extra dev                                    # Install dependencies with uv
uv run python -m pip install --no-build-isolation -e . # Build C extension
```

### Common Development Commands
```bash
# Run tests
script/test
# or: uv run pytest tests/

# Format code
script/format
# Runs: ruff format + ruff fix on src/piper/ and tests/

# Lint code
script/lint
# Runs: ruff format check, ruff check, mypy

# Run Piper CLI
script/run --help
# or: uv run piper --help

# Run HTTP server
script/run_http_server
# or: uv run python -m piper.http_server

# Build wheel packages
uv build

# Install additional extras
uv sync --extra train    # For training
uv sync --extra http     # For HTTP server
uv sync --extra alignment # For alignment tools
```

### Building Standalone Binaries
```bash
# Build standalone Piper binary (uses uv environment + PyInstaller)
script/build_piper

# Demo the built binary
script/demo_piper
```

### Testing with Voice Models
```bash
# Setup environment (copy .env.example to .env and add your HF_TOKEN)
cp .env.example .env
# Edit .env and add your Hugging Face token

# Download voice models
script/download_voices          # Download recommended voice
script/download_voices --all    # Download multiple voices

# Demo the binary with downloaded voices
script/demo_piper

# Test synthesis manually
uv run piper --model voices/en_GB-alan-medium.onnx --output-file test.wav "Hello world!"
```

## Architecture

### Core Components

**PiperVoice** (`src/piper/voice.py`): Main synthesis engine that loads ONNX models and generates audio. Handles phonemization via espeak-ng, converts text to phoneme IDs, runs neural synthesis, and outputs AudioChunk objects.

**espeak-ng Integration**: Embedded via custom C bridge (`src/piper/espeakbridge.c`) using Python's stable ABI. The `EspeakPhonemizer` class wraps phoneme generation with punctuation terminators crucial for voice model training.

**ONNX Runtime**: Neural synthesis uses ONNX models for text-to-speech generation. Models expect phoneme ID sequences and output raw audio samples.

**Configuration System** (`src/piper/config.py`):
- `PiperConfig`: Voice model settings (sample rate, phoneme mapping, speaker info)
- `SynthesisConfig`: Runtime parameters (speaker ID, length/noise scales, volume)

### Build System

**CMake + scikit-build**: Builds the espeak-ng C++ library and Python bridge module. CMake downloads and compiles espeak-ng as an external project, then links it statically into the `espeakbridge` Python module.

**Python Package**: Uses scikit-build-core for packaging. Includes espeak-ng data files, ONNX models for Arabic diacritization (tashkeel), and type stubs.

### Directory Structure

- `src/piper/`: Main Python package
  - `voice.py`: Core synthesis engine
  - `phonemize_espeak.py`: espeak-ng Python wrapper
  - `config.py`: Configuration classes
  - `tashkeel/`: Arabic text processing
  - `train/`: Voice training utilities
- `libpiper/`: C++ API for embedding Piper
- `script/`: Development and build scripts
- `docs/`: API documentation and guides
- `tests/`: Test suite

### Audio Pipeline

1. **Text Input**: Raw text or file input
2. **Phonemization**: espeak-ng converts text to phonemes with punctuation markers
3. **ID Mapping**: Phonemes converted to integer IDs via voice-specific mapping
4. **Neural Synthesis**: ONNX model generates audio samples from phoneme IDs
5. **Post-processing**: Audio normalization, volume adjustment, sentence silence
6. **Output**: WAV file, raw audio stream, or direct playback

### Training Architecture

Located in `src/piper/train/`, implements VITS (Variational Inference with adversarial learning for end-to-end Text-to-Speech) architecture using PyTorch Lightning. Supports multi-speaker models and phoneme alignment generation.