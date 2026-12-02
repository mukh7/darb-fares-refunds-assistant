# Darb – AI Customer Service Assistant

## 1. Project Overview

A bilingual (Arabic and English) AI-powered customer service assistant for Darb's synthetic transport network. It answers questions about fares, discounts and refund policies, checks trip status, determines preliminary refund eligibility, and creates complaint tickets.

## 2. Features

- Answer policy questions using Retrieval-Augmented Generation (RAG) and provide policy citations.
- Check trip status using function calling.
- Determine preliminary refund eligibility using Python rules.
- Create complaint tickets only after explicit user confirmation.
- Ask for clarification when information is missing and handle unsupported questions.
- Provide a bilingual chat interface using Gradio.

## 3. System Workflow

User question → Agent selects the appropriate tool → Retrieve policies or check trip status → Apply Python refund rules when needed → Generate a response.

- `search_policies`: searches the policy documents using semantic similarity.
- `process_trip_request`: extracts trip details, checks trip status and applies refund rules when applicable.

The notebook indexes 40 policy sections from 14 active policy pages using multilingual embeddings and ChromaDB. The default retrieval depth is top-k = 4.

### Evaluation

The saved notebook contains the actual results of the following tests:

| Metric | k = 2 | k = 4 |
| --- | ---: | ---: |
| Answer correctness | 90% | 90% |
| Behavior accuracy | 80% | 80% |
| Required citation match | 100% | 100% |
| Overall pass rate | 80% | 80% |

All 15 Python refund-rule test cases passed. Increasing k from 2 to 4 did not improve the overall pass rate in this evaluation of 10 questions per run.

## 4. Technologies Used

- Python and Google Colab
- Groq API (model: `openai/gpt-oss-20b`)
- LangChain
- ChromaDB
- Hugging Face multilingual embeddings
- Pydantic for structured outputs
- Gradio for the chat interface

## 5. Setup and Run

1. Open `Darb_Fares_Refunds_Capstone.ipynb` in Google Colab.
2. Add your Groq API key to Colab Secrets using the name `GROQ_API_KEY` and enable notebook access.
3. Run all cells in order. The setup cells install the required libraries and obtain the data and helper tools from the [AE-203 course repository](https://github.com/SDAIAAcademy/ae-203).
4. Open the temporary Gradio link displayed by the notebook and enter a question.

Example: "هل يوجد خصم للطلاب؟"

**Note:** API keys must not be included in the repository. Use synthetic data only; do not enter personal information.

## 6. Limitations

- The project uses synthetic data, not a live transport service.
- Response quality depends on the available policy documents and retrieval accuracy.
- Tool availability depends on the backend service.
- Refund eligibility is preliminary.
- The assistant may ask for unnecessary clarification and does not retain conversational memory.

## 7. Future Improvements

- Improve retrieval accuracy and agent instructions.
- Expand the evaluation dataset.
- Add conversational memory to handle follow-up questions.
- Improve response time and error handling.

## 8. Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at SDAIA Academy.

- [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy)
- [AE-203 training program](https://sdaiaacademy.github.io/ae-203/)
