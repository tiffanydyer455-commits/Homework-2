# Homework-2html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Homework 2 - Responsive Flexbox & Grid Layout</title>
  <style>
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      max-width: 100%;
      overflow-x: hidden;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      line-height: 1.6;
      color: #1e293b;
      background-color: #f8fafc;
    }

    img {
      max-width: 100%;
      height: auto;
      display: block;
    }

    /* Mobile Layout (320px and up) */
    .header {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.75rem;
      background-color: #0f172a;
      color: #ffffff;
      padding: 1rem;
    }

    .brand {
      font-size: 1.25rem;
      font-weight: 700;
    }

    .nav {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.75rem;
    }

    .nav a {
      color: #cbd5e1;
      text-decoration: none;
      font-size: 0.95rem;
      padding: 0.25rem 0.5rem;
      border-radius: 4px;
    }

    .nav a:hover {
      background-color: #1e293b;
      color: #ffffff;
    }

    .wrapper {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding: 1.25rem 1rem;
    }

    .hero {
      background-color: #e2e8f0;
      padding: 1.5rem 1rem;
      border-radius: 8px;
      margin-bottom: 1.5rem;
      text-align: center;
    }

    .hero h1 {
      font-size: 1.5rem;
      margin-bottom: 0.5rem;
      overflow-wrap: break-word;
    }

    .section-title {
      font-size: 1.25rem;
      margin-bottom: 1rem;
    }

    .grid-container {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1rem;
      margin-bottom: 2rem;
    }

    .card {
      background: #ffffff;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 1.25rem;
      min-width: 0;
    }

    .card h3 {
      margin-bottom: 0.5rem;
      color: #0f172a;
    }

    .split-section {
      display: flex;
      flex-direction: column;
      gap: 1rem;
      background: #ffffff;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 1.25rem;
    }

    .split-box {
      flex: 1;
      min-width: 0;
    }

    .footer {
      text-align: center;
      padding: 1.5rem 1rem;
      margin-top: 2rem;
      background-color: #0f172a;
      color: #94a3b8;
      font-size: 0.875rem;
    }

    /* Tablet Breakpoint (768px and up) */
    @media (min-width: 768px) {
      .header {
        flex-direction: row;
        justify-content: space-between;
        padding: 1rem 2rem;
      }

      .wrapper {
        padding: 2rem;
      }

      .hero {
        padding: 2.5rem 2rem;
        text-align: left;
      }

      .hero h1 {
        font-size: 2rem;
      }

      .grid-container {
        grid-template-columns: repeat(2, 1fr);
        gap: 1.5rem;
      }

      .split-section {
        flex-direction: row;
        gap: 2rem;
        padding: 1.5rem;
      }
    }

    /* Desktop Breakpoint (1200px and up) */
    @media (min-width: 1200px) {
      .hero h1 {
        font-size: 2.5rem;
      }

      .grid-container {
        grid-template-columns: repeat(3, 1fr);
        gap: 2rem;
      }
    }
  </style>
</head>
<body>

  <header class="header">
    <div class="brand">Homework 2</div>
    <nav class="nav">
      <a href="#overview">Overview</a>
      <a href="#features">Features</a>
      <a href="#details">Details</a>
    </nav>
  </header>

  <main class="wrapper">
    <section id="overview" class="hero">
      <h1>Responsive Web Layout</h1>
      <p>Built with Flexbox and CSS Grid to adapt cleanly across mobile (320px), tablet (768px), and desktop (1200px) viewports.</p>
    </section>

    <section id="features">
      <h2 class="section-title">Multi-Column Grid Cards</h2>
      <div class="grid-container">
        <article class="card">
          <h3>1. Mobile First (320px)</h3>
          <p>All elements stack cleanly into a single column with proper padding and zero horizontal overflow.</p>
        </article>
        <article class="card">
          <h3>2. Tablet View (768px)</h3>
          <p>Media queries shift the header into a horizontal bar and arrange these cards into a 2-column grid.</p>
        </article>
        <article class="card">
          <h3>3. Desktop View (1200px)</h3>
          <p>At desktop widths, the grid expands into 3 equal columns inside a centered 1200px container.</p>
        </article>
      </div>
    </section>

    <section id="details" class="split-section">
      <div class="split-box">
        <h3>Flexbox Alignment</h3>
        <p>This section uses <code>display: flex</code> to stack vertically on 320px mobile screens and sit side-by-side at 768px and above.</p>
      </div>
      <div class="split-box">
        <h3>Zero Overlap</h3>
        <p>Using <code>box-sizing: border-box</code> and <code>min-width: 0</code> prevents text or boxes from overlapping at any screen size.</p>
      </div>
    </section>
  </main>

  <footer class="footer">
    <p>Homework 2 Layout Redesign &bull; Verified at 320px, 768px, and 1200px</p>
  </footer>

</body>
</html>
