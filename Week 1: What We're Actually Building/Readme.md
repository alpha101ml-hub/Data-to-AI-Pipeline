# Week 1, Day 1 - Data Ingestion Foundations

### Week 1: What We're Actually Building
- At the end of this week, you will have a raw data layer: a Python ingestion script that pulls data from
- a real source, cleans/validates it, and persists it into a PostgreSQL database. This is the foundation
- of everything else - your API in Week 2 will read from this DB and your LLM in Week 3 will summarize
- records stored here.

- The mirrors how real ML/AI platforms work:
- [Source] → [Ingestion Layer] → [Transform] → [Serving DB] → [API / Model]

#### Rule of thumb for data pipelines:
- "Garbage in, garbage out." If your ingestion layer is sloppy, your API will return garbage, and your
- LLM will hallucinate on garbage. So we start here, and we start strict.














