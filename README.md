# Hi, I'm Luchezar 👋

**Aspiring AI Engineer.** I build end-to-end ML and LLM systems: from data and training to evaluation, deployment and monitoring. Currently completing the **IBM AI Engineering Professional Certificate** (Coursera).

- 🔭 Focus: LLM applications (RAG, agents, fine-tuning, evaluation), computer vision, MLOps
- 🧰 Python · PyTorch · TensorFlow/Keras · scikit-learn · Hugging Face · Claude API · FastAPI · Docker · MLflow · GitHub Actions

## Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [**tool-use-agent**](https://github.com/LuchezarRadenkov/tool-use-agent) | Hand-written agent loop on the Claude API with guardrails, tracing, cost tracking, evals and an MCP server | Anthropic SDK, Gradio, MCP |
| [**rag-course-assistant**](https://github.com/LuchezarRadenkov/rag-course-assistant) | RAG over my course notes: chunking, e5 embeddings, FAISS, BM25, hybrid RRF, citations, Hit@k / MRR eval | FAISS, sentence-transformers, Claude / Qwen |
| [**llm-eval-bulgarian**](https://github.com/LuchezarRadenkov/llm-eval-bulgarian) | Quality vs cost vs latency of LLMs on Bulgarian tasks, LLM-as-judge, bootstrap CIs, Pareto front | Anthropic SDK, transformers, pandas |
| [**qlora-bulgarian-sentiment**](https://github.com/LuchezarRadenkov/qlora-bulgarian-sentiment) | QLoRA fine-tuning of Qwen2.5-1.5B on a free T4 vs TF-IDF and few-shot baselines | PyTorch, PEFT, bitsandbytes |
| [**weather-mlops-pipeline**](https://github.com/LuchezarRadenkov/weather-mlops-pipeline) | Ingest → validate → drift → retrain → champion/challenger promotion, scheduled in CI | MLflow, scikit-learn, FastAPI, GitHub Actions |
| [**yolo-vehicle-counting**](https://github.com/LuchezarRadenkov/yolo-vehicle-counting) | YOLO26 + ByteTrack vehicle counting, KITTI fine-tuning, hand-written IoU/NMS/mAP, ONNX export | Ultralytics, PyTorch, ONNX Runtime |
| [**plant-disease-api**](https://github.com/LuchezarRadenkov/plant-disease-api) | Image classifier served as a tested, Dockerised REST API with CI | FastAPI, Docker, TensorFlow |
| [**plant-disease-classifier**](https://github.com/LuchezarRadenkov/plant-disease-classifier) | Transfer learning (EfficientNetB0), two-stage fine-tuning, Grad-CAM | TensorFlow/Keras |
| [**bg-weather-forecast**](https://github.com/LuchezarRadenkov/bg-weather-forecast) | Time-series ML for 8 Bulgarian cities: baselines, tuned sklearn models, LSTM and Transformer | scikit-learn, Keras |

## How the projects connect

```
bg-weather-forecast ──► weather-mlops-pipeline          (notebook → self-maintaining system)
plant-disease-classifier ──► plant-disease-api          (model → service)
rag-course-assistant ──► tool-use-agent                 (retrieval → agentic retrieval as a tool)
qlora-bulgarian-sentiment ──► llm-eval-bulgarian        (train a model → measure models properly)
```

## Learning path

- ✅ Machine Learning with Python · ✅ Deep Learning & Neural Networks with Keras
- 🔄 Deep Learning with Keras & TensorFlow · ⏳ PyTorch · ⏳ Generative AI & LLMs · ⏳ Capstone
