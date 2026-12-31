![Yohannes Getu — Senior Full-Stack and Applied AI Engineer. Open to remote roles.](art/skyline.svg)

<p align="center">
  <a href="https://www.linkedin.com/in/yohannes-getu-130720238/"><strong>LinkedIn ↗</strong></a>　 · 　<a href="mailto:yohannes.g003@gmail.com"><strong>Email me ↗</strong></a>　 · 　<a href="https://yohannes-getu.vercel.app"><strong>Portfolio ↗</strong></a>　 · 　<a href="#five-things-i-built"><strong>See the work ↓</strong></a>
</p>

## Hey, I’m Yohannes 👋

I design and ship **whole products**: the server, the web app, the phone app, and the AI inside. My favorite problems start when things go slightly wrong. The GPS lies. The phone loses its signal. The singer comes in half a beat late.

> **Currently building** · Tools that help educators see whether a learner can solve a new problem independently after getting help, and whether the skill sticks a few days later.

## Five things I built

These are private products, so the code is closed. The screens are real and the personal and business data in them is made up. **Want a demo? Use the email link above.**

<img src="art/fieldproof.webp" width="100%" alt="Fieldproof: field sales software that proves the visit really happened. Dashboard with visits per day and one verified check-in.">

**Did the rep really visit the customer?** Reps check in from an Android app that keeps working offline. The server scores each check-in on distance, GPS accuracy, fake location and travel speed, then shows the manager the reasons behind the result. Built first for medicine distributors in Ethiopia.

<br>

<img src="art/zema.webp" width="100%" alt="Zema: your music, alive on your screen, with every word on time. Animated scenes made from an album cover.">

**A Mac app that turns the song you are playing into a live show.** Scenes grow out of the cover art, and the lyrics land word by word on the desktop, the notch and the lock screen. I trained its Amharic lyric timing on 95 songs, and that model runs on the Mac itself.

<br>

<img src="art/monitra.webp" width="100%" alt="Monitra: your money, read from the SMS you already get. Three phone screens with sample balances.">

**In Ethiopia, your bank texts you about your money. Monitra turns those messages into one clear picture.** Live balances, spending insights and a check for fake payment messages, in English and Amharic. The app has no internet permission, so it cannot send your data anywhere.

<br>

<img src="art/osint.webp" width="100%" alt="OSINT Suite: seven investigation tools. Satellite pictures before and after a dam collapse, and a photo checked against the sun.">

**Seven tools for checking what is true.** They cover GPS jamming, internet shutdowns, ships near undersea cables, satellite before and after, hidden links between websites, where and when a photo was taken, and saving web evidence.

<br>

<img src="art/jarvis.webp" width="100%" alt="Jarvis: a private agent on my Mac that listens, asks first, and answers my phone. A golden hologram.">

**My own assistant, running on my own Mac.** I talk to it from the Mac or my phone, and it puts coding agents to work. It asks for approval, has a stop button, and can switch to a backup model.

<br>

## Open code

Public repositories you can read, run and pick apart.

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
![C#](https://img.shields.io/badge/C%23-0B2134?style=for-the-badge&logo=dotnet&logoColor=BFAFFF) ![Java](https://img.shields.io/badge/Java-0B2134?style=for-the-badge&logo=openjdk&logoColor=FFA85C) ![PHP](https://img.shields.io/badge/PHP-0B2134?style=for-the-badge&logo=php&logoColor=A3AAFF) ![Bash](https://img.shields.io/badge/Bash-0B2134?style=for-the-badge&logo=gnubash&logoColor=55EFE5) ![SQL](https://img.shields.io/badge/SQL-0B2134?style=for-the-badge&logo=postgresql&logoColor=73B4FF) ![Dart](https://img.shields.io/badge/Dart-0B2134?style=for-the-badge&logo=dart&logoColor=54C5F8) ![Swift](https://img.shields.io/badge/Swift-0B2134?style=for-the-badge&logo=swift&logoColor=FF8A5C) ![Kotlin](https://img.shields.io/badge/Kotlin-0B2134?style=for-the-badge&logo=kotlin&logoColor=B79BFF)

**Backend**

![FastAPI](https://img.shields.io/badge/FastAPI-0B2134?style=for-the-badge&logo=fastapi&logoColor=35DCC1) ![Django](https://img.shields.io/badge/Django-0B2134?style=for-the-badge&logo=django&logoColor=50DB95) ![Node.js](https://img.shields.io/badge/Node.js-0B2134?style=for-the-badge&logo=nodedotjs&logoColor=80D76C)

**Web & mobile**

![React](https://img.shields.io/badge/React-0B2134?style=for-the-badge&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-0B2134?style=for-the-badge&logo=nextdotjs&logoColor=ffffff) ![Flutter](https://img.shields.io/badge/Flutter-0B2134?style=for-the-badge&logo=flutter&logoColor=54C5F8) ![Electron](https://img.shields.io/badge/Electron-0B2134?style=for-the-badge&logo=electron&logoColor=9FEAF9)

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

<sub>OSINT card: contains modified Copernicus Sentinel data 2019; <a href="https://commons.wikimedia.org/wiki/File:Olsztyn_castle_aerial_view_shadow_of_the_tower.jpg">castle photo</a> by Qbotcenko, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>, cropped; maps by OpenStreetMap contributors, OpenFreeMap, OpenMapTiles, Esri, Maxar, Earthstar Geographics. The song in the Zema card is my own demo.</sub>
