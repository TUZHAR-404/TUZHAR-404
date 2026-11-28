<!-- Save this as README.md in a PUBLIC repo named exactly: TUZHAR-404/TUZHAR-404 -->

<img src="https://raw.githubusercontent.com/TUZHAR-404/TUZHAR-404/main/assets/header.svg" width="100%" alt="Tushar Baghel, AI/ML Engineer" />

<div align="center">

<a href="https://github.com/TUZHAR-404">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=00F5D4&center=true&vCenter=true&width=700&lines=Final-year+B.Tech+%7C+CSE+(AI+%26+ML);Turning+ML+models+into+working+applications;ResNet-50+%2B+ViT-B%2F16+%2B+Explainable+AI;Docker+%2B+AWS+EC2+deployments;Open+to+ML+Engineer+%2F+SDE-1+roles" alt="Typing SVG" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=TUZHAR-404&label=Profile+views&color=00f5d4&style=flat-square" alt="views" />
<img src="https://img.shields.io/badge/Graduating-2027-00f5d4?style=flat-square" alt="grad" />
<img src="https://img.shields.io/badge/Location-Agra%2C%20UP%2C%20India-203a43?style=flat-square" alt="location" />

<br/><br/>

<a href="https://linkedin.com/in/tushar-baghel05"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:tusharbaghel05@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>
<a href="https://leetcode.com/u/Tuzhar/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>

</div>

---

## 👨‍💻 About me

```python
class Tushar:
    role      = "Final-year B.Tech (CSE-AIML), Anand Engineering College, Mathura"
    focus     = ["Machine Learning", "Deep Learning", "Explainable AI", "ML Deployment"]
    currently = "Building Garud AI, a local LLM copilot with RAG + tool use"
    experience = "AI Intern @ IBM PBEL (Jul-Sep 2026)"
    community = "Technical Executive @ GDG Agra"
    target    = "ML Engineer / SDE-1"

    def philosophy(self):
        return "Write clean, production-style Python. Ship the model, not just the notebook."
```

---

## 🛠️ Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,flask,fastapi,postgres,docker,aws,git,pandas,numpy,opencv&perline=12" alt="skills" />

<br/><br/>

<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/XGBoost-017CEE?style=flat-square" />
<img src="https://img.shields.io/badge/SHAP-6C3FC5?style=flat-square" />
<img src="https://img.shields.io/badge/Grad--CAM-F37626?style=flat-square" />
<img src="https://img.shields.io/badge/YOLOv5-00FFFF?style=flat-square&logoColor=black" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square" />
<img src="https://img.shields.io/badge/Folium-77B829?style=flat-square" />
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" />

</div>

---

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🩻 [NEXT-GEN](https://github.com/TUZHAR-404/NEXT-GEN)
**Transformer-based explainable AI for chest X-rays**

3-class classification (COVID-19 / Viral Pneumonia / Normal) with **ResNet-50** vs **ViT-B/16**, interpreted with **Grad-CAM + SHAP**. Introduced **RA-AOPC**, a metric to quantify explanation faithfulness.

`PyTorch` `Flask` `ViT-B/16` `ResNet-50` `SHAP`

🔗 [Live demo](https://next-gen-qz5a.onrender.com/)

</td>
<td width="50%" valign="top">

### 🌊 [FloodSafe](https://github.com/TUZHAR-404/Disaster-Alert-System)
**Real-time flood monitoring and evacuation platform**

Live rainfall risk levels, shelter search with evacuation routing on interactive maps, one-tap SOS with GPS, 4-language UI. **🥉 3rd place, HackWithUttarPradesh.**

`Streamlit` `Folium` `Plotly` `REST APIs`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🦅 [Garud AI-1.0](https://github.com/TUZHAR-404/Garud-AI-1.0)
**Local, offline LLM copilot (final-year project)**

Qwen2.5 via Transformers with chat, tool use, structured JSON output and **RAG with citations**, plus QLoRA fine-tuning and evaluation scripts. No API key needed.

`Qwen2.5` `RAG` `FAISS` `Streamlit` `QLoRA`

</td>
<td width="50%" valign="top">

### 🏥 IBM PBEL: Chest X-ray Classifier
**Containerised inference on AWS**

Built from scratch ML algorithms into PyTorch networks, then packaged the inference pipeline with **Docker** and deployed on **AWS EC2**.

`Docker` `AWS EC2` `PyTorch` `Scikit-learn`

</td>
</tr>
</table>

---

## 📊 Results at a glance

<div align="center">

| Metric | Result |
|:--|:--:|
| Chest X-ray test accuracy | **91%** |
| Recall on COVID class | **93%** |
| Validation accuracy after tuning | **82% → 91%** |
| Hackathon placement | **🥉 3rd, HackWithUttarPradesh** |
| Smart India Hackathon | **Round 1 cleared, 2 editions** |
| GDG Agra community reached | **200+ members** |

</div>

---

## 🧠 How NEXT-GEN works

```mermaid
flowchart LR
    A[Chest X-ray] --> B[Preprocessing]
    B --> C[ResNet-50 baseline]
    B --> D[ViT-B/16 fine-tuned]
    C --> E{Prediction}
    D --> E
    E --> F[Grad-CAM]
    E --> G[SHAP]
    F --> H[RA-AOPC faithfulness score]
    G --> H
    H --> I[Explained diagnosis in Flask app]
```

---

## 🏆 Journey

```mermaid
timeline
    title Builds, hackathons and community
    2023 : Started B.Tech CSE (AI and ML)
    2024-25 : Smart India Hackathon, disaster alert system
            : Smart India Hackathon, face recognition system
            : Team Lead, NASA Space Apps (asteroid simulation)
    2025 : HackWithUttarPradesh, 3rd place with FloodSafe
         : Technical Executive, GDG Agra
    2026 : AI Intern, IBM PBEL
         : NEXT-GEN, explainable medical imaging
         : Garud AI-1.0, local LLM copilot
    2027 : Graduating, targeting ML Engineer and SDE-1
```

---

## 📈 GitHub stats

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=TUZHAR-404&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="stats" />
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=TUZHAR-404&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" alt="languages" />

<br/>

<img src="https://streak-stats.demolab.com?user=TUZHAR-404&theme=tokyonight&hide_border=true" alt="streak" />

<br/>

<img src="https://img.shields.io/badge/🥉_HackWithUP-3rd_Place-CD7F32?style=for-the-badge" alt="HackWithUP" />
<img src="https://img.shields.io/badge/SIH-2×_Round_1_Cleared-00f5d4?style=for-the-badge&labelColor=0a1626" alt="SIH" />
<img src="https://img.shields.io/badge/NASA_Space_Apps-Team_Lead-0B3D91?style=for-the-badge" alt="NASA Space Apps" />
<img src="https://img.shields.io/badge/GDG_Agra-Technical_Executive-4285F4?style=for-the-badge&logo=googledevelopers&logoColor=white" alt="GDG Agra" />
<img src="https://img.shields.io/badge/IBM_PBEL-AI_Intern-052FAD?style=for-the-badge" alt="IBM PBEL" />

</div>

### 🔥 Contribution graph

<img src="https://ghchart.rshah.org/00f5d4/TUZHAR-404" width="100%" alt="contribution chart" />

### 🧩 LeetCode

<div align="center">
  <img src="https://leetcard.jacoblin.cool/Tuzhar?theme=dark&font=Fira%20Code&ext=heatmap" alt="leetcode" />
</div>

---

## 🐍 Contribution snake

<div align="center">
  <img src="https://raw.githubusercontent.com/TUZHAR-404/TUZHAR-404/output/github-snake-dark.svg" alt="snake" />
</div>

---

## 🤝 Let's connect

I'm actively looking for **ML Engineer** and **SDE-1** roles. If you're building something with ML, or want to collaborate on a project, reach out.

<div align="center">

📧 **tusharbaghel05@gmail.com** &nbsp;|&nbsp; 💼 [LinkedIn](https://linkedin.com/in/tushar-baghel05)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt="footer" />

</div>
