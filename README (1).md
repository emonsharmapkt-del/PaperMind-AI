# PaperMind AI

**An AI research assistant for psychology students. It answers questions from your own papers and gives a citation for every claim.**

> Product case study · Proposed architecture · Built as a PM portfolio project

---

## The problem

Psychology students spend most of their literature-review time re-reading papers to find, compare and cite findings. Generic AI tools are hard to trust because they can invent sources.

- **Target user:** Master's psychology students writing a dissertation, with 20 to 60 PDFs to work through
- **Job to be done:** "Help me understand and compare what these studies found, with citations I can check."
- **Market gap:** general AI tools aren't built around what psychology readers check first: study design, sample size, measures and effect sizes

## The solution

Users upload their papers and ask questions in plain language. PaperMind answers using only those papers, and every answer points to the exact paper and page it came from. If the papers don't answer the question, it says **"Not found in your papers"** instead of guessing.

## How it works (RAG workflow)

```mermaid
flowchart LR
    subgraph A["A. DOCUMENT INGESTION"]
        direction TB
        A1["01 · PDF upload and validation<br/>Accept PDFs, check type and size, assign doc ID"]
        A2["02 · Extract text and page numbers<br/>Keep page mapping; OCR for scanned PDFs"]
        A3["03 · Chunk into passages<br/>Split with overlap; tag every chunk"]
        A4["04 · Generate embeddings<br/>Turn each passage into a vector"]
        M["Metadata kept end to end<br/>document_id · paper_title · page_number<br/>chunk_id · collection_id"]
        A1 --> A2 --> A3 --> A4
        A4 -.- M
    end

    subgraph K["SHARED KNOWLEDGE INDEX"]
        direction TB
        DB[("Vector database<br/>Passage vectors + metadata")]
        F["Access filters<br/>Search only the user's own collection<br/>Never trust a client-sent user ID"]
        DB -.- F
    end

    subgraph B["B. QUESTION AND ANSWER (RAG)"]
        direction TB
        B1["01 · Ask a research question<br/>Pick a collection, ask in plain words"]
        B2["02 · Embed the question<br/>Same embedding model as the passages"]
        B3["03 · R: Retrieve top-K passages<br/>Most relevant chunks, filtered by user"]
        B4{"04 · Enough supporting evidence?"}
        B5["05 · A + G: Generate grounded answer<br/>LLM gets the question + passages only"]
        B6["06 · Return answer + citations<br/>Paper title, page number and passage"]
        NO["No support found<br/>Reply: Not found in your papers"]
        B1 --> B2 --> B3 --> B4
        B4 -- Yes --> B5 --> B6
        B4 -- No --> NO
    end

    A4 -- index --> DB
    DB -- search --> B3

    classDef step fill:#ffffff,stroke:#1a1a1a,stroke-width:1.5px,color:#111111
    classDef rag fill:#ffffff,stroke:#1a1a1a,stroke-width:3px,color:#111111
    classDef store fill:#f2f2f2,stroke:#1a1a1a,stroke-width:2.5px,color:#111111
    classDef note fill:#ffffff,stroke:#8c8c8c,stroke-dasharray:5 4,color:#333333
    class A1,A2,A3,A4,B1,B2,B4,B6 step
    class B3,B5 rag
    class DB store
    class M,F,NO note
    style A fill:#ffffff,stroke:#dddddd
    style K fill:#ffffff,stroke:#dddddd
    style B fill:#ffffff,stroke:#dddddd
```

**Where RAG is used:** in steps 03 to 05 of the question flow.
- **Retrieve:** find the most relevant passages in the user's papers
- **Augment:** give those passages to the LLM as evidence
- **Generate:** the LLM writes the answer and cites each claim

![PaperMind RAG workflow](PaperMind-RAG-workflow-mono.png)

## MVP scope

| Must have (MVP) | Next release | Out of scope |
| --- | --- | --- |
| Upload up to 20 PDFs per project | Side-by-side comparison of studies | Writing essays for users |
| Q&A with page-level citations | One-click APA 7 references | Searching papers not uploaded |
| "Not found" answer when papers don't cover it | Multiple projects per user | Statistical re-analysis |
| Auto-generated study card per paper | Agreements and contradictions view | Team collaboration |
| Thumbs up or down on each answer | Research-gap suggestions | |

## Success metrics

- **North Star:** verified answers per weekly active user
- **Citation accuracy:** 90%+ (MVP target)
- **Answer helpfulness:** 75%+ thumbs up
- **Activation:** 40% of new users upload 3+ papers and ask 3+ questions in their first session
- **Week-4 retention:** 25%

## Key product decisions

- **Precision over recall:** saying "not found" more often builds trust with an academic audience
- **Vertical focus:** built specifically for psychology rather than as a general "chat with PDFs" tool
- **Assist, don't replace:** helps users understand research rather than writing it for them

## Prototype

`PaperMind-n8n-workflow.json` is a workflow you can import into n8n. It has two flows: PDF upload into a vector store, and a chat that answers with citations.

## Files

| File | What it is |
| --- | --- |
| `PaperMind-RAG-workflow-mono.png` | Workflow diagram |
| `PaperMind-RAG-workflow-mono.svg` | Editable diagram for Figma or FigJam |
| `PaperMind-n8n-workflow.json` | n8n workflow to import |
