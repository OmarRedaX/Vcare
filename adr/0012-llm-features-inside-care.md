---
title: "ADR 0012: the LLM-only AI features live in care-service"
owner: platform-team
service: platform
status: accepted
date: 2026-12-12
diataxis: explanation
last_verified: 2026-12-12
tags: [adr, decision, ai, llm, boundaries, external-provider]
related: [landscape, overview, data-ownership, deployment, prd, adr-0001-two-service-split]
---

# ADR 0012 — the LLM-only AI features live in care-service

- **Status:** Accepted
- **Date:** 2026-12-12
- **Deciders:** platform-team (from care-service `/system-design`; care ADRs 0032–0036)

## Context
PRD §12 delivers the Phase-2 AI capabilities as a third service. Two of the five (complaint parsing and the
pre-consultation summary) are plain LLM calls over data only Care owns. They need no vector store and no tools.

## Decision
- **Complaint parsing and the pre-consultation summary are built inside care-service.** Care calls an external LLM
  provider (OpenAI) directly, from `care-api` (complaint triage) and `care-worker` (drafts).
- This narrows, and does not cancel, PRD §12: **ICD-10 retrieval, the help assistant and the booking agent** are
  decided when they start and may form the third service.
- Platform rules for any service that calls a model provider: off by default; minimum necessary data, never names or
  identifiers; no provider-side response storage; model output validated and treated as untrusted; no
  model-written text shown to patients; AI clinical output is a draft a doctor confirms; every send audited.
- **Real patient data may not be sent** until a data processing agreement, Zero Data Retention, patient consent and
  clinical review of the red-flag rules exist.

## Consequences
- ➕ No new service, internal endpoint, service client or Identity change.
- ➖ A new external processor of clinical data and new egress from care-service.
- ➖ If the third service is built later, these features either move or stay split from it.

## Alternatives considered
- **Build the third service now** — rejected for this step: mostly scaffolding for two LLM calls.
