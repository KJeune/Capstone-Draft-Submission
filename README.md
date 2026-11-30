<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Alex Rivera | Web Developer Portfolio</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>

  <header class="site-header">
    <div class="container header-inner">
      <a href="index.html" class="logo">Alex Rivera</a>
      <nav aria-label="Primary navigation">
        <ul class="nav-list">
          <li><a href="index.html" aria-current="page">About</a></li>
          <li><a href="projects.html">Projects</a></li>
        </ul>
      </nav>
      <button type="button" id="theme-toggle" class="btn-outline" aria-pressed="false">
        Switch to Dark Mode
      </button>
    </div>
  </header>

  <main id="main-content" class="container">
    <section class="hero" aria-labelledby="hero-heading">
      <h1 id="hero-heading">Front-End Developer &amp; Accessibility Advocate</h1>
      <p class="lead">
        I build fast, responsive, and inclusive web applications using semantic HTML, 
        modern CSS, and vanilla JavaScript. Currently completing my Software Project 
        Management capstone and looking for front-end engineering roles.
      </p>
      <a href="projects.html" class="btn-primary">View My Projects</a>
    </section>

    <section class="about-grid" aria-labelledby="skills-heading">
      <div>
        <h2 id="skills-heading">Core Technical Skills</h2>
        <p>
          My focus is creating maintainable interfaces that pass WCAG accessibility 
          standards and work smoothly across desktop and mobile devices.
        </p>
        <ul class="skill-tags">
          <li>Semantic HTML5</li>
          <li>Responsive CSS &amp; Grid</li>
          <li>JavaScript (ES6+)</li>
          <li>WAVE &amp; WCAG 2.1 AA</li>
          <li>Git &amp; GitHub Pages</li>
        </ul>
      </div>

      <aside class="info-card" aria-labelledby="contact-heading">
        <h2 id="contact-heading">Get in Touch</h2>
        <p>Available for capstone peer reviews, internships, and junior developer roles.</p>
        <ul class="contact-list">
          <li><strong>Email:</strong> <a href="mailto:alex.rivera@example.com">alex.rivera@example.com</a></li>
          <li><strong>GitHub:</strong> <a href="https://github.com">github.com/alexrivera</a></li>
        </ul>
      </aside>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; 2026 Alex Rivera. Built with semantic HTML, CSS, and JavaScript.</p>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Projects | Alex Rivera</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>

  <header class="site-header">
    <div class="container header-inner">
      <a href="index.html" class="logo">Alex Rivera</a>
      <nav aria-label="Primary navigation">
        <ul class="nav-list">
          <li><a href="index.html">About</a></li>
          <li><a href="projects.html" aria-current="page">Projects</a></li>
        </ul>
      </nav>
      <button type="button" id="theme-toggle" class="btn-outline" aria-pressed="false">
        Switch to Dark Mode
      </button>
    </div>
  </header>

  <main id="main-content" class="container">
    <section class="page-intro" aria-labelledby="projects-heading">
      <h1 id="projects-heading">Featured Projects</h1>
      <p class="lead">
        A selection of academic and personal web development projects focused on usability, 
        clean architecture, and responsive design.
      </p>
    </section>

    <section class="projects-grid" aria-label="Project list">
      <article class="project-card">
        <h2>Campus Study Spot Finder</h2>
        <p>
          A mobile-first web app helping students locate quiet study rooms with available 
          power outlets and Wi-Fi speed ratings across campus buildings.
        </p>
        <p class="tech-meta"><strong>Tech:</strong> HTML5, CSS Grid, Vanilla JS</p>
        <a href="https://github.com" class="btn-outline">View Source Code</a>
      </article>

      <article class="project-card">
        <h2>Sprint Task Tracker</h2>
        <p>
          A lightweight Kanban board built for Software Project Management teams to track 
          sprint deliverables, deadlines, and backlog priorities without page reloads.
        </p>
        <p class="tech-meta"><strong>Tech:</strong> Semantic HTML, Flexbox, LocalStorage API</p>
        <a href="https://github.com" class="btn-outline">View Source Code</a>
      </article>

      <article class="project-card">
        <h2>Accessible Weather Dashboard</h2>
        <p>
          A high-contrast forecast dashboard designed for screen-reader compatibility, 
          featuring keyboard-navigable 5-day temperature summaries.
        </p>
        <p class="tech-meta"><strong>Tech:</strong> ARIA Landmarks, CSS Variables, Fetch API</p>
        <a href="https://github.com" class="btn-outline">View Source Code</a>
      </article>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; 2026 Alex Rivera. Built with semantic HTML, CSS, and JavaScript.</p>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>
/* High-contrast color variables (WAVE-safe ratios >= 7:1) */
:root {
  --bg-color: #ffffff;
  --surface-color: #f4f6f8;
  --text-color: #111827;
  --muted-text: #374151;
  --accent-color: #0f4c81;
  --accent-text: #ffffff;
  --border-color: #d1d5db;
}

body.dark-theme {
  --bg-color: #111827;
  --surface-color: #1f2937;
  --text-color: #f9fafb;
  --muted-text: #d1d5db;
  --accent-color: #60a5fa;
  --accent-text: #111827;
  --border-color: #374151;
}

/* Base Reset */
*, *::before, *::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  line-height: 1.6;
  background-color: var(--bg-color);
  color: var(--text-color);
  transition: background-color 0.2s ease, color 0.2s ease;
}

/* Skip Link for Keyboard & Screen Reader Users */
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--accent-color);
  color: var(--accent-text);
  padding: 0.5rem 1rem;
  z-index: 100;
  text-decoration: none;
  font-weight: 600;
}

.skip-link:focus {
  top: 0;
}

/* Focus indicators for accessibility */
a:focus-visible, button:focus-visible {
  outline: 3px solid var(--accent-color);
  outline-offset: 3px;
}

.container {
  width: 90%;
  max-width: 1000px;
  margin: 0 auto;
}

/* Header & Navigation */
.site-header {
  border-bottom: 1px solid var(--border-color);
  background-color: var(--surface-color);
  padding: 1rem 0;
}

.header-inner {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.logo {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--text-color);
  text-decoration: none;
}

.nav-list {
  list-style: none;
  display: flex;
  gap: 1.5rem;
  margin: 0;
  padding: 0;
}

.nav-list a {
  color: var(--text-color);
  text-decoration: none;
  font-weight: 500;
  padding-bottom: 0.25rem;
}

.nav-list a[aria-current="page"] {
  border-bottom: 3px solid var(--accent-color);
  font-weight: 700;
}

/* Buttons */
.btn-primary, .btn-outline {
  display: inline-block;
  padding: 0.6rem 1.1rem;
  border-radius: 6px;
  font-size: 0.95rem;
  font-weight: 600;
  text-decoration: none;
  cursor: pointer;
}

.btn-primary {
  background-color: var(--accent-color);
  color: var(--accent-text);
  border: 2px solid var(--accent-color);
}

.btn-outline {
  background-color: transparent;
  color: var(--text-color);
  border: 2px solid var(--accent-color);
}

/* Main Sections */
main {
  padding: 2.5rem 0;
}

.hero, .page-intro {
  margin-bottom: 2.5rem;
}

h1 {
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  line-height: 1.2;
  margin-top: 0;
}

.lead {
  font-size: 1.125rem;
  color: var(--muted-text);
  max-width: 65ch;
}

/* Responsive Grids */
.about-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
}

.projects-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

@media (min-width: 768px) {
  .about-grid {
    grid-template-columns: 2fr 1fr;
  }
  .projects-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Cards & Lists */
.info-card, .project-card {
  background-color: var(--surface-color);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 1.5rem;
}

.project-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.skill-tags {
  list-style: none;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.skill-tags li {
  background-color: var(--surface-color);
  border: 1px solid var(--border-color);
  padding: 0.35rem 0.75rem;
  border-radius: 999px;
  font-size: 0.9rem;
}

.contact-list {
  padding-left: 1.2rem;
}

.contact-list a {
  color: var(--accent-color);
}

.tech-meta {
  font-size: 0.9rem;
  color: var(--muted-text);
}

/* Footer */
.site-footer {
  border-top: 1px solid var(--border-color);
  padding: 1.5rem 0;
  margin-top: 2rem;
  font-size: 0.9rem;
  color: var(--muted-text);
}
document.addEventListener("DOMContentLoaded", () => {
  const themeToggleBtn = document.getElementById("theme-toggle");
  const body = document.body;

  // Check if the user previously chose dark mode
  const savedTheme = localStorage.getItem("portfolio-theme");
  if (savedTheme === "dark") {
    body.classList.add("dark-theme");
    updateButtonState(true);
  }

  // Toggle theme and update DOM attributes/text without reloading
  themeToggleBtn.addEventListener("click", () => {
    const isDark = body.classList.toggle("dark-theme");
    localStorage.setItem("portfolio-theme", isDark ? "dark" : "light");
    updateButtonState(isDark);
  });

  function updateButtonState(isDark) {
    themeToggleBtn.setAttribute("aria-pressed", String(isDark));
    themeToggleBtn.textContent = isDark ? "Switch to Light Mode" : "Switch to Dark Mode";
  }
});
