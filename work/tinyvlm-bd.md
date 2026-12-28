[← Md Sabbir Hossain](https://github.com/SabbiR00009) · [Project repository](https://github.com/SabbiR00009/Capstone) · [Technical report (PDF)](https://github.com/SabbiR00009/Capstone/blob/main/Docs/Result/TinyVLM-BD_Report.pdf)

# TinyVLM-BD

*Bangla–English document understanding · East West University · Team capstone*

A bill calls for a short answer. A handwritten page might need hundreds of words. We wanted one model to handle both, and our first round of training made it much worse at the second task.

## What happened in training

We adapted Gemma 3n E4B with 4-bit QLoRA on a single NVIDIA T4. Across two training stages, we updated **0.95% of the model’s parameters**. Our dataset contained 30,399 records from nine sources, with splits by image and a separate group of Bangla writers reserved for testing.

**Stage 1** taught the model to give short answers to questions about printed documents. When we asked it to transcribe a whole page, it often stopped early. On a fixed sample of English pages, the character error rate rose from 8.3% to 64.5%.

**Stage 2** added handwriting and prescription examples. We kept printed questions in 20% of the training mix so the model would keep practicing short answers. On the same English pages, the error rate fell to 3.6%. Bangla pages remained harder.

![Character error rate on 24 pages per language, from the base model through both training stages. Bangla went from 82.8% to 99.6% to 51.0%. English went from 8.3% to 64.5% to 3.6%.](../assets/handwriting.svg)

*The chart follows the same pages across checkpoints using the results in [Tables 7.3 and 7.4 of our report](https://github.com/SabbiR00009/Capstone/blob/main/Docs/Result/TinyVLM-BD_Report.pdf).*

## What held up on the full evaluation

We evaluated 4,069 test and benchmark examples. These are three results from the final model before conversion to the mobile format.

| Task | Evaluation sample | Result |
| --- | --- | ---: |
| CORD receipt questions | 475 questions | 0.944 ANLS |
| DocVQA document questions | 500 questions | 0.803 ANLS |
| BN-HTRd handwriting | 1,197 lines from 14 unseen writers | 45.4% CER |

**ANLS** measures how closely an answer matches the reference text. Higher is better. **CER** counts character edits relative to the length of the reference. Lower is better.

Handwriting errors varied by writer. We also used synthetic Bangla bills and receipts, so a strong score on those examples leaves a question open about how well the model handles a folded receipt photographed in poor light.

## How the Android app helps people check an answer

1. **Find the page.** The [page ranker](https://github.com/SabbiR00009/Capstone/blob/ec89ba5b5a9c00d686f9e7af69072566ec44c5ab/App/TinyVLMBD/app/src/main/java/com/example/tinyvlmbd/core/Router.kt#L38-L64) gives rare words more weight. A partial match such as **বিল** and **বিলের** gets half the weight of an exact match.
2. **Locate the evidence.** The [evidence finder](https://github.com/SabbiR00009/Capstone/blob/ec89ba5b5a9c00d686f9e7af69072566ec44c5ab/App/TinyVLMBD/app/src/main/java/com/example/tinyvlmbd/core/EvidenceFinder.kt) checks the answer against one or two adjacent lines of the transcript. It tries text, numbers and approximate matches in that order.
3. **Signal uncertainty.** In our evaluation, 93% of answers at or above a mean token probability of 0.85 were correct. Below that threshold, only 53% were correct. The app flags uncertain answers so the reader can check the original page.

A matching line can still contain a transcription error. That matters especially for names and numbers.

[Training notebooks](https://github.com/SabbiR00009/Capstone/tree/main/Notebooks) · [Full evaluation](https://github.com/SabbiR00009/Capstone/blob/main/Notebooks/07-tinyvlm-bd-final-evaluation.ipynb) · [Android source](https://github.com/SabbiR00009/Capstone/tree/main/App/TinyVLMBD) · [GGUF weights](https://huggingface.co/sabbir00009/tinyvlm-bd-gguf)

*I worked with Afsana Akter Mim, Farhatun Nahar Priya and Md Ariful Islam Opi under the supervision of Dr. Taskeed Jabid.*
