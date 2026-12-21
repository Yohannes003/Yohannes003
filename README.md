![Yohannes Getu — Senior Full-Stack and Applied AI Engineer in Addis Ababa, Ethiopia. Open to remote roles.](art/addis.svg)

<p align="center">
  <a href="https://www.linkedin.com/in/yohannes-getu-130720238/"><strong>LinkedIn ↗</strong></a>　 · 　<a href="mailto:yohannes.g003@gmail.com"><strong>Email me ↗</strong></a>　 · 　<a href="#selected-projects"><strong>Explore projects ↓</strong></a>
</p>

## ሰላም, I’m Yohannes 👋

I build **real-time data systems, web apps, and AI tools**. My favorite engineering problems start when things go slightly wrong. A sensor sends the same reading twice. A learner finishes a lesson offline. A follow-up question makes no sense without the last three messages.

I like figuring out what the system needs to remember in each case.

> **Currently building** · Tools that help educators see whether a learner can solve a new problem independently after getting help, and whether the skill sticks a few days later.

## Selected projects

[![Real-Time Analytics Pipeline](art/events.svg)](https://github.com/Yohannes003/real-time-analytics-pipeline)

A FastAPI service that collects events, aggregates them in the background, and streams dashboard updates over WebSockets.

[Event processor](https://github.com/Yohannes003/real-time-analytics-pipeline/blob/main/src/core/event_processor.py) · [WebSocket handlers](https://github.com/Yohannes003/real-time-analytics-pipeline/blob/main/src/api/websocket/handlers.py) · [Tests](https://github.com/Yohannes003/real-time-analytics-pipeline/tree/main/tests)

[![Sentinel Grid](art/grid.svg)](https://github.com/Yohannes003/sentinel-grid)

A monitoring platform that turns sensor readings into alerts. The design notes cover two decisions I care about — where to catch duplicate readings and when to run the analysis.

[Dashboard screenshot](https://github.com/Yohannes003/sentinel-grid/blob/main/docs/images/live-demo.png) · [Handling duplicates](https://github.com/Yohannes003/sentinel-grid/blob/main/docs/adr/0003-dedup-constraint-vs-legacy-writer.md) · [Scheduled vs. streaming analysis](https://github.com/Yohannes003/sentinel-grid/blob/main/docs/adr/0004-scheduled-vs-streaming-analytics.md)

[![Document Q&A with FastAPI and LangChain](art/rag.svg)](https://github.com/Yohannes003/fastapi-langchain-rag)

A question-answering API that uses PostgreSQL and pgvector to find relevant passages. The retrieval step uses conversation history to interpret follow-up questions.

[Document ingestion](https://github.com/Yohannes003/fastapi-langchain-rag/blob/master/backend/app/ingestion/run.py) · [Question-answering route](https://github.com/Yohannes003/fastapi-langchain-rag/blob/master/backend/app/api/routes/qa.py)

## My toolkit

| Area | Technologies |
| --- | --- |
| Backend | Python, FastAPI, Django, Node.js |
| Web and mobile | TypeScript, React, Next.js, Flutter |
| Data systems | PostgreSQL, TimescaleDB, Redis, Kafka |
| Applied AI | PyTorch, Hugging Face Transformers, LangChain, pgvector |
| Automation and infrastructure | Playwright, Docker, Linux, GitHub Actions |

---

♟️ **Away from the keyboard** · Practicing chess tactics and learning French. If you have a favorite chess puzzle, [send it my way](mailto:yohannes.g003@gmail.com).
