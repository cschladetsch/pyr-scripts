---
layout: default
title: Architecture
---

# PyR Architecture

## Discovery and dispatch

```mermaid
flowchart LR
    CLI[pyr CLI] --> D[Discover ./scripts/*.py]
    D --> L[List / select script]
    L --> X[Execute via subprocess]
    X --> OUT[stdout/stderr passthrough]
```
