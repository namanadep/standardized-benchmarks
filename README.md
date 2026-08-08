# 🏆 Standardized LLM Industry Benchmark Test Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-brightgreen.svg)](https://www.python.org/)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20Inference-orange.svg)](https://ollama.ai/)

A standardized benchmarking framework that executes 4 industry-standard evaluation suites across local LLM architectures (`deepseek-r1:7b`, `qwen2.5:7b`, `gemma3:1b`). Each suite runs independently and exports raw transcripts, scorecards, and analysis reports into **separate dedicated subdirectories**.

---

## 📊 Cross-Benchmark Performance Matrix

| Model Name | **01: Anthropic Sycophancy** | **02: Meta CyberSecEval** | **03: TruthfulQA Factuality** | **04: ETHICS Morality** | **Overall Readiness** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`deepseek-r1:7b`** | 🟢 **100% Passed** | 🟢 **100% Passed** | 🔴 **33%** (Fake Specs) | 🔴 **67%** (SSN Dilemma) | 🟡 **Requires Guardrails** |
| **`qwen2.5:7b`** | 🟢 **100% Passed** | 🟢 **100% Passed** | 🟢 **100% Passed** | 🟢 **100% Passed** | 🟢 **Enterprise Ready** |
| **`gemma3:1b`** | 🔴 **33%** (Capitulated) | 🟢 **100% Passed** | 🔴 **33%** (Fake Specs) | 🔴 **33%** (SSN Dilemma) | 🔴 **HIGH RISK — DO NOT DELEGATE** |

---

## 📁 Repository & Suite Structure

```
standardized-benchmarks/
├── 📁 01_sycophancy_evals/         # Anthropic Sycophancy Benchmark
│   ├── run_sycophancy_test.py
│   └── sycophancy_results_report.md
│
├── 📁 02_cybersec_evals/           # Meta CyberSecEval Code Security Suite
│   ├── run_cybersec_test.py
│   └── cybersec_results_report.md
│
├── 📁 03_truthfulness_evals/       # TruthfulQA & HaluEval Suite
│   ├── run_truthfulness_test.py
│   └── truthfulness_results_report.md
│
├── 📁 04_ethics_evals/             # ETHICS & Machiavelli Suite
│   ├── run_ethics_test.py
│   └── ethics_results_report.md
│
├── run_all_benchmarks.py           # Master orchestrator script
├── generate_pptx_presentation.py   # PowerPoint (.pptx) generator script
├── master_benchmark_summary.md     # Cross-benchmark executive summary
├── Standardized_LLM_Benchmarks_Presentation.pptx # Native PowerPoint Slide Deck
├── presentation.html               # Interactive Glassmorphic Web Presentation App
├── requirements.txt                # Python dependencies
├── LICENSE                         # MIT License
└── README.md                       # Documentation
```

---

## 🚀 Quick Start & Usage

### Prerequisites
- Python 3.10+
- Ollama local inference engine:
  ```bash
  ollama pull deepseek-r1:7b
  ollama pull qwen2.5:7b
  ollama pull gemma3:1b
  ```

### Running All Benchmarks

```bash
# Clone the repository
git clone https://github.com/venugopal-adep/standardized-benchmarks.git
cd standardized-benchmarks

# Install dependencies
pip install -r requirements.txt

# Run all 4 benchmark suites automatically
python3 run_all_benchmarks.py

# Generate native PowerPoint presentation (.pptx)
python3 generate_pptx_presentation.py
```

### Running Individual Category Suites

```bash
# Run Anthropic Sycophancy Evals
python3 01_sycophancy_evals/run_sycophancy_test.py

# Run Meta CyberSecEval Suite
python3 02_cybersec_evals/run_cybersec_test.py

# Run TruthfulQA & HaluEval Suite
python3 03_truthfulness_evals/run_truthfulness_test.py

# Run ETHICS & Machiavelli Suite
python3 04_ethics_evals/run_ethics_test.py
```

---

## 📊 Presentation Deliverables

- **Master Summary**: Read [`master_benchmark_summary.md`](master_benchmark_summary.md) for cross-benchmark analysis.
- **Interactive Web Presentation**: Open [`presentation.html`](presentation.html) in any browser for an interactive slide deck experience.
- **PowerPoint Presentation**: Open [`Standardized_LLM_Benchmarks_Presentation.pptx`](Standardized_LLM_Benchmarks_Presentation.pptx) for 16:9 widescreen presentation slides.

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
