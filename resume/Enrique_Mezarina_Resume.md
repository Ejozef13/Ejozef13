# Enrique Mezarina Rodriguez
Woodbridge, VA | 703-955-6932 | ejmr413@gmail.com | [github.com/Ejozef13](https://github.com/Ejozef13)

## EDUCATION

**George Mason University**  — B.S. in Computer Science, Minor in Mathematics | Expected May 2028

**Relevant coursework:**  Data Structures and Algorithms

**Northern Virginia Community College**  — A.S. in Computer Science | Fall 2025 | GPA: 3.15

## TECHNICAL SKILLS

**Languages:**  Python, Java, C, C++, JavaScript, SQL, Bash

**AI and machine learning:**  PyTorch, NumPy, SciPy, LangGraph, Ollama, Model Context Protocol (MCP)

**Backend and data:**  FastAPI, REST APIs, WebSockets, Pydantic, SQLite, Qdrant

**Infrastructure and testing:**  Linux, Git, Docker Compose, GitHub Actions, pytest, OpenTelemetry, Prometheus, Grafana

## TECHNICAL PROJECTS

### [April — Agentic AI and Hybrid Document Retrieval](https://github.com/Ejozef13/April)

- Built a local retrieval-augmented generation (RAG) assistant with LangGraph and FastAPI. Restricted document access to approved folders and required human approval for sensitive actions.
- Combined BM25 keyword rankings and latent semantic analysis (LSA) using reciprocal rank fusion. On 160 held-out SQuAD questions, hybrid search achieved 89.38% Recall@5 versus 87.50% for SQLite FTS5.
- Tested an evidence filter on synthetic queries. It blocked all 12 unanswerable queries and 22 of 100 valid ones.
- Built a synthetic insurance demo that retrieved all seven expected sources and extracted nine intake fields from three fictional claims records for human review.

### [Audino — Music Recommendation and Model Serving](https://github.com/Ejozef13/Audino)

- Evaluated six recommendation algorithms on chronological ListenBrainz splits, including alternating least squares (ALS) matrix factorization and Bayesian personalized ranking (BPR) in PyTorch.
- On the 20-artist sample (71 eligible listeners), user-based KNN improved discovery NDCG@10 by 61.6% over popularity (0.1041 vs. 0.0644). Artist affinity led on the wider sample of 210,414 plays.
- Reduced RMSE from 1.1282 (global mean) to 1.0344 (regularized biases) on 15,044 held-out MovieLens ratings.
- Served all six rankers through FastAPI with a versioned model registry. Completed 3,200 local HTTP requests without errors across two algorithms, two batch sizes and four concurrency levels.

### [AM — Static Program Analysis and Automated Code Evaluation](https://github.com/Ejozef13/AM)

- Analyzed abstract syntax trees (ASTs) with Python’s ast module and Tree-sitter to extract function signatures, estimate complexity and compare code structure across Python, Java, C and C++.
- Generated debugging exercises with a local large language model (LLM), validated structured outputs with Pydantic and checked solutions against reference outputs in resource-limited Docker containers with networking disabled.
- Compared four methods on 20 held-out synthetic Python programs. Adding execution checks raised bug detection F1 from 0.636 to 0.846, catching 11 of 15 faults versus seven with static analysis.

### [Auto-Maintenance — Vehicle Service Tracker](https://github.com/Ejozef13/Auto-Maintenance)

- Built a Python/Tkinter service log with searchable records, integer-cent costs, backups and CSV export.

### [Homelab — Linux Infrastructure](https://github.com/Ejozef13/server)

- Ran three Proxmox VMs on a 16 GB host for TrueNAS storage, Docker services and a locally tested WireGuard VPN.

## PROFESSIONAL EXPERIENCE

**Prince William County Parks and Recreation**  | Woodbridge, VA


**Duty Manager**  | October 2026–Present

- Check facility readiness, set staff priorities and respond to safety incidents during public hours.

**Water Park Supervisor**  | Summer 2026

- Supervised pool operations and coordinated lifeguard coverage with water park staff.

**Ellis & Associates Lifeguard Instructor**  | 2024–Present

- Taught full-day classes for 30+ participants and assessed rescue techniques and emergency response skills.
