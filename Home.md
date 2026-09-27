<!--
title: "CIC-Ingestion Engineering & Architecture Wiki"
status: active
owner: chris
last-reviewed: 2026-09-27
brand: cic
-->

# CIC-Ingestion Engineering & Architecture Wiki

Welcome to the canonical engineering and operational documentation for **CIC-Ingestion**.

CIC-Ingestion is the autonomous data ingestion, multimodal extraction, canary rollout, and execution policy engine for the Cast Iron Charlie (CIC) intelligence platform. It orchestrates high-throughput web scraping (Puppeteer / CloakBrowser), OCR and computer vision pipelines, ledger durability, and automated canary promotions.

---

## 🧭 Navigation & Knowledge Base Index

### 📐 Architecture & System Contracts
* [[CIC_MASTER_INDEX]] — Master index of ingestion contracts, phases, and subsystem topologies.
* [[PHASE-1_ARCHITECTURE]] — Core bridge orchestrator, ledger substrate, and MAAL routing specifications.
* [[PHASE-2_ARCHITECTURE]] — Action spaces, policy learners, reward functions, and simulation engines.
* [[SANDBOX-3_ARCHITECTURE]] — Firecracker VM isolation, syscall tracing, and network determinism.

### 🌐 Ingestion Orchestration & Adapters
* [[IngestionOrchestrator.ts]] — Multi-threaded ingestion dispatch and task prioritization.
* [[AdapterRegistry.ts]] — Dynamic provider registry for web, file, model, and database adapters.
* [[CloakBrowserAdapter.ts]] — Anti-detection headless browser scraping engine.
* [[GoogleVisionProvider.ts]] — Multimodal image OCR, layout recognition, and visual artifact extraction.
* [[FamilySearchAdapter.ts]] — Historical genealogical archive extraction and record parsing.

### 🚀 Canary & Rollout Engine
* [[CanaryGateOrchestrator.ts]] — Automated multi-cohort canary gating and regression detection.
* [[CanaryCohortController.ts]] — Dynamic traffic routing and anomaly isolation across cohorts.
* [[CanaryTelemetry.ts]] — High-resolution latency, error rate, and throughput telemetry.

### 🛡️ Execution Policy & Drift Defense
* [[ExecutionPolicy.ts]] — Six-rules constraint enforcement and boundary validation.
* [[DriftDetectorEngine.ts]] — Continuous code, data, and schema drift detection.
* [[CodeLevelDriftDetector.ts]] — AST-level signature and contract drift monitoring.
* [[HealingPrimitives.ts]] — Self-healing repair actions and rollback triggers.
