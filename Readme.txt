MSc Individual Project — Unlocking Legal Temporal Reasoning: Evaluating LLMs on ToT-Style Benchmarks with LegalBench
-------------------------------------------------------

This repository contains the full pipeline and experimental framework for the MSc thesis titled:

"Unlocking Legal Temporal Reasoning:Evaluating LLMs on ToT-Style Benchmarks with LegalBench"

The project explores how well open-weight LLMs handle temporal and legal reasoning over real-world documents such as CUAD contracts, GDPR regulation, the EU AI Act, and the LegalBench benchmark.

-------------------------------------------------------
📁 DIRECTORY STRUCTURE
-------------------------------------------------------

1. Data PreProcessing/
----------------------
Contains preprocessing notebooks used to convert raw legal sources into QA pairs using the ToT framework.

- `Combined_Custom_Temporal_Dataset.ipynb` – Combines QA pairs from all sources (CUAD, GDPR, AI Act) into a single benchmark.
- `CUAD_PreProcessing.ipynb` – Extracts temporal clauses and generates ToT-style QA pairs from the CUAD dataset.
- `GDPR_EU_AI_Act_PreProcessing.ipynb` – Parses GDPR and EU AI Act PDFs into structured QA pairs aligned with ToT categories.

2. Datasets/
------------
Raw legal source documents:
- `CUAD_v1/` – Raw contracts and annotations from the [Contract Understanding Atticus Dataset (CUAD)](https://www.atticusprojectai.org/cuad).
- `EU AI-Act.pdf` – Official English version of the [European Union Artificial Intelligence Act](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ:L_202401689).
- `GDPR.pdf` – Official English version of the [General Data Protection Regulation (GDPR)](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32016R0679).

3. Processed Datasets/
----------------------
Final QA pair datasets used for benchmarking:
- `ToT_QA_CUAD_GDPR_EUAIAct_Combined.csv` – Unified benchmark combining all ToT-style questions.
- `ToT_style_QA_from_CUAD.csv` – QA pairs generated from CUAD contracts.
- `ToT_style_QA_from_GDPR_EU_AI_Act.csv` – QA pairs extracted from GDPR and EU AI Act clauses.

4. Evaluating LLMs/
-------------------
Evaluation notebooks and results.

▶ Evaluation on Custom Benchmark/
- `Prompting_LLMs_on_Benchmark_QA_Pairs.ipynb` – Applies three prompting strategies (Zeroshot, Fewshot, CoT) on the custom dataset using Ollama models.
- `Evaluating_Benchmark_Performance_of_LLMs.ipynb` – Uses Accuracy, EM, F1, and BERTScore to evaluate predictions.
- `Evaluation Results/` – Stores raw and aggregated results:
   • `ollama_llm_prompting_results.csv`
   • `ollama_models_category_level_metrics.csv`
   • `ollama_models_evaluation_metrics.csv`

▶ Evaluation on Legal Bench/
- `Prompting_LLMs_on_LegalBench_QA_Pairs.ipynb` – Phase 1: Inference using official LegalBench prompts. Phase 2: Inference using Zeroshot, Fewshot, and CoT prompts.
- `Evaluating_LegalBench_Performance_of_LLMs.ipynb` – Uses official LegalBench `evaluate()` function + EM for comparison.
- `legalbench_fewshot_blocks.csv` – Pre-computed fewshot examples for each task category.
- `legalbench_prompts_all.csv` – Full LegalBench dataset with original prompts.
- `legalbench_prompts_10per_task.csv` – Sampled 10 QA pairs per task for evaluation.

↳ legalbench/ - Cloned copy of the official LegalBench GitHub repository: https://github.com/HazyResearch/legalbench

↳ Evaluation Results/
   ▸ Normal/ – Scores using official prompts only
     • `legalbench_llm_task_scores.csv`
     • `legalbench_llm_category_scores.csv`
     • `legalbench_ollama_llm_prompting_results.csv`
   ▸ Prompt Engineering/ – Scores using 3 engineered prompts
     • `legalbench_llm_prompt_engineering_task_scores.csv`
     • `legalbench_llm_prompt_engineering_category_scores.csv`
     • `legalbench_ollama_llm_prompt_engineering_results.csv`

5. Final Presentation/
----------------------
- `AmmarArfan_K24101506_AlbertMoreno_Final_Presentation_2024-25.pdf` – Final MSc presentation slides in PDF.

6. requirements.txt - A plain text file listing all required Python packages needed to run the code in this repository.
- instal using: `pip install -r requirements.txt`
  
-------------------------------------------------------
 Prompting Strategies Used
-------------------------------------------------------
- **Zeroshot** – Single-instruction prompt with no examples.
- **Fewshot** – Injects 5 in-context QA examples before the target.
- **Chain-of-Thought (CoT)** – Encourages step-by-step legal reasoning.

-------------------------------------------------------
 Evaluation Metrics
-------------------------------------------------------
- Official LegalBench Metric (`evaluate()`) for legalbench
- Exact Match (EM)
- Accuracy, Precision, Recall, F1, BERTScore (for custom ToT datasets)

-------------------------------------------------------
 Citation
-------------------------------------------------------
If using this project, please cite:
> Ammar Arfan, MSc Dissertation, King’s College London, 2025
-------------------------------------------------------