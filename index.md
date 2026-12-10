
---
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500&family=Space+Grotesk:wght@400;500;600;700&display=swap');

:root {
  --ink: #263957;
  --muted: #74829d;
  --blue: #609ce8;
  --purple: #9986e9;
  --border: #e7ecf8;
  --surface: rgba(255,255,255,.82);
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', sans-serif !important;
  color: var(--ink) !important;
  line-height: 1.8;
  background:
    radial-gradient(ellipse at 5% 5%, #dceeff, transparent 35%),
    radial-gradient(ellipse at 95% 20%, #eee7ff, transparent 35%),
    radial-gradient(ellipse at 50% 90%, #e5f4ff, transparent 40%),
    #f8faff !important;
}

/* Transparent theme containers */
main, .wrapper, .container, .page-content,
.main-content, .markdown-body {
  background: transparent !important;
}

/* Typography */
h1, h2, h3, h4 {
  font-family: 'Space Grotesk', sans-serif !important;
  color: #354e78 !important;
  letter-spacing: -1px;
}

h1 {
  font-size: clamp(2.2rem, 5vw, 3.8rem) !important;
  line-height: 1.2 !important;
}

h2 {
  font-size: 1.7rem !important;
  margin-top: 65px !important;
  padding-bottom: 13px;
  border-bottom: 1px solid var(--border);
}

h3 {
  font-size: 1.25rem !important;
  color: #526f9f !important;
}

p, li {
  color: var(--muted);
}

strong {
  color: #354e78;
}

/* Hero */
.hero {
  position: relative;
  overflow: hidden;
  text-align: center;
  padding: 65px 25px 55px;
  margin: 20px 0 45px;
  border: 1px solid rgba(255,255,255,.9);
  border-radius: 28px;
  background:
    radial-gradient(circle at 10% 10%, #e1f1ff, transparent 45%),
    radial-gradient(circle at 90% 90%, #eee6ff, transparent 45%),
    rgba(255,255,255,.75);
  box-shadow: 0 15px 45px rgba(106,135,190,.10);
}

.hero-label {
  display: inline-block;
  padding: 7px 17px;
  border-radius: 30px;
  background: #edf3ff;
  color: #6285c0;
  font: 500 11px 'JetBrains Mono', monospace;
  letter-spacing: 1.5px;
}

.hero h1 {
  margin: 24px 0 10px;
  color: #344d78 !important;
}

.hero-subtitle {
  color: #7d75bb;
  font-weight: 700;
  letter-spacing: 2px;
  font-size: 13px;
}

.hero-description {
  max-width: 600px;
  margin: 20px auto;
  font-size: 15px;
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 23px;
  margin: 8px 5px;
  border-radius: 30px;
  color: white !important;
  background: linear-gradient(110deg, #619fe9, #9885e8);
  box-shadow: 0 7px 20px rgba(105,135,210,.2);
  font-weight: 700;
  font-size: 13px;
  text-decoration: none !important;
  transition: all .25s ease;
}

.btn:hover {
  color: white !important;
  transform: translateY(-4px);
  box-shadow: 0 12px 26px rgba(105,135,210,.3);
}

.btn-outline {
  color: #6588c5 !important;
  background: white;
  border: 1px solid #dce6f8;
  box-shadow: 0 5px 16px rgba(100,130,190,.07);
}

.btn-outline:hover {
  color: #826fca !important;
  background: #f5f4ff;
}

/* Section labels */
.section-label {
  color: #9383d9;
  font: 500 11px 'JetBrains Mono', monospace;
  letter-spacing: 2px;
}

/* Glass cards */
.card {
  background: var(--surface);
  border: 1px solid rgba(255,255,255,.95);
  border-radius: 21px;
  padding: 26px;
  margin: 20px 0;
  box-shadow: 0 9px 30px rgba(100,126,180,.09);
  transition: transform .3s ease, box-shadow .3s ease;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(100,126,180,.15);
}

.card p {
  font-size: 14px;
}

.card h3 {
  margin-top: 8px !important;
}

/* Project cards */
.project-number {
  color: #9b8be0;
  font: 500 11px 'JetBrains Mono', monospace;
  letter-spacing: 1.5px;
}

.project-icon {
  font-size: 27px;
}

.project-title {
  margin: 8px 0;
  font-size: 21px;
}

.project-description {
  font-size: 14px;
}

/* Technology tags */
.tag {
  display: inline-block;
  padding: 5px 11px;
  margin: 4px 3px 4px 0;
  border-radius: 8px;
  background: #edf3ff;
  border: 1px solid #e0eafb;
  color: #6480b0;
  font: 11px 'JetBrains Mono', monospace;
}

/* Skill cards */
.skill-card {
  background: rgba(255,255,255,.8);
  border: 1px solid var(--border);
  border-radius: 17px;
  padding: 20px;
  margin: 12px 0;
}

.skill-card h3 {
  margin-top: 0 !important;
  font-size: 16px !important;
}

/* Certification */
.certificate {
  background: linear-gradient(120deg, #f0f5ff, #f5f0ff);
  border: 1px solid #e3e7fa;
  border-radius: 20px;
  padding: 28px;
  margin: 20px 0;
}

/* Highlight */
.highlight {
  color: #6589ca;
  font-weight: 700;
}

/* Quotes */
blockquote {
  background: rgba(255,255,255,.75);
  border-left: 4px solid #9a8be3;
  border-radius: 0 14px 14px 0;
  padding: 14px 22px;
}

/* Links */
a {
  transition: all .2s ease;
}

/* Technology code */
code {
  font-family: 'JetBrains Mono', monospace !important;
  color: #5c78ac !important;
  background: #edf3ff !important;
  border: 1px solid #e0eafb;
  border-radius: 7px;
  padding: 4px 8px;
}

/* Footer */
.footer {
  text-align: center;
  padding: 35px 15px;
  border-radius: 22px;
  background: linear-gradient(120deg, #e8f3ff, #f0ebff);
  margin-top: 45px;
}

/* Dividers */
hr {
  border: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, #bdcbed, #c8b9ef, transparent);
  margin: 40px 0;
}

/* Lists */
li {
  margin-bottom: 7px;
}

/* Responsive */
@media(max-width: 600px) {
  .hero {
    padding: 45px 17px;
  }

  .card {
    padding: 19px;
  }

  h2 {
    font-size: 1.4rem !important;
    margin-top: 45px !important;
  }

  .btn {
    padding: 11px 17px;
    font-size: 12px;
  }
}
</style>

<div class="hero">

  <span class="hero-label">✦ WELCOME TO MY DIGITAL UNIVERSE ✦</span>

  <h1>Venkata Prasanna</h1>

  <div class="hero-subtitle">
    AI / ML ENGINEER IN THE MAKING
  </div>

  <p class="hero-description">
    Curiosity is my algorithm. Imagination is my interface.
    <br>
    Exploring Artificial Intelligence, building intelligent applications,
    and turning curious ideas into working projects.
  </p>

  <a class="btn" href="#projects">Explore My Projects ↓</a>

  <a class="btn btn-outline" href="https://github.com/VenkataPrasanna25">
    GitHub Profile ↗
  </a>

  <a class="btn btn-outline" href="https://www.linkedin.com/in/venkata-prasanna-buddi-686743362">
    LinkedIn ↗
  </a>

  <p style="font-size:12px;letter-spacing:3px;color:#9b91cf;margin-top:28px;">
    ✧ LEARN · BUILD · EXPLORE · CREATE ✧
  </p>

</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:9BE7FF,50:75BFFF,100:C6B7FF&height=100&section=header" width="100%" alt="Celestial blue banner"/>
</div>

## ✧ 01 — ABOUT THE EXPLORER

<div class="card">

Hello! I'm **Prasanna**, an undergraduate student pursuing B.Tech in Artificial Intelligence and Machine Learning.

I enjoy exploring intelligent systems, experimenting with Generative AI, and developing practical applications through code.

My journey combines continuous learning, experimentation, and building things that make technology meaningful.

<blockquote>
  Learning today. Engineering tomorrow. Exploring beyond.
</blockquote>

</div>

## ✧ 02 — MY TECH CONSTELLATION

<div class="skill-card">

### 01. Languages & Programming

<span class="tag">Python</span>

</div>

<div class="skill-card">

### 02. AI & Intelligent Systems

<span class="tag">Machine Learning</span>
<span class="tag">Generative AI</span>
<span class="tag">Large Language Models</span>
<span class="tag">NLP</span>

</div>

<div class="skill-card">

### 03. Tools & Technologies

<span class="tag">Git</span>
<span class="tag">GitHub</span>
<span class="tag">Streamlit</span>
<span class="tag">OpenAI API</span>

</div>

---

<span class="section-label">✦ SELECTED WORKS · 04 PROJECTS</span>

## ✧ 03 — PROJECT GALAXY

A collection of experiments, ideas, and intelligent applications.

<a id="projects"></a>

<div class="card">

  <span class="project-number">PROJECT 01 · MACHINE LEARNING</span>

  <div class="project-icon">🪐</div>

  <h3 class="project-title">ExoFinder</h3>

  **AI-Powered Exoplanet Classification**

  An interactive application that uses a Random Forest classifier to analyze astronomical observations and identify potential exoplanet candidates and false positives.

  <p><strong>What it does</strong></p>

  - NASA Kepler dataset exploration
  - Data preprocessing and feature engineering
  - Random Forest classification
  - Prediction probabilities and model evaluation
  - Interactive Streamlit dashboard

  <p><strong>Technology stack</strong></p>

  <span class="tag">Python</span>
  <span class="tag">Pandas</span>
  <span class="tag">NumPy</span>
  <span class="tag">Scikit-learn</span>
  <span class="tag">Matplotlib</span>
  <span class="tag">Streamlit</span>
  <span class="tag">Joblib</span>

  <div style="background:#edf3ff;border-radius:12px;padding:13px;margin:18px 0;">
    <strong>Model accuracy</strong>
    <span style="color:#6288cb;font-size:23px;font-weight:800;">82.44%</span>
  </div>

  <a class="btn" href="https://github.com/VenkataPrasanna25/ExoFinder">
    Explore Repository ↗
  </a>

  <a class="btn btn-outline" href="https://exofinder-2jniy9tnujugcl3lbfhqlp.streamlit.app/">
    Launch Application ✦
  </a>

</div>

<div class="card">

  <span class="project-number">PROJECT 02 · GENERATIVE AI</span>

  <div class="project-icon">🤖</div>

  <h3 class="project-title">LLM-Based Document Classifier</h3>

  **Giving documents an intelligent way to organize themselves.**

  A Python application that uses a Large Language Model to analyze document content and predict suitable categories.

  <p><strong>Key features</strong></p>

  - LLM-powered document analysis
  - OpenAI API integration
  - Document classification workflow
  - Sample inputs and outputs

  <p><strong>Technology stack</strong></p>

  <span class="tag">Python</span>
  <span class="tag">LLMs</span>
  <span class="tag">OpenAI API</span>

  <a class="btn" href="https://github.com/VenkataPrasanna25/LLM-Based-Document-Classifier">
    Explore Repository ↗
  </a>

</div>

<div class="card">

  <span class="project-number">PROJECT 03 · NATURAL LANGUAGE PROCESSING</span>

  <div class="project-icon">💬</div>

  <h3 class="project-title">Sentiment Analysis using Python</h3>

  **Understanding the emotion behind words.**

  A Python-based NLP project that analyzes text and classifies sentiment into positive, negative, or neutral categories.

  <p><strong>Key features</strong></p>

  - Text sentiment classification
  - Natural Language Processing concepts
  - Python-based implementation

  <p><strong>Technology stack</strong></p>

  <span class="tag">Python</span>
  <span class="tag">NLP</span>
  <span class="tag">Sentiment Analysis</span>

  <a class="btn" href="https://github.com/VenkataPrasanna25/Sentiment-Analysis">
    Explore Repository ↗
  </a>

</div>

<div class="card">

  <span class="project-number">PROJECT 04 · AGRICULTURAL TECHNOLOGY</span>

  <div class="project-icon">🌱</div>

  <h3 class="project-title">Smart Farm Market</h3>

  **A Multilingual Agricultural Marketplace**

  A Python and Streamlit-based agricultural marketplace designed to make agricultural services and market information more accessible.

  <p><strong>Key features</strong></p>

  - Farmer Portal
  - Buyer Portal
  - Market Intelligence
  - Telugu language support
  - Multilingual interface for agricultural information

  <p><strong>Technology stack</strong></p>

  <span class="tag">Python</span>
  <span class="tag">Streamlit</span>
  <span class="tag">Pandas</span>
  <span class="tag">SQLite</span>

  <a class="btn" href="https://github.com/VenkataPrasanna25/Smart-Farm-Market">
    Explore Repository ↗
  </a>

</div>

---

<span class="section-label">✦ LEARNING · RECOGNITION</span>

## ✧ 04 — CERTIFICATIONS & ACHIEVEMENTS

<div class="certificate">

  <div class="project-icon">🏆</div>

  <h3>AgentVerse — AI Workshop</h3>

  **In association with AYUSYSTEMS**

  Event supported by KSR Data Vision.

  Participated in an AI-focused workshop involving the development of intelligent agents.

  **Projects developed:**

  - Document Classification Agent
  - Sentiment Analysis Agent

  <p><strong>Credential:</strong> Physical Certificate</p>

  <span class="tag">Artificial Intelligence</span>
  <span class="tag">AI Agents</span>
  <span class="tag">Document Classification</span>
  <span class="tag">Sentiment Analysis</span>

</div>

---

## ✧ 05 — ACADEMIC JOURNEY

<div class="card">

  <div class="project-icon">🎓</div>

  <h3>B.Tech — Artificial Intelligence and Machine Learning</h3>

  **Undergraduate Studies**

  Currently pursuing undergraduate studies in Artificial Intelligence and Machine Learning.

  Building foundations in:

  - Programming and problem solving
  - Machine Learning
  - Intelligent Systems
  - Natural Language Processing
  - Practical application development

</div>

---

## ✧ 06 — CURRENT MISSION

<div class="card">

  <p>✦ Strengthening Python and AI/ML fundamentals</p>

  <p>✦ Exploring Generative AI and LLM applications</p>

  <p>✦ Developing practical AI-powered applications</p>

  <p>✦ Improving software development and coding practices</p>

  <p>✦ Exploring research opportunities in AI/ML</p>

</div>

---

<span class="section-label">✦ LET'S CONNECT</span>

## ✧ 07 — FIND ME IN THE DIGITAL UNIVERSE

<div class="footer">

  <h2 style="border:0;margin-top:0!important;">Let's Connect ✦</h2>

  <p>
    Always learning, creating, and exploring new possibilities
    in the world of Artificial Intelligence.
  </p>

  <a class="btn" href="https://github.com/VenkataPrasanna25">
    GitHub ↗
  </a>

  <a class="btn btn-outline" href="https://www.linkedin.com/in/venkata-prasanna-buddi-686743362">
    LinkedIn ↗
  </a>

  <p style="margin-top:28px;font-size:13px;">
    Building one idea at a time, somewhere between code and curiosity.
  </p>

  <p style="color:#8e82c9;font-size:12px;letter-spacing:2px;">
    ✦ END OF TRANSMISSION · MORE TO EXPLORE ✦
  </p>

</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:C6B7FF,50:75BFFF,100:9BE7FF&height=110&section=footer" width="100%" alt="Celestial footer banner"/>
</div>
