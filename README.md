<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nexiary Solutions — AI Automation Agency</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;1,9..40,300&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #0A0F1E;
    --ink-soft: #2D3561;
    --body-text: #4A5277;
    --muted: #8B92B3;
    --border: #D6DAF0;
    --surface: #F4F6FF;
    --white: #FFFFFF;

    /* Signature palette */
    --electric: #0057FF;
    --electric-mid: #2E7BFF;
    --electric-light: #EBF1FF;
    --cyan: #00C2D1;
    --cyan-light: #E0F9FB;
    --violet: #6C3EFF;
    --violet-light: #EEE8FF;
    --mint: #00D18C;
    --mint-light: #E0FBF2;
    --amber: #FF8C00;
    --amber-light: #FFF3E0;

    --radius-sm: 8px;
    --radius-md: 16px;
    --radius-lg: 24px;
    --radius-xl: 40px;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--white);
    color: var(--body-text);
    overflow-x: hidden;
    line-height: 1.7;
  }

  h1, h2, h3, h4, h5 {
    font-family: 'Syne', sans-serif;
    color: var(--ink);
    line-height: 1.15;
  }

  a { text-decoration: none; color: inherit; }

  /* ─── NOISE TEXTURE OVERLAY ─── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: .4;
  }

  /* ─── NAV ─── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    background: rgba(255,255,255,0.82);
    backdrop-filter: blur(18px);
    -webkit-backdrop-filter: blur(18px);
    border-bottom: 1px solid var(--border);
    padding: 0 40px;
    height: 68px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 22px;
    color: var(--ink);
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .logo-mark {
    width: 34px; height: 34px;
    background: linear-gradient(135deg, var(--electric), var(--cyan));
    border-radius: 9px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
  }

  .logo-mark::after {
    content: '';
    position: absolute;
    width: 14px; height: 14px;
    background: white;
    border-radius: 50%;
    opacity: 0.9;
  }

  .logo-mark::before {
    content: '';
    position: absolute;
    width: 22px; height: 22px;
    border: 3px solid rgba(255,255,255,0.5);
    border-radius: 50%;
    z-index: 1;
  }

  .nav-links {
    display: flex;
    gap: 36px;
    list-style: none;
    font-size: 14px;
    font-weight: 500;
    color: var(--ink-soft);
  }

  .nav-links a:hover { color: var(--electric); }

  .nav-cta {
    background: var(--ink);
    color: white;
    padding: 10px 22px;
    border-radius: 100px;
    font-size: 14px;
    font-weight: 500;
    font-family: 'Syne', sans-serif;
    transition: background .2s, transform .2s;
  }

  .nav-cta:hover { background: var(--electric); transform: translateY(-1px); }

  /* ─── HERO ─── */
  .hero {
    min-height: 100vh;
    padding: 120px 40px 80px;
    display: flex;
    align-items: center;
    position: relative;
    overflow: hidden;
    background: var(--white);
  }

  /* Geometric background shapes */
  .hero-bg {
    position: absolute;
    inset: 0;
    pointer-events: none;
    overflow: hidden;
  }

  .orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.18;
    animation: drift 12s ease-in-out infinite;
  }

  .orb-1 {
    width: 600px; height: 600px;
    background: var(--electric);
    top: -100px; right: -100px;
    animation-delay: 0s;
  }

  .orb-2 {
    width: 400px; height: 400px;
    background: var(--cyan);
    bottom: -50px; left: 10%;
    animation-delay: -4s;
  }

  .orb-3 {
    width: 300px; height: 300px;
    background: var(--violet);
    top: 40%; left: 40%;
    animation-delay: -8s;
  }

  @keyframes drift {
    0%, 100% { transform: translate(0, 0) scale(1); }
    33% { transform: translate(30px, -20px) scale(1.05); }
    66% { transform: translate(-20px, 30px) scale(0.97); }
  }

  /* Grid lines */
  .hero-grid {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(var(--border) 1px, transparent 1px),
      linear-gradient(90deg, var(--border) 1px, transparent 1px);
    background-size: 60px 60px;
    opacity: 0.4;
    mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 0%, transparent 100%);
  }

  .hero-inner {
    max-width: 1200px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 80px;
    position: relative;
    z-index: 2;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--electric-light);
    color: var(--electric);
    border: 1px solid rgba(0,87,255,0.2);
    padding: 6px 14px;
    border-radius: 100px;
    font-size: 13px;
    font-weight: 500;
    margin-bottom: 24px;
  }

  .badge-dot {
    width: 7px; height: 7px;
    background: var(--electric);
    border-radius: 50%;
    animation: pulse 2s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: .5; transform: scale(0.8); }
  }

  .hero h1 {
    font-size: clamp(44px, 5.5vw, 72px);
    font-weight: 800;
    letter-spacing: -2px;
    margin-bottom: 24px;
    color: var(--ink);
  }

  .hero h1 span {
    background: linear-gradient(135deg, var(--electric) 0%, var(--cyan) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero p {
    font-size: 18px;
    line-height: 1.75;
    color: var(--body-text);
    max-width: 480px;
    margin-bottom: 40px;
  }

  .hero-actions {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
    align-items: center;
  }

  .btn-primary {
    background: linear-gradient(135deg, var(--electric), var(--electric-mid));
    color: white;
    padding: 14px 30px;
    border-radius: 100px;
    font-size: 15px;
    font-weight: 600;
    font-family: 'Syne', sans-serif;
    transition: transform .2s, box-shadow .2s;
    box-shadow: 0 6px 30px rgba(0,87,255,0.3);
    display: inline-flex; align-items: center; gap: 8px;
  }

  .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 40px rgba(0,87,255,0.4);
  }

  .btn-outline {
    border: 1.5px solid var(--border);
    color: var(--ink);
    padding: 14px 28px;
    border-radius: 100px;
    font-size: 15px;
    font-weight: 500;
    transition: border-color .2s, color .2s, background .2s;
    display: inline-flex; align-items: center; gap: 8px;
  }

  .btn-outline:hover {
    border-color: var(--electric);
    color: var(--electric);
    background: var(--electric-light);
  }

  /* Hero visual panel */
  .hero-visual {
    position: relative;
    height: 500px;
  }

  .dashboard-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 24px;
    box-shadow: 0 20px 60px rgba(10,15,30,0.1);
    position: absolute;
    animation: float 6s ease-in-out infinite;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-12px); }
  }

  .dash-main {
    width: 340px;
    top: 20px; left: 20px;
    animation-delay: 0s;
  }

  .dash-mini {
    width: 200px;
    bottom: 40px; right: 0;
    animation-delay: -3s;
    padding: 18px;
  }

  .dash-stat {
    width: 170px;
    top: 60px; right: 30px;
    animation-delay: -1.5s;
    padding: 16px 20px;
  }

  .card-label {
    font-size: 11px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: var(--muted);
    margin-bottom: 12px;
  }

  .metric-row {
    display: flex;
    align-items: baseline;
    gap: 8px;
    margin-bottom: 4px;
  }

  .metric-val {
    font-family: 'Syne', sans-serif;
    font-size: 32px;
    font-weight: 800;
    color: var(--ink);
  }

  .metric-change {
    font-size: 13px;
    font-weight: 600;
    color: var(--mint);
    background: var(--mint-light);
    padding: 2px 8px;
    border-radius: 100px;
  }

  .chart-bars {
    display: flex;
    align-items: flex-end;
    gap: 5px;
    height: 60px;
    margin-top: 14px;
  }

  .bar {
    flex: 1;
    border-radius: 4px 4px 0 0;
    background: var(--electric-light);
    transition: background .2s;
    position: relative;
    overflow: hidden;
  }

  .bar::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    background: linear-gradient(180deg, var(--electric) 0%, var(--cyan) 100%);
    animation: barFill 1.5s ease-out forwards;
    height: 0;
    border-radius: 4px 4px 0 0;
  }

  @keyframes barFill {
    to { height: 100%; }
  }

  .bar:nth-child(1) { height: 40%; } .bar:nth-child(1)::after { animation-delay: .1s; }
  .bar:nth-child(2) { height: 65%; } .bar:nth-child(2)::after { animation-delay: .2s; }
  .bar:nth-child(3) { height: 50%; } .bar:nth-child(3)::after { animation-delay: .3s; }
  .bar:nth-child(4) { height: 80%; } .bar:nth-child(4)::after { animation-delay: .4s; }
  .bar:nth-child(5) { height: 70%; } .bar:nth-child(5)::after { animation-delay: .5s; }
  .bar:nth-child(6) { height: 90%; } .bar:nth-child(6)::after { animation-delay: .6s; }
  .bar:nth-child(7) { height: 75%; } .bar:nth-child(7)::after { animation-delay: .7s; }

  .activity-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 10px;
  }

  .activity-item {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 13px;
    color: var(--body-text);
  }

  .activity-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .stat-big {
    font-family: 'Syne', sans-serif;
    font-size: 28px;
    font-weight: 800;
    color: var(--ink);
    line-height: 1;
  }

  .stat-label { font-size: 12px; color: var(--muted); margin-top: 4px; }

  .stat-icon {
    width: 36px; height: 36px;
    border-radius: var(--radius-sm);
    display: flex; align-items: center; justify-content: center;
    font-size: 18px;
    margin-bottom: 10px;
  }

  /* ─── LOGOS / TRUST ─── */
  .trust-bar {
    background: var(--surface);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    padding: 24px 40px;
    overflow: hidden;
  }

  .trust-inner {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 16px;
  }

  .trust-label {
    font-size: 12px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1.5px;
    color: var(--muted);
    white-space: nowrap;
    padding-right: 24px;
    border-right: 1px solid var(--border);
  }

  .trust-logos {
    display: flex;
    align-items: center;
    gap: 40px;
    overflow: hidden;
    flex: 1;
    animation: scroll-logos 20s linear infinite;
  }

  @keyframes scroll-logos {
    0% { transform: translateX(0); }
    100% { transform: translateX(-50%); }
  }

  .trust-logo {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 15px;
    color: var(--muted);
    white-space: nowrap;
    letter-spacing: -0.5px;
    transition: color .2s;
    display: flex; align-items: center; gap: 8px;
  }

  .trust-logo-icon {
    width: 22px; height: 22px;
    border-radius: 6px;
    display: flex; align-items: center; justify-content: center;
    font-size: 13px;
  }

  /* ─── SECTION COMMON ─── */
  section { padding: 100px 40px; }
  .section-inner { max-width: 1200px; margin: 0 auto; }

  .section-label {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--electric);
    margin-bottom: 16px;
  }

  .section-label::before {
    content: '';
    width: 20px; height: 2px;
    background: var(--electric);
    border-radius: 2px;
  }

  .section-title {
    font-size: clamp(32px, 4vw, 52px);
    font-weight: 800;
    letter-spacing: -1.5px;
    color: var(--ink);
    margin-bottom: 16px;
  }

  .section-title span {
    background: linear-gradient(135deg, var(--electric), var(--cyan));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .section-sub {
    font-size: 17px;
    color: var(--body-text);
    max-width: 560px;
    line-height: 1.75;
  }

  /* ─── SERVICES ─── */
  #services { background: var(--white); }

  .services-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    margin-bottom: 60px;
    flex-wrap: wrap;
    gap: 24px;
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }

  .service-card {
    background: var(--white);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 36px 32px;
    position: relative;
    overflow: hidden;
    transition: transform .3s, box-shadow .3s, border-color .3s;
    cursor: default;
  }

  .service-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    opacity: 0;
    transition: opacity .3s;
  }

  .service-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 20px 60px rgba(10,15,30,0.1);
  }

  .service-card:hover::before { opacity: 1; }

  .card-blue::before { background: linear-gradient(90deg, var(--electric), var(--cyan)); }
  .card-violet::before { background: linear-gradient(90deg, var(--violet), var(--electric)); }
  .card-cyan::before { background: linear-gradient(90deg, var(--cyan), var(--mint)); }
  .card-mint::before { background: linear-gradient(90deg, var(--mint), var(--cyan)); }
  .card-amber::before { background: linear-gradient(90deg, var(--amber), #FFD700); }
  .card-mixed::before { background: linear-gradient(90deg, var(--violet), var(--cyan)); }

  .service-icon-wrap {
    width: 52px; height: 52px;
    border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px;
    margin-bottom: 22px;
  }

  .service-card h3 {
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 12px;
    letter-spacing: -0.3px;
  }

  .service-card p { font-size: 15px; line-height: 1.7; color: var(--body-text); }

  .service-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 20px;
  }

  .tag {
    font-size: 12px;
    font-weight: 500;
    padding: 4px 12px;
    border-radius: 100px;
    background: var(--surface);
    color: var(--ink-soft);
    border: 1px solid var(--border);
  }

  /* ─── HOW IT WORKS ─── */
  #process { background: var(--surface); }

  .process-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0;
    margin-top: 64px;
    position: relative;
  }

  .process-grid::after {
    content: '';
    position: absolute;
    top: 36px; left: 10%; right: 10%;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--electric), var(--cyan), transparent);
    z-index: 0;
  }

  .process-step {
    text-align: center;
    padding: 0 24px;
    position: relative;
    z-index: 1;
  }

  .step-num {
    width: 72px; height: 72px;
    border-radius: 50%;
    background: white;
    border: 2px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif;
    font-size: 22px;
    font-weight: 800;
    color: var(--electric);
    margin: 0 auto 24px;
    position: relative;
    box-shadow: 0 4px 20px rgba(0,87,255,0.12);
  }

  .step-num::after {
    content: '';
    position: absolute;
    inset: -6px;
    border-radius: 50%;
    border: 1px dashed rgba(0,87,255,0.2);
  }

  .process-step h4 {
    font-size: 17px;
    font-weight: 700;
    margin-bottom: 10px;
    letter-spacing: -0.2px;
  }

  .process-step p { font-size: 14px; line-height: 1.65; color: var(--body-text); }

  /* ─── STATS ─── */
  #stats { background: var(--ink); padding: 80px 40px; }

  .stats-inner {
    max-width: 1200px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0;
    position: relative;
  }

  .stat-item {
    text-align: center;
    padding: 40px 20px;
    border-right: 1px solid rgba(255,255,255,0.1);
  }

  .stat-item:last-child { border-right: none; }

  .stat-number {
    font-family: 'Syne', sans-serif;
    font-size: 52px;
    font-weight: 800;
    color: white;
    letter-spacing: -2px;
    line-height: 1;
    background: linear-gradient(135deg, white, rgba(255,255,255,0.7));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .stat-number span {
    background: linear-gradient(135deg, var(--cyan), var(--electric-mid));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .stat-desc {
    font-size: 14px;
    color: rgba(255,255,255,0.5);
    margin-top: 8px;
    font-weight: 400;
  }

  /* ─── TECH STACK ─── */
  #tech { background: white; }

  .tech-header { text-align: center; margin-bottom: 60px; }
  .tech-header .section-label { justify-content: center; }
  .tech-header .section-label::before { display: none; }

  .tech-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 20px;
  }

  .tech-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    padding: 28px 20px;
    text-align: center;
    transition: transform .2s, box-shadow .2s, background .2s;
  }

  .tech-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 10px 30px rgba(10,15,30,0.08);
    background: white;
  }

  .tech-card-icon {
    font-size: 32px;
    margin-bottom: 12px;
    display: block;
  }

  .tech-card-name {
    font-family: 'Syne', sans-serif;
    font-size: 14px;
    font-weight: 700;
    color: var(--ink);
  }

  .tech-card-cat {
    font-size: 12px;
    color: var(--muted);
    margin-top: 4px;
  }

  /* ─── CASE STUDIES ─── */
  #work { background: var(--surface); }

  .work-grid {
    display: grid;
    grid-template-columns: 1.4fr 1fr;
    gap: 24px;
    margin-top: 60px;
  }

  .work-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 40px;
    position: relative;
    overflow: hidden;
    transition: transform .3s, box-shadow .3s;
  }

  .work-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 20px 60px rgba(10,15,30,0.1);
  }

  .work-accent {
    position: absolute;
    top: 0; right: 0;
    width: 200px; height: 200px;
    opacity: 0.06;
    border-radius: 50%;
    transform: translate(30%, -30%);
  }

  .work-tag {
    display: inline-block;
    font-size: 12px;
    font-weight: 600;
    padding: 4px 12px;
    border-radius: 100px;
    margin-bottom: 16px;
  }

  .work-card h3 {
    font-size: 24px;
    font-weight: 700;
    letter-spacing: -0.5px;
    margin-bottom: 12px;
  }

  .work-card p { font-size: 15px; line-height: 1.7; margin-bottom: 24px; }

  .work-result {
    display: flex;
    align-items: baseline;
    gap: 8px;
    padding: 16px 20px;
    border-radius: var(--radius-md);
    background: var(--surface);
  }

  .work-result-num {
    font-family: 'Syne', sans-serif;
    font-size: 36px;
    font-weight: 800;
    color: var(--ink);
    letter-spacing: -1px;
  }

  .work-result-desc { font-size: 14px; color: var(--body-text); }

  .work-col {
    display: flex;
    flex-direction: column;
    gap: 24px;
  }

  .work-card-sm { padding: 32px; }
  .work-card-sm h3 { font-size: 20px; }
  .work-card-sm .work-result-num { font-size: 28px; }

  /* ─── TESTIMONIALS ─── */
  #testimonials { background: white; }

  .testi-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
    margin-top: 60px;
  }

  .testi-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 36px;
    transition: transform .2s;
  }

  .testi-card:hover { transform: translateY(-4px); }

  .stars {
    color: #FFB300;
    font-size: 16px;
    letter-spacing: 2px;
    margin-bottom: 16px;
  }

  .testi-quote {
    font-size: 16px;
    line-height: 1.75;
    color: var(--ink-soft);
    margin-bottom: 24px;
    font-style: italic;
  }

  .testi-author {
    display: flex;
    align-items: center;
    gap: 14px;
  }

  .author-avatar {
    width: 44px; height: 44px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 16px;
    color: white;
    flex-shrink: 0;
  }

  .author-name {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 15px;
    color: var(--ink);
  }

  .author-role { font-size: 13px; color: var(--muted); }

  /* ─── CTA SECTION ─── */
  #cta {
    background: var(--ink);
    text-align: center;
    padding: 120px 40px;
    position: relative;
    overflow: hidden;
  }

  .cta-bg-orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(100px);
    opacity: 0.15;
  }

  .cta-orb-1 { width: 500px; height: 500px; background: var(--electric); top: -100px; left: -100px; }
  .cta-orb-2 { width: 400px; height: 400px; background: var(--cyan); bottom: -100px; right: -100px; }

  #cta .section-label { justify-content: center; color: rgba(255,255,255,0.5); }
  #cta .section-label::before { background: rgba(255,255,255,0.3); }

  #cta .section-title { color: white; }
  #cta .section-title span {
    background: linear-gradient(135deg, var(--cyan), var(--electric-mid));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  #cta .section-sub { color: rgba(255,255,255,0.55); max-width: 500px; margin: 0 auto 40px; }

  .cta-actions {
    display: flex;
    gap: 14px;
    justify-content: center;
    flex-wrap: wrap;
    position: relative;
    z-index: 1;
  }

  .btn-white {
    background: white;
    color: var(--ink);
    padding: 14px 30px;
    border-radius: 100px;
    font-size: 15px;
    font-weight: 600;
    font-family: 'Syne', sans-serif;
    transition: transform .2s, box-shadow .2s;
    box-shadow: 0 6px 30px rgba(0,0,0,0.25);
  }

  .btn-white:hover { transform: translateY(-2px); box-shadow: 0 10px 40px rgba(0,0,0,0.35); }

  .btn-ghost {
    border: 1.5px solid rgba(255,255,255,0.25);
    color: white;
    padding: 14px 28px;
    border-radius: 100px;
    font-size: 15px;
    font-weight: 500;
    transition: background .2s, border-color .2s;
  }

  .btn-ghost:hover { background: rgba(255,255,255,0.08); border-color: rgba(255,255,255,0.4); }

  /* ─── FOOTER ─── */
  footer {
    background: #060A17;
    padding: 80px 40px 40px;
    color: rgba(255,255,255,0.55);
  }

  .footer-inner {
    max-width: 1200px;
    margin: 0 auto;
  }

  .footer-top {
    display: grid;
    grid-template-columns: 1.5fr 1fr 1fr 1fr;
    gap: 60px;
    margin-bottom: 60px;
  }

  .footer-brand p {
    font-size: 14px;
    line-height: 1.75;
    color: rgba(255,255,255,0.4);
    margin-top: 16px;
    max-width: 260px;
  }

  .footer-logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 20px;
    color: white;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .footer-logo-mark {
    width: 30px; height: 30px;
    background: linear-gradient(135deg, var(--electric), var(--cyan));
    border-radius: 8px;
    position: relative;
    overflow: hidden;
  }

  .footer-logo-mark::after {
    content: '';
    position: absolute;
    width: 12px; height: 12px;
    background: white;
    border-radius: 50%;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    opacity: 0.9;
  }

  .footer-col h5 {
    font-family: 'Syne', sans-serif;
    font-size: 13px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 1.5px;
    color: rgba(255,255,255,0.3);
    margin-bottom: 20px;
  }

  .footer-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .footer-links a {
    font-size: 14px;
    color: rgba(255,255,255,0.5);
    transition: color .2s;
  }

  .footer-links a:hover { color: white; }

  .footer-bottom {
    border-top: 1px solid rgba(255,255,255,0.07);
    padding-top: 32px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 16px;
    font-size: 13px;
  }

  .footer-badges {
    display: flex;
    gap: 12px;
  }

  .footer-badge {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    padding: 6px 14px;
    border-radius: 100px;
    font-size: 12px;
    color: rgba(255,255,255,0.4);
    display: flex; align-items: center; gap: 6px;
  }

  .footer-badge::before {
    content: '';
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--mint);
  }

  /* ─── ANIMATIONS ─── */
  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity .7s ease, transform .7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: none;
  }

  /* ─── SCROLLBAR ─── */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--surface); }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 10px; }
  ::-webkit-scrollbar-thumb:hover { background: var(--muted); }

  /* ─── RESPONSIVE ─── */
  @media (max-width: 900px) {
    nav { padding: 0 20px; }
    .nav-links { display: none; }
    .hero { padding: 100px 24px 60px; }
    .hero-inner { grid-template-columns: 1fr; gap: 40px; }
    .hero-visual { display: none; }
    section { padding: 70px 24px; }
    .services-grid { grid-template-columns: 1fr; }
    .process-grid { grid-template-columns: 1fr 1fr; }
    .process-grid::after { display: none; }
    .stats-inner { grid-template-columns: 1fr 1fr; }
    .stat-item { border-right: none; border-bottom: 1px solid rgba(255,255,255,0.1); }
    .tech-grid { grid-template-columns: repeat(3, 1fr); }
    .work-grid { grid-template-columns: 1fr; }
    .testi-grid { grid-template-columns: 1fr; }
    .footer-top { grid-template-columns: 1fr 1fr; gap: 40px; }
    .trust-bar { padding: 20px; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="logo">
    <div class="logo-mark"></div>
    Nexiary
  </a>
  <ul class="nav-links">
    <li><a href="#services">Services</a></li>
    <li><a href="#process">Process</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#tech">Tech</a></li>
    <li><a href="#testimonials">Clients</a></li>
  </ul>
  <a href="#cta" class="nav-cta">Get Started →</a>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-bg">
    <div class="hero-grid"></div>
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>
  </div>
  <div class="hero-inner">
    <div class="hero-text">
      <div class="badge"><div class="badge-dot"></div> AI Automation Agency</div>
      <h1>We Build AI That <span>Works For You</span></h1>
      <p>Nexiary Solutions designs, builds, and deploys intelligent automation systems that eliminate repetitive work, accelerate decisions, and unlock growth at scale.</p>
      <div class="hero-actions">
        <a href="#cta" class="btn-primary">Start a Project <span>→</span></a>
        <a href="#work" class="btn-outline">See Our Work</a>
      </div>
    </div>
    <div class="hero-visual">
      <!-- Main dashboard card -->
      <div class="dashboard-card dash-main">
        <div class="card-label">Automation Performance</div>
        <div class="metric-row">
          <div class="metric-val">94.7%</div>
          <div class="metric-change">↑ 12%</div>
        </div>
        <div style="font-size:13px;color:var(--muted);margin-bottom:4px">Efficiency Rate</div>
        <div class="chart-bars">
          <div class="bar"></div><div class="bar"></div><div class="bar"></div><div class="bar"></div>
          <div class="bar"></div><div class="bar"></div><div class="bar"></div>
        </div>
        <div class="activity-list">
          <div class="activity-item"><div class="activity-dot" style="background:var(--mint)"></div>Lead qualification bot — running</div>
          <div class="activity-item"><div class="activity-dot" style="background:var(--electric)"></div>Invoice processor — 847 docs/hr</div>
          <div class="activity-item"><div class="activity-dot" style="background:var(--cyan)"></div>Customer support AI — 99.1% uptime</div>
        </div>
      </div>
      <!-- Stat card -->
      <div class="dashboard-card dash-stat">
        <div class="stat-icon" style="background:var(--electric-light)">⚡</div>
        <div class="stat-big">3.2×</div>
        <div class="stat-label">Faster Processing</div>
      </div>
      <!-- Mini card -->
      <div class="dashboard-card dash-mini">
        <div class="card-label">Tasks Automated</div>
        <div class="metric-row">
          <div class="metric-val" style="font-size:24px">1.2M</div>
          <div class="metric-change">↑ 34%</div>
        </div>
        <div style="font-size:12px;color:var(--muted);margin-top:4px">This month</div>
      </div>
    </div>
  </div>
</section>

<!-- TRUST BAR -->
<div class="trust-bar">
  <div class="trust-inner">
    <div class="trust-label">Trusted By</div>
    <div style="overflow:hidden;flex:1;">
      <div class="trust-logos">
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#EBF1FF;color:var(--electric)">⬡</div> TechCorp</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#EEE8FF;color:var(--violet)">◈</div> Synthex</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#E0F9FB;color:var(--cyan)">⬟</div> DataFlow</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#E0FBF2;color:var(--mint)">◆</div> Growthly</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#FFF3E0;color:var(--amber)">◉</div> Vaultex</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#EBF1FF;color:var(--electric)">◧</div> Nexus AI</div>
        <!-- duplicate for seamless loop -->
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#EBF1FF;color:var(--electric)">⬡</div> TechCorp</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#EEE8FF;color:var(--violet)">◈</div> Synthex</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#E0F9FB;color:var(--cyan)">⬟</div> DataFlow</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#E0FBF2;color:var(--mint)">◆</div> Growthly</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#FFF3E0;color:var(--amber)">⬡</div> Vaultex</div>
        <div class="trust-logo"><div class="trust-logo-icon" style="background:#EBF1FF;color:var(--electric)">◧</div> Nexus AI</div>
      </div>
    </div>
  </div>
</div>

<!-- SERVICES -->
<section id="services">
  <div class="section-inner">
    <div class="services-header">
      <div>
        <div class="section-label">What We Do</div>
        <h2 class="section-title">AI Solutions for<br><span>Every Business Layer</span></h2>
      </div>
      <p class="section-sub">From intelligent document processing to full autonomous agent pipelines — we cover the entire automation stack.</p>
    </div>
    <div class="services-grid">
      <div class="service-card card-blue reveal">
        <div class="service-icon-wrap" style="background:var(--electric-light)">🤖</div>
        <h3>AI Agent Development</h3>
        <p>Custom autonomous agents that reason, plan, and execute complex multi-step workflows without human intervention.</p>
        <div class="service-tags">
          <span class="tag">LangChain</span>
          <span class="tag">AutoGen</span>
          <span class="tag">CrewAI</span>
        </div>
      </div>
      <div class="service-card card-violet reveal" style="transition-delay:.1s">
        <div class="service-icon-wrap" style="background:var(--violet-light)">⚙️</div>
        <h3>Business Process Automation</h3>
        <p>End-to-end automation of repetitive processes — from data entry and invoicing to CRM updates and compliance checks.</p>
        <div class="service-tags">
          <span class="tag">Make</span>
          <span class="tag">Zapier</span>
          <span class="tag">n8n</span>
        </div>
      </div>
      <div class="service-card card-cyan reveal" style="transition-delay:.2s">
        <div class="service-icon-wrap" style="background:var(--cyan-light)">💬</div>
        <h3>Conversational AI</h3>
        <p>Intelligent chatbots and voice assistants that understand context, handle objections, and convert leads 24/7.</p>
        <div class="service-tags">
          <span class="tag">RAG</span>
          <span class="tag">Fine-tuning</span>
          <span class="tag">Voice AI</span>
        </div>
      </div>
      <div class="service-card card-mint reveal" style="transition-delay:.05s">
        <div class="service-icon-wrap" style="background:var(--mint-light)">📊</div>
        <h3>AI Analytics & Insights</h3>
        <p>Turn raw data into actionable intelligence. Predictive models, real-time dashboards, and automated reporting pipelines.</p>
        <div class="service-tags">
          <span class="tag">Python</span>
          <span class="tag">Pandas</span>
          <span class="tag">Tableau</span>
        </div>
      </div>
      <div class="service-card card-amber reveal" style="transition-delay:.15s">
        <div class="service-icon-wrap" style="background:var(--amber-light)">📄</div>
        <h3>Document Intelligence</h3>
        <p>Extract, classify, and process information from PDFs, invoices, contracts, and emails at thousands of documents per hour.</p>
        <div class="service-tags">
          <span class="tag">OCR</span>
          <span class="tag">NLP</span>
          <span class="tag">Claude API</span>
        </div>
      </div>
      <div class="service-card card-mixed reveal" style="transition-delay:.25s">
        <div class="service-icon-wrap" style="background:var(--electric-light)">🔗</div>
        <h3>AI Integration & APIs</h3>
        <p>Seamlessly connect AI capabilities to your existing stack — CRMs, ERPs, databases, and third-party platforms.</p>
        <div class="service-tags">
          <span class="tag">REST API</span>
          <span class="tag">Webhooks</span>
          <span class="tag">GraphQL</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROCESS -->
<section id="process">
  <div class="section-inner">
    <div style="text-align:center;">
      <div class="section-label" style="justify-content:center;">
        <span style="display:none">—</span> How It Works
      </div>
      <h2 class="section-title">From Discovery to <span>Deployment</span></h2>
      <p class="section-sub" style="margin:0 auto;">A proven 4-step framework that takes your automation from idea to live production in weeks, not months.</p>
    </div>
    <div class="process-grid">
      <div class="process-step reveal">
        <div class="step-num">01</div>
        <h4>Discovery & Audit</h4>
        <p>We map your workflows, identify automation opportunities, and calculate ROI potential before writing a single line of code.</p>
      </div>
      <div class="process-step reveal" style="transition-delay:.1s">
        <div class="step-num">02</div>
        <h4>Design & Architect</h4>
        <p>Our engineers design the ideal AI stack — choosing the right models, tools, and infrastructure for your exact use case.</p>
      </div>
      <div class="process-step reveal" style="transition-delay:.2s">
        <div class="step-num">03</div>
        <h4>Build & Test</h4>
        <p>Rapid development with weekly sprints, live demos, and thorough QA testing before any production deployment.</p>
      </div>
      <div class="process-step reveal" style="transition-delay:.3s">
        <div class="step-num">04</div>
        <h4>Deploy & Scale</h4>
        <p>Full production rollout, staff training, monitoring dashboards, and ongoing optimization to maximize performance.</p>
      </div>
    </div>
  </div>
</section>

<!-- STATS -->
<section id="stats">
  <div class="stats-inner">
    <div class="stat-item reveal">
      <div class="stat-number">150<span>+</span></div>
      <div class="stat-desc">Automations Deployed</div>
    </div>
    <div class="stat-item reveal" style="transition-delay:.1s">
      <div class="stat-number">40<span>M+</span></div>
      <div class="stat-desc">Tasks Automated Monthly</div>
    </div>
    <div class="stat-item reveal" style="transition-delay:.2s">
      <div class="stat-number">68<span>%</span></div>
      <div class="stat-desc">Average Cost Reduction</div>
    </div>
    <div class="stat-item reveal" style="transition-delay:.3s">
      <div class="stat-number">4.9<span>★</span></div>
      <div class="stat-desc">Average Client Rating</div>
    </div>
  </div>
</section>

<!-- TECH STACK -->
<section id="tech">
  <div class="section-inner">
    <div class="tech-header reveal">
      <div class="section-label">Our Stack</div>
      <h2 class="section-title">Built on <span>Best-in-Class</span> AI</h2>
      <p class="section-sub" style="margin:0 auto 12px;">We work with the world's most powerful AI platforms and infrastructure providers.</p>
    </div>
    <div class="tech-grid">
      <div class="tech-card reveal">
        <span class="tech-card-icon">🧠</span>
        <div class="tech-card-name">Claude API</div>
        <div class="tech-card-cat">LLM · Reasoning</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.05s">
        <span class="tech-card-icon">⚡</span>
        <div class="tech-card-name">OpenAI GPT</div>
        <div class="tech-card-cat">LLM · Generation</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.1s">
        <span class="tech-card-icon">🔗</span>
        <div class="tech-card-name">LangChain</div>
        <div class="tech-card-cat">Orchestration</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.15s">
        <span class="tech-card-icon">🗄️</span>
        <div class="tech-card-name">Pinecone</div>
        <div class="tech-card-cat">Vector DB</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.2s">
        <span class="tech-card-icon">🌐</span>
        <div class="tech-card-name">Make / n8n</div>
        <div class="tech-card-cat">Workflow Automation</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.25s">
        <span class="tech-card-icon">☁️</span>
        <div class="tech-card-name">AWS / GCP</div>
        <div class="tech-card-cat">Cloud · Infra</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.3s">
        <span class="tech-card-icon">🐍</span>
        <div class="tech-card-name">Python</div>
        <div class="tech-card-cat">Core · Backend</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.35s">
        <span class="tech-card-icon">📊</span>
        <div class="tech-card-name">Retool / Supabase</div>
        <div class="tech-card-cat">Data · Dashboards</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.4s">
        <span class="tech-card-icon">🤗</span>
        <div class="tech-card-name">Hugging Face</div>
        <div class="tech-card-cat">Models · Fine-tuning</div>
      </div>
      <div class="tech-card reveal" style="transition-delay:.45s">
        <span class="tech-card-icon">🔒</span>
        <div class="tech-card-name">Enterprise Security</div>
        <div class="tech-card-cat">SOC2 · GDPR</div>
      </div>
    </div>
  </div>
</section>

<!-- CASE STUDIES / WORK -->
<section id="work">
  <div class="section-inner">
    <div class="section-label">Case Studies</div>
    <h2 class="section-title">Real Results, <span>Real Impact</span></h2>
    <div class="work-grid">
      <div class="work-card reveal">
        <div class="work-accent" style="background:var(--electric)"></div>
        <div class="work-tag" style="background:var(--electric-light);color:var(--electric)">E-Commerce</div>
        <h3>AI-Powered Order Fulfillment Pipeline</h3>
        <p>Built an end-to-end autonomous order processing system for a logistics firm, integrating with 12 supplier APIs to automate PO creation, tracking updates, and exception handling.</p>
        <div class="work-result">
          <div class="work-result-num">84%</div>
          <div class="work-result-desc">reduction in manual processing time — saving 2,400 hours per month</div>
        </div>
      </div>
      <div class="work-col">
        <div class="work-card work-card-sm reveal" style="transition-delay:.1s">
          <div class="work-accent" style="background:var(--violet)"></div>
          <div class="work-tag" style="background:var(--violet-light);color:var(--violet)">SaaS</div>
          <h3>Intelligent Lead Scoring Agent</h3>
          <p>Deployed an AI agent that scores, segments, and routes inbound leads in real-time based on behavioral signals and CRM history.</p>
          <div class="work-result">
            <div class="work-result-num" style="color:var(--violet)">3.7×</div>
            <div class="work-result-desc">increase in qualified pipeline</div>
          </div>
        </div>
        <div class="work-card work-card-sm reveal" style="transition-delay:.2s">
          <div class="work-accent" style="background:var(--cyan)"></div>
          <div class="work-tag" style="background:var(--cyan-light);color:var(--cyan)">Finance</div>
          <h3>Document Processing Automation</h3>
          <p>AI system extracting data from 5,000+ financial documents daily with 99.3% accuracy across 18 document types.</p>
          <div class="work-result">
            <div class="work-result-num" style="color:var(--cyan)">99.3%</div>
            <div class="work-result-desc">extraction accuracy at scale</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section id="testimonials">
  <div class="section-inner">
    <div style="text-align:center;margin-bottom:0;">
      <div class="section-label" style="justify-content:center;">Client Stories</div>
      <h2 class="section-title">What Our <span>Clients Say</span></h2>
    </div>
    <div class="testi-grid">
      <div class="testi-card reveal">
        <div class="stars">★★★★★</div>
        <p class="testi-quote">"Nexiary transformed our back office entirely. What used to take a team of 8 people now runs on autopilot. The ROI was visible within the first month."</p>
        <div class="testi-author">
          <div class="author-avatar" style="background:linear-gradient(135deg,var(--electric),var(--cyan))">JM</div>
          <div>
            <div class="author-name">James Mitchell</div>
            <div class="author-role">COO, TechCorp Industries</div>
          </div>
        </div>
      </div>
      <div class="testi-card reveal" style="transition-delay:.1s">
        <div class="stars">★★★★★</div>
        <p class="testi-quote">"The AI lead qualification agent they built pays for itself 10× every quarter. Our sales team now only talks to prospects that actually want to buy."</p>
        <div class="testi-author">
          <div class="author-avatar" style="background:linear-gradient(135deg,var(--violet),var(--electric))">SR</div>
          <div>
            <div class="author-name">Sarah Reynolds</div>
            <div class="author-role">VP Sales, GrowthLabs</div>
          </div>
        </div>
      </div>
      <div class="testi-card reveal" style="transition-delay:.2s">
        <div class="stars">★★★★★</div>
        <p class="testi-quote">"Fast, professional, and genuinely innovative. Nexiary didn't just implement automation — they redesigned how we think about our processes entirely."</p>
        <div class="testi-author">
          <div class="author-avatar" style="background:linear-gradient(135deg,var(--cyan),var(--mint))">DK</div>
          <div>
            <div class="author-name">David Kim</div>
            <div class="author-role">Founder, Synthex AI</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CTA -->
<section id="cta">
  <div class="cta-bg-orb cta-orb-1"></div>
  <div class="cta-bg-orb cta-orb-2"></div>
  <div style="position:relative;z-index:1;">
    <div class="section-label">Get Started</div>
    <h2 class="section-title" style="max-width:620px;margin:0 auto 20px;">Ready to Automate <span>What Slows You Down?</span></h2>
    <p class="section-sub">Book a free 30-minute strategy call. We'll identify your top 3 automation opportunities and show you exactly what's possible.</p>
    <div class="cta-actions">
      <a href="#" class="btn-white">Book a Free Strategy Call →</a>
      <a href="#" class="btn-ghost">View All Services</a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-top">
      <div class="footer-brand">
        <div class="footer-logo">
          <div class="footer-logo-mark"></div>
          Nexiary Solutions
        </div>
        <p>AI automation agency helping businesses scale faster by replacing manual work with intelligent, self-improving systems.</p>
      </div>
      <div class="footer-col">
        <h5>Services</h5>
        <ul class="footer-links">
          <li><a href="#">AI Agent Development</a></li>
          <li><a href="#">Process Automation</a></li>
          <li><a href="#">Conversational AI</a></li>
          <li><a href="#">Document Intelligence</a></li>
          <li><a href="#">AI Analytics</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h5>Company</h5>
        <ul class="footer-links">
          <li><a href="#">About Us</a></li>
          <li><a href="#">Case Studies</a></li>
          <li><a href="#">Blog</a></li>
          <li><a href="#">Careers</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h5>Connect</h5>
        <ul class="footer-links">
          <li><a href="#">LinkedIn</a></li>
          <li><a href="#">Twitter / X</a></li>
          <li><a href="#">GitHub</a></li>
          <li><a href="#">hello@nexiary.com</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <div>© 2025 Nexiary Solutions Ltd. All rights reserved.</div>
      <div class="footer-badges">
        <div class="footer-badge">SOC 2 Type II</div>
        <div class="footer-badge">GDPR Compliant</div>
        <div class="footer-badge">ISO 27001</div>
      </div>
    </div>
  </div>
</footer>

<script>
  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });

  reveals.forEach(el => observer.observe(el));

  // Nav scroll effect
  const nav = document.querySelector('nav');
  window.addEventListener('scroll', () => {
    if (window.scrollY > 40) {
      nav.style.boxShadow = '0 2px 20px rgba(10,15,30,0.08)';
    } else {
      nav.style.boxShadow = 'none';
    }
  });
</script>
</body>
</html>
