# Charan

**Python developer · data, AI agents and MCP servers** — Hyderabad, India

I turn messy public data into tools people can make decisions with, and I test where they break.
Recent work: MCP servers for voice assistants, LLM agents checked against SQL, and production-style web apps with real test suites.

[![Repositories](https://img.shields.io/badge/Repositories-181717?style=flat-square&logo=github)](https://github.com/Charan1845?tab=repositories)
[![DevGear live](https://img.shields.io/badge/DevGear-live-2ea44f?style=flat-square)](https://devgear.onrender.com)
[![Crowdcast live](https://img.shields.io/badge/Crowdcast-live-2ea44f?style=flat-square)](https://crowdcast-charan.streamlit.app)

---

## Selected work

| Project | What it does | Proof | Stack |
|:--|:--|:--|:--|
| **[AdmitPath](https://github.com/Charan1845/admitpath)** | Alexa+ add-on (MCP server) that guides families through engineering admissions with official JoSAA and TG EAPCET cutoffs | 33,560 official cutoffs · 15 MCP tools · 48 tests · 10–40 ms answers | Python, MCP (2025-11-25), Starlette, SQLite |
| **[LEKHA](https://github.com/Charan1845/lekha)** | AI finance controller that reconciles Razorpay settlements against bank statements | 93.1% match rate · 0 false positives · 127 tests | Python, Llama 3.2 (Ollama), JavaScript |
| **[DevGear](https://github.com/Charan1845/ecommerce-website)** · [live](https://devgear.onrender.com) | Full-stack store where checkout is race-safe: two buyers, last item, exactly one wins | 149 tests · deployed | Node.js, Express, PostgreSQL |
| **[Crowdcast](https://github.com/Charan1845/crowdcast)** · [live](https://crowdcast-charan.streamlit.app) | Counts people in any photo; routes small groups to a detector, dense crowds to CSRNet | 47% lower error on everyday photos | TensorFlow, EfficientDet, Streamlit |
| **[Age & Gender](https://github.com/Charan1845/Age-and-Gender-Recognition)** | Age and gender from a photo or live camera, running on CPU in the browser | YuNet chosen for ~100× faster CPU inference | Flask, OpenCV, TensorFlow |
| **[Hydro Vision](https://github.com/Charan1845/hydro-vision)** | Drought index for Telangana combining rainfall and dam storage, mapped by district | 33 districts · 2024–2025 | GeoPandas, Plotly, Streamlit |
| **[PulseScore](https://github.com/Charan1845/healthcare-analytics-dashboard)** | Healthcare infrastructure and emergency-readiness analytics across India | Infosys Springboard capstone | Streamlit, Pandas, Plotly |
| **[Food Classifier](https://github.com/Charan1845/vgg16-food-classifier)** | VGG16 transfer learning on a 17-class Food-101 subset, with a live Streamlit app | Fine-tuned, deployed app | TensorFlow, Streamlit |

<details>
<summary><b>How I build</b></summary>

- **Evidence first.** Every project ships with a measurable claim and the tests or held-out data behind it.
- **Right tool for each step.** In LEKHA an LLM matched 0/9 settlements and plain Python matched 3/3, so code does the maths and the model explains.
- **Correct under load.** DevGear's checkout is a single conditional write, proven by a concurrent-checkout test against PostgreSQL.

</details>

---

## Focus areas

- **MCP & agents** — typed tool servers over Streamable HTTP, voice clients, LLM agents grounded in SQL
- **Data & geospatial** — cleaning public datasets, indices and choropleths, interactive Streamlit apps
- **Computer vision** — detection, density estimation, transfer learning, CPU-friendly inference
- **Backend** — REST APIs, auth (bcrypt, JWT), PostgreSQL, CI on GitHub Actions

Currently: **DSA and system design**, plus CI, observability and load testing on the projects above.

## Tech

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Experience

**Infosys Springboard — Virtual Internship 6.0** · Applied software development  
Built a healthcare operations analytics dashboard as the capstone: data cleaning, metric design and interactive visualisation.

---

<sub>Fewer projects, finished properly.</sub>
