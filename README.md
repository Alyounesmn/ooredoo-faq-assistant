# Intelligent Customer FAQ Assistant — Ooredoo Algeria

> Internship project (1st year, engineering cycle — ESI Algiers) at **Ooredoo Algeria**, Development Center, Ouled Fayet.
> A conversational assistant that answers customer questions from the official FAQ and fetches live account data (balance, plan, usage) through a SOAP service — **without hallucinating**.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-vector%20search-blue)
![Ollama](https://img.shields.io/badge/Ollama-Llama%203.2-black)
![Java](https://img.shields.io/badge/Java-17+-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)

> **Note:** the source code is kept private (internship work). This repository presents the design, the engineering choices and the results. Code walkthrough available on request.

---

## Demo

<p align="center">
  <img src="docs/chat-demo.png" alt="Chat demo: official FAQ answers, follow-up question, then account balance through the SOAP tool" width="420">
</p>

<p align="center"><sub>
Official FAQ answer (no generation) → follow-up understood (<i>"and how do I deactivate it?"</i>) → routed to the customer account → balance fetched via the SOAP tool (demo data).
</sub></p>

## The problem

Telecom customers ask the same questions again and again (*"How do I activate RANINI?"*, *"What is the USSD code for my balance?"*), mixed with personal questions that need their account (*"How much data do I have left?"*).

A plain LLM chatbot is not acceptable here: **one invented USSD code, price or data volume is a wrong answer given to a real customer.** The goal was an assistant that is accurate first, and fluent second.

## What I built

Two cooperating services:

1. **FAQ agent (Python)** — a Retrieval-Augmented Generation pipeline over a knowledge base of **1,526 curated Q&A pairs**.
2. **SOAP Tool (Java / Spring Boot)** — queries a SOAP web service (mocked) for the customer's **balance, plan and consumption**, and turns the XML response into a natural sentence.

A strict router decides which one should answer each message, and keeps conversation memory (follow-up questions, phone number given in a later message).

## Architecture

```mermaid
flowchart TD
    U[User — web chat, text or voice] --> API[FastAPI agent · /api/chat]
    API --> R{Router<br/>personal data requested?}
    R -- No: procedure / offer question --> RAG
    R -- Yes: my balance, my plan, phone number --> SOAP

    subgraph RAG [RAG pipeline — Python]
        Q[Query expansion<br/>+ follow-up context] --> F[FAISS retrieval<br/>multilingual embeddings]
        F --> X[Cross-encoder reranking<br/>+ hybrid score]
        X --> D{Confidence}
        D -- strong --> O[Official FAQ answer<br/>no generation]
        D -- medium --> G[LLM synthesis<br/>+ post-generation validation]
        D -- reject --> A[Abstain]
    end

    subgraph SOAP [SOAP Tool — Spring Boot]
        S1[SOAP request] --> S2[XML → YAML extraction]
        S2 --> S3[LLM phrasing — Ollama]
        S3 --> S4[AnswerGuard<br/>fallback to template]
    end

    O & G & A & S4 --> OUT[Answer + sources + scores]
```

## Key engineering decisions

**Accuracy over fluency — three confidence levels**
- `strong` → the **official FAQ answer is returned verbatim**, no generation at all.
- `medium` → the LLM writes a synthesis from ≤ 4 sources, then a **validator rejects any answer** containing a USSD code, number, price, volume, duration or URL that is not present in the sources.
- `reject` → the assistant says it does not have precise enough information.

**Hybrid ranking** — FAISS recall (up to 20 query variants), then a multilingual cross-encoder, combined with lexical overlap, intent matching (*activate ≠ deactivate* is penalised), brand and entity bonuses.

**Business-entity detection** — whole-word matching and typo tolerance for ~20 product names (OBI, DIMA, RANINI, eStorm, Stormili…).

**Guarded LLM on the Java side** — `AnswerGuard` rejects any sentence quoting a number absent from the SOAP data; a template answer is used as fallback (also when Ollama is down).

**Fully local** — embeddings, reranker and LLM (Llama 3.2 via Ollama) run on-premise: no customer data leaves the machine.

## Results

Evaluation set: 30 FAQ questions, 10 out-of-domain questions, 15 routing questions.

| Metric                              | Initial version | Final version |
|-------------------------------------|-----------------|---------------|
| Correct FAQ ↔ account routing       | 41 / 55         | **55 / 55**   |
| Top-1 retrieval accuracy            | 83.3 %          | **100 %**     |
| Wrong "strong" answers              | 4               | **0**         |
| Out-of-domain false positives       | 0 %             | 0 %           |
| Offer prices / volumes (40 checks)  | 40 / 40         | 40 / 40       |
| Retrieval latency (without LLM)     | 2.3 – 4.3 s     | **1.4 – 1.8 s** |

Some of these fixes were tuned on the same questions, so an independent test set is the next step for an unbiased measure.

### Bugs I found and fixed along the way

- **Substring entity matching**: `"obi" in text` matched *m**obi**le* → 692 of 1,540 FAQs were wrongly tagged as the OBI offer (103 really are).
- **Over-eager router**: any message containing *offer*, *internet* or *go* was sent to the account tool — *"What is the Dima offer?"* asked the user for their phone number.
- **Follow-up confusion**: *"and how do I deactivate it?"* returned the *activation* procedure.
- **XSS** in the chat UI (answers injected as raw HTML).
- Refactoring: RAG module **3,550 → ~1,100 lines**, web app **1,012 → ~230 lines**, same behaviour.

## Testing

- **22 Python unit tests** — routing, conversation history, entity detection, answer validation, data integrity
- **17 Java tests** — answer guard, templates, full SOAP chain on a local mock
- **End-to-end scenario** — 11/11 steps (multi-turn conversation with both services running)

## Tech stack

**AI / retrieval:** LangChain · Sentence-Transformers (`paraphrase-multilingual-MiniLM-L12-v2`) · Cross-Encoder (`mmarco-mMiniLMv2-L12`) · FAISS · Ollama (Llama 3.2)
**Backend:** Python · FastAPI · Java 17 · Spring Boot · SOAP / XML · YAML
**Frontend:** HTML / JS chat with voice input (Web Speech API), sources and score display
**Quality:** unittest · JUnit · custom evaluation script (routing, Top-k, hallucinations, latency)

## Known limitations & next steps

- Independent evaluation set written by someone else
- Real customer authentication before showing account data (the mock returns demo values)
- Better coverage of Arabic / Darja questions
- Persistent conversation memory (currently in RAM)

---

**Author:** Ali Younes Mouhoun — Computer Science engineering student, ESI Algiers
