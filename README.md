<h1 align="center">Akash Sharma</h1>
<p align="center"><b>AI / LLM Evaluation · Rubric &amp; Benchmark Design · AI Training Data</b></p>

<p align="center">
  <a href="https://linkedin.com/in/akash-sharma280"><img src="https://img.shields.io/badge/LinkedIn-akash--sharma280-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:akash280442@gmail.com"><img src="https://img.shields.io/badge/Email-akash280442%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Based%20in-Delhi%2C%20India%20(IST)-555" alt="Location">
  <img src="https://img.shields.io/badge/Open%20to-AI%20evaluation%20roles-2ea44f" alt="Open to roles">
  <a href="Akash-Sharma-AI-Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-13294B" alt="Resume PDF"></a>
</p>

---

I design the rubrics, benchmarks and datasets that decide whether a model is right, wrong, or confidently wrong. My work sits where model output meets a human judgment call: writing pass/fail criteria two reviewers apply the same way, catching hallucinations and reasoning gaps, evaluating agents step by step, and turning messy data into something a training pipeline can trust.

I also build the small, tested Python tools that make that work repeatable. Everything below runs offline, has a test suite and CI, and is MIT licensed.

### What I work on

**Rubrics and benchmarks.** Yes/no and weighted criteria, required checks, edge-case rules, and wording calibrated until reviewers agree. Benchmarks built to separate real reasoning from fluent filler.

**LLM evaluation and auditing.** Reasoning quality, factual accuracy and domain relevance. Hallucination detection, bias and failure-mode analysis, SFT and RLHF-style feedback, prompt engineering and response tuning.

**Scientific-coding benchmarks.** Authored and reviewed Python / Jupyter notebooks in computational physics and materials science: golden reference solutions, unit tests and per-sub-problem rubrics, pass rates calibrated against model-failure targets, test suites hardened with mutation testing, and strict reproducibility and self-containedness.

**Agent tasks.** Built command-line tasks for coding agents as containerised Docker environments with task specifications, reference solution scripts and pytest verification suites, calibrated to expose long-horizon and error-recovery failures. Evaluated long-horizon coding-agent runs for progress, regressions and code quality, and wrote mechanical-engineering multiple-choice items with distractors built from common calculation mistakes.

**Agents and multimodal data.** Evaluated web-browsing agents for retrieval accuracy and reasoning flow. Annotated image, PDF and video data for multimodal training.

**Training data.** Sourced, cleaned and structured numerical datasets into pipeline-ready formats, with licence screening (CC BY 4.0, MIT, Apache 2.0 and CC0 in, NC and SA out).

### Featured: LLM Evaluation Playbook

[**llm-eval-playbook**](https://github.com/akashsharma31/llm-eval-playbook) collects eight practical guides and three templates from my evaluation work: writing rubrics two reviewers agree on, a 28-mode failure taxonomy, hallucination audits, web-agent evaluation, multimodal annotation QC, dataset sourcing and licensing, fair prompt comparisons, and scientific-coding task design. Each guide links to the tool below that automates its mechanical part.

### Projects

**Evaluating model output**

| Repo | What it does |
| --- | --- |
| [rubric-kit](https://github.com/akashsharma31/rubric-kit) | Rubrics as YAML, strict scoring with required items, and reviewer agreement (percent agreement, Cohen's kappa, per-item disagreement report) |
| [claim-check](https://github.com/akashsharma31/claim-check) | Flags numbers, dates and names in a model answer that the source text does not support. Deterministic, no API key |
| [prompt-ab-test](https://github.com/akashsharma31/prompt-ab-test) | Is prompt B really better than prompt A? Paired sign test, bootstrap confidence interval and a Holm-corrected leaderboard from scored outputs |

**Agents, multimodal and benchmarks**

| Repo | What it does |
| --- | --- |
| [web-agent-eval](https://github.com/akashsharma31/web-agent-eval) | Scores logged web-browsing agent trajectories: answer correctness, required sources visited, loops, and answers given without evidence |
| [annotation-qc](https://github.com/akashsharma31/annotation-qc) | Quality checks for image-box and video-segment annotation exports, with IoU-based agreement between annotators |
| [notebook-eval-tasks](https://github.com/akashsharma31/notebook-eval-tasks) | Template and checker for scientific-coding evaluation tasks: problem, golden solution, unit tests, rubric and notebook, with two worked examples |
| [terminal-task-kit](https://github.com/akashsharma31/terminal-task-kit) | Template, linter and Docker runner for terminal-based coding-agent tasks: the oracle must pass, doing nothing must fail. Three example tasks |
| [long-horizon-eval](https://github.com/akashsharma31/long-horizon-eval) | Milestone scoring for long agent runs: partial credit, where the run first went wrong, late regressions, stalls and budget overruns |
| [mechanical-mcq-bench](https://github.com/akashsharma31/mechanical-mcq-bench) | 40 original mechanical-engineering MCQs with distractors built from real mistakes, every numeric key checked by code, plus item-writing lint and item analysis |

**Training data**

| Repo | What it does |
| --- | --- |
| [dataset-validator](https://github.com/akashsharma31/dataset-validator) | Schema, threshold, encoding, metadata and duplicate checks for numerical CSV datasets before they enter a pipeline |
| [dataset-license-gate](https://github.com/akashsharma31/dataset-license-gate) | Normalises licence strings to SPDX and sorts sources into allowed, blocked and needs review |

### How I evaluate a model answer

1. Write the rubric first: 3 to 6 yes/no checks, the critical ones marked required.
2. Ground it: every number, date and name traced to the source.
3. Calibrate: two reviewers, measure agreement, reword the items they split on.
4. Compare fairly: paired items, a significance test, and a confidence interval before calling a prompt or model better.
5. Write down the failure modes, not just the score.

### Experience

**AI / LLM Evaluation & Data Specialist**, Turing (remote), Oct 2025 to Jun 2026
Rubric design, LLM evaluation and benchmarking, output auditing, prompt tuning, multimodal annotation, web-agent evaluation, scientific-coding and terminal-agent tasks, long-horizon agent evaluation, domain MCQ authoring.

**AI / LLM Evaluation & Data Specialist**, Mercor (remote, contract), Mar 2026 to Apr 2026
Dataset sourcing and curation, structuring and validation, licence compliance for LLM training data.

### Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

### Education

Master of Computer Applications (MCA) · Bachelor of Computer Applications (BCA) · Diploma in Mechanical Engineering

### Availability

Open to AI evaluation, LLM data and applied-AI roles, remote or hybrid. Based in Delhi, India (IST, UTC+5:30), used to working across US and European hours.
