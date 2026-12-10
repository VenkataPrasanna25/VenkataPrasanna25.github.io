
---
---

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=DM+Mono:wght@400;500&family=Playfair+Display:wght@500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');

:root {
  --navy: #233653;
  --blue: #648fc8;
  --lavender: #9183c7;
  --muted: #77849a;
  --paper: #fbfcff;
  --line: #e6eaf2;
  --serif: 'Playfair Display', Georgia, serif;
  --sans: 'DM Sans', sans-serif;
  --display: 'Space Grotesk', sans-serif;
  --mono: 'DM Mono', monospace;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: 35px;
}

body {
  font-family: var(--sans) !important;
  color: var(--navy) !important;
  background:
    radial-gradient(ellipse at 8% 5%, #eaf4ff 0%, transparent 30%),
    radial-gradient(ellipse at 95% 25%, #f0edff 0%, transparent 27%),
    #fbfcff !important;
  line-height: 1.8;
  font-size: 15px;
}

main, .wrapper, .container, .page-content,
.main-content, .markdown-body {
  background: transparent !important;
}

.markdown-body {
  max-width: 1080px !important;
  margin: auto !important;
  padding: 25px 35px 50px !important;
}

h1, h2, h3, h4 {
  font-family: var(--display) !important;
  color: var(--navy) !important;
  letter-spacing: -1px;
}

h1 {
  font-size: clamp(36px, 7vw, 76px) !important;
  line-height: 1.08 !important;
}

h2 {
  font-size: clamp(25px, 4vw, 35px) !important;
  margin-top: 75px !important;
  margin-bottom: 20px !important;
  padding-bottom: 15px;
  border-bottom: 1px solid var(--line);
}

h3 {
  font-size: 21px !important;
  line-height: 1.35;
}

p, li {
  color: var(--muted);
}

strong {
  color: var(--navy);
}

a {
  color: var(--blue) !important;
  text-decoration: none !important;
  transition: .25s ease;
}

a:hover {
  color: var(--lavender) !important;
}

img {
  max-width: 100%;
  height: auto;
}

/* NAVIGATION */

.site-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  padding: 13px 0 22px;
  border-bottom: 1px solid var(--line);
  margin-bottom: 50px;
}

.nav-brand {
  font-family: var(--display);
  font-weight: 700;
  font-size: 15px;
  letter-spacing: 1px;
  color: var(--navy);
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.nav-links a {
  color: var(--muted) !important;
  font-size: 12px;
  font-weight: 600;
}

.nav-links a:hover {
  color: var(--blue) !important;
}

/* HERO */

.hero {
  position: relative;
  min-height: 440px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 65px 55px;
  overflow: hidden;
  border-radius: 5px;
  background: linear-gradient(120deg, #edf5ff 0%, #f5f4ff 100%);
  border: 1px solid #e8edf8;
}

.hero::after {
  content: "✳";
  position: absolute;
  right: 7%;
  top: 13%;
  font-size: clamp(100px, 18vw, 205px);
  line-height: 1;
  color: rgba(137,155,210,.13);
  pointer-events: none;
}

.hero-kicker, .eyebrow {
  font-family: var(--mono);
  color: var(--blue);
  font-size: 11px;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.hero h1 {
  max-width: 750px;
  margin: 23px 0 12px;
  position: relative;
  z-index: 1;
}

.hero h1 span {
  font-family: var(--serif);
  font-weight: 500;
  font-style: italic;
  color: #8298c5;
}

.hero-role {
  font-family: var(--mono);
  font-size: 12px;
  letter-spacing: 2px;
  color: #7f76b7;
  margin: 12px 0;
}

.hero-copy {
  max-width: 540px;
  font-size: 15px;
  line-height: 1.9;
  position: relative;
  z-index: 1;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 22px;
  position: relative;
  z-index: 2;
}

/* BUTTONS */

.action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 22px;
  border-radius: 3px;
  background: var(--navy);
  color: white !important;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: .3px;
  transition: .25s ease;
}

.action:hover {
  background: #648fc8;
  color: white !important;
  transform: translateY(-3px);
}

.action-light {
  background: rgba(255,255,255,.75);
  border: 1px solid #dce5f2;
  color: var(--navy) !important;
}

.action-light:hover {
  background: white;
  color: var(--blue) !important;
}

/* SECTION INTRO */

.section-intro {
  max-width: 620px;
  margin: 0 0 32px;
  font-size: 15px;
}

.section-index {
  display: block;
  font-family: var(--mono);
  font-size: 10px;
  color: var(--lavender);
  letter-spacing: 2px;
  margin-bottom: 10px;
}

/* ABOUT */

.about-layout {
  display: grid;
  grid-template-columns: 1.4fr .8fr;
  gap: 35px;
  align-items: center;
  margin-top: 30px;
}

.about-main {
  padding: 28px 0;
}

.about-quote {
  padding: 25px;
  background: #f0f5ff;
  border-left: 3px solid #8da8d8;
}

.about-quote p {
  font-family: var(--serif);
  font-size: 21px;
  color: #526b94;
  line-height: 1.6;
}

/* SKILLS */

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 13px;
  margin-top: 25px;
}

.skill {
  padding: 23px 19px;
  background: rgba(255,255,255,.75);
  border: 1px solid var(--line);
  border-radius: 4px;
  transition: .25s ease;
}

.skill:hover {
  border-color: #b8c9e7;
  transform: translateY(-4px);
}

.skill-number {
  font-family: var(--mono);
  color: #9a8bcf;
  font-size: 11px;
}

.skill h3 {
  font-size: 16px !important;
  margin: 12px 0 !important;
}

/* PROJECTS */

.project-list {
  display: flex;
  flex-direction: column;
  gap: 24px;
  margin-top: 35px;
}

.project {
  display: grid;
  grid-template-columns: 110px minmax(0, 1fr);
  gap: 25px;
  padding: 34px;
  border: 1px solid var(--line);
  background: rgba(255,255,255,.83);
  position: relative;
  transition: .3s ease;
}

.project:hover {
  border-color: #cbd8ed;
  box-shadow: 0 12px 30px rgba(75,102,150,.09);
  transform: translateY(-3px);
}

.project:nth-child(even) {
  grid-template-columns: minmax(0, 1fr) 110px;
  background: linear-gradient(120deg, #f3f7ff, #faf9ff);
}

.project:nth-child(even) .project-side {
  order: 2;
  border-left: 1px solid var(--line);
  border-right: 0;
}

.project:nth-child(even) .project-content {
  order: 1;
}

.project-side {
  border-right: 1px solid var(--line);
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: space-between;
  padding-right: 15px;
}

.project-no {
  font-family: var(--serif);
  font-size: 43px;
  color: #9aabd0;
  line-height: 1;
}

.project-symbol {
  font-size: 35px;
  margin-top: 20px;
}

.project-type {
  font-family: var(--mono);
  font-size: 9px;
  color: #8c83c2;
  letter-spacing: 1px;
  writing-mode: vertical-rl;
  margin-top: 25px;
}

.project-content h3 {
  font-size: 24px !important;
  margin: 8px 0 !important;
}

.project-subtitle {
  font-family: var(--serif);
  font-style: italic;
  font-size: 17px;
  color: #788cb2;
  margin-bottom: 15px;
}

.project-content p {
  font-size: 13px;
}

.project-content ul {
  padding-left: 20px;
}

.project-content li {
  font-size: 13px;
  margin-bottom: 4px;
}

.tech-label {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 1px;
  color: #8d83c6;
  margin-top: 20px;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin: 9px 0 20px;
}

.tag {
  display: inline-block;
  background: #edf3fc;
  border: 1px solid #e0e8f5;
  color: #617b9f;
  font-family: var(--mono);
  font-size: 10px;
  padding: 5px 9px;
  border-radius: 2px;
}

.project-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
  margin-top: 15px;
}

.project-actions .action {
  padding: 10px 15px;
  font-size: 11px;
}

/* FEATURED METRIC */

.metric {
  display: inline-flex;
  align-items: baseline;
  gap: 10px;
  background: #eef4ff;
  padding: 10px 15px;
  margin: 10px 0;
}

.metric strong {
  font-family: var(--display);
  color: #547ebc;
  font-size: 25px;
}

/* CERTIFICATE */

.certificate {
  display: grid;
  grid-template-columns: 110px 1fr;
  gap: 25px;
  padding: 32px;
  margin-top: 25px;
  background: linear-gradient(115deg, #edf5ff, #f4f0ff);
  border: 1px solid #e3e8f5;
}

.certificate-icon {
  font-size: 53px;
  text-align: center;
  padding-top: 15px;
}

.certificate h3 {
  margin-top: 5px !important;
}

.certificate p {
  font-size: 14px;
}

/* ACADEMICS */

.academic {
  padding: 27px 30px;
  border-left: 3px solid #91a9d6;
  background: #f0f5fc;
  margin-top: 25px;
}

.academic h3 {
  margin-top: 8px !important;
}

/* MISSION */

.mission-list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 25px;
}

.mission-item {
  padding: 17px 20px;
  background: white;
  border: 1px solid var(--line);
  font-size: 13px;
  color: var(--muted);
}

.mission-item span {
  color: #8d82c6;
  margin-right: 8px;
}

/* FOOTER */

.contact {
  margin-top: 65px;
  padding: 55px 25px;
  text-align: center;
  background: linear-gradient(120deg, #eaf3ff, #f0edff);
  border: 1px solid #e6eafa;
}

.contact h2 {
  border: 0;
  margin: 10px 0 15px !important;
}

.contact p {
  max-width: 500px;
  margin: 0 auto 20px;
}

.footer-note {
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 1.5px;
  color: #9186c6;
  margin-top: 35px;
}

/* MOBILE */

@media(max-width: 700px) {
  .markdown-body {
    padding: 15px 16px 35px !important;
  }

  .site-nav {
    align-items: flex-start;
    flex-direction: column;
    margin-bottom: 25px;
  }

  .nav-links {
    gap: 13px;
  }

  .hero {
    min-height: 390px;
    padding: 40px 23px;
  }

  .hero::after {
    right: -5%;
    top: 5%;
    font-size: 130px;
  }

  .about-layout {
    grid-template-columns: 1fr;
    gap: 5px;
  }

  .skills-grid {
    grid-template-columns: 1fr;
  }

  .project,
  .project:nth-child(even) {
    grid-template-columns: 1fr;
    padding: 23px;
    gap: 15px;
  }

  .project-side,
  .project:nth-child(even) .project-side {
    order: 1;
    border: 0;
    border-bottom: 1px solid var(--line);
    padding: 0 0 12px;
    flex-direction: row;
    align-items: center;
  }

  .project-content,
  .project:nth-child(even) .project-content {
    order: 2;
  }

  .project-type {
    writing-mode: horizontal-tb;
    margin: 0;
  }

  .project-no {
    font-size: 32px;
  }

  .certificate {
    grid-template-columns: 1fr;
    gap: 5px;
    padding: 23px;
  }

  .certificate-icon {
    text-align: left;
  }

  .mission-list {
    grid-template-columns: 1fr;
  }

  h2 {
    margin-top: 50px !important;
  }
}
</style>

<!-- NAVIGATION -->

<nav class="site-nav">
  <div class="nav-brand">✳ PRASANNA.</div>
  <div class="nav-links">
    <a href="#about">ABOUT</a>
    <a href="#skills">SKILLS</a>
    <a href="#projects">PROJECTS</a>
    <a href="#certificate">CERTIFICATE</a>
    <a href="#contact">CONTACT</a>
  </div>
</nav>

<!-- HERO -->

<div class="hero">

  <div class="hero-kicker">PORTFOLIO · 2026 / 2027</div>

  <h1>Venkata<br><span>Prasanna.</span></h1>

  <div class="hero-role">ARTIFICIAL INTELLIGENCE & MACHINE LEARNING</div>

  <p class="hero-copy">
    Curiosity is my algorithm. Imagination is my interface.
    Exploring intelligent systems, experimenting with ideas,
    and turning possibilities into practical applications.
  </p>

  <div class="hero-actions">
    <a class="action" href="#projects">EXPLORE MY WORK ↗</a>
    <a class="action action-light" href="https://github.com/VenkataPrasanna25">GITHUB PROFILE ↗</a>
    <a class="action action-light" href="https://www.linkedin.com/in/venkata-prasanna-buddi-686743362">LINKEDIN ↗</a>
  </div>

</div>

<!-- ABOUT -->

<span class="section-index">01 / THE PERSON BEHIND THE CODE</span>

<h2 id="about">A little about me.</h2>

<div class="about-layout">

  <div class="about-main">

    <p>
      Hello! I'm <strong>Prasanna</strong>, an undergraduate student pursuing
      B.Tech in Artificial Intelligence and Machine Learning.
    </p>

    <p>
      I enjoy exploring intelligent systems, experimenting with
      Generative AI, and developing practical applications through code.
    </p>

    <p>
      My journey combines continuous learning, experimentation,
      and building things that make technology meaningful.
    </p>

  </div>

  <div class="about-quote">
    <div class="eyebrow">A PERSONAL PHILOSOPHY</div>
    <p>Learning today. Engineering tomorrow. Exploring beyond.</p>
    <div class="eyebrow">✳ ALWAYS CURIOUS</div>
  </div>

</div>

<!-- SKILLS -->

<span class="section-index">02 / MY TOOLKIT</span>

<h2 id="skills">The tech constellation.</h2>

<p class="section-intro">
  Technologies and concepts I'm exploring as I build my foundation
  in Artificial Intelligence and software development.
</p>

<div class="skills-grid">

  <div class="skill">
    <div class="skill-number">01 — PROGRAMMING</div>
    <h3>Languages</h3>
    <div class="tags">
      <span class="tag">Python</span>
    </div>
  </div>

  <div class="skill">
    <div class="skill-number">02 — INTELLIGENCE</div>
    <h3>AI & ML</h3>
    <div class="tags">
      <span class="tag">Machine Learning</span>
      <span class="tag">Generative AI</span>
      <span class="tag">LLMs</span>
      <span class="tag">NLP</span>
    </div>
  </div>

  <div class="skill">
    <div class="skill-number">03 — DEVELOPMENT</div>
    <h3>Tools & Technologies</h3>
    <div class="tags">
      <span class="tag">Git</span>
      <span class="tag">GitHub</span>
      <span class="tag">Streamlit</span>
      <span class="tag">OpenAI API</span>
    </div>
  </div>

</div>

<!-- PROJECTS -->

<span class="section-index">03 / SELECTED WORKS · FOUR PROJECTS</span>

<h2 id="projects">Ideas made tangible.</h2>

<p class="section-intro">
  A collection of experiments, ideas, and intelligent applications.
  Each project represents another step in my journey of learning by building.
</p>

<div class="project-list">

  <!-- PROJECT 01 -->

  <div class="project">

    <div class="project-side">
      <div class="project-no">01</div>
      <div class="project-symbol">🪐</div>
      <div class="project-type">MACHINE LEARNING</div>
    </div>

    <div class="project-content">

      <div class="eyebrow">ASTRONOMY × ARTIFICIAL INTELLIGENCE</div>

      <h3>ExoFinder</h3>

      <div class="project-subtitle">
        Exploring distant worlds through Machine Learning.
      </div>

      <p>
        An interactive application that uses a Random Forest classifier
        to analyze astronomical observations and identify potential
        exoplanet candidates and false positives.
      </p>

      <p><strong>What it does</strong></p>

      <ul>
        <li>NASA Kepler dataset exploration</li>
        <li>Data preprocessing and feature engineering</li>
        <li>Random Forest classification</li>
        <li>Prediction probabilities and model evaluation</li>
        <li>Interactive Streamlit dashboard</li>
      </ul>

      <div class="metric">
        <span>MODEL ACCURACY</span>
        <strong>82.44%</strong>
      </div>

      <div class="tech-label">TECHNOLOGY STACK</div>

      <div class="tags">
        <span class="tag">Python</span>
        <span class="tag">Pandas</span>
        <span class="tag">NumPy</span>
        <span class="tag">Scikit-learn</span>
        <span class="tag">Matplotlib</span>
        <span class="tag">Streamlit</span>
        <span class="tag">Joblib</span>
      </div>

      <div class="project-actions">
        <a class="action" href="https://github.com/VenkataPrasanna25/ExoFinder">EXPLORE REPOSITORY ↗</a>
        <a class="action action-light" href="https://exofinder-2jniy9tnujugcl3lbfhqlp.streamlit.app/">LAUNCH EXOFINDER ↗</a>
      </div>

    </div>
  </div>

  <!-- PROJECT 02 -->

  <div class="project">

    <div class="project-side">
      <div class="project-no">02</div>
      <div class="project-symbol">🤖</div>
      <div class="project-type">GENERATIVE AI</div>
    </div>

    <div class="project-content">

      <div class="eyebrow">LANGUAGE MODELS × DOCUMENT INTELLIGENCE</div>

      <h3>LLM-Based Document Classifier</h3>

      <div class="project-subtitle">
        Giving documents an intelligent way to organize themselves.
      </div>

      <p>
        A Python application that uses a Large Language Model to analyze
        document content and predict suitable categories.
      </p>

      <p><strong>What it does</strong></p>

      <ul>
        <li>LLM-powered document analysis</li>
        <li>OpenAI API integration</li>
        <li>Document classification workflow</li>
        <li>Sample inputs and outputs</li>
      </ul>

      <div class="tech-label">TECHNOLOGY STACK</div>

      <div class="tags">
        <span class="tag">Python</span>
        <span class="tag">LLMs</span>
        <span class="tag">OpenAI API</span>
      </div>

      <div class="project-actions">
        <a class="action" href="https://github.com/VenkataPrasanna25/LLM-Based-Document-Classifier">EXPLORE REPOSITORY ↗</a>
      </div>

    </div>
  </div>

  <!-- PROJECT 03 -->

  <div class="project">

    <div class="project-side">
      <div class="project-no">03</div>
      <div class="project-symbol">💬</div>
      <div class="project-type">NATURAL LANGUAGE PROCESSING</div>
    </div>

    <div class="project-content">

      <div class="eyebrow">LANGUAGE × SENTIMENT</div>

      <h3>Sentiment Analysis using Python</h3>

      <div class="project-subtitle">
        Understanding the emotion behind words.
      </div>

      <p>
        A Python-based NLP project that analyzes text and classifies
        sentiment into positive, negative, or neutral categories.
      </p>

      <p><strong>What it does</strong></p>

      <ul>
        <li>Text sentiment classification</li>
        <li>Natural Language Processing concepts</li>
        <li>Python-based implementation</li>
      </ul>

      <div class="tech-label">TECHNOLOGY STACK</div>

      <div class="tags">
        <span class="tag">Python</span>
        <span class="tag">NLP</span>
        <span class="tag">Sentiment Analysis</span>
      </div>

      <div class="project-actions">
        <a class="action" href="https://github.com/VenkataPrasanna25/Sentiment-Analysis">EXPLORE REPOSITORY ↗</a>
      </div>

    </div>
  </div>

  <!-- PROJECT 04 -->

  <div class="project">

    <div class="project-side">
      <div class="project-no">04</div>
      <div class="project-symbol">🌱</div>
      <div class="project-type">AGRICULTURAL TECHNOLOGY</div>
    </div>

    <div class="project-content">

      <div class="eyebrow">AGRICULTURE × ACCESSIBILITY</div>

      <h3>Smart Farm Market</h3>

      <div class="project-subtitle">
        Connecting farmers and buyers through technology.
      </div>

      <p>
        A Python and Streamlit-based agricultural marketplace designed
        to make agricultural services and market information more accessible.
      </p>

      <p><strong>What it does</strong></p>

      <ul>
        <li>Farmer Portal</li>
        <li>Buyer Portal</li>
        <li>Market Intelligence</li>
        <li>Telugu language support</li>
        <li>Multilingual interface for agricultural information</li>
      </ul>

      <div class="tech-label">TECHNOLOGY STACK</div>

      <div class="tags">
        <span class="tag">Python</span>
        <span class="tag">Streamlit</span>
        <span class="tag">Pandas</span>
        <span class="tag">SQLite</span>
      </div>

      <div class="project-actions">
        <a class="action" href="https://github.com/VenkataPrasanna25/Smart-Farm-Market">EXPLORE REPOSITORY ↗</a>
        <div class="project-actions">
  <a  class="action" href="https://smart-farm-market-c4pckdsqvybfequkt49nvl.streamlit.app/" target="_blank" rel="noopener         noreferrer">
    Launch App ↗
  </a>

  <a    class="action action-light" href="https://github.com/VenkataPrasanna25/Smart-Farm-Market" target="_blank" rel="noopener noreferrer">
    View Source ↗
  </a>
</div>
      </div>

    </div>
  </div>

</div>

<!-- CERTIFICATION -->

<span class="section-index">04 / RECOGNITION & LEARNING</span>

<h2 id="certificate">Beyond the classroom.</h2>

<div class="certificate">

  <div class="certificate-icon">✧</div>

  <div>

    <div class="eyebrow">WORKSHOP PARTICIPATION</div>

    <h3>AgentVerse — AI Workshop</h3>

    <p><strong>In association with:</strong> AYUSYSTEMS</p>

    <p><strong>Event supported by:</strong> KSR Data Vision</p>

    <p>
      Participated in an AI-focused workshop involving the development
      of intelligent agents.
    </p>

    <p><strong>Projects developed:</strong></p>

    <ul>
      <li>Document Classification Agent</li>
      <li>Sentiment Analysis Agent</li>
    </ul>

    <p><strong>Credential:</strong> Physical Certificate</p>

    <div class="tags">
      <span class="tag">Artificial Intelligence</span>
      <span class="tag">AI Agents</span>
      <span class="tag">Document Classification</span>
      <span class="tag">Sentiment Analysis</span>
    </div>

  </div>

</div>

<!-- ACADEMICS -->

<span class="section-index">05 / EDUCATION</span>

<h2>Where the journey takes shape.</h2>

<div class="academic">

  <div class="eyebrow">UNDERGRADUATE STUDIES</div>

  <h3>🎓 B.Tech — Artificial Intelligence and Machine Learning</h3>

  <p>
    Currently pursuing undergraduate studies in Artificial Intelligence
    and Machine Learning.
  </p>

  <p><strong>Building foundations in:</strong></p>

  <ul>
    <li>Programming and problem solving</li>
    <li>Machine Learning</li>
    <li>Intelligent Systems</li>
    <li>Natural Language Processing</li>
    <li>Practical application development</li>
  </ul>

</div>

<!-- CURRENT MISSION -->

<span class="section-index">06 / WHAT'S NEXT</span>

<h2>Currently in orbit.</h2>

<p class="section-intro">
  The learning never really stops. These are the areas I'm actively
  working towards.
</p>

<div class="mission-list">

  <div class="mission-item"><span>✳</span> Strengthening Python and AI/ML fundamentals</div>

  <div class="mission-item"><span>✳</span> Exploring Generative AI and LLM applications</div>

  <div class="mission-item"><span>✳</span> Developing practical AI-powered applications</div>

  <div class="mission-item"><span>✳</span> Improving software development and coding practices</div>

  <div class="mission-item"><span>✳</span> Exploring research opportunities in AI/ML</div>

</div>

<!-- CONTACT -->

<div class="contact" id="contact">

  <div class="eyebrow">THE NEXT CONNECTION</div>

  <h2>Let's connect.</h2>

  <p>
    Always learning, creating, and exploring new possibilities
    in the world of Artificial Intelligence.
  </p>

  <a class="action" href="https://github.com/VenkataPrasanna25">GITHUB ↗</a>

  <a class="action action-light" href="https://www.linkedin.com/in/venkata-prasanna-buddi-686743362">LINKEDIN ↗</a>

  <div class="footer-note">
    BUILDING ONE IDEA AT A TIME · SOMEWHERE BETWEEN CODE AND CURIOSITY
    <br><br>
    ✳ END OF TRANSMISSION · MORE TO EXPLORE ✳
  </div>

</div>
