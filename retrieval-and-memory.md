# When the right record never reaches the model

Two workshops own equipment called the Beacon Lamp. In Lantern the service card names Reed Crew. In Mica it names Lake Crew. A search result can share every word in the question and still belong to the wrong workshop. The reader needs the source that supports the answer for this particular workshop.

```text
workshop → scoped search → ranked source cards → prompt budget → answer and citation
learner + workshop → episodic summary → current semantic note ────────┘
```

### Three decisions along the path

First decide which records can participate. P2 builds a persistent SQLite index with workshop-specific term statistics and embeddings. It returns both a document ID and the chunk that matched. In a fresh process the index reproduced all 96 ordered lists across 24 questions and four retrieval modes. On the spare striker packaging question, vector retrieval ranked the inventory card first. Hybrid retrieval and the reranker both preferred the service card. With three results, hybrid still contained the correct card. On this collection, changing the ranking algorithm and changing the amount of context can affect the same answer. [Relevance scores](receipts/retrieval-2026-12-04T10-26-28-927Z-e57d9d34-2812-4eee-921e-da4e603864ca.json) · [Index parity](receipts/index-parity-2026-12-04T12-13-57-056Z-9e04ee6f-78a5-4e8e-b343-a348fdad02a8.json)

Next decide which complete records fit. In a separate 20-question Qwen 9B comparison, the full budget yielded 20 correct answers. A tighter document cap cut input from 5,406 to 3,715 tokens and yielded 18 correct. Both misses lost a low-ranked source that the full prompt had retained. Provider counts matched preflight in all 40 calls. Counting tells the operator precisely what fit. Relevance judgments tell them what dropping a record cost. [Prompts, dropped sources and model answers](receipts/context-eval-2026-12-05T02-37-47-416Z-61979c9f-1265-4ec0-8a42-494ddeadb7e3.json)

Finally decide what survives across sessions. In P7, a summary can become a scoped semantic note. A correction creates a new revision and supersedes the previous one. A returning learner sees current notes for their workshop. In eight fixed questions, session-only Qwen answered two correctly, both abstentions. Recall recovered all six known answers and preserved both abstentions. Four answers used corrected assignments. [Return-session answers](receipts/memory-eval-2026-12-05T03-24-04-719Z-92258d03-6389-477a-8ea5-c59e151a07f6.json)

### What one answer cost

| Return-session mode | Correct | Input and output tokens per question |
|---|---:|---:|
| Session only | 2/8 | 91.63 |
| Recall, answer generation only | 8/8 | 167.50 |
| Recall, with ten summaries charged to eight questions | 8/8 | 357.25 |

The last row allocates preparation to this batch. A note reused in more sessions would spread that cost over more answers. A separate P2 timing run completed 96 searches in 0.66 seconds in one process, compared with 16.32 seconds from 96 fresh CLI processes. Both returned identical complete responses. The search timing excludes the initial index build and measures a different task from generating a learner’s answer. [Memory preparation and token usage](receipts/memory-eval-2026-12-05T03-24-04-719Z-92258d03-6389-477a-8ea5-c59e151a07f6.json) · [Search timings](receipts/index-parity-2026-12-05T03-55-44-625Z-97ec4f58-d209-4f62-8e3c-9b6d1ef51eca.json)

Run `npm run eval:context` and `npm run eval:memory` after staging the portfolio models. The next experiment should combine a longer manual with an ambiguously worded correction. Grade the actual returned passage and active revision, then vary the evidence budget while holding the retrieval order fixed.
