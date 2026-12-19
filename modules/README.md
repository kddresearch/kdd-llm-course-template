<!--
---
yaml_schema_version: "2.2"
document_version: "1.0"
document_last_updated_date: "2026-12-18"
document_last_updated_time: "19:26:00 CST"
document_monotonicity: "REQUIRED"
routing_clearance: "PUBLIC - STUDENT FACING"
course_grading_mode: "UNGRADED_SHORT_COURSE"
template_metadata:
  template_id: "modules_index_README_template"
  description: "Dehydrated weekly modules index README for ungraded 8-week / 4-phase LLM short course"
  target_filename: "README.md"
  hydration_instructions:
    step_1: "Replace all {{PLACEHOLDER}} tokens with course-specific metadata, dates, and Canvas/Git links."
    step_2: "Preserve sequential Docker Gate (DG 0-8) ordering across Phases I-IV."
    step_3: "Ensure relative links match target repository layout (kdd-llm-course-template / course-architecture-base)."
---
-->

<br>

<div align="center">
  <strong>🏫 Active Course Repositories:</strong> &nbsp;
  🏗️ <a href="https://github.com/kddresearch/course-architecture-base">Architecture Base</a> &nbsp;|&nbsp;
  🤖 CIS 530/730 &nbsp;|&nbsp;
  📊 <a href="https://github.com/kddresearch/cis531-731-2026_fall">CIS 531/731</a> &nbsp;|&nbsp;
  📈 CIS 732 &nbsp;|&nbsp;
  🎨 <a href="https://github.com/kddresearch/cis536-736-2026_fall">CIS 536/736</a> &nbsp;|&nbsp;
  👁️ CIS 798 X &nbsp;|&nbsp;
  🧠 CIS 830
</div>

<div align="center">
  <h1>🧭 {{COURSE_NUMBER}} - {{COURSE_TITLE}}</h1>
  <p>
    <strong>Term:</strong> {{SEMESTER}} | <strong>Instructor:</strong> {{INSTRUCTOR_NAME}}<br>
    <strong>Status:</strong> Ungraded Short Course ({{COURSE_STATUS}}) | <strong>Canvas LMS:</strong> <a href="https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/llm-short-course">Course Portal</a>
  </p>
</div>

<hr>

<div align="center">
  <h2>📦 Directory: modules/ (8-Week Content Index by Phase)</h2>
  <p>
    <strong>Status:</strong> {{DIRECTORY_STATUS}} | <strong>Maintainer:</strong> {{MAINTAINER_NAME}}
  </p>
</div>

<hr>

## 📖 Overview

This index organizes the **ungraded 8-week Applied LLM Engineering short course** into **four 2-week phases**. Complete the **Docker Gates (DG 0–8)** in sequence to progress across local reproducible environments, RAG/agentic retrieval, HPC fine-tuning/serving, and the biomedical extraction capstone.

> **🧭 Quick Links:**
> [📜 Full Syllabus](https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/llm-short-course-syllabus) | [🐙 Template Repo](https://github.com/kddresearch/kdd-llm-course-template) | [🧪 Labs Index](../labs/)

<hr>

## 🗂️ Modules Index by Phase

### 🔵 PHASE I: Foundations (3-Zone Compute Model & Local Baselines)
| Module | Cadence | Topic & Description | Gate / Repo Anchor |
| :--- | :--- | :--- | :--- |
| [`module_01/`](module_01/) | {{MOD_01_DATES}} | **Environment & Reproducibility:** Docker mounts, DevContainers, Ollama setup, `gemma2:2b` & `mistral:7b`, Baseline Run Card. | **DG 0–4** · `labs/lab_1_0_baseline.ipynb` |
| [`module_02/`](module_02/) | {{MOD_02_DATES}} | **Inference & Systems Intuition:** Ollama vs. vLLM architecture, GGUF/AWQ quantization, NumPy attention, generation sweeps. | `labs/lab_2_0_starter.ipynb` · `docs/infrastructure/vllm_serving.md` |

### 🟢 PHASE II: RAG & Agents (Structured Outputs & Scientific Retrieval)
| Module | Cadence | Topic & Description | Gate / Repo Anchor |
| :--- | :--- | :--- | :--- |
| [`module_03/`](module_03/) | {{MOD_03_DATES}} | **RAG & Prompt Engineering:** Zero/few-shot, strict JSON extraction, PyMuPDF/GROBID chunking, FAISS embeddings, failure taxonomy. | `labs/lab_3_0_starter.ipynb` · `data/seed_corpus.md` |
| [`module_04/`](module_04/) | {{MOD_04_DATES}} | **Agentic Retrieval & Evaluation:** Qdrant service, tool-based retrieval, CoT multiple myeloma staging/treatment, Ragas/TruLens eval. | **DG 5** · `scripts/ingest_pipeline.py` |

### 🟠 PHASE III: Tuning & APIs (HPC Training & Lab-Served Inference)
| Module | Cadence | Topic & Description | Gate / Repo Anchor |
| :--- | :--- | :--- | :--- |
| [`module_05/`](module_05/) | {{MOD_05_DATES}} | **Fine-Tuning on HPC:** LoRA/QLoRA adapter training with Axolotl via Apptainer and Slurm on A40/A100. | **DG 6** · `docs/infrastructure/beocat_runbook.md` |
| [`module_06/`](module_06/) | {{MOD_06_DATES}} | **Serving & Governance:** vLLM PagedAttention, hot-swapping adapters, Flan-T5 soft prompts, NIST AI RMF Risk Register v1. | **DG 7** · `docs/infrastructure/vllm_serving.md` |

### 🟣 PHASE IV: Capstone (Orchestration & Biomedical Pipeline)
| Module | Cadence | Topic & Description | Gate / Repo Anchor |
| :--- | :--- | :--- | :--- |
| [`module_07/`](module_07/) | {{MOD_07_DATES}} | **Orchestration:** ReAct agents, LangGraph workflows, tracing guardrails, evidence-backed retrieval eval report. | **DG 8** · `docs/project_matrix/5x16_research_divisions.md` |
| [`module_08/`](module_08/) | {{MOD_08_DATES}} | **Biomedical Extraction Capstone:** End-to-end PDF -> chunk -> RAG -> multiple myeloma extraction -> CSV/Excel export & Runbook. | `docs/project_matrix/capstone_schema_template.md` |

<br>
<hr>
<p align="center">
  <i>Maintained by the <a href="https://github.com/kddresearch">Knowledge Discovery in Databases (KDD) Lab</a> at Kansas State University.</i>
</p>
