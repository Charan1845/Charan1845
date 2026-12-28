# Hi, I'm Charan

I'm a developer based in Hyderabad. I build tools around messy real-world data — backend APIs, AI/MCP servers, computer vision apps, and analytics dashboards — and I like testing where they actually break.

Currently focusing on **DSA**, **system design**, and shipping fewer projects finished properly.

---

### Selected Projects

**[AdmitPath](https://github.com/Charan1845/admitpath)** · `Python` · `MCP` · `Starlette` · `SQLite` · `pytest`  
An Alexa+ MCP server that helps families navigate engineering admissions using 33,560 official JoSAA cutoffs (2023–2025) and TG EAPCET 2025 ranks across 165 Telangana colleges. Runs 15 typed tools over Streamable HTTP in ~10–40 ms per query, with 48 tests covering quotas, categories, and spoken college aliases.

**[LEKHA](https://github.com/Charan1845/lekha)** · `Python` · `Ollama (Llama 3.2)` · `JavaScript` · `pytest`  
Settlement reconciliation engine for Razorpay merchants. After testing an LLM on order-to-bank matching (0/9) vs. deterministic Python (3/3), I kept all math in zero-dependency code and used the LLM only to explain unresolved lines. Graded against a sealed answer key: 93.1% match rate, 0 false positives, 127 tests with Python/JS parity checks.

**[DevGear](https://github.com/Charan1845/ecommerce-website)** ([live demo](https://devgear.onrender.com)) · `Node.js` · `Express` · `PostgreSQL` · `REST`  
Full-stack demo store built around stock-safe checkout: inventory checks and decrements happen atomically in a single SQL statement inside a transaction so two concurrent buyers racing for the last item can't oversell. 149 tests covering concurrency, auth, rate limiting, and payment verification; deployed on Render + Neon.

**[Crowdcast](https://github.com/Charan1845/crowdcast)** ([live demo](https://crowdcast-charan.streamlit.app)) · `Python` · `TensorFlow` · `EfficientDet` · `Streamlit`  
People-counting app that automatically routes small groups to tiled EfficientDet-Lite4 and dense crowds to CSRNet (VGG-16 transfer learning). Cut MAE on everyday group photos from 6.52 to 3.43, and reduced peak memory from 3.5 GB to 1.24 GB (~1 s inference on CPU) so it runs on free hosting.

**[Zippto Night Owl](https://github.com/Charan1845/zippto-night-owl)** · `Python` · `MySQL` · `Streamlit`  
Unit economics and randomised free-delivery experiment analysis for midnight deliveries across 4 Indian cities (16 weeks, 340k+ order rows), packaged with a CFO memo, executive report, and interactive BI dashboard.

---

### Earlier Work

- **[Age & Gender Recognition](https://github.com/Charan1845/Age-and-Gender-Recognition)** — YuNet face detection (chosen for CPU latency) + fine-tuned MobileNetV2, served via Flask with browser camera capture (`getUserMedia`).
- **[Hydro Vision](https://github.com/Charan1845/hydro-vision)** — Drought index combining monsoon rainfall and reservoir storage across all 33 Telangana districts (`GeoPandas`, `Plotly`, `Streamlit`).
- **[PulseScore](https://github.com/Charan1845/healthcare-analytics-dashboard)** — Healthcare infrastructure and emergency readiness dashboard across India; built as my Infosys Springboard capstone.

---

### Experience

**Infosys Springboard — Virtual Internship 6.0**  
Applied software development intern (mentored by Mousami Shrivastava). Built the PulseScore healthcare operations analytics dashboard covering data cleaning, metric design, and interactive visualisation.

---

### Tools I Work With

- **Languages:** Python, JavaScript, SQL, Java, C
- **Backend & Data:** Node.js, Express, Flask, Starlette, PostgreSQL, MySQL, SQLite, Pandas, GeoPandas
- **ML & AI:** TensorFlow/Keras, OpenCV, MCP, Ollama
- **Testing & Deployment:** pytest, GitHub Actions, Streamlit, Render, Neon

---

[All repositories](https://github.com/Charan1845?tab=repositories) · [DevGear live](https://devgear.onrender.com) · [Crowdcast live](https://crowdcast-charan.streamlit.app)
