# ap-org-public

Redacted, approved public pages from the Adaptive Philosophy org notes of Daniel Bryan Boice (Director, Adaptive Philosophy / Universe 42).

**What this repo holds:** ONLY pages that were redacted by the private org-sync pipeline and whose exact redacted text Daniel approved. Nothing private, NTK, personal or health-related is ever written here. The source notes and the pipeline live in a separate private repository.

**Status:** empty. No pages have been approved or published yet.

## Layout (for a later website build)

```
content/
  <section>/<slug>.md     one Markdown file per approved page
```

Each file starts with YAML front matter:

```yaml
---
title: "Director's Note — Saturday, Dec 12, 2026 (redacted)"
date: 2026-12-12
tags: [public, Director, Notes]
source_id: "org:DN-2026-12-12.org"
public_hash: "<first 16 hex of the approved redacted text hash>"
approved_by: "Daniel Bryan Boice"
provenance: "Human-directed · AI-assisted (redaction and publishing by Cadmus, AI assistant)"
---
```

A static-site build (for example the foundation website) can copy `content/` as-is. No deploy is wired to any website; that needs Daniel's go.

## Provenance

Human-directed, AI-assisted. Pages are written by an automated pipeline (Cadmus, an AI assistant) only after Daniel's explicit approval.
