<!--
---
yaml_schema_version: "2.2"
document_version: "1.0"
document_last_updated_date: "2026-12-18"
document_last_updated_time: "19:26:00 CST"
document_monotonicity: "REQUIRED"
routing_clearance: "PUBLIC - STUDENT FACING"
course_grading_mode: "UNGRADED_SHORT_COURSE"
canvas_target_slug: "/courses/{{CANVAS_COURSE_ID}}/pages/llm-short-course-syllabus"
ssot_source_repo: "kddresearch/course-architecture-base"
skinned_from_repo: "kddresearch/kdd-llm-course-template"
---
-->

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
  <h1>{{COURSE_ICON}} {{COURSE_NUMBER_HEADER}} — {{COURSE_TITLE}}</h1>
  <p>
    <strong>Term:</strong> {{SEMESTER}} | <strong>Institution:</strong> {{INSTITUTION}} | <strong>Format:</strong> Ungraded Short Course (8 Weeks)<br>
    <strong>Document:</strong> <code>admin/syllabus/01_course_syllabus.md</code> | <strong>Canvas LMS:</strong> <a href="https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/llm-short-course">Course Portal</a>
  </p>
</div>

<hr>

## 🔗 Quick Navigation

* 📦 **[Modules Index](https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/llm-short-course-modules)** | 🧭 **[KEEP FLYING (1/2): Routing & ABRs](https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/llm-short-course-github-instructions-keep-flying)** | 🛠️ **[KEEP FLYING (2/2): Handshakes & Macros](https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/llm-short-course-interactive-and-offline-troubleshooting-how-to-keep-flying)**
* 🐙 **[Template Repo](https://github.com/kddresearch/kdd-llm-course-template)** | 🏗️ **[Architecture Base](https://github.com/kddresearch/course-architecture-base)** | 📄 **[Seed Corpus](../data/seed_corpus.md)**

---

## 📍 Course Logistics & Support Policy

| Logistics Field | Details |
| :--- | :--- |
| **📍 Hardware Environments** | Local Docker/DevContainers, shared HPC (`docs/infrastructure/beocat_runbook.md`, `docs/infrastructure/psc_bridges2_runbook.md`), and {{OPTIONAL_CLOUD_ENV}} |
| **⏰ Cadence** | {{MEETING_CADENCE_OR_ASYNC_WINDOW}} ({{TIMEZONE_LABEL}}) |
| **👨🏻‍🏫 Instructor / Lead** | **{{INSTRUCTOR_NAME}}** ([`{{INSTRUCTOR_EMAIL}}`](mailto:{{INSTRUCTOR_EMAIL}})) |
| **🚦 Support Protocol** | **KEEP FLYING** governed by `.github/gem_knowledge_base/keep_flying_operations_policy.md` and `.github/ISSUE_TEMPLATE/` (`access_blocker_report.md`, `functionality_request.md`) |
| **🚪 Progression Gates** | Sequential **Docker Gates (DG 0–8)**; must clear gates in order to advance |

---

## 📖 Course Overview & 4-Phase Architecture

{{COURSE_OVERVIEW_PARAGRAPH}} Structured as an **8-week, ungraded hands-on short course** across **4 phases** (2 weeks each), students progress from reproducible local inference (`Ollama`, DevContainers, Baseline Run Card) and RAG/structured extraction to HPC fine-tuning (`Axolotl`, `LoRA`/`QLoRA`, `Apptainer`, `Slurm`), serving/governance (`vLLM`, `PagedAttention`, NIST AI RMF), agentic orchestration (`LangGraph`, `ReAct`), and a biomedical extraction capstone (`docs/project_matrix/capstone_schema_template.md`).

### Prerequisites
* **Programming & Systems:** {{CS_PREREQUISITE_DETAILS}} (`Dockerfile`, `.devcontainer/devcontainer.json`, `scripts/ingest_pipeline.py`, `scripts/setup_ingestion.sh`).
* **Compute & Containers:** {{ENVIRONMENT_AND_CONTAINER_REQUIREMENTS}} (`nvidia-smi` VRAM profiling; `docs/infrastructure/vllm_serving.md`).

---

## 🗂️ 8-Week Curriculum & Lab Mapping

| Phase | Week | Module | Core Focus | Starter / Repo Anchors |
| :--- | :---: | :--- | :--- | :--- |
| **Phase I: Foundations** | 1 | Module 1: Environment & Reproducibility | Ollama, `gemma2:2b` & `mistral:7b`, Docker mounts, Baseline Run Card, **DG 0–4** | `labs/lab_1_0_baseline.ipynb`, `.devcontainer/` |
| **Phase I: Foundations** | 2 | Module 2: Inference & Systems Intuition | Ollama vs. vLLM, GGUF/AWQ quantization, NumPy attention, parameter sweeps | `labs/lab_2_0_starter.ipynb`, `docs/infrastructure/vllm_serving.md` |
| **Phase II: RAG & Agents** | 3 | Module 3: RAG & Prompt Engineering | Zero/few-shot, strict JSON, PyMuPDF/GROBID chunking, FAISS embeddings | `labs/lab_3_0_starter.ipynb`, `data/seed_corpus.md` |
| **Phase II: RAG & Agents** | 4 | Module 4: Agentic Retrieval & Eval | Qdrant (**DG 5**), CoT multiple myeloma staging/treatment, Ragas/TruLens eval | `scripts/ingest_pipeline.py`, `.github/gem_knowledge_base/lab_and_runbook_specifications.md` |
| **Phase III: Tuning & APIs** | 5 | Module 5: Fine-Tuning on HPC | LoRA/QLoRA via Axolotl, Apptainer & Slurm (**DG 6**) | `docs/infrastructure/beocat_runbook.md`, `docs/infrastructure/psc_bridges2_runbook.md` |
| **Phase III: Tuning & APIs** | 6 | Module 6: Serving & Governance | vLLM PagedAttention, adapter hot-swap (**DG 7**), Flan-T5 soft prompts, AI RMF v1 | `docs/infrastructure/vllm_serving.md`, `.github/gem_knowledge_base/sovereign_stack_manifest.md` |
| **Phase IV: Capstone** | 7 | Module 7: Orchestration | **DG 8**, LangGraph ReAct agent, evidence-backed retrieval, tracing guardrails | `docs/project_matrix/5x16_research_divisions.md` |
| **Phase IV: Capstone** | 8 | Module 8: Biomedical Capstone | End-to-end PDF -> RAG -> extraction -> CSV/Excel export & Runbook | `docs/project_matrix/capstone_schema_template.md`, `docs/project_matrix/capstone_schema_example.md` |

---

## 🏅 Ungraded Completion & Gate Policy

* **Grading Status:** **Ungraded short course** — no letter grades, point totals, or exam weights apply.
* **Gate Progression:** Docker Gates (**DG 0–8**) are sequential readiness checks rather than graded assessments; complete labs (`labs/lab_1_0_baseline.ipynb` through `labs/lab_3_0_starter.ipynb` and downstream module runs) and document blockers via `.github/ISSUE_TEMPLATE/` before opening GitHub issues.
* **SSOT & Advisory Boundary:** Git (`course.yaml` / repo files) is the Single Source of Truth; external GenAI mirrors (`platforms/genai/`) remain advisory only.

---

## 🛡️ Academic Integrity & Open-Access Policy

{{HONOR_SYSTEM_STATEMENT}} Use open-weight local/HPC models (`Ollama`, `vLLM`) where possible; log prompts, verification checks, and run cards in the repository rather than relying on unverified external outputs.

<br>
<hr>
<p align="center">
  <i>Maintained by the <a href="https://github.com/kddresearch">Knowledge Discovery in Databases (KDD) Lab</a> at {{INSTITUTION}}.</i>
</p>
````[cite: 26, 27, 28, 30, 31]
