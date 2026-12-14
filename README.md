# hummbl-clp

> **Deprecation & Canonical Monorepo Notice:** `hummbl-clp` has been consolidated into `hummbl-cognition` in [`hummbl-io/oss/tree/main/packages/python/hummbl-cognition`](https://github.com/hummbl-io/oss/tree/main/packages/python/hummbl-cognition) (`pip install hummbl-cognition`). This standalone repository is retained only for historical reference prior to archival.


**CLP: Cognitive Ledger Protocol** — Shared memory and knowledge compilation engine for multi-agent coordination.

[![PyPI version](https://img.shields.io/pypi/v/hummbl-clp.svg)](https://pypi.org/project/hummbl-clp/)
[![Python versions](https://img.shields.io/pypi/pyversions/hummbl-clp.svg)](https://pypi.org/project/hummbl-clp/)
[![Core Deps](https://img.shields.io/badge/core%20deps-zero-brightgreen)](https://pypi.org/project/hummbl-clp/)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-APACHE)

---

## Overview

The **Cognitive Ledger Protocol (CLP)** provides cryptographically verifiable, queryable shared memory for AI agent fleets. Agents append structured observations, decisions, hypotheses, and learnings to an append-only JSONL ledger.

- **Zero Runtime Dependencies**: Core ledger, query engine, schema validation, and BM25 indexer are 100% Python standard library (`json`, `hashlib`, `math`, `dataclasses`, `pathlib`).
- **Cryptographic Provenance**: Every entry computes a deterministic SHA-256 content hash, with fail-closed HMAC-SHA256 signing (`BUS_SIGNING_SECRET` >= 32 bytes) verifiable via `hummbl_clp.core.ledger_writer.verify_entry_signature(entry, secret)`. Setting `CLP_ALLOW_UNSIGNED=1` permits unsigned writes when `BUS_SIGNING_SECRET` is unset (entries are still signed whenever `BUS_SIGNING_SECRET` is configured).
- **Relational Memory Graphs**: Native Zettelkasten-style relational links (`links` field) connect observations, decisions, and outcomes.
- **Multi-Pool Search**: BM25 inverted index ranking across memory pools.
- **Concurrency & File Locking**: `state_manager.py` uses version-tracked optimistic concurrency; `ledger_writer.py` uses exclusive advisory file locking (`fcntl.flock` on POSIX, `msvcrt.locking` on Windows).

---

## Installation

```bash
pip install hummbl-clp
```

For optional bus integration:
```bash
pip install "hummbl-clp[bus]"
```

---

## Quick Start

### 1. Appending to the Ledger

```python
from hummbl_clp.core.models import LedgerEntry, LedgerEntryType, LedgerScope, compute_content_hash
from hummbl_clp.core.ledger_writer import post_entry

secret = b"example-32-byte-hmac-signing-key"
content = "All tests verified green in isolated virtual environment."
entry = LedgerEntry(
    id="clp-0123456789ab",
    timestamp="2026-12-11T12:00:00Z",
    agent="my-agent",
    vendor="local",
    model="example-model",
    type=LedgerEntryType.DISCOVERY.value,
    scope=LedgerScope.PROJECT.value,
    content=content,
    content_hash=compute_content_hash(
        agent="my-agent",
        vendor="local",
        model="example-model",
        entry_type=LedgerEntryType.DISCOVERY.value,
        scope=LedgerScope.PROJECT.value,
        content=content,
    ),
    tags=("audit", "verification", "milestone"),
)
recorded = post_entry(entry, ledger_path="my_ledger.jsonl", secret=secret)

print(f"Recorded entry {recorded.id}")
print(f"Content SHA-256: {recorded.content_hash}")
# Verify a signed entry with verify_entry_signature(recorded, secret) from hummbl_clp.core.ledger_writer
```

### 2. Querying Entries

```python
from hummbl_clp.core.query import query_entries

# Query entries by agent and tags
results = query_entries(
    ledger_path="my_ledger.jsonl",
    agent="my-agent",
    tags=["verification"],
)

for item in results:
    print(f"[{item.timestamp}] {item.agent}: {item.content}")
```

---

## Architecture & Modules

```
src/hummbl_clp/
├── core/
│   ├── __main__.py         # CLI entry point (python -m hummbl_clp.core)
│   ├── interfaces.py       # Protocol interfaces for storage and indexing
│   ├── models.py           # LedgerEntry, SharedState, and type schemas
│   ├── ledger_writer.py    # Append-only JSONL, SHA-256, HMAC-SHA256 signing/verify, flock/msvcrt locking
│   ├── verified_writer.py  # Verified write wrapper with post-write validation
│   ├── query.py            # Query engine (by agent, scope, tags, time range)
│   ├── indexer.py          # BM25 inverted term index (stdlib-only)
│   ├── sqlite_indexer.py   # SQLite-backed index adapter
│   ├── scoring_lenses.py   # Relevance and scoring lenses
│   ├── state_manager.py    # Version-tracked optimistic concurrency shared state
│   ├── schema_validator.py # Draft 2020-12 JSON Schema validation subset
│   └── working_memory.py   # Ephemeral session-scoped working memory
└── extensions/
    ├── agenthub_bridge.py     # AgentHub integration bridge
    ├── autoresearch_bridge.py # Autoresearch pipeline bridge
    ├── boot_context.py        # Session boot context builder
    ├── client.py              # CLP client adapter
    ├── consolidator.py        # Ledger consolidation utilities
    ├── feedback_tracker.py    # Outcome feedback tracking
    ├── migration.py           # Ledger migration utilities
    ├── research_processor.py  # Research artifact processor
    ├── retriever.py           # Multi-pool memory retrieval interface
    ├── server.py              # CLP service endpoint
    └── startup_context.py     # Startup context hydration
```

---

## Running Tests

The test suite runs with standard `pytest` or Python stdlib `unittest`:

```bash
# Clone the repository
git clone https://github.com/hummbl-io/hummbl-clp.git
cd hummbl-clp

# Install test dependencies
pip install pytest

# Run repository baseline validator and test suite
python tools/validate_repo.py
pytest tests/ -v
```

CI workflows run in `.github/workflows/ci.yml` and `.github/workflows/merge-gate.yml` (verify live pass/fail status against current CI runs rather than relying on a static count).

---

## License

Dual-licensed under **MIT OR Apache-2.0** — see [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE), [LICENSE](LICENSE), and [NOTICE](NOTICE).
