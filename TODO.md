# PersonalMind — Write It Yourself

Reference code is at: /Users/barshatfg/ai-agent/
Your new code goes here: /Users/barshatfg/personalmind/

Rule: Try to write each file yourself first.
      Only peek at reference if truly stuck.
      Never copy-paste — always type it out.

---

## Week 1 — Foundation

- [ ] Day 1: personalmind/config.py
      What: Settings class using pydantic-settings
      Study: https://docs.pydantic.dev/latest/concepts/pydantic_settings/
      Reference: /Users/barshatfg/ai-agent/personalmind/config.py

- [ ] Day 2: personalmind/memory/vector_store.py
      What: ChromaDB wrapper — add, query, delete documents
      Study: https://docs.trychroma.com/getting-started
      Reference: /Users/barshatfg/ai-agent/personalmind/memory/vector_store.py

- [ ] Day 3: personalmind/ingestion/embedder.py
      What: Send text to Ollama nomic-embed-text, get 768 numbers back
      Study: https://ollama.com/library/nomic-embed-text
      Reference: /Users/barshatfg/ai-agent/personalmind/ingestion/embedder.py

- [ ] Day 4: personalmind/ingestion/chunker.py
      What: Split long text into 512-word pieces with 64-word overlap
      Study: re module docs — https://docs.python.org/3/library/re.html
      Reference: /Users/barshatfg/ai-agent/personalmind/ingestion/chunker.py

- [ ] Day 5: personalmind/ingestion/loaders/ (text, pdf, code, image)
      What: Read each file type and return {"text": ..., "metadata": ...}
      Study: pathlib docs, pymupdf docs
      Reference: /Users/barshatfg/ai-agent/personalmind/ingestion/loaders/

---

## Week 2 — RAG Core

- [ ] Day 6: personalmind/ingestion/pipeline.py
      What: Orchestrate load → chunk → embed → store
      Reference: /Users/barshatfg/ai-agent/personalmind/ingestion/pipeline.py

- [ ] Day 7: personalmind/rag/retriever.py
      What: Embed query → search ChromaDB → filter by score → sort
      Reference: /Users/barshatfg/ai-agent/personalmind/rag/retriever.py

- [ ] Day 8: personalmind/rag/generator.py
      What: Decide to retrieve → build prompt → call Ollama → return answer
      Study: https://fastapi.tiangolo.com/tutorial/
      Reference: /Users/barshatfg/ai-agent/personalmind/rag/generator.py

- [ ] Day 9: personalmind/api/server.py
      What: FastAPI with /chat, /ingest, /health, /train/start endpoints
      Study: https://fastapi.tiangolo.com/tutorial/
      Reference: /Users/barshatfg/ai-agent/personalmind/api/server.py

- [ ] Day 10: personalmind/ui/app.py
      What: Streamlit chat UI with sidebar for ingestion and training
      Study: https://docs.streamlit.io/get-started
      Reference: /Users/barshatfg/ai-agent/personalmind/ui/app.py

---

## Week 3 — Training

- [ ] Day 11: personalmind/multimodal/vision.py
      What: Send image to moondream via Ollama, get text description back
      Reference: /Users/barshatfg/ai-agent/personalmind/multimodal/vision.py

- [ ] Day 12: personalmind/training/data_prep.py
      What: Build SFT dataset from ChromaDB chunks
      Reference: /Users/barshatfg/ai-agent/personalmind/training/data_prep.py

- [ ] Day 13: personalmind/training/fine_tune.py
      What: Run MLX-LM LoRA training via subprocess
      Study: https://github.com/ml-explore/mlx-examples/tree/main/llms/mlx_lm
      Reference: /Users/barshatfg/ai-agent/personalmind/training/fine_tune.py

- [ ] Day 14: personalmind/training/preference_collector.py
      What: Record and simulate preference pairs for DPO
      Reference: /Users/barshatfg/ai-agent/personalmind/training/preference_collector.py

- [ ] Day 15: personalmind/training/dpo_trainer.py
      What: DPO training with TRL on preference pairs
      Reference: /Users/barshatfg/ai-agent/personalmind/training/dpo_trainer.py

- [ ] Day 16: personalmind/training/continual.py
      What: EWC penalty + replay buffer for continual learning
      Reference: /Users/barshatfg/ai-agent/personalmind/training/continual.py

---

## Week 4 — Scripts + Tests

- [ ] scripts/ingest.py    — CLI to ingest a directory
- [ ] scripts/train.py     — CLI to run sft / dpo / ewc
- [ ] scripts/evaluate.py  — ROUGE scores, retrieval precision, speed
- [ ] scripts/benchmark.py — Inference speed + memory usage
- [ ] setup.sh             — One-shot setup script
- [ ] tests/               — Write tests for each component
