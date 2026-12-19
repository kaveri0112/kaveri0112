<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=2500&pause=800&color=38BDF8&center=true&vCenter=true&width=900&height=60&lines=Hi%2C+I'm+Kaveri+Jarhad+%F0%9F%91%8B;AI+%26+Data+Science+%7C+HPC+%7C+Machine+Learning;Building+ML+systems+that+run+fast+and+run+green" alt="Typing banner" />

**M.Sc. AI & Data Science · HPC-AI Scholar at C-DAC Pune · B.Sc. Data Science Gold Medalist**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kaveri--jarhad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaveri-jarhad-519525297)
[![Email](https://img.shields.io/badge/Email-kaverijarhad2004@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kaverijarhad2004@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-kaveri0112-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kaveri0112)
![Location](https://img.shields.io/badge/Pune%2C_India-0F172A?style=for-the-badge&logo=googlemaps&logoColor=22C55E)

</div>

---

### `01` // About Me

```bash
kaveri@hpc-ai:~$ whoami
Kaveri Avinash Jarhad | AI & Data Science | HPC-AI Scholar @ C-DAC Pune

kaveri@hpc-ai:~$ cat focus.txt
Machine Learning · Parallel Computing (MPI, OpenMP) · SLURM Clusters · Data Analytics · Green Computing

kaveri@hpc-ai:~$ cat status.txt
Open to Data Scientist, AI/ML Engineer and HPC Engineer roles and research internships
```

I build machine learning systems and care about how they run: **fast, reproducible and energy-aware**. I'm pursuing an **M.Sc. in AI & Data Science** at Indira University and an **Advanced Certificate Course in HPC-AI at C-DAC ACTS, Pune**. I graduated **B.Sc. Data Science with a 9.73 CGPA, 1st rank and a University Gold Medal**.

- 🔬 **TIFR Vigyan Vidushi Scholar (2026)**, Computer Science summer school at TIFR Mumbai
- 🏆 **2nd Prize, National Conference Poster Award** for the FinPower Her product architecture
- ⚡ Working on the overlap of **HPC + ML**: predicting job runtime, failure risk and carbon cost on SLURM clusters
- 🌱 Currently exploring: **quantum computing fundamentals**, especially hybrid HPC-quantum workflows

---

### `02` // Featured Projects

#### 🌿 [GreenHPC Advisor](https://github.com/kaveri0112/green-hpc-advisor): AI-driven Runtime, Resource and Carbon Advisor for SLURM Clusters

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![OpenMP](https://img.shields.io/badge/OpenMP-1E293B?style=flat-square)
![MPI](https://img.shields.io/badge/MPI-0F172A?style=flat-square)
![SLURM](https://img.shields.io/badge/SLURM-0284C7?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Team project (5 members) built during the C-DAC HPC-AI course. It predicts a job's **runtime and failure risk** and recommends **cores, nodes, memory and wall time** for SLURM jobs on a master + 3-worker cluster.

| Metric | Result |
|---|---|
| Benchmark runs (C: sequential, OpenMP, MPI) | **318** measured runs |
| Runtime model (log-linear) | **R² 0.92**, grouped-CV **MAPE 12.8%** |
| Failure classifier (Random Forest) | **F1 0.95** |
| Extras | per-job energy and carbon (gCO₂e) estimate, live node monitoring, Flask dashboard + REST API, SQLite history, 200+ automated tests |

```bash
$ sbatch run_benchmark.slurm   # collect data
$ python advisor.py --job my_job.sh   # get runtime, risk and resource advice
```

#### 💸 [FinPower Her](https://github.com/kaveri0112/finpower-her): Financial Literacy and Analytics Platform for Women

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

A secure web app for budgeting, expense tracking, SIP and EMI calculators, portfolio tracking and gamified financial lessons. **2nd Prize, National Conference Poster Award.**

- 🤖 **AI features:** TF-IDF + logistic regression expense categorisation, z-score anomaly alerts, Ridge-regression price forecasts, 3,000-path Monte Carlo projections
- 🔐 **Security:** scrypt password hashing, per-user data encryption, login lockout, CSRF checks
- ✅ Automated tests with pytest

#### 📊 Data Analytics Projects

| Project | What it does | Stack |
|---|---|---|
| [Used Cars Price Prediction](https://github.com/kaveri0112/Used-Cars-Price-Prediction) | Linear and Lasso regression with one-hot encoding. Lasso: **84% R²** vs 83% for Linear | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |
| [Ferns & Petals Sales Analysis](https://github.com/kaveri0112/FNP-Sales-Analysis) | Dashboard answering 10 business questions on sales, products, cities and delivery time | ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=flat-square&logoColor=black) |
| [Superstore Sales Analysis](https://github.com/kaveri0112/SuperStore-Sales-Analysis-Using-PowerBI) | Power BI KPIs (sales, profit, discount, quantity) by region, category and segment, with forecasting | ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) |

---

### `03` // Tech Stack

| Layer | Tools |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square) ![Bash](https://img.shields.io/badge/Bash-121011?style=flat-square&logo=gnubash&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **AI and ML** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) |
| **HPC and Systems** | ![SLURM](https://img.shields.io/badge/SLURM-0284C7?style=flat-square) ![MPI](https://img.shields.io/badge/MPI-0F172A?style=flat-square) ![OpenMP](https://img.shields.io/badge/OpenMP-1E293B?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **Backend and Data** | ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![REST API](https://img.shields.io/badge/REST_API-0F172A?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |
| **Analytics and BI** | ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white) ![Excel](https://img.shields.io/badge/Advanced_Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |

---

### `04` // Education and Training

| When | What |
|---|---|
| 07/2026 – Present | **ACC in High Performance Computing and AI**, C-DAC ACTS, Pune |
| 2026 – 2028 | **M.Sc. AI & Data Science**, Indira University, Pune |
| 2023 – 2026 | **B.Sc. Data Science**, Yashavantrao Chavan Institute of Science, Satara. CGPA **9.73**, 1st rank, University Gold Medal |
| 2026 | **TIFR Vigyan Vidushi Summer School** (Computer Science), TIFR Mumbai |

---

### `05` // Achievements

- 🥇 **1st Rank and Gold Medalist**, B.Sc. Data Science (2026)
- 🏆 **2nd Prize, National Conference Poster Award** (FinPower Her)
- 🎓 **TIFR Vigyan Vidushi Scholar** (2026)
- 💡 **DXC Progressing Minds Scholarship** and **SheFi Season 16 Tech Empowerment Scholarship**
- 💻 **TCS CodeVita Season 13**, Global Rank 8,924

---

### `06` // Let's Connect

I'm open to **Data Science, AI/ML and HPC** opportunities and to research internships. Ideas, feedback and collaborations are welcome.

📧 [kaverijarhad2004@gmail.com](mailto:kaverijarhad2004@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/kaveri-jarhad-519525297)

---

### `07` // Contribution Snake

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaveri0112/kaveri0112/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kaveri0112/kaveri0112/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/kaveri0112/kaveri0112/output/github-contribution-grid-snake.svg" />
</picture>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&duration=3000&pause=1000&color=94A3B8&center=true&vCenter=true&width=700&height=30&lines=Engineered+for+speed+and+sustainability;Open+to+research+%26+systems+discussions" alt="Footer" />
</div>
