> **Note:** The work-related repositories on this profile are short, self-contained examples of the kind of work
> I do in the private repositories of the companies I have worked for. They contain no proprietary
> code, data or models.

# Hi, I'm Sam 👋

Machine learning engineer and technical lead with a PhD in Physics. I build AI systems end to end:
**computer vision, LLMs and generative models**, from data pipelines and training to production
services, **MLOps** and the infrastructure around them.

## Showcase

| Area | Repository | In one line |
|---|---|---|
| MLOps & serving | [ray-serve-mlops-platform](https://github.com/SamElOcurrente/ray-serve-mlops-platform) | MLflow registry → Ray Serve with hot reconfiguration, inference tracking, Prometheus + Grafana, Traefik, Locust |
| Deep learning | [image-sequence-recognition-ctc](https://github.com/SamElOcurrente/image-sequence-recognition-ctc) | CNN + BiLSTM + CTC in PyTorch Lightning, Hydra, MLflow, Optuna, beam search |
| Computer vision | [detectron2-custom-head](https://github.com/SamElOcurrente/detectron2-custom-head) | New ROI heads and losses registered inside Detectron2, XML → COCO |
| LLMs | [vlm-structured-extraction](https://github.com/SamElOcurrente/vlm-structured-extraction) | Vision-language model on vLLM with constrained decoding, validation and repair loop |
| Representation learning | [dinov2-representative-sampling](https://github.com/SamElOcurrente/dinov2-representative-sampling) | DINOv2 embeddings + GPU clustering to choose what to label |
| Generative AI | [lora-diffusion-image-editing](https://github.com/SamElOcurrente/lora-diffusion-image-editing) | LoRA fine-tuning of an image-editing diffusion model for synthetic data |
| Microservices | [event-driven-image-microservices](https://github.com/SamElOcurrente/event-driven-image-microservices) | S3 events → QC → conversion → stats → thumbnails, FastAPI + MinIO + Postgres |
| Full stack | [analytics-dashboard-llm-assistant](https://github.com/SamElOcurrente/analytics-dashboard-llm-assistant) | FastAPI + Polars + React/TS, tool-calling LLM assistant, PDF export, Keycloak |
| Statistics | [model-confidence-calibration](https://github.com/SamElOcurrente/model-confidence-calibration) | ECE, reliability diagrams, Platt / beta / isotonic / temperature calibration |
| Classification | [multimodal-classification-clip](https://github.com/SamElOcurrente/multimodal-classification-clip) | CLIP zero-shot and linear probe vs TF-IDF + MLP, late fusion |
| Rust | [edit-distance-rs](https://github.com/SamElOcurrente/edit-distance-rs) | Alignment and CER/WER in Rust, parallel, CLI + PyO3 bindings |
| Infrastructure | [selfhosted-registry-stack](https://github.com/SamElOcurrente/selfhosted-registry-stack) | zot registry on S3 + Redis, nginx, certbot with Cloudflare DNS |
| Agentic tooling | [claude-code-docs-bot](https://github.com/SamElOcurrente/claude-code-docs-bot) | Claude Code headless + custom MCP server, subagent and hooks behind a Telegram bot |

## Personal projects

| Area | Repository | In one line |
|---|---|---|
| Audio & real-time DSP | [audio_visualizer](https://github.com/SamElOcurrente/audio_visualizer) | Dual-channel audio monitor for Eurorack modular synthesizers: triggered oscilloscope, FFT and ΔFFT with peak hold, envelope follower and an autocorrelation tuner, with a threaded audio engine and a cross-platform Tk desktop app |

## How the work examples fit together

```mermaid
flowchart LR
    I[event-driven-image-microservices] --> R[dinov2-representative-sampling]
    R -->|what to label| T[image-sequence-recognition-ctc<br/>detectron2-custom-head<br/>multimodal-classification-clip]
    G[lora-diffusion-image-editing] -->|synthetic data| T
    T -->|MLflow models| S[ray-serve-mlops-platform]
    T --> E[edit-distance-rs<br/>model-confidence-calibration]
    S --> A[analytics-dashboard-llm-assistant]
    V[vlm-structured-extraction] --> A
    X[selfhosted-registry-stack] -.->|images| S
```

## Toolbox

Python · PyTorch · Lightning · Hugging Face (Transformers, Diffusers, PEFT) · Detectron2 ·
scikit-learn · RAPIDS · vLLM · Ray Serve · MLflow · FastAPI · Polars · PostgreSQL · MinIO/S3 ·
Docker · Prometheus · Grafana · Traefik · nginx · Keycloak · React · TypeScript · Rust · C++ ·
GitHub Actions · Claude Code & MCP · real-time audio and signal processing (NumPy, SciPy,
sounddevice) · desktop GUIs (Tkinter, Qt)
