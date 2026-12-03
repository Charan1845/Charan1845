<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Hi, I'm Charan. Python, data visualisation, interactive dashboards, AI/DL." />
</p>

<p align="center">
  I turn messy public data into tools people can make decisions with — dashboards, AI agents and MCP servers —<br>
  and I test where they break.
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=22&pause=1200&color=38BDAE&center=true&vCenter=true&width=620&lines=Building+data-driven+web+applications;Turning+messy+datasets+into+decisions;Building+MCP+servers+for+Alexa%2B;Solving+DSA+problems;Learning+system+design" alt="Typing SVG" />
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 👨‍💻 About Me

```yaml
Name:      Charan
Focus:     DSA, System Design
Building:  AI agents, MCP servers, computer vision, interactive dashboards
Learning:  DSA, System Design, backend development
Approach:  Fewer projects, finished properly
```

- 📊 I build **data-driven web applications** — mostly turning unstructured public datasets into interfaces people can explore and make decisions with.
- 🎙️ Latest work is **voice + MCP**: an Alexa+ add-on that guides families through engineering admissions using official cutoff data.
- 🗺️ I love **geospatial** work: a real 3D map of places to stay in Hyderabad, drought risk across Telangana, healthcare capacity across India.
- 🧠 Currently going deeper on **DSA** and **system design**.
- 🎯 Focused on shipping fewer, more complete projects rather than many partial ones.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 🚀 Featured Work

<sub>Each project opens to the problem it solves, how it was approached, and how it was checked.</sub>

<br>

### 🏙️ [House View](https://github.com/Charan1845/house-view) &nbsp;·&nbsp; <sub>1,005 places · 230 localities · real road commute times · 3D map</sub>

> *A real, interactive 3D map of flats, hostels and PGs across Hyderabad, with a "find my area" ranking for your office and budget*

`Python` · `Streamlit (Components v2)` · `deck.gl` · `MapLibre GL` · `OpenStreetMap / Overpass` · `OSRM` · `GitHub Actions`

<details>
<summary><b>How it works</b></summary>

<br>

- **Problem** — Moving to Hyderabad for work, people pick an area from word of mouth: rent, commute and nearby facilities live on different sites, and none of them shows the city as a whole.
- **Approach** — A data pipeline combines a public rent dataset, OpenStreetMap hostels, PGs and amenities (metro, hospitals, colleges, IT offices) and geocoding, keeps only places inside the Outer Ring Road, and scores each locality's liveability.
- **Experience** — The map *is* the interface: 3D buildings, rent shown as columns, a single editable sentence instead of a sidebar ("Show me 2BHK flats under 30k near my office"), callouts pinned to the map, and light and dark themes.
- **Find my area** — Ranks localities by 40% real drive time (OSRM), 25% availability, 20% affordability and 15% liveability, and explains each pick. Data refreshes weekly through GitHub Actions.

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### 🎓 [AdmitPath](https://github.com/Charan1845/admitpath) &nbsp;·&nbsp; <sub>33,560 official cutoffs · 15 MCP tools · 48 tests · ~10–40 ms per answer</sub>

> *An Alexa+ add-on that guides families through engineering admissions — built for the Amazon Developer Challenge*

`Python` · `MCP (spec 2025-11-25)` · `Starlette` · `SQLite` · `pdfplumber` · `JavaScript` · `pytest`

<details>
<summary><b>How it works</b></summary>

<br>

- **Problem** — After JEE, families face counselling: over a hundred JoSAA institutes, hundreds of branches, home-state quotas, category ranks, female-only seats, several rounds, and words like float and slide. Many Telangana colleges (CBIT, VNR, BVRIT) aren't in JoSAA at all and use a different exam. Most families decide from scattered tables and coaching-centre advice.
- **Approach** — Official data only: 33,560 JoSAA final-round opening and closing ranks for 2023–2025, downloaded by walking the JoSAA archive form, plus TG EAPCET 2025 last ranks for 165 Telangana colleges parsed from the government PDFs. For each program, it picks the seats the student is actually eligible for and compares their rank with a trend-adjusted expected cutoff, sorting options into Safe, Target and Reach — and every answer shows the numbers behind it.
- **Evaluation** — Tests for every rule that's easy to get wrong: home-state quota by class-12 state, Goa and J&K special quotas, category and female-only seats, Telangana categories, spoken names ("NITW", "triple IT Allahabad", two different BVRIT campuses). Testing caught real bugs, such as "ECE" first matching Electrical and Electronics.
- **Engineering** — A self-hosted MCP server with 15 typed tools over stateless Streamable HTTP, answering from local data in about 10–40 ms (Alexa+ expects under 500 ms). A simulated Alexa+ web page acts as a real MCP client with voice in and out, and shows every JSON-RPC request and response.

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### 🧾 [LEKHA](https://github.com/Charan1845/lekha) &nbsp;·&nbsp; <sub>93.1% match rate · 0 false positives · 127 tests</sub>

> *AI finance controller for multi-source settlement reconciliation — built for Razorpay merchants*

`Python` · `Llama 3.2 via Ollama` · `JavaScript` · `pytest`

<details>
<summary><b>How it works</b></summary>

<br>

- **Problem** — Razorpay settles orders in bundled lump sums days later, net of fees and GST. A merchant's bank statement shows one credit with no indication of which orders it covers — someone reconciles that by hand, daily.
- **Approach** — Tested the AI on the actual matching first: asking an LLM which orders summed to a bank line scored 0/9, even with retries. Deterministic Python scored 3/3, instantly. So code does every calculation; the LLM only writes the explanation for lines it can't resolve.
- **Evaluation** — A sealed answer key the agent is never allowed to open. 93.1% settlement match rate on held-out months, 0 false positives, every duplicate charge and stray credit caught. A 248-run sensitivity analysis over the assumed parameters gives the honest range: 76.3%–98.1%.
- **Engineering** — 127 tests, including one that runs identical inputs through both the Python and browser reconciliation engines and fails on any disagreement. Zero third-party Python dependencies. CI on GitHub Actions.

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### 🛒 [DevGear](https://github.com/Charan1845/ecommerce-website) &nbsp;·&nbsp; [**live demo**](https://devgear.onrender.com) &nbsp;·&nbsp; <sub>149 tests · deployed</sub>

> *An online shop where the last item in stock can only be sold once*

`Node.js` · `Express` · `PostgreSQL` · `JavaScript` · `REST`

<details>
<summary><b>How it works</b></summary>

<br>

- **Problem** — Most shopping-cart projects read the stock, check it is enough, then subtract it. Between the read and the write a second buyer does the same read: both see one left, both are told yes, and the shop sells an item it does not have. It only appears under load, which is why it usually ships.
- **Approach** — Checkout does the check and the subtraction in a single statement, so the database tests the condition at the moment it writes; zero rows changed is how the second buyer learns they lost. The whole checkout runs in one transaction, so an order that fails halfway puts back the stock it had already taken.
- **Evaluation** — A test fires two simultaneous checkouts at the same last item and asserts that exactly one succeeds, that stock lands on zero rather than minus one, and that one order exists. Against PostgreSQL those requests genuinely overlap rather than being serialised by the runtime. 149 tests in all, covering pricing rules, access control, login rate limiting and payment signature verification.
- **Engineering** — REST API behind a login, bcrypt hashing, JWT in an httpOnly cookie, role-separated owner dashboard, cart and order history. SQLite locally and PostgreSQL deployed, behind one interface, so a fresh clone runs with nothing installed. Deployed on Render with a Neon database; first boot creates and seeds its own schema.

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### 🔬 [Age & Gender Detection](https://github.com/Charan1845/Age-and-Gender-Recognition) &nbsp;·&nbsp; <sub>runs on CPU, in a browser</sub>

> *Estimates age and gender from a photo or a live camera capture*

`Python` · `Flask` · `OpenCV` · `TensorFlow` · `JavaScript`

<details>
<summary><b>How it works</b></summary>

<br>

- **Pipeline** — YuNet locates faces and returns five landmarks, each face is rotated onto a level eye axis, then a fine-tuned MobileNetV2 predicts age as a number and gender.
- **Detector choice** — YuNet over RetinaFace and MTCNN: within a few points on accuracy, roughly 100× faster on CPU, 340 KB, and no extra dependency. Accuracy that cannot run in real time is not accuracy you have.
- **Train/serve consistency** — the training set is re-cropped with the same detector the app uses at inference, so the model does not learn on one distribution and predict on another.
- **Full-stack** — Flask JSON API with a plain HTML/CSS/JS frontend; camera capture runs in the browser via `getUserMedia` so it still works when hosted.

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### 👥 [Crowdcast](https://github.com/Charan1845/crowdcast) &nbsp;·&nbsp; [**live demo**](https://crowdcast-charan.streamlit.app) &nbsp;·&nbsp; <sub>47% lower error on everyday group photos</sub>

> *Counts the people in any photo, from a small group to a packed crowd, and picks the right method by itself*

`Python` · `TensorFlow/Keras` · `VGG-16 transfer learning` · `EfficientDet` · `Streamlit`

<details>
<summary><b>How it works</b></summary>

<br>

- **Problem** — In a dense crowd, heads overlap so much that drawing a box around every person fails. But a crowd model trained on dense scenes overcounts an ordinary group photo: 8 people came out as 12–18.
- **Approach** — CSRNet density estimation (a VGG-16 front end pretrained on ImageNet plus dilated convolutions) predicts a density map whose sum is the count. A hybrid router sends small groups to an EfficientDet-Lite4 person detector with overlapping tiles, which boxes each person, and crowds to CSRNet.
- **Evaluation** — On held-out everyday photos of 1–13 people, the hybrid cut MAE from 6.52 to 3.43, and on 26 photos of 14–38 people, tiled detection cut it from 25.4 to 18.2. The trade-off is reported too: because it picks the crowd type itself, MAE moved from 13.4 to 16.3 on ShanghaiTech B and from 79.6 to 86.9 on dense Part A.
- **Engineering** — Trained on a laptop CPU, with overfitting controls (validation split, best-epoch checkpoint, early stopping, augmentation, staged fine-tuning). Switching off TensorFlow's oneDNN cut inference from ~60 s to ~1 s, and a lighter detector plus compiled graphs cut peak memory from 3.5 GB to 1.24 GB so it runs on free hosting. Deployed on Streamlit, with the weights served from a GitHub Release.

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### 🌊 [Hydro Vision](https://github.com/Charan1845/hydro-vision) &nbsp;·&nbsp; <sub>33 districts · 2024–2025</sub>

> *Geospatial water resource monitoring for Telangana*

`Python` · `Streamlit` · `GeoPandas` · `Plotly`

<details>
<summary><b>How it works</b></summary>

<br>

- **Problem** — Rainfall alone is a misleading drought signal. A district with poor rainfall but large reservoirs may be secure, while one with good rainfall and no storage stays vulnerable.
- **Approach** — Normalised monsoon rainfall and dam storage capacity to a 0–100 scale and combined them into a single drought index, so districts can be ranked against each other.
- **Features** — Interactive Plotly choropleth over district boundaries, click-through drill-down per district, covering all 33 Telangana districts across 2024–2025.
- **Finding** — Districts around Hyderabad with negligible reservoir storage score worst consistently, leaving them wholly dependent on same-year rainfall.

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### 🏥 [PulseScore](https://github.com/Charan1845/healthcare-analytics-dashboard) &nbsp;·&nbsp; <sub>Infosys Springboard capstone</sub>

> *Interactive analytics platform for healthcare infrastructure planning across India*

`Python` · `Streamlit` · `Pandas` · `Plotly`

<details>
<summary><b>How it works</b></summary>

<br>

- **Problem** — Healthcare planning data arrives unstructured and fragmented, making it hard to assess hospital capacity, workforce availability and emergency preparedness.
- **Approach** — Consolidated infrastructure metrics, workforce indicators and readiness assessments into a single interactive Streamlit application.
- **Features** — Bed capacity and hospital-type analysis, emergency readiness scoring, region-level geographic coverage comparison, interactive filtering, dataset export.
- **Context** — Capstone project for the Infosys Springboard Virtual Internship 6.0, mentored by Mousami Shrivastava.

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 🛠️ Tech Stack

<p align="center"><img src="assets/tech-icons.svg" width="70%" alt="Python, Java, JavaScript, C, HTML, CSS, TensorFlow, OpenCV, Flask, Node.js, Express, PostgreSQL, SQLite, Git, GitHub, VS Code" /></p>

<details>
<summary><b>Full list: languages, data, web, backend and tooling</b> — click to expand</summary>

<br>

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge) ![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)

**Data & Visualisation**  
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge) ![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=for-the-badge&logo=geopandas&logoColor=white)

**Web, AI & Machine Learning**  
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white) ![Alexa+](https://img.shields.io/badge/Alexa%2B-00CAFF?style=for-the-badge&logo=amazonalexa&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Backend & Databases**  
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST_APIs-85EA2D?style=for-the-badge&logo=swagger&logoColor=black) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

**Tools & Hosting**  
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) ![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white) ![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 🎓 Experience

**Infosys Springboard — Virtual Internship 6.0**  
<sub>Applied software development · Mentor: Mousami Shrivastava</sub>

Built the Healthcare Operations Analytics Dashboard as the capstone deliverable, covering data cleaning, metric design and interactive visualisation.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 📈 Where this is going

<sub>Fewer projects, finished properly — so every line here is something that exists, not something I read about.</sub>

| | Stage | What it actually produced |
|:--:|:---|:---|
| ✅ | Python, data analysis, visualisation | Two interactive dashboards, and a drought index mapped across Telangana |
| ✅ | A professional internship | Infosys Springboard 6.0 — healthcare analytics capstone delivered |
| ✅ | Machine learning, actually served | Age & Gender — detector chosen on latency, not only accuracy, and it runs in a browser |
| ✅ | Full stack, deployed | [DevGear](https://devgear.onrender.com) — REST API, PostgreSQL, payments, 149 tests, live |
| ✅ | Voice assistants and MCP | [AdmitPath](https://github.com/Charan1845/admitpath) — an Alexa+ MCP server on 33,560 official cutoffs, 48 tests |
| ✅ | Computer vision, deployed | [Crowdcast](https://crowdcast-charan.streamlit.app) — hybrid people counting with a detector and CSRNet, live |
| 🚧 | DSA and system design | The gap between *it works* and *it holds up under load* |
| ⏳ | Production habits | CI, observability, load testing — applied to the projects that already exist rather than to new ones |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## 🔥 Streak Stats

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Charan1845&theme=dark&hide_border=true&background=00000000&ring=38BDAE&fire=38BDAE&currStreakLabel=38BDAE&sideLabels=FFFFFF&dates=8B949E" alt="GitHub streak stats" />
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

<img src="assets/footer.svg" width="100%" alt="" />

<p align="center">
  <sub>
    <a href="https://github.com/Charan1845?tab=repositories">Repositories</a> &nbsp;·&nbsp;
    <a href="https://devgear.onrender.com">DevGear, live</a> &nbsp;·&nbsp;
    <a href="https://crowdcast-charan.streamlit.app">Crowdcast, live</a> &nbsp;·&nbsp;
    <a href="https://github.com/Charan1845/admitpath">AdmitPath</a>
  </sub>
</p>
