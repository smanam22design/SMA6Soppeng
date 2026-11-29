# SMA6Soppeng
CIRCLE HUNTER GIM EDUKASI INTERAKTIF.html
100%
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
<meta name="application-name" content="CIRCLE HUNTER — Syarifah Dahniar, S.T., M.Pd.">
<meta name="author" content="Syarifah Dahniar, S.T., M.Pd. — SMAN 6 Soppeng">
<meta name="theme-color" content="#050914">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>CIRCLE HUNTER — Berburu Rahasia Lingkaran | Karya Syarifah Dahniar, S.T., M.Pd.</title>
<style>
  :root {
    --bg-void: #050914;
    --bg-navy: #0B132B;
    --bg-card: rgba(12, 21, 48, 0.88);
    --bg-card-solid: #0E1938;
    --bg-input: rgba(6, 11, 26, 0.94);
    --gold: #F5C451;
    --gold-light: #FFE082;
    --gold-deep: #D97706;
    --cyan: #38BDF8;
    --cyan-deep: #0284C7;
    --emerald: #10B981;
    --emerald-light: #34D399;
    --rose: #F43F5E;
    --violet: #A78BFA;
    --text-main: #F8FAFC;
    --text-sec: #CBD5E1;
    --text-muted: #94A3B8;
    --border-gold: rgba(245, 196, 81, 0.38);
    --border-gold-hi: rgba(255, 224, 130, 0.82);
    --border-cyan: rgba(56, 189, 248, 0.35);
    --border-cyan-hi: rgba(56, 189, 248, 0.78);
    --font-royal: Georgia, 'Times New Roman', serif;
    --font-ui: system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    --font-mono: ui-monospace, 'Cascadia Code', Consolas, 'Courier New', monospace;
    --shadow-xl: 0 20px 50px rgba(2, 5, 16, 0.82);
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    -webkit-tap-highlight-color: transparent;
  }

  html, body {
    min-height: 100%;
    background-color: var(--bg-void);
    color: var(--text-main);
    font-family: var(--font-ui);
    line-height: 1.55;
    overflow-x: hidden;
  }

  /* Background Luxury Polar Coordinate Grid & Starlight */
  body::before {
    content: "";
    position: fixed;
    inset: 0;
    background-image:
      radial-gradient(circle at 15% 15%, rgba(245, 196, 81, 0.14) 0%, transparent 42%),
      radial-gradient(circle at 85% 20%, rgba(56, 189, 248, 0.14) 0%, transparent 45%),
      radial-gradient(circle at 50% 92%, rgba(16, 185, 129, 0.08) 0%, transparent 48%),
      linear-gradient(rgba(245, 196, 81, 0.035) 1px, transparent 1px),
      linear-gradient(90deg, rgba(56, 189, 248, 0.035) 1px, transparent 1px);
    background-size: 100% 100%, 100% 100%, 100% 100%, 42px 42px, 42px 42px;
    pointer-events: none;
    z-index: 0;
  }

  .font-royal { font-family: var(--font-royal); }
  .font-mono { font-family: var(--font-mono); }

  #app-shell {
    position: relative;
    z-index: 1;
    max-width: 1480px;
    min-height: 100vh;
    margin: 0 auto;
    padding: 10px 18px 34px;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  /* ==================== TOP INSTITUTIONAL & HUD BAR ==================== */
  .top-ribbon {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    padding: 8px 16px;
    border-radius: 12px;
    background: linear-gradient(90deg, rgba(245, 196, 81, 0.14), rgba(11, 19, 43, 0.92), rgba(56, 189, 248, 0.14));
    border: 1px solid var(--border-gold);
    font-size: 0.78rem;
    flex-wrap: wrap;
  }

  .top-ribbon-left {
    display: flex;
    align-items: center;
    gap: 8px;
    font-weight: 800;
    color: var(--gold-light);
    letter-spacing: 0.3px;
  }

  .top-ribbon-right {
    font-family: var(--font-mono);
    font-size: 0.75rem;
    font-weight: 700;
    color: var(--cyan);
  }

  /* HUD Header (Shown on Dashboard & All Modules) */
  .main-hud {
    display: none;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 12px 18px;
    border-radius: 18px;
    background: var(--bg-card);
    border: 1.5px solid var(--border-gold);
    box-shadow: var(--shadow-xl);
    flex-wrap: wrap;
  }
  .main-hud.active {
    display: flex;
  }

  .brand-box {
    display: flex;
    align-items: center;
    gap: 12px;
    cursor: pointer;
  }

  .emblem-ring {
    width: 46px;
    height: 46px;
    border-radius: 14px;
    background: radial-gradient(circle, rgba(245, 196, 81, 0.25), #050914);
    border: 1.5px solid var(--border-gold-hi);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .brand-box h1 {
    font-family: var(--font-royal);
    font-size: 1.25rem;
    font-weight: 900;
    letter-spacing: 0.8px;
    background: linear-gradient(90deg, #FFFBEB, #FFE082, #38BDF8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .brand-sub {
    font-size: 0.74rem;
    font-family: var(--font-mono);
    color: var(--text-sec);
    font-weight: 700;
  }

  .hud-stats {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }

  .hud-badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 7px 13px;
    border-radius: 999px;
    background: rgba(5, 9, 20, 0.9);
    border: 1px solid var(--border-gold);
    font-size: 0.84rem;
    font-weight: 700;
  }

  .hud-badge.score {
    border-color: var(--border-cyan-hi);
    color: var(--cyan);
    font-family: var(--font-mono);
  }

  .hud-badge.stars {
    border-color: var(--border-gold-hi);
    color: var(--gold-light);
    font-family: var(--font-mono);
  }

  /* Buttons (Touch-Friendly Large Targets >= 48px) */
  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    min-height: 48px;
    padding: 10px 20px;
    border-radius: 14px;
    border: 1.5px solid transparent;
    font-family: var(--font-ui);
    font-size: 0.94rem;
    font-weight: 800;
    cursor: pointer;
    transition: transform 0.18s ease, box-shadow 0.2s ease, filter 0.2s ease;
    color: var(--text-main);
    background: var(--bg-card-solid);
    user-select: none;
  }
  .btn:hover:not(:disabled) {
    transform: translateY(-2px);
  }
  .btn:active:not(:disabled) {
    transform: scale(0.97);
  }
  .btn:disabled {
    opacity: 0.45;
    cursor: not-allowed;
  }

  .btn-gold {
    background: linear-gradient(135deg, #FFFBEB 0%, #FFE082 35%, #F5C451 75%, #D97706 100%);
    color: #160C02;
    border-color: #FFFBEB;
    box-shadow: 0 10px 26px rgba(245, 196, 81, 0.35);
  }
  .btn-gold:hover:not(:disabled) {
    box-shadow: 0 14px 34px rgba(245, 196, 81, 0.55);
  }

  .btn-cyan {
    background: linear-gradient(135deg, #7DD3FC, #38BDF8, #0284C7);
    color: #04131E;
    border-color: #BAE6FD;
    box-shadow: 0 8px 24px rgba(56, 189, 248, 0.32);
  }

  .btn-emerald {
    background: linear-gradient(135deg, #6EE7B7, #10B981);
    color: #022C22;
    border-color: #A7F3D0;
    box-shadow: 0 8px 22px rgba(16, 185, 129, 0.32);
  }

  .btn-outline {
    background: rgba(11, 19, 43, 0.85);
    border-color: var(--border-gold);
    color: var(--text-sec);
  }
  .btn-outline:hover:not(:disabled) {
    border-color: var(--gold-light);
    color: var(--gold-light);
  }
  .btn-outline.active {
    background: rgba(245, 196, 81, 0.18);
    border-color: var(--gold-light);
    color: var(--gold-light);
  }

  .btn-sm {
    min-height: 40px;
    padding: 7px 14px;
    font-size: 0.84rem;
    border-radius: 11px;
  }

  .btn-hero-pulse {
    min-height: 58px;
    padding: 15px 28px;
    font-size: 1.05rem;
    letter-spacing: 0.4px;
    animation: heroPulse 2.6s infinite ease-in-out;
  }

  @keyframes heroPulse {
    0%, 100% { box-shadow: 0 10px 28px rgba(245, 196, 81, 0.38); }
    50% { box-shadow: 0 14px 40px rgba(245, 196, 81, 0.68); transform: translateY(-2px); }
  }

  @keyframes spinSlow {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }
  @keyframes spinRev {
    from { transform: rotate(360deg); }
    to { transform: rotate(0deg); }
  }
  @keyframes fadeSlideUp {
    from { opacity: 0; transform: translateY(12px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .panel-card {
    background: var(--bg-card);
    border: 1.5px solid var(--border-gold);
    border-radius: 22px;
    padding: 24px;
    box-shadow: var(--shadow-xl);
  }

  .screen {
    display: none;
    flex-direction: column;
    gap: 18px;
    animation: fadeSlideUp 0.35s ease;
  }
  .screen.active {
    display: flex;
  }

  /* ==================== 0. GRAND ADVENTURE OPENING COVER SHEET ==================== */
  .cover-hero-grid {
    display: grid;
    grid-template-columns: 1.08fr 0.92fr;
    gap: 28px;
    align-items: center;
  }

  .ownership-plaque {
    margin-top: 16px;
    padding: 16px 18px;
    border-radius: 16px;
    background: linear-gradient(135deg, rgba(245, 196, 81, 0.14), rgba(5, 9, 20, 0.92));
    border: 1.5px solid var(--border-gold-hi);
    display: flex;
    align-items: center;
    gap: 14px;
    flex-wrap: wrap;
  }

  .owner-avatar-badge {
    width: 64px;
    height: 64px;
    border-radius: 16px;
    background: radial-gradient(circle, rgba(245, 196, 81, 0.25), #050914);
    border: 2px solid var(--gold-light);
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    flex-shrink: 0;
    cursor: pointer;
    font-size: 1.6rem;
  }
  .owner-avatar-badge img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .adventure-route-strip {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 8px;
    margin-top: 14px;
  }

  .route-pill {
    padding: 10px 10px;
    border-radius: 12px;
    background: rgba(5, 9, 20, 0.88);
    border: 1px solid var(--border-cyan);
    text-align: center;
  }
  .route-pill span {
    display: block;
    font-family: var(--font-mono);
    font-size: 0.7rem;
    color: var(--gold-light);
    font-weight: 800;
  }
  .route-pill strong {
    display: block;
    font-size: 0.82rem;
    color: var(--text-main);
    margin-top: 2px;
  }

  .cover-sheet-panel {
    padding: 16px;
    border-radius: 22px;
    background: radial-gradient(circle at center, rgba(245, 196, 81, 0.14), rgba(5, 9, 20, 0.95));
    border: 2px solid var(--gold);
    display: flex;
    flex-direction: column;
    gap: 12px;
    box-shadow: inset 0 0 32px rgba(245, 196, 81, 0.12);
  }

  /* ==================== 1. LUXURY OPENING & LOGIN SCREEN ==================== */
  .luxury-gate {
    position: relative;
    overflow: hidden;
    padding: 32px;
    background:
      radial-gradient(circle at 76% 45%, rgba(245, 196, 81, 0.14), transparent 52%),
      radial-gradient(circle at 18% 20%, rgba(56, 189, 248, 0.12), transparent 46%),
      linear-gradient(155deg, rgba(11, 19, 43, 0.95), rgba(5, 9, 20, 0.98));
    border: 2px solid var(--border-gold);
  }

  .corner-deco {
    position: absolute;
    width: 34px;
    height: 34px;
    border-color: var(--gold);
    border-style: solid;
    pointer-events: none;
  }
  .c-tl { top: 12px; left: 12px; border-width: 2.5px 0 0 2.5px; border-top-left-radius: 10px; }
  .c-tr { top: 12px; right: 12px; border-width: 2.5px 2.5px 0 0; border-top-right-radius: 10px; }
  .c-bl { bottom: 12px; left: 12px; border-width: 0 0 2.5px 2.5px; border-bottom-left-radius: 10px; }
  .c-br { bottom: 12px; right: 12px; border-width: 0 2.5px 2.5px 0; border-bottom-right-radius: 10px; }

  .login-grid {
    display: grid;
    grid-template-columns: 1.06fr 0.94fr;
    gap: 28px;
    align-items: center;
  }

  .pill-tag {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    padding: 6px 14px;
    border-radius: 999px;
    background: rgba(245, 196, 81, 0.14);
    border: 1px solid var(--border-gold-hi);
    color: var(--gold-light);
    font-family: var(--font-mono);
    font-size: 0.78rem;
    font-weight: 800;
    letter-spacing: 0.5px;
    width: fit-content;
  }

  .royal-heading {
    font-family: var(--font-royal);
    font-size: clamp(2.3rem, 4.4vw, 3.75rem);
    font-weight: 900;
    line-height: 1.06;
    margin-top: 12px;
    background: linear-gradient(135deg, #FFFBEB 10%, #FFE082 45%, #F5C451 74%, #38BDF8 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .sub-heading-cyan {
    font-size: 1.2rem;
    font-weight: 800;
    color: var(--cyan);
    margin-top: 6px;
  }

  .login-form-box {
    margin-top: 18px;
    padding: 22px;
    border-radius: 18px;
    background: rgba(5, 9, 20, 0.85);
    border: 1.5px solid var(--border-gold);
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .input-grid-2 {
    display: grid;
    grid-template-columns: 1.3fr 0.7fr;
    gap: 12px;
  }

  .form-field {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .form-field label {
    font-family: var(--font-mono);
    font-size: 0.78rem;
    font-weight: 800;
    color: var(--gold-light);
    text-transform: uppercase;
  }

  .input-control {
    width: 100%;
    min-height: 50px;
    padding: 11px 16px;
    border-radius: 12px;
    border: 1.5px solid rgba(245, 196, 81, 0.35);
    background: var(--bg-input);
    color: var(--text-main);
    font-family: var(--font-ui);
    font-size: 0.98rem;
    font-weight: 600;
  }
  .input-control:focus {
    outline: none;
    border-color: var(--gold-light);
    box-shadow: 0 0 0 3px rgba(245, 196, 81, 0.22);
  }

  .astrolabe-box {
    padding: 18px;
    border-radius: 22px;
    background: radial-gradient(circle, rgba(245, 196, 81, 0.12), rgba(5, 9, 20, 0.92));
    border: 1.5px solid var(--border-gold);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }

  .spin-cw { transform-origin: 180px 180px; animation: spinSlow 45s linear infinite; }
  .spin-ccw { transform-origin: 180px 180px; animation: spinRev 32s linear infinite; }

  .symbol-chips-row {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 7px;
  }

  .sym-chip {
    padding: 6px 12px;
    border-radius: 999px;
    background: rgba(11, 19, 43, 0.92);
    border: 1px solid var(--border-gold);
    color: var(--gold-light);
    font-family: var(--font-mono);
    font-size: 0.8rem;
    font-weight: 800;
    cursor: pointer;
    transition: all 0.18s;
  }
  .sym-chip:nth-child(even) {
    border-color: var(--border-cyan);
    color: var(--cyan);
  }
  .sym-chip.active, .sym-chip:hover {
    background: rgba(245, 196, 81, 0.24);
    border-color: #FFFBEB;
    color: #FFFBEB;
    transform: translateY(-2px);
  }

  .sym-readout {
    width: 100%;
    padding: 11px 14px;
    border-radius: 12px;
    background: rgba(5, 9, 20, 0.9);
    border: 1px solid var(--border-cyan-hi);
    font-size: 0.85rem;
  }

  /* ==================== ILLUSTRATED BRIEFING SHEET (BEFORE ENTERING MODULE) ==================== */
  .briefing-sheet {
    display: grid;
    grid-template-columns: 1.05fr 0.95fr;
    gap: 24px;
    align-items: center;
    padding: 28px;
    border-radius: 24px;
    background: linear-gradient(145deg, rgba(14, 25, 56, 0.96), rgba(5, 9, 20, 0.98));
    border: 2px solid var(--border-gold-hi);
    box-shadow: var(--shadow-xl);
  }

  .briefing-art-panel {
    border-radius: 18px;
    background: #060B19;
    border: 2px solid var(--gold);
    padding: 14px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    box-shadow: inset 0 0 28px rgba(245, 196, 81, 0.12);
  }

  /* Blank Illustration Sheet Ready for Custom Photo Upload */
  .blank-sheet-canvas {
    width: 100%;
    aspect-ratio: 16 / 10;
    min-height: 250px;
    border-radius: 14px;
    background:
      linear-gradient(rgba(56, 189, 248, 0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(245, 196, 81, 0.04) 1px, transparent 1px),
      #050914;
    background-size: 24px 24px;
    border: 2.5px dashed rgba(245, 196, 81, 0.65);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 18px;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: all 0.2s ease;
  }
  .blank-sheet-canvas:hover,
  .blank-sheet-canvas.drag-over {
    border-color: #FFFBEB;
    background-color: rgba(245, 196, 81, 0.08);
    box-shadow: 0 0 24px rgba(245, 196, 81, 0.22);
  }
  .blank-sheet-canvas.has-photo {
    border-style: solid;
    border-color: var(--gold-light);
    padding: 0;
    background: #03060F;
  }
  .blank-sheet-canvas img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    display: block;
  }

  .sheet-manager-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 14px;
    max-height: 62vh;
    overflow-y: auto;
    padding-right: 4px;
  }
  .sheet-thumb-card {
    padding: 12px;
    border-radius: 14px;
    background: rgba(5, 9, 20, 0.92);
    border: 1.5px solid var(--border-gold);
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .sheet-thumb-preview {
    width: 100%;
    aspect-ratio: 16 / 10;
    border-radius: 10px;
    border: 1.5px dashed rgba(56, 189, 248, 0.55);
    background: #060B19;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    cursor: pointer;
    font-size: 0.78rem;
    color: var(--text-muted);
    font-family: var(--font-mono);
  }
  .sheet-thumb-preview img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .briefing-checklist {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin: 12px 0 18px;
  }
  .briefing-checklist li {
    padding: 9px 13px;
    border-radius: 10px;
    background: rgba(5, 9, 20, 0.85);
    border-left: 3.5px solid var(--cyan);
    font-size: 0.9rem;
    color: var(--text-sec);
  }

  /* ==================== 2. DASHBOARD MENU UTAMA (5 TABS) ==================== */
  .greeting-banner {
    padding: 20px 24px;
    border-radius: 20px;
    background: linear-gradient(135deg, rgba(245, 196, 81, 0.15), rgba(11, 19, 43, 0.94), rgba(56, 189, 248, 0.14));
    border: 1.5px solid var(--border-gold-hi);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
  }

  .nav-tabs-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 10px;
  }

  .nav-tab-card {
    min-height: 76px;
    padding: 12px 14px;
    border-radius: 16px;
    background: var(--bg-card);
    border: 1.5px solid var(--border-gold);
    color: var(--text-main);
    cursor: pointer;
    text-align: left;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 4px;
    transition: all 0.2s ease;
  }
  .nav-tab-card:hover {
    transform: translateY(-2px);
    border-color: var(--gold-light);
  }
  .nav-tab-card.active {
    background: linear-gradient(145deg, rgba(245, 196, 81, 0.24), rgba(56, 189, 248, 0.16));
    border-color: #FFFBEB;
    box-shadow: 0 10px 24px rgba(245, 196, 81, 0.24);
  }
  .nav-tab-num {
    font-family: var(--font-mono);
    font-size: 0.72rem;
    font-weight: 800;
    color: var(--gold-light);
  }
  .nav-tab-title {
    font-size: 0.92rem;
    font-weight: 800;
    line-height: 1.25;
  }

  .tab-body {
    display: none;
    flex-direction: column;
    gap: 18px;
    animation: fadeSlideUp 0.3s ease;
  }
  .tab-body.active {
    display: flex;
  }

  /* ==================== THEORY & PROCEDURE GRIDS ==================== */
  .theory-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 18px;
  }

  .theory-item {
    padding: 20px;
    border-radius: 18px;
    background: rgba(6, 11, 26, 0.9);
    border: 1.5px solid var(--border-cyan);
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .formula-pill-box {
    padding: 10px 14px;
    border-radius: 11px;
    background: rgba(245, 196, 81, 0.12);
    border: 1px solid var(--border-gold);
    font-family: var(--font-mono);
    font-size: 0.92rem;
    font-weight: 800;
    color: var(--gold-light);
  }

  /* ==================== 3. ARENA SIMULASI & GAMEPLAY KINESTETIK ==================== */
  .arena-stage-bar {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
  }

  .stage-pill-btn {
    padding: 12px 14px;
    border-radius: 14px;
    background: rgba(6, 11, 26, 0.92);
    border: 1.5px solid var(--border-cyan);
    color: var(--text-sec);
    cursor: pointer;
    text-align: left;
    transition: all 0.2s;
  }
  .stage-pill-btn.active {
    border-color: var(--gold-light);
    background: rgba(245, 196, 81, 0.16);
    color: var(--text-main);
  }
  .stage-pill-btn.done {
    border-color: var(--emerald);
  }

  .arena-workspace {
    display: grid;
    grid-template-columns: 1.15fr 0.85fr;
    gap: 20px;
    align-items: start;
  }

  .visual-stage-box {
    background: radial-gradient(circle at center, #0F1D42, #050914);
    border: 1.5px solid var(--border-gold);
    border-radius: 18px;
    padding: 16px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
  }

  /* Kinesthetic Drag & Drop Chips */
  .drag-dock {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    min-height: 140px;
    padding: 12px;
    border-radius: 14px;
    background: rgba(5, 9, 20, 0.85);
    border: 1.5px dashed var(--border-gold);
  }

  .draggable-chip {
    min-height: 52px;
    padding: 10px 14px;
    border-radius: 12px;
    background: linear-gradient(135deg, #1E293B, #0F172A);
    border: 2px solid var(--gold);
    color: var(--gold-light);
    font-weight: 800;
    font-size: 0.92rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    cursor: grab;
    touch-action: none;
    user-select: none;
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.5);
    transition: transform 0.15s, border-color 0.15s;
  }
  .draggable-chip:hover {
    border-color: #FFFBEB;
    transform: translateY(-2px);
  }
  .draggable-chip.selected-tap {
    border-color: var(--cyan);
    background: rgba(56, 189, 248, 0.22);
    color: #FFF;
  }
  .draggable-chip.dragging-active {
    position: fixed;
    z-index: 9999;
    pointer-events: none;
    cursor: grabbing;
    transform: scale(1.07);
    box-shadow: 0 16px 36px rgba(245, 196, 81, 0.5);
    border-color: #FFFBEB;
    background: #1E293B;
  }
  .draggable-chip.matched {
    border-color: var(--emerald);
    background: rgba(16, 185, 129, 0.2);
    color: #A7F3D0;
    cursor: default;
  }

  /* Drop Zones in Stage 3 */
  .drop-slot-card {
    padding: 14px;
    border-radius: 14px;
    background: rgba(5, 9, 20, 0.9);
    border: 2px dashed var(--border-cyan-hi);
    display: flex;
    flex-direction: column;
    gap: 8px;
    transition: all 0.2s;
  }
  .drop-slot-card.hover-target {
    border-color: var(--gold-light);
    background: rgba(245, 196, 81, 0.16);
  }
  .drop-slot-card.filled {
    border-style: solid;
    border-color: var(--emerald);
    background: rgba(16, 185, 129, 0.14);
  }

  /* Slider Styling */
  input[type="range"].kinesthetic-slider {
    -webkit-appearance: none;
    width: 100%;
    height: 14px;
    border-radius: 999px;
    background: #050914;
    border: 1.5px solid var(--gold);
    cursor: pointer;
  }
  input[type="range"].kinesthetic-slider::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 30px;
    height: 30px;
    border-radius: 50%;
    background: linear-gradient(135deg, #FFFBEB, #F5C451);
    border: 3px solid #050914;
    box-shadow: 0 0 14px rgba(245, 196, 81, 0.85);
    cursor: pointer;
  }

  /* Feedback Banner */
  .feedback-banner {
    padding: 14px 16px;
    border-radius: 14px;
    font-size: 0.92rem;
    font-weight: 700;
    display: none;
    line-height: 1.48;
  }
  .feedback-banner.show { display: block; animation: fadeSlideUp 0.25s ease; }
  .feedback-banner.ok {
    background: rgba(16, 185, 129, 0.18);
    border: 1.5px solid var(--emerald);
    color: #A7F3D0;
  }
  .feedback-banner.err {
    background: rgba(244, 63, 94, 0.18);
    border: 1.5px solid var(--rose);
    color: #FECDD3;
  }
  .feedback-banner.info {
    background: rgba(56, 189, 248, 0.15);
    border: 1.5px solid var(--cyan);
    color: #BAE6FD;
  }

  /* D-Pad Touch Controls for Maze */
  .dpad-box {
    display: grid;
    grid-template-columns: repeat(3, 60px);
    grid-template-rows: repeat(3, 60px);
    gap: 8px;
    justify-content: center;
    margin: 6px auto;
  }
  .dpad-btn {
    width: 60px;
    height: 60px;
    border-radius: 16px;
    border: 2px solid var(--gold);
    background: rgba(11, 19, 43, 0.96);
    color: var(--gold-light);
    font-size: 1.35rem;
    font-weight: 900;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    user-select: none;
  }
  .dpad-btn:active {
    background: var(--gold);
    color: #050914;
    transform: scale(0.93);
  }

  /* Modal Overlay */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(3, 6, 15, 0.88);
    display: none;
    align-items: center;
    justify-content: center;
    padding: 18px;
    z-index: 9000;
  }
  .modal-backdrop.open {
    display: flex;
    animation: fadeSlideUp 0.22s ease;
  }
  .modal-dialog {
    width: 100%;
    max-width: 600px;
    padding: 26px;
    border-radius: 22px;
    background: var(--bg-card-solid);
    border: 2px solid var(--gold-light);
    box-shadow: var(--shadow-xl);
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  /* ==================== 4. LKM DIGITAL & LEADERBOARD ==================== */
  .lkm-question-card {
    padding: 18px 20px;
    border-radius: 16px;
    background: rgba(6, 11, 26, 0.92);
    border: 1.5px solid var(--border-cyan);
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .data-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.92rem;
  }
  .data-table th, .data-table td {
    padding: 12px 14px;
    border-bottom: 1px solid rgba(245, 196, 81, 0.22);
    text-align: left;
  }
  .data-table th {
    color: var(--gold-light);
    font-family: var(--font-mono);
    font-size: 0.8rem;
    text-transform: uppercase;
  }

  @media (max-width: 980px) {
    .cover-hero-grid, .login-grid, .briefing-sheet, .arena-workspace {
      grid-template-columns: 1fr;
    }
    .nav-tabs-grid {
      grid-template-columns: repeat(2, 1fr);
    }
    .arena-stage-bar, .adventure-route-strip {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 600px) {
    #app-shell { padding: 8px 10px 24px; }
    .input-grid-2, .drag-dock, .nav-tabs-grid {
      grid-template-columns: 1fr;
    }
  }

  /* ==================== PRINT STYLESHEET (PDF EXPORT) ==================== */
  #print-sheet {
    display: none;
  }

  @media print {
    body {
      background: #FFFFFF !important;
      color: #000000 !important;
    }
    body::before, #app-shell, .modal-backdrop {
      display: none !important;
    }
    #print-sheet {
      display: block !important;
      padding: 20px 28px;
      font-family: 'Times New Roman', Times, serif;
      color: #000000;
      background: #FFFFFF;
    }
    #print-sheet table {
      width: 100%;
      border-collapse: collapse;
      margin: 14px 0;
    }
    #print-sheet th, #print-sheet td {
      border: 1px solid #000000;
      padding: 8px 10px;
      text-align: left;
      font-size: 13px;
    }
  }
</style>
</head>
<body>

<!-- ==================== FORMAL A4 PRINT SHEET ==================== -->
<div id="print-sheet">
  <div style="border-bottom: 3px double #000; padding-bottom: 10px; margin-bottom: 16px; text-align: center;">
    <div style="font-size: 13px; font-weight: bold;">PEMERINTAH PROVINSI SULAWESI SELATAN — DINAS PENDIDIKAN</div>
    <div style="font-size: 18px; font-weight: bold; margin: 2px 0;">SMAN 6 SOPPENG</div>
    <div style="font-size: 12px;">Program 10.000 Karya Digital Guru Tahun 2026 • CIRCLE HUNTER (Matematika Kelas XI / Fase F)</div>
  </div>
  <div id="print-content-area"></div>
  <div style="margin-top: 36px; display: flex; justify-content: space-between; font-size: 13px;">
    <div>
      <p>Mengetahui,<br>Guru Mata Pelajaran Matematika / Pengembang</p>
      <br><br><br>
      <p><strong><u>Syarifah Dahniar, S.T., M.Pd.</u></strong><br>SMAN 6 Soppeng</p>
    </div>
    <div>
      <p>Soppeng, <span id="print-date"></span><br>Peserta Didik</p>
      <br><br><br>
      <p><strong><u id="print-sign-name">Nama Siswa</u></strong><br>Kelas / No. Absen: <span id="print-sign-class">-</span></p>
    </div>
  </div>
</div>

<!-- ==================== MAIN APPLICATION SHELL ==================== -->
<div id="app-shell">

  <!-- TOP INSTITUTIONAL RIBBON -->
  <div class="top-ribbon">
    <div class="top-ribbon-left">
      <svg width="22" height="22" viewBox="0 0 28 28" fill="none" aria-hidden="true">
        <path d="M14 2L25 7V15C25 21.2 20.3 25.5 14 27C7.7 25.5 3 21.2 3 15V7L14 2Z" fill="rgba(245,196,81,0.25)" stroke="#FFE082" stroke-width="2"/>
        <circle cx="14" cy="14" r="5" stroke="#38BDF8" stroke-width="1.8"/>
        <circle cx="14" cy="14" r="2" fill="#FFE082"/>
      </svg>
      <span id="ribbon-school-text">SMAN 6 SOPPENG • DINAS PENDIDIKAN PROVINSI SULAWESI SELATAN</span>
    </div>
    <div class="top-ribbon-right" id="ribbon-owner-text">© 2026 KARYA MILIK: SYARIFAH DAHNIAR, S.T., M.Pd.</div>
  </div>

  <!-- HUD HEADER (ACTIVE AFTER ENTERING MODULE / DASHBOARD) -->
  <header class="main-hud" id="main-hud">
    <div class="brand-box" onclick="showCoverScreen()" title="Kembali ke Lembaran Pembuka Games Petualang">
      <div class="emblem-ring">
        <svg width="28" height="28" viewBox="0 0 32 32" fill="none">
          <circle cx="16" cy="16" r="12" stroke="#FFE082" stroke-width="2"/>
          <circle cx="16" cy="16" r="7" stroke="#38BDF8" stroke-width="1.4" stroke-dasharray="3 2"/>
          <polygon points="16,4 19,16 16,13 13,16" fill="#FFE082"/>
          <polygon points="16,28 19,16 16,19 13,16" fill="#38BDF8"/>
        </svg>
      </div>
      <div>
        <h1>CIRCLE HUNTER</h1>
        <div class="brand-sub" id="hud-brand-sub">MILIK SYARIFAH DAHNIAR, S.T., M.Pd. • SMAN 6 SOPPENG</div>
      </div>
    </div>

    <div class="hud-stats">
      <div class="hud-badge">👤 <span id="hud-name">Siswa</span> (<span id="hud-class">XI</span>)</div>
      <div class="hud-badge score">⚡ SKOR: <span id="hud-score">0</span></div>
      <div class="hud-badge stars">★ <span id="hud-stars">0</span>/12</div>
      <div class="hud-badge font-mono" style="color: var(--emerald-light);" id="hud-level">STAGE 1/4</div>
      <button class="btn btn-outline btn-sm" id="btn-final-results" onclick="openFinalResultsScreen()" type="button">🏆 Hasil Akhir</button>
      <button class="btn btn-outline btn-sm" id="btn-audio-toggle" type="button" title="Mute / Unmute Suara">🔊 Suara: ON</button>
      <button class="btn btn-outline btn-sm" id="btn-fullscreen-toggle" type="button" title="Layar Penuh (Fullscreen)">⛶ Fullscreen</button>
    </div>
  </header>

  <!-- ==================== SCREEN 0: LEMBARAN / PANEL PEMBUKA GAMES PETUALANG ==================== -->
  <section id="screen-cover" class="screen active">
    <div class="panel-card luxury-gate">
      <div class="corner-deco c-tl"></div>
      <div class="corner-deco c-tr"></div>
      <div class="corner-deco c-bl"></div>
      <div class="corner-deco c-br"></div>

      <div class="cover-hero-grid">
        <div>
          <div style="display: flex; gap: 8px; flex-wrap: wrap; align-items: center;">
            <span class="pill-tag">✦ PANEL PEMBUKA GAMES PETUALANG GEOMETRI</span>
            <span class="pill-tag" style="border-color: var(--cyan); color: var(--cyan);">🔒 HAK CIPTA MILIK PRIBADI</span>
          </div>

          <h2 class="royal-heading" id="cover-main-title">CIRCLE HUNTER</h2>
          <div class="sub-heading-cyan">Berburu Rahasia Lingkaran • Petualangan Matematika Kelas XI (Fase F)</div>
          <p id="cover-welcome-quote" style="color: var(--text-sec); margin-top: 10px; font-size: 0.96rem;">
            “Assalamu’alaikum, Tim Petualang Circle Hunter! Mari taklukkan 4 Sektor Rahasia Lingkaran melalui eksplorasi visual, kalibrasi sudut, kalkulator busur &amp; juring, hingga Labirin Geometri!”
          </p>

          <!-- Official Ownership Plaque -->
          <div class="ownership-plaque">
            <div class="owner-avatar-badge" id="cover-owner-avatar" onclick="triggerOwnerAvatarUpload()" title="Klik untuk unggah foto/logo pemilik aplikasi">
              👩‍🏫
            </div>
            <input type="file" id="owner-avatar-input" accept="image/*" style="display: none;">
            <div style="flex: 1; min-width: 210px;">
              <div style="font-family: var(--font-mono); font-size: 0.72rem; color: var(--gold-light); font-weight: 800; letter-spacing: 0.4px;">
                PENGEMBANG &amp; PEMILIK SAH KARYA DIGITAL
              </div>
              <div id="cover-owner-name" style="font-size: 1.12rem; font-weight: 900; color: #FFFBEB;">
                Syarifah Dahniar, S.T., M.Pd.
              </div>
              <div id="cover-owner-school" style="font-size: 0.84rem; color: var(--cyan); font-weight: 700;">
                Guru Matematika • SMAN 6 Soppeng (Disdik Prov. Sulsel)
              </div>
            </div>
            <button class="btn btn-outline btn-sm" onclick="triggerOwnerAvatarUpload()" type="button">
              📷 Foto Pemilik
            </button>
          </div>

          <!-- 4 Sectors Adventure Preview -->
          <div class="adventure-route-strip">
            <div class="route-pill">
              <span>SEKTOR 01</span>
              <strong>Circle Detective</strong>
            </div>
            <div class="route-pill">
              <span>SEKTOR 02</span>
              <strong>Angle Hunter</strong>
            </div>
            <div class="route-pill">
              <span>SEKTOR 03</span>
              <strong>Arc &amp; Sector</strong>
            </div>
            <div class="route-pill">
              <span>SEKTOR 04</span>
              <strong>Labirin Geometri</strong>
            </div>
          </div>

          <!-- Primary Opening CTA Buttons -->
          <div style="display: flex; gap: 12px; flex-wrap: wrap; margin-top: 20px;">
            <button class="btn btn-gold btn-hero-pulse" onclick="goToPlayerLogin()" type="button">
              🧭 BUKA GERBANG PETUALANGAN →
            </button>
            <button class="btn btn-cyan" onclick="openSheetsManagerModal()" type="button">
              🖼 Kelola 7 Lembaran Foto
            </button>
            <button class="btn btn-outline" onclick="downloadPersonalizedApkHtml()" type="button" title="Unduh file aplikasi mandiri yang sudah memuat seluruh foto & identitas Anda">
              💾 Simpan File APK/HTML Milik Saya
            </button>
          </div>
        </div>

        <!-- Dedicated Blank / Custom Opening Cover Sheet -->
        <div class="cover-sheet-panel">
          <div style="display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap;">
            <span style="font-family: var(--font-mono); font-size: 0.76rem; color: var(--gold-light); font-weight: 800;">
              ✦ LEMBARAN SAMPUL PEMBUKA PETUALANGAN ✦
            </span>
            <span style="font-family: var(--font-mono); font-size: 0.72rem; color: var(--cyan);">
              100% OFFLINE READY
            </span>
          </div>

          <div id="cover-sheet-slot"></div>
          <input type="file" id="cover-sheet-file-input" accept="image/*" style="display: none;">

          <div style="display: flex; gap: 10px; justify-content: center; flex-wrap: wrap;">
            <button class="btn btn-gold btn-sm" id="btn-upload-cover-photo" type="button">
              📤 Unggah Foto / Poster Pembuka
            </button>
            <button class="btn btn-outline btn-sm" id="btn-clear-cover-photo" type="button" style="display: none; border-color: var(--rose); color: #FDA4AF;">
              🗑 Kosongkan Sampul
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 1: HALAMAN LOGIN & IDENTITAS PEMAIN ==================== -->
  <section id="screen-login" class="screen">
    <div class="panel-card luxury-gate">
      <div class="corner-deco c-tl"></div>
      <div class="corner-deco c-tr"></div>
      <div class="corner-deco c-bl"></div>
      <div class="corner-deco c-br"></div>

      <div class="login-grid">
        <div>
          <div style="display: flex; gap: 8px; align-items: center; flex-wrap: wrap;">
            <button class="btn btn-outline btn-sm" onclick="showCoverScreen()" type="button">← Lembaran Pembuka</button>
            <div class="pill-tag">✦ REGISTRASI INVESTIGATOR • FASE F</div>
          </div>
          <h2 class="royal-heading">CIRCLE HUNTER</h2>
          <div class="sub-heading-cyan">Berburu Rahasia Lingkaran — Matematika Kelas XI</div>
          <p style="color: var(--text-sec); margin-top: 10px; font-size: 0.96rem;">
            Selamat datang di petualangan geometri interaktif! Eksplorasi unsur lingkaran, sudut pusat, sudut keliling, sudut dalam, sudut luar, panjang busur, luas juring, dan garis singgung melalui simulasi kinestetik langsung.
          </p>

          <div class="login-form-box">
            <div class="input-grid-2">
              <div class="form-field">
                <label for="inp-student-name">Nama Lengkap Siswa</label>
                <input type="text" id="inp-student-name" class="input-control" placeholder="Masukkan nama lengkapmu..." autocomplete="off">
              </div>
              <div class="form-field">
                <label for="inp-student-class">Kelas / No. Absen</label>
                <input type="text" id="inp-student-class" class="input-control" placeholder="Contoh: XI-1 / 07" autocomplete="off">
              </div>
            </div>

            <div id="login-error-banner" class="feedback-banner err">
              ⚠ Mohon isi <strong>Nama Lengkap Siswa</strong> dan <strong>Kelas / No. Absen</strong> terlebih dahulu sebelum memulai petualangan!
            </div>

            <button class="btn btn-gold btn-hero-pulse" id="btn-start-adventure" type="button">
              🧭 MULAI PETUALANGAN LINGKARAN →
            </button>
          </div>
        </div>

        <!-- Luxury Golden Astrolabe & Interactive Numeracy Symbols -->
        <div class="astrolabe-box">
          <div style="font-family: var(--font-mono); font-size: 0.76rem; color: var(--gold-light); font-weight: 800;">
            ✦ SEGEL ASTROLABE &amp; SIMBOL NUMERASI LINGKARAN ✦
          </div>

          <svg viewBox="0 0 360 360" width="290" height="290" aria-label="Astrolabe Geometri Lingkaran">
            <defs>
              <radialGradient id="auraGold" cx="50%" cy="50%" r="50%">
                <stop offset="0%" stop-color="#F5C451" stop-opacity="0.28"/>
                <stop offset="60%" stop-color="#38BDF8" stop-opacity="0.10"/>
                <stop offset="100%" stop-color="#050914" stop-opacity="0"/>
              </radialGradient>
            </defs>
            <circle cx="180" cy="180" r="168" fill="url(#auraGold)"/>
            <g class="spin-cw">
              <circle cx="180" cy="180" r="158" fill="none" stroke="#FFE082" stroke-width="1.5" stroke-dasharray="4 6"/>
              <circle cx="180" cy="22" r="5" fill="#FFE082"/>
              <circle cx="338" cy="180" r="5" fill="#38BDF8"/>
              <circle cx="180" cy="338" r="5" fill="#FFE082"/>
              <circle cx="22" cy="180" r="5" fill="#38BDF8"/>
            </g>
            <g class="spin-ccw">
              <circle cx="180" cy="180" r="128" fill="none" stroke="rgba(56, 189, 248, 0.45)" stroke-width="1.5" stroke-dasharray="10 5"/>
              <polygon points="180,58 286,241 74,241" fill="none" stroke="rgba(245, 196, 81, 0.35)" stroke-width="1.2"/>
            </g>
            <circle cx="180" cy="180" r="98" fill="rgba(11, 19, 43, 0.88)" stroke="#FFE082" stroke-width="3"/>
            <path d="M 180 180 L 265 131 A 98 98 0 0 0 180 82 Z" fill="rgba(245, 196, 81, 0.3)" stroke="#FFE082" stroke-width="2"/>
            <line x1="110" y1="248" x2="265" y2="131" stroke="#A78BFA" stroke-width="2.2"/>
            <line x1="110" y1="248" x2="180" y2="82" stroke="#A78BFA" stroke-width="2.2"/>
            <line x1="72" y1="82" x2="288" y2="82" stroke="#10B981" stroke-width="2.5" stroke-dasharray="6 4"/>
            <circle cx="180" cy="180" r="6" fill="#FFE082"/>
            <text x="188" y="192" fill="#FFE082" font-family="monospace" font-weight="bold" font-size="13">O</text>
            <text x="196" y="142" fill="#FFE082" font-family="monospace" font-weight="bold" font-size="11">α = 2β</text>
            <text x="126" y="218" fill="#DDD6FE" font-family="monospace" font-weight="bold" font-size="11">β = ½α</text>
            <text x="216" y="73" fill="#6EE7B7" font-family="monospace" font-weight="bold" font-size="10">SINGGUNG 90°</text>
          </svg>

          <div style="font-size: 0.76rem; color: var(--text-muted); font-family: var(--font-mono);">
            Klik simbol numerasi lingkaran untuk melihat penjelasan singkat:
          </div>
          <div class="symbol-chips-row" id="login-symbol-chips"></div>
          <div class="sym-readout">
            <div id="sym-readout-title" style="color: var(--gold-light); font-weight: 800; font-family: var(--font-mono);">π ≈ 3,14 atau 22/7 • Konstanta Lingkaran</div>
            <div id="sym-readout-desc" style="color: var(--text-sec); font-size: 0.83rem; margin-top: 2px;">Perbandingan keliling lingkaran dengan diameternya (K / d = π).</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 2: LEMBAR ILUSTRASI PREVIEW (SEBELUM MASUK KE INTI TOMBOL) ==================== -->
  <section id="screen-briefing" class="screen">
    <div class="briefing-sheet">
      <div class="briefing-art-panel">
        <div id="briefing-art-slot" style="width: 100%;"></div>
        <input type="file" id="briefing-file-input" accept="image/*" style="display: none;">
        <div style="display: flex; gap: 10px; flex-wrap: wrap; justify-content: center; width: 100%;">
          <button class="btn btn-cyan btn-sm" id="btn-upload-sheet-photo" type="button">
            📤 Unggah Foto ke Lembaran Ini
          </button>
          <button class="btn btn-outline btn-sm" id="btn-clear-sheet-photo" type="button" style="display: none; border-color: var(--rose); color: #FDA4AF;">
            🗑 Kosongkan Lembaran
          </button>
        </div>
      </div>
      <div>
        <div class="pill-tag" id="briefing-badge">LEMBAR ILUSTRASI MODUL</div>
        <h2 class="font-royal" id="briefing-title" style="font-size: 1.85rem; color: var(--gold-light); margin-top: 10px;">
          Judul Modul
        </h2>
        <p id="briefing-desc" style="color: var(--text-sec); margin-top: 8px; font-size: 0.96rem;">
          Deskripsi pengantar ilustrasi modul.
        </p>
        <ul class="briefing-checklist" id="briefing-list"></ul>
        <div style="display: flex; gap: 12px; flex-wrap: wrap;">
          <button class="btn btn-gold btn-hero-pulse" id="btn-enter-core-module" type="button">
            Masuk ke Inti Modul →
          </button>
          <button class="btn btn-outline" id="btn-briefing-back" type="button">
            ← Kembali
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 3: DASHBOARD MENU UTAMA (5 TAB NAVIGASI) ==================== -->
  <section id="screen-dashboard" class="screen">
    <div class="greeting-banner">
      <div>
        <div class="pill-tag" style="margin-bottom: 6px;">🕌 ASSALAMU ALAIKUM ANAK-ANAK HEBAT!</div>
        <h2 style="font-size: 1.48rem; font-weight: 900;">
          Selamat Datang, <span id="dash-welcome-name" style="color: var(--gold-light);">Siswa</span>!
        </h2>
        <p style="color: var(--text-sec); font-size: 0.9rem; margin-top: 2px;">
          Pilih salah satu dari <strong>5 Tab Navigasi Utama</strong> di bawah. Setiap modul dilengkapi lembar ilustrasi pengantar sebelum masuk ke inti pembelajaran.
        </p>
      </div>
      <div style="display: flex; flex-direction: column; align-items: flex-end; gap: 8px;">
        <div style="text-align: right; font-family: var(--font-mono); font-size: 0.8rem; color: var(--cyan);">
          <div id="dash-school-label">SMAN 6 SOPPENG • KELAS XI FASE F</div>
          <div id="dash-owner-label" style="color: var(--gold-light); margin-top: 2px;">Milik: Syarifah Dahniar, S.T., M.Pd.</div>
        </div>
        <div style="display: flex; gap: 8px; flex-wrap: wrap;">
          <button class="btn btn-outline btn-sm" onclick="openSheetsManagerModal()" type="button">
            🖼 Kelola 7 Lembaran Foto
          </button>
          <button class="btn btn-gold btn-sm" onclick="downloadPersonalizedApkHtml()" type="button">
            💾 Unduh File Milik Saya
          </button>
        </div>
      </div>
    </div>

    <!-- 5 MAIN NAVIGATION TABS -->
    <nav class="nav-tabs-grid" aria-label="Menu Navigasi Utama">
      <button class="nav-tab-card active" id="tab-btn-1" onclick="requestModuleWithIllustration(1)" type="button">
        <span class="nav-tab-num">MODUL 01</span>
        <span class="nav-tab-title">1. Materi Teori Lingkaran</span>
      </button>
      <button class="nav-tab-card" id="tab-btn-2" onclick="requestModuleWithIllustration(2)" type="button">
        <span class="nav-tab-num">MODUL 02</span>
        <span class="nav-tab-title">2. Prosedur &amp; Rumus</span>
      </button>
      <button class="nav-tab-card" id="tab-btn-3" onclick="requestModuleWithIllustration(3)" type="button">
        <span class="nav-tab-num">MODUL 03</span>
        <span class="nav-tab-title">3. Arena Simulasi &amp; Game</span>
      </button>
      <button class="nav-tab-card" id="tab-btn-4" onclick="requestModuleWithIllustration(4)" type="button">
        <span class="nav-tab-num">MODUL 04</span>
        <span class="nav-tab-title">4. LKM Digital</span>
      </button>
      <button class="nav-tab-card" id="tab-btn-5" onclick="requestModuleWithIllustration(5)" type="button">
        <span class="nav-tab-num">MODUL 05</span>
        <span class="nav-tab-title">5. Profil Pengembang</span>
      </button>
    </nav>

    <!-- ==================== TAB 1: MATERI TEORI LINGKARAN ==================== -->
    <div id="tab-content-1" class="tab-body active">
      <div class="panel-card">
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 16px;">
          <div>
            <span class="pill-tag">1. MATERI TEORI LINGKARAN • VISUAL INTERAKTIF</span>
            <h3 style="font-size: 1.4rem; margin-top: 6px;">Rangkuman Visual Unsur &amp; Teorema Lingkaran (Fase F)</h3>
          </div>
          <button class="btn btn-cyan btn-sm" onclick="requestModuleWithIllustration(3)" type="button">Lanjut ke Arena Game →</button>
        </div>

        <div class="theory-grid">
          <!-- Card 1: Unsur-unsur Lingkaran -->
          <div class="theory-item">
            <h4 style="color: var(--gold-light); font-size: 1.1rem;">A. Unsur-Unsur Lingkaran</h4>
            <svg viewBox="0 0 320 210" width="100%" style="background:#050914; border-radius:12px; border:1px solid var(--border-gold);">
              <circle cx="150" cy="105" r="76" fill="rgba(56,189,248,0.06)" stroke="#38BDF8" stroke-width="2.5"/>
              <path d="M 150 105 L 204 51 A 76 76 0 0 1 226 105 Z" fill="rgba(245,196,81,0.34)" stroke="#FFE082" stroke-width="1.8"/>
              <path d="M 96 159 L 204 159 A 76 76 0 0 1 96 159 Z" fill="rgba(167,139,250,0.38)"/>
              <line x1="150" y1="105" x2="204" y2="51" stroke="#10B981" stroke-width="3"/>
              <line x1="74" y1="105" x2="226" y2="105" stroke="#F43F5E" stroke-width="2.5"/>
              <line x1="96" y1="159" x2="204" y2="159" stroke="#A78BFA" stroke-width="3"/>
              <line x1="150" y1="105" x2="150" y2="159" stroke="#FBBF24" stroke-width="2" stroke-dasharray="4 3"/>
              <line x1="226" y1="25" x2="226" y2="185" stroke="#34D399" stroke-width="2.5" stroke-dasharray="5 3"/>
              <circle cx="150" cy="105" r="5" fill="#FFE082"/>
              <text x="155" y="100" fill="#FFE082" font-family="monospace" font-size="11" font-weight="bold">O</text>
              <text x="176" y="70" fill="#6EE7B7" font-family="monospace" font-size="10" font-weight="bold">r</text>
              <text x="95" y="99" fill="#FDA4AF" font-family="monospace" font-size="10" font-weight="bold">d = 2r</text>
              <text x="182" y="96" fill="#FDE68A" font-family="monospace" font-size="9.5" font-weight="bold">Juring</text>
              <text x="115" y="174" fill="#DDD6FE" font-family="monospace" font-size="9.5" font-weight="bold">Tembereng</text>
              <text x="232" y="45" fill="#6EE7B7" font-family="monospace" font-size="9.5" font-weight="bold">Singgung</text>
            </svg>
            <p style="font-size: 0.88rem; color: var(--text-sec);">
              • <strong>Jari-jari (r):</strong> Jarak dari pusat O ke tepi lingkaran.<br>
              • <strong>Diameter (d):</strong> Tali busur terpanjang melalui pusat (<em>d = 2r</em>).<br>
              • <strong>Juring:</strong> Daerah dibatasi 2 jari-jari &amp; 1 busur.<br>
              • <strong>Tembereng:</strong> Daerah dibatasi tali busur &amp; busur.<br>
              • <strong>Apotema:</strong> Jarak terpendek (tegak lurus) pusat O ke tali busur.
            </p>
          </div>

          <!-- Card 2: Sudut Pusat & Sudut Keliling -->
          <div class="theory-item">
            <h4 style="color: var(--cyan); font-size: 1.1rem;">B. Sudut Pusat &amp; Sudut Keliling</h4>
            <svg viewBox="0 0 320 210" width="100%" style="background:#050914; border-radius:12px; border:1px solid var(--border-cyan);">
              <circle cx="160" cy="110" r="76" fill="none" stroke="#38BDF8" stroke-width="2.5"/>
              <path d="M 102 158 A 76 76 0 0 0 218 158" fill="none" stroke="#10B981" stroke-width="5"/>
              <line x1="160" y1="110" x2="102" y2="158" stroke="#FFE082" stroke-width="2.8"/>
              <line x1="160" y1="110" x2="218" y2="158" stroke="#FFE082" stroke-width="2.8"/>
              <line x1="160" y1="34" x2="102" y2="158" stroke="#A78BFA" stroke-width="2.5"/>
              <line x1="160" y1="34" x2="218" y2="158" stroke="#A78BFA" stroke-width="2.5"/>
              <circle cx="160" cy="110" r="4.5" fill="#FFE082"/>
              <text x="160" y="25" text-anchor="middle" fill="#DDD6FE" font-family="monospace" font-size="11" font-weight="bold">C (β = ½α)</text>
              <text x="160" y="138" text-anchor="middle" fill="#FFE082" font-family="monospace" font-size="11" font-weight="bold">O (α = 2β)</text>
              <text x="90" y="168" fill="#6EE7B7" font-family="monospace" font-size="11" font-weight="bold">A</text>
              <text x="224" y="168" fill="#6EE7B7" font-family="monospace" font-size="11" font-weight="bold">B</text>
            </svg>
            <div class="formula-pill-box">∠ACB = ½ × ∠AOB &nbsp;|&nbsp; ∠AOB = 2 × ∠ACB</div>
            <p style="font-size: 0.88rem; color: var(--text-sec);">
              1. Sudut keliling besarnya <strong>setengah sudut pusat</strong> jika menghadap busur yang sama.<br>
              2. Sudut keliling yang menghadap diameter selalu <strong>90°</strong>.<br>
              3. Jumlah sudut berhadapan pada segiempat tali busur = <strong>180°</strong>.
            </p>
          </div>

          <!-- Card 3: Sudut Dalam & Sudut Luar Lingkaran -->
          <div class="theory-item">
            <h4 style="color: var(--emerald-light); font-size: 1.1rem;">C. Sudut Dalam &amp; Sudut Luar Lingkaran</h4>
            <svg viewBox="0 0 320 210" width="100%" style="background:#050914; border-radius:12px; border:1px solid rgba(16,185,129,0.4);">
              <!-- Left Mini Circle: Sudut Dalam -->
              <g transform="translate(82, 105)">
                <circle r="62" fill="none" stroke="#38BDF8" stroke-width="2"/>
                <line x1="-45" y1="-42" x2="45" y2="42" stroke="#FFE082" stroke-width="2.4"/>
                <line x1="-45" y1="42" x2="45" y2="-42" stroke="#FFE082" stroke-width="2.4"/>
                <circle cx="0" cy="0" r="4" fill="#F43F5E"/>
                <text x="0" y="-70" text-anchor="middle" fill="#FFE082" font-family="monospace" font-size="10" font-weight="bold">SUDUT DALAM (x)</text>
                <text x="0" y="78" text-anchor="middle" fill="#CBD5E1" font-family="monospace" font-size="9.5">x = ½(Busur₁ + Busur₂)</text>
              </g>
              <!-- Right Mini Circle: Sudut Luar -->
              <g transform="translate(228, 105)">
                <circle r="54" fill="none" stroke="#38BDF8" stroke-width="2"/>
                <line x1="80" y1="0" x2="-46" y2="-28" stroke="#10B981" stroke-width="2.4"/>
                <line x1="80" y1="0" x2="-46" y2="28" stroke="#10B981" stroke-width="2.4"/>
                <circle cx="80" cy="0" r="4.5" fill="#F43F5E"/>
                <text x="12" y="-70" text-anchor="middle" fill="#6EE7B7" font-family="monospace" font-size="10" font-weight="bold">SUDUT LUAR (y)</text>
                <text x="12" y="78" text-anchor="middle" fill="#CBD5E1" font-family="monospace" font-size="9.5">y = ½(BusurBesar − Kecil)</text>
              </g>
            </svg>
            <div class="formula-pill-box">
              ∠Dalam = ½ (α₁ + α₂) &nbsp;|&nbsp; ∠Luar = ½ (α_besar − α_kecil)
            </div>
            <p style="font-size: 0.88rem; color: var(--text-sec);">
              • <strong>Sudut Dalam:</strong> Perpotongan dua tali busur di dalam lingkaran sama dengan setengah <em>jumlah</em> dua busur di hadapannya.<br>
              • <strong>Sudut Luar:</strong> Perpotongan dua garis potong di luar lingkaran sama dengan setengah <em>selisih</em> busur besar dan busur kecil.
            </p>
          </div>

          <!-- Card 4: Panjang Busur, Luas Juring & Garis Singgung -->
          <div class="theory-item">
            <h4 style="color: var(--violet); font-size: 1.1rem;">D. Busur, Juring &amp; Garis Singgung</h4>
            <svg viewBox="0 0 320 210" width="100%" style="background:#050914; border-radius:12px; border:1px solid rgba(167,139,250,0.45);">
              <circle cx="115" cy="108" r="68" fill="none" stroke="#38BDF8" stroke-width="2.5"/>
              <path d="M 115 108 L 115 40 A 68 68 0 0 1 183 108 Z" fill="rgba(245,196,81,0.3)" stroke="#FFE082" stroke-width="2"/>
              <line x1="115" y1="108" x2="275" y2="108" stroke="#94A3B8" stroke-width="2" stroke-dasharray="4 3"/>
              <line x1="115" y1="40" x2="275" y2="108" stroke="#10B981" stroke-width="3"/>
              <rect x="115" y="40" width="10" height="10" fill="none" stroke="#FFE082" stroke-width="1.5"/>
              <circle cx="115" cy="108" r="4.5" fill="#FFE082"/>
              <circle cx="275" cy="108" r="5" fill="#F43F5E"/>
              <text x="100" y="114" fill="#FFE082" font-family="monospace" font-size="11" font-weight="bold">O</text>
              <text x="108" y="32" fill="#6EE7B7" font-family="monospace" font-size="11" font-weight="bold">T</text>
              <text x="281" y="112" fill="#FDA4AF" font-family="monospace" font-size="11" font-weight="bold">P</text>
              <text x="195" y="65" fill="#6EE7B7" font-family="monospace" font-size="10" font-weight="bold">PT = √(OP² − r²)</text>
            </svg>
            <div class="formula-pill-box">
              s = (θ/360°)·2πr &nbsp;|&nbsp; L = (θ/360°)·πr² &nbsp;|&nbsp; PT = √(OP² − r²)
            </div>
            <p style="font-size: 0.88rem; color: var(--text-sec);">
              • <strong>Garis Singgung:</strong> Selalu tegak lurus (90°) terhadap jari-jari di titik singgung T, sehingga berlaku Teorema Pythagoras pada △OTP.
            </p>
          </div>
        </div>
      </div>
    </div>

    <!-- ==================== TAB 2: PROSEDUR & RUMUS ==================== -->
    <div id="tab-content-2" class="tab-body">
      <div class="panel-card">
        <span class="pill-tag">2. PROSEDUR &amp; RUMUS • LANGKAH SISTEMATIS</span>
        <h3 style="font-size: 1.4rem; margin-top: 6px; margin-bottom: 16px;">Prosedur Penyelesaian Masalah Geometri Lingkaran</h3>

        <div class="theory-grid">
          <div class="theory-item">
            <h4 style="color: var(--gold-light);">Prosedur 1: Menentukan Besar Sudut Lingkaran</h4>
            <p style="font-size: 0.9rem; color: var(--text-sec);">
              <strong>Langkah 1:</strong> Identifikasi titik sudutnya (di pusat O, di keliling lingkaran, di dalam, atau di luar lingkaran).<br>
              <strong>Langkah 2:</strong> Tentukan busur yang dihadapi oleh sudut tersebut.<br>
              <strong>Langkah 3:</strong> Terapkan rumus yang sesuai:<br>
              • Menghadap busur sama: <span class="font-mono" style="color:var(--cyan);">∠Keliling = ½ × ∠Pusat</span><br>
              • Perpotongan dalam: <span class="font-mono" style="color:var(--gold-light);">∠Dalam = ½ × (Busur₁ + Busur₂)</span><br>
              • Perpotongan luar: <span class="font-mono" style="color:var(--emerald-light);">∠Luar = ½ × (Busur_Besar − Busur_Kecil)</span>
            </p>
          </div>

          <div class="theory-item">
            <h4 style="color: var(--cyan);">Prosedur 2: Menghitung Panjang Busur &amp; Luas Juring</h4>
            <p style="font-size: 0.9rem; color: var(--text-sec);">
              <strong>Langkah 1:</strong> Catat nilai jari-jari (<em>r</em>) dan sudut pusat (<em>θ</em>).<br>
              <strong>Langkah 2:</strong> Pilih nilai <em>π = 22/7</em> jika <em>r</em> kelipatan 7, atau <em>π = 3,14</em> jika bukan kelipatan 7.<br>
              <strong>Langkah 3:</strong> Sederhanakan pecahan sudut <span class="font-mono">θ / 360°</span>.<br>
              <strong>Langkah 4:</strong> Hitung dengan satuan yang tepat:<br>
              • Panjang Busur: <span class="font-mono" style="color:var(--cyan);">s = (θ/360°) × 2πr</span> (satuan: cm / m)<br>
              • Luas Juring: <span class="font-mono" style="color:var(--gold-light);">L = (θ/360°) × πr²</span> (satuan: cm² / m²)
            </p>
          </div>
        </div>

        <!-- Interactive Step-by-Step Verification Lab -->
        <div style="margin-top: 18px; padding: 20px; border-radius: 18px; background: rgba(5, 9, 20, 0.9); border: 1.5px solid var(--border-gold);">
          <h4 style="color: var(--gold-light); margin-bottom: 10px;">🧮 Laboratorium Verifikasi Langkah Perhitungan</h4>
          <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 12px; align-items: end;">
            <div class="form-field">
              <label for="proc-r">Jari-jari r (cm)</label>
              <input type="number" id="proc-r" class="input-control font-mono" value="14" min="1" max="500">
            </div>
            <div class="form-field">
              <label for="proc-theta">Sudut Pusat θ (°)</label>
              <input type="number" id="proc-theta" class="input-control font-mono" value="90" min="1" max="360">
            </div>
            <button class="btn btn-gold" id="btn-calc-proc" type="button">Tampilkan Langkah Hitung</button>
          </div>
          <div id="proc-steps-output" style="margin-top: 14px; padding: 14px; border-radius: 12px; background: rgba(12, 21, 48, 0.9); border: 1px solid var(--border-cyan); font-family: var(--font-mono); font-size: 0.88rem; line-height: 1.7; color: var(--text-main);"></div>
        </div>
      </div>
    </div>

    <!-- ==================== TAB 3: ARENA SIMULASI & GAMEPLAY KINESTETIK ==================== -->
    <div id="tab-content-3" class="tab-body">
      <!-- 4 Stage Selector Bar -->
      <div class="arena-stage-bar">
        <button class="stage-pill-btn active" id="stage-btn-1" onclick="selectArenaStage(1)" type="button">
          <div style="font-family: var(--font-mono); font-size: 0.74rem; color: var(--gold-light); font-weight: 800;">STAGE 1 • KINESTETIK</div>
          <div style="font-weight: 800; font-size: 0.95rem;">Drag &amp; Drop Unsur</div>
        </button>
        <button class="stage-pill-btn" id="stage-btn-2" onclick="selectArenaStage(2)" type="button">
          <div style="font-family: var(--font-mono); font-size: 0.74rem; color: var(--cyan); font-weight: 800;">STAGE 2 • KALIBRASI SLIDER</div>
          <div style="font-weight: 800; font-size: 0.95rem;">Sudut Pusat, Keliling &amp; Luar</div>
        </button>
        <button class="stage-pill-btn" id="stage-btn-3" onclick="selectArenaStage(3)" type="button">
          <div style="font-family: var(--font-mono); font-size: 0.74rem; color: var(--emerald-light); font-weight: 800;">STAGE 3 • DRAG MATCHING</div>
          <div style="font-weight: 800; font-size: 0.95rem;">Panjang Busur &amp; Luas Juring</div>
        </button>
        <button class="stage-pill-btn" id="stage-btn-4" onclick="selectArenaStage(4)" type="button">
          <div style="font-family: var(--font-mono); font-size: 0.74rem; color: var(--violet); font-weight: 800;">STAGE 4 • D-PAD &amp; WASD</div>
          <div style="font-weight: 800; font-size: 0.95rem;">Labirin Geometri</div>
        </button>
      </div>

      <!-- STAGE 1: TRUE DRAG & DROP UNSUR LINGKARAN -->
      <div id="arena-stage-1" class="arena-workspace">
        <div class="panel-card">
          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 12px;">
            <div>
              <span class="pill-tag">STAGE 1 • DRAG &amp; DROP MATCHING</span>
              <h3 style="font-size: 1.3rem; margin-top: 4px;">Seret Nama Unsur ke Bagian Lingkaran yang Tepat</h3>
            </div>
            <span class="hud-badge stars" id="s1-progress">Cocok: 0 / 6</span>
          </div>

          <div class="visual-stage-box">
            <svg id="s1-circle-svg" viewBox="0 0 420 350" width="100%" style="max-width: 430px; height: auto;">
              <!-- Outer Circle -->
              <circle cx="195" cy="175" r="120" fill="rgba(56, 189, 248, 0.05)" stroke="#38BDF8" stroke-width="3"/>
              <!-- 4. Juring OAB -->
              <path d="M 195 175 L 195 55 A 120 120 0 0 1 315 175 Z" fill="rgba(245, 196, 81, 0.28)" stroke="#F5C451" stroke-width="2"/>
              <!-- 2. Jari-jari OA -->
              <line x1="195" y1="175" x2="195" y2="55" stroke="#10B981" stroke-width="4.5" stroke-linecap="round"/>
              <!-- 3. Diameter CD -->
              <line x1="75" y1="175" x2="315" y2="175" stroke="#F43F5E" stroke-width="4" stroke-linecap="round"/>
              <!-- 5. Tali Busur EF -->
              <line x1="104" y1="252" x2="286" y2="252" stroke="#A78BFA" stroke-width="4.5" stroke-linecap="round"/>
              <!-- 6. Garis Singgung -->
              <line x1="315" y1="40" x2="315" y2="310" stroke="#34D399" stroke-width="4" stroke-dasharray="7 5"/>
              <rect x="303" y="163" width="12" height="12" fill="none" stroke="#34D399" stroke-width="1.5"/>
              <!-- 1. Titik Pusat O -->
              <circle cx="195" cy="175" r="8" fill="#FFE082" stroke="#050914" stroke-width="2"/>

              <!-- Drop Target Nodes on SVG -->
              <g class="s1-drop-target" data-target="pusat" transform="translate(174, 154)">
                <circle r="22" fill="rgba(244,63,94,0.22)" stroke="#F43F5E" stroke-width="2.5" stroke-dasharray="4 3"/>
                <text text-anchor="middle" dy="5" fill="#FFF" font-family="monospace" font-weight="900" font-size="13">①</text>
              </g>
              <g class="s1-drop-target" data-target="jari" transform="translate(174, 102)">
                <circle r="22" fill="rgba(16,185,129,0.22)" stroke="#10B981" stroke-width="2.5" stroke-dasharray="4 3"/>
                <text text-anchor="middle" dy="5" fill="#FFF" font-family="monospace" font-weight="900" font-size="13">②</text>
              </g>
              <g class="s1-drop-target" data-target="diameter" transform="translate(122, 175)">
                <circle r="22" fill="rgba(244,63,94,0.22)" stroke="#FDA4AF" stroke-width="2.5" stroke-dasharray="4 3"/>
                <text text-anchor="middle" dy="5" fill="#FFF" font-family="monospace" font-weight="900" font-size="13">③</text>
              </g>
              <g class="s1-drop-target" data-target="juring" transform="translate(248, 122)">
                <circle r="22" fill="rgba(245,196,81,0.25)" stroke="#FFE082" stroke-width="2.5" stroke-dasharray="4 3"/>
                <text text-anchor="middle" dy="5" fill="#FFF" font-family="monospace" font-weight="900" font-size="13">④</text>
              </g>
              <g class="s1-drop-target" data-target="talibusur" transform="translate(215, 252)">
                <circle r="22" fill="rgba(167,139,250,0.25)" stroke="#A78BFA" stroke-width="2.5" stroke-dasharray="4 3"/>
                <text text-anchor="middle" dy="5" fill="#FFF" font-family="monospace" font-weight="900" font-size="13">⑤</text>
              </g>
              <g class="s1-drop-target" data-target="singgung" transform="translate(315, 92)">
                <circle r="22" fill="rgba(52,211,153,0.25)" stroke="#34D399" stroke-width="2.5" stroke-dasharray="4 3"/>
                <text text-anchor="middle" dy="5" fill="#FFF" font-family="monospace" font-weight="900" font-size="13">⑥</text>
              </g>
            </svg>
          </div>
        </div>

        <div class="panel-card">
          <h4 style="color: var(--gold-light); margin-bottom: 6px;">Kartu Unsur Lingkaran (Tarik &amp; Lepaskan ke Target ①–⑥)</h4>
          <p style="font-size: 0.86rem; color: var(--text-sec); margin-bottom: 12px;">
            Seret kartu menggunakan jari (layar sentuh) atau mouse ke lingkaran target ①–⑥ yang sesuai pada gambar di samping!
          </p>

          <div class="drag-dock" id="s1-drag-dock"></div>

          <div id="s1-feedback" class="feedback-banner" style="margin-top: 12px;"></div>

          <div style="display: flex; justify-content: space-between; gap: 10px; margin-top: 16px;">
            <button class="btn btn-outline btn-sm" onclick="initStage1()" type="button">🔄 Acak Ulang Kartu</button>
            <button class="btn btn-emerald" id="btn-s1-next" style="display:none;" onclick="selectArenaStage(2)" type="button">Lanjut Stage 2 →</button>
          </div>
        </div>
      </div>

      <!-- STAGE 2: EKSPERIMEN & KALIBRASI SLIDER SUDUT PUSAT, KELILING, DALAM & LUAR -->
      <div id="arena-stage-2" class="arena-workspace" style="display: none;">
        <div class="panel-card">
          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 12px;">
            <div>
              <span class="pill-tag">STAGE 2 • SIMULASI &amp; KALIBRASI SUDUT</span>
              <h3 style="font-size: 1.3rem; margin-top: 4px;">Geser Slider untuk Mengamati &amp; Mengkalibrasi Sudut</h3>
            </div>
            <span class="hud-badge stars" id="s2-progress">Tantangan: 0 / 3</span>
          </div>

          <div class="visual-stage-box">
            <svg id="s2-angle-svg" viewBox="0 0 360 310" width="100%" style="max-width: 370px; height: auto;"></svg>
          </div>

          <div style="margin-top: 14px; padding: 14px 16px; border-radius: 14px; background: rgba(5,9,20,0.9); border: 1.5px solid var(--border-gold);">
            <div style="display: flex; justify-content: space-between; font-family: var(--font-mono); font-weight: 800; margin-bottom: 8px;">
              <span style="color: var(--gold-light);" id="s2-slider-label-left">Sudut Pusat α = 100°</span>
              <span style="color: var(--cyan);" id="s2-slider-label-right">Sudut Keliling β = 50°</span>
            </div>
            <input type="range" id="s2-angle-slider" class="kinesthetic-slider" min="40" max="170" step="2" value="100">
          </div>
        </div>

        <div class="panel-card">
          <div class="pill-tag" id="s2-mission-tag">KALIBRASI VISUAL 1 / 3</div>
          <h4 id="s2-mission-prompt" style="font-size: 1.12rem; margin-top: 10px; line-height: 1.5;">
            Geser slider Sudut Pusat (α) di samping hingga <strong>Sudut Keliling (β)</strong> tepat bernilai <strong>65°</strong>, lalu tekan tombol kunci!
          </h4>

          <div style="margin-top: 14px; padding: 14px; border-radius: 12px; background: rgba(5,9,20,0.88); border: 1px solid var(--border-cyan);">
            <div style="font-family: var(--font-mono); font-size: 0.82rem; color: var(--text-muted);">PEMBACAAN SENSOR REAL-TIME:</div>
            <div id="s2-live-sensor" style="font-family: var(--font-mono); font-size: 1.15rem; font-weight: 900; color: var(--gold-light); margin-top: 4px;">
              α = 100° → β = ½ × 100° = 50°
            </div>
          </div>

          <button class="btn btn-gold" id="btn-s2-lock" style="width: 100%; margin-top: 14px;" type="button">
            🎯 Kunci Kalibrasi Sudut Ini
          </button>

          <div id="s2-feedback" class="feedback-banner" style="margin-top: 12px;"></div>

          <div style="display: flex; justify-content: flex-end; margin-top: 16px;">
            <button class="btn btn-emerald" id="btn-s2-next" style="display:none;" onclick="selectArenaStage(3)" type="button">Lanjut Stage 3 →</button>
          </div>
        </div>
      </div>

      <!-- STAGE 3: TANTANGAN DRAG & DROP BUSUR & JURING -->
      <div id="arena-stage-3" class="arena-workspace" style="display: none;">
        <div class="panel-card">
          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 12px;">
            <div>
              <span class="pill-tag">STAGE 3 • SIMULATOR &amp; MATCHING BUSUR/JURING</span>
              <h3 style="font-size: 1.3rem; margin-top: 4px;">Eksplorasi Visual &amp; Cocokkan Hasil Busur / Juring</h3>
            </div>
            <span class="hud-badge stars" id="s3-progress">Terpecahkan: 0 / 3</span>
          </div>

          <div class="visual-stage-box">
            <svg id="s3-sector-svg" viewBox="0 0 340 260" width="100%" style="max-width: 340px; height: auto;"></svg>
          </div>

          <!-- Interactive Calculator Controls -->
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 12px;">
            <div class="form-field">
              <label for="s3-calc-r">Uji Jari-jari r (cm)</label>
              <input type="number" id="s3-calc-r" class="input-control font-mono" value="14" min="1" max="100">
            </div>
            <div class="form-field">
              <label for="s3-calc-theta">Uji Sudut Pusat θ (°)</label>
              <input type="number" id="s3-calc-theta" class="input-control font-mono" value="90" min="10" max="360">
            </div>
          </div>
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 10px; font-family: var(--font-mono); font-size: 0.86rem;">
            <div style="padding: 10px; border-radius: 10px; background: rgba(5,9,20,0.9); border: 1px solid var(--border-cyan);">
              Busur s = <strong id="s3-live-arc" style="color: var(--cyan);">22 cm</strong>
            </div>
            <div style="padding: 10px; border-radius: 10px; background: rgba(5,9,20,0.9); border: 1px solid var(--border-gold);">
              Juring L = <strong id="s3-live-area" style="color: var(--gold-light);">154 cm²</strong>
            </div>
          </div>
        </div>

        <div class="panel-card">
          <h4 style="color: var(--gold-light); margin-bottom: 6px;">Seret Kartu Nilai ke Slot Tantangan (Gunakan π = 22/7)</h4>
          <div id="s3-slots-container" style="display: flex; flex-direction: column; gap: 10px; margin-bottom: 12px;"></div>

          <div style="font-family: var(--font-mono); font-size: 0.78rem; color: var(--cyan); margin-bottom: 6px;">
            KARTU JAWABAN (SERET KE SLOT DI ATAS):
          </div>
          <div class="drag-dock" id="s3-chips-dock" style="min-height: 80px;"></div>

          <div id="s3-feedback" class="feedback-banner" style="margin-top: 12px;"></div>

          <div style="display: flex; justify-content: flex-end; margin-top: 14px;">
            <button class="btn btn-emerald" id="btn-s3-next" style="display:none;" onclick="selectArenaStage(4)" type="button">Lanjut Stage 4: Labirin →</button>
          </div>
        </div>
      </div>

      <!-- STAGE 4: PETUALANGAN LABIRIN GEOMETRI (D-PAD & WASD + KINESTETIK GATE) -->
      <div id="arena-stage-4" class="arena-workspace" style="display: none;">
        <div class="panel-card">
          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 12px;">
            <div>
              <span class="pill-tag">STAGE 4 • PETUALANGAN LABIRIN GEOMETRI</span>
              <h3 style="font-size: 1.3rem; margin-top: 4px;">Tembus 4 Gerbang Teorema Menuju Trofi FINISH</h3>
            </div>
            <span class="hud-badge stars" id="s4-progress">Gerbang Terbuka: 0 / 4</span>
          </div>

          <div class="visual-stage-box">
            <svg id="s4-maze-svg" viewBox="0 0 440 320" width="100%" style="max-width: 440px; height: auto;"></svg>
          </div>
        </div>

        <div class="panel-card">
          <h4 style="color: var(--gold-light);">Kontrol Navigasi Multi-Device</h4>
          <p style="font-size: 0.88rem; color: var(--text-sec); margin: 6px 0 10px;">
            Gerakkan titik sinyal (<strong style="color:var(--cyan);">●</strong>) ke setiap <strong>Gerbang Kunci (🔒)</strong> lalu menuju <strong>Trofi (🏆)</strong> menggunakan <strong>D-Pad Sentuh</strong> di bawah atau tombol <strong>Panah / WASD</strong> keyboard.
          </p>

          <div class="dpad-box">
            <div></div>
            <button class="dpad-btn" onclick="moveMazePlayer(0, -1)" type="button" aria-label="Atas">▲</button>
            <div></div>
            <button class="dpad-btn" onclick="moveMazePlayer(-1, 0)" type="button" aria-label="Kiri">◄</button>
            <button class="dpad-btn" style="font-size: 0.72rem; font-family: var(--font-mono);" disabled>GRID</button>
            <button class="dpad-btn" onclick="moveMazePlayer(1, 0)" type="button" aria-label="Kanan">►</button>
            <div></div>
            <button class="dpad-btn" onclick="moveMazePlayer(0, 1)" type="button" aria-label="Bawah">▼</button>
            <div></div>
          </div>

          <div id="s4-feedback" class="feedback-banner" style="margin-top: 10px;"></div>

          <div style="display: flex; justify-content: space-between; gap: 10px; margin-top: 14px;">
            <button class="btn btn-outline btn-sm" onclick="initStage4Maze()" type="button">🔄 Reset Labirin</button>
            <button class="btn btn-gold" id="btn-s4-finish" style="display:none;" onclick="openFinalResultsScreen()" type="button">🏆 Lihat Hasil Akhir &amp; Leaderboard →</button>
          </div>
        </div>
      </div>
    </div>

    <!-- ==================== TAB 4: LKM DIGITAL (LEMBAR KERJA MURID) ==================== -->
    <div id="tab-content-4" class="tab-body">
      <div class="panel-card">
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 16px;">
          <div>
            <span class="pill-tag">4. LKM DIGITAL • LEMBAR KERJA MURID INTERAKTIF</span>
            <h3 style="font-size: 1.4rem; margin-top: 6px;">Eksplorasi Kontekstual Lingkaran — Fase F</h3>
          </div>
          <div style="display: flex; gap: 10px; flex-wrap: wrap;">
            <button class="btn btn-gold btn-sm" id="btn-lkm-check" type="button">✓ Periksa Jawaban LKM</button>
            <button class="btn btn-cyan btn-sm" id="btn-lkm-print" type="button">🖨 Cetak LKM / PDF</button>
          </div>
        </div>

        <div style="display: flex; flex-direction: column; gap: 14px;">
          <div class="lkm-question-card">
            <div style="font-family: var(--font-mono); font-size: 0.78rem; color: var(--gold-light);">AKTIVITAS 1 • HUBUNGAN SUDUT PUSAT &amp; SUDUT KELILING</div>
            <p style="font-size: 0.94rem;">
              Pada sebuah jam dinding berbentuk lingkaran berpusat di O, sudut pusat <strong>∠AOB = 136°</strong> menghadap busur AB. Jika titik C berada pada keliling lingkaran dan menghadap busur AB yang sama, berapakah besar <strong>∠ACB</strong> (dalam derajat)?
            </p>
            <div style="display: flex; gap: 10px; align-items: center; max-width: 320px;">
              <input type="number" id="lkm-q1" class="input-control font-mono" placeholder="Jawaban angka...">
              <span class="font-mono" style="color: var(--cyan); font-weight: 800;">derajat (°)</span>
            </div>
            <div id="lkm-fb-1" class="feedback-banner"></div>
          </div>

          <div class="lkm-question-card">
            <div style="font-family: var(--font-mono); font-size: 0.78rem; color: var(--cyan);">AKTIVITAS 2 • SUDUT LUAR LINGKARAN</div>
            <p style="font-size: 0.94rem;">
              Dua garis potong berpotongan di titik P di luar lingkaran, memotong busur besar sebesar <strong>140°</strong> dan busur kecil sebesar <strong>50°</strong>. Berapakah besar sudut luar <strong>∠P</strong> (dalam derajat)?
            </p>
            <div style="display: flex; gap: 10px; align-items: center; max-width: 320px;">
              <input type="number" id="lkm-q2" class="input-control font-mono" placeholder="Jawaban angka...">
              <span class="font-mono" style="color: var(--cyan); font-weight: 800;">derajat (°)</span>
            </div>
            <div id="lkm-fb-2" class="feedback-banner"></div>
          </div>

          <div class="lkm-question-card">
            <div style="font-family: var(--font-mono); font-size: 0.78rem; color: var(--emerald-light);">AKTIVITAS 3 • MASALAH KONTEKSTUAL TAMAN LINGKARAN SMAN 6 SOPPENG</div>
            <p style="font-size: 0.94rem;">
              SMAN 6 Soppeng merancang taman berbentuk lingkaran berjari-jari <strong>r = 7 meter</strong> (gunakan <strong>π = 22/7</strong>).<br>
              a) Berapa panjang pagar keliling seluruh taman tersebut (meter)?<br>
              b) Jika seperempat bagian taman (<strong>θ = 90°</strong>) ditanami bunga hias berbentuk juring, berapa luas juring taman bunga tersebut (m²)?
            </p>
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; max-width: 560px;">
              <div class="form-field">
                <label for="lkm-q3a">a) Keliling Taman (meter)</label>
                <input type="number" id="lkm-q3a" class="input-control font-mono" placeholder="Isi angka...">
              </div>
              <div class="form-field">
                <label for="lkm-q3b">b) Luas Juring 90° (m²)</label>
                <input type="number" step="0.1" id="lkm-q3b" class="input-control font-mono" placeholder="Contoh: 38.5">
              </div>
            </div>
            <div id="lkm-fb-3" class="feedback-banner"></div>
          </div>

          <div class="lkm-question-card">
            <div style="font-family: var(--font-mono); font-size: 0.78rem; color: var(--violet);">AKTIVITAS 4 • GARIS SINGGUNG LINGKARAN</div>
            <p style="font-size: 0.94rem;">
              Sebuah titik P berjarak <strong>13 cm</strong> dari titik pusat O sebuah lingkaran yang berjari-jari <strong>r = 5 cm</strong>. Berapakah panjang garis singgung <strong>PT</strong> yang ditarik dari titik P ke titik singgung T pada lingkaran (cm)?
            </p>
            <div style="display: flex; gap: 10px; align-items: center; max-width: 320px;">
              <input type="number" id="lkm-q4" class="input-control font-mono" placeholder="Jawaban angka...">
              <span class="font-mono" style="color: var(--cyan); font-weight: 800;">cm</span>
            </div>
            <div id="lkm-fb-4" class="feedback-banner"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- ==================== TAB 5: PROFIL PENGEMBANG ==================== -->
    <div id="tab-content-5" class="tab-body">
      <div class="panel-card">
        <span class="pill-tag">5. PROFIL PENGEMBANG &amp; KEPEMILIKAN APLIKASI</span>
        <h3 style="font-size: 1.45rem; margin-top: 8px; margin-bottom: 16px;">Informasi Karya Digital &amp; Hak Milik Pribadi</h3>

        <div class="theory-grid">
          <div class="theory-item">
            <h4 style="color: var(--gold-light); font-size: 1.12rem;">Identitas Pemilik &amp; Pengembang Sah</h4>
            <p id="profile-owner-details" style="font-size: 0.94rem; color: var(--text-sec); line-height: 1.75;">
              • <strong>Pemilik &amp; Pengembang:</strong> Syarifah Dahniar, S.T., M.Pd.<br>
              • <strong>Satuan Pendidikan:</strong> SMAN 6 Soppeng<br>
              • <strong>Instansi Pembina:</strong> Dinas Pendidikan Provinsi Sulawesi Selatan<br>
              • <strong>Program:</strong> 10.000 Karya Digital Guru Tahun 2026<br>
              • <strong>Nama Gim Edukasi:</strong> CIRCLE HUNTER — Berburu Rahasia Lingkaran<br>
              • <strong>Status Lisensi:</strong> Hak Cipta Milik Pribadi Pengembang (100% Offline Single-File App).
            </p>
          </div>

          <div class="theory-item">
            <h4 style="color: var(--cyan); font-size: 1.12rem;">Capaian &amp; Tujuan Pembelajaran (Kelas XI / Fase F)</h4>
            <p style="font-size: 0.92rem; color: var(--text-sec); line-height: 1.65;">
              <strong>Capaian Pembelajaran (CP):</strong><br>
              Menerapkan, mengidentifikasi, dan menjelaskan hubungan antara unsur-unsur lingkaran untuk menyelesaikan masalah.<br><br>
              <strong>Tujuan Pembelajaran (TP):</strong><br>
              1. Mengidentifikasi hubungan antara unsur-unsur lingkaran (sudut pusat, sudut keliling, sudut luar, sudut dalam, jari-jari, tali busur, panjang busur, luas juring, dan garis singgung).<br>
              2. Menentukan besar sudut pusat, sudut keliling, sudut luar, dan sudut dalam.<br>
              3. Menerapkan hubungan antara unsur-unsur lingkaran untuk menyelesaikan masalah kontekstual/nyata.
            </p>
          </div>
        </div>

        <!-- Studio Personalisasi Milik Sendiri -->
        <div style="margin-top: 18px; padding: 20px; border-radius: 18px; background: rgba(5, 9, 20, 0.92); border: 1.5px solid var(--border-gold-hi);">
          <h4 style="color: var(--gold-light); margin-bottom: 6px;">🔐 Studio Kepemilikan &amp; Personalisasi Aplikasi Milik Saya</h4>
          <p style="font-size: 0.86rem; color: var(--text-sec); margin-bottom: 12px;">
            Sesuaikan identitas kepemilikan Anda di bawah, lalu klik <strong>Simpan File APK/HTML Milik Saya</strong> untuk mengunduh salinan aplikasi yang sudah tertanam permanen foto sampul, foto pemilik, dan seluruh lembaran ilustrasi Anda.
          </p>
          <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 12px;">
            <div class="form-field">
              <label for="edit-owner-name">Nama Pemilik / Pengembang</label>
              <input type="text" id="edit-owner-name" class="input-control" value="Syarifah Dahniar, S.T., M.Pd.">
            </div>
            <div class="form-field">
              <label for="edit-owner-school">Satuan Pendidikan / Sekolah</label>
              <input type="text" id="edit-owner-school" class="input-control" value="SMAN 6 Soppeng">
            </div>
          </div>
          <div class="form-field" style="margin-top: 10px;">
            <label for="edit-owner-quote">Pesan Pembuka di Panel Cover Petualangan</label>
            <input type="text" id="edit-owner-quote" class="input-control" value="“Assalamu’alaikum, Tim Petualang Circle Hunter! Mari taklukkan 4 Sektor Rahasia Lingkaran melalui eksplorasi visual, kalibrasi sudut, kalkulator busur &amp; juring, hingga Labirin Geometri!”">
          </div>
          <div style="display: flex; gap: 10px; flex-wrap: wrap; margin-top: 14px;">
            <button class="btn btn-emerald btn-sm" id="btn-save-ownership" type="button">✓ Terapkan Identitas Milik Saya</button>
            <button class="btn btn-gold btn-sm" onclick="downloadPersonalizedApkHtml()" type="button">💾 Unduh File Mandiri (Foto &amp; Identitas Tertanam)</button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 4: LAYAR HASIL AKHIR & LEADERBOARD LOKAL ==================== -->
  <section id="screen-results" class="screen">
    <div class="arena-workspace">
      <div class="panel-card" style="text-align: center;">
        <div class="pill-tag" style="margin: 0 auto;">🏆 REKAPITULASI PENCAPAIAN AKHIR</div>
        <h2 class="font-royal" id="res-player-name" style="font-size: 1.9rem; color: var(--gold-light); margin-top: 12px;">
          Nama Siswa
        </h2>
        <div id="res-player-class" style="font-family: var(--font-mono); color: var(--cyan); font-weight: 800;">
          Kelas XI • SMAN 6 Soppeng
        </div>

        <div style="margin: 16px auto; padding: 12px 22px; border-radius: 999px; background: rgba(245,196,81,0.16); border: 1.5px solid var(--gold-light); color: var(--gold-light); font-weight: 900; font-size: 1.12rem; width: fit-content;" id="res-achievement-title">
          🔭 Penjelajah Pemula (Rookie Scout)
        </div>

        <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 12px;">
          <div style="padding: 14px; border-radius: 14px; background: rgba(5,9,20,0.9); border: 1px solid var(--border-cyan);">
            <div style="font-size: 0.75rem; font-family: var(--font-mono); color: var(--text-muted);">SKOR AKHIR</div>
            <div id="res-final-score" style="font-family: var(--font-mono); font-size: 1.45rem; font-weight: 900; color: var(--cyan);">0</div>
          </div>
          <div style="padding: 14px; border-radius: 14px; background: rgba(5,9,20,0.9); border: 1px solid var(--border-emerald);">
            <div style="font-size: 0.75rem; font-family: var(--font-mono); color: var(--text-muted);">KEBERHASILAN</div>
            <div id="res-percent" style="font-family: var(--font-mono); font-size: 1.45rem; font-weight: 900; color: var(--emerald-light);">0%</div>
          </div>
          <div style="padding: 14px; border-radius: 14px; background: rgba(5,9,20,0.9); border: 1px solid var(--border-gold);">
            <div style="font-size: 0.75rem; font-family: var(--font-mono); color: var(--text-muted);">BINTANG</div>
            <div id="res-stars" style="font-family: var(--font-mono); font-size: 1.45rem; font-weight: 900; color: var(--gold-light);">0 / 12 ★</div>
          </div>
        </div>

        <div style="display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; margin-top: 20px;">
          <button class="btn btn-gold" id="btn-print-final" type="button">🖨 Cetak Hasil / PDF</button>
          <button class="btn btn-cyan" id="btn-play-again" type="button">🔄 Main Lagi</button>
          <button class="btn btn-outline" id="btn-reset-all" style="border-color: var(--rose); color: #FDA4AF;" type="button">🗑 Reset Progres</button>
        </div>
      </div>

      <!-- Local Leaderboard Panel -->
      <div class="panel-card">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px;">
          <div>
            <span class="pill-tag">🏅 PAPAN PERINGKAT LOKAL (LEADERBOARD)</span>
            <h3 style="font-size: 1.3rem; margin-top: 6px;">Top Investigator Circle Hunter</h3>
          </div>
          <button class="btn btn-outline btn-sm" onclick="enterDashboardDirect(3)" type="button">← Kembali ke Arena</button>
        </div>

        <div style="overflow-x: auto;">
          <table class="data-table">
            <thead>
              <tr>
                <th>Peringkat</th>
                <th>Nama Siswa</th>
                <th>Kelas</th>
                <th>Bintang</th>
                <th>Skor</th>
              </tr>
            </thead>
            <tbody id="leaderboard-tbody"></tbody>
          </table>
        </div>
      </div>
    </div>
  </section>

</div>

<!-- ==================== MODAL: GERBANG TEOREMA LABIRIN (KINESTETIK CHIP MATCH) ==================== -->
<div id="maze-gate-modal" class="modal-backdrop">
  <div class="modal-dialog">
    <div style="display: flex; justify-content: space-between; align-items: center;">
      <span class="pill-tag" id="mg-title">🔒 GERBANG TEOREMA 1 / 4</span>
      <span class="font-mono" style="color: var(--gold-light); font-weight: 800;">+30 POIN</span>
    </div>

    <p id="mg-prompt" style="font-size: 1.02rem; font-weight: 700; line-height: 1.5;">
      Pertanyaan gerbang teorema.
    </p>

    <div style="padding: 14px; border-radius: 14px; background: rgba(5,9,20,0.92); border: 2px dashed var(--cyan); text-align: center;">
      <div style="font-family: var(--font-mono); font-size: 0.76rem; color: var(--text-muted); margin-bottom: 4px;">
        SERET ATAU KETUK KARTU NILAI DI BAWAH KE KOTAK KUNCI INI:
      </div>
      <div id="mg-keyhole" style="min-height: 48px; display: flex; align-items: center; justify-content: center; font-family: var(--font-mono); font-size: 1.15rem; font-weight: 900; color: var(--gold-light);">
        [ ? — Menunggu Kunci Geometri ]
      </div>
    </div>

    <div class="drag-dock" id="mg-chips-container" style="min-height: 70px;"></div>
    <div id="mg-feedback" class="feedback-banner"></div>

    <div style="display: flex; justify-content: flex-end;">
      <button class="btn btn-outline btn-sm" onclick="closeMazeGateModal()" type="button">Tutup Gerbang</button>
    </div>
  </div>
</div>

<!-- ==================== MODAL: PENGELOLA 6 LEMBARAN KOSONG / UNGGAH FOTO ==================== -->
<div id="sheets-manager-modal" class="modal-backdrop">
  <div class="modal-dialog" style="max-width: 860px;">
    <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;">
      <div>
        <span class="pill-tag">🖼 LEMBARAN ILUSTRASI SIAP UNGGAH FOTO</span>
        <h3 style="font-size: 1.25rem; color: var(--gold-light); margin-top: 6px;">Kelola Foto untuk 6 Lembaran Pengantar</h3>
      </div>
      <button class="btn btn-outline btn-sm" onclick="closeSheetsManagerModal()" type="button">✕ Tutup</button>
    </div>
    <p style="font-size: 0.86rem; color: var(--text-sec);">
      Klik kotak lembaran kosong di bawah untuk mengunggah file foto/gambar (JPG, PNG, WEBP) dari perangkat Anda. Foto otomatis tersimpan di browser dan tampil saat siswa menekan tombol terkait.
    </p>
    <input type="file" id="manager-file-input" accept="image/*" style="display: none;">
    <div class="sheet-manager-grid" id="sheets-manager-grid"></div>
  </div>
</div>

<script>
/* ============================================================================
   1. BUILT-IN WEB AUDIO API SYNTHESIZER (ZERO EXTERNAL MP3/WAV FILES)
   ============================================================================ */
const AudioEngine = {
  muted: false,
  ctx: null,
  init() {
    if (!this.ctx) {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (AC) this.ctx = new AC();
    }
    if (this.ctx && this.ctx.state === 'suspended') {
      this.ctx.resume().catch(() => {});
    }
  },
  tone(freq, type = 'sine', dur = 0.14, vol = 0.13, delay = 0) {
    if (this.muted) return;
    try {
      this.init();
      if (!this.ctx) return;
      const t = this.ctx.currentTime + delay;
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, t);
      gain.gain.setValueAtTime(vol, t);
      gain.gain.exponentialRampToValueAtTime(0.001, t + dur);
      osc.connect(gain);
      gain.connect(this.ctx.destination);
      osc.start(t);
      osc.stop(t + dur);
    } catch (e) {}
  },
  click() { this.tone(580, 'triangle', 0.08, 0.1); },
  step() { this.tone(420, 'sine', 0.06, 0.07); },
  correct() {
    this.tone(523.25, 'triangle', 0.14, 0.14, 0);
    this.tone(659.25, 'triangle', 0.18, 0.14, 0.09);
  },
  wrong() {
    this.tone(210, 'sawtooth', 0.15, 0.1, 0);
    this.tone(165, 'sawtooth', 0.18, 0.1, 0.09);
  },
  starBonus() {
    [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
      this.tone(f, 'triangle', 0.22, 0.15, i * 0.09);
    });
  }
};

document.getElementById('btn-audio-toggle').addEventListener('click', (e) => {
  AudioEngine.muted = !AudioEngine.muted;
  e.target.textContent = AudioEngine.muted ? '🔇 Suara: OFF' : '🔊 Suara: ON';
  if (!AudioEngine.muted) AudioEngine.click();
});

document.getElementById('btn-fullscreen-toggle').addEventListener('click', () => {
  AudioEngine.click();
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen().catch(() => {});
  } else {
    document.exitFullscreen().catch(() => {});
  }
});

/* ============================================================================
   2. GLOBAL GAME STATE & HUD MANAGEMENT
   ============================================================================ */
const GameState = {
  studentName: 'Siswa',
  studentClass: 'XI',
  activeTab: 1,
  activeStage: 1,
  stageScores: { 1: 0, 2: 0, 3: 0, 4: 0 },
  stageStars: { 1: 0, 2: 0, 3: 0, 4: 0 },
  stageDone: { 1: false, 2: false, 3: false, 4: false },
  lkmScore: 0
};

function getTotalScore() {
  return Object.values(GameState.stageScores).reduce((a, b) => a + b, 0) + GameState.lkmScore;
}

function getTotalStars() {
  return Object.values(GameState.stageStars).reduce((a, b) => a + b, 0);
}

function updateHUD() {
  document.getElementById('hud-name').textContent = GameState.studentName;
  document.getElementById('hud-class').textContent = GameState.studentClass;
  document.getElementById('hud-score').textContent = getTotalScore();
  document.getElementById('hud-stars').textContent = getTotalStars();
  document.getElementById('hud-level').textContent = `STAGE ${GameState.activeStage}/4`;
  document.getElementById('dash-welcome-name').textContent = GameState.studentName;
}

function switchScreen(screenId) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(screenId).classList.add('active');
  const hud = document.getElementById('main-hud');
  if (screenId === 'screen-cover' || screenId === 'screen-login') {
    hud.classList.remove('active');
  } else {
    hud.classList.add('active');
  }
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function showCoverScreen() {
  AudioEngine.click();
  switchScreen('screen-cover');
}

function goToPlayerLogin() {
  AudioEngine.correct();
  switchScreen('screen-login');
}

function showLoginScreen() {
  AudioEngine.click();
  switchScreen('screen-login');
}

/* ============================================================================
   3. LOGIN SCREEN & INTERACTIVE NUMERACY SYMBOLS
   ============================================================================ */
const LoginSymbols = [
  { label: 'π ≈ 22/7', title: 'π ≈ 3,14 atau 22/7 • Konstanta Lingkaran', desc: 'Perbandingan keliling lingkaran dengan diameternya (K / d = π).' },
  { label: 'd = 2r', title: 'd = 2r • Diameter & Jari-jari', desc: 'Diameter adalah tali busur terpanjang yang melalui titik pusat O.' },
  { label: 'β = ½α', title: 'β = ½α • Sudut Keliling & Sudut Pusat', desc: 'Sudut keliling besarnya setengah sudut pusat yang menghadap busur sama.' },
  { label: '∠Dalam', title: '∠Dalam = ½(Busur₁ + Busur₂)', desc: 'Sudut perpotongan dua tali busur di dalam lingkaran.' },
  { label: '∠Luar', title: '∠Luar = ½(Busur_Besar − Busur_Kecil)', desc: 'Sudut perpotongan dua garis potong di luar lingkaran.' },
  { label: 's = (θ/360°)·2πr', title: 's = (θ / 360°) × 2πr • Panjang Busur', desc: 'Panjang lengkungan lingkaran yang bersesuaian dengan sudut pusat θ.' },
  { label: 'L = (θ/360°)·πr²', title: 'L = (θ / 360°) × πr² • Luas Juring', desc: 'Luas sektor lingkaran yang dibatasi dua jari-jari dan satu busur.' },
  { label: 'PT = √(OP²−r²)', title: 'PT = √(OP² − r²) • Garis Singgung', desc: 'Garis singgung selalu tegak lurus (90°) terhadap jari-jari di titik singgung.' }
];

function renderLoginSymbols() {
  const box = document.getElementById('login-symbol-chips');
  box.innerHTML = '';
  LoginSymbols.forEach((item, i) => {
    const b = document.createElement('button');
    b.type = 'button';
    b.className = 'sym-chip' + (i === 0 ? ' active' : '');
    b.textContent = item.label;
    b.addEventListener('click', () => {
      AudioEngine.click();
      box.querySelectorAll('.sym-chip').forEach(c => c.classList.remove('active'));
      b.classList.add('active');
      document.getElementById('sym-readout-title').textContent = item.title;
      document.getElementById('sym-readout-desc').textContent = item.desc;
    });
    box.appendChild(b);
  });
}

document.getElementById('btn-start-adventure').addEventListener('click', () => {
  const nameVal = document.getElementById('inp-student-name').value.trim();
  const classVal = document.getElementById('inp-student-class').value.trim();
  const errBox = document.getElementById('login-error-banner');

  if (!nameVal || !classVal) {
    AudioEngine.wrong();
    errBox.classList.add('show');
    return;
  }

  errBox.classList.remove('show');
  GameState.studentName = nameVal;
  GameState.studentClass = classVal;
  updateHUD();
  AudioEngine.correct();

  // Tampilkan Lembar Tampilan Ilustrasi Pembuka sebelum masuk ke Dashboard Utama
  openIllustratedBriefing('welcome');
});

/* ============================================================================
   4. LEMBAR TAMPILAN ILUSTRASI KOSONG (SIAP UNGGAH FOTO) SEBELUM MASUK MODUL
   ============================================================================ */
const SHEETS_STORAGE_KEY = 'circle_hunter_custom_sheets_v1';
let CustomSheetsCache = {};
let activeBriefingKey = 'welcome';
let managerTargetKey = 'welcome';

function loadSavedSheets() {
  try {
    const raw = localStorage.getItem(SHEETS_STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (parsed && typeof parsed === 'object') CustomSheetsCache = parsed;
    }
  } catch (e) {}
}
loadSavedSheets();

function saveSheetsToStorage() {
  try {
    localStorage.setItem(SHEETS_STORAGE_KEY, JSON.stringify(CustomSheetsCache));
  } catch (e) {}
}

function processUploadedPhoto(slotKey, file, onDone) {
  if (!file || !file.type.startsWith('image/')) {
    AudioEngine.wrong();
    return;
  }
  const reader = new FileReader();
  reader.onload = (ev) => {
    const img = new Image();
    img.onload = () => {
      const maxW = 1280;
      let w = img.width;
      let h = img.height;
      if (w > maxW) {
        h = Math.round((h * maxW) / w);
        w = maxW;
      }
      const canvas = document.createElement('canvas');
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext('2d');
      ctx.drawImage(img, 0, 0, w, h);
      const compressedDataUrl = canvas.toDataURL('image/jpeg', 0.86);
      CustomSheetsCache[slotKey] = compressedDataUrl;
      saveSheetsToStorage();
      AudioEngine.correct();
      if (onDone) onDone();
    };
    img.src = ev.target.result;
  };
  reader.readAsDataURL(file);
}

function clearCustomSheetPhoto(slotKey, onDone) {
  delete CustomSheetsCache[slotKey];
  saveSheetsToStorage();
  AudioEngine.click();
  if (onDone) onDone();
}

const ModuleBriefings = {
  cover: {
    shortLabel: '00. Sampul Pembuka Petualangan',
    badge: 'SAMPUL UTAMA • CIRCLE HUNTER',
    title: 'Sampul Pembuka Games Petualang Circle Hunter',
    desc: 'Lembaran sampul utama pada panel pembuka aplikasi.',
    bullets: [],
    btnText: 'Lanjut →',
    onEnter: () => goToPlayerLogin(),
    onBack: () => showCoverScreen()
  },
  welcome: {
    shortLabel: '01. Gerbang Masuk Siswa',
    badge: 'LEMBAR ILUSTRASI 01 • GERBANG EKSPEDISI',
    title: 'Selamat Datang di Ekspedisi Circle Hunter!',
    desc: 'Sebelum memasuki Dashboard Menu Utama, perhatikan lembaran ilustrasi pembuka petualangan geometri lingkaran Kelas XI (Fase F) ini.',
    bullets: [
      'Gunakan 5 Tab Navigasi Utama untuk mempelajari teori, prosedur rumus, arena simulasi kinestetik, LKM Digital, dan profil pengembang.',
      'Semua tantangan di Arena Game diselesaikan melalui interaksi langsung (Drag & Drop, Slider Sudut, Matching Kartu, dan Labirin D-Pad/WASD).',
      'Kumpulkan skor dan bintang tertinggi untuk tampil di Papan Peringkat Lokal dan cetak hasil belajarmu dalam format PDF.'
    ],
    btnText: 'Masuk ke Dashboard Menu Utama →',
    onEnter: () => enterDashboardDirect(1),
    onBack: () => switchScreen('screen-login')
  },
  1: {
    shortLabel: '1. Materi Teori Lingkaran',
    badge: 'LEMBAR ILUSTRASI 01 • MATERI TEORI',
    title: '1. Materi Teori Lingkaran',
    desc: 'Lembaran ilustrasi pengantar Materi Teori Lingkaran. Siap disempurnakan dengan file foto/gambar yang Anda unggah.',
    bullets: [
      'Identifikasi jari-jari, diameter, tali busur, juring, tembereng, apotema, dan garis singgung.',
      'Teorema sudut pusat (α = 2β), sudut keliling (β = ½α), sudut dalam, dan sudut luar lingkaran.',
      'Konsep panjang busur, luas juring, serta sifat tegak lurus garis singgung lingkaran.'
    ],
    btnText: 'Masuk ke Inti Materi Teori →',
    onEnter: () => enterDashboardDirect(1),
    onBack: () => switchScreen('screen-dashboard')
  },
  2: {
    shortLabel: '2. Prosedur & Rumus',
    badge: 'LEMBAR ILUSTRASI 02 • PROSEDUR & RUMUS',
    title: '2. Prosedur & Rumus Lingkaran',
    desc: 'Lembaran ilustrasi pengantar Prosedur & Rumus. Unggah foto infografis atau ilustrasi rumus Anda di sebelah kiri.',
    bullets: [
      'Prosedur bertahap mengidentifikasi sudut pusat, sudut keliling, sudut dalam, dan sudut luar.',
      'Strategi memilih konstanta π = 22/7 atau π = 3,14 agar perhitungan cepat dan akurat.',
      'Dilengkapi Laboratorium Verifikasi Langkah Perhitungan otomatis.'
    ],
    btnText: 'Masuk ke Inti Prosedur & Rumus →',
    onEnter: () => enterDashboardDirect(2),
    onBack: () => switchScreen('screen-dashboard')
  },
  3: {
    shortLabel: '3. Arena Simulasi & Game',
    badge: 'LEMBAR ILUSTRASI 03 • ARENA SIMULASI & GAME',
    title: '3. Arena Simulasi & Game Kinestetik',
    desc: 'Lembaran ilustrasi pengantar Arena Game. Unggah foto/ilustrasi tantangan game untuk menyambut siswa sebelum bermain.',
    bullets: [
      'Stage 1: Drag & Drop Unsur Lingkaran ke titik/garis yang tepat pada diagram.',
      'Stage 2: Kalibrasi Slider Sudut Pusat, Sudut Keliling, Sudut Dalam & Sudut Luar.',
      'Stage 3 & 4: Matching Kartu Busur/Juring + Petualangan Labirin Geometri (D-Pad & WASD).'
    ],
    btnText: 'Masuk ke Inti Arena Game →',
    onEnter: () => enterDashboardDirect(3),
    onBack: () => switchScreen('screen-dashboard')
  },
  4: {
    shortLabel: '4. LKM Digital',
    badge: 'LEMBAR ILUSTRASI 04 • LKM DIGITAL',
    title: '4. LKM Digital Interaktif Fase F',
    desc: 'Lembaran ilustrasi pengantar LKM Digital. Unggah foto ilustrasi studi kasus atau lembar aktivitas siswa di sini.',
    bullets: [
      'Menentukan besar sudut keliling dan sudut luar lingkaran.',
      'Menyelesaikan studi kasus kontekstual Taman Lingkaran SMAN 6 Soppeng.',
      'Menghitung panjang garis singgung lingkaran menggunakan Teorema Pythagoras.'
    ],
    btnText: 'Masuk ke Inti LKM Digital →',
    onEnter: () => enterDashboardDirect(4),
    onBack: () => switchScreen('screen-dashboard')
  },
  5: {
    shortLabel: '5. Profil Pengembang',
    badge: 'LEMBAR ILUSTRASI 05 • PROFIL PENGEMBANG',
    title: '5. Profil Pengembang & Kurikulum',
    desc: 'Lembaran ilustrasi Profil Pengembang. Unggah foto profil guru pengembang atau dokumentasi SMAN 6 Soppeng pada lembaran kosong ini.',
    bullets: [
      'Pengembang: Syarifah Dahniar, S.T., M.Pd. — Guru Matematika SMAN 6 Soppeng.',
      'Program 10.000 Karya Digital Guru Tahun 2026 — Dinas Pendidikan Provinsi Sulawesi Selatan.',
      'Dirancang 100% Offline-Ready untuk Papan Interaktif, Laptop, Tablet, dan Smartphone.'
    ],
    btnText: 'Masuk ke Inti Profil Pengembang →',
    onEnter: () => enterDashboardDirect(5),
    onBack: () => switchScreen('screen-dashboard')
  }
};

function renderBriefingBlankOrPhoto(key) {
  const slot = document.getElementById('briefing-art-slot');
  const clearBtn = document.getElementById('btn-clear-sheet-photo');
  const uploadBtn = document.getElementById('btn-upload-sheet-photo');
  const photoUrl = CustomSheetsCache[key];

  if (photoUrl) {
    slot.innerHTML = `
      <div class="blank-sheet-canvas has-photo" id="active-sheet-dropzone" title="Klik atau seret foto baru untuk mengganti">
        <img src="${photoUrl}" alt="Ilustrasi ${ModuleBriefings[key].title}">
      </div>
    `;
    clearBtn.style.display = 'inline-flex';
    uploadBtn.textContent = '🔄 Ganti Foto Lembaran';
  } else {
    slot.innerHTML = `
      <div class="blank-sheet-canvas" id="active-sheet-dropzone" title="Klik atau seret file foto ke lembaran kosong ini">
        <div style="font-size: 2.4rem; margin-bottom: 6px;">🖼️</div>
        <div style="font-family: var(--font-royal); font-size: 1.15rem; font-weight: 800; color: var(--gold-light);">
          LEMBARAN ILUSTRASI KOSONG
        </div>
        <div style="font-family: var(--font-mono); font-size: 0.78rem; color: var(--cyan); margin-top: 4px;">
          [ Slot: ${ModuleBriefings[key].shortLabel} ]
        </div>
        <p style="font-size: 0.84rem; color: var(--text-sec); max-width: 340px; margin-top: 8px;">
          Klik area lembaran ini atau seret file foto Anda (JPG / PNG / WEBP) untuk menampilkan ilustrasi khusus di sini.
        </p>
      </div>
    `;
    clearBtn.style.display = 'none';
    uploadBtn.textContent = '📤 Unggah Foto ke Lembaran Ini';
  }

  const dropzone = document.getElementById('active-sheet-dropzone');
  const fileInp = document.getElementById('briefing-file-input');

  dropzone.addEventListener('click', () => fileInp.click());
  dropzone.addEventListener('dragover', (e) => {
    e.preventDefault();
    dropzone.classList.add('drag-over');
  });
  dropzone.addEventListener('dragleave', () => dropzone.classList.remove('drag-over'));
  dropzone.addEventListener('drop', (e) => {
    e.preventDefault();
    dropzone.classList.remove('drag-over');
    if (e.dataTransfer.files && e.dataTransfer.files[0]) {
      processUploadedPhoto(key, e.dataTransfer.files[0], () => renderBriefingBlankOrPhoto(key));
    }
  });
}

document.getElementById('btn-upload-sheet-photo').addEventListener('click', () => {
  AudioEngine.click();
  document.getElementById('briefing-file-input').click();
});

document.getElementById('briefing-file-input').addEventListener('change', (e) => {
  if (e.target.files && e.target.files[0]) {
    processUploadedPhoto(activeBriefingKey, e.target.files[0], () => {
      renderBriefingBlankOrPhoto(activeBriefingKey);
    });
    e.target.value = '';
  }
});

document.getElementById('btn-clear-sheet-photo').addEventListener('click', () => {
  clearCustomSheetPhoto(activeBriefingKey, () => {
    renderBriefingBlankOrPhoto(activeBriefingKey);
  });
});

function openIllustratedBriefing(key) {
  AudioEngine.click();
  activeBriefingKey = key;
  const data = ModuleBriefings[key];
  document.getElementById('briefing-badge').textContent = data.badge;
  document.getElementById('briefing-title').textContent = data.title;
  document.getElementById('briefing-desc').textContent = data.desc;

  renderBriefingBlankOrPhoto(key);

  const listEl = document.getElementById('briefing-list');
  listEl.innerHTML = data.bullets.map(b => `<li>✦ ${b}</li>`).join('');

  const enterBtn = document.getElementById('btn-enter-core-module');
  enterBtn.textContent = data.btnText;
  enterBtn.onclick = () => {
    AudioEngine.correct();
    data.onEnter();
  };

  const backBtn = document.getElementById('btn-briefing-back');
  backBtn.onclick = () => {
    AudioEngine.click();
    data.onBack();
  };

  switchScreen('screen-briefing');
}

function openSheetsManagerModal() {
  AudioEngine.click();
  renderSheetsManagerGrid();
  document.getElementById('sheets-manager-modal').classList.add('open');
}

function closeSheetsManagerModal() {
  AudioEngine.click();
  document.getElementById('sheets-manager-modal').classList.remove('open');
}

function renderSheetsManagerGrid() {
  const grid = document.getElementById('sheets-manager-grid');
  const keys = ['cover', 'welcome', 1, 2, 3, 4, 5];
  grid.innerHTML = keys.map(k => {
    const item = ModuleBriefings[k];
    const photo = CustomSheetsCache[k];
    return `
      <div class="sheet-thumb-card">
        <div style="font-family: var(--font-mono); font-size: 0.76rem; font-weight: 800; color: var(--gold-light);">
          ${item.shortLabel}
        </div>
        <div class="sheet-thumb-preview" onclick="triggerManagerUpload('${k}')">
          ${photo ? `<img src="${photo}" alt="${item.shortLabel}">` : `<span>+ Klik Unggah Foto Lembaran Kosong</span>`}
        </div>
        <div style="display: flex; gap: 6px;">
          <button class="btn btn-cyan btn-sm" style="flex: 1;" onclick="triggerManagerUpload('${k}')" type="button">
            ${photo ? 'Ganti Foto' : '📤 Unggah Foto'}
          </button>
          ${photo ? `<button class="btn btn-outline btn-sm" style="border-color: var(--rose); color: #FDA4AF;" onclick="clearCustomSheetPhoto('${k}', () => { renderSheetsManagerGrid(); renderCoverSheetPreview(); })" type="button">Hapus</button>` : ''}
        </div>
      </div>
    `;
  }).join('');
}

function triggerManagerUpload(key) {
  AudioEngine.click();
  managerTargetKey = key;
  document.getElementById('manager-file-input').click();
}

document.getElementById('manager-file-input').addEventListener('change', (e) => {
  if (e.target.files && e.target.files[0]) {
    processUploadedPhoto(managerTargetKey, e.target.files[0], () => {
      renderSheetsManagerGrid();
      renderCoverSheetPreview();
    });
    e.target.value = '';
  }
});

/* ============================================================================
   4B. COVER OPENING PANEL & PERSONAL OWNERSHIP STUDIO
   ============================================================================ */
const OWNER_STORAGE_KEY = 'circle_hunter_owner_profile_v1';
let OwnerProfile = {
  name: 'Syarifah Dahniar, S.T., M.Pd.',
  school: 'SMAN 6 Soppeng',
  quote: '“Assalamu’alaikum, Tim Petualang Circle Hunter! Mari taklukkan 4 Sektor Rahasia Lingkaran melalui eksplorasi visual, kalibrasi sudut, kalkulator busur & juring, hingga Labirin Geometri!”',
  avatar: ''
};

function loadOwnerProfile() {
  try {
    const raw = localStorage.getItem(OWNER_STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (parsed && typeof parsed === 'object') {
        OwnerProfile = { ...OwnerProfile, ...parsed };
      }
    }
  } catch (e) {}
}
loadOwnerProfile();

function saveOwnerProfile() {
  try {
    localStorage.setItem(OWNER_STORAGE_KEY, JSON.stringify(OwnerProfile));
  } catch (e) {}
}

function applyOwnerBrandingUI() {
  document.getElementById('ribbon-school-text').textContent = `${OwnerProfile.school.toUpperCase()} • DINAS PENDIDIKAN PROVINSI SULAWESI SELATAN`;
  document.getElementById('ribbon-owner-text').textContent = `© 2026 KARYA MILIK: ${OwnerProfile.name.toUpperCase()}`;
  document.getElementById('hud-brand-sub').textContent = `MILIK ${OwnerProfile.name.toUpperCase()} • ${OwnerProfile.school.toUpperCase()}`;
  document.getElementById('cover-owner-name').textContent = OwnerProfile.name;
  document.getElementById('cover-owner-school').textContent = `Guru Matematika • ${OwnerProfile.school} (Disdik Prov. Sulsel)`;
  document.getElementById('cover-welcome-quote').textContent = OwnerProfile.quote;
  document.getElementById('dash-school-label').textContent = `${OwnerProfile.school.toUpperCase()} • KELAS XI FASE F`;
  document.getElementById('dash-owner-label').textContent = `Milik: ${OwnerProfile.name}`;

  const avatarEl = document.getElementById('cover-owner-avatar');
  avatarEl.innerHTML = OwnerProfile.avatar ? `<img src="${OwnerProfile.avatar}" alt="${OwnerProfile.name}">` : '👩‍🏫';

  const editName = document.getElementById('edit-owner-name');
  const editSchool = document.getElementById('edit-owner-school');
  const editQuote = document.getElementById('edit-owner-quote');
  if (editName) editName.value = OwnerProfile.name;
  if (editSchool) editSchool.value = OwnerProfile.school;
  if (editQuote) editQuote.value = OwnerProfile.quote;

  const profDetails = document.getElementById('profile-owner-details');
  if (profDetails) {
    profDetails.innerHTML = `
      • <strong>Pemilik &amp; Pengembang:</strong> ${OwnerProfile.name}<br>
      • <strong>Satuan Pendidikan:</strong> ${OwnerProfile.school}<br>
      • <strong>Instansi Pembina:</strong> Dinas Pendidikan Provinsi Sulawesi Selatan<br>
      • <strong>Program:</strong> 10.000 Karya Digital Guru Tahun 2026<br>
      • <strong>Nama Gim Edukasi:</strong> CIRCLE HUNTER — Berburu Rahasia Lingkaran<br>
      • <strong>Status Lisensi:</strong> Hak Cipta Milik Pribadi Pengembang (100% Offline Single-File App).
    `;
  }
}

function triggerOwnerAvatarUpload() {
  AudioEngine.click();
  document.getElementById('owner-avatar-input').click();
}

document.getElementById('owner-avatar-input').addEventListener('change', (e) => {
  const file = e.target.files && e.target.files[0];
  if (!file || !file.type.startsWith('image/')) return;
  const reader = new FileReader();
  reader.onload = (ev) => {
    const img = new Image();
    img.onload = () => {
      const canvas = document.createElement('canvas');
      canvas.width = 256;
      canvas.height = 256;
      const ctx = canvas.getContext('2d');
      const minSide = Math.min(img.width, img.height);
      const sx = (img.width - minSide) / 2;
      const sy = (img.height - minSide) / 2;
      ctx.drawImage(img, sx, sy, minSide, minSide, 0, 0, 256, 256);
      OwnerProfile.avatar = canvas.toDataURL('image/jpeg', 0.88);
      saveOwnerProfile();
      applyOwnerBrandingUI();
      AudioEngine.correct();
    };
    img.src = ev.target.result;
  };
  reader.readAsDataURL(file);
  e.target.value = '';
});

document.getElementById('btn-save-ownership').addEventListener('click', () => {
  const n = document.getElementById('edit-owner-name').value.trim();
  const s = document.getElementById('edit-owner-school').value.trim();
  const q = document.getElementById('edit-owner-quote').value.trim();
  if (n) OwnerProfile.name = n;
  if (s) OwnerProfile.school = s;
  if (q) OwnerProfile.quote = q;
  saveOwnerProfile();
  applyOwnerBrandingUI();
  AudioEngine.starBonus();
});

function renderCoverSheetPreview() {
  const slot = document.getElementById('cover-sheet-slot');
  const clearBtn = document.getElementById('btn-clear-cover-photo');
  const uploadBtn = document.getElementById('btn-upload-cover-photo');
  const photoUrl = CustomSheetsCache.cover;

  if (photoUrl) {
    slot.innerHTML = `
      <div class="blank-sheet-canvas has-photo" id="cover-sheet-dropzone" style="min-height: 290px;" title="Klik atau seret foto baru untuk mengganti sampul pembuka">
        <img src="${photoUrl}" alt="Sampul Pembuka Circle Hunter">
      </div>
    `;
    clearBtn.style.display = 'inline-flex';
    uploadBtn.textContent = '🔄 Ganti Foto Sampul';
  } else {
    slot.innerHTML = `
      <div class="blank-sheet-canvas" id="cover-sheet-dropzone" style="min-height: 290px;" title="Klik atau seret foto sampul ke lembaran pembuka ini">
        <svg viewBox="0 0 220 130" width="180" height="106" aria-hidden="true">
          <circle cx="110" cy="65" r="52" fill="rgba(245,196,81,0.12)" stroke="#FFE082" stroke-width="2" stroke-dasharray="4 4"/>
          <circle cx="110" cy="65" r="34" fill="none" stroke="#38BDF8" stroke-width="1.8"/>
          <polygon points="110,18 117,65 110,56 103,65" fill="#FFE082"/>
          <polygon points="110,112 117,65 110,74 103,65" fill="#38BDF8"/>
          <circle cx="110" cy="65" r="5" fill="#FFFBEB"/>
        </svg>
        <div style="font-family: var(--font-royal); font-size: 1.12rem; font-weight: 900; color: var(--gold-light); margin-top: 4px;">
          LEMBARAN SAMPUL PEMBUKA PETUALANGAN
        </div>
        <p style="font-size: 0.82rem; color: var(--text-sec); max-width: 330px; margin-top: 4px;">
          Klik area ini atau seret poster/foto sampul game <strong>Circle Hunter</strong> Anda (JPG / PNG / WEBP) untuk ditampilkan sebagai sampul utama.
        </p>
      </div>
    `;
    clearBtn.style.display = 'none';
    uploadBtn.textContent = '📤 Unggah Foto / Poster Pembuka';
  }

  const dz = document.getElementById('cover-sheet-dropzone');
  const inp = document.getElementById('cover-sheet-file-input');
  dz.addEventListener('click', () => inp.click());
  dz.addEventListener('dragover', (e) => { e.preventDefault(); dz.classList.add('drag-over'); });
  dz.addEventListener('dragleave', () => dz.classList.remove('drag-over'));
  dz.addEventListener('drop', (e) => {
    e.preventDefault();
    dz.classList.remove('drag-over');
    if (e.dataTransfer.files && e.dataTransfer.files[0]) {
      processUploadedPhoto('cover', e.dataTransfer.files[0], renderCoverSheetPreview);
    }
  });
}

document.getElementById('btn-upload-cover-photo').addEventListener('click', () => {
  AudioEngine.click();
  document.getElementById('cover-sheet-file-input').click();
});

document.getElementById('cover-sheet-file-input').addEventListener('change', (e) => {
  if (e.target.files && e.target.files[0]) {
    processUploadedPhoto('cover', e.target.files[0], renderCoverSheetPreview);
    e.target.value = '';
  }
});

document.getElementById('btn-clear-cover-photo').addEventListener('click', () => {
  clearCustomSheetPhoto('cover', renderCoverSheetPreview);
});

/* Export Self-Contained HTML File with Embedded Photos & Ownership */
function downloadPersonalizedApkHtml() {
  AudioEngine.starBonus();
  const docHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
  const embeddedInit = `<script>
    try {
      localStorage.setItem('${SHEETS_STORAGE_KEY}', ${JSON.stringify(JSON.stringify(CustomSheetsCache))});
      localStorage.setItem('${OWNER_STORAGE_KEY}', ${JSON.stringify(JSON.stringify(OwnerProfile))});
    } catch(e) {}
  <\/script>\n</body>`;
  const finalHtml = docHtml.replace(/<\/body>/i, embeddedInit);
  const blob = new Blob([finalHtml], { type: 'text/html;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const safeName = OwnerProfile.name.replace(/[^a-zA-Z0-9]+/g, '_').replace(/^_|_$/g, '');
  a.href = url;
  a.download = `CIRCLE_HUNTER_${safeName || 'Syarifah_Dahniar'}.html`;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  setTimeout(() => URL.revokeObjectURL(url), 1500);
}

function requestModuleWithIllustration(tabNum) {
  openIllustratedBriefing(tabNum);
}

function enterDashboardDirect(tabNum) {
  GameState.activeTab = tabNum;
  switchScreen('screen-dashboard');

  document.querySelectorAll('.nav-tab-card').forEach(b => b.classList.remove('active'));
  const activeBtn = document.getElementById(`tab-btn-${tabNum}`);
  if (activeBtn) activeBtn.classList.add('active');

  document.querySelectorAll('.tab-body').forEach(t => t.classList.remove('active'));
  const activeBody = document.getElementById(`tab-content-${tabNum}`);
  if (activeBody) activeBody.classList.add('active');

  if (tabNum === 2) computeProcedureSteps();
  if (tabNum === 3) selectArenaStage(GameState.activeStage);
}

/* ============================================================================
   5. MODUL 02: PROSEDUR & RUMUS STEP-BY-STEP CALCULATOR
   ============================================================================ */
function computeProcedureSteps() {
  const r = Math.max(1, Number(document.getElementById('proc-r').value) || 14);
  const theta = Math.min(360, Math.max(1, Number(document.getElementById('proc-theta').value) || 90));
  const isMult7 = r % 7 === 0;
  const piVal = isMult7 ? (22 / 7) : 3.14;
  const piStr = isMult7 ? '22/7' : '3,14';

  const arc = Math.round(((theta / 360) * 2 * piVal * r) * 100) / 100;
  const area = Math.round(((theta / 360) * piVal * r * r) * 100) / 100;

  document.getElementById('proc-steps-output').innerHTML = `
    <div style="color:var(--gold-light); font-weight:800;">Diketahui: r = ${r} cm, θ = ${theta}°, dipilih π = ${piStr}</div>
    <div><strong>Langkah 1 (Panjang Busur):</strong> s = (${theta}° / 360°) × 2 × ${piStr} × ${r} = <span style="color:var(--cyan); font-weight:900;">${arc} cm</span></div>
    <div><strong>Langkah 2 (Luas Juring):</strong> L = (${theta}° / 360°) × ${piStr} × ${r}² = <span style="color:var(--emerald-light); font-weight:900;">${area} cm²</span></div>
  `;
}

document.getElementById('btn-calc-proc').addEventListener('click', () => {
  AudioEngine.click();
  computeProcedureSteps();
});

/* ============================================================================
   6. ARENA SIMULASI & GAME KINESTETIK (STAGES 1 - 4)
   ============================================================================ */
function selectArenaStage(stageNum) {
  AudioEngine.click();
  GameState.activeStage = stageNum;
  updateHUD();

  [1, 2, 3, 4].forEach(n => {
    const btn = document.getElementById(`stage-btn-${n}`);
    btn.classList.toggle('active', n === stageNum);
    btn.classList.toggle('done', GameState.stageDone[n]);
    document.getElementById(`arena-stage-${n}`).style.display = n === stageNum ? 'grid' : 'none';
  });

  if (stageNum === 1) initStage1();
  if (stageNum === 2) initStage2();
  if (stageNum === 3) initStage3();
  if (stageNum === 4) initStage4Maze();
}

/* ---------- STAGE 1: TRUE POINTER DRAG & DROP UNSUR LINGKARAN ---------- */
const Stage1Items = [
  { key: 'pusat', label: '① Titik Pusat (O)', hint: 'Titik tepat di tengah lingkaran yang berjarak sama ke tepi.' },
  { key: 'jari', label: '② Jari-jari (r)', hint: 'Ruas garis dari titik pusat O menuju satu titik di tepi lingkaran.' },
  { key: 'diameter', label: '③ Diameter (d = 2r)', hint: 'Garis lurus yang menghubungkan dua titik tepi dan melewati pusat O.' },
  { key: 'juring', label: '④ Juring Lingkaran', hint: 'Daerah sektor yang dibatasi oleh dua jari-jari dan satu busur.' },
  { key: 'talibusur', label: '⑤ Tali Busur', hint: 'Ruas garis lurus yang menghubungkan dua titik pada keliling lingkaran.' },
  { key: 'singgung', label: '⑥ Garis Singgung', hint: 'Garis di luar lingkaran yang menyentuh tepi tepat di satu titik (90°).' }
];

let s1Matched = new Set();
let s1SelectedTapKey = null;

function initStage1() {
  s1Matched.clear();
  s1SelectedTapKey = null;
  document.getElementById('s1-progress').textContent = 'Cocok: 0 / 6';
  document.getElementById('btn-s1-next').style.display = 'none';
  const fb = document.getElementById('s1-feedback');
  fb.className = 'feedback-banner info show';
  fb.textContent = 'Seret kartu unsur lingkaran di atas ke lingkaran target bernomor ①–⑥ pada diagram!';

  // Reset SVG target visuals
  document.querySelectorAll('.s1-drop-target').forEach(g => {
    const c = g.querySelector('circle');
    c.setAttribute('fill', 'rgba(56, 189, 248, 0.22)');
    c.setAttribute('stroke', '#FFE082');
    g.onclick = () => {
      if (s1SelectedTapKey) {
        verifyStage1Match(s1SelectedTapKey, g.dataset.target);
      }
    };
  });

  const dock = document.getElementById('s1-drag-dock');
  dock.innerHTML = '';
  const shuffled = [...Stage1Items].sort(() => Math.random() - 0.5);

  shuffled.forEach(item => {
    const chip = document.createElement('div');
    chip.className = 'draggable-chip';
    chip.dataset.key = item.key;
    chip.innerHTML = `<span>${item.label}</span><span>⠿</span>`;
    attachPointerDrag(chip, '.s1-drop-target', (targetEl) => {
      verifyStage1Match(item.key, targetEl.dataset.target);
    }, () => {
      // Tap fallback selection
      if (s1Matched.has(item.key)) return;
      AudioEngine.click();
      s1SelectedTapKey = item.key;
      dock.querySelectorAll('.draggable-chip').forEach(c => c.classList.remove('selected-tap'));
      chip.classList.add('selected-tap');
    });
    dock.appendChild(chip);
  });
}

function verifyStage1Match(chipKey, targetKey) {
  if (s1Matched.has(chipKey)) return;
  const fb = document.getElementById('s1-feedback');

  if (chipKey === targetKey) {
    AudioEngine.correct();
    s1Matched.add(chipKey);
    s1SelectedTapKey = null;

    const chipEl = document.querySelector(`#s1-drag-dock .draggable-chip[data-key="${chipKey}"]`);
    if (chipEl) {
      chipEl.classList.remove('selected-tap');
      chipEl.classList.add('matched');
      chipEl.innerHTML = `<span>${chipEl.textContent.replace('⠿', '')}</span><span>✓</span>`;
    }

    const targetG = document.querySelector(`.s1-drop-target[data-target="${targetKey}"] circle`);
    if (targetG) {
      targetG.setAttribute('fill', 'rgba(16, 185, 129, 0.72)');
      targetG.setAttribute('stroke', '#FFF');
    }

    GameState.stageScores[1] += 15;
    updateHUD();
    document.getElementById('s1-progress').textContent = `Cocok: ${s1Matched.size} / 6`;

    const info = Stage1Items.find(i => i.key === chipKey);
    fb.className = 'feedback-banner ok show';
    fb.textContent = `✓ BENAR (+15 Poin)! ${info.hint}`;

    if (s1Matched.size === 6) {
      GameState.stageDone[1] = true;
      GameState.stageStars[1] = 3;
      GameState.stageScores[1] = 100;
      updateHUD();
      AudioEngine.starBonus();
      fb.textContent = '🎉 STAGE 1 SELESAI! Seluruh 6 unsur lingkaran berhasil dicocokkan (+100 Poin & 3 Bintang)!';
      document.getElementById('btn-s1-next').style.display = 'inline-flex';
      document.getElementById('stage-btn-1').classList.add('done');
    }
  } else {
    AudioEngine.wrong();
    const expected = Stage1Items.find(i => i.key === targetKey);
    fb.className = 'feedback-banner err show';
    fb.textContent = `✕ Belum tepat! Kartu kembali ke posisi semula. Petunjuk target tersebut: ${expected ? expected.hint : 'Periksa kembali posisi pada lingkaran.'}`;
  }
}

/* Generic Pointer-Based Drag & Drop Engine (Works on Touch Whiteboard, Tablet, Phone & Mouse) */
function attachPointerDrag(chipEl, targetSelector, onDropSuccess, onTapFallback) {
  let isDragging = false;
  let moved = false;
  let startX = 0, startY = 0;

  chipEl.addEventListener('pointerdown', (e) => {
    if (chipEl.classList.contains('matched')) return;
    isDragging = true;
    moved = false;
    startX = e.clientX;
    startY = e.clientY;
    chipEl.setPointerCapture(e.pointerId);
  });

  chipEl.addEventListener('pointermove', (e) => {
    if (!isDragging) return;
    const dx = e.clientX - startX;
    const dy = e.clientY - startY;
    if (!moved && Math.hypot(dx, dy) > 8) {
      moved = true;
      chipEl.classList.add('dragging-active');
    }
    if (moved) {
      chipEl.style.left = `${e.clientX - chipEl.offsetWidth / 2}px`;
      chipEl.style.top = `${e.clientY - chipEl.offsetHeight / 2}px`;
    }
  });

  chipEl.addEventListener('pointerup', (e) => {
    if (!isDragging) return;
    isDragging = false;
    chipEl.releasePointerCapture(e.pointerId);

    if (!moved) {
      if (onTapFallback) onTapFallback();
      return;
    }

    chipEl.classList.remove('dragging-active');
    chipEl.style.left = '';
    chipEl.style.top = '';

    // Check intersection with any drop target
    const targets = document.querySelectorAll(targetSelector);
    let hitTarget = null;
    targets.forEach(t => {
      const rect = t.getBoundingClientRect();
      if (
        e.clientX >= rect.left - 16 &&
        e.clientX <= rect.right + 16 &&
        e.clientY >= rect.top - 16 &&
        e.clientY <= rect.bottom + 16
      ) {
        hitTarget = t;
      }
    });

    if (hitTarget) {
      onDropSuccess(hitTarget);
    } else {
      AudioEngine.wrong();
    }
  });
}

/* ---------- STAGE 2: EKSPERIMEN & KALIBRASI SLIDER SUDUT ---------- */
const Stage2Quests = [
  {
    tag: 'KALIBRASI VISUAL 1 / 3 • SUDUT KELILING',
    mode: 'inscribed',
    prompt: 'Geser slider Sudut Pusat (α) hingga Sudut Keliling (β) tepat bernilai 65°, lalu tekan Kunci Kalibrasi!',
    min: 40, max: 170, step: 2, initVal: 90,
    targetSlider: 130,
    explain: 'Sudut keliling β = ½ × α = ½ × 130° = 65°.'
  },
  {
    tag: 'KALIBRASI VISUAL 2 / 3 • SUDUT PUSAT',
    mode: 'inscribed',
    prompt: 'Geser slider hingga Sudut Pusat (α) sama dengan 2 kali sudut keliling 44° (yaitu α = 88°)!',
    min: 40, max: 170, step: 2, initVal: 120,
    targetSlider: 88,
    explain: 'Sudut pusat α = 2 × β = 2 × 44° = 88°.'
  },
  {
    tag: 'KALIBRASI VISUAL 3 / 3 • SUDUT LUAR LINGKARAN',
    mode: 'exterior',
    prompt: 'Diketahui busur kecil = 40°. Geser slider Busur Besar (α_besar) hingga Sudut Luar (y) tepat bernilai 50°!',
    min: 60, max: 180, step: 2, initVal: 100,
    targetSlider: 140,
    explain: 'Sudut luar y = ½ × (Busur_Besar − Busur_Kecil) = ½ × (140° − 40°) = 50°.'
  }
];

let s2Index = 0;

function initStage2() {
  if (s2Index >= Stage2Quests.length) s2Index = 0;
  loadStage2Quest();
}

function loadStage2Quest() {
  const q = Stage2Quests[s2Index];
  document.getElementById('s2-progress').textContent = `Tantangan: ${s2Index} / 3`;
  document.getElementById('s2-mission-tag').textContent = q.tag;
  document.getElementById('s2-mission-prompt').textContent = q.prompt;
  document.getElementById('s2-feedback').classList.remove('show');
  document.getElementById('btn-s2-next').style.display = 'none';

  const slider = document.getElementById('s2-angle-slider');
  slider.min = q.min;
  slider.max = q.max;
  slider.step = q.step;
  slider.value = q.initVal;
  renderStage2Visual(q.initVal);
}

function renderStage2Visual(val) {
  const q = Stage2Quests[s2Index];
  const svg = document.getElementById('s2-angle-svg');

  if (q.mode === 'inscribed') {
    const alpha = val;
    const beta = alpha / 2;
    document.getElementById('s2-slider-label-left').textContent = `Sudut Pusat α = ${alpha}°`;
    document.getElementById('s2-slider-label-right').textContent = `Sudut Keliling β = ${beta}°`;
    document.getElementById('s2-live-sensor').textContent = `α = ${alpha}°  →  β = ½ × ${alpha}° = ${beta}°`;

    const cx = 180, cy = 160, R = 108;
    const half = (alpha / 2) * (Math.PI / 180);
    const a1 = -Math.PI / 2 - half;
    const a2 = -Math.PI / 2 + half;
    const x1 = cx + R * Math.cos(a1), y1 = cy - R * Math.sin(a1);
    const x2 = cx + R * Math.cos(a2), y2 = cy - R * Math.sin(a2);
    const vx = cx, vy = cy - R;

    svg.innerHTML = `
      <circle cx="${cx}" cy="${cy}" r="${R}" fill="rgba(56,189,248,0.06)" stroke="#38BDF8" stroke-width="2.5"/>
      <path d="M ${x1} ${y1} A ${R} ${R} 0 0 0 ${x2} ${y2}" fill="none" stroke="#10B981" stroke-width="6"/>
      <line x1="${cx}" y1="${cy}" x2="${x1}" y2="${y1}" stroke="#FFE082" stroke-width="3"/>
      <line x1="${cx}" y1="${cy}" x2="${x2}" y2="${y2}" stroke="#FFE082" stroke-width="3"/>
      <line x1="${vx}" y1="${vy}" x2="${x1}" y2="${y1}" stroke="#A78BFA" stroke-width="2.5"/>
      <line x1="${vx}" y1="${vy}" x2="${x2}" y2="${y2}" stroke="#A78BFA" stroke-width="2.5"/>
      <circle cx="${cx}" cy="${cy}" r="5" fill="#FFE082"/>
      <text x="${cx + 10}" y="${cy}" fill="#FFE082" font-family="monospace" font-weight="bold" font-size="13">α=${alpha}°</text>
      <text x="${vx}" y="${vy - 10}" text-anchor="middle" fill="#DDD6FE" font-family="monospace" font-weight="bold" font-size="13">β=${beta}°</text>
    `;
  } else {
    const bigArc = val;
    const smallArc = 40;
    const extAngle = (bigArc - smallArc) / 2;
    document.getElementById('s2-slider-label-left').textContent = `Busur Besar = ${bigArc}°`;
    document.getElementById('s2-slider-label-right').textContent = `Sudut Luar y = ${extAngle}°`;
    document.getElementById('s2-live-sensor').textContent = `y = ½ × (${bigArc}° − 40°) = ${extAngle}°`;

    svg.innerHTML = `
      <circle cx="145" cy="155" r="88" fill="rgba(56,189,248,0.06)" stroke="#38BDF8" stroke-width="2.5"/>
      <path d="M 85 90 A 88 88 0 0 0 85 220" fill="none" stroke="#FFE082" stroke-width="6"/>
      <path d="M 222 128 A 88 88 0 0 1 222 182" fill="none" stroke="#F43F5E" stroke-width="5"/>
      <line x1="330" y1="155" x2="85" y2="90" stroke="#10B981" stroke-width="2.8"/>
      <line x1="330" y1="155" x2="85" y2="220" stroke="#10B981" stroke-width="2.8"/>
      <circle cx="330" cy="155" r="5" fill="#FFE082"/>
      <text x="315" y="138" text-anchor="end" fill="#6EE7B7" font-family="monospace" font-weight="bold" font-size="13">y = ${extAngle}°</text>
      <text x="35" y="158" fill="#FFE082" font-family="monospace" font-weight="bold" font-size="12">${bigArc}°</text>
      <text x="195" y="158" fill="#FDA4AF" font-family="monospace" font-weight="bold" font-size="11">40°</text>
    `;
  }
}

document.getElementById('s2-angle-slider').addEventListener('input', (e) => {
  renderStage2Visual(Number(e.target.value));
});

document.getElementById('btn-s2-lock').addEventListener('click', () => {
  const q = Stage2Quests[s2Index];
  const current = Number(document.getElementById('s2-angle-slider').value);
  const fb = document.getElementById('s2-feedback');

  if (current === q.targetSlider) {
    AudioEngine.correct();
    GameState.stageScores[2] += 30;
    updateHUD();
    fb.className = 'feedback-banner ok show';
    fb.textContent = `✓ KALIBRASI TEPAT (+30 Poin)! ${q.explain}`;
    s2Index++;
    document.getElementById('s2-progress').textContent = `Tantangan: ${s2Index} / 3`;

    if (s2Index < Stage2Quests.length) {
      setTimeout(loadStage2Quest, 1300);
    } else {
      GameState.stageDone[2] = true;
      GameState.stageStars[2] = 3;
      GameState.stageScores[2] = 100;
      updateHUD();
      AudioEngine.starBonus();
      fb.textContent = '🎉 STAGE 2 SELESAI! Kamu menguasai kalibrasi sudut pusat, keliling, dan sudut luar (+100 Poin & 3 Bintang)!';
      document.getElementById('btn-s2-next').style.display = 'inline-flex';
      document.getElementById('stage-btn-2').classList.add('done');
    }
  } else {
    AudioEngine.wrong();
    fb.className = 'feedback-banner err show';
    fb.textContent = '✕ Belum tepat pada nilai target. Geser slider perlahan dan perhatikan pembacaan sensor real-time!';
  }
});

/* ---------- STAGE 3: DRAG & DROP MATCHING BUSUR & JURING ---------- */
const Stage3Slots = [
  { id: 'slot1', prompt: '1) Panjang busur jika r = 14 cm, θ = 90°:', answer: '22 cm', explain: 's = (90°/360°) × 2 × (22/7) × 14 = 22 cm' },
  { id: 'slot2', prompt: '2) Luas juring jika r = 14 cm, θ = 90°:', answer: '154 cm²', explain: 'L = (90°/360°) × (22/7) × 14² = 154 cm²' },
  { id: 'slot3', prompt: '3) Panjang busur jika r = 7 cm, θ = 180°:', answer: '22 cm (Setengah Keliling)', explain: 's = (180°/360°) × 2 × (22/7) × 7 = 22 cm' }
];

let s3SolvedCount = 0;
let s3TapSelected = null;

function updateStage3Sim() {
  const r = Math.max(1, Number(document.getElementById('s3-calc-r').value) || 14);
  const theta = Math.min(360, Math.max(10, Number(document.getElementById('s3-calc-theta').value) || 90));
  const arc = Math.round(((theta / 360) * 2 * (22 / 7) * r) * 100) / 100;
  const area = Math.round(((theta / 360) * (22 / 7) * r * r) * 100) / 100;

  document.getElementById('s3-live-arc').textContent = `${arc} cm`;
  document.getElementById('s3-live-area').textContent = `${area} cm²`;

  const svg = document.getElementById('s3-sector-svg');
  const cx = 170, cy = 135, R = 95;
  const rad = theta * (Math.PI / 180);
  const x2 = cx + R * Math.cos(rad);
  const y2 = cy - R * Math.sin(rad);
  const large = theta > 180 ? 1 : 0;

  const sectorPath = theta === 360
    ? `<circle cx="${cx}" cy="${cy}" r="${R}" fill="rgba(245,196,81,0.34)" stroke="#FFE082" stroke-width="3.5"/>`
    : `<path d="M ${cx} ${cy} L ${cx + R} ${cy} A ${R} ${R} 0 ${large} 0 ${x2} ${y2} Z" fill="rgba(245,196,81,0.36)" stroke="#FFE082" stroke-width="3.5"/>`;

  svg.innerHTML = `
    <circle cx="${cx}" cy="${cy}" r="${R}" fill="rgba(56,189,248,0.06)" stroke="#38BDF8" stroke-width="2" stroke-dasharray="5 3"/>
    ${sectorPath}
    <circle cx="${cx}" cy="${cy}" r="4.5" fill="#FFF"/>
    <text x="${cx + 18}" y="${cy + 16}" fill="#38BDF8" font-family="monospace" font-weight="bold" font-size="12">r = ${r} cm</text>
    <text x="${cx + 10}" y="${cy - 8}" fill="#FFE082" font-family="monospace" font-weight="bold" font-size="12">θ = ${theta}°</text>
  `;
}

document.getElementById('s3-calc-r').addEventListener('input', updateStage3Sim);
document.getElementById('s3-calc-theta').addEventListener('input', updateStage3Sim);

function initStage3() {
  s3SolvedCount = 0;
  s3TapSelected = null;
  document.getElementById('s3-progress').textContent = 'Terpecahkan: 0 / 3';
  document.getElementById('btn-s3-next').style.display = 'none';
  document.getElementById('s3-feedback').classList.remove('show');
  updateStage3Sim();

  const slotsBox = document.getElementById('s3-slots-container');
  slotsBox.innerHTML = '';
  Stage3Slots.forEach(s => {
    const card = document.createElement('div');
    card.className = 'drop-slot-card';
    card.dataset.slotId = s.id;
    card.innerHTML = `
      <div style="font-size: 0.9rem; font-weight: 700;">${s.prompt}</div>
      <div class="slot-status font-mono" style="color: var(--cyan); font-size: 0.86rem;">[ Seret Kartu Jawaban ke Sini ]</div>
    `;
    card.addEventListener('click', () => {
      if (s3TapSelected) verifyStage3Drop(s3TapSelected, s.id);
    });
    slotsBox.appendChild(card);
  });

  const dock = document.getElementById('s3-chips-dock');
  dock.innerHTML = '';
  const chips = [
    { val: '22 cm' },
    { val: '154 cm²' },
    { val: '22 cm (Setengah Keliling)' },
    { val: '308 cm²' }
  ].sort(() => Math.random() - 0.5);

  chips.forEach(c => {
    const el = document.createElement('div');
    el.className = 'draggable-chip';
    el.dataset.val = c.val;
    el.innerHTML = `<span>${c.val}</span><span>⠿</span>`;
    attachPointerDrag(el, '.drop-slot-card', (targetSlot) => {
      verifyStage3Drop(c.val, targetSlot.dataset.slotId);
    }, () => {
      if (el.classList.contains('matched')) return;
      AudioEngine.click();
      s3TapSelected = c.val;
      dock.querySelectorAll('.draggable-chip').forEach(x => x.classList.remove('selected-tap'));
      el.classList.add('selected-tap');
    });
    dock.appendChild(el);
  });
}

function verifyStage3Drop(val, slotId) {
  const slotObj = Stage3Slots.find(s => s.id === slotId);
  const slotCard = document.querySelector(`.drop-slot-card[data-slot-id="${slotId}"]`);
  if (!slotObj || !slotCard || slotCard.classList.contains('filled')) return;

  const fb = document.getElementById('s3-feedback');
  if (val === slotObj.answer) {
    AudioEngine.correct();
    slotCard.classList.add('filled');
    slotCard.querySelector('.slot-status').innerHTML = `<strong style="color:var(--emerald-light);">✓ ${val}</strong>`;

    const chipEl = document.querySelector(`#s3-chips-dock .draggable-chip[data-val="${val}"]`);
    if (chipEl) {
      chipEl.classList.remove('selected-tap');
      chipEl.classList.add('matched');
    }

    s3SolvedCount++;
    s3TapSelected = null;
    GameState.stageScores[3] += 30;
    updateHUD();
    document.getElementById('s3-progress').textContent = `Terpecahkan: ${s3SolvedCount} / 3`;

    fb.className = 'feedback-banner ok show';
    fb.textContent = `✓ COCOK (+30 Poin)! ${slotObj.explain}`;

    if (s3SolvedCount === 3) {
      GameState.stageDone[3] = true;
      GameState.stageStars[3] = 3;
      GameState.stageScores[3] = 100;
      updateHUD();
      AudioEngine.starBonus();
      fb.textContent = '🎉 STAGE 3 SELESAI! Kamu berhasil mencocokkan perhitungan panjang busur & luas juring (+100 Poin & 3 Bintang)!';
      document.getElementById('btn-s3-next').style.display = 'inline-flex';
      document.getElementById('stage-btn-3').classList.add('done');
    }
  } else {
    AudioEngine.wrong();
    fb.className = 'feedback-banner err show';
    fb.textContent = '✕ Nilai belum sesuai dengan soal pada slot ini. Gunakan Simulator Visual di sebelah kiri untuk menguji r dan θ!';
  }
}

/* ---------- STAGE 4: LABIRIN GEOMETRI (D-PAD & WASD + KINESTETIK KEYHOLE) ---------- */
const MazeGrid = [
  [1,1,1,1,1,1,1,1,1],
  [1,0,0,0,1,0,0,0,1],
  [1,1,1,0,1,0,1,0,1],
  [1,0,0,0,0,0,1,0,1],
  [1,0,1,1,1,1,1,0,1],
  [1,0,0,0,0,0,0,0,1],
  [1,1,1,1,1,1,1,1,1]
];

const MazeCheckpoints = [
  {
    id: 0, x: 3, y: 1, open: false,
    prompt: 'Gerbang 1 (Sudut Keliling): Jika sudut pusat ∠AOB = 110°, seret besar sudut keliling ∠ACB yang menghadap busur sama ke lubang kunci!',
    chips: ['55°', '110°', '220°', '45°'],
    correct: '55°'
  },
  {
    id: 1, x: 3, y: 3, open: false,
    prompt: 'Gerbang 2 (Sudut Dalam): Dua tali busur berpotongan di dalam lingkaran menghadap busur 60° dan 80°. Berapa besar sudut dalamnya?',
    chips: ['70°', '20°', '140°', '50°'],
    correct: '70°'
  },
  {
    id: 2, x: 5, y: 3, open: false,
    prompt: 'Gerbang 3 (Garis Singgung): Jarak OP = 10 cm dan jari-jari r = 6 cm. Seret panjang garis singgung PT = √(OP² − r²) ke kunci!',
    chips: ['8 cm', '4 cm', '16 cm', '12 cm'],
    correct: '8 cm'
  },
  {
    id: 3, x: 5, y: 5, open: false,
    prompt: 'Gerbang 4 (Kontekstual Taman): Taman lingkaran berdiameter 14 m (π = 22/7). Seret keliling taman K = πd ke lubang kunci!',
    chips: ['44 m', '22 m', '154 m', '88 m'],
    correct: '44 m'
  }
];

let mazePos = { x: 1, y: 1 };
const mazeFinish = { x: 7, y: 5 };

function initStage4Maze() {
  mazePos = { x: 1, y: 1 };
  MazeCheckpoints.forEach(g => g.open = false);
  document.getElementById('s4-progress').textContent = 'Gerbang Terbuka: 0 / 4';
  document.getElementById('s4-feedback').classList.remove('show');
  document.getElementById('btn-s4-finish').style.display = 'none';
  drawStage4Maze();
}

function drawStage4Maze() {
  const svg = document.getElementById('s4-maze-svg');
  const cell = 48;
  let out = '';

  for (let r = 0; r < MazeGrid.length; r++) {
    for (let c = 0; c < MazeGrid[r].length; c++) {
      const x = c * cell + 4;
      const y = r * cell - 8;
      out += MazeGrid[r][c] === 1
        ? `<rect x="${x}" y="${y}" width="${cell - 2}" height="${cell - 2}" rx="6" fill="#1E293B" stroke="#334155"/>`
        : `<rect x="${x}" y="${y}" width="${cell - 2}" height="${cell - 2}" rx="6" fill="#050914" stroke="rgba(245,196,81,0.16)"/>`;
    }
  }

  const allClear = MazeCheckpoints.every(g => g.open);
  const fx = mazeFinish.x * cell + 27;
  const fy = mazeFinish.y * cell + 15;
  out += `
    <rect x="${mazeFinish.x * cell + 6}" y="${mazeFinish.y * cell - 6}" width="42" height="42" rx="8" fill="${allClear ? 'rgba(16,185,129,0.32)' : 'rgba(245,196,81,0.18)'}" stroke="${allClear ? '#10B981' : '#FFE082'}" stroke-width="2"/>
    <text x="${fx}" y="${fy + 6}" text-anchor="middle" font-size="20">${allClear ? '🏆' : '🏁'}</text>
  `;

  MazeCheckpoints.forEach(g => {
    const gx = g.x * cell + 27;
    const gy = g.y * cell + 15;
    if (!g.open) {
      out += `
        <rect x="${g.x * cell + 8}" y="${g.y * cell - 4}" width="38" height="38" rx="8" fill="rgba(244,63,94,0.28)" stroke="#F43F5E" stroke-width="2"/>
        <text x="${gx}" y="${gy + 6}" text-anchor="middle" font-size="17">🔒</text>
      `;
    } else {
      out += `<circle cx="${gx}" cy="${gy}" r="6" fill="#10B981"/>`;
    }
  });

  const px = mazePos.x * cell + 27;
  const py = mazePos.y * cell + 15;
  out += `
    <circle cx="${px}" cy="${py}" r="14" fill="rgba(56,189,248,0.32)"/>
    <circle cx="${px}" cy="${py}" r="9" fill="#38BDF8" stroke="#FFF" stroke-width="2"/>
  `;

  svg.innerHTML = out;
}

function moveMazePlayer(dx, dy) {
  if (document.getElementById('maze-gate-modal').classList.contains('open')) return;
  const nx = mazePos.x + dx;
  const ny = mazePos.y + dy;
  if (ny < 0 || ny >= MazeGrid.length || nx < 0 || nx >= MazeGrid[0].length) return;
  if (MazeGrid[ny][nx] === 1) {
    AudioEngine.wrong();
    return;
  }

  const gate = MazeCheckpoints.find(g => !g.open && g.x === nx && g.y === ny);
  if (gate) {
    openMazeGateDialog(gate);
    return;
  }

  AudioEngine.step();
  mazePos = { x: nx, y: ny };
  drawStage4Maze();

  if (nx === mazeFinish.x && ny === mazeFinish.y) {
    const openCnt = MazeCheckpoints.filter(g => g.open).length;
    const fb = document.getElementById('s4-feedback');
    if (openCnt < 4) {
      AudioEngine.wrong();
      fb.className = 'feedback-banner err show';
      fb.textContent = `🔒 Trofi FINISH belum terbuka! Pecahkan seluruh 4 Gerbang Teorema terlebih dahulu (${openCnt}/4 terbuka).`;
    } else {
      GameState.stageDone[4] = true;
      GameState.stageStars[4] = 3;
      GameState.stageScores[4] = 100;
      updateHUD();
      AudioEngine.starBonus();
      fb.className = 'feedback-banner ok show';
      fb.textContent = '🏆 SELAMAT! Kamu menaklukkan Labirin Geometri Circle Hunter (+100 Poin & 3 Bintang)!';
      document.getElementById('btn-s4-finish').style.display = 'inline-flex';
      document.getElementById('stage-btn-4').classList.add('done');
    }
  }
}

window.addEventListener('keydown', (e) => {
  const dashOpen = document.getElementById('screen-dashboard').classList.contains('active');
  const tab3Open = document.getElementById('tab-content-3').classList.contains('active');
  if (!dashOpen || !tab3Open || GameState.activeStage !== 4) return;
  if (e.target && (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA')) return;

  const k = e.key.toLowerCase();
  if (k === 'arrowup' || k === 'w') { e.preventDefault(); moveMazePlayer(0, -1); }
  if (k === 'arrowdown' || k === 's') { e.preventDefault(); moveMazePlayer(0, 1); }
  if (k === 'arrowleft' || k === 'a') { e.preventDefault(); moveMazePlayer(-1, 0); }
  if (k === 'arrowright' || k === 'd') { e.preventDefault(); moveMazePlayer(1, 0); }
});

function openMazeGateDialog(gate) {
  document.getElementById('mg-title').textContent = `🔒 GERBANG TEOREMA ${gate.id + 1} / 4`;
  document.getElementById('mg-prompt').textContent = gate.prompt;
  document.getElementById('mg-keyhole').textContent = '[ ? — Seret atau Ketuk Kunci di Bawah ]';
  document.getElementById('mg-feedback').classList.remove('show');

  const dock = document.getElementById('mg-chips-container');
  dock.innerHTML = '';

  const checkGateKey = (val) => {
    const fb = document.getElementById('mg-feedback');
    if (val === gate.correct) {
      AudioEngine.correct();
      gate.open = true;
      mazePos = { x: gate.x, y: gate.y };
      const count = MazeCheckpoints.filter(g => g.open).length;
      document.getElementById('s4-progress').textContent = `Gerbang Terbuka: ${count} / 4`;
      closeMazeGateModal();
      drawStage4Maze();
      const s4fb = document.getElementById('s4-feedback');
      s4fb.className = 'feedback-banner ok show';
      s4fb.textContent = `🔓 Gerbang ${gate.id + 1} terbuka! (${count}/4 gerbang berhasil dilewati)`;
    } else {
      AudioEngine.wrong();
      fb.className = 'feedback-banner err show';
      fb.textContent = '✕ Kunci geometri belum tepat! Periksa kembali hubungan sudut atau rumus lingkarannya.';
    }
  };

  [...gate.chips].sort(() => Math.random() - 0.5).forEach(val => {
    const chip = document.createElement('div');
    chip.className = 'draggable-chip';
    chip.innerHTML = `<span>🔑 ${val}</span><span>→</span>`;
    attachPointerDrag(chip, '#mg-keyhole', () => checkGateKey(val), () => checkGateKey(val));
    dock.appendChild(chip);
  });

  document.getElementById('maze-gate-modal').classList.add('open');
}

function closeMazeGateModal() {
  document.getElementById('maze-gate-modal').classList.remove('open');
}

/* ============================================================================
   7. LKM DIGITAL INTERAKTIF (PERIKSA OTOMATIS & CETAK PDF)
   ============================================================================ */
document.getElementById('btn-lkm-check').addEventListener('click', () => {
  const q1 = Number(document.getElementById('lkm-q1').value);
  const q2 = Number(document.getElementById('lkm-q2').value);
  const q3a = Number(document.getElementById('lkm-q3a').value);
  const q3b = Number(document.getElementById('lkm-q3b').value);
  const q4 = Number(document.getElementById('lkm-q4').value);

  let correctCount = 0;

  // Q1: 136 / 2 = 68
  const fb1 = document.getElementById('lkm-fb-1');
  if (q1 === 68) {
    correctCount++;
    fb1.className = 'feedback-banner ok show';
    fb1.textContent = '✓ Benar! ∠ACB = ½ × ∠AOB = ½ × 136° = 68°.';
  } else {
    fb1.className = 'feedback-banner err show';
    fb1.textContent = '✕ Belum tepat. Gunakan rumus ∠Keliling = ½ × ∠Pusat = ½ × 136°.';
  }

  // Q2: 1/2 * (140 - 50) = 45
  const fb2 = document.getElementById('lkm-fb-2');
  if (q2 === 45) {
    correctCount++;
    fb2.className = 'feedback-banner ok show';
    fb2.textContent = '✓ Tepat! ∠P = ½ × (140° − 50°) = ½ × 90° = 45°.';
  } else {
    fb2.className = 'feedback-banner err show';
    fb2.textContent = '✕ Belum tepat. Sudut luar = ½ × (Busur Besar − Busur Kecil).';
  }

  // Q3: Keliling = 44 m, Luas Juring 90 = 38.5 m2
  const fb3 = document.getElementById('lkm-fb-3');
  if (q3a === 44 && Math.abs(q3b - 38.5) < 0.05) {
    correctCount++;
    fb3.className = 'feedback-banner ok show';
    fb3.textContent = '✓ Sempurna! Keliling K = 2 × (22/7) × 7 = 44 m, dan Luas Juring 90° = ¼ × 154 = 38,5 m².';
  } else {
    fb3.className = 'feedback-banner err show';
    fb3.textContent = '✕ Periksa kembali: a) K = 2πr, b) L_juring = (90°/360°) × πr².';
  }

  // Q4: sqrt(13^2 - 5^2) = 12
  const fb4 = document.getElementById('lkm-fb-4');
  if (q4 === 12) {
    correctCount++;
    fb4.className = 'feedback-banner ok show';
    fb4.textContent = '✓ Akurat! PT = √(13² − 5²) = √(169 − 25) = √144 = 12 cm.';
  } else {
    fb4.className = 'feedback-banner err show';
    fb4.textContent = '✕ Belum tepat. Karena △OTP siku-siku di T, gunakan PT = √(OP² − r²).';
  }

  GameState.lkmScore = correctCount * 25;
  updateHUD();
  if (correctCount === 4) {
    AudioEngine.starBonus();
  } else if (correctCount > 0) {
    AudioEngine.correct();
  } else {
    AudioEngine.wrong();
  }
});

document.getElementById('btn-lkm-print').addEventListener('click', () => {
  AudioEngine.click();
  preparePrintDocument('LKM DIGITAL INTERAKTIF');
  window.print();
});

/* ============================================================================
   8. LAYAR HASIL AKHIR, LEADERBOARD LOKAL & CETAK PDF
   ============================================================================ */
const LEADERBOARD_KEY = 'circle_hunter_sman6_leaderboard_v1';

function getLeaderboardData() {
  const defaultRows = [
    { name: 'Andi Muh. Farhan', kelas: 'XI-1 / 04', stars: 12, score: 500 },
    { name: 'Nurul Hikmah S.', kelas: 'XI-2 / 15', stars: 11, score: 440 },
    { name: 'Ahmad Fauzan', kelas: 'XI-1 / 02', stars: 9, score: 360 }
  ];
  try {
    const raw = localStorage.getItem(LEADERBOARD_KEY);
    if (!raw) return defaultRows;
    const parsed = JSON.parse(raw);
    return Array.isArray(parsed) && parsed.length ? parsed : defaultRows;
  } catch (e) {
    return defaultRows;
  }
}

function saveCurrentPlayerToLeaderboard() {
  const list = getLeaderboardData();
  const totalScore = getTotalScore();
  const totalStars = getTotalStars();

  const existingIdx = list.findIndex(
    r => r.name.toLowerCase() === GameState.studentName.toLowerCase() && r.kelas.toLowerCase() === GameState.studentClass.toLowerCase()
  );

  if (existingIdx >= 0) {
    if (totalScore >= list[existingIdx].score) {
      list[existingIdx].score = totalScore;
      list[existingIdx].stars = totalStars;
    }
  } else if (totalScore > 0) {
    list.push({
      name: GameState.studentName,
      kelas: GameState.studentClass,
      stars: totalStars,
      score: totalScore
    });
  }

  list.sort((a, b) => b.score - a.score || b.stars - a.stars);
  const top10 = list.slice(0, 10);
  try {
    localStorage.setItem(LEADERBOARD_KEY, JSON.stringify(top10));
  } catch (e) {}
  return top10;
}

function getAchievementLabel(pct) {
  if (pct >= 85) return '🏆 Circle Hunter Expert (Master Geometri)';
  if (pct >= 50) return '🧭 Arc Navigator (Penjelajah Tangguh)';
  return '🔭 Rookie Scout (Penjelajah Pemula)';
}

function openFinalResultsScreen() {
  AudioEngine.click();
  updateHUD();
  const totalScore = getTotalScore();
  const totalStars = getTotalStars();
  const maxPossible = 500;
  const pct = Math.min(100, Math.round((totalScore / maxPossible) * 100));

  document.getElementById('res-player-name').textContent = GameState.studentName;
  document.getElementById('res-player-class').textContent = `${GameState.studentClass} • SMAN 6 Soppeng`;
  document.getElementById('res-achievement-title').textContent = getAchievementLabel(pct);
  document.getElementById('res-final-score').textContent = totalScore;
  document.getElementById('res-percent').textContent = `${pct}%`;
  document.getElementById('res-stars').textContent = `${totalStars} / 12 ★`;

  const board = saveCurrentPlayerToLeaderboard();
  const tbody = document.getElementById('leaderboard-tbody');
  tbody.innerHTML = board.map((row, idx) => {
    const isMe = row.name.toLowerCase() === GameState.studentName.toLowerCase();
    return `
      <tr style="${isMe ? 'background: rgba(245,196,81,0.14); font-weight: 800;' : ''}">
        <td class="font-mono" style="color: var(--gold-light);">#${idx + 1}</td>
        <td>${row.name} ${isMe ? '(Kamu)' : ''}</td>
        <td class="font-mono">${row.kelas}</td>
        <td class="font-mono" style="color: var(--gold-light);">${row.stars} ★</td>
        <td class="font-mono" style="color: var(--cyan); font-weight: 800;">${row.score}</td>
      </tr>
    `;
  }).join('');

  switchScreen('screen-results');
}

function preparePrintDocument(docTitle) {
  const totalScore = getTotalScore();
  const totalStars = getTotalStars();
  const pct = Math.min(100, Math.round((totalScore / 500) * 100));
  const today = new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' });

  document.getElementById('print-date').textContent = today;
  document.getElementById('print-sign-name').textContent = GameState.studentName;
  document.getElementById('print-sign-class').textContent = GameState.studentClass;

  document.getElementById('print-content-area').innerHTML = `
    <h3 style="text-align:center; margin-bottom:10px;">${docTitle}</h3>
    <p style="font-size:13px;">
      <strong>Nama Lengkap Siswa:</strong> ${GameState.studentName} &nbsp;&nbsp;|&nbsp;&nbsp;
      <strong>Kelas / No. Absen:</strong> ${GameState.studentClass}<br>
      <strong>Skor Akhir:</strong> ${totalScore} / 500 (${pct}%) &nbsp;&nbsp;|&nbsp;&nbsp;
      <strong>Perolehan Bintang:</strong> ${totalStars} / 12 Bintang &nbsp;&nbsp;|&nbsp;&nbsp;
      <strong>Pencapaian:</strong> ${getAchievementLabel(pct)}
    </p>
    <table>
      <thead>
        <tr>
          <th>Komponen Evaluasi</th>
          <th>Topik Geometri Lingkaran</th>
          <th>Status</th>
          <th>Bintang</th>
          <th>Skor</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>Stage 1: Drag &amp; Drop</td><td>Unsur-unsur Lingkaran</td><td>${GameState.stageDone[1] ? 'Tuntas' : 'Proses'}</td><td>${GameState.stageStars[1]} / 3</td><td>${GameState.stageScores[1]}</td></tr>
        <tr><td>Stage 2: Kalibrasi Slider</td><td>Sudut Pusat, Keliling &amp; Luar</td><td>${GameState.stageDone[2] ? 'Tuntas' : 'Proses'}</td><td>${GameState.stageStars[2]} / 3</td><td>${GameState.stageScores[2]}</td></tr>
        <tr><td>Stage 3: Matching Kartu</td><td>Panjang Busur &amp; Luas Juring</td><td>${GameState.stageDone[3] ? 'Tuntas' : 'Proses'}</td><td>${GameState.stageStars[3]} / 3</td><td>${GameState.stageScores[3]}</td></tr>
        <tr><td>Stage 4: Labirin Geometri</td><td>Aplikasi Teorema &amp; Garis Singgung</td><td>${GameState.stageDone[4] ? 'Tuntas' : 'Proses'}</td><td>${GameState.stageStars[4]} / 3</td><td>${GameState.stageScores[4]}</td></tr>
        <tr><td>LKM Digital Interaktif</td><td>Pemecahan Masalah Kontekstual</td><td>${GameState.lkmScore === 100 ? 'Tuntas' : 'Proses'}</td><td>-</td><td>${GameState.lkmScore}</td></tr>
      </tbody>
    </table>
  `;
}

document.getElementById('btn-print-final').addEventListener('click', () => {
  AudioEngine.click();
  preparePrintDocument('LAPORAN HASIL BELAJAR — CIRCLE HUNTER');
  window.print();
});

document.getElementById('btn-play-again').addEventListener('click', () => {
  AudioEngine.click();
  enterDashboardDirect(3);
  selectArenaStage(1);
});

document.getElementById('btn-reset-all').addEventListener('click', () => {
  AudioEngine.wrong();
  GameState.stageScores = { 1: 0, 2: 0, 3: 0, 4: 0 };
  GameState.stageStars = { 1: 0, 2: 0, 3: 0, 4: 0 };
  GameState.stageDone = { 1: false, 2: false, 3: false, 4: false };
  GameState.lkmScore = 0;
  s2Index = 0;
  updateHUD();
  openFinalResultsScreen();
});

/* Initial Boot */
applyOwnerBrandingUI();
renderCoverSheetPreview();
renderLoginSymbols();
</script>
</body>
</html>
Menampilkan CIRCLE HUNTER GIM EDUKASI INTERAKTIF.html.
