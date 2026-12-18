### Hi, I'm Alexandr

I build machine-learning systems and the apps around them. Most of my recent work is about running language models **directly on the device**: private, offline AI assistants for iPhone and Mac, where every token is generated locally.

**Interests:** on-device inference and model compression · LLM agents and tool use · anomaly detection · explainable ML

---

#### Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**LamoMLX**](https://github.com/AlexandrLm/LamoMLX) | Private LLM chat for iOS and macOS on MLX. Streaming generation, tool calling, local memory with embeddings, image and PDF input, and a benchmark that compares six quantizations of the same model (4-bit to BF16) on speed, energy and quality. | Swift, MLX, SwiftUI |
| [**Lamo**](https://github.com/AlexandrLm/Lamo) | Fully on-device AI assistant for iOS with two inference engines (Gemma via LiteRT-LM and Apple Foundation Models), agentic tools, long-term memory and automatic context compression based on real KV-cache usage. | Swift, LiteRT-LM, C++ |
| [**AnomaLens 3.0**](https://github.com/AlexandrLm/AnomaLens3.0) | Multi-level anomaly detection for e-commerce data: a variational autoencoder, graph and time-series detectors combined into one weighted score, with SHAP attributions and LLM-written explanations. | PyTorch, scikit-learn, NetworkX, FastAPI, React |
| [**Rune**](https://github.com/AlexandrLm/AiReader) | iOS reader for foreign-language books with context-aware AI translation that keeps the author's style, built on a custom CoreText / TextKit 2 rendering engine. | Swift, SwiftData, TextKit 2 |
| [**EvolveAI**](https://github.com/AlexandrLm/Malter) | Conversational AI Telegram bot with long-term memory, a relationship model that adapts the bot's tone, voice replies and image understanding. Bot, API, PostgreSQL and Redis run as separate services with JWT auth, rate limiting, circuit breakers and Prometheus metrics. | Python, FastAPI, Gemini API, PostgreSQL, Redis, Docker |
| [**testSim**](https://github.com/AlexandrLm/testSim) | Online-store simulator that generates normal and anomalous user behavior to test the AnomaLens detectors. | React, Node.js |

---

#### Tools

**Languages:** Python · Swift · TypeScript · C++ · Kotlin · Java · C#
**ML:** PyTorch · scikit-learn · MLX · LiteRT · Hugging Face · SHAP · NetworkX · pandas
**LLM apps:** RAG · tool calling · embeddings and vector search · Ollama
**Apps and backend:** SwiftUI · FastAPI · React · SQLAlchemy · Docker
