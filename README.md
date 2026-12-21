<div align="center">

<img src="assets/header.svg" width="100%" alt="mat787 — data analyst / data science / machine learning" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=FF79C6&center=true&vCenter=true&width=640&lines=Junior+Data+Analyst+%40+REDS+S.A.;Applied+Computer+Science+%40+Warsaw+University+of+Technology;building+data+pipelines%2C+ML+models+and+RAG+systems;SQL+%C2%B7+Python+%C2%B7+R+%C2%B7+ML" alt="typing" />

<a href="https://www.linkedin.com/in/matylda-drapich"><img src="https://img.shields.io/badge/LinkedIn-connect-ff79c6?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1f0d22" alt="LinkedIn" /></a>
<img src="https://img.shields.io/badge/open_to-internships_%26_junior_roles-ff9ad5?style=for-the-badge&labelColor=1f0d22" alt="open to work" />
<img src="https://komarev.com/ghpvc/?username=mat787&color=ff79c6&style=for-the-badge&label=profile+views&labelColor=1f0d22" alt="profile views" />

</div>

### About me

- 📊 **Junior Data Analyst** working with large operational datasets in SQL and R: data integration, quality checks and analysis for client reports
- 🎓 **Applied Computer Science** student at Warsaw University of Technology (Data Engineering specialization)
- 🤖 Building **data & ML projects**: RAG-based matching with pgvector and LLMs, ETL pipelines, anomaly detection
- 🎯 Looking for an **internship or junior role in data & AI**

<br/>

<p align="center">
  <img src="assets/tech.svg" width="100%" alt="tech stack" />
</p>

### Featured projects

#### 🎯 [JobRadar](https://github.com/mat787/JobRadar): job-offer matching with RAG

<p align="center">
  <a href="https://github.com/mat787/JobRadar"><img src="assets/jobradar-demo.gif" width="100%" alt="JobRadar app: market recap, CV-matched offers and AI offer analysis" /></a>
</p>

A web app that scrapes job offers every night, matches them to my CV and explains, requirement by requirement, how well I fit.

- **Hybrid ranking:** semantic similarity (bge-m3 embeddings in pgvector, HNSW index) combined with tech-stack coverage from the CV
- **AI offer analysis** on a local LLM (Gemma via LM Studio): structured output, each requirement marked met / partial / missing with evidence quoted from the CV. The final 0–100 score is computed in code, not by the LLM
- **Market recap:** most-demanded technologies, seniority split and the skill gaps in my CV
- **Nightly pipeline:** scraping with incremental updates, deduplication and offer expiry, then embedding and analysis of the top matches, with unit tests

`Python` `FastAPI` `PostgreSQL` `pgvector` `bge-m3` `Gemma` `RAG` `Docker`

<details>
<summary><b>🔍 How it works</b> (click to expand)</summary>

<br/>

```mermaid
flowchart LR
    A[Job board] -->|nightly scraping| B[ETL<br/>dedup · incremental · expiry]
    B --> C[(PostgreSQL<br/>+ pgvector HNSW)]
    D[CV] --> E[bge-m3 embedding<br/>+ tech-stack extraction]
    E --> F[Hybrid ranking<br/>similarity + coverage]
    C --> F
    F --> G[Gemma, local<br/>requirement matching]
    G --> H[Score computed in code<br/>70% requirements · 15% nice-to-have · 15% experience]
    H --> I[FastAPI + web UI]

    classDef pink fill:#2e1530,stroke:#ff79c6,color:#ffd1ec
    classDef hot fill:#ff79c6,stroke:#ff79c6,color:#1f0d22
    class A,B,C,D,E,F,G,H pink
    class I hot
```

</details>

<br/>

#### ⌚ Smartwatch health analytics

<p align="center">
  <img src="assets/smartwatch.svg" width="100%" alt="heart rate with anomalies flagged by Isolation Forest" />
</p>

An end-to-end system that turns a raw smartwatch export into a dashboard that flags unusual health patterns.

- **ETL pipeline:** parses large XML exports (700+ MB), cleans them and loads them into SQLite
- **Anomaly detection** with Isolation Forest, e.g. high heart rate during inactivity
- **Interactive Streamlit dashboard** for exploring the data

`Python` `SQL` `pandas` `scikit-learn` `Streamlit` `SQLite`

<details>
<summary><b>🔍 How it works</b> (click to expand)</summary>

<br/>

```mermaid
flowchart LR
    A[Smartwatch export<br/>XML 700+ MB] --> B[Parsing]
    B --> C[Cleaning +<br/>validation]
    C --> D[(SQLite)]
    D --> E[Feature engineering<br/>HR · activity · time]
    E --> F[Isolation Forest]
    F --> G[Streamlit dashboard<br/>flagged anomalies]

    classDef pink fill:#2e1530,stroke:#ff79c6,color:#ffd1ec
    classDef hot fill:#ff79c6,stroke:#ff79c6,color:#1f0d22
    class A,B,C,D,E,F pink
    class G hot
```

</details>

<br/>

#### 🌱 Also

- **BCG Platinion Hackathon:** offline crop-disease detection app (ML image-recognition module)

<p align="center">
  <img src="assets/johnpork.svg" width="380" alt="John Pork is calling" />
</p>

### GitHub stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=mat787&show_icons=true&hide_rank=true&hide_border=true&bg_color=1f0d22&title_color=ff79c6&icon_color=ff79c6&text_color=ffd1ec" height="165" alt="stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=mat787&layout=compact&hide_border=true&bg_color=1f0d22&title_color=ff79c6&text_color=ffd1ec" height="165" alt="top languages" />

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mat787/mat787/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/mat787/mat787/output/github-snake.svg" alt="contribution snake" />
</picture>

</div>
