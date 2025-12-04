<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Manohar K — Portfolio</title>
  <style>
    :root{
      --bg:#0f1720; --card:#0b1220; --muted:#98a0a6; --accent:#0ea5ff; --glass: rgba(255,255,255,0.03);
      --text:#e6eef6; --card-alt:#0b1220;
    }
    [data-theme="light"]{ --bg:#f7fafc; --card:#ffffff; --muted:#6b7280; --accent:#0f62fe; --glass: rgba(0,0,0,0.03); --text:#0b1220; --card-alt:#fbfdff }

    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;color:var(--text);background:linear-gradient(180deg,var(--bg),var(--bg));}
    .container{max-width:1100px;margin:40px auto;padding:0 20px}

    header.site{background:var(--card);border-radius:10px;padding:36px 24px;text-align:center;box-shadow:0 6px 24px rgba(2,6,23,0.6)}
    header.site h1{margin:0;font-size:36px;letter-spacing:0.5px}
    header.site p{margin:8px 0 0;color:var(--muted)}
    .links{margin-top:14px}
    .links a{color:var(--accent);text-decoration:none;margin:0 8px;font-weight:600}

    nav.nav{display:flex;justify-content:space-between;align-items:center;margin:18px 0}
    .nav-left{display:flex;gap:12px;align-items:center}
    .nav-right{display:flex;gap:10px;align-items:center}
    .btn{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px 12px;border-radius:8px;color:var(--text);cursor:pointer}
    .btn.primary{background:var(--accent);color:#05233a;border:0}

    section.card{background:var(--card-alt);border-radius:12px;padding:22px;margin-top:18px;box-shadow:0 6px 18px rgba(2,6,23,0.55)}
    h2{margin:0 0 12px 0;border-left:4px solid var(--accent);padding-left:12px}
    p.lead{color:var(--muted);line-height:1.6}

    .skills{display:flex;flex-wrap:wrap;gap:10px}
    .pill{background:var(--glass);padding:8px 10px;border-radius:999px;color:var(--text);font-weight:600}

    .projects{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:16px;margin-top:12px}
    .proj{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.02));padding:14px;border-radius:10px}
    .proj h3{margin:0 0 8px}
    .tech{font-size:13px;color:var(--muted);margin-bottom:8px}
    .proj p{margin:0 0 10px;color:var(--text);line-height:1.5}
    .proj a{color:var(--accent);text-decoration:none;font-weight:700}

    footer{margin:32px 0 80px;text-align:center;color:var(--muted)}

    /* responsive */
    @media (max-width:720px){ header.site h1{font-size:28px} .nav-right{display:none} }

    /* subtle animations */
    .fade-up{opacity:0;transform:translateY(10px);animation:fadeUp .6s forwards}
    @keyframes fadeUp{to{opacity:1;transform:none}}
  </style>
</head>
<body>
  <div class="container">
    <nav class="nav fade-up" style="animation-delay:0s">
      <div class="nav-left">
        <strong style="letter-spacing:0.6px">Manohar K</strong>
        <span style="color:var(--muted);margin-left:8px">| ECE • IoT • VLSI</span>
      </div>
      <div class="nav-right">
        <button id="toggleTheme" class="btn">Toggle theme</button>
        <a class="btn" href="mailto:manoharmanohar2003@gmail.com">Email</a>
        <a class="btn" href="https://www.linkedin.com/in/manohar-k-9476a6309/" target="_blank">LinkedIn</a>
        <a class="btn" href="https://github.com/Manohar-eng" target="_blank">GitHub</a>
        <a class="btn primary" id="downloadResume" href="Resume.ATS.pdf" download>Download Resume</a>
      </div>
    </nav>

    <header class="site fade-up" style="animation-delay:0.05s">
      <h1>Manohar K</h1>
      <p>ECE Student | IoT Developer | Embedded &amp; VLSI Enthusiast</p>
      <div class="links">
        <a href="mailto:manoharmanohar2003@gmail.com">Email</a> |
        <a href="https://www.linkedin.com/in/manohar-k-9476a6309/" target="_blank">LinkedIn</a> |
        <a href="https://github.com/Manohar-eng" target="_blank">GitHub</a>
      </div>
    </header>

    <section class="card fade-up" style="animation-delay:0.1s">
      <h2>About Me</h2>
      <p class="lead">I am an Electronics and Communication Engineering student passionate about IoT systems, embedded design, and VLSI concepts. I enjoy building real-world hardware projects, creating smart system prototypes, and solving engineering challenges using sensors, microcontrollers, and digital design.</p>
    </section>

    <section class="card fade-up" style="animation-delay:0.15s">
      <h2>Skills</h2>
      <div style="margin-top:12px" class="skills">
        <span class="pill">C</span>
        <span class="pill">Python (Beginner)</span>
        <span class="pill">ESP32</span>
        <span class="pill">Arduino</span>
        <span class="pill">ThingSpeak</span>
        <span class="pill">Cadence Virtuoso</span>
        <span class="pill">Proteus</span>
        <span class="pill">MATLAB</span>
        <span class="pill">VLSI Design</span>
        <span class="pill">Embedded Systems</span>
      </div>
    </section>

    <section class="card fade-up" style="animation-delay:0.18s">
      <h2>Projects</h2>
      <div class="projects">

        <article class="proj">
          <h3>IoT-Based Disaster Management System</h3>
          <div class="tech">ESP32 • DHT11 • MQ-2 • Ultrasonic • ThingSpeak • SIM800L</div>
          <p>Designed a multi-hazard monitoring system using ESP32 and multiple sensors. Implemented ThingSpeak dashboard for real-time monitoring and automatic SMS/email alerts to authorities with sub-3s alerting for critical events.</p>
          <a href="https://github.com/Manohar-eng" target="_blank">GitHub Repo (coming soon)</a>
        </article>

        <article class="proj">
          <h3>IoT-Enabled Smart Energy Meter</h3>
          <div class="tech">ESP32 • Current Sensor • MQTT • ThingSpeak • Proteus</div>
          <p>Built an intelligent meter to measure energy usage, generate billing estimates, and monitor load in real-time; implemented theft-detection heuristics and cloud logging for analytics.</p>
          <a href="https://github.com/Manohar-eng" target="_blank">GitHub Repo (coming soon)</a>
        </article>

        <article class="proj">
          <h3>Vedic Multiplier (VLSI)</h3>
          <div class="tech">Verilog • FPGA • Cadence • Low-Power Design</div>
          <p>Implemented an optimized Vedic multiplier architecture suitable for low-power digital circuits, measured area and timing on FPGA testbench and produced layout-ready RTL.</p>
          <a href="https://github.com/Manohar-eng" target="_blank">GitHub Repo (coming soon)</a>
        </article>

        <article class="proj">
          <h3>Obstacle Avoiding Robot</h3>
          <div class="tech">Arduino • HC-SR04 • L298N • Servo</div>
          <p>Built an autonomous robot with servo-assisted scanning and dynamic path correction that successfully navigates obstacle-rich environments using ultrasonic detection logic.</p>
          <a href="https://github.com/Manohar-eng" target="_blank">GitHub Repo (coming soon)</a>
        </article>

      </div>
    </section>

    <section class="card fade-up" style="animation-delay:0.22s">
      <h2>Achievements</h2>
      <ul style="color:var(--muted);line-height:1.7;margin:8px 0 0 18px">
        <li>Winner — Patent Ideathon Competition (sponsored for patent registration)</li>
        <li>PCB Design &amp; Fabrication Certification</li>
        <li>Super Star Students — FSB Award</li>
      </ul>
    </section>

    <section class="card fade-up" style="animation-delay:0.26s">
      <h2>Contact</h2>
      <p style="color:var(--muted)">Email directly: <a href="mailto:manoharmanohar2003@gmail.com" style="color:var(--accent)">manoharmanohar2003@gmail.com</a></p>
      <p style="color:var(--muted)">Or open an issue on GitHub for project collaboration.</p>
    </section>

    <footer>
      © 2025 Manohar K — Built with ❤️ • <a href="https://github.com/Manohar-eng/manohar-portfolio" target="_blank" style="color:var(--accent)">Source on GitHub</a>
    </footer>
  </div>

  <script>
    // Theme toggle with persistence
    const root = document.documentElement;
    const stored = localStorage.getItem('theme');
    if(stored) document.documentElement.setAttribute('data-theme', stored);

    document.getElementById('toggleTheme').addEventListener('click', ()=>{
      const cur = document.documentElement.getAttribute('data-theme');
      const next = cur === 'light' ? '' : 'light';
      if(next) document.documentElement.setAttribute('data-theme','light'); else document.documentElement.removeAttribute('data-theme');
      localStorage.setItem('theme', next);
    });

    // small fade-in trigger
    document.querySelectorAll('.fade-up').forEach((el,i)=>{ el.style.animationDelay = (0.05 + i*0.05)+'s'; el.classList.add('fade-up'); });
  </script>
</body>
</html>
