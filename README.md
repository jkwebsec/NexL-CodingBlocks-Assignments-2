<div align="center">

# NexL
### AI-Powered Semantic Search Engine for Cybersecurity Intelligence

*Because threat intel doesn't have time for keyword guessing.*

---

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![SentenceTransformers](https://img.shields.io/badge/SentenceTransformers-all--MiniLM--L6--v2-FF6600?style=for-the-badge)](https://www.sbert.net/)
[![FAISS](https://img.shields.io/badge/FAISS-Vector%20Search-0064A0?style=for-the-badge)](https://faiss.ai/)
[![Gradio](https://img.shields.io/badge/Gradio-UI-FF7F3F?style=for-the-badge&logo=gradio&logoColor=white)](https://gradio.app/)
[![Platform](https://img.shields.io/badge/Platform-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/)

</div>

---

## Introduction

Cybersecurity analysts deal with an overwhelming volume of threat intelligence every single day — CVEs, MITRE ATT&CK techniques, incident reports, red team findings, vendor advisories. The common workflow is keyword search: you type a term, you get documents that contain that term. The problem? Threat actors don't name their techniques the same way your database does.

**NexL** is built around a different idea entirely. Instead of matching strings, it understands *meaning*. When you ask "how do attackers get past endpoint security?", NexL doesn't look for those exact words — it understands the concept and surfaces the most semantically relevant documents, whether they use the words "bypass", "evade", "hook", "syscall", or none of the above.

The name comes from the idea of a *next-level* intelligence layer — something between raw search and a full LLM chat, designed specifically for the operational tempo of security work.

> Built entirely on Kaggle. No GPU required. Fully reproducible from a single notebook.

---

## Problem Statement

Traditional keyword-based search fails in cybersecurity for a predictable reason: the field is full of technical jargon that varies between vendors, frameworks, and regions. A report about "process hollowing" and one about "code injection into suspended processes" describe the same thing — keyword search returns zero overlap.

> **Core Question:** Can we build a lightweight search engine that understands the *intent* behind a security query — not just its literal words — and surface the most relevant threat intelligence in seconds, including from raw PDFs an analyst just received?

That is what NexL answers.

---

## How It Works — Architecture Overview

```mermaid
flowchart TD
    A["📄 Cybersecurity Documents\n8 seeded entries + any PDF"] --> B["Text Extraction\nPDF parsed via pypdf\nContent columns flattened"]
    B --> C["Sentence Transformer\nall-MiniLM-L6-v2\nConverts text → 384-dim vector"]
    C --> D["L2 Normalization\nfaiss.normalize_L2\nPrepares for cosine similarity"]
    D --> E["FAISS Index\nIndexFlatIP — Inner Product\nAll vectors stored in-memory"]
    F["🔍 User Query\nFree-text or PDF-augmented"] --> G["Query Encoding\nSame model, same dimension"]
    G --> H["L2 Normalization\nQuery vector normalized"]
    H --> I["FAISS Search\ntop_k nearest neighbors\nby Inner Product = Cosine Sim"]
    E --> I
    I --> J["Ranked Results\nTitle / Category / Score / Content"]
    J --> K["Gradio UI\nMarkdown output with relevance color codes"]

    style A fill:#0f172a,stroke:#38bdf8,color:#e2e8f0
    style B fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style C fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style D fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style E fill:#1e1a4a,stroke:#a78bfa,color:#ede9fe
    style F fill:#0f172a,stroke:#38bdf8,color:#e2e8f0
    style G fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style H fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style I fill:#1e293b,stroke:#facc15,color:#fef9c3
    style J fill:#14532d,stroke:#4ade80,color:#dcfce7
    style K fill:#0f172a,stroke:#38bdf8,color:#e2e8f0
```

---

## Technology Stack

| Component | Library / Tool | Why This Choice |
|-----------|---------------|----------------|
| **Embeddings** | `sentence-transformers` — `all-MiniLM-L6-v2` | 384-dim vectors, fast on CPU, strong semantic accuracy |
| **Vector Store** | `faiss-cpu` — `IndexFlatIP` | In-memory, zero infrastructure, exact search at this scale |
| **PDF Parsing** | `pypdf` | Lightweight, handles most threat intel PDF formats |
| **UI Layer** | `gradio` | Browser-accessible demo without writing a single line of HTML |
| **Data Handling** | `pandas`, `numpy` | Standard corpus management and array operations |
| **Platform** | Kaggle (Python 3.12, CPU) | No local setup, reproducible in one click |

---

## Core Concept: Why Semantic Over Keyword

This is the heart of why NexL exists and what separates it from `Ctrl+F` on a document.

```mermaid
flowchart LR
    subgraph KW["Keyword Search — Old Way"]
        direction TB
        Q1["Query: EDR bypass"] --> M1{"Exact string\nmatch in text?"}
        M1 -->|"No match"| X1["❌ No results\neven if document\ndescribes the same thing"]
        M1 -->|"Match"| Y1["✅ Returns document"]
    end

    subgraph SM["Semantic Search — NexL"]
        direction TB
        Q2["Query: EDR bypass"] --> E2["Encode to vector\n384 dimensions"]
        E2 --> S2["Cosine similarity\nagainst all doc vectors"]
        S2 --> R2["✅ Returns documents about\nsyscalls, hooking, injection,\nprocess hollowing — all of it"]
    end

    style KW fill:#450a0a,stroke:#f87171,color:#fef2f2
    style SM fill:#14532d,stroke:#4ade80,color:#dcfce7
    style X1 fill:#450a0a,stroke:#f87171,color:#fef2f2
    style Y1 fill:#14532d,stroke:#4ade80,color:#dcfce7
    style R2 fill:#14532d,stroke:#4ade80,color:#dcfce7
```

When both the query and the document are expressed as vectors in the same high-dimensional space, proximity in that space equals conceptual similarity. Two documents talking about the same *idea* cluster together — even if they use completely different vocabulary.

---

## Query Processing Pipeline

What actually happens the moment you hit Search:

```mermaid
flowchart TD
    IN["User types a query\n(or uploads a PDF)"] --> PDF{"PDF\nattached?"}
    PDF -->|"Yes"| EX["pypdf extracts text\nfrom all pages"]
    EX --> TR{"Text > 4000\nchars?"}
    TR -->|"Yes"| CUT["Smart truncation\nFirst 2000 + Last 2000 chars"]
    TR -->|"No"| FULL["Use full text"]
    CUT --> MERGE["Append PDF text\nto original query"]
    FULL --> MERGE
    PDF -->|"No"| VAL{"Query\n≥ 5 chars?"}
    MERGE --> VAL
    VAL -->|"No"| WARN["⚠️ Warning message\nReturned to user"]
    VAL -->|"Yes"| ENC["Encode query\nall-MiniLM-L6-v2"]
    ENC --> NORM["L2 Normalize\nfaiss.normalize_L2"]
    NORM --> SEARCH["FAISS IndexFlatIP.search\ntop_k = min(5, index.ntotal)"]
    SEARCH --> SCORE["Cosine similarity scores\n0.0 → 1.0"]
    SCORE --> FORMAT["Format output\n🟢 >60% | 🟡 >40% | 🔴 below"]
    FORMAT --> OUT["Markdown rendered\nin Gradio UI"]

    style IN fill:#0f172a,stroke:#38bdf8,color:#e2e8f0
    style EX fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style CUT fill:#713f12,stroke:#fbbf24,color:#fef3c7
    style MERGE fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style WARN fill:#450a0a,stroke:#f87171,color:#fef2f2
    style ENC fill:#1e1a4a,stroke:#a78bfa,color:#ede9fe
    style NORM fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style SEARCH fill:#1e293b,stroke:#facc15,color:#fef9c3
    style SCORE fill:#1e293b,stroke:#60a5fa,color:#eff6ff
    style FORMAT fill:#1e293b,stroke:#4ade80,color:#dcfce7
    style OUT fill:#0f172a,stroke:#38bdf8,color:#e2e8f0
```

---

## The Knowledge Base

NexL ships with **8 seeded cybersecurity documents** covering the most commonly queried threat categories. These aren't toy examples — each entry is a dense, accurate description of a real technique or vulnerability.

| # | Title | Category |
|---|-------|----------|
| 1 | EDR Bypass using Direct Syscalls | EDR Bypass |
| 2 | Log4Shell CVE-2021-44228 Analysis | Vulnerability |
| 3 | Living Off The Land Binaries (LOLBins) | Defense Evasion |
| 4 | Process Injection Techniques | Defense Evasion |
| 5 | Ransomware Initial Access Vectors 2024 | Ransomware |
| 6 | MFA Fatigue Attacks | Initial Access |
| 7 | SQL Injection (SQLi) | Web Exploitation |
| 8 | Spear-phishing vs Phishing | Social Engineering |

The corpus is **intentionally extensible** — uploading a PDF at query time dynamically expands the search context without touching the index. A proper v2 would allow analysts to permanently add new documents to the FAISS index.

---

## Semantic Model — `all-MiniLM-L6-v2`

This model is not random. It was chosen deliberately for the constraints of this project:

```
Model: all-MiniLM-L6-v2
Architecture: BERT (6-layer MiniLM, distilled)
Output dimensions: 384
Avg encoding speed: ~14,200 sentences/sec (CPU)
Model size: ~80MB
Semantic accuracy: Strong on short-to-medium paragraphs
Training data: 1B+ sentence pairs
```

At Kaggle's free CPU tier, a 384-dim model hits the sweet spot between semantic quality and inference speed. Larger models (768-dim, 1024-dim) are available but would add latency that would be noticeable for a demo-grade tool.

**Why cosine similarity?**
Cosine similarity measures the *angle* between two vectors, not their magnitude. This matters for text because a short document and a long document on the same topic should score equally high — cosine ignores length bias. L2 normalization plus inner product achieves this efficiently within FAISS.

---

## Relevance Scoring — What the Colors Mean

Every result comes back with a similarity score and a color indicator:

| Color | Score Range | Interpretation |
|-------|------------|----------------|
| 🟢 Green | > 60% | Strong semantic match — highly relevant |
| 🟡 Yellow | 40% – 60% | Moderate relevance — related concepts |
| 🔴 Red | < 40% | Weak match — surface-level connection only |

These thresholds were tuned for an 8-document corpus. With a larger index, you'd recalibrate — relevance decay is relative to how much semantic variation exists in the dataset.

---

## PDF Integration

One of the more practically useful features of NexL is the ability to upload a raw threat intelligence PDF and use it as a search context.

```mermaid
flowchart LR
    PDF["Analyst receives\na threat report PDF"] --> UP["Uploads to Gradio\nFile picker"]
    UP --> PARSE["pypdf reads\nall pages sequentially"]
    PARSE --> TEXT["Raw text extracted\nfrom each page object"]
    TEXT --> CHECK{"> 4000 chars?"}
    CHECK -->|"Yes"| TRUNC["Truncate intelligently\nHead + Tail preserved\nCore context retained"]
    CHECK -->|"No"| USE["Use as-is"]
    TRUNC --> AUG["Concatenate with\nuser's text query"]
    USE --> AUG
    AUG --> FAISS["Single combined embedding\nsearched against index"]
    FAISS --> RESULTS["Results surface documents\nrelated to the PDF's content"]

    style PDF fill:#0f172a,stroke:#38bdf8,color:#e2e8f0
    style PARSE fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style CHECK fill:#1e293b,stroke:#facc15,color:#fef9c3
    style TRUNC fill:#713f12,stroke:#fbbf24,color:#fef3c7
    style AUG fill:#1e293b,stroke:#818cf8,color:#e2e8f0
    style FAISS fill:#1e1a4a,stroke:#a78bfa,color:#ede9fe
    style RESULTS fill:#14532d,stroke:#4ade80,color:#dcfce7
```

This lets an analyst drop in a vendor advisory or a new MITRE ATT&CK technique document and instantly find everything in the existing knowledge base that relates to it — without manually reading either.

---

## Gradio Interface

The Gradio UI keeps the interface tight. Two inputs. One button. Results in seconds.

```
+--------------------------------------------------+
|  🛡️  NexL                                        |
|  AI-Powered Semantic Search for Cybersecurity     |
+--------------------------------------------------+
|  Search Query                                     |
|  ┌────────────────────────────────────────────┐  |
|  │ e.g. 'How do hackers bypass endpoint       │  |
|  │ security?'                                  │  |
|  └────────────────────────────────────────────┘  |
|                                                   |
|  Upload Threat Intel PDF (Optional)               |
|  ┌──────────────┐                                |
|  │  Drop PDF    │                                |
|  └──────────────┘                                |
|                                                   |
|  [ 🔍 Search ]   [ 🗑️ Clear ]                    |
|                                                   |
|  ── Results ────────────────────────────────────  |
|  **EDR Bypass using Direct Syscalls**  `EDR`      |
|  Relevance: 🟢 78.4%                              |
|  Many modern EDRs hook user-mode APIs...          |
|  ─────────────────────────────────────────────   |
+--------------------------------------------------+
```

- **No technical knowledge required** to use the tool
- **No CSV or structured input** needed — just plain language
- **PDF-augmented queries** handled silently behind the scenes
- **Public link** generated automatically via `demo.launch(share=True)`
- Runs directly on Kaggle — enable Internet access for the shareable URL

---

## Challenges and Design Decisions

> [!NOTE]
> **Choosing the embedding model** — Several MiniLM variants exist. `all-MiniLM-L6-v2` was selected over `all-MiniLM-L12-v2` because it runs faster on CPU with only a marginal quality drop at this corpus size. The 6-layer vs 12-layer tradeoff matters most when your index is small and you can afford no GPU time at all.

> [!NOTE]
> **Handling large PDFs gracefully** — A raw threat intel PDF can be 80+ pages. Encoding the full text as a single vector compresses too much signal. The current approach (head + tail truncation to 4000 chars) retains the most structurally informative parts — executive summary and conclusions — while staying within practical embedding limits.

> [!NOTE]
> **FAISS index choice** — `IndexFlatIP` was chosen over `IndexIVFFlat` deliberately. IVF-based indexes trade exact search for speed via clustering — but at 8 documents, that's entirely unnecessary overhead. Flat exact search is the right call until the corpus reaches hundreds of thousands of entries.

> [!NOTE]
> **Gradio deprecation warning** — The `theme` parameter in `gr.Blocks()` is deprecated in Gradio 6.0. Current code uses it safely for now, but a proper migration would pass it to `demo.launch()` instead. Documented, not a blocker.

---

## Limitations

| Limitation | Impact | Fix in v2 |
|------------|--------|-----------|
| FAISS index is in-memory only | Restarts clear everything | Persist index with `faiss.write_index` |
| 8 seeded documents | Coverage gaps for niche techniques | Add pipeline to ingest MITRE ATT&CK STIX data |
| Single combined embedding for PDF | Long PDFs lose mid-section context | Chunk PDFs into 512-token windows and index each chunk separately |
| No reranking | Top-k order is raw cosine only | Add a cross-encoder reranker pass on the top 5 results |
| No MITRE ID mapping | Results don't link to ATT&CK IDs | Enrich each document with structured MITRE metadata |

---

## Future Improvements

| Priority | Improvement | What It Unlocks |
|----------|------------|----------------|
| **High** | **Chunked PDF indexing** — split documents into overlapping 512-token windows | Accurate retrieval from full-length threat reports |
| **High** | **Persistent FAISS index** — save/load from disk between sessions | Stateful knowledge base across Kaggle restarts |
| **Medium** | **MITRE ATT&CK ingestion** — auto-load STIX JSON from the ATT&CK repo | Thousands of real technique entries in the index |
| **Medium** | **Cross-encoder reranking** — use a second model to rerank top-k results | Higher precision at the top of the result list |
| **Long-term** | **FastAPI backend + standalone web app** — decouple from Gradio | Production-deployable threat intel search tool |
| **Long-term** | **Query expansion** — auto-suggest related MITRE technique IDs from query | Bridge between analyst intent and formal taxonomy |

---

## How to Run

> [!IMPORTANT]
> The entire project runs on Kaggle with **no local setup required**.

```bash
# No installation script needed — all dependencies pip-installed in cell 1
# sentence-transformers, faiss-cpu, gradio, pypdf, pandas, numpy
```

**Steps:**

1. Open the notebook on Kaggle
2. No dataset attachment needed — corpus is seeded directly in code
3. Set accelerator to **None** — CPU is more than sufficient
4. Run all cells in order (takes ~60 seconds for model download on first run)

> [!TIP]
> For the Gradio demo cell, enable **Internet access** in Kaggle notebook settings before running. This generates a public `gradio.live` link valid for 7 days.

---

## Conclusion

NexL is a small project with a clear thesis: semantic understanding of threat intelligence is not a luxury, it's a necessity. Keyword search was never designed for a domain where the same attack has twelve names depending on who's writing about it.

The architecture is intentionally minimal — a 6-layer transformer, an in-memory vector index, and a Gradio wrapper — because the point is to prove the concept cleanly, not to over-engineer it. Everything that matters is visible in a single notebook.

```
all-MiniLM-L6-v2  |  384-dim vectors  |  FAISS IndexFlatIP  |  8 seeded docs  |  ~60s cold start
```

What this project establishes is the foundation layer. The same architecture, with chunked ingestion and a real corpus, is a legitimate tool an analyst would actually use.

> *Security moves fast. Search should too.*

---

<div align="center">

## Author

**JK**
Machine Learning and Cybersecurity Enthusiast
*Built on Kaggle, July 2026*

---

*If you found this useful, consider leaving a star on the repo.*

</div>
