# Nghiêm Nhật Minh

**AI/ML Engineer · Applied AI · LLM Systems · Computer Vision**

Ho Chi Minh City, Vietnam · Robotics & Artificial Intelligence, University of Economics Ho Chi Minh City (UEH)

[LinkedIn](https://www.linkedin.com/in/nnminh115/) · [Email](mailto:nhatminhvcst115@gmail.com) · [GitHub](https://github.com/nhatminh-115)

---

## About

I build and deploy AI/ML systems across LLM applications, computer vision, and data-driven monitoring. My work focuses on model development, evaluation, inference optimization, backend integration, and making systems reliable beyond a successful demo.

I am particularly interested in applied AI engineering: turning research and model capabilities into measurable, maintainable software.

## Selected Projects

### Kuractus — Personal AI Workspace & Agent Runtime | [GitHub](https://github.com/nhatminh-115/Kuractus)

*Personal AI Workspace | Stateful Agent Runtime*

Designed and developed a desktop AI workspace that transforms natural-language requests into structured, multi-step workflows, combining LLM reasoning, governed tool execution, and persistent workspace operations.

- **Agent Execution:** Engineered a stateful orchestration runtime that coordinates model invocations, tool execution, and multi-step task progression, with checkpoint-based state persistence to support execution continuity and recovery.
- **Execution Governance:** Designed an approval-driven tool execution model with explicit permission boundaries, workspace isolation, and local-only privacy enforcement, balancing agent autonomy with user control.
- **Context & Observability:** Built context compilation and execution-tracing mechanisms to make agent decisions, runtime operations, and task progression inspectable rather than treating the agent as a black-box chatbot.
- **AI Workspace:** Integrated model-provider routing, specialist workflows, academic research, web retrieval, automations, and artifact generation into a unified environment for information retrieval, analysis, and structured deliverables.

### [ReframeBot](https://github.com/nhatminh-115/ReframeBot) — LLM Fine-tuning, Inference & Safety

A local LLM application built around fine-tuning, efficient inference, retrieval, and safety evaluation.

- Fine-tuned Llama 3.1 8B with LoRA-based SFT and DPO, followed by AWQ 4-bit quantization.
- Deployed a Dockerized vLLM and FastAPI inference stack with PagedAttention, continuous batching, and SSE streaming.
- Implemented a DistilBERT guardrail router for CBT, crisis, and out-of-scope inputs, including explicit crisis-signal handling.
- Evaluated retrieval quality with RAGAS and traced application behavior with LangSmith.

### [SentinelVision](https://github.com/nhatminh-115/SentinelVision) — Real-time PPE Compliance Monitoring

A multi-camera computer-vision pipeline for detecting, tracking, and classifying PPE compliance.

- Combined YOLO detection, Weighted Boxes Fusion, ByteTrack, and temporal smoothing for multi-person tracking.
- Used a dual-path classifier: EfficientNetV2-B0 ONNX for small person boxes and SigLIP SO400M ONNX FP16 for larger boxes.
- Reached **7.46 ms CPU latency** with **F1 = 0.92** on the EfficientNet route; SigLIP ONNX FP16 achieved **3.2× GPU speedup** over its PyTorch FP32 baseline.
- Built a human-in-the-loop MLOps workflow with versioned labels, disagreement monitoring, gated EC2 Spot retraining, and MLflow/DagsHub artifact tracking.

### [UEH Campus Digital Twin](https://github.com/nhatminh-115/IoT-DigitalTwin-Backend) — Environmental Monitoring & ML Backend

An operational campus environmental-monitoring system combining sensor data, ML services, and user-facing applications.

- Built sensor ingestion, normalization, and deterministic data-quality checks for flatlines, outliers, and missing values.
- Developed multivariate LSTM forecasting, rolling error diagnostics, and Monte Carlo Dropout uncertainty estimates.
- Integrated an autoencoder anomaly detector with feature-level attribution.
- Connected the ML services to FastAPI, a Unity 3D client, Streamlit monitoring, and a Telegram assistant powered by Groq Llama 3.3 70B.

### [Patch-Content Fungibility (PCF)](https://github.com/nhatminh-115/Patch-Content-Fungibility) — Vision Transformer Research

A mechanistic study of how replaceable late-layer patch representations are under fixed token positions, sequence length, and model weights.

- Investigated feature geometry, token diversity, directional sensitivity, and functional transmission across four pretrained ViT families.
- Designed controlled patch-activation interventions to study when late-layer patch content can be replaced by class-agnostic alternatives.
- Evaluated operator-aware token compression as a bounded application of the mechanistic findings.

## Technical Skills

- **Programming:** Python, C++, SQL
- **ML Frameworks & Runtime:** PyTorch, TensorFlow, Transformers, ONNX Runtime
- **LLM Engineering:** PEFT/LoRA, TRL (SFT/DPO), AWQ, vLLM, ChromaDB, LangGraph, RAGAS, LangSmith
- **Computer Vision:** YOLO, EfficientNetV2, SigLIP, ByteTrack, WBF, OpenCV
- **Backend & APIs:** FastAPI, REST APIs, OpenAI-compatible APIs, SSE, asynchronous processing, background processing
- **Agent Systems:** LangGraph orchestration, MCP, context engineering, durable execution, tool governance, execution observability
- **Data & Databases:** PostgreSQL, Supabase, data ingestion, data validation, data-quality pipelines
- **MLOps & Cloud:** AWS EC2/S3, Docker, Terraform, GitHub Actions, CI/CD, MLflow, DagsHub, model monitoring, drift detection, automated retraining

## Education

**B.Eng. in Robotics and Artificial Intelligence** — University of Economics Ho Chi Minh City (UEH)  
Expected graduation: **March 2027** · GPA: **3.65/4.00** · TOEIC Listening & Reading: **985/990**

## Certifications

- Deep Learning Specialization — DeepLearning.AI
- MLOps Specialization — Duke University
- NLP & LLMs — UEH

---

*Interested in AI/ML engineering roles across applied AI, LLM systems, and computer vision.*
