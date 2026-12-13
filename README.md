<img src="./banner.svg" alt="Satyam Kumar — AI & Data Science Undergraduate | ML Engineer | Full Stack | DSA" width="100%">

<br>

## 🎯 About Me

<table>
<tr>
<td width="55%" valign="top">

```js
const satyam = {
  role: "AI & Data Science Undergraduate",
  university: "Graphic Era University, Dehradun",
  location: "India 🇮🇳",

  building: [
    "PhishGuardIN — AI scam detection bot",
    "ML Systems, notebook → production",
    "Simulations in C++"
  ],

  learning: [
    "Machine Learning",
    "DSA",
    "System Design"
  ],

  tech: {
    languages: ["Python", "C", "C++", "JavaScript"],
    ml: ["scikit-learn", "Transformers", "Pandas"],
    backend: ["FastAPI", "PostgreSQL", "Docker"],
    frontend: ["React", "Tailwind"]
  }
};
```

> *"Talk is cheap. Show me the code."*
> <br>— Linus Torvalds

</td>
<td width="45%" valign="middle" align="center">
  <img src="./about.svg" alt="Terminal showing a model training run" width="100%">
</td>
</tr>
</table>

<br>

## 📬 Connect With Me

<p align="center">
  <a href="https://www.linkedin.com/in/satyamkumar-ds"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:YOUR_EMAIL_HERE"><img alt="Gmail" src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://github.com/kr-Satyam09"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

<br>

## 🛠️ Tech Stack

<p align="center">
  <img alt="Tech stack icons" src="https://skillicons.dev/icons?i=py,c,cpp,js,html,css,react,tailwind,vite,fastapi,postgres,sqlite,docker,git,github,vscode,linux,sklearn&perline=9&theme=dark">
</p>

<p align="center">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge">
  <img alt="Seaborn" src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img alt="Google Colab" src="https://img.shields.io/badge/Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black">
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white">
  <img alt="Google Gemini" src="https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white">
  <img alt="Telegram Bot API" src="https://img.shields.io/badge/Telegram_Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white">
  <img alt="Pytest" src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white">
  <img alt="Render" src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black">
</p>

<br>

## 🚀 Featured Projects

<table>
<tr>
<td colspan="2" valign="top">

### 🛡️ [PhishGuardIN](https://github.com/kr-Satyam09/PhishGuardIN) — AI Scam Detection Bot for India
A Telegram bot that checks suspicious **texts, screenshots, QR codes and call recordings** for scams. It explains *why* a message is risky and what to do next, and can reply as a voice note in Hindi. Messages are never stored (zero retention), and Indian personal data like phone and account numbers is redacted before analysis.

- **Hybrid detection:** a rule engine plus a character-level TF-IDF + Logistic Regression classifier, compared against fine-tuned **MuRIL** (a multilingual BERT model for Indian languages)
- **On 862 test messages:** 94.8% scam recall with a 2.4% false-positive rate
- **Pipeline:** OCR, QR decoding, speech-to-text, domain-age and phone-number checks (`/checknumber` with community reports), and Gemini-written explanations with fallback models
- **Production:** Dockerised for a 512 MB cloud container, Neon PostgreSQL analytics, 39 pytest tests

`Python` `scikit-learn` `Transformers` `OpenCV` `Gemini API` `Telegram Bot` `PostgreSQL` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚡ [Campus Load](https://github.com/kr-Satyam09/Python_PBL) — Energy Prediction
Predicts campus energy use (kWh) from occupancy, weather, CO₂ and HVAC data. Fixing the data pipeline raised R² from **0.37 → 0.81** (tuned Gradient Boosting, RMSE 30.46 kWh). Deployed as a FastAPI + React web app with login and an admin dashboard.

`Python` `scikit-learn` `FastAPI` `React` `Docker`

<sub>Team of 3 · PBL PCS253</sub>

</td>
<td width="50%" valign="top">

### 🛰️ [Orbital](https://github.com/kr-Satyam09/SHMCA) — Satellite Collision Avoidance
A C++ simulation in which satellites track their own health and dodge debris on their own. Space is split into sectors stored in an **AVL tree**, a **min-heap** puts the closest threat first, and a JS frontend replays the run in 3D.

**My part:** the AVL-tree spatial grid (insertion, rotations, sector keys), red-zone and collision threat handling, evasive burns, vector maths, and the frontend's 3D projection, orbits and camera views.

`C++` `OOP` `AVL Tree` `Min-Heap` `JavaScript`

<sub>Team of 4 · DSA + OOP PBL</sub>

</td>
</tr>
</table>

<details>
<summary><b>📂 Coursework & lab archive</b></summary>
<br>

| Repo | What's inside |
|:--|:--|
| [PythonLab_Work](https://github.com/kr-Satyam09/PythonLab_Work) | AI/ML lab: EDA, K-Means, Decision Trees, Logistic Regression, SVM, BFS/DFS/A* |
| [Python_Termwork](https://github.com/kr-Satyam09/Python_Termwork) | AI/ML lab termwork (PCS253) |
| [DSA_LabWork](https://github.com/kr-Satyam09/DSA_LabWork) | Data structures lab in C |
| [OOPs_codes](https://github.com/kr-Satyam09/OOPs_codes) | OOP concepts in C++ |
| [C_Termwork](https://github.com/kr-Satyam09/C_Termwork) | Programming in C termwork (PCS252) |

</details>

<br>

## 📊 GitHub Analytics

<p align="center">
  <img alt="Profile details" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=kr-Satyam09&theme=tokyonight" width="100%">
</p>

<p align="center">
  <img alt="Top languages by repo" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=kr-Satyam09&theme=tokyonight" width="49%">
  <img alt="Commits by hour" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=kr-Satyam09&theme=tokyonight&utcOffset=5.5" width="49%">
</p>

<p align="center">
  <img alt="GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=kr-Satyam09&theme=tokyonight" width="49%">
  <img alt="Top languages by commit" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=kr-Satyam09&theme=tokyonight" width="49%">
</p>

<p align="center">
  <img alt="GitHub streak" src="https://streak-stats.demolab.com?user=kr-Satyam09&theme=tokyonight&hide_border=true">
</p>

<br>

## 🏆 GitHub Trophies

<p align="center">
  <img alt="GitHub trophies" src="https://github-profile-trophy.vercel.app/?username=kr-Satyam09&theme=tokyonight&no-frame=true&no-bg=true&margin-w=6&row=2&column=4">
</p>
