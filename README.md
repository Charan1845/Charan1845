<h1 align="center">Charan</h1>

<p align="center">
  <b>Software &amp; AI Developer · Backend, MCP &amp; Data Systems</b><br/>
  I turn messy real-world data into tested, deployed tools
</p>

<p align="center">
  <a href="https://github.com/Charan1845?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=flat-square&logo=github&logoColor=white" alt="Repositories" /></a>
  <a href="https://devgear.onrender.com"><img src="https://img.shields.io/badge/DevGear_Live-0F766E?style=flat-square" alt="DevGear Live" /></a>
  <a href="https://crowdcast-charan.streamlit.app"><img src="https://img.shields.io/badge/Crowdcast_Live-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Crowdcast Live" /></a>
</p>

Based in Hyderabad. Currently going deeper on DSA, system design, and production engineering habits — focusing on shipping fewer projects, finished and tested properly.

## Highlights

- [LEKHA](https://github.com/Charan1845/lekha): deterministic Razorpay settlement reconciliation matched 93.1% of held-out settlements with 0 false positives against a sealed answer key, backed by 127 tests (including Python/JS parity checks).
- [AdmitPath](https://github.com/Charan1845/admitpath): self-hosted Alexa+ MCP server with 15 typed tools over 33,560 official JoSAA cutoffs and 165 Telangana colleges, answering in ~10–40 ms with 48 tests.
- [Crowdcast](https://github.com/Charan1845/crowdcast): hybrid people-counting pipeline cut MAE on everyday group photos from 6.52 to 3.43 and trimmed peak memory from 3.5 GB to 1.24 GB to run on free CPU hosting.

## Featured projects

### [AdmitPath](https://github.com/Charan1845/admitpath): Alexa+ MCP server for engineering admissions

A self-hosted MCP server built for the Amazon Developer Challenge that guides families through JEE (JoSAA) and Telangana (TG EAPCET) engineering admissions using official cutoff data.

- Uses official archives only: 33,560 JoSAA final-round opening and closing ranks (2023–2025) plus TG EAPCET 2025 last ranks for 165 Telangana colleges parsed from government PDFs. Filters by eligible quota, category, and gender seats, sorting options into Safe, Target, and Reach with the underlying numbers shown.
- Runs 15 typed tools over stateless Streamable HTTP (Starlette, SQLite), answering from local data in ~10–40 ms (under Alexa+'s 500 ms budget). Includes a simulated Alexa+ web client with voice I/O and live JSON-RPC inspection.
- 48 pytest tests cover home-state rules, Goa and J&K special quotas, category seats, and spoken aliases ("NITW", "triple IT Allahabad", two BVRIT campuses) — testing caught real bugs like "ECE" matching Electrical and Electronics first.

### [LEKHA](https://github.com/Charan1845/lekha): deterministic settlement reconciliation for Razorpay merchants

A multi-source finance reconciliation engine that maps bundled Razorpay bank payouts back to individual orders net of fees and GST, graded against a sealed answer key.

- Tested an LLM on order-to-bank matching first: it scored 0/9 even with retries, while deterministic Python scored 3/3 immediately. All calculations stay in zero-dependency Python; Llama 3.2 (via Ollama) only writes explanations for unresolved lines.
- Reached a 93.1% settlement match rate on held-out months with 0 false positives, catching every duplicate charge and stray credit. A 248-run sensitivity analysis over assumed parameters puts the honest range at 76.3%–98.1%.
- 127 tests run in GitHub Actions, including cross-engine parity tests that feed identical inputs into both the Python and browser reconciliation engines and fail on any disagreement.

### [Crowdcast](https://github.com/Charan1845/crowdcast) · [Live demo](https://crowdcast-charan.streamlit.app): hybrid people counting on CPU

Counts people in any photo — from small everyday groups to dense crowds — by routing each image automatically between an object detector and a density estimator.

- Routing small groups to tiled EfficientDet-Lite4 and dense scenes to CSRNet (VGG-16 transfer learning) cut MAE from 6.52 to 3.43 on held-out everyday photos (1–13 people) and from 25.4 to 18.2 on 14–38 person photos.
- What it traded off: because the router picks the crowd type automatically, MAE moved from 13.4 to 16.3 on ShanghaiTech B and from 79.6 to 86.9 on dense Part A.
- Trained on a laptop CPU with validation splits, early stopping, and staged fine-tuning. Disabling TensorFlow's oneDNN cut CPU inference from ~60 s to ~1 s, and a lighter detector with compiled graphs brought peak memory from 3.5 GB down to 1.24 GB for free Streamlit hosting (weights served from a GitHub Release).

### [DevGear](https://github.com/Charan1845/ecommerce-website) · [Live demo](https://devgear.onrender.com): stock-safe full-stack e-commerce store

An Express REST API, PostgreSQL, and vanilla HTML/CSS/JS store built so two concurrent buyers racing for the last item in stock cannot oversell it.

- Checkout performs the stock check and decrement atomically in one SQL statement inside a transaction, rolling back on mid-checkout failure so inventory never goes negative.
- 149 tests including concurrent PostgreSQL checkout tests asserting that two simultaneous buyers on the last item produce one order and zero stock, alongside auth (bcrypt + httpOnly JWT), pricing, login rate limiting, and payment signature checks.
- Uses SQLite locally and PostgreSQL in production (Render + Neon) behind a single data interface, auto-creating and seeding its schema on first boot. The free Render instance can take a moment to wake.

## More projects

- **[Zippto Night Owl](https://github.com/Charan1845/zippto-night-owl)**: end-to-end unit economics and randomised free-delivery experiment analysis for midnight deliveries (00:00–04:00 IST) across 4 Indian cities over 16 weeks (340,249 raw order rows), built with Python, MySQL 8.0, and a Streamlit BI dashboard with a CFO memo and executive report.
- **[Age & Gender Recognition](https://github.com/Charan1845/Age-and-Gender-Recognition)**: photo and live-camera age/gender estimation using YuNet face detection (~100× faster on CPU than RetinaFace/MTCNN, 340 KB) aligned by eye landmarks into a fine-tuned MobileNetV2, with train/serve crop consistency and a Flask + `getUserMedia` browser frontend.
- **[Hydro Vision](https://github.com/Charan1845/hydro-vision)**: geospatial drought-risk monitor across all 33 Telangana districts (2024–2025), combining normalised monsoon rainfall and dam storage into a single index mapped with GeoPandas, Plotly, and Streamlit.
- **[PulseScore](https://github.com/Charan1845/healthcare-analytics-dashboard)**: interactive Streamlit dashboard analysing hospital bed capacity, workforce distribution, and emergency readiness across India; built as the capstone for the Infosys Springboard Virtual Internship 6.0.

## Tech stack

- **Core:** Python, JavaScript, SQL, REST APIs, Git, GitHub Actions, pytest
- **AI, ML & data:** TensorFlow/Keras, OpenCV, Pandas, NumPy, GeoPandas, Plotly, MCP, Ollama
- **Backend & web:** Node.js, Express, Flask, Starlette, Streamlit, PostgreSQL, MySQL, SQLite
- **Also used:** Java, C, Render, Neon

Also: Infosys Springboard Virtual Internship 6.0 (applied software development, mentored by Mousami Shrivastava).
