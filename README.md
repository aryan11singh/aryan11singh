<!-- markdownlint-disable -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050505,50:09090B,100:27272A&height=140&text=Aryan%20Singh&fontSize=38&fontColor=FFFFFF&fontAlignY=38&fontFamily=Inter&animation=fadeIn" width="100%" alt="header"/>

<h3 align="center">Data Science, Applied AI & Software Engineering <br/> Machine Learning Pipelines | C++ Engines | Python Backends | Intelligent Systems</h3>

<p align="center">
  <a href="https://aryan11singh.github.io"><img src="https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=googlechrome&logoColor=3B82F6" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/aryan11singh"><img src="https://img.shields.io/badge/LinkedIn-0F172A?style=for-the-badge&logo=linkedin&logoColor=3B82F6" alt="LinkedIn"/></a>
  <a href="https://codolio.com/profile/aryansingh1511"><img src="https://img.shields.io/badge/Codolio-0F172A?style=for-the-badge&logo=codeforces&logoColor=3B82F6" alt="Codolio"/></a>
  <a href="mailto:111aryansingh2004@gmail.com"><img src="https://img.shields.io/badge/Email-0F172A?style=for-the-badge&logo=gmail&logoColor=3B82F6" alt="Gmail"/></a>
</p>

<p align="center">
  🎓 <strong>B.Tech CSE (AI Specialization)</strong> @ University of Lucknow (2023–2027) &nbsp;|&nbsp; 📍 Lucknow, India
</p>

</div>

---

### ⚡ About Me

- 🔬 **Data Science & ML**: I engineer predictive machine learning pipelines (**LightGBM**, **XGBoost**, **Scikit-learn**, **Optuna**, **SHAP**), feature engineering, and statistical modeling.
- 🤖 **Applied AI**: I build timestamped **RAG** engines (**Qdrant**, **Sentence-Transformers**, **Gemini**/**Groq**), autonomous **LangGraph** agents, and custom C++ vector search databases (**HNSW / KD-Tree**).
- ⚙️ **Software & Systems**: I architect low-latency engines in **C++17** (Deep Packet Inspection, TCP flow reassembly) and scalable **Python / TypeScript** backends.
- 💼 **Experience**: Completed 200+ hours of rigorous machine learning & Python training as a Data Science Intern at **IIT Kanpur (E&ICT Academy)**.
- 🌐 **Live Website**: [**aryan11singh.github.io**](https://aryan11singh.github.io)

---

### 🛠️ Technical Expertise

| Category | Technologies & Tools |
|:---|:---|
| **Data Science & ML** | Python (Pandas, NumPy), Scikit-learn, LightGBM, XGBoost, Optuna, SHAP, Isotonic Calibration, Feature Engineering, EDA, Matplotlib |
| **Applied AI & Search** | Qdrant, Vector Databases (HNSW, KD-Tree), Sentence-Transformers, faster-whisper, Local RAG (Ollama), LangGraph, Google Gemini API, Groq, 2D PCA |
| **Software & Systems** | C / C++ (C++17), Deep Packet Inspection (DPI), PCAP Streams, TCP/IP Flow Reassembly, TLS SNI, Multithreading |
| **Frameworks & Databases** | Fastify 5, React, FastAPI, PostgreSQL 16, Redis 7, SQLite, Prisma ORM, Streamlit |
| **DevOps & Infrastructure** | Docker, Git/GitHub, GitHub Actions (CI/CD), Linux, CMake, uv, pytest, ruff, BullMQ, REST APIs, GitHub Pages |

---

### 🚀 Featured Engineering Projects

#### [YouTube Scrapper](https://github.com/aryan11singh/Youtube-Scrapper)
**Engineered a timestamp-level RAG and Q&A platform** indexing 126 lecture transcripts (2,933 overlapping chunks) in **Qdrant** with title-boost re-ranking, achieving 11/12 top-1 and 12/12 top-5 eval hit rates. Implemented grounded Q&A across **Gemini** and **Groq** with inline `[n]` timestamp citations, Hinglish query support, distance-threshold refusal gating, and on-demand public video/playlist imports via **FastAPI**, **yt-dlp**, **faster-whisper**, and **Docker**. [**Live Demo**](https://youtube-scrapper-ica6.onrender.com)

#### [Agentic Fraud Sentinel](https://github.com/aryan11singh/Agentic-Fraud-Sentinel)
**Developed a production fraud detection system** processing 590k **IEEE-CIS** transactions through time-based splitting, 214 missingness flags, **SMOTE** balancing, and an **Optuna**-tuned **XGBoost** classifier (0.9070 AUC-ROC, 0.5758 AUC-PR). Orchestrated an auditable 5-node **LangGraph** decision workflow with **SHAP** TreeExplainer per-record attribution, served via **FastAPI** and an interactive **Streamlit** dashboard. [**Live Demo**](https://agentic-fraud-sentinels.streamlit.app/)

#### [Solar Wind Forecaster](https://github.com/aryan11singh/Solar-Wind-Forecaster)
**Engineered an ML pipeline** forecasting geomagnetic storms (SYM-H index) and solar flares at a 15-minute horizon from **NASA OMNIWeb** solar wind telemetry and **NOAA** flare reports. Implemented rolling temporal feature engineering, Parquet sharded training with **LightGBM** + **Isotonic Regression** calibration, and an interactive **Streamlit** visualization interface. [**Live Demo**](https://solar-wind-forecaster.streamlit.app/)

#### [JobSearch](https://github.com/aryan11singh/JobSearch)
**Engineered an automated ATS job-search pipeline** ingesting open roles from **Greenhouse**, **Lever**, and **Ashby** APIs with HTML normalization, deduplication, and CSV funnel tracking. Built a deterministic regex prefilter dropping ~95% of out-of-scope postings before invoking a two-stage **Gemini**/OpenAI/Ollama screening and tailored drafting pipeline, automated via **GitHub Actions** cron and **pytest**.

#### [Your-Own-AI](https://github.com/aryan11singh/Your-Own-AI)
**Engineered a custom C++ vector database** implementing **HNSW** multilayer graph indexing for $O(\log N)$ approximate nearest neighbor search alongside KD-Tree and brute-force benchmarks. Built a local RAG pipeline integrating **Ollama** (`nomic-embed-text`, 768D) with Llama 3.2, featuring live **2D PCA** dimensional projection and an embedded multithreaded REST API.

#### [Synctax](https://github.com/aryan11singh/synctax)
**Architected a browser-based real-time collaborative code editor** with **Yjs CRDTs**, **Monaco**, and **WebSockets**, achieving sub-100ms multi-user synchronization and offline-reconnect state merging. Built an isolated execution engine using disposable **gVisor (runsc)** sandboxes and **BullMQ**, enforcing cgroup v2 resource limits and seccomp profiles against exploits. Backed by **Fastify 5**, **Prisma 7**, **PostgreSQL 16**, and **Redis 7** with automated **Claude AI** code review and an online judge. [**Live Demo**](https://synctax.vercel.app)

#### [DishPatch](https://github.com/aryan11singh/DishPatch)
**Engineered a stateful multi-turn AI restaurant ordering & kitchen lifecycle agent** built with **LangGraph**, **Groq**, **FastAPI**, and **Streamlit**. Leveraged structured Pydantic outputs for dynamic intent parsing, real-time inventory validation, fault-tolerant kitchen failure simulation with human-in-the-loop fallback, and conversation state management via MemorySaver. [**Live Demo**](https://restaurants-agents.streamlit.app/)

#### [DPI-Engine](https://github.com/aryan11singh/DPI-Engine)
**Built a high-throughput C++17 Deep Packet Inspection engine** parsing raw PCAP streams and reconstructing TCP/UDP flows via 5-tuple tracking. Implemented Layer-7 protocol identification extracting **TLS Client Hello SNI** and HTTP Host headers for traffic classification, powered by multithreaded hash-based packet load balancing and an atomic fast-path cache.

#### [UPI-Mesh](https://github.com/aryan11singh/UPI-Mesh)
**Developed an offline-first Python payment backend** with SQLite and containerized deployment. Engineered a Zero-Trust authorization pipeline with server-side PIN hash validation and hybrid RSA-2048/AES-256-GCM encryption for payments settled over a simulated Bluetooth mesh. [**Live Demo**](https://upi-mesh-xftp.onrender.com)

---

### 📊 GitHub Activity & Statistics

<div align="center">

<img src="https://github-readme-stats-fast.vercel.app/api?username=aryan11singh&show_icons=true&theme=transparent&hide_border=true&bg_color=050505&title_color=FFFFFF&icon_color=A1A1AA&text_color=A1A1AA&rank_icon=github" width="48%" alt="stats"/>
<img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=aryan11singh&layout=compact&theme=transparent&hide_border=true&bg_color=050505&title_color=FFFFFF&text_color=A1A1AA" width="38%" alt="top langs"/>

<br/>

<img src="https://github-readme-stats-fast.vercel.app/api/streak?username=aryan11singh&theme=transparent&hide_border=true&bg_color=050505&title_color=FFFFFF&text_color=A1A1AA&icon_color=A1A1AA" width="60%" alt="streak"/>

</div>
