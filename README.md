# Yohannes Getu

**Senior Full-Stack & Applied AI Engineer**  
Addis Ababa, Ethiopia · Open to remote roles

I build APIs, data pipelines, and web and mobile applications. I’m especially interested in how systems handle incomplete data, from a sensor that sends the same reading twice to a learning app that syncs after a day offline.

[LinkedIn](https://www.linkedin.com/in/yohannes-getu-130720238/) · [Email](mailto:yohannes.g003@gmail.com)

## Selected projects

### [Real-Time Analytics Pipeline](https://github.com/Yohannes003/real-time-analytics-pipeline)

A FastAPI service that collects events, aggregates them in the background, and streams dashboard updates over WebSockets.

[Event processor](https://github.com/Yohannes003/real-time-analytics-pipeline/blob/main/src/core/event_processor.py) · [WebSocket handlers](https://github.com/Yohannes003/real-time-analytics-pipeline/blob/main/src/api/websocket/handlers.py) · [Tests](https://github.com/Yohannes003/real-time-analytics-pipeline/tree/main/tests)

### [Sentinel Grid](https://github.com/Yohannes003/sentinel-grid)

A monitoring platform that turns sensor readings into alerts. The design notes cover two decisions I care about — where to catch duplicate readings and when to run the analysis.

[Dashboard screenshot](https://github.com/Yohannes003/sentinel-grid/blob/main/docs/images/live-demo.png) · [Handling duplicates](https://github.com/Yohannes003/sentinel-grid/blob/main/docs/adr/0003-dedup-constraint-vs-legacy-writer.md) · [Scheduled vs. streaming analysis](https://github.com/Yohannes003/sentinel-grid/blob/main/docs/adr/0004-scheduled-vs-streaming-analytics.md)

### [Document Q&A with FastAPI and LangChain](https://github.com/Yohannes003/fastapi-langchain-rag)

A question-answering API that uses PostgreSQL and pgvector to find relevant passages. The retrieval step uses conversation history to interpret follow-up questions.

[Document ingestion](https://github.com/Yohannes003/fastapi-langchain-rag/blob/master/backend/app/ingestion/run.py) · [Question-answering route](https://github.com/Yohannes003/fastapi-langchain-rag/blob/master/backend/app/api/routes/qa.py)

## Current work

I’m building tools that help educators see what happens after a learner gets help. Can the learner answer a new question independently? Can they recall the skill later? My work includes checking that retries, missing audio, and duplicate offline submissions don’t distort those answers.

## Tools I use

| Area | Technologies |
| --- | --- |
| Backend | Python, FastAPI, Django, Node.js |
| Web and mobile | TypeScript, React, Next.js, Flutter |
| Data systems | PostgreSQL, TimescaleDB, Redis, Kafka |
| Applied AI | PyTorch, Hugging Face Transformers, LangChain, pgvector |
| Automation and infrastructure | Playwright, Docker, Linux, GitHub Actions |

Outside of engineering, I play chess and study French.
