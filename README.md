<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Yash Patil, full-stack and AI/ML engineer" width="100%">
</picture>

I build the whole path from raw market data to the screen a trader uses: data pipelines, prediction models, APIs and dashboards. I'm a Software Development Engineer at Alphashots.ai / Finance-Flash, based in Pune, India.

[![Portfolio](https://img.shields.io/badge/Portfolio-1f6feb?style=for-the-badge)](https://yash-portfolio-three-bay.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge)](https://www.linkedin.com/in/yash-udayprakash-patil)

## Featured projects

### [skill-payback](https://github.com/yashp1811/skill-payback)

Shows developers where their Claude Code money goes, and tests whether a skill that promises savings really delivers them.

- Runs the same tasks with and without a skill, then reports the cost change with a 95% confidence interval and a quality check
- Statistics checked on 48,000 simulated comparisons with a known answer
- Tested end to end against the real Claude Code with a simulated API

`Python` `Statistics` `Claude Code plugin` `GitHub Actions`

### [Tech in 60](https://github.com/yashp1811/tech-in-60)

Tech news videos under 60 seconds with every number sourced, plus the open-source Claude Code skill that makes them.

- Finds news, checks facts, writes the script, records the voice and draws the video
- Refuses to render if a number on screen or in the narration has no source
- Tested on Windows, macOS and Linux, including a full render on Windows

`Python` `Text-to-speech` `Skia` `FFmpeg` `Claude Code plugin`

### [Document Q&A with Citations](https://github.com/yashp1811/document-qa-rag)

Ask questions about your PDFs and get answers that link to the exact page they came from. Runs offline, or with any OpenAI-compatible language model.

- Combines keyword and embedding search, matching on single sentences as well as whole passages
- Ranks the right passage first for 85% of 7,102 SQuAD test questions, compared with 80% for keyword search alone
- Tested on every push, with a Docker image and a reproducible benchmark

`Python` `FastAPI` `ONNX Runtime` `SQLite` `Docker`

### [Lake Pass](https://github.com/yashp1811/lakepass)

A boat-rental marketplace in one Next.js codebase: a booking site, a widget marinas can embed on their own websites, and a dashboard to run the fleet.

- All three share one transactional booking flow with server-side pricing and slot-conflict checks
- License and insurance details are encrypted at rest with AES-256-GCM
- Runs locally with no database to install

`Next.js` `TypeScript` `PostgreSQL` `Drizzle` · [Case study](https://yash-portfolio-three-bay.vercel.app/case-studies/lakepass.html)

### [Real-Time Signal Generation](https://github.com/yashp1811/Real-Time-Signal-Generation)

Next-day direction signals for 8 stocks, indices, currency pairs and commodity funds, streamed to a live dashboard as each one finishes.

- Blends a PatchTST-style Transformer with LightGBM, weighted per instrument
- Tested on 2024–2025 data held out from training, with results reported against simple baselines, including where the model loses
- Concurrent inference runs a batch about 1.6× faster than one at a time

`PyTorch` `LightGBM` `FastAPI` `Next.js`

### [Store Staffing Advisor](https://github.com/yashp1811/revinsight-staffing-advisor)

Tells a shop owner whether to add, keep or drop a salesperson, based on what one more person adds to total sales rather than what they ring up themselves.

- Regression that controls for season and trend, with a 95% confidence interval
- Compares the result with the break-even cost of a seat and forecasts the next 6 months

`Python` `pandas` `NumPy`

## Professional work

| Case study | What I built |
| --- | --- |
| [Algo trading server](https://yash-portfolio-three-bay.vercel.app/case-studies/algo-trading-server.html) | Python backend for MetaTrader 5 covering 50+ instruments. Moving price history to HDF5 made loading 65% faster. |
| [Finance-Flash dashboards](https://yash-portfolio-three-bay.vercel.app/case-studies/finance-flash-dashboard.html) | Next.js market charts with signal overlays, connected to Flask prediction APIs. |
| [Index movement models](https://yash-portfolio-three-bay.vercel.app/case-studies/lstm-stock-prediction.html) | LSTM pipeline for NIFTY50 and NIFTYBANK, from raw prices to saved models. |

## Tech stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-475569)

**Machine learning and data**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)

**Backend**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3B3B3B?logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-3C873A?logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

**Frontend and tools**<br>
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0EA5E9?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
