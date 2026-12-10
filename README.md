<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=26&duration=3500&pause=1200&color=7C6FF6&center=true&vCenter=true&width=600&lines=Hey+there%2C+I'm+Tanisha+Choudhary+%F0%9F%91%8B;Applied+ML+%26+Computer+Vision;Scientific+ML+researcher+in+the+making" alt="Hey there, I'm Tanisha Choudhary" />

**CSE '28 @ BIT Mesra** · Applied ML & Computer Vision · Research Intern [@ IIIT Hyderabad](#-experience) · Head [@ E-Cell BIT Mesra](#-leadership--achievements)

<a href="https://github.com/Tannuuuu"><img src="https://img.shields.io/badge/@Tannuuuu-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="mailto:tanisha090405@gmail.com"><img src="https://img.shields.io/badge/tanisha090405@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/tanisha303/"><img src="https://img.shields.io/badge/tanisha303-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://tannuuuu.github.io/"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio" /></a>
<img src="https://komarev.com/ghpvc/?username=Tannuuuu&style=flat-square&color=7C6FF6&label=Profile+views" alt="Profile views" />

</div>

---

### 🌱 About me

```python
tanisha = {
    "studying":    "B.Tech CSE @ BIT Mesra (2024 – 2028) · CGPA 8.1",
    "researching": "Equation discovery for epidemic dynamics (SINDy vs neural forecasters)",
    "building":    "Computer vision & ML systems that turn raw data into decisions",
    "cares_about": ["leakage-free evaluation", "interpretable models", "LLM evals"],
    "open_to":     ["research collaborations", "ML / CV internships", "hackathons"],
}
```

<p>
<img src="https://img.shields.io/badge/Focus-Computer%20Vision-7C6FF6?style=flat-square" />
<img src="https://img.shields.io/badge/Focus-Applied%20ML-7C6FF6?style=flat-square" />
<img src="https://img.shields.io/badge/Research-Scientific%20ML-5A67D8?style=flat-square" />
<img src="https://img.shields.io/badge/🥈%20GDG%20HackQuest-2nd%20Place-4A5568?style=flat-square" />
<img src="https://img.shields.io/badge/Flipkart%20GRiD%208.0-National%20Semi--Finalist-4A5568?style=flat-square" />
</p>

---

## 🛠️ Works

### ⭐ Featured Projects

#### 🌫️ [VaayuNetra](https://github.com/Tannuuuu/VaayuNetra_Authority) — Hyper-Local Pollution Event Detection
<sub>[Authority app](https://github.com/Tannuuuu/VaayuNetra_Authority) · [Citizen client](https://github.com/Tannuuuu/VaayuNetra_Client) · [Live dashboard](https://vaayunetra-authority.onrender.com/dashboard) · 🥈 **2nd Place, GDG HackQuest** (24-hour hackathon, 700+ registrants)</sub>

- Fuses **5 data streams** (citizen photo reports, IoT sensors, CPCB stations, NASA FIRMS / Sentinel-5P satellite data, live weather) into geo-tagged, confidence-scored pollution events.
- Per-source streaming ingestion merged into a single event feed; models downwind spread with a Gaussian plume and flags schools and hospitals in the plume path.
- Owned the **authority dashboard end to end**: risk score, probable cause, timeline and recommended actions, routed to the responsible authority.

`Python` · `FastAPI` · `PostgreSQL/PostGIS` · `React` · `TypeScript` · `Flutter` · `Docker`

#### 🥭 [KalFresh](https://github.com/Tannuuuu/KalFresh_NorthSouth) — Shelf-Life Prediction from Produce Images
<sub>[Live demo](https://kalfresh-northsouthgit.streamlit.app/) · IIT Bombay Computer Vision AI Hackathon</sub>

- Image-to-decision pipeline over **13.6k images**: segmentation + 38 colour, texture and spectral features feeding a multi-task LightGBM model for ripeness, shelf life and quality.
- Fruit-level splits to prevent leakage → **97.3% within-one-stage accuracy**; adding storage temperature cut shelf-life error from **2.46 → 1.67 days MAE**.
- Turns predictions into First-Expired-First-Out actions (**simulated waste 21.7% → 14.2%** vs FIFO); shipped as a Streamlit app plus a CLI / JSON API.

`Python` · `OpenCV` · `LightGBM` · `Pandas` · `Streamlit`

#### ✍️ [Scriptify](https://github.com/Tannuuuu/Scriptify) — Handwriting-to-Audio Accessibility Tool

- End-to-end pipeline that turns photos of handwritten notes into natural speech with **< 5% word error rate**, tuned on 300+ pages of handwritten academic notes.
- Optimised the 4-stage pipeline (upload → OCR → text clean-up → speech synthesis) to **< 2 s per page**.

`Python` · `PyTorch` · `Google Vision OCR` · `OpenAI API` · `gTTS` · `Flask`

### 🧩 More Projects

| Project | What it does | Stack |
|---|---|---|
| **MVR-EEG** <sub>B.Tech minor project</sub> | Autism classification from EEG. Audited 367 raw recordings, caught and fixed two silent data flaws, and benchmarked 12 models up to graph attention networks; best reached **0.80 ROC-AUC** under leakage-free subject-wise CV. | Python, SciPy, scikit-learn, Riemannian geometry, GCN / GAT |
| **[RiskLens](https://github.com/Tannuuuu/RiskLens)** | Real-time transaction fraud detection. An Isolation Forest scores every transaction, threshold crossings raise severity-ranked alerts, and a model page retrains and tracks precision, recall, F1 and AUC-ROC across versions. | FastAPI, PostgreSQL, React, Docker |
| **[Alzera](https://github.com/Tannuuuu/Alzera)** | Clinical decision-support prototype that prioritises patients for progressive diagnostic evaluation: longitudinal risk trajectories, explainable factors, and clinician accept/override controls with a full audit trail. Synthetic data only. | Next.js 14, TypeScript, FastAPI |
| **FlowAI** | Adaptive traffic-signal control for Smart India Hackathon 2025 (Govt. of Odisha): congestion prediction and emergency-vehicle prioritisation. Qualified for the SIH 2025 regional round. | OpenCV, ML |
| **[Po_generator](https://github.com/Tannuuuu/Po_generator)** | Turns a messy order spreadsheet into vendor-wise Purchase Orders with totals and tax, flags orders past turnaround time, and bundles everything into one ZIP. | Python, Pandas, OpenPyXL, Streamlit |

### 🤝 Open Source

**[DevTrack](https://github.com/Tannuuuu/devtrack)** — developer productivity dashboard · PR #4511 (merged) · Issue #4509
- Found and reported a bug where the AI Mentor and Personality Report prompts passed `(unknown)` placeholders as real repo names, making the LLM hallucinate advice about non-existent repos.
- Fixed the prompt builders, 2 API routes and the fallback report; extended the **LLM eval grader** to catch hallucinated repo names; added unit tests (9 files, +95/−11).

`TypeScript` · `Next.js` · `LLM prompts & evals` · `Vitest`

---

## 💼 Experience

**🔬 Research Intern, Scientific Machine Learning — CCNSB Lab, IIIT Hyderabad** <sub>Mar 2026 – Jul 2026 · Advisor: Prof. Chittaranjan Hens</sub>
- Implemented **SINDy** (sparse symbolic regression) with PySINDy, NumPy and SciPy to recover the governing differential equations of epidemic spread from noisy time-series data.
- Stress-tested equation recovery across a grid of noise levels and sampling rates to map where the true model terms are reliably recovered.
- Benchmarked neural-network forecasters against the recovered equation models, quantifying the trade-off between forecast accuracy and interpretability.

---

## 🧰 Skills

**Languages**

<img src="https://skillicons.dev/icons?i=python,cpp,ts,java&theme=dark" alt="Python, C++, TypeScript, Java" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />

**AI & ML**

<img src="https://skillicons.dev/icons?i=pytorch,sklearn,opencv&theme=dark" alt="PyTorch, scikit-learn, OpenCV" />

<img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square&logo=microsoft&logoColor=white" alt="LightGBM" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy" />
<img src="https://img.shields.io/badge/PySINDy-4A5568?style=flat-square" alt="PySINDy" />
<img src="https://img.shields.io/badge/LLM%20APIs-412991?style=flat-square&logo=openai&logoColor=white" alt="LLM APIs" />
<img src="https://img.shields.io/badge/Prompt%20Engineering-4A5568?style=flat-square" alt="Prompt engineering" />
<img src="https://img.shields.io/badge/LLM%20Evaluation-4A5568?style=flat-square" alt="LLM evaluation" />

**Backend & Web**

<img src="https://skillicons.dev/icons?i=fastapi,flask,nextjs,react,postgres&theme=dark" alt="FastAPI, Flask, Next.js, React, PostgreSQL" />

<img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostGIS" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
<img src="https://img.shields.io/badge/REST%20APIs-4A5568?style=flat-square" alt="REST APIs" />

**Tools**

<img src="https://skillicons.dev/icons?i=git,github,docker,vscode&theme=dark" alt="Git, GitHub, Docker, VS Code" />

<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />

---

## 🏆 Leadership & Achievements

- 🥈 **2nd Place, HackQuest by Google Developer Groups** — 24-hour hackathon, 700+ registrants
- 🇮🇳 **National Semi-Finalist, Flipkart GRiD 8.0** — national engineering challenge
- 🚦 **SIH 2025 Regional Round** — FlowAI
- 🚀 **Head, E-Cell BIT Mesra** <sub>(Jan 2026 – Present)</sub> — lead a 30-member team for E-Summit (5,000+ attendees)

---

## 🎓 Education

- **B.I.T Mesra** — B.Tech, Computer Science & Engineering <sub>(2024 – 2028)</sub> · CGPA 8.1
  <sub>Coursework: DSA · OOP · DBMS · Operating Systems · Computer Networks · Linear Algebra</sub>
- **Class XII (ISC)** — 85.2% <sub>(2023)</sub>

---

## 📊 GitHub at a glance

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Tannuuuu&show_icons=true&hide_border=true&theme=transparent&title_color=7C6FF6&icon_color=7C6FF6&text_color=8B949E&rank_icon=github&include_all_commits=true" alt="Tanisha's GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tannuuuu&layout=compact&hide_border=true&theme=transparent&title_color=7C6FF6&text_color=8B949E&langs_count=6" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=Tannuuuu&hide_border=true&background=00000000&ring=7C6FF6&fire=7C6FF6&currStreakLabel=7C6FF6&sideLabels=8B949E&dates=8B949E&currStreakNum=8B949E&sideNums=8B949E&stroke=30363D" alt="GitHub streak" />

</div>

### 📈 Activity

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Tannuuuu&bg_color=00000000&color=8B949E&line=7C6FF6&point=7C6FF6&area=true&area_color=7C6FF6&hide_border=true" alt="Tanisha's contribution graph" />

<div align="center">

<sub>Thanks for stopping by ✨</sub>

</div>
