# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MinerU is a tool that converts PDFs into machine-readable formats (e.g., markdown, JSON), allowing for easy extraction into any format. The project is structured as a Python package with multiple parsing backends and CLI tools.

## Architecture

### Core Components

- **Backend Systems**: Two main parsing approaches
  - `pipeline`: Traditional computer vision pipeline using OCR, layout detection, and formula recognition
  - `vlm`: Vision-Language Model approach using transformer-based multimodal models
  
- **CLI Tools**: Multiple command-line interfaces
  - `mineru`: Main CLI for PDF conversion
  - `mineru-api`: FastAPI web service  
  - `mineru-gradio`: Gradio web interface
  - `mineru-sglang-server`: SGLang inference server for VLM acceleration
  - `mineru-models-download`: Model management utility

- **Model Components**: Specialized AI models for different tasks
  - Layout detection (DocLayout-YOLO)
  - OCR (PaddleOCR variants converted to PyTorch)
  - Formula recognition (UniMERNet)
  - Table recognition (RapidTable)
  - Reading order detection

### Key Directories

- `mineru/backend/`: Core parsing logic split by backend type
- `mineru/model/`: AI model implementations and wrappers
- `mineru/cli/`: Command-line interfaces and web services
- `mineru/utils/`: Shared utilities for PDF processing, configuration, etc.
- `mineru/data/`: Data I/O abstractions for S3, filesystem, etc.

## Development Commands

### Installation & Setup
```bash
# Install from source with core dependencies
pip install -e .[core]

# Install all dependencies including SGLang acceleration
pip install -e .[all]

# Download required models
mineru-models-download
```

### Testing
```bash
# Install test dependencies first
uv pip install "mineru[test]"

# Run all tests with coverage (note: requires activated virtual environment)
source .venv/bin/activate && pytest

# Run specific E2E test (may take several minutes to download models)
source .venv/bin/activate && pytest tests/unittest/test_e2e.py

# Run coverage analysis
python tests/get_coverage.py
```

### Running Services
```bash
# Basic PDF conversion
mineru -p <input_path> -o <output_path>

# Start web API service
mineru-api

# Start Gradio web interface  
mineru-gradio

# Start SGLang inference server for VLM acceleration
mineru-sglang-server
```

## Configuration

The project uses JSON configuration files for model selection, parsing parameters, and backend settings:

- Configuration templates are in `mineru.template.json`
- Model sources can be switched between HuggingFace and ModelScope via `MINERU_MODEL_SOURCE` environment variable
- Different parsing backends (`pipeline`, `vlm-transformers`, `vlm-sglang`) have different hardware requirements

## Key Development Considerations

### Backend Selection
- `pipeline`: CPU compatible, requires 6GB+ GPU for full acceleration, supports Windows/Linux/macOS
- `vlm-transformers`: GPU required (8GB+ VRAM), Windows/Linux only  
- `vlm-sglang`: GPU required (8GB+ VRAM), Linux only (Windows via WSL2)

### Model Management
- Models are automatically downloaded on first use
- Offline deployment supported via `mineru-models-download`
- Models stored in user's cache directory with automatic updates

### Testing Structure
- E2E tests validate parsing accuracy across different backends
- Content validation includes image captions, table structure, formula recognition, and text similarity
- Coverage excludes certain CLI components and SGLang-specific code

### Performance Considerations
- Batch processing supported for multiple PDFs
- GPU memory optimization implemented for different VRAM configurations
- Progress bars and logging for long-running operations