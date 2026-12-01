# Ollama Models & Tuning

## Pre-defined Vision Models
| Model | Approx. Size | Best For |
| :--- | :--- | :--- |
| `qwen3-vl:2b` | ~1.9 GB | Fast on CPU / iGPU; basic phase & room tagging |
| `qwen3-vl:4b` | ~3.3 GB | Balanced speed & detail (4–6 GB VRAM or CPU) |
| `minicpm-v` | ~5.5 GB | Fast; strong at reading labels/text on materials & tools |
| `qwen3-vl:8b` | ~6.1 GB | Sharp tool, material, and surface recognition (8 GB+ VRAM) |
| `llama3.2-vision:11b` | ~7.8 GB | Strong general-purpose vision (8–12 GB VRAM) |
| `gemma3:12b` | ~8.1 GB | Mid-size balance between 8B and 27B (12–16 GB VRAM) |
| `mistral-small3.1:24b` | ~15 GB | Strong vision + structured JSON output (24 GB VRAM) |
| `gemma3:27b` | ~17 GB | High-detail architectural & construction captions (24 GB+ VRAM) |
| `qwen3-vl:32b` | ~20 GB | Maximum visual detail & reasoning (24 GB+ VRAM) |

Any other model installed on your Ollama server is also listed dynamically in Settings (and refreshed whenever **Ollama URL** changes). Missing models are auto-pulled on **Analyze**.

## Tuning Parameters
- **Workers (`ANALYZE_WORKERS`, default `2`):** Concurrent analysis threads. Match `OLLAMA_NUM_PARALLEL` on your server.
- **Max Dim (`MAX_IMAGE_DIM`, default `1024`):** Max width/height in pixels before base64-encoding for Ollama.
- **Temp (`OLLAMA_TEMPERATURE`, default `0.1`):** Lower values keep JSON phase/room tags deterministic.
