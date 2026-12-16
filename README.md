# Sahil Sharan

**AI/ML Engineer · GeoAI Developer**

I build Python applications that use language models to answer questions and machine learning to map land cover. My work focuses on how to evaluate each step, from finding evidence for an answer to testing a classifier on locations it hasn't seen.

## Featured projects

| Project | Problem | Core technologies | Technical highlight |
| --- | --- | --- | --- |
| [AI Customer Support Agent](https://github.com/sahilsharan12/ai-customer-support-agent) | Answer policy questions and handle order requests with human oversight | FastAPI, LangGraph, Ollama, SQLite | Tool calls are bounded and validated. The intent classifier recorded 98.85% accuracy and 98.74% macro F1 on 3,642 held-out examples. These scores cover intent prediction only. |
| [RAGLab Evaluation Framework](https://github.com/sahilsharan12/raglab-evaluation-framework) | Compare evidence retrieval and response time | FAISS, BM25, Ollama, MLflow | [326 held-out runs](https://github.com/sahilsharan12/raglab-evaluation-framework/blob/main/docs/TASK010B_HELD_OUT_RESULTS.md) across two architectures include RAGBench. Excluding RAGBench, Dense averaged 0.927 evidence-group Recall@3 across GeoAI, SQuAD 2.0 and HotpotQA, with 2.172 s query P95. |
| [Pune land cover mapping](https://github.com/sahilsharan12/Land_use_Land_cover_Classification_using_Machine_Learning) | Classify land cover from satellite imagery and terrain | Earth Engine, Rasterio, GeoPandas, scikit-learn | A random forest uses a 5 km spatial block split and writes GeoTIFF tiles. Spatial validation results are pending. |

## Technical focus

- **Programming and APIs** — Python, JavaScript, FastAPI and SQLite
- **Machine learning** — TF-IDF, logistic regression and random forests
- **Generative and agentic AI** — LangGraph workflows, Qwen through Ollama, policy retrieval and human escalation
- **GeoAI and remote sensing** — Sentinel-2 image classification, spectral indices, raster alignment and spatial validation
- **Evaluation and experiment tracking** — Retrieval recall, citation checks, abstention, latency, MLflow and DVC
- **MLOps and LLMOps** — Docker Compose, GitHub Actions and Prometheus configuration

## Contact

[GitHub](https://github.com/sahilsharan12) · [LinkedIn](https://linkedin.com/in/sahil-sharan7101) · [sahilsharan7101@gmail.com](mailto:sahilsharan7101@gmail.com)
