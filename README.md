<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:FF6A45&height=150&section=header&text=Akilan%20J&fontColor=ffffff&fontSize=46&fontAlignY=38&desc=Software%20engineer%20in%20the%20making%20%C2%B7%20Class%20of%202027&descSize=16&descAlignY=60" width="100%" alt="Akilan J" />

<div align="center">

<a href="https://akilan-j.github.io/"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=FF6A45&center=true&vCenter=true&width=640&lines=I+build+systems+down+to+the+bytes%2C+not+just+the+endpoints.;Raft-replicated+KV+store+in+plain+Java.;HNSW+vector+index+~200x+faster+than+brute+force.;Full-stack+AI+products+with+Next.js+%2B+FastAPI.;Open+to+SDE+roles+%E2%80%94+let's+talk!" alt="Typing intro" /></a>

[![Portfolio](https://img.shields.io/badge/Portfolio-akilan--j.github.io-FF6A45?style=for-the-badge&logo=googlechrome&logoColor=white)](https://akilan-j.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akilan-jayakumar-63178129a/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:akilansathya77@gmail.com)

</div>

---

### 👋 About me

- 🎓 Final-year CS undergrad at **Amrita Vishwa Vidyapeetham**, graduating **2027**
- 🛠️ Split focus: **low-level systems** and **full-stack product builds** — I want both on record, not just one
- ⚙️ I like to understand things by building them: a Raft-replicated database and a vector index, from scratch, with no frameworks
- 📏 I measure what I build — every systems project here ships with benchmarks and the scripts to reproduce them
- 🎯 **Looking for SDE roles** — [say hi](mailto:akilansathya77@gmail.com)

### 🧱 Systems, built from scratch

<table>
<tr>
<td width="50%" valign="top">

#### [⚙️ kvstore](https://github.com/Akilan-J/kvstore)
Durable, **Raft-replicated** key-value store in plain Java.

- Write-ahead log with CRC-checked, crash-safe recovery
- Hand-rolled TCP protocol
- Leader election, log replication, quorum-committed writes
- Chaos test kills the leader mid-write and checks nothing acknowledged is lost

**25.8k reads/s · p50 0.18 ms · 0 dependencies**

</td>
<td width="50%" valign="top">

#### [🧭 hnsw](https://github.com/Akilan-J/hnsw)
The **approximate nearest-neighbour index** behind vector databases, in plain Java.

- Built step by step: brute force → flat NSW graph → full hierarchy
- Benchmarked on SIFT1M (1M × 128-d vectors) against exact search
- Found the neighbour-selection rule, not the hierarchy, does most of the work

**~200× faster than brute force at 95% recall · 0 dependencies**

</td>
</tr>
</table>

### 🚀 Products

<table>
<tr>
<td width="50%" valign="top">

#### [💸 FinAI](https://github.com/Akilan-J/FinAI)
AI-assisted personal finance app. Receipt OCR runs on a Celery worker; Gemini powers the assistant.

`Next.js` `FastAPI` `PostgreSQL` `Redis` `Celery`

</td>
<td width="50%" valign="top">

#### [⚽ FootBot](https://github.com/Akilan-J/FootBot)
RAG football-tactics analyst: tactical literature embedded in FAISS so answers are grounded in real analysis.

`FastAPI` `FAISS` `LLMs` `RAG`

</td>
</tr>
</table>

<p align="center"><a href="https://akilan-j.github.io/#work"><b>→ More projects, a live 3D HNSW demo and a Raft playground on my portfolio</b></a></p>

### 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,cpp,python,ts,js&theme=dark" alt="Languages" /><br/>
  <img src="https://skillicons.dev/icons?i=react,nextjs,fastapi,threejs,tailwind&theme=dark" alt="Frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,redis,docker,git,linux&theme=dark" alt="Tools" />
</p>

### 📈 GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Akilan-J&theme=tokyonight&hide_border=true&ring=FF6A45&fire=FF6A45&currStreakLabel=FF6A45" alt="GitHub streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Akilan-J/Akilan-J/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Akilan-J/Akilan-J/output/github-snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/Akilan-J/Akilan-J/output/github-snake.svg" />
</picture>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF6A45,100:0d1117&height=90&section=footer" width="100%" alt="" />
