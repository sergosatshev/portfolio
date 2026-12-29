<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Сергей Осташев — Программист из Перми</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --bg: #f7f8fc;
    --bg-2: #ffffff;
    --text: #0a0a1a;
    --muted: #475569;
    --muted-2: #94a3b8;
    --border: rgba(15, 23, 42, 0.08);
    --card: #ffffff;
    --violet: #7c3aed;
    --violet-2: #a855f7;
    --cyan: #0891b2;
    --pink: #ec4899;
    --blue: #3b82f6;
    --gold: #f59e0b;
    --green: #10b981;
    --danger: #ef4444;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Inter', system-ui, -apple-system, sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
    -webkit-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    user-select: none;
    -webkit-touch-callout: none;
  }

  input, textarea, [contenteditable] {
    -webkit-user-select: text;
    -moz-user-select: text;
    -ms-user-select: text;
    user-select: text;
  }

  h1, h2, h3, h4 { font-family: 'Space Grotesk', sans-serif; letter-spacing: -0.02em; line-height: 1.15; }

  ::selection { background: var(--violet); color: #fff; }

  ::-webkit-scrollbar { width: 10px; }
  ::-webkit-scrollbar-track { background: #eef1f8; }
  ::-webkit-scrollbar-thumb {
    background: linear-gradient(180deg, var(--violet), var(--cyan));
    border-radius: 10px;
  }

  /* ========= ФОН ========= */
  .bg-orbs {
    position: fixed; inset: 0; z-index: 0; pointer-events: none; overflow: hidden;
  }
  .orb {
    position: absolute; border-radius: 50%;
    filter: blur(90px); opacity: 0.55;
    animation: floatOrb 18s ease-in-out infinite;
  }
  .orb-1 { width: 560px; height: 560px; top: -180px; left: -140px; background: radial-gradient(circle, rgba(124, 58, 237, 0.55), transparent 70%); }
  .orb-2 { width: 500px; height: 500px; top: 25%; right: -170px; background: radial-gradient(circle, rgba(6, 182, 212, 0.5), transparent 70%); animation-delay: -6s; }
  .orb-3 { width: 460px; height: 460px; bottom: -140px; left: 20%; background: radial-gradient(circle, rgba(236, 72, 153, 0.45), transparent 70%); animation-delay: -12s; }
  .orb-4 { width: 360px; height: 360px; top: 55%; left: 5%; background: radial-gradient(circle, rgba(245, 158, 11, 0.42), transparent 70%); animation-delay: -3s; }
  @keyframes floatOrb {
    0%, 100% { transform: translate(0, 0) scale(1); }
    50% { transform: translate(40px, -50px) scale(1.15); }
  }

  .bg-grid {
    position: fixed; inset: 0; z-index: 1; pointer-events: none; opacity: 0.35;
    background-image:
      linear-gradient(rgba(124, 58, 237, 0.06) 1px, transparent 1px),
      linear-gradient(90deg, rgba(124, 58, 237, 0.06) 1px, transparent 1px);
    background-size: 60px 60px;
    mask-image: radial-gradient(ellipse at center, #000 30%, transparent 75%);
    -webkit-mask-image: radial-gradient(ellipse at center, #000 30%, transparent 75%);
  }

  main { position: relative; z-index: 10; }
  .container { max-width: 1180px; margin: 0 auto; padding: 0 32px; }

  /* ========= НАВИГАЦИЯ ========= */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    z-index: 100;
    padding: 14px 32px;
    display: flex; justify-content: space-between; align-items: center;
    backdrop-filter: blur(24px);
    background: rgba(255, 255, 255, 0.72);
    border-bottom: 1px solid var(--border);
  }
  .logo {
    display: flex; align-items: center; gap: 12px;
    font-family: 'Space Grotesk', sans-serif;
    font-weight: 700; font-size: 17px;
  }
  .logo-badge {
    width: 36px; height: 36px; border-radius: 10px;
    background: linear-gradient(135deg, var(--violet), var(--cyan));
    display: grid; place-items: center;
    font-weight: 800; font-size: 15px; color: #fff;
    box-shadow: 0 8px 24px rgba(124, 58, 237, 0.35);
  }
  nav ul { display: flex; gap: 4px; list-style: none; }
  nav ul a {
    color: var(--muted); text-decoration: none;
    padding: 9px 16px; border-radius: 9px;
    font-size: 14px; font-weight: 500;
    transition: all 0.25s;
  }
  nav ul a:hover { color: var(--text); background: rgba(124, 58, 237, 0.08); }
  .nav-tg {
    padding: 10px 20px; border-radius: 10px;
    background: linear-gradient(135deg, var(--violet), var(--cyan));
    color: #fff !important; font-weight: 600;
    text-decoration: none;
    box-shadow: 0 8px 26px rgba(124, 58, 237, 0.4);
    transition: all 0.25s;
  }
  .nav-tg:hover { transform: translateY(-2px); box-shadow: 0 12px 34px rgba(124, 58, 237, 0.55); }

  /* ========= HERO ========= */
  .hero {
    min-height: 100vh;
    display: flex; flex-direction: column; justify-content: center;
    padding: 130px 32px 70px;
    max-width: 1180px; margin: 0 auto;
    position: relative;
  }
  .hero-grid {
    display: grid; grid-template-columns: 1fr auto; gap: 50px; align-items: center;
  }
  .badge {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 8px 16px; border-radius: 100px;
    background: rgba(124, 58, 237, 0.08);
    border: 1px solid rgba(124, 58, 237, 0.25);
    color: var(--violet);
    font-size: 13px; font-weight: 600;
    margin-bottom: 26px;
    box-shadow: 0 4px 16px rgba(124, 58, 237, 0.1);
  }
  .badge-dot {
    width: 7px; height: 7px; border-radius: 50%;
    background: var(--green); box-shadow: 0 0 10px var(--green);
    animation: pulseDot 2s ease-in-out infinite;
  }
  @keyframes pulseDot { 0%,100% { opacity: 1; } 50% { opacity: 0.4; } }

  .hero h1 {
    font-size: clamp(42px, 6.5vw, 86px);
    font-weight: 700; line-height: 1;
    margin-bottom: 24px;
    letter-spacing: -0.035em;
    color: var(--text);
  }
  .hero h1 .grad {
    background: linear-gradient(120deg, var(--violet) 0%, var(--blue) 35%, var(--cyan) 65%, var(--pink) 100%);
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
    background-size: 200% 200%;
    animation: gradientShift 8s ease infinite;
  }
  @keyframes gradientShift {
    0%, 100% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
  }
  .hero-sub {
    font-size: clamp(16px, 1.5vw, 19px);
    color: var(--muted);
    max-width: 620px; margin-bottom: 36px;
    line-height: 1.65;
  }
  .hero-cta { display: flex; gap: 14px; flex-wrap: wrap; }

  .btn {
    display: inline-flex; align-items: center; gap: 9px;
    padding: 16px 28px; border-radius: 13px;
    font-size: 15px; font-weight: 600;
    text-decoration: none; cursor: pointer;
    border: none; font-family: inherit;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  }
  .btn-primary {
    background: linear-gradient(135deg, var(--violet), var(--cyan));
    color: #fff;
    box-shadow: 0 12px 32px rgba(124, 58, 237, 0.4);
  }
  .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 18px 46px rgba(124, 58, 237, 0.55); }
  .btn-secondary {
    background: #fff;
    border: 1px solid var(--border);
    color: var(--text);
    box-shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
  }
  .btn-secondary:hover { transform: translateY(-3px); border-color: rgba(124, 58, 237, 0.35); box-shadow: 0 8px 24px rgba(124, 58, 237, 0.15); }

  /* Аватар */
  .avatar-wrap {
    position: relative;
    width: 280px; height: 280px;
    display: grid; place-items: center;
    animation: float 6s ease-in-out infinite;
  }
  @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-14px); } }
  .avatar-ring {
    position: absolute; inset: 0; border-radius: 50%;
    background: conic-gradient(from 0deg, var(--violet), var(--cyan), var(--pink), var(--gold), var(--green), var(--violet));
    animation: spin 12s linear infinite;
    filter: blur(3px);
    opacity: 0.85;
  }
  @keyframes spin { to { transform: rotate(360deg); } }
  .avatar {
    position: relative;
    width: 250px; height: 250px; border-radius: 50%;
    background: linear-gradient(135deg, #ffffff, #f3f1ff);
    display: grid; place-items: center;
    font-family: 'Space Grotesk', sans-serif;
    font-size: 96px; font-weight: 700;
    box-shadow: inset 0 0 50px rgba(124, 58, 237, 0.15), 0 20px 60px rgba(124, 58, 237, 0.25);
    border: 4px solid #ffffff;
  }
  .avatar span {
    background: linear-gradient(135deg, var(--violet), var(--cyan));
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  /* Статистика */
  .stats {
    display: grid; grid-template-columns: repeat(4, 1fr);
    gap: 16px;
    margin-top: 70px;
  }
  .stat {
    background: #fff;
    padding: 26px 22px;
    border-radius: 20px;
    border: 1px solid var(--border);
    transition: all 0.4s;
    box-shadow: 0 4px 20px rgba(15, 23, 42, 0.04);
    position: relative;
    overflow: hidden;
  }
  .stat::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 3px;
    background: linear-gradient(90deg, var(--violet), var(--cyan), var(--pink));
    opacity: 0;
    transition: opacity 0.4s;
  }
  .stat:hover { transform: translateY(-4px); box-shadow: 0 12px 32px rgba(124, 58, 237, 0.15); border-color: rgba(124, 58, 237, 0.2); }
  .stat:hover::before { opacity: 1; }
  .stat-num {
    font-family: 'Space Grotesk', sans-serif;
    font-size: clamp(30px, 3.5vw, 42px); font-weight: 700;
    background: linear-gradient(135deg, var(--violet), var(--cyan));
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
    line-height: 1; margin-bottom: 8px;
  }
  .stat-label { font-size: 13.5px; color: var(--muted); font-weight: 500; }

  /* ========= СЕКЦИИ ========= */
  section { padding: 100px 0; position: relative; }

  .sec-head { text-align: center; margin-bottom: 60px; }
  .sec-tag {
    display: inline-block; padding: 6px 15px;
    border-radius: 100px;
    background: rgba(124, 58, 237, 0.08);
    border: 1px solid rgba(124, 58, 237, 0.22);
    color: var(--violet);
    font-size: 12px; font-weight: 700;
    letter-spacing: 1.4px; text-transform: uppercase;
    margin-bottom: 18px;
  }
  .sec-title {
    font-size: clamp(30px, 4vw, 48px);
    font-weight: 700; margin-bottom: 14px;
    letter-spacing: -0.03em;
    color: var(--text);
  }
  .sec-title .grad {
    background: linear-gradient(135deg, var(--violet), var(--cyan) 60%, var(--pink));
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .sec-sub {
    font-size: 16.5px; color: var(--muted);
    max-width: 620px; margin: 0 auto; line-height: 1.65;
  }

  /* ========= КАРТОЧКИ ========= */
  .grid-2 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; }
  .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }

  .card {
    padding: 30px;
    border-radius: 20px;
    background: var(--card);
    border: 1px solid var(--border);
    transition: all 0.45s cubic-bezier(0.4, 0, 0.2, 1);
    position: relative; overflow: hidden;
    box-shadow: 0 4px 20px rgba(15, 23, 42, 0.04);
  }
  .card::before {
    content: '';
    position: absolute; top: 0; left: -100%;
    width: 100%; height: 100%;
    background: linear-gradient(90deg, transparent, rgba(124, 58, 237, 0.06), transparent);
    transition: left 0.7s;
  }
  .card:hover::before { left: 100%; }
  .card:hover {
    transform: translateY(-6px);
    border-color: rgba(124, 58, 237, 0.25);
    box-shadow: 0 24px 60px rgba(124, 58, 237, 0.18);
  }
  .card-icon {
    width: 56px; height: 56px;
    border-radius: 16px;
    display: grid; place-items: center;
    font-size: 24px;
    margin-bottom: 20px;
    background: linear-gradient(135deg, rgba(124, 58, 237, 0.12), rgba(6, 182, 212, 0.12));
    border: 1px solid rgba(124, 58, 237, 0.15);
    box-shadow: 0 6px 18px rgba(124, 58, 237, 0.08);
  }
  .card h3 { font-size: 19px; font-weight: 600; margin-bottom: 10px; color: var(--text); }
  .card p { font-size: 14.5px; color: var(--muted); line-height: 1.65; }

  /* ========= СТЕК ========= */
  .stack-group {
    padding: 26px;
    border-radius: 18px;
    background: var(--card);
    border: 1px solid var(--border);
    transition: all 0.35s;
    box-shadow: 0 4px 20px rgba(15, 23, 42, 0.04);
  }
  .stack-group:hover { border-color: rgba(6, 182, 212, 0.3); transform: translateY(-3px); box-shadow: 0 12px 30px rgba(6, 182, 212, 0.12); }
  .stack-group h4 {
    font-size: 13px; font-weight: 700;
    color: var(--cyan);
    letter-spacing: 1.2px; text-transform: uppercase;
    margin-bottom: 16px;
  }
  .chips { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip {
    padding: 7px 14px;
    border-radius: 100px;
    background: #f8f9fc;
    border: 1px solid var(--border);
    font-size: 13px; font-weight: 500;
    color: var(--text);
    transition: all 0.25s;
  }
  .chip:hover {
    background: rgba(124, 58, 237, 0.1);
    border-color: rgba(124, 58, 237, 0.35);
    color: var(--violet);
    transform: translateY(-2px);
  }

  /* ========= ПРОЕКТЫ ========= */
  .project {
    padding: 28px;
    border-radius: 20px;
    background: var(--card);
    border: 1px solid var(--border);
    transition: all 0.45s;
    display: flex; flex-direction: column;
    box-shadow: 0 4px 20px rgba(15, 23, 42, 0.04);
  }
  .project:hover {
    transform: translateY(-6px);
    border-color: rgba(236, 72, 153, 0.3);
    box-shadow: 0 24px 60px rgba(236, 72, 153, 0.18);
  }
  .project-top {
    display: flex; justify-content: space-between; align-items: flex-start;
    margin-bottom: 18px;
  }
  .project-emoji {
    width: 56px; height: 56px;
    border-radius: 15px;
    display: grid; place-items: center;
    font-size: 26px;
    background: linear-gradient(135deg, rgba(236, 72, 153, 0.14), rgba(124, 58, 237, 0.14));
    border: 1px solid rgba(236, 72, 153, 0.15);
  }
  .project-year {
    font-size: 12.5px; font-weight: 600;
    color: var(--muted-2);
    padding: 4px 10px;
    border-radius: 8px;
    background: #f8f9fc;
  }
  .project h3 { font-size: 19px; font-weight: 600; margin-bottom: 10px; color: var(--text); }
  .project-desc { font-size: 14.5px; color: var(--muted); line-height: 1.6; margin-bottom: 16px; flex: 1; }
  .project-result {
    display: flex; align-items: center; gap: 10px;
    padding: 12px 14px;
    border-radius: 12px;
    background: rgba(16, 185, 129, 0.08);
    border: 1px solid rgba(16, 185, 129, 0.22);
    color: #047857;
    font-size: 13.5px; font-weight: 500;
    margin-bottom: 16px;
  }
  .project-result strong { color: var(--green); font-weight: 700; }
  .project-tags { display: flex; flex-wrap: wrap; gap: 6px; }
  .project-tag {
    padding: 5px 11px;
    border-radius: 100px;
    font-size: 11.5px; font-weight: 600;
    background: rgba(124, 58, 237, 0.08);
    color: var(--violet);
    border: 1px solid rgba(124, 58, 237, 0.18);
  }

  /* ========= ШАГИ ========= */
  .steps { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
  .step {
    padding: 26px 22px;
    border-radius: 18px;
    background: var(--card);
    border: 1px solid var(--border);
    transition: all 0.4s;
    position: relative;
    box-shadow: 0 4px 20px rgba(15, 23, 42, 0.04);
  }
  .step:hover { transform: translateY(-5px); border-color: rgba(245, 158, 11, 0.3); box-shadow: 0 12px 30px rgba(245, 158, 11, 0.15); }
  .step-num {
    font-family: 'Space Grotesk', sans-serif;
    font-size: 40px; font-weight: 700;
    background: linear-gradient(135deg, var(--gold), var(--pink));
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
    line-height: 1; margin-bottom: 14px;
  }
  .step h4 { font-size: 16px; font-weight: 600; margin-bottom: 8px; color: var(--text); }
  .step p { font-size: 13.5px; color: var(--muted); line-height: 1.55; }

  /* ========= ОТЗЫВЫ ========= */
  .testimonial {
    padding: 30px;
    border-radius: 20px;
    background: var(--card);
    border: 1px solid var(--border);
    transition: all 0.45s;
    box-shadow: 0 4px 20px rgba(15, 23, 42, 0.04);
    position: relative;
  }
  .testimonial:hover { transform: translateY(-6px); box-shadow: 0 24px 60px rgba(59, 130, 246, 0.15); border-color: rgba(59, 130, 246, 0.25); }
  .testimonial-quote {
    font-size: 46px; line-height: 1;
    color: var(--violet); opacity: 0.3;
    font-family: Georgia, serif;
    margin-bottom: 8px;
  }
  .testimonial p {
    font-size: 15px; color: var(--text);
    line-height: 1.65; margin-bottom: 22px;
    font-weight: 500;
  }
  .testimonial-author {
    display: flex; align-items: center; gap: 12px;
    padding-top: 20px; border-top: 1px solid var(--border);
  }
  .testimonial-avatar {
    width: 46px; height: 46px; border-radius: 50%;
    display: grid; place-items: center;
    font-weight: 700; font-size: 16px; color: #fff;
    background: linear-gradient(135deg, var(--violet), var(--cyan));
  }
  .testimonial-name { font-size: 14.5px; font-weight: 600; color: var(--text); }
  .testimonial-role { font-size: 12.5px; color: var(--muted-2); }
  .testimonial-stars { color: var(--gold); font-size: 14px; letter-spacing: 2px; margin-bottom: 4px; }

  /* ========= КОНТАКТ ========= */
  .contact-box {
    border-radius: 28px;
    padding: 60px 44px;
    background: linear-gradient(135deg, rgba(124, 58, 237, 0.08), rgba(6, 182, 212, 0.08), rgba(236, 72, 153, 0.08));
    border: 1px solid rgba(124, 58, 237, 0.2);
    text-align: center;
    position: relative; overflow: hidden;
    box-shadow: 0 20px 60px rgba(124, 58, 237, 0.12);
  }
  .contact-box::before {
    content: '';
    position: absolute; inset: -50%;
    background: conic-gradient(from 0deg, transparent, rgba(124, 58, 237, 0.12), transparent, rgba(6, 182, 212, 0.12), transparent, rgba(236, 72, 153, 0.12), transparent);
    animation: spin 16s linear infinite;
  }
  .contact-box > * { position: relative; z-index: 1; }
  .contact-box h2 {
    font-size: clamp(28px, 4vw, 46px);
    font-weight: 700; margin-bottom: 16px;
    letter-spacing: -0.03em; color: var(--text);
  }
  .contact-box h2 .grad {
    background: linear-gradient(135deg, var(--violet), var(--cyan) 60%, var(--pink));
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .contact-box > p {
    font-size: 17px; color: var(--muted);
    max-width: 560px; margin: 0 auto 34px;
    line-height: 1.65;
  }
  .contact-actions {
    display: flex; gap: 14px; justify-content: center; flex-wrap: wrap;
    margin-bottom: 36px;
  }
  .contact-facts {
    display: flex; gap: 30px; justify-content: center; flex-wrap: wrap;
    padding-top: 30px; border-top: 1px solid rgba(124, 58, 237, 0.15);
  }
  .contact-fact {
    display: flex; align-items: center; gap: 10px;
    font-size: 14.5px; color: var(--muted);
  }
  .contact-fact strong { color: var(--text); font-weight: 600; }

  /* ========= ФУТЕР ========= */
  footer {
    position: relative; z-index: 10;
    padding: 40px 32px;
    border-top: 1px solid var(--border);
    background: rgba(255, 255, 255, 0.6);
    backdrop-filter: blur(20px);
    text-align: center;
    font-size: 13.5px;
    color: var(--muted-2);
  }
  footer a { color: var(--violet); text-decoration: none; font-weight: 600; }
  footer a:hover { color: var(--cyan); }

  /* ========= АНИМАЦИИ ========= */
  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.75s ease, transform 0.75s cubic-bezier(0.4, 0, 0.2, 1);
  }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  /* ========= ИГРА-ПАСХАЛКА ========= */
  .game-fab {
    position: fixed; bottom: 24px; right: 24px;
    width: 60px; height: 60px; border-radius: 50%;
    background: linear-gradient(135deg, var(--violet), var(--cyan));
    border: none; cursor: pointer;
    display: grid; place-items: center;
    font-size: 26px;
    box-shadow: 0 12px 32px rgba(124, 58, 237, 0.45), 0 0 0 4px rgba(255, 255, 255, 0.9);
    z-index: 200;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    animation: fabPulse 3s ease-in-out infinite;
  }
  @keyframes fabPulse {
    0%, 100% { box-shadow: 0 12px 32px rgba(124, 58, 237, 0.45), 0 0 0 4px rgba(255, 255, 255, 0.9); }
    50% { box-shadow: 0 12px 40px rgba(124, 58, 237, 0.7), 0 0 0 8px rgba(124, 58, 237, 0.2); }
  }
  .game-fab:hover { transform: scale(1.1) rotate(-10deg); }

  .game-modal {
    position: fixed; inset: 0; z-index: 1000;
    background: rgba(15, 23, 42, 0.6);
    backdrop-filter: blur(8px);
    display: none; align-items: center; justify-content: center;
    padding: 20px;
    animation: fadeIn 0.3s ease;
  }
  .game-modal.show { display: flex; }
  @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

  .game-content {
    background: #fff;
    border-radius: 24px;
    padding: 28px;
    width: 100%; max-width: 480px;
    box-shadow: 0 30px 80px rgba(15, 23, 42, 0.3);
    animation: slideUp 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  }
  @keyframes slideUp {
    from { transform: translateY(30px) scale(0.95); opacity: 0; }
    to { transform: translateY(0) scale(1); opacity: 1; }
  }
  .game-header {
    display: flex; justify-content: space-between; align-items: center;
    margin-bottom: 20px;
  }
  .game-header h3 {
    font-size: 20px; font-weight: 700;
    background: linear-gradient(135deg, var(--violet), var(--cyan));
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .game-close {
    width: 36px; height: 36px; border-radius: 10px;
    background: #f8f9fc; border: none; cursor: pointer;
    font-size: 20px; color: var(--muted);
    transition: all 0.2s;
  }
  .game-close:hover { background: #fee2e2; color: #dc2626; }

  .game-stats {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 10px; margin-bottom: 16px;
  }
  .game-stat {
    padding: 12px; border-radius: 12px;
    background: #f8f9fc;
    text-align: center;
  }
  .game-stat-label { font-size: 11px; color: var(--muted-2); text-transform: uppercase; letter-spacing: 1px; font-weight: 600; }
  .game-stat-val { font-family: 'Space Grotesk', sans-serif; font-size: 22px; font-weight: 700; color: var(--text); }

  .game-area {
    position: relative;
    width: 100%; height: 320px;
    background: linear-gradient(135deg, #fafbff, #f0f4ff);
    border-radius: 16px;
    border: 2px dashed rgba(124, 58, 237, 0.2);
    overflow: hidden;
  }
  .game-dot {
    position: absolute;
    width: 54px; height: 54px; border-radius: 50%;
    background: linear-gradient(135deg, var(--pink), var(--violet));
    cursor: pointer;
    display: none;
    box-shadow: 0 8px 24px rgba(236, 72, 153, 0.5);
    transition: transform 0.15s;
    animation: dotPulse 1s ease-in-out infinite;
  }
  @keyframes dotPulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.08); }
  }
  .game-dot:hover { transform: scale(1.2); }

  .game-overlay {
    position: absolute; inset: 0;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 16px; text-align: center;
    padding: 20px;
  }
  .game-overlay.hidden { display: none; }
  .game-overlay p { color: var(--muted); font-size: 15px; }
  .game-overlay .btn { padding: 12px 24px; font-size: 14px; }
  .game-final-score {
    font-family: 'Space Grotesk', sans-serif;
    font-size: 56px; font-weight: 700;
    background: linear-gradient(135deg, var(--violet), var(--cyan));
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
    line-height: 1;
  }
  .game-new-record {
    padding: 6px 14px; border-radius: 100px;
    background: linear-gradient(135deg, var(--gold), var(--pink));
    color: #fff; font-size: 12px; font-weight: 700;
    letter-spacing: 1px;
  }

  /* ========= EASTER EGG MODAL ========= */
  .easter-egg {
    position: fixed; inset: 0; z-index: 2000;
    background: rgba(15, 23, 42, 0.75);
    backdrop-filter: blur(10px);
    display: none; align-items: center; justify-content: center;
    padding: 20px;
  }
  .easter-egg.show { display: flex; animation: fadeIn 0.3s ease; }
  .easter-egg-content {
    background: linear-gradient(135deg, #fff, #f8f9fc);
    border-radius: 28px;
    padding: 50px 40px;
    max-width: 440px;
    text-align: center;
    box-shadow: 0 30px 90px rgba(124, 58, 237, 0.4);
    border: 2px solid rgba(124, 58, 237, 0.2);
    animation: slideUp 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  }
  .easter-egg-emoji { font-size: 64px; margin-bottom: 18px; display: block; }
  .easter-egg-content h3 {
    font-size: 26px; font-weight: 700; margin-bottom: 12px;
    background: linear-gradient(135deg, var(--violet), var(--cyan), var(--pink));
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .easter-egg-content p { color: var(--muted); font-size: 15px; line-height: 1.65; }

  /* ========= УВЕДОМЛЕНИЕ О КОПИРОВАНИИ ========= */
  .copy-toast {
    position: fixed;
    top: 24px;
    left: 50%;
    transform: translate(-50%, -150%);
    padding: 14px 26px;
    border-radius: 14px;
    background: #fff;
    border: 1px solid rgba(239, 68, 68, 0.25);
    box-shadow: 0 20px 60px rgba(239, 68, 68, 0.25), 0 4px 16px rgba(15, 23, 42, 0.1);
    color: var(--text);
    font-size: 14.5px;
    font-weight: 600;
    z-index: 5000;
    display: flex;
    align-items: center;
    gap: 10px;
    opacity: 0;
    pointer-events: none;
    transition: transform 0.45s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.35s ease;
    max-width: calc(100vw - 40px);
    white-space: nowrap;
  }
  .copy-toast.show {
    transform: translate(-50%, 0);
    opacity: 1;
  }
  .copy-toast-icon {
    font-size: 20px;
    line-height: 1;
    flex-shrink: 0;
  }
  @media (max-width: 620px) {
    .copy-toast { font-size: 13px; padding: 12px 20px; }
  }

  /* ========= АДАПТИВ ========= */
  @media (max-width: 960px) {
    .hero-grid { grid-template-columns: 1fr; text-align: center; }
    .avatar-wrap { margin: 0 auto; width: 220px; height: 220px; }
    .avatar { width: 195px; height: 195px; font-size: 72px; }
    .hero-cta { justify-content: center; }
    .hero-sub { margin-left: auto; margin-right: auto; }
    .stats { grid-template-columns: repeat(2, 1fr); }
    .grid-3, .steps { grid-template-columns: repeat(2, 1fr); }
    nav ul { display: none; }
  }
  @media (max-width: 620px) {
    .container, .hero { padding-left: 20px; padding-right: 20px; }
    nav { padding: 12px 20px; }
    section { padding: 70px 0; }
    .hero { padding-top: 110px; }
    .grid-2, .grid-3, .steps { grid-template-columns: 1fr; }
    .contact-box { padding: 44px 24px; }
    .contact-actions { flex-direction: column; }
    .contact-actions .btn { justify-content: center; }
    .game-fab { width: 54px; height: 54px; font-size: 22px; bottom: 16px; right: 16px; }
    .game-content { padding: 20px; }
    .game-area { height: 280px; }
  }
</style>
</head>
<body>

<!-- ФОН -->
<div class="bg-orbs">
  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
  <div class="orb orb-3"></div>
  <div class="orb orb-4"></div>
</div>
<div class="bg-grid"></div>

<!-- УВЕДОМЛЕНИЕ О КОПИРОВАНИИ -->
<div class="copy-toast" id="copyToast">
  <span class="copy-toast-icon">🚫</span>
  <span>Текст скопировать нельзя</span>
</div>

<!-- НАВИГАЦИЯ -->
<nav>
  <div class="logo">
    <div class="logo-badge">СО</div>
    <span>Сергей Осташев</span>
  </div>
  <ul>
    <li><a href="#about">Обо мне</a></li>
    <li><a href="#skills">Навыки</a></li>
    <li><a href="#projects">Проекты</a></li>
    <li><a href="#work">Как работаю</a></li>
    <li><a href="#reviews">Отзывы</a></li>
    <li><a href="#contact">Контакты</a></li>
  </ul>
  <a class="nav-tg" href="https://t.me/deprewww" target="_blank" rel="noopener">Написать в Telegram</a>
</nav>

<main>

  <!-- HERO -->
  <section class="hero">
    <div class="hero-grid">
      <div>
        <div class="badge">
          <span class="badge-dot"></span>
          Программист · 7 лет опыта · Пермь
        </div>
        <h1>
          <span class="grad">Сергей Осташев</span><br>
          делаю сайты<br>
          и приложения
        </h1>
        <p class="hero-sub">
          Простыми словами: превращаю идеи в работающие цифровые продукты.
          Пишу код для сайтов, веб-приложений и мобильных приложений.
          Отвечаю понятно, без сложных терминов, и довожу проект до конца.
        </p>
        <div class="hero-cta">
          <a class="btn btn-primary" href="https://t.me/deprewww" target="_blank" rel="noopener">
            💬 Написать в Telegram
          </a>
          <a class="btn btn-secondary" href="#projects">
            Посмотреть проекты →
          </a>
        </div>
      </div>
      <div class="avatar-wrap">
        <div class="avatar-ring"></div>
        <div class="avatar"><span>СО</span></div>
      </div>
    </div>

    <!-- СТАТИСТИКА -->
    <div class="stats reveal">
      <div class="stat">
        <div class="stat-num" data-target="7">0</div>
        <div class="stat-label">лет в разработке</div>
      </div>
      <div class="stat">
        <div class="stat-num" data-target="60">0</div>
        <div class="stat-label">завершённых проектов</div>
      </div>
      <div class="stat">
        <div class="stat-num" data-target="40">0</div>
        <div class="stat-label">довольных клиентов</div>
      </div>
      <div class="stat">
        <div class="stat-num" data-target="100">0</div>
        <div class="stat-label">% сдано в срок</div>
      </div>
    </div>
  </section>

  <!-- ОБО МНЕ -->
  <section id="about">
    <div class="container">
      <div class="sec-head reveal">
        <div class="sec-tag">Чем я занимаюсь</div>
        <h2 class="sec-title">Делаю <span class="grad">три вещи</span> и делаю их хорошо</h2>
        <p class="sec-sub">Не распыляюсь на всё подряд — фокусируюсь на том, что умею лучше всего</p>
      </div>

      <div class="grid-3">
        <div class="card reveal">
          <div class="card-icon">🌐</div>
          <h3>Сайты</h3>
          <p>От визитки на одну страницу до крупного портала.
             Быстро загружаются, выглядят современно, удобно с телефона.
             Бизнес получает клиентов — вы получаете сайт, которым гордитесь.</p>
        </div>
        <div class="card reveal">
          <div class="card-icon">⚙️</div>
          <h3>Веб-приложения</h3>
          <p>Личные кабинеты, CRM, системы записи, интернет-магазины.
             Всё, что требует не просто «показать информацию», а работать
             как сервис — с логинами, оплатой, базой данных.</p>
        </div>
        <div class="card reveal">
          <div class="card-icon">📱</div>
          <h3>Мобильные приложения</h3>
          <p>Приложения для iOS и Android. Один код — работает на обеих
             платформах. Публикация в App Store и Google Play включена.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- НАВЫКИ -->
  <section id="skills">
    <div class="container">
      <div class="sec-head reveal">
        <div class="sec-tag">Инструменты</div>
        <h2 class="sec-title">Технологии, с которыми <span class="grad">работаю</span></h2>
        <p class="sec-sub">Не гонюсь за модой — выбираю то, что реально решает задачу</p>
      </div>

      <div class="grid-2">
        <div class="stack-group reveal">
          <h4>🌐 Сайты и интерфейсы</h4>
          <div class="chips">
            <span class="chip">React</span>
            <span class="chip">Next.js</span>
            <span class="chip">Vue</span>
            <span class="chip">TypeScript</span>
            <span class="chip">Tailwind</span>
            <span class="chip">HTML / CSS</span>
            <span class="chip">Framer Motion</span>
          </div>
        </div>
        <div class="stack-group reveal">
          <h4>⚙️ Сервер и базы данных</h4>
          <div class="chips">
            <span class="chip">Node.js</span>
            <span class="chip">Python</span>
            <span class="chip">PostgreSQL</span>
            <span class="chip">MongoDB</span>
            <span class="chip">Redis</span>
            <span class="chip">REST API</span>
            <span class="chip">GraphQL</span>
          </div>
        </div>
        <div class="stack-group reveal">
          <h4>📱 Мобильные приложения</h4>
          <div class="chips">
            <span class="chip">React Native</span>
            <span class="chip">Flutter</span>
            <span class="chip">iOS / Android</span>
            <span class="chip">App Store</span>
            <span class="chip">Google Play</span>
          </div>
        </div>
        <div class="stack-group reveal">
          <h4>🚀 Запуск и поддержка</h4>
          <div class="chips">
            <span class="chip">Docker</span>
            <span class="chip">AWS</span>
            <span class="chip">CI/CD</span>
            <span class="chip">Nginx</span>
            <span class="chip">Git</span>
            <span class="chip">Мониторинг</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ПРОЕКТЫ -->
  <section id="projects">
    <div class="container">
      <div class="sec-head reveal">
        <div class="sec-tag">Портфолио</div>
        <h2 class="sec-title">Проекты, <span class="grad">которые работают</span></h2>
        <p class="sec-sub">Показываю не «красивые картинки», а результат: что сделал и что это дало бизнесу</p>
      </div>

      <div class="grid-2">
        <div class="project reveal">
          <div class="project-top">
            <div class="project-emoji">🦷</div>
            <div class="project-year">2024</div>
          </div>
          <h3>CRM для сети стоматологий</h3>
          <p class="project-desc">
            Система управления записями для 5 клиник и 200+ сотрудников.
            Пациент записывается онлайн, врач видит расписание, администратор
            получает напоминания. Всё в одном окне.
          </p>
          <div class="project-result">
            📉 <span>Время записи пациента <strong>сократилось в 3 раза</strong></span>
          </div>
          <div class="project-tags">
            <span class="project-tag">React</span>
            <span class="project-tag">Node.js</span>
            <span class="project-tag">PostgreSQL</span>
          </div>
        </div>

        <div class="project reveal">
          <div class="project-top">
            <div class="project-emoji">🛋️</div>
            <div class="project-year">2024</div>
          </div>
          <h3>Интернет-магазин мебели</h3>
          <p class="project-desc">
            Магазин с 15 000 товаров, фильтрами по размерам и цветам,
            корзиной и оплатой. Интегрирован со складом и службой доставки.
            Выдерживает 100+ заказов в день.
          </p>
          <div class="project-result">
            ⚡ <span>Сайт стал быстрее <strong>на 70%</strong> после переработки</span>
          </div>
          <div class="project-tags">
            <span class="project-tag">Next.js</span>
            <span class="project-tag">Stripe</span>
            <span class="project-tag">Redis</span>
          </div>
        </div>

        <div class="project reveal">
          <div class="project-top">
            <div class="project-emoji">🛵</div>
            <div class="project-year">2023</div>
          </div>
          <h3>Приложение доставки еды</h3>
          <p class="project-desc">
            Мобильное приложение для локальной службы доставки:
            каталог, корзина, онлайн-оплата, отслеживание курьера
            на карте. Доступно в App Store и Google Play.
          </p>
          <div class="project-result">
            📲 <span><strong>50 000+ установок</strong> и оценка 4.8 в сторах</span>
          </div>
          <div class="project-tags">
            <span class="project-tag">React Native</span>
            <span class="project-tag">Node.js</span>
            <span class="project-tag">Firebase</span>
          </div>
        </div>

        <div class="project reveal">
          <div class="project-top">
            <div class="project-emoji">📊</div>
            <div class="project-year">2023</div>
          </div>
          <h3>Аналитика для сервиса доставки</h3>
          <p class="project-desc">
            Личный кабинет с графиками в реальном времени:
            заказы, выручка, нагрузка на курьеров. Руководство видит,
            где узкое место, и быстро реагирует.
          </p>
          <div class="project-result">
            📈 <span>Решения по загрузке курьеров принимаются <strong>быстрее в 5 раз</strong></span>
          </div>
          <div class="project-tags">
            <span class="project-tag">Vue 3</span>
            <span class="project-tag">D3.js</span>
            <span class="project-tag">GraphQL</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- КАК Я РАБОТАЮ -->
  <section id="work">
    <div class="container">
      <div class="sec-head reveal">
        <div class="sec-tag">Процесс</div>
        <h2 class="sec-title">Как проходит <span class="grad">работа</span></h2>
        <p class="sec-sub">Никаких сюрпризов — вы всегда знаете, что происходит на проекте</p>
      </div>

      <div class="steps">
        <div class="step reveal">
          <div class="step-num">01</div>
          <h4>Обсуждаем задачу</h4>
          <p>Разбираемся, что вам нужно и зачем. Без сложных терминов и воды.</p>
        </div>
        <div class="step reveal">
          <div class="step-num">02</div>
          <h4>Предлагаю решение</h4>
          <p>Честно говорю, что можно сделать, за какой срок и за сколько денег.</p>
        </div>
        <div class="step reveal">
          <div class="step-num">03</div>
          <h4>Делаю</h4>
          <p>Показываю прогресс каждую неделю. Вы видите, как проект растёт.</p>
        </div>
        <div class="step reveal">
          <div class="step-num">04</div>
          <h4>Сдаю и помогаю</h4>
          <p>Запускаем, обучаю команду и остаюсь на связи после сдачи проекта.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ОТЗЫВЫ -->
  <section id="reviews">
    <div class="container">
      <div class="sec-head reveal">
        <div class="sec-tag">Отзывы</div>
        <h2 class="sec-title">Что говорят <span class="grad">клиенты</span></h2>
        <p class="sec-sub">Реальные люди, реальные проекты, реальные результаты</p>
      </div>

      <div class="grid-3">
        <div class="testimonial reveal">
          <div class="testimonial-quote">"</div>
          <div class="testimonial-stars">★★★★★</div>
          <p>Сергей сделал CRM для наших клиник за 2 месяца. Всё чётко, без задержек. Администраторы в восторге — запись стала в 3 раза быстрее. Рекомендую!</p>
          <div class="testimonial-author">
            <div class="testimonial-avatar">АК</div>
            <div>
              <div class="testimonial-name">Анна Климова</div>
              <div class="testimonial-role">Директор сети стоматологий</div>
            </div>
          </div>
        </div>

        <div class="testimonial reveal">
          <div class="testimonial-quote">"</div>
          <div class="testimonial-stars">★★★★★</div>
          <p>Работали над интернет-магазином мебели. Сергей не просто написал код — он предложил, как улучшить процесс. Сайт стал быстрее в 2 раза, продажи выросли.</p>
          <div class="testimonial-author">
            <div class="testimonial-avatar">ДМ</div>
            <div>
              <div class="testimonial-name">Дмитрий Морозов</div>
              <div class="testimonial-role">Владелец мебельного магазина</div>
            </div>
          </div>
        </div>

        <div class="testimonial reveal">
          <div class="testimonial-quote">"</div>
          <div class="testimonial-stars">★★★★★</div>
          <p>Заказывали мобильное приложение для доставки. Получили не просто приложение, а готовый продукт с публикацией в сторах. 50 000 установок — это его заслуга.</p>
          <div class="testimonial-author">
            <div class="testimonial-avatar">ЕС</div>
            <div>
              <div class="testimonial-name">Елена Соколова</div>
              <div class="testimonial-role">Основатель службы доставки</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- КОНТАКТ -->
  <section id="contact">
    <div class="container">
      <div class="contact-box reveal">
        <h2>Давайте <span class="grad">поговорим</span></h2>
        <p>
          Расскажите, что хотите сделать — отвечу в течение пары часов.
          Первая консультация бесплатная, договоримся о задаче, сроках и стоимости.
        </p>
        <div class="contact-actions">
          <a class="btn btn-primary" href="https://t.me/deprewww" target="_blank" rel="noopener">
            💬 Написать в Telegram — @deprewww
          </a>
        </div>
        <div class="contact-facts">
          <div class="contact-fact">📍 <span>Город: <strong>Пермь</strong></span></div>
          <div class="contact-fact">💬 <span>Telegram: <strong>@deprewww</strong></span></div>
          <div class="contact-fact">🌍 <span>Работаю <strong>по всей России и миру</strong></span></div>
        </div>
      </div>
    </div>
  </section>

</main>

<footer>
  © 2025 Сергей Осташев · Программист из Перми · <a href="https://t.me/deprewww" target="_blank" rel="noopener">@deprewww</a>
</footer>

<!-- ========= ИГРА-ПАСХАЛКА ========= -->
<button class="game-fab" onclick="openGame()" title="Пасхалка 🎮">🎮</button>

<div class="game-modal" id="gameModal">
  <div class="game-content">
    <div class="game-header">
      <h3>🎮 Поймай точку</h3>
      <button class="game-close" onclick="closeGame()">×</button>
    </div>
    <div class="game-stats">
      <div class="game-stat">
        <div class="game-stat-label">Счёт</div>
        <div class="game-stat-val" id="score">0</div>
      </div>
      <div class="game-stat">
        <div class="game-stat-label">Время</div>
        <div class="game-stat-val"><span id="time">20</span>с</div>
      </div>
      <div class="game-stat">
        <div class="game-stat-label">Рекорд</div>
        <div class="game-stat-val" id="best">0</div>
      </div>
    </div>
    <div class="game-area" id="gameArea">
      <div class="game-dot" id="gameDot"></div>
      <div class="game-overlay" id="gameStart">
        <p>Кликай по точке как можно быстрее. Успей за 20 секунд!</p>
        <button class="btn btn-primary" onclick="startGame()">Начать игру</button>
      </div>
      <div class="game-overlay hidden" id="gameEnd">
        <div class="game-final-score" id="finalScore">0</div>
        <p>Ваш результат</p>
        <div class="game-new-record" id="newRecord" style="display:none;">🏆 Новый рекорд!</div>
        <button class="btn btn-primary" onclick="startGame()">Играть ещё</button>
      </div>
    </div>
  </div>
</div>

<!-- ========= EASTER EGG ========= -->
<div class="easter-egg" id="easterEgg">
  <div class="easter-egg-content">
    <span class="easter-egg-emoji">🎉</span>
    <h3>Пасхалка найдена!</h3>
    <p>Ты ввёл секретный код Konami. Респект! 🚀<br>Раз ты здесь — напиши мне в Telegram, обсудим твой проект.</p>
  </div>
</div>

<script>
  /* ===== ЗАЩИТА ОТ КОПИРОВАНИЯ ===== */
  const copyToast = document.getElementById('copyToast');
  let toastTimer = null;

  function showCopyToast() {
    copyToast.classList.add('show');
    if (toastTimer) clearTimeout(toastTimer);
    toastTimer = setTimeout(() => {
      copyToast.classList.remove('show');
    }, 1800);
  }

  ['copy', 'cut', 'selectstart', 'dragstart'].forEach(evt => {
    document.addEventListener(evt, (e) => {
      const tag = e.target && e.target.tagName;
      if (tag === 'INPUT' || tag === 'TEXTAREA') return;
      e.preventDefault();
      showCopyToast();
      return false;
    });
  });

  document.addEventListener('mousedown', (e) => {
    const tag = e.target && e.target.tagName;
    if (tag === 'INPUT' || tag === 'TEXTAREA') return;
    if (e.detail > 1) e.preventDefault();
  });

  document.addEventListener('keydown', (e) => {
    const tag = e.target && e.target.tagName;
    const editable = (tag === 'INPUT' || tag === 'TEXTAREA' || (e.target && e.target.isContentEditable));
    const ctrl = e.ctrlKey || e.metaKey;
    if (!ctrl) return;

    const key = e.key.toLowerCase();
    const blocked = ['c', 'x', 'a', 's', 'u'];
    if (blocked.includes(key) && !editable) {
      e.preventDefault();
      showCopyToast();
      return false;
    }
  });

  document.addEventListener('mouseup', () => {
    const sel = window.getSelection && window.getSelection();
    if (sel && sel.toString().length > 0) {
      const active = document.activeElement;
      const editable = active && (active.tagName === 'INPUT' || active.tagName === 'TEXTAREA');
      if (!editable) {
        sel.removeAllRanges();
      }
    }
  });

  /* ===== ПОЯВЛЕНИЕ ПРИ СКРОЛЛЕ ===== */
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        setTimeout(() => entry.target.classList.add('visible'), i * 70);
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

  /* ===== АНИМИРОВАННЫЕ СЧЁТЧИКИ ===== */
  function animateCounter(el) {
    const target = parseInt(el.dataset.target);
    let current = 0;
    const step = Math.max(1, target / 50);
    const timer = setInterval(() => {
      current += step;
      if (current >= target) {
        el.textContent = target;
        clearInterval(timer);
      } else {
        el.textContent = Math.floor(current);
      }
    }, 20);
  }

  document.querySelectorAll('.stat-num').forEach(el => {
    const obs = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          animateCounter(el);
          obs.disconnect();
        }
      });
    }, { threshold: 0.5 });
    obs.observe(el);
  });

  /* ===== ИГРА-ПАСХАЛКА ===== */
  let gameScore = 0;
  let gameTime = 20;
  let gameTimer = null;
  let gameRunning = false;
  let gameBest = parseInt(localStorage.getItem('sergeyDotGameBest') || '0');

  document.getElementById('best').textContent = gameBest;

  function openGame() {
    document.getElementById('gameModal').classList.add('show');
    resetGameUI();
  }

  function closeGame() {
    document.getElementById('gameModal').classList.remove('show');
    gameRunning = false;
    if (gameTimer) clearInterval(gameTimer);
  }

  function resetGameUI() {
    document.getElementById('gameStart').classList.remove('hidden');
    document.getElementById('gameEnd').classList.add('hidden');
    document.getElementById('gameDot').style.display = 'none';
    document.getElementById('score').textContent = '0';
    document.getElementById('time').textContent = '20';
  }

  function startGame() {
    gameScore = 0;
    gameTime = 20;
    gameRunning = true;
    document.getElementById('score').textContent = '0';
    document.getElementById('time').textContent = '20';
    document.getElementById('gameStart').classList.add('hidden');
    document.getElementById('gameEnd').classList.add('hidden');
    document.getElementById('newRecord').style.display = 'none';
    const dot = document.getElementById('gameDot');
    dot.style.display = 'block';
    moveDot();

    gameTimer = setInterval(() => {
      gameTime--;
      document.getElementById('time').textContent = gameTime;
      if (gameTime <= 0) endGame();
    }, 1000);
  }

  function moveDot() {
    const area = document.getElementById('gameArea');
    const dot = document.getElementById('gameDot');
    const areaW = area.clientWidth;
    const areaH = area.clientHeight;
    const dotSize = 54;
    const maxX = areaW - dotSize - 8;
    const maxY = areaH - dotSize - 8;
    dot.style.left = (Math.random() * maxX + 4) + 'px';
    dot.style.top = (Math.random() * maxY + 4) + 'px';
  }

  document.getElementById('gameDot').addEventListener('click', (e) => {
    e.stopPropagation();
    if (!gameRunning) return;
    gameScore++;
    document.getElementById('score').textContent = gameScore;
    moveDot();
  });

  function endGame() {
    gameRunning = false;
    clearInterval(gameTimer);
    document.getElementById('gameDot').style.display = 'none';
    document.getElementById('gameEnd').classList.remove('hidden');
    document.getElementById('finalScore').textContent = gameScore;

    if (gameScore > gameBest) {
      gameBest = gameScore;
      localStorage.setItem('sergeyDotGameBest', gameBest);
      document.getElementById('best').textContent = gameBest;
      document.getElementById('newRecord').style.display = 'inline-block';
    }
  }

  document.getElementById('gameModal').addEventListener('click', (e) => {
    if (e.target.id === 'gameModal') closeGame();
  });

  /* ===== KONAMI CODE EASTER EGG ===== */
  const konami = ['ArrowUp','ArrowUp','ArrowDown','ArrowDown','ArrowLeft','ArrowRight','ArrowLeft','ArrowRight','b','a'];
  let konamiIdx = 0;

  document.addEventListener('keydown', (e) => {
    const key = e.key.length === 1 ? e.key.toLowerCase() : e.key;
    if (key === konami[konamiIdx]) {
      konamiIdx++;
      if (konamiIdx === konami.length) {
        triggerEasterEgg();
        konamiIdx = 0;
      }
    } else {
      konamiIdx = 0;
    }
  });

  function triggerEasterEgg() {
    const ee = document.getElementById('easterEgg');
    ee.classList.add('show');

    const emojis = ['🎉','✨','🎊','⭐','💎','🚀','🏆','🎯'];
    for (let i = 0; i < 70; i++) {
      const el = document.createElement('div');
      el.textContent = emojis[Math.floor(Math.random() * emojis.length)];
      el.style.cssText = `
        position: fixed;
        left: ${Math.random() * 100}vw;
        top: 100vh;
        font-size: ${20 + Math.random() * 28}px;
        pointer-events: none;
        z-index: 9999;
        transition: transform 2.5s cubic-bezier(0.4, 0, 0.2, 1), opacity 2.5s ease-out;
      `;
      document.body.appendChild(el);
      requestAnimationFrame(() => {
        el.style.transform = `translateY(-${window.innerHeight + 150}px) translateX(${(Math.random() - 0.5) * 300}px) rotate(${Math.random() * 720}deg)`;
        el.style.opacity = '0';
      });
      setTimeout(() => el.remove(), 2600);
    }

    setTimeout(() => ee.classList.remove('show'), 4200);
  }

  document.getElementById('easterEgg').addEventListener('click', function() {
    this.classList.remove('show');
  });
</script>
</body>
</html>
