
---
---

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=DM+Mono:wght@400;500&family=Playfair+Display:wght@500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');

:root {
  --navy: #233653;
  --blue: #648fc8;
  --lavender: #9183c7;
  --paper: #fbfcff;
  --muted: #71809a;
  --line: #e5eaf3;
  --serif: 'Playfair Display', serif;
  --sans: 'DM Sans', sans-serif;
  --mono: 'DM Mono', monospace;
}

html {
  scroll-behavior: smooth;
}

body {
  background:
    radial-gradient(ellipse at 10% 5%, rgba(145,131,199,.12), transparent 32%),
    radial-gradient(ellipse at 90% 35%, rgba(100,143,200,.10), transparent 35%),
    var(--paper);
  color: var(--navy);
  font-family: var(--sans);
  line-height: 1.75;
}

.wrapper, .main-content {
  max-width: 1120px;
}

.main-content {
  padding-top: 20px;
}

.site-nav {
  max-width: 1120px;
  margin: 0 auto;
  padding: 22px 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 18px;
  border-bottom: 1px solid var(--line);
  background: radial-gradient(ellipse at 5% 0%, rgba(145,131,199,.15), transparent 55%);
}

.nav-brand {
  font-family: var(--serif);
  font-size: 21px;
  font-weight: 700;
  letter-spacing: 2px;
  color: var(--navy);
}

.nav-brand span {
  color: var(--lavender);
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  gap: 22px;
}

.nav-links a {
  color: var(--muted);
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 1px;
  text-decoration: none;
  transition: color .25s;
}

.nav-links a:hover {
  color: var(--lavender);
}

.hero {
  position: relative;
  overflow: hidden;
  margin: 38px auto 70px;
  padding: 90px 55px;
  border: 1px solid #e4e9f4;
  border-radius: 28px;
  background:
    radial-gradient(circle at 85% 15%, rgba(145,131,199,.22), transparent 30%),
    radial-gradient(circle at 10% 100%, rgba(100,143,200,.16), transparent 35%),
    linear-gradient(135deg, #f1f6ff, #fbfaff 55%, #f5f4ff);
  box-shadow: 0 20px 60px rgba(46,67,105,.07);
}

.hero::after {
  content: "✦";
  position: absolute;
  right: 9%;
  top: 12%;
  color: rgba(145,131,199,.3);
  font-size: 100px;
}

.hero-kicker, .section-kicker {
  color: var(--lavender);
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 3px;
}

.hero h1 {
  margin: 22px 0 15px;
  color: var(--navy);
  font-family: var(--serif);
  font-size: clamp(48px, 8vw, 86px);
  line-height: 1.05;
}

.hero h1 span {
  color: var(--blue);
  font-style: italic;
}

.hero-role {
  margin: 24px 0;
  color: var(--muted);
  font-family: var(--mono);
  font-size: 12px;
  letter-spacing: 2px;
}

.hero-copy {
  max-width: 620px;
  color: #66748e;
  font-size: 17px;
}

.hero-actions, .project-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 28px;
}

.action {
  display: inline-block;
  padding: 12px 19px;
  border: 1px solid var(--blue);
  border-radius: 30px;
  background: var(--blue);
  color: white !important;
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 1px;
  text-decoration: none !important;
  transition: all .25s ease;
}

.action:hover {
  transform: translateY(-3px);
  background: var(--navy);
  border-color: var(--navy);
  box-shadow: 0 8px 20px rgba(35,54,83,.15);
}

.action-light {
  background: transparent;
  color: var(--navy) !important;
  border-color: #ccd6e7;
}

.action-light:hover {
  color: white !important;
}

.section {
  margin: 75px 0;
  scroll-margin-top: 30px;
}

.section h2 {
  margin-bottom: 24px;
  color: var(--navy);
  font-family: var(--serif);
  font-size: 30px;
}

.section h2 span {
  color: var(--lavender);
}

.section p {
  color: #64738d;
}

.about-card, .mission-card, .education-card, .certificate-card {
  padding: 30px;
  border: 1px solid var(--line);
  border-radius: 20px;
  background: rgba(255,255,255,.75);
  box-shadow: 0 10px 35px rgba(46,67,105,.04);
}

blockquote {
  margin: 25px 0 0;
  padding: 14px 22px;
  border-left: 3px solid var(--lavender);
  color: var(--blue);
  font-family: var(--serif);
  font-size: 19px;
  font-style: italic;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 18px;
}

.skill-card {
  padding: 23px;
  border: 1px solid var(--line);
  border-radius: 18px;
  background: white;
  transition: transform .25s, box-shadow .25s;
}

.skill-card:hover, .project:hover {
  transform: translateY(-4px);
  box-shadow: 0 15px 35px rgba(46,67,105,.08);
}

.skill-card h3 {
  color: var(--blue);
  font-family: var(--serif);
  font-size: 20px;
}

.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tag {
  display: inline-block;
  padding: 6px 11px;
  border: 1px solid #e1e7f1;
  border-radius: 20px;
  background: #f5f7fc;
  color: #64738d;
  font-family: var(--mono);
  font-size: 10px;
}

.project-list {
  display: grid;
  gap: 24px;
}

.project {
  padding: 30px;
  border: 1px solid var(--line);
  border-radius: 22px;
  background: rgba(255,255,255,.85);
  transition: transform .25s, box-shadow .25s;
}

.project-number {
  color: var(--lavender);
  font-family: var(--mono);
  font-size: 11px;
  letter-spacing: 2px;
}

.project h3 {
  margin: 10px 0;
  color: var(--navy);
  font-family: var(--serif);
  font-size: 25px;
}

.project-subtitle {
  color: var(--blue) !important;
  font-family: var(--serif);
  font-style: italic;
}

.project ul {
  padding-left: 22px;
  color: #64738d;
}

.project ul li {
  margin: 5px 0;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 18px;
}

.accuracy {
  display: inline-block;
  margin-top: 15px;
  padding: 8px 13px;
  border-radius: 20px;
  background: #edf3ff;
  color: #496fa8;
  font-family: var(--mono);
  font-size: 11px;
}

.mission-list {
  padding-left: 20px;
  color: #64738d;
}

.mission-list li {
  margin: 10px 0;
}

.contact-card {
  padding: 42px 25px;
  border: 1px solid var(--line);
  border-radius: 22px;
  background: linear-gradient(135deg, #f0f5ff, #f7f3ff);
  text-align: center;
}

.contact-card h2 {
  font-family: var(--serif);
}

.site-footer {
  margin-top: 80px;
  padding: 30px 10px;
  border-top: 1px solid var(--line);
  color: var(--muted);
  font-family: var(--mono);
  font-size: 10px;
  letter-spacing: 1px;
  text-align: center;
}

@media (max-width: 650px) {
  .site-nav {
    justify-content: center;
    text-align: center;
  }

  .nav-links {
    justify-content: center;
    gap: 13px;
  }

  .hero {
    padding: 55px 25px;
  }

  .hero::after {
    right: 5%;
    font-size: 60px;
  }

  .section {
    margin: 55px 0;
  }

  .project, .about-card, .mission-card, .education-card, .certificate-card {
    padding: 22px;
  }
}

/* REMOVE DEFAULT GITHUB PAGES THEME COLORS */

.page-header {
  display: none !important;
}

.main-content {
  max-width: 1120px !important;
  padding-top: 20px !important;
}

.site-footer {
  background: transparent !important;
  border-top: 1px solid #e5eaf3 !important;
  color: #71809a !important;
}

body {
  background:
    radial-gradient(ellipse at 10% 5%, rgba(145,131,199,.12), transparent 32%),
    radial-gradient(ellipse at 90% 35%, rgba(100,143,200,.10), transparent 35%),
    #fbfcff !important;
}
.page-header {
  display: none !important;
}

.project-tagline {
  display: none !important;
}
.hero-description {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: 3px;
  color: #6485b5;
  margin-top: 14px;
}

.hero-tagline {
  font-family: 'DM Sans', sans-serif;
  font-size: 1.05rem;
  color: #65748b;
  margin-top: 12px;
}
</style>

<nav class="site-nav">
  <div class="nav-brand">✳ VENKATA PRASANNA<span>.</span></div>
  <p class="hero-description">
  AI & ML UNDERGRADUATE · GENERATIVE AI · INTELLIGENT SYSTEMS
</p>
  <div class="nav-links">
    <a href="#about">ABOUT</a>
    <a href="#skills">SKILLS</a>
    <a href="#projects">PROJECTS</a>
    <a href="#certificate">CERTIFICATE</a>
    <a href="#contact">CONTACT</a>
  </div>
</nav>

<div class="hero">
  <div class="hero-kicker">PORTFOLIO · 2026 / 2027</div>
  <h1>Venkata<br><span>Prasanna.</span></h1>
  <p class="hero-description">
  AI / ML ENGINEER IN THE MAKING
</p>

<p class="hero-tagline">
  Curiosity is my algorithm. Imagination is my interface.
</p>
  <div class="hero-role">ARTIFICIAL INTELLIGENCE & MACHINE LEARNING</div>
  <p class="hero-copy">Curiosity is my algorithm. Imagination is my interface. Exploring Artificial Intelligence, building intelligent applications, and turning curious ideas into working projects.</p>
  <div class="hero-actions">
    <a class="action" href="#projects">EXPLORE MY WORK ↗</a>
    <a class="action action-light" href="https://github.com/VenkataPrasanna25" target="_blank" rel="noopener noreferrer">GITHUB PROFILE ↗</a>
    <a class="action action-light" href="https://www.linkedin.com/in/venkata-prasanna-buddi-686743362" target="_blank" rel="noopener noreferrer">LINKEDIN ↗</a>
  </div>
</div>

<div class="section" id="about">
  <div class="section-kicker">✧ 01 — ABOUT THE EXPLORER</div>
  <h2>A little about <span>me.</span></h2>
  <div class="about-card">
    <p>Hello! I'm <strong>Prasanna</strong>, an undergraduate student pursuing B.Tech in Artificial Intelligence and Machine Learning.</p>
    <p>I enjoy exploring how intelligent systems work, experimenting with Generative AI, and creating practical applications through code.</p>
    <p>My journey is a combination of continuous learning, experimentation, and building things that make technology meaningful.</p>
    <blockquote>Learning today. Engineering tomorrow. Exploring beyond.</blockquote>
  </div>
</div>

<div class="section" id="skills">
  <div class="section-kicker">✧ 02 — MY TECH CONSTELLATION</div>
  <h2>Tools in my <span>universe.</span></h2>
  <div class="skills-grid">
    <div class="skill-card">
      <h3>Languages & Programming</h3>
      <div class="skill-tags">
        <span class="tag">Python</span>
      </div>
    </div>
    <div class="skill-card">
      <h3>AI & Intelligent Systems</h3>
      <div class="skill-tags">
        <span class="tag">Machine Learning</span>
        <span class="tag">Generative AI</span>
        <span class="tag">LLMs</span>
        <span class="tag">NLP</span>
      </div>
    </div>
    <div class="skill-card">
      <h3>Tools & Technologies</h3>
      <div class="skill-tags">
        <span class="tag">Git</span>
        <span class="tag">GitHub</span>
        <span class="tag">Streamlit</span>
        <span class="tag">OpenAI API</span>
      </div>
    </div>
  </div>
</div>

<div class="section" id="projects">
  <div class="section-kicker">✧ 03 — PROJECT GALAXY</div>
  <h2>Experiments & <span>creations.</span></h2>
  <p>A collection of experiments, ideas, and intelligent applications.</p>

  <div class="project-list">

    <div class="project">
      <div class="project-number">PROJECT 01 · EXOPLANET DISCOVERY</div>
      <h3>🪐 ExoFinder — AI-Powered Exoplanet Classification</h3>
      <p class="project-subtitle">Exploring distant worlds through Machine Learning.</p>
      <p>An interactive application that uses a Random Forest classifier to analyze astronomical observations and identify potential exoplanet candidates and false positives.</p>
      <ul>
        <li>NASA Kepler dataset exploration</li>
        <li>Data preprocessing and feature engineering</li>
        <li>Random Forest classification</li>
        <li>Prediction probabilities and model evaluation</li>
        <li>Interactive Streamlit dashboard</li>
      </ul>
      <div class="project-tech">
        <span class="tag">Python</span>
        <span class="tag">Pandas</span>
        <span class="tag">NumPy</span>
        <span class="tag">Scikit-learn</span>
        <span class="tag">Matplotlib</span>
        <span class="tag">Streamlit</span>
        <span class="tag">Joblib</span>
      </div>
      <div class="accuracy">MODEL ACCURACY · 82.44%</div>
      <div class="project-actions">
        <a class="action" href="https://exofinder-2jniy9tnujugcl3lbfhqlp.streamlit.app/" target="_blank" rel="noopener noreferrer">LAUNCH EXOFINDER ↗</a>
        <a class="action action-light" href="https://github.com/VenkataPrasanna25/ExoFinder" target="_blank" rel="noopener noreferrer">EXPLORE REPOSITORY ↗</a>
      </div>
    </div>

    <div class="project">
      <div class="project-number">PROJECT 02 · GENERATIVE AI</div>
      <h3>🤖 LLM-Based Document Classifier</h3>
      <p class="project-subtitle">Giving documents an intelligent way to organize themselves.</p>
      <p>A Python application that uses a Large Language Model to analyze document content and predict suitable categories.</p>
      <ul>
        <li>LLM-powered document analysis</li>
        <li>OpenAI API integration</li>
        <li>Document classification workflow</li>
        <li>Sample inputs and outputs</li>
      </ul>
      <div class="project-tech">
        <span class="tag">Python</span>
        <span class="tag">LLMs</span>
        <span class="tag">OpenAI API</span>
      </div>
      <div class="project-actions">
        <a class="action" href="https://github.com/VenkataPrasanna25/LLM-Based-Document-Classifier" target="_blank" rel="noopener noreferrer">EXPLORE REPOSITORY ↗</a>
      </div>
    </div>

    <div class="project">
      <div class="project-number">PROJECT 03 · NATURAL LANGUAGE PROCESSING</div>
      <h3>💬 Sentiment Analysis using Python</h3>
      <p class="project-subtitle">Understanding the emotion behind words.</p>
      <p>A Python-based NLP project that analyzes text and classifies sentiment into positive, negative, or neutral categories.</p>
      <ul>
        <li>Text sentiment classification</li>
        <li>Natural Language Processing concepts</li>
        <li>Python-based implementation</li>
      </ul>
      <div class="project-tech">
        <span class="tag">Python</span>
        <span class="tag">NLP</span>
        <span class="tag">Sentiment Analysis</span>
      </div>
      <div class="project-actions">
        <a class="action" href="https://github.com/VenkataPrasanna25/Sentiment-Analysis" target="_blank" rel="noopener noreferrer">EXPLORE REPOSITORY ↗</a>
      </div>
    </div>

    <div class="project">
      <div class="project-number">PROJECT 04 · AGRICULTURAL TECHNOLOGY</div>
      <h3>🌱 Smart Farm Market — Multilingual Agricultural Marketplace</h3>
      <p class="project-subtitle">Connecting farmers and buyers through technology.</p>
      <p>A Streamlit-based agricultural marketplace designed to support farmers and buyers with a Farmer Portal, Buyer Portal, Market Intelligence, and Telugu-language support.</p>
      <ul>
        <li>Farmer and Buyer portals</li>
        <li>Market intelligence features</li>
        <li>Telugu support and multilingual agricultural information</li>
        <li>Python-based marketplace application</li>
      </ul>
      <div class="project-tech">
        <span class="tag">Python</span>
        <span class="tag">Streamlit</span>
        <span class="tag">Pandas</span>
        <span class="tag">SQLite</span>
      </div>
      <div class="project-actions">
        <a class="action" href="https://smart-farm-market-c4pckdsqvybfequkt49nvl.streamlit.app/" target="_blank" rel="noopener noreferrer">LAUNCH APP ↗</a>
        <a class="action action-light" href="https://github.com/VenkataPrasanna25/Smart-Farm-Market" target="_blank" rel="noopener noreferrer">EXPLORE REPOSITORY ↗</a>
      </div>
    </div>

  </div>
</div>

<div class="section" id="certificate">
  <div class="section-kicker">✧ 04 — LEARNING MILESTONES</div>
  <h2>Certificates & <span>recognition.</span></h2>
  <div class="certificate-card">
    <h3>AgentVerse — AI Workshop</h3>
    <p><strong>In association with AYUSYSTEMS</strong></p>
    <p>Event supported by KSR Data Vision.</p>
    <p>Workshop experience included working with AI agents, a Document Classification Agent, and a Sentiment Analysis Agent.</p>
    <p><span class="tag">Physical Certificate</span></p>
  </div>
</div>

<div class="section" id="academics">
  <div class="section-kicker">✧ 05 — ACADEMIC JOURNEY</div>
  <h2>Learning with <span>purpose.</span></h2>
  <div class="education-card">
    <h3>🎓 B.Tech — Artificial Intelligence and Machine Learning</h3>
    <p>Currently pursuing <strong>V Semester</strong>.</p>
    <p>Building foundations in programming, machine learning, intelligent systems, NLP, and practical application development.</p>
  </div>
</div>

<div class="section" id="mission">
  <div class="section-kicker">✧ 06 — CURRENT MISSION</div>
  <h2>What I'm exploring <span>next.</span></h2>
  <div class="mission-card">
    <ul class="mission-list">
      <li>Strengthening Python and AI/ML fundamentals</li>
      <li>Exploring Generative AI and LLM applications</li>
      <li>Building meaningful, practical projects</li>
      <li>Developing skills in Applied AI/ML Engineering</li>
      <li>Learning continuously through experimentation</li>
    </ul>
  </div>
</div>

<div class="section" id="contact">
  <div class="section-kicker">✧ 07 — FIND ME IN THE DIGITAL UNIVERSE</div>
  <div class="contact-card">
    <h2>Let's connect.</h2>
    <p>Building one idea at a time, somewhere between code and curiosity.</p>
    <div class="hero-actions" style="justify-content:center;">
      <a class="action" href="https://github.com/VenkataPrasanna25" target="_blank" rel="noopener noreferrer">GITHUB ↗</a>
      <a class="action action-light" href="https://www.linkedin.com/in/venkata-prasanna-buddi-686743362" target="_blank" rel="noopener noreferrer">LINKEDIN ↗</a>
    </div>
  </div>
</div>

<div class="site-footer">
  ✦ BUILDING ONE IDEA AT A TIME · SOMEWHERE BETWEEN CODE AND CURIOSITY ✦
  <p>END OF TRANSMISSION · MORE TO EXPLORE</p>
</div>
