# Darb — Fares and Refunds Assistant

## Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at SDAIA Academy.

[SDAIA Academy on GitHub](https://github.com/SDAIAAcademy)

## Overview

A bilingual (Arabic and English) customer support assistant for Darb's synthetic transport network. It answers fare and discount questions using policy documents, checks trip status, assesses preliminary refund eligibility through Python rules, and supports complaint tickets with explicit confirmation.

## Tools and approach

- Google Colab and Python
- Groq: `openai/gpt-oss-20b`
- LangChain, Hugging Face multilingual embeddings, and ChromaDB for RAG
- Pydantic for structured complaint extraction
- Official Darb trip-status and ticket tools
- Gradio for the chat interface

The notebook loads 14 active policy pages (40 sections) from the [SDAIA Academy course repository](https://github.com/SDAIAAcademy/ae-203). Policy answers include section citations. Missing information is handled through clarification or abstention. Refund decisions are calculated by Python rather than the language model.

## How to run

1. Open the project notebook (`.ipynb`) in Google Colab.
2. Create a Colab secret named `GROQ_API_KEY` and enable notebook access.
3. Run all cells in order. The notebook installs dependencies and obtains the course data and tools.
4. Open the Gradio link displayed by the last cell. This is a temporary demo link.

Use synthetic data only. Do not expose API keys or personal information.

## Workflow and usage

- For a fare or discount question, the agent calls `search_policies`. A multilingual semantic similarity search retrieves the top 4 policy chunks by default. The LLM generates a grounded answer with policy citations.
- For a specific trip or refund request, the agent calls `process_trip_request`. A Pydantic schema extracts the details, the Darb tool checks the trip, and Python applies the refund rules. Missing information prompts clarification.
- A complaint ticket is created only after explicit user confirmation.

## Evaluation

The saved notebook contains the actual Colab execution results, including 15 manually labeled refund-rule cases and two evaluation runs over the same 10 assistant test questions.

| Metric | Run 1 (k=2) | Run 2 (k=4) |
| --- | ---: | ---: |
| Answer correctness | 90% | 90% |
| Behavior accuracy | 80% | 80% |
| Required citation match | 100% | 100% |
| Overall pass rate | 80% | 80% |
| Evaluation errors | 0 | 0 |

Python refund-rule accuracy: **100% (15/15)**.

Increasing the retrieval depth from 2 to 4 did not improve the measured results. In both runs, the specific trip-status question failed to receive the expected status, and the advance-notice refund case passed answer correctness but failed the judge's behavior criterion. The LLM judge is approximate; the Python rule results and citation checks are separate. Token usage and cost were not recorded by this notebook.

## Output files (generated when the notebook runs)

- `golden_dataset.csv`: assistant test questions and expected answers
- `refund_results.csv`: refund-rule test results
- `evaluation_k2.csv`: first evaluation run
- `evaluation_k4.csv`: second evaluation run
- `evaluation_comparison.csv`: comparison of both runs
- `runs.jsonl`: evaluation run log

## Limitations

This is a classroom demonstration using synthetic data, not a live transport service. Refund eligibility is preliminary. The chat interface displays the conversation, but each request is processed independently without conversational memory.
