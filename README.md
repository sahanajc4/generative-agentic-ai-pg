# Executive Post Graduate Certificate in Generative AI & Agentic AI — IIT Kharagpur

Coursework, practice exercises, graded assignments, and capstone project repository for the **[Executive Post Graduate Certificate in Generative AI & Agentic AI](https://www.upgrad.com/cu/executive-post-graduate-in-generative-ai-and-agentic-ai-iit-kharagpur/)** offered by **IIT Kharagpur** (Department of Computer Science & Engineering) in collaboration with **upGrad**.

---

## Program Overview

| Attribute | Details |
| :--- | :--- |
| **Program** | Executive Post Graduate Certificate in Generative AI & Agentic AI |
| **Institution** | Indian Institute of Technology (IIT) Kharagpur — Dept. of CSE |
| **Delivery Partner** | upGrad |
| **Duration** | 8 Months (32 Weeks) |
| **Format** | 100% Live Online, Faculty-Led Sessions + Hands-On Labs & Industry Capstone |
| **Official Course Page** | [upGrad — IIT Kharagpur GenAI & Agentic AI](https://www.upgrad.com/cu/executive-post-graduate-in-generative-ai-and-agentic-ai-iit-kharagpur/) |

---

## Curriculum & Progress Tracker

| Module | Title | Duration | Status | Folder |
| :---: | :--- | :---: | :---: | :--- |
| **Prep** | Core AI & ML Foundations *(Classification Practice)* | Pre-Program | Included | [`Module 1/`](./Module%201/) |
| **Module 1** | Foundations of Generative AI & LLMs | 6 Weeks | Uploaded | [`Module 1/`](./Module%201/) |
| **Module 2** | Advanced Prompting & RAG Systems | 6 Weeks | Uploaded | [`Module 2/`](./Module%202/) |
| **Module 3** | LLM Fine-Tuning & Alignment | 6 Weeks | Placeholder | [`Module 3/`](./Module%203/) |
| **Module 4** | Multimodal & Agentic AI | 6 Weeks | Placeholder | [`Module 4/`](./Module%204/) |
| **Module 5** | Deployment, Optimisation & AI Safety | 8 Weeks | Placeholder | [`Module 5/`](./Module%205/) |
| **Capstone** | Industry Capstone Project | Final Build | Placeholder | [`Capstone Project/`](./Capstone%20Project/) |

---

## Syllabus Breakdown

### Module 1: Foundations of Generative AI & LLMs *(6 Weeks)*
- **AI & Deep Learning Essentials:** Neural network foundations required to reason about modern LLM behaviour.
- **The Transformer Architecture:** Attention, tokenisation, embeddings, and positional encoding — how LLMs process language.
- **Working with Foundation Models:** GPT, Gemini, LLaMA, Mistral — selecting the right model for cost, capability, and constraints.
- **Deliverable:** Understand how transformers work and justify model choices to peers, leaders, and clients.
- **Local Artifacts:** [`Module 1/README.md`](./Module%201/README.md) — `Classification_Models_Exercise.ipynb`, `Grader_Rubric_Classification.xlsx`, `module1_assignement.ipynb` (Prompting, Structured JSON Outputs with Pydantic, ROUGE/BLEU/Cohen's Kappa evaluation using `Qwen/Qwen2.5-1.5B-Instruct`).

### Module 2: Advanced Prompting & RAG Systems *(6 Weeks)*
- **Advanced Prompt Engineering:** Systematic prompting patterns — tool-calling, retrieval-aware prompts, safety prompts, and failure handling.
- **RAG Fundamentals:** Chunking, retrieval architectures, and vector databases for retrieving accurate information.
- **Advanced RAG Techniques:** Hybrid search, re-ranking, evaluation (RAGAS-style thinking), and debugging retrieval failures.
- **Deliverable:** Design RAG systems with measurable, improvable quality.
- **Local Artifacts:** [`Module 2/README.md`](./Module%202/README.md) — `f53bf1f9-9cee-44eb-97cf-d7cad6a9643e-Problem-Statement.pdf`, `a0b1a0d1-2c2a-48d1-9166-32fc3dd24055-Learner-Rubric.xlsx`, `sahanajc_module2_assignment.ipynb` (Chain-of-Thought Reasoning, Plan-and-Solve, Self-Consistency, APE → OPRO, kNN & Bootstrapped Exemplars, and SVAMP transfer using `unsloth/Llama-3.2-3B-Instruct`).

### Module 3: LLM Fine-Tuning & Alignment *(6 Weeks — Placeholder)*
- **Fine-Tuning Fundamentals:** Decision framework for when to fine-tune versus prompt versus use RAG.
- **Parameter-Efficient Fine-Tuning (PEFT):** LoRA, QLoRA, and related methods to fine-tune open models on focused datasets and evaluate gains against baselines.
- **Lab Sprint & Review:** Dataset preparation, training runs, evaluation, and iteration.
- **Deliverable:** Fine-tune models on domain data and evaluate ROI.

### Module 4: Multimodal & Agentic AI *(6 Weeks — Placeholder)*
- **Vision-Language Models & Image Generation:** Multimodal foundations and practical pipelines for text + image understanding and generation.
- **Agentic AI Systems:** Planning, tool use, memory, orchestration (e.g., LangGraph-style workflows), and multi-agent systems.
- **Deliverable:** Build multimodal applications and agentic workflows for real business use cases.

### Module 5: Deployment, Optimisation & AI Safety *(8 Weeks — Placeholder)*
- **Production-Grade RAG & Agentic Orchestration:** Scaling prototypes to production with reliability, failure-mode handling, and iteration loops.
- **Model Serving & API Development:** LLM serving concepts, FastAPI, containerisation, monitoring, and performance baselining.
- **Responsible & Trusted GenAI:** Guardrails, privacy, hallucination handling, cost control, and governance documentation.
- **Industry Capstone Project Integration:** Preparing the signature end-to-end build with faculty mentorship.
- **Deliverable:** Deploy GenAI systems that are production-ready, responsible, and built for real users.

### Industry Capstone Project *(Placeholder)*
- **Domain-Driven Problem Selection:** Real-world challenge across Healthcare, BFSI, Manufacturing, or related domains.
- **Multi-Agent System Design:** Autonomous agents capable of planning, reasoning, tool usage, and task execution via coordinated workflows.
- **End-to-End System Implementation:** Integrating data retrieval, decision logic, monitoring, and ethical safeguards.
- **Evaluation & Performance Metrics:** Measuring system effectiveness with clear KPIs, reliability checks, and operational considerations.
- **Working Prototype & Technical Report:** Functional prototype paired with a structured technical report on architecture, results, and deployment.

---

## Core Portfolio Systems Covered in Program

1. **Enterprise RAG System** — Hybrid search and re-ranking over large document collections with an evaluation pipeline.
2. **Fine-Tuned LLM** — Open-source LLM fine-tuned on domain-specific data with LoRA/QLoRA and served via API.
3. **Multi-Agent System** — Coordinated agents that plan tasks, invoke tools, and execute multi-step workflows end-to-end.
4. **Deployed GenAI API** — Containerized, monitored production API ready for live traffic.
5. **Industry Capstone** — Complete end-to-end system from business problem to deployed solution under IIT Kharagpur faculty mentorship.

---

## Tools & Frameworks

- **ML & LLM Ecosystem:** PyTorch, TensorFlow, Hugging Face (`transformers`, `datasets`, `sentence-transformers`), OpenAI
- **RAG & Agent Orchestration:** LangChain, LlamaIndex, AutoGen, Chroma, Weaviate, Pinecone
- **Serving, Cloud & MLOps:** FastAPI, Streamlit, Docker, AWS (Bedrock, SageMaker, Lambda, S3), GitHub, GitHub Actions, Terraform

---

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── Module 1/
│   ├── README.md
│   ├── Classification_Models_Exercise.ipynb
│   ├── Grader_Rubric_Classification.xlsx
│   └── module1_assignement.ipynb
├── Module 2/
│   ├── README.md
│   ├── a0b1a0d1-2c2a-48d1-9166-32fc3dd24055-Learner-Rubric.xlsx
│   ├── f53bf1f9-9cee-44eb-97cf-d7cad6a9643e-Problem-Statement.pdf
│   └── sahanajc_module2_assignment.ipynb
├── Module 3/
│   ├── README.md
│   └── .gitkeep
├── Module 4/
│   ├── README.md
│   └── .gitkeep
├── Module 5/
│   ├── README.md
│   └── .gitkeep
└── Capstone Project/
    ├── README.md
    └── .gitkeep
```

---

## Running Notebooks Locally or in Colab

1. Notebooks are designed to run smoothly on **Google Colab** (`Runtime > Change runtime type > T4 GPU`) as well as local GPU environments.
2. Each assignment notebook installs its own Python dependencies at the top (`transformers`, `accelerate`, `datasets`, `pydantic`, `rouge_score`, `nltk`, `sentence-transformers`, `scikit-learn`, etc.).
3. Avoid committing `.env` files, API keys, or cached model weights (already excluded in [`.gitignore`](./.gitignore)).
