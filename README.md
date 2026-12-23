# Darb Fares and Refunds Assistant

A bilingual (Arabic and English) customer service assistant for Darb Transit, a fictional public transport authority. It answers fare and refund questions from the official policies, checks trip status, determines refund eligibility and creates support tickets.


## Overview

Riders write in free text, in Arabic or English. The assistant:

- answers questions about fares, fare caps, discounts, penalties and the travel card, and cites the policy section, such as `[P03.1]`
- extracts the route, date, complaint type and refund request from a complaint
- checks the recorded status of the trip through the official service
- decides refund eligibility with Python rules based on policies P03 and P04
- creates a support ticket when the rider asks for one
- asks for missing details, or declines to answer, instead of guessing

The language model never decides whether a refund is due. The result is `True`, `False` or `None` (unresolved), and each result carries a reason.

## Workflow

```mermaid
flowchart TD
    A[Rider message] --> B[Mask personal data]
    B --> C{Injected instructions?}
    C -- Yes --> D[Reject]
    C -- No --> E[Extract and validate fields]
    E -- Policy question --> F[Retrieve sections and answer with citations]
    E -- Delay or cancellation --> G{Route and date given?}
    G -- No --> H[Ask the rider]
    G -- Yes --> I[Check trip status]
    I --> J[Apply refund rules in Python]
    J --> K[Create ticket if requested]
    F --> L[Check output]
    K --> L
    L --> M[Response]
```

## Technologies

| Area | Tools |
|---|---|
| Environment | Python, Google Colab |
| Language model | Groq API, `openai/gpt-oss-20b`, temperature 0 |
| Orchestration and tools | LangChain |
| Retrieval | ChromaDB, Hugging Face `paraphrase-multilingual-MiniLM-L12-v2` |
| Validation | Pydantic |
| Data and services | Official AE-203 files in `labs/` |

## Refund rules

| Situation | Rule | Policy |
|---|---|---|
| Metro delay | Eligible from 15 minutes | P03.1 |
| Bus delay | Eligible from 25 minutes | P03.1 |
| Delay claim period | Within 14 days of the journey | P03.2 |
| Cancelled trip | Eligible if the next trip leaves more than 30 minutes later | P04.1 |
| Trip status unavailable | Unresolved, with the reason stated | |

Policies P01 to P05, P12 and P13 are indexed. The superseded policy P31 is excluded.

## Repository structure

```
├── Darb_Assistant.ipynb      Notebook: assistant, tools and evaluation
├── README.md
├── labs/
│   ├── transit.py            Official trip status and ticket services
│   └── data/                 Official policies and network data
└── evaluation/
    ├── golden_dataset.json   20 labelled cases
    ├── run1.csv, run2.csv    Result of each case
    └── runs.jsonl            Run log
```

The project brief refers to `labs/darb.py`. The Academy has since renamed this file `transit.py`; the notebook supports both names.

## Setup and run

1. Open `Darb_Assistant.ipynb` in Google Colab.
2. Create an API key at [console.groq.com/keys](https://console.groq.com/keys).
3. In Colab, open **Secrets**, add the key as `GROQ_API_KEY` and allow notebook access.
4. Choose **Runtime > Run all**.

The notebook installs the libraries and downloads the official course files. Results are saved in `evaluation/`. On the free Groq plan, rate limits can slow the evaluation down.

## Evaluation

The golden dataset has 20 cases: 15 refund decisions, two policy questions, one message with missing information, one tool failure and one safety case. Python checks compare each expected result with the actual one.

| Measure | Run 1 | Run 2 |
|---|---|---|
| Extraction prompt | v1 | v2 |
| Refund accuracy | [FILL] | [FILL] |
| Policy citation checks | [FILL] | [FILL] |
| Cases passed | [FILL] | [FILL] |
| Cost per 1,000 requests (USD) | [FILL] | [FILL] |

Retrieval check on the official course questions (correct section in the top four): [FILL]

**Change between runs.** Only the extraction prompt changed. Version 2 adds the route names in both languages, a calendar of recent days for words such as "yesterday" or "Monday", and an instruction to leave unknown fields empty.

**Failed cases.** Run 1: [FILL]. Run 2: [FILL].

**Cost.** Calculated from measured token usage at USD 0.17 per million input tokens and USD 0.36 per million output tokens (Groq pricing, December 2026).

## Safety

- Phone numbers, ID numbers, emails, card numbers and names are masked before the text reaches the model.
- Messages that match known prompt-injection patterns are rejected.
- Tool arguments are validated and must match the details extracted from the message.
- Answers without a valid citation are replaced with a refusal to guess.
- Responses state that staff review each claim, and never approve a refund.
- The API key is stored in Colab Secrets and is not part of this repository.

## Limitations

- The status service does not report the wait for the next trip, so recorded cancellations remain unresolved.
- Status is recorded per route and day, not per journey.
- The data does not show whether a delay was announced 24 hours in advance, which would exclude a refund under P03.3.
- Route B33 responds slowly and exceeds the one-second time limit.
- Name masking can hide ordinary Arabic words that follow "أنا".
- Injection detection relies on fixed patterns and can miss new wording.
- Each message is handled on its own, without conversation history.

## Future improvements

- Use journey-level status with the time of the next trip
- Add conversation history, so riders can supply missing details in a follow-up message
- Extend the evaluation set to 40 cases or more
- Provide a web API with automated tests

## Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy).
