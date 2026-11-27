# Blog Data Ingestion Pipeline

A modular, robust data ingestion service designed to extract structured content from web articles and export semi-structured records (JSON) as the initial phase of an end-to-end data pipeline.

---

## 📌 Overview

This project serves as the **Extract & Ingestion** component for an upcoming Data Warehouse (DWH) pipeline. Rather than relying on simple scripting, the architecture decouples network operations, HTML parsing, logging, and storage into isolated modules to ensure fault tolerance, maintainability, and clean data flow.

---

## 🏗️ Architecture & Modules

The repository follows a clean, decoupled folder structure:

```text
blog-data-ingestion-pipeline/
├── data/                  # Output directory (gitignored)
│   ├── articles.json      # Structured payload output
│   └── scraper.log        # Unified application logs
├── src/
│   ├── config.py          # Centralized selectors, paths, and network constants
│   ├── logger.py          # Two-tier logging setup (Console INFO + File DEBUG)
│   ├── network.py         # HTTP client wrapper with status check and error handling
│   ├── parser.py          # DOM extraction logic using BeautifulSoup
│   └── storage.py         # Robust I/O operations for data persistence
├── main.py                # Pipeline orchestrator
├── requirements.txt       # Production dependencies
├── pyproject.toml         # Modern build and project configuration
└── .gitignore

```

### Key Engineering Practices

* **Separation of Concerns:** Network timeouts, parsing selectors, and file storage logic operate completely independently.
* **Two-Tier Observability:** Formatted logs write coarse events (`INFO`) to the console while persisting high-granularity diagnostics (`DEBUG`) to disk with uniform column formatting.
* **Fault Tolerance:** Safe extraction routines handle missing DOM nodes gracefully, skipping malformed records without halting execution.

---
