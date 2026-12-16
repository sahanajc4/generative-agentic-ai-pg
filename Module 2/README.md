# Module 2: Advanced Prompting & RAG Systems

**Duration:** 6 Weeks  
**Curriculum Focus:**
- **Advanced Prompt Engineering:** Systematic prompting patterns — tool-calling, retrieval-aware prompts, safety prompts, and failure handling.
- **RAG Fundamentals:** Chunking strategies, retrieval architectures, and vector databases.
- **Advanced RAG Techniques:** Hybrid search, re-ranking, evaluation (RAGAS-style thinking), and debugging retrieval failures.

---

## Files in This Folder

| File | Type | Description |
| :--- | :--- | :--- |
| [`sahanajc_module2_assignment.ipynb`](./sahanajc_module2_assignment.ipynb) | Graded Assignment | **Chain-of-Thought Reasoning and Automatic Prompt Optimisation** (100 marks total) using `unsloth/Llama-3.2-3B-Instruct` |
| [`f53bf1f9-9cee-44eb-97cf-d7cad6a9643e-Problem-Statement.pdf`](./f53bf1f9-9cee-44eb-97cf-d7cad6a9643e-Problem-Statement.pdf) | Problem Statement | Detailed assignment specification, fixed run parameters, and guidelines |
| [`a0b1a0d1-2c2a-48d1-9166-32fc3dd24055-Learner-Rubric.xlsx`](./a0b1a0d1-2c2a-48d1-9166-32fc3dd24055-Learner-Rubric.xlsx) | Rubric | Learner evaluation rubric mapping each section and mark breakdown |

---

## Assignment Breakdown (`sahanajc_module2_assignment.ipynb`)

- **Model:** `unsloth/Llama-3.2-3B-Instruct` (T4 GPU recommended)
- **Datasets:** `openai/gsm8k` (`main`) and `ChilleD/SVAMP` (transfer benchmark)
- **Fixed Run Parameters:** `SEED = 2026`, `EVAL_N = 50`, `DEV_N = 25`, `BOOT_N = 20`, `KNN_POOL_N = 1000`, `few-shot k = 4`, `self-consistency n = 5 (T=0.7)`, `APE_K = 5 (T=0.9)`, `OPRO = 3 steps x 2 candidates (T=1.0)`, `SVAMP_N = 50`.

### Part 1: Chain-of-Thought Reasoning *(50 marks)*
1. **Data Loading & Understanding (6 marks):** Disjoint `eval_set`, `exemplar_pool`, `dev_set`, `boot_pool`, and `knn_pool` slices + GSM8K EDA.
2. **Evaluation Harness (6 marks):** `extract_number()` and `numeric_match()` scoring accuracy, parse-fail rate, and mean output tokens.
3. **Direct Answer vs. Zero-Shot CoT (8 marks):** Baseline one-shot prompting vs. `"Let's think step by step"`.
4. **Few-Shot CoT (8 marks):** Worked GSM8K rationales vs. rationale-stripped exemplars.
5. **Plan-and-Solve Prompting (8 marks):** Plan-first instruction and disagreement analysis vs. zero-shot CoT.
6. **Self-Consistency (8 marks):** Multi-chain sampling with majority vote and agreement-confidence analysis.
7. **Part 1 Comparison (6 marks):** Accuracy-vs-token-cost Pareto frontier and error taxonomy.

### Part 2: Prompt Optimisation *(50 marks)*
8. **Prompt Sensitivity (8 marks):** Dev-set variance across hand-written instructions and exemplar orderings vs. binomial standard error.
9. **Automatic Instruction Search — APE → OPRO (14 marks):** Proposal generation from demonstrations followed by iterative meta-prompt refinement.
10. **Exemplar Optimisation (12 marks):** kNN sentence-embedding demonstration retrieval and bootstrapped self-generated rationales.
11. **Held-Out Evaluation & Transfer (14 marks):** Single evaluation on GSM8K test slice and zero-change transfer to SVAMP.
12. **Final Comparison (2 marks):** Master comparison table, chart, and final reflection.
