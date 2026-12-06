# VeriOps: Governance-Aware Multi-Server MCP & Hybrid RAG Framework

**VeriOps** is an autonomous root-cause analysis, incident triage, and technical support orchestration platform built using **Model Context Protocol (MCP)** and **Hybrid Retrieval-Augmented Generation (RAG)**.

It bridges the gap between static operational documentation (runbooks, SOPs, post-mortems, and SLA policies) and live system state (logs, metrics, and ticket/account databases)—while enforcing strict **read/write capability boundaries** and **Human-in-the-Loop (HITL) approval gates** before any state-changing action is executed.

---

## Table of Contents
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Evaluation & Benchmarking](#evaluation--benchmarking)
- [Roadmap](#roadmap)

---

## Problem Statement
Traditional AI assistants fail in high-stakes IT operations and enterprise support workflows for two fundamental reasons:
1. **Static Knowledge Blindness:** Standard RAG pipelines retrieve text from manuals and past tickets, but cannot inspect live system telemetry, service health, or real-time account states.
2. **Unconstrained Action Risk:** Giving an LLM agent unrestricted tool access to restart services, modify databases, or update tickets risks severe outages, data corruption, or policy violations due to hallucinations or prompt injection.

**VeriOps** solves both problems by pairing **Hybrid RAG (Dense + BM25 + Cross-Encoder Reranking)** with **isolated MCP tool servers** governed by a **protocol-level policy gateway**.

---

## Key Features
* **Hybrid Knowledge Retrieval:** Combines semantic vector search (`pgvector`) with lexical keyword search (`BM25`) via Reciprocal Rank Fusion (RRF) and a Cross-Encoder reranker, returning grounded answers with exact source citations.
* **Multi-Server MCP Mesh:** Separates capabilities into modular, single-responsibility MCP servers (`rag-mcp`, `diagnostics-mcp`, `remediation-mcp`) instead of a monolithic tool wrapper.
* **Tiered Governance & HITL Guardrails:** Classifies every MCP tool as `READ_ONLY` (auto-executed) or `MUTATING` (paused for explicit human approval via interactive confirmation).
* **End-to-End Audit Trail:** Logs every JSON-RPC tool invocation, input argument, retrieved document chunk, and approval decision for compliance and debugging.
* **Quantitative Ablation Suite:** Built-in evaluation harness comparing *Pure LLM*, *Standard Vector RAG*, and *VeriOps (Hybrid RAG + Multi-Server MCP)* using **RAGAS** and tool-accuracy metrics.

---

## System Architecture

```text
+-------------------------------------------------------------------+
|                     Next.js / React Web UI                        |
|   [Streaming Chat]  [Citation Viewer]  [MCP Tool & HITL Panel]    |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               LangGraph Orchestrator & MCP Gateway                |
|  • Multi-step reasoning loop & state management                   |
|  • Role-based tool filtering & Read/Write policy enforcement      |
|  • Human-in-the-Loop (HITL) interrupt before mutating calls       |
|  • Structured JSON-RPC audit logger                               |
+----------------+----------------+----------------+----------------+
                 |                |                |
        (MCP Protocol)   (MCP Protocol)   (MCP Protocol)
                 |                |                |
                 v                v                v
+--------------------+  +--------------------+  +--------------------+
|   rag-mcp Server   |  | diagnostics-mcp    |  | remediation-mcp    |
|  [READ_ONLY]       |  | [READ_ONLY]        |  | [MUTATING - GATED] |
| • search_runbooks  |  | • query_logs       |  | • escalate_ticket  |
| • get_past_tickets |  | • check_db_health  |  | • restart_service  |
| • fetch_sla_policy |  | • get_account_info |  | • draft_gh_issue   |
+---------+----------+  +---------+----------+  +---------+----------+
          |                       |                       |
          v                       v                       v
  PostgreSQL + pgvector    Live Logs & Mock DB     Ticketing / Git APIs
   (Embeddings + BM25)     (Telemetry & State)     (Guarded Execution)
