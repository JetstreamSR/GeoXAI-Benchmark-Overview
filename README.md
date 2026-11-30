# GeoXAI Benchmark

**A Case-Grounded Benchmark for Evaluating LLM-Based GeoXAI Agents**

**Author:** Yi Zhao  
**Institution:** Technical University of Munich — Chair of Cartography and Visual Analytics  
**Master's thesis grade:** 1.3 (sehr gut / very good)

Can a language model interpret a geospatial model's explanation, and which evidence helps it answer correctly? GeoXAI Benchmark tests this on **509 questions from 26 research cases**. The same questions are posed to five language models under five evaluation conditions, with two repetitions per condition.

This repository is the **public project showcase**. The source repository is temporarily private while we prepare the work for journal submission. The [illustrated project overview (PDF)](GeoXAI_Benchmark_Project_Overview_v3.pdf) is a condensed and updated version of my master's thesis defense presentation. Pages 15–20 show the results console and a question-level evidence trace.

## How the question bank is built

Each case starts with a source publication, a prepared CSV and a saved GeoXAI Agent analysis. A generator proposes questions and a judge checks them against the benchmark rules. A shared protocol and machine-readable schemas specify the required fields, including the reference answer and its supporting evidence. Reviewers can inspect a sample of the frozen bank in the web console.

## What each condition can use

| Evaluation condition | Evidence and capabilities available during answering |
|---|---|
| LLM only | The question and, in the final selection step, its answer choices. |
| LLM + Data | A preview of two real CSV rows. The model can request original rows and columns from the local file as needed. |
| LLM + Data + Tools | The same CSV access plus tools for calculations, statistics and model explanations. |
| LLM + Data + Tools + Knowledge Base | The same data and tools plus external evidence retrieved for that question. |
| Full Agent | The GeoXAI Agent can use its saved case analysis, perform further calculations and consult the same retrieved evidence as the knowledge-base condition. |

Across all five conditions, the model analyses the question before seeing the choices. It then selects an answer using its analysis and the evidence available in that condition.

## What the web console shows

- **Changes between conditions.** Results pairs answers to the same question from the same model and repetition. For Claude Haiku 5.5, adding tools to CSV access changed 274 wrong answers to correct and 64 correct answers to wrong across 1,018 paired answers. That is a net gain of 210 correct answers, or 20.6 percentage points (PDF, p. 17).
- **Stability and token use.** Results shows how often a model selected the same option in both rounds and how often it was correct in both. It also compares accuracy with mean input and output tokens per answer on matched records. Full Agent's one-time case preparation is reported separately. Its token use was unrecorded in the comparison shown on page 18.
- **Evidence behind an answer.** In Case Explorer, selecting a question, model and repetition opens the saved answer, reference evidence and recorded operations. Page 20 follows one answer about the Xilingol grassland case (XG09) back to the evidence for the fourth- and fifth-ranked features in a global SHAP analysis.
- **Resuming interrupted evaluations.** The console reuses compatible saved answers. It distinguishes a final model failure scored as zero from a temporary service or tool failure that can be retried.
