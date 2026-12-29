<h1 align="center">Hi, I'm Charan</h1>

<p align="center">
  I turn messy public data into tools people can make decisions with — dashboards, AI agents, and MCP servers —<br/>
  and I test where they break.
</p>

<p align="center">
  <a href="https://github.com/Charan1845?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=flat-square&logo=github&logoColor=white" alt="Repositories" /></a>
  <a href="https://devgear.onrender.com"><img src="https://img.shields.io/badge/DevGear_Live-0F766E?style=flat-square" alt="DevGear Live" /></a>
  <a href="https://crowdcast-charan.streamlit.app"><img src="https://img.shields.io/badge/Crowdcast_Live-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Crowdcast Live" /></a>
</p>

Developer based in Hyderabad. Most of my work sits where data meets backend engineering — building voice/MCP tools, deterministic AI pipelines, computer vision apps, and interactive dashboards. Right now I'm going deeper on **DSA** and **system design**, with a simple rule: fewer projects, finished properly.

---

## Featured Work

### [AdmitPath](https://github.com/Charan1845/admitpath) &nbsp;·&nbsp; <sub>33,560 official cutoffs · 15 MCP tools · 48 tests · ~10–40 ms</sub>

`Python` · `MCP` · `Starlette` · `SQLite` · `pdfplumber` · `pytest`

An Alexa+ add-on (MCP server) built for the Amazon Developer Challenge to help families navigate JEE (JoSAA) and Telangana (TG EAPCET) engineering admissions.

- **Data & logic:** Parsed 33,560 JoSAA final-round cutoffs (2023–2025) and TG EAPCET 2025 last ranks for 165 Telangana colleges from official archives and PDFs. Filters by eligible quota, category, and female-only seats, sorting colleges into Safe, Target, and Reach with every number shown.
- **Engineering:** 15 typed MCP tools over stateless Streamable HTTP answering from local SQLite in ~10–40 ms (under Alexa+'s 500 ms limit), paired with a simulated Alexa+ voice web client that logs every JSON-RPC call.
- **Verification:** 48 tests covering home-state rules, Goa/J&K quotas, Telangana categories, and spoken aliases ("NITW", "triple IT Allahabad", two BVRIT campuses) — testing caught real bugs like "ECE" resolving to Electrical and Electronics first.

### [LEKHA](https://github.com/Charan1845/lekha) &nbsp;·&nbsp; <sub>93.1% match rate · 0 false positives · 127 tests</sub>

`Python` · `Llama 3.2 (Ollama)` · `JavaScript` · `pytest` · `GitHub Actions`

An AI finance controller for multi-source settlement reconciliation built for Razorpay merchants, graded against a sealed answer key.

- **Why code over LLM:** Tested an LLM on order-to-bank matching first — it scored 0/9 even with retries, while deterministic Python scored 3/3 immediately. All calculations run in zero-dependency Python; Llama 3.2 only explains unresolved lines.
- **Evaluation:** 93.1% settlement match rate on held-out months with 0 false positives, catching every duplicate charge and stray credit. A 248-run sensitivity analysis puts the honest range at 76.3%–98.1%.
- **Verification:** 127 tests in CI, including cross-engine parity tests that run identical inputs through both the Python and browser reconciliation engines and fail on any disagreement.

### [DevGear](https://github.com/Charan1845/ecommerce-website) &nbsp;·&nbsp; [Live demo](https://devgear.onrender.com) &nbsp;·&nbsp; <sub>149 tests · deployed</sub>

`Node.js` · `Express` · `PostgreSQL` · `SQLite` · `REST`

A full-stack e-commerce store designed around stock-safe checkout so two buyers racing for the last item can't both win.

- **Concurrency:** Checkout performs the stock check and decrement atomically in a single SQL statement inside a transaction, rolling back on mid-checkout failure so inventory never drops below zero.
- **Verification:** 149 tests including concurrent PostgreSQL checkout tests asserting that two simultaneous requests for the last item produce one order and zero stock, plus auth (bcrypt + httpOnly JWT), pricing, login rate limiting, and payment signature checks.
- **Deployment:** Runs on SQLite locally and PostgreSQL in production (Render + Neon) behind one data interface, auto-creating and seeding its schema on first boot.

### [Crowdcast](https://github.com/Charan1845/crowdcast) &nbsp;·&nbsp; [Live demo](https://crowdcast-charan.streamlit.app) &nbsp;·&nbsp; <sub>47% lower error on group photos</sub>

`Python` · `TensorFlow/Keras` · `VGG-16` · `EfficientDet` · `Streamlit`

Counts people in any photo — from small everyday groups to dense crowds — by routing each image automatically between a detector and a density estimator.

- **Hybrid routing:** Sends small groups to tiled EfficientDet-Lite4 and crowds to CSRNet (VGG-16 transfer learning), cutting MAE from 6.52 to 3.43 on held-out everyday photos (1–13 people) and from 25.4 to 18.2 on 14–38 person photos.
- **Trade-off:** Because routing is automatic, MAE nudged from 13.4 to 16.3 on ShanghaiTech B and from 79.6 to 86.9 on dense Part A.
- **CPU & hosting:** Disabling TensorFlow's oneDNN cut CPU inference from ~60 s to ~1 s, and a lighter detector with compiled graphs brought peak memory from 3.5 GB down to 1.24 GB to run on free Streamlit hosting (weights served from a GitHub Release).

---

## Other Projects

- **[Zippto Night Owl](https://github.com/Charan1845/zippto-night-owl)** (`Python`, `MySQL`, `Streamlit`) — Unit economics and randomised free-delivery experiment analysis for midnight deliveries (00:00–04:00 IST) across 4 Indian cities over 16 weeks (340,249 raw order rows), with a CFO memo, executive report, and BI dashboard.
- **[Age & Gender Recognition](https://github.com/Charan1845/Age-and-Gender-Recognition)** (`Python`, `Flask`, `OpenCV`, `TensorFlow`) — YuNet face detection (~100× faster on CPU than RetinaFace/MTCNN, 340 KB) aligned by eye landmarks into a fine-tuned MobileNetV2, with train/serve crop consistency and browser camera capture (`getUserMedia`).
- **[Hydro Vision](https://github.com/Charan1845/hydro-vision)** (`Python`, `GeoPandas`, `Plotly`, `Streamlit`) — Combines normalised monsoon rainfall and dam storage into a drought index mapped across all 33 Telangana districts (2024–2025).
- **[PulseScore](https://github.com/Charan1845/healthcare-analytics-dashboard)** (`Python`, `Pandas`, `Plotly`, `Streamlit`) — Interactive analytics dashboard assessing hospital bed capacity, workforce distribution, and emergency readiness across India (Infosys Springboard capstone).

---

## Where This Is Going

<sub>Every completed line here corresponds to something shipped and tested, not just read about.</sub>

| Status | Area | Output |
| :--- | :--- | :--- |
| Done | Data analysis & geospatial visualisation | PulseScore, Hydro Vision (33 Telangana districts), Zippto Night Owl (340k+ orders) |
| Done | Deployed ML & computer vision | Age & Gender Recognition (CPU/browser), [Crowdcast](https://crowdcast-charan.streamlit.app) (hybrid detector + CSRNet) |
| Done | Full-stack & concurrency | [DevGear](https://devgear.onrender.com) — Express, PostgreSQL, atomic checkout, 149 tests |
| Done | Voice, MCP & deterministic AI | [AdmitPath](https://github.com/Charan1845/admitpath) (15 MCP tools, 48 tests), [LEKHA](https://github.com/Charan1845/lekha) (127 tests) |
| In progress | DSA & system design | Bridging *it works* to *it holds up under load* |
| Next | Production habits | CI, observability, and load testing applied to existing projects |

---

## Experience & Stack

**Infosys Springboard — Virtual Internship 6.0** · *Applied software development (Mentor: Mousami Shrivastava)*  
Built the PulseScore Healthcare Operations Analytics Dashboard as the capstone deliverable, covering data cleaning, metric design, and interactive visualisation.

- **Languages:** Python, JavaScript, SQL, Java, C
- **Data & ML:** Pandas, NumPy, GeoPandas, Plotly, TensorFlow/Keras, OpenCV, MCP, Ollama
- **Backend & Web:** Node.js, Express, Flask, Starlette, Streamlit, REST APIs, PostgreSQL, MySQL, SQLite
- **Testing & Hosting:** pytest, Git, GitHub Actions, Render, Neon
