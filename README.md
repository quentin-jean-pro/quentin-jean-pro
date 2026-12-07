# Hi there, I'm Quentin JEAN 👋

### 🚀 AI Engineer & R&D Researcher | Agentic Systems (MCP), Predictive Control (MPC) & MLOps

<p align="left">
  <a href="https://linkedin.com/in/quentin-jean-9279a82a8"><img src="https://img.shields.io/badge/LinkedIn-Quentin%20JEAN-0077b5?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="mailto:quent.jr@free.fr"><img src="https://img.shields.io/badge/Email-quent.jr%40free.fr-blue?style=flat-square&logo=gmail" alt="Email" /></a>
  <a href="https://quentin-jean-pro.github.io/portfolio/"><img src="https://img.shields.io/badge/Web-Live%20Portfolio-6366f1?style=flat-square&logo=googlechrome" alt="Portfolio" /></a>
  <a href="https://quentin-jean-pro.github.io/portfolio/assets/cv/CV_Quentin_JEAN_FR.pdf"><img src="https://img.shields.io/badge/CV-Télécharger%20PDF-10b981?style=flat-square&logo=adobeacrobatreader" alt="CV" /></a>
</p>

Welcome to my engineering profile. I design and build **cyber-physical AI systems**, **agentic architectures (FastMCP & LangGraph)**, and **predictive control engines (MPC)** backed by rigorous software engineering standards (automated testing, MLOps, reproducible pipelines).

---

## 👨‍💻 About Me

I am a Software & AI Engineer passionate about **bridging physical engineering and intelligent cognitive architectures**. My focus is building robust, production-grade AI systems that solve complex industrial challenges through:
- **Agentic Architectures & MCP:** Designing distributed, multi-agent systems using the **Model Context Protocol (FastMCP)** and **LangGraph**, where the LLM qualifies intent and a deterministic supervisor keeps control of actuation, with measured, replayable evaluations.
- **Predictive Control (MPC) & Optimization:** Developing hybrid AI models and metaheuristics (Slime Mould Algorithm, Pareto frontiers) to optimize multi-objective trade-offs between energy consumption and comfort.
- **MLOps & Industrialization:** Implementing rigorous software engineering standards (Kedro pipelines, Bayesian hyperparameter tuning, strict linting with Ruff, automated Pytest suites).

🎓 **Education:** CY Tech (Master of Engineering in Computer Science & AI) · Reykjavík University (International AI & Deep Learning semester) · Lycée Condorcet (Classes Préparatoires MP).  
💼 **Experience:** Research & AI Engineer Apprentice at **Vestaclim** (in collaboration with **ARMINES - Mines Paris**) · Cybersecurity Engineering Intern at **Emeria**.

---

## 🛠️ Tech Stack & Tooling

| Domain | Technologies & Libraries |
| :--- | :--- |
| **Agentic AI & LLMs** | Model Context Protocol (MCP / FastMCP), LangGraph, LangChain, Gemini API, OpenAI-compatible APIs, Llama 3 (Ollama), LLM evaluation (record/replay) |
| **Control & Estimation** | Model Predictive Control (MPC), System Identification, Extended Kalman Filter, Adjoint Gradients, Multi-Objective Optimization, PyTorch, SciPy |
| **MLOps & Engineering** | Kedro, LightGBM, Hyperopt (TPE), Pytest, Ruff, Pre-commit, Docker, Git |
| **Deep Learning & Vision** | PyTorch, Torchvision, Vision Transformers (CrossViT), GPU CUDA, Transfer Learning |
| **Databases & Telemetry** | DuckDB (Vector cosine search), InfluxDB (Time-series telemetry), PostgreSQL, SQL |
| **Web & Serving** | Streamlit, FastAPI, HTML5/CSS3 (Glassmorphism), Vanilla JS, Plotly |

---

## 🌟 Featured Repositories

### 1. 🖥️ [`agentic-datacenter-mcp`](https://github.com/quentin-jean-pro/agentic-datacenter-mcp)
> **Governed LLM agent for GPU-cluster operations: the LLM proposes, a deterministic supervisor decides.** FastMCP server exposing *read* and *intent* tools only (no actuation), server-side identity, bounded self-expiring intents with RBAC, priority by source and SQLite audit; LangGraph agent with multi-provider LLM client (Gemini, OpenAI-compatible) and per-space embedding memory. **15/15 live scenarios** scored on supervisor state (incl. prompt injections), replayed in CI from recorded cassettes, no API key.
> `FastMCP` · `LangGraph` · `LLM Governance` · `Gemini` · `DuckDB` · `Evaluation in CI`

### 2. ⚡ [`mpc-battery-thermal-management`](https://github.com/quentin-jean-pro/mpc-battery-thermal-management)
> **Li-ion thermal management on real data (Warwick LG M50 cells with internal thermocouple).** Grey-box electro-thermal model identified on one cell and validated on two unseen ones (identifiability checked via Fisher information); EKF estimating **core temperature to 0.23 °C RMS** from current, voltage and casing temperature only; economic MPC with a hand-written adjoint gradient (~40 ms solve) and a deterministic safety filter. At 38 °C: same charging speed as a well-tuned BMS with **24 % less cooling energy**.
> `System Identification` · `PyTorch` · `Kalman Filter` · `Model Predictive Control` · `Adjoint Gradients` · `Real Data`

### 3. 🛠️ [`mlops-purchase-pipeline`](https://github.com/quentin-jean-pro/mlops-purchase-pipeline)
> **MLOps course project: from notebook to Kedro pipelines** (loading, processing, training) with Hyperopt TPE tuning of LightGBM on stratified cross-validation of the training set, Pytest, Ruff, CI and Docker. A test-set leakage in the tuning was found and fixed on review.
> `Kedro` · `LightGBM` · `Hyperopt` · `Pytest` · `Docker`

### 4. 🥗 [`multiagent-nutrition-nlp`](https://github.com/quentin-jean-pro/multiagent-nutrition-nlp)
> **12-node LangGraph multi-agent coach on a local Llama 3**: a planner calls only the needed experts, calories come from dataset tools (with `RapidFuzz` food matching) instead of LLM arithmetic, and two critic nodes send plans back for correction. 5 automated end-to-end scenarios.
> `LangGraph` · `Llama 3` · `RapidFuzz` · `Multi-Agents` · `Ollama`

### 5. 🌿 [`crossvit-botanical-vision`](https://github.com/quentin-jean-pro/crossvit-botanical-vision)
> **CrossViT implementation** (dual-branch multi-scale Vision Transformer) with Attention Rollout and an IoU-regularised loss that pushes attention onto plant tissue rather than stamps and labels on digitised herbarium sheets. Implementation and tests only; no training results published.
> `PyTorch` · `CrossViT` · `Vision Transformers` · `Attention Rollout`

### 6. 🌧️ [`weather-prediction-app`](https://github.com/quentin-jean-pro/weather-prediction-app)
> **Next-day rain prediction on 145,460 Australian observations** (49 stations): per-station imputation, circular wind encoding, 5 models compared (XGBoost best, ROC-AUC 0.90, F1 0.64), SHAP explanations and an interactive Streamlit app.
> `Streamlit` · `Scikit-Learn` · `XGBoost` · `SHAP` · `Keras`

---

## 🌐 Interactive Portfolio

Discover detailed, 6-point interactive case studies for every project on my live portfolio:  
👉 **[quentin-jean-pro.github.io/portfolio](https://quentin-jean-pro.github.io/portfolio/)**

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=quentin-jean-pro&show_icons=true&theme=tokyonight&hide_border=true" alt="Quentin's GitHub Stats" />
</p>

