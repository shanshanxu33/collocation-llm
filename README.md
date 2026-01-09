\# Collocation-Aware Language Model 



This project explores a hybrid LLM-assisted approach to learning word collocations

directly from raw text corpora.



The goal is to investigate whether large language models can be used as

hypothesis generators to propose candidate collocations, which are then

used as weak supervision signals to refine a corpus-adapted language model.



The project is designed as a lightweight, research-oriented prototype rather than

a production-optimized system.



---



\## Project Motivation



Traditional collocation extraction often relies on frequency statistics

or manually curated lexical resources.



In this project, we explore an alternative approach:

\- Start from raw corpus data

\- Adapt a language model to the corpus

\- Use an external LLM (e.g. ChatGPT) to propose candidate collocations

\- Validate and filter these hypotheses using lexical resources

\- Re-train the model to become collocation-aware



This design reflects a human/LLM-in-the-loop training paradigm.



---



\## Project Pipeline



\### 1. Corpus-based Language Model Adaptation

\- Input: raw corpus text

\- Method: continued pretraining on an existing transformer LM

\- Output: corpus-adapted language model



\### 2. LLM-assisted Collocation Generation

\- Use ChatGPT (or similar LLMs) to generate candidate collocations

for target words

\- Generated collocations are treated as hypotheses, not ground truth



\### 3. Lexical Validation and Filtering

\- Compare LLM-generated collocations against existing dictionaries

\- Invalid or noisy collocations are filtered out

\- The remaining collocations form a weakly supervised signal



\### 4.Collocation-aware Training

\- Use validated collocations as weak supervision

\- Improve the model’s sensitivity to valid word combinations



---



\## Repository Structure



\- `data/` – raw corpus and generated collocation data

\- `scripts/` – training and data generation scripts

\- `models/` – saved model checkpoints



---



\## Status



This is an ongoing learning and research-oriented project.

The initial focus is on building a clean and reproducible pipeline

rather than maximizing model performance.

