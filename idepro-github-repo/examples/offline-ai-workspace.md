# Walkthrough 2: Offline-First AI Workspace Assistant (Software + AI)

## Phase 1: Discovery & Strategy
* **Target Audience:** Privacy-sensitive legal, healthcare, and software engineering teams working with confidential documents and repositories.
* **Business Model:** Freemium Desktop App — Free local-only tier (bring-your-own hardware), Pro tier ($19/mo) adding encrypted multi-device sync, shared team RAG indexes, and optional zero-data-retention cloud escalation for heavy reasoning tasks.

## Phase 2: System Architecture & Unit Economics
* **Local Inference Runtime:** `llama.cpp` / Ollama quantized GGUF models (8B–14B) with Metal/CUDA acceleration.
* **Offline Retrieval Pipeline:** Hybrid lexical (BM25) + dense vector index (`LanceDB` / `Qdrant`) with page-level citation highlights.
* **Margin Math:** $0 marginal token cost on the free local tier; ~$1.80/user/mo average cloud escalation spend on the $19/mo Pro tier (>90% gross margin).

## Phase 5–7: QA & Launch
* **QA Focus:** Memory OOM safeguards on 8GB/16GB laptops, prompt-injection sanitization for untrusted documents, and cryptographically signed auto-updates.
