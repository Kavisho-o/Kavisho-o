<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:F48FB1,100:EC407A&height=220&section=header&text=Kavish%20Gupta&fontSize=52&fontColor=ffffff&fontAlignY=42&desc=AI/ML%20Engineer%20%E2%80%A2%20Backend%20Systems%20%E2%80%A2%20LLM%20Applications&descAlignY=62&descSize=18&animation=fadeIn" width="100%"/>
</p>

<p align="center">
<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=18&duration=1800&pause=400&color=F48FB1&center=true&vCenter=true&width=620&height=30&lines=Speech+%26+Voice+AI+in+Production;RAG+Pipeline+Architecture;Multi-Provider+LLM+Routing;Backend+Systems+%26+Observability" alt="Typing SVG" />
</p>

<p align="center">
<a href="https://linkedin.com/in/kavishgupta005"><img src="https://img.shields.io/badge/LinkedIn-F48FB1?style=for-the-badge&logo=linkedin&logoColor=white"></a>
<a href="mailto:kavi.g167@gmail.com"><img src="https://img.shields.io/badge/Email-EC407A?style=for-the-badge&logo=gmail&logoColor=white"></a>
<a href="https://github.com/Kavisho-o"><img src="https://img.shields.io/badge/GitHub-F8BBD0?style=for-the-badge&logo=github&logoColor=black"></a>
</p>

<br>

## 🧑‍💻 About Me

- 🎓 Final-year B.Tech ECE @ KIET Group of Institutions, Ghaziabad (2023–27) — CGPA 7.7
- 🎙️ Recently interned as an **AI Engineer at Merlin Voice**, owning a voice profiler for English, Hindi and Hinglish speech
- 🛠️ Built **GitRAG** (codebase RAG assistant) and **AI-Inference-Gateway** (multi-provider LLM router)
- 📚 Studying QLoRA fine-tuning and MLOps (MLflow, W&B, CI/CD for ML pipelines)
- 🏆 1000+ problems on LeetCode (Rating 1947, Knight) · CodeChef 4★ (Peak 1800)
- 📬 **kavi.g167@gmail.com**

<br>

## 💼 Experience

### 🎙️ AI Engineer Intern — Merlin Voice (piext.tech)
*Sep 2026 – Nov 2026 · Remote (Hyderabad)*

- Owned the Python **voice profiler** end to end: analyzes English, Hindi and Hinglish speech and returns metrics, scores and AI coaching feedback
- Benchmarked **CrisperWhisper, Whisper large-v3 and GPT** transcription for filler detection (Whisper large-v3: 3.5 min vs. 31 min for CrisperWhisper on 60 clips)
- Found a rule-based stage dropping most fillers the models caught (Hindi: 68/80 detected vs. 14/80 counted), then added **LLM context-aware verification**
- Mode-aware filler detection: accuracy **73.6% → 86.1%** on TTS clips; F1 **95.7% English / 90.0% Hinglish** on real recordings
- Built a recalibrator over 224 public clips that raised pause score from **19.75 → 63.31**
- Redesigned a **Qwen3.8-27B LLM-judge** evaluation after raw outputs were wrong ~41% of the time on pace and pauses: the LLM sets only relative expectations while the profiler supplies all measurements (faithfulness checks: 6/6 base, 19/20 adversarial)
- Built **Prometheus + Grafana** dashboards with 28 alerts and per-stage latency tracking
- Built **Swift iOS dictation app** features: cloud API with Apple Speech fallback, on-device model selection, and a Live Activity + keyboard recording control synced over an App Group (60 unit and 4 UI tests passing)

<br>

## ⚙️ Tech Stack

**Languages**
<p>
<a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"></a>
<a href="https://isocpp.org/"><img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"></a>
<a href="https://www.swift.org/"><img src="https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white"></a>
<a href="https://en.wikipedia.org/wiki/SQL"><img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"></a>
</p>

**LLM & RAG**
<p>
<a href="https://www.langchain.com/"><img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"></a>
<a href="https://www.langchain.com/langgraph"><img src="https://img.shields.io/badge/LangGraph-2E8555?style=for-the-badge"></a>
<a href="https://en.wikipedia.org/wiki/Learned_sparse_retrieval#Hybrid_search"><img src="https://img.shields.io/badge/Hybrid%20Search-5D3FD3?style=for-the-badge"></a>
<a href="https://www.sbert.net/examples/applications/cross-encoder/README.html"><img src="https://img.shields.io/badge/Reranking-C71585?style=for-the-badge"></a>
<img src="https://img.shields.io/badge/Multi--Query%20Retrieval-8E44AD?style=for-the-badge">
<img src="https://img.shields.io/badge/LLM%20Evaluation-E67E22?style=for-the-badge">
<a href="https://www.promptingguide.ai/"><img src="https://img.shields.io/badge/Prompt%20Engineering-10A37F?style=for-the-badge"></a>
<a href="https://www.sbert.net/"><img src="https://img.shields.io/badge/Sentence--Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"></a>
</p>

**ML, Speech & Data**
<p>
<a href="https://pytorch.org/"><img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"></a>
<a href="https://scikit-learn.org/"><img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"></a>
<a href="https://xgboost.ai/"><img src="https://img.shields.io/badge/XGBoost-006ACC?style=for-the-badge"></a>
<a href="https://shap.readthedocs.io/"><img src="https://img.shields.io/badge/SHAP-8A2BE2?style=for-the-badge"></a>
<a href="https://pandas.pydata.org/"><img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"></a>
<a href="https://numpy.org/"><img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"></a>
<img src="https://img.shields.io/badge/Whisper%20%2F%20faster--whisper-412991?style=for-the-badge&logo=openai&logoColor=white">
<img src="https://img.shields.io/badge/CrisperWhisper-D81B60?style=for-the-badge">
<img src="https://img.shields.io/badge/STT%20Benchmarking-00897B?style=for-the-badge">
<img src="https://img.shields.io/badge/Speaker%20Diarization-6A1B9A?style=for-the-badge">
</p>

**Backend**
<p>
<a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"></a>
<a href="https://developer.mozilla.org/en-US/docs/Glossary/REST"><img src="https://img.shields.io/badge/REST%20APIs-3F51B5?style=for-the-badge"></a>
<a href="https://docs.pydantic.dev/"><img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white"></a>
<a href="https://jwt.io/"><img src="https://img.shields.io/badge/JWT%20Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white"></a>
<a href="https://martinfowler.com/bliki/CircuitBreaker.html"><img src="https://img.shields.io/badge/Circuit%20Breakers-D35400?style=for-the-badge"></a>
<a href="https://en.wikipedia.org/wiki/Rate_limiting"><img src="https://img.shields.io/badge/Rate%20Limiting-C0392B?style=for-the-badge"></a>
</p>

**Databases, Infra & Observability**
<p>
<a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"></a>
<a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"></a>
<a href="https://www.trychroma.com/"><img src="https://img.shields.io/badge/ChromaDB-6E56CF?style=for-the-badge"></a>
<a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"></a>
<a href="https://prometheus.io/"><img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"></a>
<a href="https://grafana.com/"><img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"></a>
<a href="https://sentry.io/"><img src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white"></a>
<a href="https://developer.apple.com/xcode/"><img src="https://img.shields.io/badge/Xcode-147EFB?style=for-the-badge&logo=xcode&logoColor=white"></a>
<a href="https://git-scm.com/"><img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"></a>
<a href="https://github.com/"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

<br>

## 🚀 Featured Projects

<table width="100%">
<tr>
<td width="50%" valign="top">

### 🔎 GitRAG
**GitHub Codebase RAG Assistant** · *Feb – May 2026*

Source-cited question answering over any public Python repository.

- Code-aware chunking via `tree-sitter` at real function/class boundaries instead of fixed character counts
- LangGraph query rewriting + BM25/vector hybrid search + CrossEncoder reranking
- **100% success rate** on 10 held-out questions (667 chunks)
- Agentic pipeline with a 3-message sliding conversation window, deployed as a documented FastAPI service (Swagger/OpenAPI) on Render

<br>

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white">
<img src="https://img.shields.io/badge/LangGraph-2E8555?style=for-the-badge">
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<img src="https://img.shields.io/badge/ChromaDB-6E56CF?style=for-the-badge">
</p>

[![Repository](https://img.shields.io/badge/View-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kavisho-o/GitRAG)

</td>
<td width="50%" valign="top">

### ⚡ AI-Inference-Gateway
**Multi-Provider LLM Routing Layer** · *Jun – Jul 2026*

LLM gateway with automatic failover, rate limiting and cost tracking.

- Routes across **5 providers** (Groq, OpenAI, Anthropic, Gemini, Ollama) with fallback chains and per-provider circuit breakers
- Separates retryable from non-retryable errors to preserve retry budget
- Token-bucket rate limiting, response caching, and per-provider cost tracking from actual token usage
- Benchmarked latency and failover under concurrent load

<br>

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/Rate%20Limiting-C0392B?style=for-the-badge">
<img src="https://img.shields.io/badge/Circuit%20Breakers-D35400?style=for-the-badge">
</p>

[![Repository](https://img.shields.io/badge/View-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kavisho-o/ai-inference-gateway)

</td>
</tr>

</table>

<br>

## 🧩 Competitive Programming

<br>

<p align="center">
<img src="https://raw.githubusercontent.com/Kavisho-o/Kavisho-o/main/assets/leetcode_stats.svg" width="90%"/>
</p>


<p align="center">
<img src="https://raw.githubusercontent.com/Kavisho-o/Kavisho-o/main/assets/leetcode_heatmap.svg" width="90%"/>
</p>

<br>

**Contest Rating Journey**

<p align="center">
  <img src="https://raw.githubusercontent.com/Kavisho-o/Kavisho-o/main/assets/leetcode_contest_chart.svg" width="90%"/>
</p>

<br>

**CodeChef Stats** 

<p align="center">
  <img src="https://raw.githubusercontent.com/Kavisho-o/Kavisho-o/main/assets/codechef_stats.svg" width="60%"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kavisho-o/Kavisho-o/main/assets/codechef_chart.svg" width="90%"/>
</p>

<br>


## 📈 GitHub Analytics

<p align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F8BBD0,50:F48FB1,100:EC407A&height=4&width=800" width="70%"/>
</p>

<br>

<p align="center">
<img height="42" src="https://img.shields.io/badge/⬢_Most%20Used%20Languages-0d1117?style=for-the-badge&labelColor=F48FB1&color=0d1117"/>
</p>

<br>

<p align="center">
<img width="560" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Kavisho-o&layout=compact&hide_border=true&bg_color=0d1117&title_color=F48FB1&text_color=e0e0e0&hide_title=true&card_width=560&hide=jupyter%20notebook" />
</p>

<br><br>

<p align="center">
<img height="42" src="https://img.shields.io/badge/⬢_WakaTime_·_Last_7_Days-0d1117?style=for-the-badge&labelColor=EC407A&color=0d1117"/>
</p>

<br>

<p align="center">
<img width="560" src="https://github-stats-extended.vercel.app/api/wakatime?username=d0d75678-35ed-4c70-9494-bc7e1258cbcb&layout=compact&hide_border=true&bg_color=0d1117&title_color=F48FB1&text_color=e0e0e0&hide_title=true&card_width=560&t=1" />
</p>

<br>

<p align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F8BBD0,50:F48FB1,100:EC407A&height=4&width=800" width="70%"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Kavisho-o&hide_border=true&background=0D1117&ring=EC407A&fire=F48BD0&currStreakLabel=F8BBD0&currStreakNum=FFFFFF&sideLabels=e0e0e0&sideNums=e0e0e0&dates=e0e0e0" />
</p>

<p align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=Kavisho-o&hide_border=true&bg_color=0d1117&color=F48FB1&line=EC407A&point=F8BBD0&area=true&area_color=F48FB1" width="90%" />
</p>

<br>

<p align="center">
<i>Entropy is the enemy; architecture is the answer.</i>
</p>

<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:F48FB1,100:EC407A&height=100&section=footer" width="100%"/>
</p>
