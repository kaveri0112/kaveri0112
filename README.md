<div align="center">

<img src="assets/banner.svg" alt="Kaveri Jarhad: AI & Data Science, HPC-AI Scholar at C-DAC Pune" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=2600&pause=800&color=38BDF8&center=true&vCenter=true&width=900&height=50&lines=Building+ML+systems+that+run+fast+and+run+green;Predicting+HPC+job+runtime%2C+risk+and+carbon+cost;Turning+data+into+decisions+with+Python%2C+SQL+%26+Power+BI" alt="Typing animation" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kaveri--jarhad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaveri-jarhad-519525297)
[![Email](https://img.shields.io/badge/Email-Say_hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kaverijarhad2004@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-kaveri0112-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kaveri0112)
![Location](https://img.shields.io/badge/Pune%2C_India-0F172A?style=for-the-badge&logo=googlemaps&logoColor=22C55E)
![Status](https://img.shields.io/badge/Open_to-Data_%7C_AI%2FML_%7C_HPC_roles-22C55E?style=for-the-badge)

</div>

<img src="assets/divider.svg" width="100%" alt="" />

### `01` // About Me

```bash
kaveri@hpc-ai:~$ whoami
Kaveri Avinash Jarhad  |  AI & Data Science  |  HPC-AI Scholar @ C-DAC Pune

kaveri@hpc-ai:~$ cat focus.txt
Machine Learning · Parallel Computing (MPI, OpenMP) · SLURM Clusters · Data Analytics · Green Computing

kaveri@hpc-ai:~$ cat now.txt
M.Sc. AI & Data Science  +  ACC in HPC-AI  +  exploring quantum computing fundamentals
```

I build machine learning systems and care about **how they run**: fast, reproducible and energy-aware. I graduated **B.Sc. Data Science with a 9.73 CGPA, 1st rank and a University Gold Medal**, and I'm now pursuing an **M.Sc. in AI & Data Science** alongside the **Advanced Certificate Course in HPC-AI at C-DAC ACTS, Pune**.

<img src="assets/focus-areas.svg" width="100%" alt="Focus areas: HPC, Machine Learning, Data Analytics, Software Engineering" />

<img src="assets/divider.svg" width="100%" alt="" />

### `02` // Featured Project: GreenHPC Advisor

> **An AI-driven runtime, resource and carbon advisor with live monitoring for SLURM clusters.**
> Team project (5 members) built during the C-DAC HPC-AI course. 🔗 [**View repository**](https://github.com/kaveri0112/green-hpc-advisor)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![OpenMP](https://img.shields.io/badge/OpenMP-1E293B?style=flat-square)
![MPI](https://img.shields.io/badge/MPI-0F172A?style=flat-square)
![SLURM](https://img.shields.io/badge/SLURM-0284C7?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

Users usually *guess* the cores, nodes and memory to request for an HPC job. GreenHPC Advisor predicts the **runtime and failure risk** first, recommends **cores, nodes, memory and wall time**, and estimates the **energy and carbon (gCO₂e)** cost of each job.

<img src="assets/greenhpc-results.svg" width="100%" alt="GreenHPC Advisor results: R2 0.92, F1 0.95, MAPE 12.8 percent, 318 runs" />

```mermaid
flowchart LR
    A["C benchmarks<br/>sequential · OpenMP · MPI"] --> B["318 measured runs<br/>dataset"]
    B --> C["Data validation<br/>duplicates · missing · range"]
    C --> D["ML models<br/>runtime + failure risk"]
    D --> E["Advisor<br/>cores · nodes · memory · wall time"]
    E --> F["SLURM job scripts<br/>submit + monitor"]
    F --> G["Flask dashboard + REST API<br/>SQLite history"]
    G -. feedback .-> D
    E --> H["Green module<br/>energy + CO2e per job"]
    classDef core fill:#0F172A,stroke:#38BDF8,color:#E2E8F0;
    classDef out fill:#052e1a,stroke:#22C55E,color:#E2E8F0;
    class A,B,C,D,E,F,G core;
    class H out;
```

- ⚙️ **Systems:** C benchmark suite (sequential, OpenMP, MPI) on a master + 3-worker SLURM cluster
- 🤖 **ML:** log-linear runtime model (**R² 0.92**, grouped-CV **MAPE 12.8%**) and Random Forest failure classifier (**F1 0.95**)
- 🌱 **Green computing:** per-job energy and carbon estimate, live node monitoring
- ✅ **Engineering quality:** Flask dashboard + REST API, SQLite history, **200+ automated tests**

<img src="assets/divider.svg" width="100%" alt="" />

### `03` // More Projects

#### 💸 [FinPower Her](https://github.com/kaveri0112/finpower-her): Financial Literacy and Analytics Platform for Women
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Award](https://img.shields.io/badge/🏆_2nd_Prize-National_Conference_Poster_Award-F59E0B?style=flat-square)

A secure web app for budgeting, expense tracking, SIP and EMI calculators, goal planning, portfolio tracking and gamified financial lessons.

```mermaid
flowchart LR
    U["User"] --> API["Flask REST API<br/>input validation"]
    API --> M["Money tools<br/>budget · SIP · EMI · goals · portfolio"]
    API --> AI["ML layer"]
    AI --> AI1["TF-IDF + Logistic Regression<br/>expense categories"]
    AI --> AI2["Z-score alerts<br/>anomaly detection"]
    AI --> AI3["Ridge regression<br/>price forecasts"]
    AI --> AI4["Monte Carlo<br/>3,000 paths"]
    API --> S[("SQLite<br/>per-user encrypted data")]
    API --> G["Gamified learning<br/>quizzes · points · badges"]
    classDef sec fill:#052e1a,stroke:#22C55E,color:#E2E8F0;
    class S sec;
```

🔐 **Security:** scrypt password hashing · per-user data encryption · login lockout · CSRF checks · automated tests

#### 📊 Data Analytics Projects

| Project | What it shows | Stack |
|---|---|---|
| 🚗 [**Used Cars Price Prediction**](https://github.com/kaveri0112/Used-Cars-Price-Prediction) | Linear vs Lasso regression with one-hot encoding. **Lasso reached 84% R²** (Linear 83%) | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |
| 🌸 [**Ferns & Petals Sales Analysis**](https://github.com/kaveri0112/FNP-Sales-Analysis) | Dashboard answering **10 business questions** on sales, products, cities and delivery time | ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=flat-square&logoColor=black) |
| 🛒 [**Superstore Sales Analysis**](https://github.com/kaveri0112/SuperStore-Sales-Analysis-Using-PowerBI) | Power BI KPIs (sales, profit, discount, quantity) by region, category and segment, with forecasting | ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) |

<div align="center">
<img src="assets/used-car-r2.svg" width="60%" alt="Used car price prediction: Linear 83 percent vs Lasso 84 percent R-squared" />
</div>

<img src="assets/divider.svg" width="100%" alt="" />

### `04` // Tech Stack

| Layer | Tools |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square) ![Bash](https://img.shields.io/badge/Bash-121011?style=flat-square&logo=gnubash&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **AI & ML** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) |
| **HPC & Systems** | ![SLURM](https://img.shields.io/badge/SLURM-0284C7?style=flat-square) ![MPI](https://img.shields.io/badge/MPI-0F172A?style=flat-square) ![OpenMP](https://img.shields.io/badge/OpenMP-1E293B?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) |
| **Backend & Data** | ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![REST API](https://img.shields.io/badge/REST_API-0F172A?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |
| **Analytics & BI** | ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white) ![Excel](https://img.shields.io/badge/Advanced_Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |

<img src="assets/divider.svg" width="100%" alt="" />

### `05` // Journey and Academics

<img src="assets/journey.svg" width="100%" alt="Timeline from 2021 to 2026" />

<img src="assets/academics.svg" width="100%" alt="Academic performance bars" />

| When | What |
|---|---|
| 07/2026 – Present | **ACC in High Performance Computing and AI**, C-DAC ACTS, Pune |
| 2026 – 2028 | **M.Sc. AI & Data Science**, Indira University, Pune |
| 2023 – 2026 | **B.Sc. Data Science**, Yashavantrao Chavan Institute of Science, Satara · CGPA **9.73** · 1st Rank · University Gold Medal |
| 2026 | **TIFR Vigyan Vidushi Summer School** (Computer Science), TIFR Mumbai |

<img src="assets/divider.svg" width="100%" alt="" />

### `06` // Achievements

| | |
|---|---|
| 🥇 **1st Rank and Gold Medalist** | B.Sc. Data Science (2026) |
| 🏆 **2nd Prize, National Conference Poster Award** | Presented the FinPower Her product architecture |
| 🎓 **TIFR Vigyan Vidushi Scholar** | Computer Science summer school, TIFR Mumbai (2026) |
| 💡 **DXC Progressing Minds Scholarship** and **SheFi Season 16 Scholarship** | Tech empowerment awards |
| 💻 **TCS CodeVita Season 13** | Global Rank 8,924 |

<img src="assets/divider.svg" width="100%" alt="" />

### `07` // Let's Connect

I'm open to **Data Science, AI/ML and HPC** roles and to research internships. Ideas, feedback and collaborations are very welcome.

<div align="center">

[![Email](https://img.shields.io/badge/📧_kaverijarhad2004@gmail.com-EA4335?style=for-the-badge)](mailto:kaverijarhad2004@gmail.com)
[![LinkedIn](https://img.shields.io/badge/💼_Connect_on_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/kaveri-jarhad-519525297)

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&duration=3000&pause=1000&color=94A3B8&center=true&vCenter=true&width=700&height=30&lines=Engineered+for+speed+and+sustainability;Open+to+research+%26+systems+discussions" alt="Footer" />

</div>

<!--
OPTIONAL: contribution snake.
Enable it only after you run the "Generate Contribution Snake" workflow once (Actions tab -> Run workflow).
That creates the `output` branch the images load from. Then delete the comment markers around this block.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaveri0112/kaveri0112/output/github-contribution-grid-snake-dark.svg" />
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/kaveri0112/kaveri0112/output/github-contribution-grid-snake.svg" />
</picture>
</div>
-->
