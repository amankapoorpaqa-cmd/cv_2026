[index.html](https://github.com/user-attachments/files/26034070/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aman Kapoor — Pharmaceutical Scientist & Assistant Professor</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Playfair+Display:wght@700;800&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.4.0/css/all.min.css">
<style>
  :root {
    --primary: #0f4c81;
    --secondary: #1a73e8;
    --accent: #00b4d8;
    --gold: #f4a261;
    --green: #2ec4b6;
    --light-bg: #f0f4f8;
    --card-bg: #ffffff;
    --text: #1e293b;
    --text-muted: #64748b;
    --border: #e2e8f0;
    --gradient1: linear-gradient(135deg, #0f4c81 0%, #1a73e8 50%, #00b4d8 100%);
    --gradient2: linear-gradient(135deg, #0f4c81 0%, #2ec4b6 100%);
    --shadow: 0 10px 40px rgba(15,76,129,0.12);
    --shadow-hover: 0 20px 60px rgba(15,76,129,0.2);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Inter', sans-serif;
    background: var(--light-bg);
    color: var(--text);
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* ===== SCROLL PROGRESS BAR ===== */
  #progress-bar {
    position: fixed; top: 0; left: 0; height: 4px;
    background: var(--gradient1);
    z-index: 9999; width: 0%; transition: width 0.1s;
    border-radius: 0 4px 4px 0;
  }

  /* ===== NAVIGATION ===== */
  nav {
    position: fixed; top: 4px; left: 0; right: 0;
    background: rgba(255,255,255,0.92);
    backdrop-filter: blur(20px);
    z-index: 1000;
    padding: 0 2rem;
    border-bottom: 1px solid rgba(15,76,129,0.08);
    box-shadow: 0 4px 20px rgba(15,76,129,0.08);
  }

  .nav-inner {
    max-width: 1200px; margin: 0 auto;
    display: flex; align-items: center; justify-content: space-between;
    height: 60px;
  }

  .nav-logo {
    font-weight: 800; font-size: 1.1rem;
    background: var(--gradient1);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .nav-links {
    display: flex; gap: 0.25rem; list-style: none;
  }

  .nav-links a {
    text-decoration: none; color: var(--text-muted);
    font-size: 0.82rem; font-weight: 500;
    padding: 0.4rem 0.75rem; border-radius: 6px;
    transition: all 0.2s;
  }

  .nav-links a:hover, .nav-links a.active {
    background: rgba(15,76,129,0.08);
    color: var(--primary);
  }

  .hamburger {
    display: none; cursor: pointer;
    flex-direction: column; gap: 4px;
  }
  .hamburger span {
    width: 22px; height: 2px;
    background: var(--primary); border-radius: 2px;
    transition: all 0.3s;
  }

  /* ===== HERO ===== */
  #hero {
    min-height: 100vh;
    background: var(--gradient1);
    display: flex; align-items: center; justify-content: center;
    text-align: center;
    position: relative;
    overflow: hidden;
    padding: 100px 2rem 60px;
  }

  /* Animated particles */
  #hero::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; bottom: 0;
    background-image: 
      radial-gradient(circle at 20% 20%, rgba(255,255,255,0.07) 0%, transparent 50%),
      radial-gradient(circle at 80% 80%, rgba(0,180,216,0.15) 0%, transparent 50%),
      radial-gradient(circle at 50% 50%, rgba(26,115,232,0.1) 0%, transparent 60%);
    animation: bgPulse 8s ease-in-out infinite alternate;
  }

  @keyframes bgPulse {
    0% { opacity: 0.5; transform: scale(1); }
    100% { opacity: 1; transform: scale(1.05); }
  }

  .hero-content { position: relative; z-index: 1; max-width: 800px; }

  .hero-badge {
    display: inline-block;
    background: rgba(255,255,255,0.15);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255,255,255,0.3);
    color: white;
    padding: 0.5rem 1.25rem;
    border-radius: 50px;
    font-size: 0.82rem;
    font-weight: 600;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    margin-bottom: 1.5rem;
    animation: fadeDown 0.8s ease;
  }

  .hero-avatar {
    width: 130px; height: 130px;
    background: rgba(255,255,255,0.2);
    border: 4px solid rgba(255,255,255,0.5);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 3.5rem; color: white;
    margin: 0 auto 1.5rem;
    animation: fadeDown 0.6s ease;
    box-shadow: 0 0 0 8px rgba(255,255,255,0.1);
  }

  h1.hero-name {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2.2rem, 5vw, 3.8rem);
    color: white;
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 0.75rem;
    animation: fadeDown 0.9s ease;
  }

  .hero-title {
    font-size: 1.1rem; color: rgba(255,255,255,0.85);
    font-weight: 400; margin-bottom: 1.5rem;
    animation: fadeDown 1s ease;
  }

  .hero-tags {
    display: flex; flex-wrap: wrap; gap: 0.6rem;
    justify-content: center; margin-bottom: 2rem;
    animation: fadeDown 1.1s ease;
  }

  .hero-tag {
    background: rgba(255,255,255,0.15);
    backdrop-filter: blur(6px);
    border: 1px solid rgba(255,255,255,0.25);
    color: white; padding: 0.35rem 0.9rem;
    border-radius: 50px; font-size: 0.8rem; font-weight: 500;
  }

  .hero-cta {
    display: flex; gap: 1rem; justify-content: center;
    flex-wrap: wrap; animation: fadeDown 1.2s ease;
  }

  .btn {
    padding: 0.75rem 1.75rem;
    border-radius: 50px; font-weight: 600;
    font-size: 0.9rem; cursor: pointer;
    text-decoration: none;
    transition: all 0.3s;
    display: inline-flex; align-items: center; gap: 0.5rem;
    border: none;
  }

  .btn-white {
    background: white; color: var(--primary);
    box-shadow: 0 8px 25px rgba(0,0,0,0.15);
  }
  .btn-white:hover {
    transform: translateY(-3px);
    box-shadow: 0 15px 35px rgba(0,0,0,0.25);
  }

  .btn-outline {
    background: transparent;
    border: 2px solid rgba(255,255,255,0.6);
    color: white;
  }
  .btn-outline:hover {
    background: rgba(255,255,255,0.15);
    transform: translateY(-3px);
  }

  /* ===== STATS BAR ===== */
  #stats {
    background: white;
    box-shadow: var(--shadow);
    position: relative; z-index: 10;
  }

  .stats-inner {
    max-width: 1200px; margin: 0 auto;
    display: grid; grid-template-columns: repeat(4, 1fr);
    padding: 0;
  }

  .stat-item {
    padding: 2rem 1rem;
    text-align: center;
    border-right: 1px solid var(--border);
    position: relative;
    overflow: hidden;
  }

  .stat-item:last-child { border-right: none; }

  .stat-item::after {
    content: '';
    position: absolute; bottom: 0; left: 50%; transform: translateX(-50%);
    width: 0; height: 3px;
    background: var(--gradient1);
    border-radius: 3px 3px 0 0;
    transition: width 0.4s ease;
  }

  .stat-item:hover::after { width: 70%; }

  .stat-num {
    font-size: 2.5rem; font-weight: 900;
    background: var(--gradient1);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    display: block; line-height: 1;
  }

  .stat-label {
    font-size: 0.82rem; color: var(--text-muted);
    font-weight: 500; margin-top: 0.4rem; text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .stat-icon {
    font-size: 1.4rem; color: var(--accent);
    margin-bottom: 0.5rem;
  }

  /* ===== SECTION STYLES ===== */
  section { padding: 5rem 2rem; }

  .container { max-width: 1200px; margin: 0 auto; }

  .section-header {
    text-align: center; margin-bottom: 3.5rem;
  }

  .section-tag {
    display: inline-block;
    background: rgba(15,76,129,0.08);
    color: var(--secondary);
    padding: 0.35rem 1rem; border-radius: 50px;
    font-size: 0.75rem; font-weight: 700;
    letter-spacing: 1.5px; text-transform: uppercase;
    margin-bottom: 0.75rem;
  }

  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.8rem, 3vw, 2.5rem);
    color: var(--text); font-weight: 700;
    margin-bottom: 0.75rem;
  }

  .section-divider {
    width: 60px; height: 4px;
    background: var(--gradient1);
    border-radius: 4px; margin: 0.75rem auto;
  }

  .section-sub {
    color: var(--text-muted); font-size: 1rem;
    max-width: 500px; margin: 0 auto;
  }

  /* ===== ABOUT ===== */
  #about { background: white; }

  .about-grid {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 4rem; align-items: center;
  }

  .about-text h3 {
    font-size: 1.5rem; font-weight: 700;
    color: var(--primary); margin-bottom: 1rem;
  }

  .about-text p {
    color: var(--text-muted); line-height: 1.8;
    margin-bottom: 1rem;
  }

  .about-highlight {
    background: var(--light-bg);
    border-left: 4px solid var(--secondary);
    padding: 1rem 1.25rem;
    border-radius: 0 8px 8px 0;
    font-style: italic;
    color: var(--text); margin: 1.5rem 0;
  }

  .about-info-grid {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .info-card {
    background: var(--light-bg);
    border-radius: 12px; padding: 1rem;
    display: flex; align-items: center; gap: 0.75rem;
    transition: all 0.3s;
  }

  .info-card:hover {
    background: rgba(15,76,129,0.06);
    transform: translateY(-2px);
  }

  .info-icon {
    width: 36px; height: 36px;
    background: var(--gradient1);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    color: white; font-size: 0.85rem; flex-shrink: 0;
  }

  .info-label { font-size: 0.7rem; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.5px; }
  .info-value { font-size: 0.88rem; font-weight: 600; color: var(--text); }

  /* ===== EXPERIENCE TIMELINE ===== */
  #experience { background: var(--light-bg); }

  .timeline { position: relative; padding-left: 2rem; }

  .timeline::before {
    content: '';
    position: absolute; left: 0; top: 0; bottom: 0;
    width: 3px;
    background: linear-gradient(to bottom, var(--primary), var(--accent), var(--green));
    border-radius: 3px;
  }

  .timeline-item {
    position: relative; margin-bottom: 2.5rem;
    padding-left: 2.5rem; padding-bottom: 0.5rem;
  }

  .timeline-dot {
    position: absolute; left: -2.75rem; top: 0.3rem;
    width: 20px; height: 20px;
    background: var(--gradient1);
    border-radius: 50%;
    border: 4px solid white;
    box-shadow: 0 0 0 3px var(--secondary);
  }

  .timeline-card {
    background: white;
    border-radius: 16px;
    padding: 1.75rem;
    box-shadow: var(--shadow);
    transition: all 0.3s;
    border: 1px solid transparent;
  }

  .timeline-card:hover {
    transform: translateY(-4px);
    box-shadow: var(--shadow-hover);
    border-color: rgba(15,76,129,0.1);
  }

  .timeline-header {
    display: flex; justify-content: space-between;
    align-items: flex-start; flex-wrap: wrap; gap: 0.5rem;
    margin-bottom: 0.75rem;
  }

  .timeline-role {
    font-size: 1.1rem; font-weight: 700; color: var(--primary);
  }

  .timeline-duration {
    background: rgba(15,76,129,0.08);
    color: var(--secondary);
    padding: 0.25rem 0.75rem;
    border-radius: 50px; font-size: 0.78rem; font-weight: 600;
  }

  .timeline-org {
    font-size: 0.95rem; color: var(--text); font-weight: 500;
    margin-bottom: 0.25rem;
  }

  .timeline-loc {
    font-size: 0.82rem; color: var(--text-muted);
    margin-bottom: 1rem;
  }

  .timeline-desc { color: var(--text-muted); font-size: 0.9rem; line-height: 1.7; }

  .tech-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 1rem; }

  .tech-tag {
    background: rgba(15,76,129,0.07);
    color: var(--primary);
    padding: 0.25rem 0.7rem;
    border-radius: 50px; font-size: 0.75rem; font-weight: 500;
    border: 1px solid rgba(15,76,129,0.15);
  }

  /* ===== EDUCATION ===== */
  #education { background: white; }

  .edu-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
  }

  .edu-card {
    background: var(--light-bg);
    border-radius: 16px; padding: 1.75rem;
    position: relative; overflow: hidden;
    transition: all 0.3s;
    border: 2px solid transparent;
  }

  .edu-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0;
    height: 4px;
    background: var(--gradient1);
  }

  .edu-card:hover {
    transform: translateY(-6px);
    box-shadow: var(--shadow-hover);
    border-color: rgba(15,76,129,0.1);
    background: white;
  }

  .edu-icon {
    width: 50px; height: 50px;
    background: var(--gradient1);
    border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    color: white; font-size: 1.3rem; margin-bottom: 1rem;
  }

  .edu-degree {
    font-size: 1rem; font-weight: 700;
    color: var(--primary); margin-bottom: 0.25rem;
  }

  .edu-school {
    font-size: 0.85rem; color: var(--text); margin-bottom: 0.75rem;
  }

  .edu-meta {
    display: flex; justify-content: space-between;
    align-items: center; flex-wrap: wrap; gap: 0.5rem;
    margin-top: 0.75rem; padding-top: 0.75rem;
    border-top: 1px solid var(--border);
  }

  .edu-grade {
    font-size: 0.82rem; font-weight: 700;
    color: var(--green);
  }

  .edu-year {
    font-size: 0.78rem; color: var(--text-muted);
  }

  .edu-badge {
    display: inline-block;
    padding: 0.2rem 0.6rem;
    border-radius: 50px;
    font-size: 0.72rem; font-weight: 700;
    text-transform: uppercase;
  }

  .badge-pursuing { background: rgba(244,162,97,0.15); color: var(--gold); }
  .badge-rank { background: rgba(46,196,182,0.15); color: var(--green); }
  .badge-complete { background: rgba(15,76,129,0.1); color: var(--primary); }

  /* ===== SKILLS ===== */
  #skills { background: var(--light-bg); }

  .skills-layout {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 3rem;
  }

  .skill-group h3 {
    font-size: 1.1rem; font-weight: 700;
    color: var(--primary); margin-bottom: 1.5rem;
    display: flex; align-items: center; gap: 0.6rem;
  }

  .skill-item { margin-bottom: 1.25rem; }

  .skill-info {
    display: flex; justify-content: space-between;
    margin-bottom: 0.4rem;
  }

  .skill-name { font-size: 0.88rem; font-weight: 500; color: var(--text); }
  .skill-pct { font-size: 0.82rem; font-weight: 700; color: var(--secondary); }

  .skill-bar-bg {
    height: 8px; background: #e2e8f0;
    border-radius: 8px; overflow: hidden;
  }

  .skill-bar-fill {
    height: 100%; border-radius: 8px;
    background: var(--gradient1);
    width: 0%; transition: width 1.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  }

  /* ===== PUBLICATIONS ===== */
  #publications { background: white; }

  .pub-list { display: flex; flex-direction: column; gap: 1rem; }

  .pub-card {
    background: var(--light-bg);
    border-radius: 12px; padding: 1.5rem;
    display: flex; gap: 1.25rem;
    transition: all 0.3s;
    border: 1px solid transparent;
  }

  .pub-card:hover {
    background: white;
    box-shadow: var(--shadow);
    border-color: rgba(15,76,129,0.1);
    transform: translateX(6px);
  }

  .pub-num {
    width: 40px; height: 40px; flex-shrink: 0;
    background: var(--gradient1);
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    color: white; font-weight: 700; font-size: 0.9rem;
  }

  .pub-title { font-size: 0.92rem; font-weight: 600; color: var(--text); margin-bottom: 0.25rem; }
  .pub-year { font-size: 0.78rem; color: var(--text-muted); }

  /* ===== PATENTS ===== */
  #patents { background: var(--light-bg); }

  .patents-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
  }

  .patent-card {
    background: white;
    border-radius: 16px; padding: 1.75rem;
    box-shadow: var(--shadow);
    transition: all 0.3s;
    position: relative; overflow: hidden;
    border: 2px solid transparent;
  }

  .patent-card::after {
    content: '';
    position: absolute; top: -30px; right: -30px;
    width: 100px; height: 100px;
    border-radius: 50%;
    opacity: 0.06;
    transition: all 0.4s;
  }

  .patent-card.patent-type::after { background: var(--gold); }
  .patent-card.copyright-type::after { background: var(--green); }

  .patent-card:hover {
    transform: translateY(-6px);
    box-shadow: var(--shadow-hover);
  }

  .patent-card:hover::after { width: 150px; height: 150px; opacity: 0.1; }

  .patent-type-badge {
    display: inline-flex; align-items: center; gap: 0.4rem;
    padding: 0.3rem 0.8rem; border-radius: 50px;
    font-size: 0.75rem; font-weight: 700;
    text-transform: uppercase; margin-bottom: 1rem;
  }

  .patent-badge { background: rgba(244,162,97,0.15); color: #d4850a; }
  .copyright-badge { background: rgba(46,196,182,0.12); color: var(--green); }

  .patent-title {
    font-size: 0.92rem; font-weight: 700;
    color: var(--text); margin-bottom: 0.5rem; line-height: 1.4;
  }

  .patent-num {
    font-size: 0.8rem; color: var(--text-muted);
    font-family: monospace; margin-bottom: 0.75rem;
  }

  .patent-status {
    display: inline-block; padding: 0.2rem 0.6rem;
    border-radius: 50px; font-size: 0.72rem; font-weight: 700;
  }

  .status-granted { background: rgba(46,196,182,0.12); color: var(--green); }
  .status-process { background: rgba(244,162,97,0.15); color: var(--gold); }

  /* ===== ACHIEVEMENTS ===== */
  #achievements { background: white; }

  .achiev-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 1.5rem; margin-bottom: 3rem;
  }

  .achiev-card {
    background: var(--light-bg);
    border-radius: 16px; padding: 2rem 1rem;
    text-align: center; transition: all 0.3s;
    cursor: default; position: relative; overflow: hidden;
  }

  .achiev-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; bottom: 0;
    background: var(--gradient1);
    opacity: 0; transition: opacity 0.3s;
    border-radius: 16px;
  }

  .achiev-card:hover::before { opacity: 1; }

  .achiev-card:hover .achiev-num,
  .achiev-card:hover .achiev-label,
  .achiev-card:hover .achiev-icon { color: white; -webkit-text-fill-color: white; }

  .achiev-icon {
    font-size: 2rem; color: var(--secondary);
    margin-bottom: 0.75rem; position: relative; z-index: 1;
    transition: color 0.3s;
  }

  .achiev-num {
    font-size: 2.5rem; font-weight: 900;
    background: var(--gradient1);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    display: block; line-height: 1;
    position: relative; z-index: 1;
    transition: all 0.3s;
  }

  .achiev-label {
    font-size: 0.8rem; color: var(--text-muted);
    font-weight: 500; margin-top: 0.4rem;
    text-transform: uppercase; letter-spacing: 0.5px;
    position: relative; z-index: 1; transition: color 0.3s;
  }

  /* ===== WORKSHOPS TABLE ===== */
  #workshops { background: var(--light-bg); }

  .workshop-table-wrap { overflow-x: auto; border-radius: 16px; box-shadow: var(--shadow); }

  .workshop-table {
    width: 100%; border-collapse: collapse;
    background: white; border-radius: 16px; overflow: hidden;
  }

  .workshop-table thead {
    background: var(--gradient1);
  }

  .workshop-table th {
    padding: 1rem 1.25rem; color: white;
    font-weight: 600; font-size: 0.85rem;
    text-align: left; letter-spacing: 0.5px;
    white-space: nowrap;
  }

  .workshop-table td {
    padding: 0.9rem 1.25rem;
    font-size: 0.85rem; border-bottom: 1px solid var(--border);
    color: var(--text);
  }

  .workshop-table tr:last-child td { border-bottom: none; }

  .workshop-table tr:hover td { background: rgba(15,76,129,0.03); }

  .mode-badge {
    padding: 0.2rem 0.7rem; border-radius: 50px;
    font-size: 0.72rem; font-weight: 700;
  }
  .mode-online { background: rgba(46,196,182,0.12); color: var(--green); }
  .mode-offline { background: rgba(15,76,129,0.08); color: var(--primary); }

  /* ===== CONTACT ===== */
  #contact {
    background: var(--gradient1);
    text-align: center;
  }

  #contact .section-tag {
    background: rgba(255,255,255,0.15);
    color: white;
  }

  #contact .section-title { color: white; }

  .contact-desc {
    color: rgba(255,255,255,0.8); margin-bottom: 2.5rem;
    font-size: 1rem;
  }

  .contact-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.5rem; margin-bottom: 3rem;
  }

  .contact-card {
    background: rgba(255,255,255,0.12);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255,255,255,0.2);
    border-radius: 16px; padding: 1.75rem;
    transition: all 0.3s;
    text-decoration: none;
  }

  .contact-card:hover {
    background: rgba(255,255,255,0.2);
    transform: translateY(-4px);
  }

  .contact-card-icon {
    font-size: 2rem; color: white; margin-bottom: 0.75rem;
  }

  .contact-card-label {
    font-size: 0.75rem; color: rgba(255,255,255,0.7);
    text-transform: uppercase; letter-spacing: 1px; margin-bottom: 0.25rem;
  }

  .contact-card-val {
    color: white; font-weight: 600; font-size: 0.9rem;
  }

  /* ===== FOOTER ===== */
  footer {
    background: var(--text); color: rgba(255,255,255,0.5);
    text-align: center; padding: 1.5rem;
    font-size: 0.82rem;
  }

  footer span { color: rgba(255,255,255,0.8); font-weight: 600; }

  /* ===== BACK TO TOP ===== */
  #back-top {
    position: fixed; bottom: 2rem; right: 2rem;
    width: 46px; height: 46px;
    background: var(--gradient1);
    color: white; border: none; border-radius: 50%;
    cursor: pointer; font-size: 1rem;
    box-shadow: 0 8px 20px rgba(15,76,129,0.3);
    display: none; align-items: center; justify-content: center;
    transition: all 0.3s; z-index: 999;
  }

  #back-top:hover { transform: translateY(-4px); }

  /* ===== ANIMATIONS ===== */
  @keyframes fadeDown {
    from { opacity: 0; transform: translateY(-20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .reveal {
    opacity: 0; transform: translateY(30px);
    transition: all 0.7s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  }

  .reveal.visible {
    opacity: 1; transform: translateY(0);
  }

  /* ===== MOBILE ===== */
  @media (max-width: 768px) {
    .nav-links { display: none; flex-direction: column; position: absolute; top: 64px; left: 0; right: 0; background: white; padding: 1rem; box-shadow: 0 10px 30px rgba(0,0,0,0.1); }
    .nav-links.open { display: flex; }
    .hamburger { display: flex; }

    .stats-inner { grid-template-columns: repeat(2, 1fr); }
    .stat-item:nth-child(2) { border-right: none; }

    .about-grid { grid-template-columns: 1fr; gap: 2rem; }

    .skills-layout { grid-template-columns: 1fr; }

    .hero-cta { flex-direction: column; align-items: center; }
  }

  @media (max-width: 480px) {
    section { padding: 3rem 1rem; }
    .about-info-grid { grid-template-columns: 1fr; }
    .stats-inner { grid-template-columns: repeat(2, 1fr); }
  }
</style>
</head>
<body>

<!-- Progress Bar -->
<div id="progress-bar"></div>

<!-- Navigation -->
<nav>
  <div class="nav-inner">
    <div class="nav-logo">AK</div>
    <ul class="nav-links" id="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#education">Education</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#publications">Publications</a></li>
      <li><a href="#patents">Patents</a></li>
      <li><a href="#achievements">Achievements</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <div class="hamburger" id="hamburger" onclick="toggleMenu()">
      <span></span><span></span><span></span>
    </div>
  </div>
</nav>

<!-- Hero -->
<section id="hero">
  <div class="hero-content">
    <div class="hero-badge">🔬 Pharmaceutical Scientist</div>
    <div class="hero-avatar"><i class="fas fa-user-graduate"></i></div>
    <h1 class="hero-name">Aman Kapoor</h1>
    <p class="hero-title">M.Pharm (PA&QA) · Ph.D Candidate · Assistant Professor · Inventor</p>
    <div class="hero-tags">
      <span class="hero-tag">🏛️ Pharmaceutical Analysis</span>
      <span class="hero-tag">⚗️ Quality Assurance</span>
      <span class="hero-tag">🧬 Drug Discovery</span>
      <span class="hero-tag">🤖 AI in Pharma</span>
      <span class="hero-tag">📚 Academia</span>
      <span class="hero-tag">📜 3 Patents</span>
    </div>
    <div class="hero-cta">
      <a href="#experience" class="btn btn-white"><i class="fas fa-briefcase"></i> View Experience</a>
      <a href="#contact" class="btn btn-outline"><i class="fas fa-envelope"></i> Get In Touch</a>
    </div>
  </div>
</section>

<!-- Stats -->
<div id="stats">
  <div class="stats-inner">
    <div class="stat-item">
      <div class="stat-icon"><i class="fas fa-clock"></i></div>
      <span class="stat-num counter" data-target="5">0</span>+
      <div class="stat-label">Years Experience</div>
    </div>
    <div class="stat-item">
      <div class="stat-icon"><i class="fas fa-file-alt"></i></div>
      <span class="stat-num counter" data-target="7">0</span>
      <div class="stat-label">Papers Published</div>
    </div>
    <div class="stat-item">
      <div class="stat-icon"><i class="fas fa-certificate"></i></div>
      <span class="stat-num counter" data-target="3">0</span>
      <div class="stat-label">Patents Filed</div>
    </div>
    <div class="stat-item">
      <div class="stat-icon"><i class="fas fa-globe"></i></div>
      <span class="stat-num counter" data-target="63">0</span>+
      <div class="stat-label">Conferences</div>
    </div>
  </div>
</div>

<!-- About -->
<section id="about">
  <div class="container">
    <div class="section-header reveal">
      <div class="section-tag">Who I Am</div>
      <h2 class="section-title">About Me</h2>
      <div class="section-divider"></div>
    </div>
    <div class="about-grid">
      <div class="about-text reveal">
        <h3>Pharmaceutical Analyst & Educator</h3>
        <p>
          I am an experienced pharmaceutical professional with over <strong>5 years</strong> in academia and research. 
          With a strong foundation in <strong>Pharmaceutical Analysis and Quality Assurance</strong>, 
          I combine analytical expertise with a passion for education and innovation.
        </p>
        <div class="about-highlight">
          "Dedicated to advancing pharmaceutical sciences through rigorous research, innovative drug analysis technologies, and inspiring the next generation of pharmaceutical professionals."
        </div>
        <p>
          Currently pursuing my Ph.D in Pharmaceutical Sciences while serving as an 
          <strong>Assistant Professor</strong> at Prabha Harjilal College of Pharmacy & Paraclinical Sciences, Jammu.
          I have filed <strong>3 patents</strong> and hold <strong>2 copyrights</strong> for novel AI-powered drug analysis devices.
        </p>
      </div>
      <div class="about-info-grid reveal">
        <div class="info-card">
          <div class="info-icon"><i class="fas fa-birthday-cake"></i></div>
          <div>
            <div class="info-label">Date of Birth</div>
            <div class="info-value">21st Jan 1995</div>
          </div>
        </div>
        <div class="info-card">
          <div class="info-icon"><i class="fas fa-flag"></i></div>
          <div>
            <div class="info-label">Nationality</div>
            <div class="info-value">Indian</div>
          </div>
        </div>
        <div class="info-card">
          <div class="info-icon"><i class="fas fa-language"></i></div>
          <div>
            <div class="info-label">Languages</div>
            <div class="info-value">English, Hindi, Punjabi</div>
          </div>
        </div>
        <div class="info-card">
          <div class="info-icon"><i class="fas fa-map-marker-alt"></i></div>
          <div>
            <div class="info-label">Location</div>
            <div class="info-value">Jammu – 181201</div>
          </div>
        </div>
        <div class="info-card">
          <div class="info-icon"><i class="fas fa-user"></i></div>
          <div>
            <div class="info-label">Father</div>
            <div class="info-value">Mr. Manmohan Kapoor</div>
          </div>
        </div>
        <div class="info-card">
          <div class="info-icon"><i class="fas fa-heart"></i></div>
          <div>
            <div class="info-label">Mother</div>
            <div class="info-value">Mrs. Bharti Kapoor</div>
          </div>
        </div>
        <div class="info-card" style="grid-column: span 2;">
          <div class="info-icon"><i class="fas fa-home"></i></div>
          <div>
            <div class="info-label">Address</div>
            <div class="info-value">Lane No. 13, Kabir Colony, Poonch House, Talab Tillo, Jammu</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Experience -->
<section id="experience">
  <div class="container">
    <div class="section-header reveal">
      <div class="section-tag">Career Journey</div>
      <h2 class="section-title">Work Experience</h2>
      <div class="section-divider"></div>
      <p class="section-sub">5+ years of academic excellence in pharmaceutical education</p>
    </div>
    <div class="timeline">

      <div class="timeline-item reveal">
        <div class="timeline-dot"></div>
        <div class="timeline-card">
          <div class="timeline-header">
            <div class="timeline-role">Assistant Professor</div>
            <div class="timeline-duration">Aug 2025 – Present</div>
          </div>
          <div class="timeline-org">🏥 Prabha Harjilal College Of Pharmacy & Paraclinical Sciences</div>
          <div class="timeline-loc"><i class="fas fa-map-marker-alt"></i> Jammu, J&K</div>
          <p class="timeline-desc">
            Currently serving as Assistant Professor — teaching pharmaceutical analysis, quality control, and conducting advanced research in AI-powered drug discovery and molecular screening technologies. 
            Managing lab operations, PCI compliance, and student mentorship.
          </p>
          <div class="tech-tags">
            <span class="tech-tag">Pharmaceutical Analysis</span>
            <span class="tech-tag">Quality Control</span>
            <span class="tech-tag">AI Drug Discovery</span>
            <span class="tech-tag">Student Mentorship</span>
            <span class="tech-tag">PCI Compliance</span>
          </div>
        </div>
      </div>

      <div class="timeline-item reveal">
        <div class="timeline-dot"></div>
        <div class="timeline-card">
          <div class="timeline-header">
            <div class="timeline-role">Assistant Professor</div>
            <div class="timeline-duration">Feb 2022 – Aug 2025 · 3.5 Yrs</div>
          </div>
          <div class="timeline-org">🏥 SVS Pharmacy College</div>
          <div class="timeline-loc"><i class="fas fa-map-marker-alt"></i> Rajouri, J&K</div>
          <p class="timeline-desc">
            Delivered lectures in Pharmaceutical Chemistry and Analysis. Developed and validated analytical methods, supervised student research projects, and contributed to regulatory documentation and lab infrastructure setup.
          </p>
          <div class="tech-tags">
            <span class="tech-tag">RP-HPLC</span>
            <span class="tech-tag">UV-Visible Spectrophotometry</span>
            <span class="tech-tag">Method Validation</span>
            <span class="tech-tag">FT-IR</span>
            <span class="tech-tag">Research Supervision</span>
          </div>
        </div>
      </div>

      <div class="timeline-item reveal">
        <div class="timeline-dot"></div>
        <div class="timeline-card">
          <div class="timeline-header">
            <div class="timeline-role">Lecturer</div>
            <div class="timeline-duration">Jun 2020 – Jan 2022 · 1.7 Yrs</div>
          </div>
          <div class="timeline-org">🏥 SVS Paramedical College</div>
          <div class="timeline-loc"><i class="fas fa-map-marker-alt"></i> Rajouri, J&K</div>
          <p class="timeline-desc">
            Began professional academic career teaching pharmaceutical sciences fundamentals. Introduced students to analytical instrumentation, laboratory safety, and pharmaceutical quality standards.
          </p>
          <div class="tech-tags">
            <span class="tech-tag">Pharmaceutical Sciences</span>
            <span class="tech-tag">Lab Training</span>
            <span class="tech-tag">Quality Standards</span>
            <span class="tech-tag">Instrumentation</span>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- Education -->
<section id="education">
  <div class="container">
    <div class="section-header reveal">
      <div class="section-tag">Academic Background</div>
      <h2 class="section-title">Education</h2>
      <div class="section-divider"></div>
    </div>
    <div class="edu-grid">

      <div class="edu-card reveal">
        <div class="edu-icon"><i class="fas fa-flask"></i></div>
        <div class="edu-degree">Ph.D (Pharmaceutical Sciences)</div>
        <div class="edu-school">Desh Bhagat University, Punjab</div>
        <span class="edu-badge badge-pursuing">Currently Pursuing</span>
        <div class="edu-meta">
          <div class="edu-grade">Research Scholar</div>
          <div class="edu-year">2022 – Present</div>
        </div>
      </div>

      <div class="edu-card reveal">
        <div class="edu-icon"><i class="fas fa-microscope"></i></div>
        <div class="edu-degree">M.Pharmacy (PA&QA)</div>
        <div class="edu-school">Himachal Pradesh Technical University (H.P.T.U)</div>
        <span class="edu-badge badge-rank">🥉 3rd University Rank</span>
        <div class="edu-meta">
          <div class="edu-grade">8.55 CGPA</div>
          <div class="edu-year">2018 – 2020</div>
        </div>
      </div>

      <div class="edu-card reveal">
        <div class="edu-icon"><i class="fas fa-pills"></i></div>
        <div class="edu-degree">B.Pharmacy</div>
        <div class="edu-school">Himachal Pradesh Technical University (H.P.T.U)</div>
        <span class="edu-badge badge-complete">Completed</span>
        <div class="edu-meta">
          <div class="edu-grade">69.2%</div>
          <div class="edu-year">2014 – 2018</div>
        </div>
      </div>

      <div class="edu-card reveal">
        <div class="edu-icon"><i class="fas fa-graduation-cap"></i></div>
        <div class="edu-degree">12th Standard (CBSE)</div>
        <div class="edu-school">Jawahar Navodaya Vidyalaya (JNV), Doda</div>
        <span class="edu-badge badge-complete">Completed</span>
        <div class="edu-meta">
          <div class="edu-grade">65.8%</div>
          <div class="edu-year">2013</div>
        </div>
      </div>

      <div class="edu-card reveal">
        <div class="edu-icon"><i class="fas fa-book"></i></div>
        <div class="edu-degree">10th Standard (CBSE)</div>
        <div class="edu-school">Jawahar Navodaya Vidyalaya (JNV), Doda</div>
        <span class="edu-badge badge-complete">Completed</span>
        <div class="edu-meta">
          <div class="edu-grade">8.4 CGPA</div>
          <div class="edu-year">2011</div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- Skills -->
<section id="skills">
  <div class="container">
    <div class="section-header reveal">
      <div class="section-tag">Expertise</div>
      <h2 class="section-title">Skills & Instruments</h2>
      <div class="section-divider"></div>
    </div>
    <div class="skills-layout">

      <div class="skill-group reveal">
        <h3><i class="fas fa-microscope"></i> Analytical Instruments</h3>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">RP-HPLC</span><span class="skill-pct">95%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="95"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">UV-Visible Spectrophotometer</span><span class="skill-pct">95%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="95"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">FT-IR Spectroscopy</span><span class="skill-pct">88%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="88"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">Dissolution Apparatus</span><span class="skill-pct">90%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="90"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">Friability / Disintegration</span><span class="skill-pct">92%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="92"></div></div>
        </div>
      </div>

      <div class="skill-group reveal">
        <h3><i class="fas fa-brain"></i> Research & Professional Skills</h3>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">Analytical Method Development</span><span class="skill-pct">93%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="93"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">Method Validation</span><span class="skill-pct">92%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="92"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">Regulatory Documentation</span><span class="skill-pct">85%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="85"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">AI in Drug Discovery</span><span class="skill-pct">80%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="80"></div></div>
        </div>
        <div class="skill-item">
          <div class="skill-info"><span class="skill-name">Academic Teaching</span><span class="skill-pct">95%</span></div>
          <div class="skill-bar-bg"><div class="skill-bar-fill" data-width="95"></div></div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- Publications -->
<section id="publications">
  <div class="container">
    <div class="section-header reveal">
      <div class="section-tag">Research Output</div>
      <h2 class="section-title">Publications</h2>
      <div class="section-divider"></div>
      <p class="section-sub">7 research papers published in international journals</p>
    </div>
    <div class="pub-list">

      <div class="pub-card reveal">
        <div class="pub-num">1</div>
        <div>
          <div class="pub-title">Method Development and Validation for Multicomponent Analysis of Emtricitabine and Ritonavir in Bulk Drug by RP-HPLC</div>
          <div class="pub-year"><i class="fas fa-calendar-alt"></i> International Journal · Peer Reviewed</div>
        </div>
      </div>

      <div class="pub-card reveal">
        <div class="pub-num">2</div>
        <div>
          <div class="pub-title">An Overview of Investigational Drugs for the Treatment of COVID-19</div>
          <div class="pub-year"><i class="fas fa-calendar-alt"></i> International Journal · COVID-19 Research</div>
        </div>
      </div>

      <div class="pub-card reveal">
        <div class="pub-num">3</div>
        <div>
          <div class="pub-title">A Review on GC-MS Hyphenated Technique</div>
          <div class="pub-year"><i class="fas fa-calendar-alt"></i> Analytical Chemistry · Hyphenated Techniques</div>
        </div>
      </div>

      <div class="pub-card reveal">
        <div class="pub-num">4</div>
        <div>
          <div class="pub-title">LC–TOF-MS: An Influential Hyphenated Technique and Its Application</div>
          <div class="pub-year"><i class="fas fa-calendar-alt"></i> Analytical Chemistry · Mass Spectrometry</div>
        </div>
      </div>

      <div class="pub-card reveal">
        <div class="pub-num">5</div>
        <div>
          <div class="pub-title">Quantitative Determination of Sulphur in Manikaran's Water</div>
          <div class="pub-year"><i class="fas fa-calendar-alt"></i> April 2024 · Water Analysis</div>
        </div>
      </div>

      <div class="pub-card reveal">
        <div class="pub-num">6</div>
        <div>
          <div class="pub-title">Qualitative Analysis of Water of Govind Sagar Lake, Bilaspur</div>
          <div class="pub-year"><i class="fas fa-calendar-alt"></i> Environmental Pharmaceutical Analysis</div>
        </div>
      </div>

      <div class="pub-card reveal">
        <div class="pub-num">7</div>
        <div>
          <div class="pub-title">Analytical Method Development and Validation for Simultaneous Estimation of Emtricitabine and Ritonavir by UV-Spectrophotometry</div>
          <div class="pub-year"><i class="fas fa-calendar-alt"></i> Research Project · M.Pharm Thesis</div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- Patents & Copyrights -->
<section id="patents">
  <div class="container">
    <div class="section-header reveal">
      <div class="section-tag">Intellectual Property</div>
      <h2 class="section-title">Patents & Copyrights</h2>
      <div class="section-divider"></div>
      <p class="section-sub">3 Patents filed · 2 Copyrights granted</p>
    </div>
    <div class="patents-grid">

      <div class="patent-card patent-type reveal">
        <div class="patent-type-badge patent-badge"><i class="fas fa-certificate"></i> Patent</div>
        <div class="patent-title">Drug Interaction Analysis Device</div>
        <div class="patent-num">No. 165481-001 · Filed: 12 Jul 2025</div>
        <span class="patent-status status-granted">✅ Granted</span>
      </div>

      <div class="patent-card patent-type reveal">
        <div class="patent-type-badge patent-badge"><i class="fas fa-certificate"></i> Patent</div>
        <div class="patent-title">AI-Powered Molecular Screening and Drug Discovery Device</div>
        <div class="patent-num">No. 464823-001 · Filed: 07 Jul 2025</div>
        <span class="patent-status status-granted">✅ Granted</span>
      </div>

      <div class="patent-card patent-type reveal">
        <div class="patent-type-badge patent-badge"><i class="fas fa-certificate"></i> Patent</div>
        <div class="patent-title">Portable Drug Interaction Analysis Device</div>
        <div class="patent-num">No. 483600-001 · Filed: 12 Dec 2025</div>
        <span class="patent-status status-process">⏳ In Process</span>
      </div>

      <div class="patent-card copyright-type reveal">
        <div class="patent-type-badge copyright-badge"><i class="fas fa-copyright"></i> Copyright</div>
        <div class="patent-title">Intelligent Drug Target Interaction Analysis Device</div>
        <div class="patent-num">Reg. LD-28689/2025-CO</div>
        <span class="patent-status status-granted">✅ Registered</span>
      </div>

      <div class="patent-card copyright-type reveal">
        <div class="patent-type-badge copyright-badge"><i class="fas fa-copyright"></i> Copyright</div>
        <div class="patent-title">AI-Powered Molecular Screening and Drug Discovery Platform</div>
        <div class="patent-num">Reg. LD-27644/2025-CO</div>
        <span class="patent-status status-granted">✅ Registered</span>
      </div>

    </div>
  </div>
</section>

<!-- Achievements -->
<section id="achievements">
  <div class="container">
    <div class="section-header reveal">
      <div class="section-tag">Milestones</div>
      <h2 class="section-title">Achievements</h2>
      <div class="section-divider"></div>
    </div>
    <div class="achiev-grid">
      <div class="achiev-card reveal">
        <div class="achiev-icon"><i class="fas fa-globe"></i></div>
        <span class="achiev-num counter" data-target="46">0</span>
        <div class="achiev-label">International Conferences</div>
      </div>
      <div class="achiev-card reveal">
        <div class="achiev-icon"><i class="fas fa-flag"></i></div>
        <span class="achiev-num counter" data-target="17">0</span>
        <div class="achiev-label">National Conferences</div>
      </div>
      <div class="achiev-card reveal">
        <div class="achiev-icon"><i class="fas fa-image"></i></div>
        <span class="achiev-num counter" data-target="2">0</span>
        <div class="achiev-label">Poster Presentations</div>
      </div>
      <div class="achiev-card reveal">
        <div class="achiev-icon"><i class="fas fa-file-alt"></i></div>
        <span class="achiev-num counter" data-target="7">0</span>
        <div class="achiev-label">Papers Published</div>
      </div>
      <div class="achiev-card reveal">
        <div class="achiev-icon"><i class="fas fa-certificate"></i></div>
        <span class="achiev-num counter" data-target="3">0</span>
        <div class="achiev-label">Patents Filed</div>
      </div>
      <div class="achiev-card reveal">
        <div class="achiev-icon"><i class="fas fa-copyright"></i></div>
        <span class="achiev-num counter" data-target="2">0</span>
        <div class="achiev-label">Copyrights Granted</div>
      </div>
      <div class="achiev-card reveal">
        <div class="achiev-icon"><i class="fas fa-medal"></i></div>
        <span class="achiev-num counter" data-target="3">0</span>
        <div class="achiev-label">University Rank</div>
      </div>
      <div class="achiev-card reveal">
        <div class="achiev-icon"><i class="fas fa-chalkboard-teacher"></i></div>
        <span class="achiev-num counter" data-target="5">0</span>+
        <div class="achiev-label">Years Teaching</div>
      </div>
    </div>

    <!-- FDP & Workshops Table -->
    <div class="section-header reveal" style="margin-top: 2rem;">
      <div class="section-tag">Professional Development</div>
      <h2 class="section-title">FDPs & Workshops</h2>
      <div class="section-divider"></div>
    </div>
    <div class="workshop-table-wrap reveal">
      <table class="workshop-table">
        <thead>
          <tr>
            <th>#</th>
            <th>Program</th>
            <th>Date</th>
            <th>Mode</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>1</td><td>AI Technology for Nanobiotechnology Applications</td><td>Jan 2026</td><td><span class="mode-badge mode-online">Online</span></td></tr>
          <tr><td>2</td><td>Bio-Entrepreneurship & Innovation</td><td>Feb 2026</td><td><span class="mode-badge mode-online">Online</span></td></tr>
          <tr><td>3</td><td>Current Advancements in Drug Discovery</td><td>May 2024</td><td><span class="mode-badge mode-offline">Offline</span></td></tr>
          <tr><td>4</td><td>Modern Pharmaceutical Analysis Techniques</td><td>2023</td><td><span class="mode-badge mode-online">Online</span></td></tr>
          <tr><td>5</td><td>Quality Assurance in Pharmaceutical Industry</td><td>2022</td><td><span class="mode-badge mode-offline">Offline</span></td></tr>
          <tr><td>6</td><td>Research Methodology & Statistical Analysis</td><td>2021</td><td><span class="mode-badge mode-online">Online</span></td></tr>
          <tr><td>7</td><td>Faculty Development Programme – Pharmaceutical Sciences</td><td>2021</td><td><span class="mode-badge mode-online">Online</span></td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<!-- Contact -->
<section id="contact">
  <div class="container">
    <div class="section-header reveal">
      <div class="section-tag">Let's Connect</div>
      <h2 class="section-title">Get In Touch</h2>
      <div class="section-divider" style="background: rgba(255,255,255,0.4);"></div>
      <p class="contact-desc">Open to collaborations, research projects, and academic opportunities</p>
    </div>
    <div class="contact-grid">
      <a href="tel:+916005132478" class="contact-card">
        <div class="contact-card-icon"><i class="fas fa-phone-alt"></i></div>
        <div class="contact-card-label">Phone</div>
        <div class="contact-card-val">+91 6005132478</div>
      </a>
      <a href="mailto:amankapoorpaqa@gmail.com" class="contact-card">
        <div class="contact-card-icon"><i class="fas fa-envelope"></i></div>
        <div class="contact-card-label">Email</div>
        <div class="contact-card-val">amankapoorpaqa@gmail.com</div>
      </a>
      <div class="contact-card">
        <div class="contact-card-icon"><i class="fas fa-map-marker-alt"></i></div>
        <div class="contact-card-label">Location</div>
        <div class="contact-card-val">Jammu, J&K, India – 181201</div>
      </div>
      <div class="contact-card">
        <div class="contact-card-icon"><i class="fas fa-university"></i></div>
        <div class="contact-card-label">Institution</div>
        <div class="contact-card-val">Prabha Harjilal College of Pharmacy</div>
      </div>
    </div>
  </div>
</section>

<!-- Footer -->
<footer>
  <p>© 2025 <span>Aman Kapoor</span> · Pharmaceutical Scientist & Assistant Professor · Jammu, India</p>
  <p style="margin-top: 0.5rem; font-size: 0.75rem;">M.Pharm (PA&QA) · Ph.D Candidate · 3 Patents · 7 Publications</p>
</footer>

<!-- Back to Top -->
<button id="back-top" onclick="scrollToTop()" title="Back to Top">
  <i class="fas fa-arrow-up"></i>
</button>

<script>
  // ===== SCROLL PROGRESS BAR =====
  window.addEventListener('scroll', () => {
    const scrollTop = window.scrollY;
    const docHeight = document.documentElement.scrollHeight - window.innerHeight;
    const progress = (scrollTop / docHeight) * 100;
    document.getElementById('progress-bar').style.width = progress + '%';

    // Back to top
    const btn = document.getElementById('back-top');
    btn.style.display = scrollTop > 400 ? 'flex' : 'none';

    // Active nav
    updateActiveNav();
  });

  function scrollToTop() {
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  // ===== HAMBURGER MENU =====
  function toggleMenu() {
    document.getElementById('nav-links').classList.toggle('open');
  }

  // Close menu on link click
  document.querySelectorAll('.nav-links a').forEach(a => {
    a.addEventListener('click', () => {
      document.getElementById('nav-links').classList.remove('open');
    });
  });

  // ===== ACTIVE NAV =====
  function updateActiveNav() {
    const sections = document.querySelectorAll('section[id], div[id="stats"]');
    const navLinks = document.querySelectorAll('.nav-links a');
    let current = '';

    sections.forEach(section => {
      const sectionTop = section.offsetTop - 80;
      if (window.scrollY >= sectionTop) {
        current = section.getAttribute('id');
      }
    });

    navLinks.forEach(link => {
      link.classList.remove('active');
      if (link.getAttribute('href') === '#' + current) {
        link.classList.add('active');
      }
    });
  }

  // ===== COUNTER ANIMATION =====
  function animateCounter(el) {
    const target = parseInt(el.getAttribute('data-target'));
    const duration = 2000;
    const step = target / (duration / 16);
    let current = 0;

    const timer = setInterval(() => {
      current += step;
      if (current >= target) {
        current = target;
        clearInterval(timer);
      }
      el.textContent = Math.floor(current);
    }, 16);
  }

  // ===== SKILL BAR ANIMATION =====
  function animateSkills() {
    document.querySelectorAll('.skill-bar-fill').forEach(bar => {
      const width = bar.getAttribute('data-width');
      bar.style.width = width + '%';
    });
  }

  // ===== INTERSECTION OBSERVER =====
  const revealObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');

        // Trigger counters
        const counters = entry.target.querySelectorAll('.counter');
        counters.forEach(c => animateCounter(c));

        // Trigger skill bars
        if (entry.target.querySelector('.skill-bar-fill')) {
          setTimeout(animateSkills, 200);
        }

        revealObserver.unobserve(entry.target);
      }
    });
  }, { threshold: 0.15 });

  document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));

  // Stats counter on load
  const statsObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        document.querySelectorAll('#stats .counter').forEach(c => animateCounter(c));
        statsObserver.unobserve(entry.target);
      }
    });
  }, { threshold: 0.5 });

  const statsEl = document.getElementById('stats');
  if (statsEl) statsObserver.observe(statsEl);

  // ===== SMOOTH SCROLL =====
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', (e) => {
      e.preventDefault();
      const target = document.querySelector(a.getAttribute('href'));
      if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    });
  });
</script>
</body>
</html>
