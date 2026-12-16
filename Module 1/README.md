# Module 1: Foundations of Generative AI & LLMs

**Duration:** 6 Weeks  
**Curriculum Focus:**
- **AI & Deep Learning Essentials:** Neural network foundations needed to reason about modern LLM behaviour.
- **The Transformer Architecture:** Attention, tokenisation, embeddings, and positional encoding mechanics.
- **Working with Foundation Models:** Model selection across GPT, Gemini, LLaMA, and Mistral based on cost, capability, and constraints.

---

## Files in This Folder

| File | Type | Description |
| :--- | :--- | :--- |
| [`module1_assignement.ipynb`](./module1_assignement.ipynb) | Graded Assignment | **Prompting, Structured Outputs, and Evaluation** (50 marks total) using `Qwen/Qwen2.5-1.5B-Instruct` |
| [`Classification_Models_Exercise.ipynb`](./Classification_Models_Exercise.ipynb) | Practice Exercise | Un-graded foundational ML exercise (100 indicative marks) — Binary (Breast Cancer) & Multiclass (Wine) classification |
| [`Grader_Rubric_Classification.xlsx`](./Grader_Rubric_Classification.xlsx) | Rubric | Automated grading criteria & checkpoints for the classification practice exercise |

---

## Assignment Breakdown (`module1_assignement.ipynb`)

1. **Section 1 — Few-Shot Prompting for Sentiment Classification (17 marks):**
   - Dataset: GLUE SST-2 (`nyu-mll/glue`)
   - Tasks: Implement `build_zero_shot_prompt`, `build_few_shot_prompt`, `get_model_response`, `predict_label`, and compare zero-shot vs. few-shot accuracy.
2. **Section 2 — Structured Extraction with Pydantic + Validated JSON (17 marks):**
   - Dataset: Customer Support Tickets (`Tobi-Bueck/customer-support-tickets`)
   - Tasks: Define `TicketExtraction` Pydantic schema (`category`, `urgency`), implement `extract_ticket_info`, and validate extracted JSON predictions.
3. **Section 3 — Evaluation Metrics: ROUGE, BLEU, Cohen's Kappa (16 marks):**
   - Dataset: CNN/DailyMail (`abisee/cnn_dailymail`)
   - Tasks: Compute ROUGE (`rouge_score`) and BLEU (`nltk`), evaluate summary pairs, and implement `compute_cohens_kappa` (`Po = 0.75`, `Pe = 0.3333`, `Cohen's Kappa = 0.625`).

## Practice Exercise Breakdown (`Classification_Models_Exercise.ipynb`)

- **Part 1 — Binary Classification (Breast Cancer Wisconsin):** Logistic Regression, KNN, Decision Tree, and SVM tuned with `GridSearchCV`, prioritizing malignant recall (`>= 0.95`) and precision (`>= 0.60`), plus threshold tuning.
- **Part 2 — Multiclass Classification (Wine Cultivars):** Classical classifiers plus Multi-Layer Perceptron (`MLP`), macro-averaged F1 comparison, CV stability, and underfitting/overfitting study.
