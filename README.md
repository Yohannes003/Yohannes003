![Yohannes Getu — Senior Full-Stack and Applied AI Engineer. Open to remote roles.](art/skyline.svg)

<p align="center">
  <a href="https://www.linkedin.com/in/yohannes-getu-130720238/"><strong>LinkedIn ↗</strong></a>　 · 　<a href="mailto:yohannes.g003@gmail.com"><strong>Email me ↗</strong></a>　 · 　<a href="#selected-projects"><strong>Explore projects ↓</strong></a>
</p>

## Hey, I’m Yohannes 👋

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

## Skills & tools

**Programming Languages**

![Python](https://img.shields.io/badge/Python-0B2134?style=for-the-badge&logo=python&logoColor=FFDA55) ![JavaScript](https://img.shields.io/badge/JavaScript-0B2134?style=for-the-badge&logo=javascript&logoColor=F7DF1E) ![TypeScript](https://img.shields.io/badge/TypeScript-0B2134?style=for-the-badge&logo=typescript&logoColor=58A6FF) ![Go](https://img.shields.io/badge/Go-0B2134?style=for-the-badge&logo=go&logoColor=00ADD8) ![C++](https://img.shields.io/badge/C%2B%2B-0B2134?style=for-the-badge&logo=cplusplus&logoColor=65ACFF)<br>
![C#](https://img.shields.io/badge/C%23-0B2134?style=for-the-badge&logo=dotnet&logoColor=BFAFFF) ![Java](https://img.shields.io/badge/Java-0B2134?style=for-the-badge&logo=openjdk&logoColor=FFA85C) ![PHP](https://img.shields.io/badge/PHP-0B2134?style=for-the-badge&logo=php&logoColor=A3AAFF) ![Bash](https://img.shields.io/badge/Bash-0B2134?style=for-the-badge&logo=gnubash&logoColor=55EFE5) ![SQL](https://img.shields.io/badge/SQL-0B2134?style=for-the-badge&logo=postgresql&logoColor=73B4FF) ![Dart](https://img.shields.io/badge/Dart-0B2134?style=for-the-badge&logo=dart&logoColor=54C5F8)

**Backend**

![FastAPI](https://img.shields.io/badge/FastAPI-0B2134?style=for-the-badge&logo=fastapi&logoColor=35DCC1) ![Django](https://img.shields.io/badge/Django-0B2134?style=for-the-badge&logo=django&logoColor=50DB95) ![Node.js](https://img.shields.io/badge/Node.js-0B2134?style=for-the-badge&logo=nodedotjs&logoColor=80D76C)

**Web & mobile**

![React](https://img.shields.io/badge/React-0B2134?style=for-the-badge&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-0B2134?style=for-the-badge&logo=nextdotjs&logoColor=ffffff) ![Flutter](https://img.shields.io/badge/Flutter-0B2134?style=for-the-badge&logo=flutter&logoColor=54C5F8)

**Data systems**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0B2134?style=for-the-badge&logo=postgresql&logoColor=73B4FF) ![Timescale](https://img.shields.io/badge/Timescale-0B2134?style=for-the-badge&logo=timescale&logoColor=FFDA55) ![Redis](https://img.shields.io/badge/Redis-0B2134?style=for-the-badge&logo=redis&logoColor=FF5454) ![Kafka](https://img.shields.io/badge/Kafka-0B2134?style=for-the-badge&logo=apachekafka&logoColor=ffffff)

**Applied AI**

![PyTorch](https://img.shields.io/badge/PyTorch-0B2134?style=for-the-badge&logo=pytorch&logoColor=FF6845) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-0B2134?style=for-the-badge&logo=huggingface&logoColor=FFD21E) ![LangChain](https://img.shields.io/badge/LangChain-0B2134?style=for-the-badge&logo=langchain&logoColor=63EBD4)

**Web Automation & Scraping**

![Playwright](https://img.shields.io/badge/Playwright-0B2134?style=for-the-badge&logo=googlechrome&logoColor=63EBD4) ![Selenium](https://img.shields.io/badge/Selenium-0B2134?style=for-the-badge&logo=selenium&logoColor=80D76C) ![Beautiful Soup](https://img.shields.io/badge/Beautiful_Soup-0B2134?style=for-the-badge&logo=python&logoColor=FFDA55) ![Web Crawling](https://img.shields.io/badge/Web_Crawling-0B2134?style=for-the-badge&logo=scrapy&logoColor=58A6FF)

**DevOps & infrastructure**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0B2134?style=for-the-badge&logo=githubactions&logoColor=579AFF) ![Docker](https://img.shields.io/badge/Docker-0B2134?style=for-the-badge&logo=docker&logoColor=39B6FF) ![Linux](https://img.shields.io/badge/Linux-0B2134?style=for-the-badge&logo=linux&logoColor=FFD44D) ![Git](https://img.shields.io/badge/Git-0B2134?style=for-the-badge&logo=git&logoColor=FF7048)

---

♟️ **Away from the keyboard** · Practicing chess tactics and learning French. If you have a favorite chess puzzle, [send it my way](mailto:yohannes.g003@gmail.com).
