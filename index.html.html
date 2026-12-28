<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SYNAPSE &amp; SOUL｜AI世代 × 學生創意藝術大展</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700;900&display=swap" rel="stylesheet">

  <!-- PDF.js (UMD 3.11.174 — works reliably across both HTTPS and local file:// double-click) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js" defer></script>
  <!-- QRCode.js for scannable exhibition sharing QR -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js" defer></script>

  <style>
    :root {
      --bg-hero: #090909;
      --bg-black: #000000;
      --bg-light: #ECEEF0;
      --bg-white: #FFFFFF;
      --text-light: #FFFFFF;
      --text-dark: #111111;
      --text-muted: #999999;
      --text-muted-dark: #555555;
      --border-dark: #333333;
      --border-light: #D4D7DC;
      --border-hairline: rgba(255, 255, 255, 0.22);
      --font-sans: "Helvetica Neue", Arial, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: var(--font-sans);
      background: var(--bg-hero);
      color: var(--text-light);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }
    button, input, select, textarea {
      font-family: inherit;
    }
    img { display: block; max-width: 100%; }

    /* ===== Fixed Minimal Editorial Navbar ===== */
    .navbar {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 90;
      height: 60px;
      padding: 0 32px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(9, 9, 9, 0.35);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border-bottom: 1px solid transparent;
      transition: background 0.25s ease, border-color 0.25s ease;
    }
    .navbar.scrolled {
      background: rgba(9, 9, 9, 0.94);
      border-bottom-color: #262626;
    }
    .nav-brand {
      color: #fff;
      text-decoration: none;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 0.22em;
      white-space: nowrap;
    }
    .nav-links {
      display: flex;
      align-items: center;
      gap: 22px;
    }
    .nav-link {
      color: #d4d4d4;
      text-decoration: none;
      font-size: 12px;
      letter-spacing: 0.14em;
      transition: color 0.2s ease;
      white-space: nowrap;
    }
    .nav-link:hover { color: #fff; }
    .nav-btn {
      background: transparent;
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.36);
      padding: 6px 13px;
      font-size: 12px;
      letter-spacing: 0.12em;
      cursor: pointer;
      transition: background 0.2s ease, color 0.2s ease, border-color 0.2s ease;
      white-space: nowrap;
    }
    .nav-btn:hover {
      background: #fff;
      color: #090909;
      border-color: #fff;
    }
    .nav-btn.primary {
      border-color: rgba(255, 255, 255, 0.72);
    }
    .nav-mobile-toggle {
      display: none;
      background: none;
      border: 1px solid rgba(255,255,255,0.4);
      color: #fff;
      padding: 5px 10px;
      font-size: 12px;
      letter-spacing: 0.12em;
      cursor: pointer;
    }

    /* ===== PAGE 01: Hero Section (Left Poster at 95vh, Right White-Framed Title) ===== */
    .hero-section {
      display: grid;
      grid-template-columns: 1.05fr 0.95fr;
      min-height: 100vh;
      background-color: var(--bg-hero);
      position: relative;
    }
    /* ===== 主視覺海報區（已內嵌 hero-visual.webp，支援 max-height: 95vh） ===== */
    .hero-left {
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px 20px 20px 36px;
      background-color: var(--bg-hero);
      overflow: hidden;
    }
    .hero-img {
      display: block;
      max-width: 100%;
      max-height: 95vh;
      width: auto;
      height: auto;
      object-fit: contain;
    }
    .hero-right {
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 76px 40px 40px 24px;
    }
    .hero-title-box {
      width: 100%;
      max-width: 520px;
      border: 1px solid rgba(255, 255, 255, 0.7);
      padding: 50px 42px;
    }
    .hero-eyebrow {
      font-size: 12px;
      letter-spacing: 0.24em;
      color: #bbbbbb;
      margin-bottom: 18px;
      text-transform: uppercase;
    }
    .hero-title {
      font-size: clamp(34px, 4.4vw, 58px);
      font-weight: 900;
      letter-spacing: 0.04em;
      line-height: 1.06;
      margin-bottom: 16px;
    }
    .hero-subtitle {
      font-size: clamp(18px, 1.9vw, 24px);
      font-weight: 700;
      letter-spacing: 0.08em;
      margin-bottom: 10px;
    }
    .hero-en-sub {
      font-size: 12px;
      font-weight: 300;
      letter-spacing: 0.14em;
      color: #b5b5b5;
      line-height: 1.65;
      margin-bottom: 26px;
      text-transform: uppercase;
    }
    .hero-meta {
      border-top: 1px solid var(--border-dark);
      padding-top: 20px;
      margin-bottom: 30px;
      font-size: 12.5px;
      letter-spacing: 0.1em;
      color: #d6d6d6;
      line-height: 1.95;
    }
    .hero-actions {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
    }
    .hero-cta {
      display: inline-block;
      color: #fff;
      text-decoration: none;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 0.22em;
      padding-bottom: 6px;
      border-bottom: 1px solid #fff;
      transition: opacity 0.25s ease, transform 0.25s ease;
    }
    .hero-cta:hover {
      opacity: 0.65;
      transform: translateY(3px);
    }
    .hero-stat-pill {
      font-size: 11px;
      letter-spacing: 0.16em;
      color: #999;
      text-transform: uppercase;
    }

    /* ===== Shared Section Helpers ===== */
    .section-inner {
      max-width: 1360px;
      margin: 0 auto;
      padding: 96px 40px;
    }
    .section-label {
      font-size: 11px;
      letter-spacing: 0.24em;
      text-transform: uppercase;
      margin-bottom: 18px;
      display: block;
    }

    /* ===== PAGE 02: Introduction ===== */
    .intro-section {
      background: var(--bg-light);
      color: var(--text-dark);
      border-bottom: 1px solid var(--border-light);
    }
    .intro-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 64px;
      align-items: center;
    }
    .intro-section .section-label { color: #555; }
    .intro-heading {
      font-size: clamp(30px, 3.8vw, 48px);
      font-weight: 900;
      line-height: 1.12;
      letter-spacing: -0.01em;
      margin-bottom: 28px;
      color: #090909;
    }
    .intro-text {
      font-size: 16px;
      line-height: 1.95;
      color: #2b2b2b;
      max-width: 580px;
      margin-bottom: 28px;
    }
    .intro-stats {
      display: flex;
      gap: 36px;
      border-top: 1px solid #c5cad1;
      padding-top: 22px;
      flex-wrap: wrap;
    }
    .intro-stat strong {
      display: block;
      font-size: 26px;
      font-weight: 900;
      color: #090909;
      letter-spacing: 0.02em;
    }
    .intro-stat span {
      font-size: 11px;
      letter-spacing: 0.16em;
      color: #555;
      text-transform: uppercase;
    }
    .intro-feature-card {
      background: #fff;
      border: 1px solid #d4d7dc;
      padding: 16px;
      cursor: pointer;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }
    .intro-feature-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.08);
    }
    .intro-feature-media {
      aspect-ratio: 4 / 5;
      background: #e2e4e8;
      overflow: hidden;
      margin-bottom: 14px;
      position: relative;
    }
    .intro-feature-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    .intro-feature-caption {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 12px;
    }
    .intro-feature-caption h3 {
      font-size: 15px;
      font-weight: 700;
      color: #090909;
    }
    .intro-feature-caption p {
      font-size: 11px;
      letter-spacing: 0.12em;
      color: #666;
      text-transform: uppercase;
      margin-top: 2px;
    }
    .intro-feature-tag {
      font-size: 11px;
      letter-spacing: 0.12em;
      border: 1px solid #111;
      color: #111;
      padding: 4px 10px;
      white-space: nowrap;
    }

    /* ===== PAGE 03: Gallery ===== */
    .gallery-section {
      background: var(--bg-white);
      color: var(--text-dark);
    }
    .gallery-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 20px;
      border-bottom: 1px solid #111;
      padding-bottom: 24px;
      margin-bottom: 28px;
    }
    .gallery-section .section-label { color: #666; margin-bottom: 8px; }
    .gallery-title {
      font-size: clamp(28px, 3vw, 40px);
      font-weight: 900;
      letter-spacing: 0.02em;
      color: #090909;
    }
    .gallery-count {
      font-size: 12px;
      letter-spacing: 0.14em;
      color: #555;
      text-transform: uppercase;
    }

    .gallery-controls {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 16px;
      margin-bottom: 36px;
    }
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }
    .filter-btn {
      background: transparent;
      border: 1px solid #cfd3d8;
      color: #333;
      padding: 7px 16px;
      font-size: 13px;
      letter-spacing: 0.06em;
      cursor: pointer;
      transition: all 0.18s ease;
    }
    .filter-btn:hover {
      border-color: #111;
      color: #111;
    }
    .filter-btn.active {
      background: #090909;
      border-color: #090909;
      color: #fff;
      font-weight: 700;
    }

    .search-sort-bar {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }
    .search-input, .sort-select {
      height: 36px;
      border: 1px solid #cfd3d8;
      background: #fff;
      color: #111;
      padding: 0 12px;
      font-size: 13px;
      outline: none;
      transition: border-color 0.2s ease;
    }
    .search-input { width: 230px; }
    .search-input:focus, .sort-select:focus { border-color: #090909; }

    /* 4-col Desktop / 3-col Tablet / 2-col Mobile */
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 28px 22px;
    }
    .art-card {
      cursor: pointer;
      display: flex;
      flex-direction: column;
    }
    .art-thumb-wrap {
      position: relative;
      aspect-ratio: 4 / 5;
      background: #eceef0;
      overflow: hidden;
      border: 1px solid #e4e6ea;
      margin-bottom: 12px;
    }
    .art-thumb-img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .art-card:hover .art-thumb-img {
      transform: scale(1.045);
    }
    .art-thumb-placeholder {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 16px;
      text-align: center;
      background: #141414;
      color: #d4d4d4;
      font-size: 12px;
      letter-spacing: 0.1em;
    }
    .art-pdf-badge {
      position: absolute;
      top: 10px;
      right: 10px;
      background: rgba(9, 9, 9, 0.78);
      color: #fff;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 0.12em;
      padding: 3px 8px;
      backdrop-filter: blur(4px);
    }
    .art-hover-cue {
      position: absolute;
      inset: auto 0 0 0;
      background: linear-gradient(transparent, rgba(0, 0, 0, 0.72));
      color: #fff;
      font-size: 11px;
      letter-spacing: 0.14em;
      padding: 20px 12px 10px;
      opacity: 0;
      transition: opacity 0.25s ease;
    }
    .art-card:hover .art-hover-cue { opacity: 1; }
    .art-meta-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 11px;
      letter-spacing: 0.1em;
      color: #777;
      margin-bottom: 4px;
    }
    .art-cat-tag {
      color: #444;
      border-bottom: 1px solid #ccc;
      font-size: 11px;
    }
    .art-title {
      font-size: 15px;
      font-weight: 700;
      color: #090909;
      margin-bottom: 2px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .art-author {
      font-size: 13px;
      color: #555;
    }

    .empty-state {
      grid-column: 1 / -1;
      border: 1px dashed #c4c8cf;
      padding: 64px 24px;
      text-align: center;
      color: #555;
      background: #f8f9fa;
    }
    .empty-state p { margin-bottom: 14px; font-size: 14px; }

    /* ===== PAGE 04: About the Exhibition ===== */
    .about-section {
      background: var(--bg-black);
      color: var(--text-light);
      border-top: 1px solid #1e1e1e;
    }
    .about-section .section-label { color: #999; }
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 64px;
      align-items: start;
      margin-bottom: 56px;
    }
    .about-title-zh {
      font-size: clamp(28px, 3.2vw, 42px);
      font-weight: 900;
      line-height: 1.25;
      margin-bottom: 14px;
    }
    .about-title-en {
      font-size: 15px;
      font-weight: 300;
      letter-spacing: 0.12em;
      color: #b0b0b0;
      text-transform: uppercase;
    }
    .about-body {
      font-size: 15.5px;
      line-height: 2;
      color: #d8d8d8;
      white-space: pre-line;
    }
    .about-pillars {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
      border-top: 1px solid #333;
      padding-top: 36px;
    }
    .pillar-item span {
      display: block;
      font-size: 11px;
      letter-spacing: 0.2em;
      color: #999;
      margin-bottom: 8px;
    }
    .pillar-item h3 {
      font-size: 16px;
      font-weight: 700;
      margin-bottom: 8px;
    }
    .pillar-item p {
      font-size: 13.5px;
      line-height: 1.75;
      color: #b8b8b8;
    }

    /* ===== PAGE 05: Footer / Info ===== */
    .footer-section {
      background: var(--bg-hero);
      color: var(--text-light);
      border-top: 1px solid #262626;
    }
    .footer-inner {
      max-width: 1360px;
      margin: 0 auto;
      padding: 64px 40px 44px;
    }
    .footer-grid {
      display: grid;
      grid-template-columns: 1.2fr 1fr 0.8fr;
      gap: 48px;
      padding-bottom: 40px;
      border-bottom: 1px solid #262626;
    }
    .footer-brand {
      font-size: 24px;
      font-weight: 900;
      letter-spacing: 0.08em;
      margin-bottom: 10px;
    }
    .footer-sub {
      font-size: 13px;
      color: #aaa;
      letter-spacing: 0.08em;
      line-height: 1.75;
    }
    .footer-info-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      font-size: 13.5px;
      color: #d4d4d4;
    }
    .footer-info-list strong {
      display: inline-block;
      min-width: 78px;
      color: #999;
      font-weight: 400;
      font-size: 12px;
      letter-spacing: 0.1em;
    }
    .footer-actions {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 12px;
    }
    .footer-bottom {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      padding-top: 24px;
      font-size: 12px;
      color: #888;
      letter-spacing: 0.06em;
    }

    /* ===== Modal Backdrop Base ===== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 200;
      background: rgba(0, 0, 0, 0.88);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .modal-backdrop.open { display: flex; }

    /* ===== Artwork Detail Modal — STRICTLY PDF.js Embedded Reader ===== */
    .reader-modal {
      width: min(1320px, 100%);
      height: min(92vh, 880px);
      background: #101010;
      border: 1px solid #333;
      display: grid;
      grid-template-columns: 1fr 340px;
      overflow: hidden;
      position: relative;
    }
    .reader-main {
      display: flex;
      flex-direction: column;
      background: #191919;
      min-width: 0;
      min-height: 0;
      border-right: 1px solid #2b2b2b;
    }
    .reader-toolbar {
      min-height: 52px;
      padding: 8px 16px;
      background: #0d0d0d;
      border-bottom: 1px solid #2b2b2b;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }
    .reader-tool-group {
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .reader-btn {
      background: #1c1c1c;
      color: #fff;
      border: 1px solid #3a3a3a;
      height: 32px;
      padding: 0 11px;
      font-size: 12px;
      letter-spacing: 0.06em;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      text-decoration: none;
      transition: background 0.15s ease, border-color 0.15s ease;
    }
    .reader-btn:hover:not(:disabled) {
      background: #303030;
      border-color: #666;
    }
    .reader-btn:disabled {
      opacity: 0.35;
      cursor: not-allowed;
    }
    .reader-btn.accent {
      background: #fff;
      color: #090909;
      border-color: #fff;
      font-weight: 700;
    }
    .reader-btn.accent:hover { background: #e2e2e2; }
    .reader-page-input {
      width: 44px;
      height: 32px;
      background: #141414;
      border: 1px solid #3a3a3a;
      color: #fff;
      text-align: center;
      font-size: 12.5px;
    }
    .reader-status-text {
      font-size: 12px;
      color: #bdbdbd;
      padding: 0 4px;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }
    .reader-canvas-wrap {
      flex: 1;
      overflow: auto;
      display: flex;
      align-items: flex-start;
      justify-content: center;
      padding: 24px;
      background:
        radial-gradient(circle at center, #242424 0%, #161616 100%);
      position: relative;
    }
    .reader-canvas-wrap canvas {
      box-shadow: 0 18px 48px rgba(0, 0, 0, 0.55);
      background: #fff;
      display: block;
      max-width: none;
    }
    .reader-message {
      margin: auto;
      text-align: center;
      color: #d4d4d4;
      padding: 36px 24px;
      max-width: 420px;
      line-height: 1.8;
      font-size: 14px;
    }
    .reader-message strong { display: block; color: #fff; font-size: 16px; margin-bottom: 10px; }

    .reader-side {
      background: #0c0c0c;
      display: flex;
      flex-direction: column;
      min-height: 0;
    }
    .reader-side-header {
      padding: 16px 20px;
      border-bottom: 1px solid #262626;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .reader-side-label {
      font-size: 11px;
      letter-spacing: 0.2em;
      color: #999;
      text-transform: uppercase;
    }
    .modal-close-btn {
      background: none;
      border: 1px solid #444;
      color: #fff;
      width: 32px;
      height: 32px;
      font-size: 18px;
      line-height: 1;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .modal-close-btn:hover { background: #fff; color: #090909; border-color: #fff; }

    .reader-side-body {
      flex: 1;
      overflow-y: auto;
      padding: 24px 22px;
    }
    .reader-work-code {
      font-size: 11px;
      letter-spacing: 0.18em;
      color: #999;
      margin-bottom: 6px;
    }
    .reader-work-title {
      font-size: 22px;
      font-weight: 900;
      line-height: 1.3;
      margin-bottom: 8px;
      color: #fff;
    }
    .reader-work-author {
      font-size: 14px;
      color: #d4d4d4;
      margin-bottom: 18px;
    }
    .reader-detail-block {
      border-top: 1px solid #262626;
      padding-top: 16px;
      margin-top: 16px;
    }
    .reader-detail-block h4 {
      font-size: 11px;
      letter-spacing: 0.18em;
      color: #888;
      margin-bottom: 8px;
      text-transform: uppercase;
    }
    .reader-detail-block p {
      font-size: 13.5px;
      line-height: 1.85;
      color: #e0e0e0;
      white-space: pre-line;
    }
    .reader-tag {
      display: inline-block;
      border: 1px solid #444;
      padding: 3px 10px;
      font-size: 12px;
      color: #ddd;
      margin-right: 6px;
      margin-bottom: 6px;
    }
    .reader-side-footer {
      border-top: 1px solid #262626;
      padding: 14px 20px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    /* ===== QR Modal ===== */
    .qr-modal {
      width: min(440px, 100%);
      background: #111;
      border: 1px solid #3a3a3a;
      padding: 28px;
      color: #fff;
    }
    .qr-modal-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }
    .qr-modal-head h3 {
      font-size: 16px;
      letter-spacing: 0.12em;
    }
    .qr-box {
      background: #fff;
      padding: 18px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 16px auto;
      width: fit-content;
      min-width: 216px;
      min-height: 216px;
      color: #222;
      font-size: 12px;
      text-align: center;
    }
    .qr-url-row {
      display: flex;
      gap: 8px;
      margin-top: 14px;
    }
    .qr-url-input {
      flex: 1;
      height: 36px;
      background: #1a1a1a;
      border: 1px solid #444;
      color: #fff;
      padding: 0 10px;
      font-size: 12.5px;
    }
    .qr-hint {
      font-size: 12px;
      color: #999;
      line-height: 1.6;
      margin-top: 12px;
    }

    /* ===== Admin CMS Modal ===== */
    .admin-modal {
      width: min(1160px, 100%);
      height: min(92vh, 860px);
      background: #f5f6f8;
      color: #111;
      border: 1px solid #222;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }
    .admin-head {
      background: #090909;
      color: #fff;
      padding: 16px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }
    .admin-head h2 {
      font-size: 16px;
      letter-spacing: 0.12em;
      font-weight: 700;
    }
    .admin-notice {
      background: #1d1f23;
      color: #d4d7dc;
      font-size: 12px;
      padding: 8px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    .admin-tabs {
      display: flex;
      background: #fff;
      border-bottom: 1px solid #d4d7dc;
      padding: 0 20px;
      overflow-x: auto;
    }
    .admin-tab {
      background: none;
      border: none;
      border-bottom: 2px solid transparent;
      padding: 13px 18px;
      font-size: 13px;
      font-weight: 500;
      color: #555;
      cursor: pointer;
      white-space: nowrap;
    }
    .admin-tab.active {
      color: #090909;
      border-bottom-color: #090909;
      font-weight: 700;
    }
    .admin-body {
      flex: 1;
      overflow-y: auto;
      padding: 24px;
    }
    .admin-panel { display: none; }
    .admin-panel.active { display: block; }

    .admin-toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 18px;
    }
    .btn {
      background: #fff;
      color: #111;
      border: 1px solid #bfc5cd;
      padding: 8px 15px;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.15s ease;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .btn:hover { border-color: #111; }
    .btn.dark {
      background: #090909;
      color: #fff;
      border-color: #090909;
    }
    .btn.dark:hover { background: #292929; }
    .btn.danger {
      color: #b91c1c;
      border-color: #e5b7b7;
    }
    .btn.danger:hover {
      background: #b91c1c;
      color: #fff;
      border-color: #b91c1c;
    }
    .btn.sm { padding: 5px 10px; font-size: 12px; }

    .admin-table-wrap {
      background: #fff;
      border: 1px solid #d4d7dc;
      overflow-x: auto;
    }
    .admin-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
      min-width: 720px;
    }
    .admin-table th {
      background: #eceef0;
      color: #333;
      font-weight: 700;
      text-align: left;
      padding: 11px 12px;
      border-bottom: 1px solid #d4d7dc;
      font-size: 12px;
      letter-spacing: 0.06em;
    }
    .admin-table td {
      padding: 10px 12px;
      border-bottom: 1px solid #eceef0;
      vertical-align: middle;
    }
    .admin-mini-thumb {
      width: 40px;
      height: 50px;
      object-fit: cover;
      background: #ddd;
      border: 1px solid #d4d7dc;
    }
    .status-pill {
      display: inline-block;
      padding: 2px 8px;
      font-size: 11px;
      border: 1px solid #ccc;
    }
    .status-pill.published {
      background: #090909;
      color: #fff;
      border-color: #090909;
    }

    .form-card {
      background: #fff;
      border: 1px solid #d4d7dc;
      padding: 22px;
      margin-bottom: 20px;
    }
    .form-card h3 {
      font-size: 15px;
      margin-bottom: 16px;
      padding-bottom: 10px;
      border-bottom: 1px solid #eceef0;
    }
    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }
    .form-field { display: flex; flex-direction: column; gap: 6px; }
    .form-field.full { grid-column: 1 / -1; }
    .form-field label {
      font-size: 12px;
      font-weight: 700;
      color: #333;
      letter-spacing: 0.06em;
    }
    .form-field input[type="text"],
    .form-field input[type="url"],
    .form-field select,
    .form-field textarea {
      border: 1px solid #c9ced6;
      background: #fff;
      color: #111;
      padding: 9px 11px;
      font-size: 13.5px;
      outline: none;
    }
    .form-field textarea { min-height: 92px; resize: vertical; line-height: 1.6; }
    .form-field input:focus, .form-field select:focus, .form-field textarea:focus { border-color: #090909; }

    .upload-dropzone {
      border: 1px dashed #888;
      background: #f9fafb;
      padding: 18px;
      text-align: center;
      font-size: 13px;
      color: #444;
      cursor: pointer;
    }
    .upload-dropzone:hover { border-color: #090909; background: #f0f2f5; }
    .upload-file-info {
      margin-top: 8px;
      font-size: 12px;
      color: #111;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
      background: #eceef0;
      padding: 8px 12px;
    }

    .cat-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      max-width: 640px;
    }
    .cat-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #fff;
      border: 1px solid #d4d7dc;
      padding: 10px 14px;
      gap: 12px;
    }

    .backup-cards {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
    }
    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(16px);
      background: #090909;
      color: #fff;
      border: 1px solid #444;
      padding: 10px 20px;
      font-size: 13px;
      letter-spacing: 0.05em;
      z-index: 500;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.22s ease, transform 0.22s ease;
    }
    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    /* ===== Responsive ===== */
    @media (max-width: 1024px) {
      .gallery-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
      .intro-grid, .about-grid, .footer-grid { grid-template-columns: 1fr; gap: 40px; }
      .reader-modal { grid-template-columns: 1fr 290px; }
    }
    @media (max-width: 768px) {
      .navbar { padding: 0 18px; }
      .nav-links {
        display: none;
        position: fixed;
        top: 60px;
        left: 0;
        right: 0;
        background: rgba(9, 9, 9, 0.98);
        border-bottom: 1px solid #333;
        flex-direction: column;
        padding: 18px 20px;
        align-items: stretch;
        gap: 12px;
      }
      .nav-links.open { display: flex; }
      .nav-mobile-toggle { display: inline-block; }
      .nav-link, .nav-btn { text-align: center; padding: 8px 12px; }

      .hero-section { grid-template-columns: 1fr; min-height: auto; }
      .hero-left { padding: 72px 18px 14px; }
      .hero-img { max-height: 68vh; }
      .hero-right { padding: 14px 18px 40px; }
      .hero-title-box { padding: 32px 24px; }

      .section-inner { padding: 64px 20px; }
      .gallery-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px 12px; }
      .search-input { width: 100%; }
      .search-sort-bar { width: 100%; }
      .search-sort-bar .sort-select { flex: 1; }
      .about-pillars { grid-template-columns: 1fr; gap: 22px; }
      .footer-inner { padding: 48px 20px 32px; }

      .modal-backdrop { padding: 8px; }
      .reader-modal {
        height: 95vh;
        grid-template-columns: 1fr;
        grid-template-rows: 1.25fr 1fr;
      }
      .reader-main { border-right: none; border-bottom: 1px solid #2b2b2b; }
      .reader-canvas-wrap { padding: 12px; }

      .form-grid, .backup-cards { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <!-- ===== Fixed Navigation ===== -->
  <header class="navbar" id="navbar">
    <a href="#hero" class="nav-brand" id="nav-brand">SYNAPSE &amp; SOUL</a>
    <button type="button" class="nav-mobile-toggle" id="nav-mobile-toggle" aria-label="開啟選單">MENU</button>
    <nav class="nav-links" id="nav-links">
      <a href="#intro" class="nav-link">展覽介紹</a>
      <a href="#gallery" class="nav-link">作品牆</a>
      <a href="#about" class="nav-link">展覽理念</a>
      <a href="#info" class="nav-link">活動資訊</a>
      <button type="button" class="nav-btn" id="open-qr-btn">QR Code</button>
      <button type="button" class="nav-btn primary" id="open-admin-btn">管理後台</button>
    </nav>
  </header>

  <!-- ===== PAGE 01: Hero Section ===== -->
  <section id="hero" class="hero-section">
    <!-- 左側：已內嵌 hero-visual.webp 主視覺海報（max-height: 95vh，完整顯示不切字） -->
    <div class="hero-left">
      <img
        id="hero-poster-img"
        src="data:image/webp;base64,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"
        alt="SYNAPSE &amp; SOUL AI世代 × 學生創意藝術大展 主視覺海報"
        class="hero-img"
        fetchpriority="high"
      >
    </div>

    <!-- 右側：細白框標題區 -->
    <div class="hero-right">
      <div class="hero-title-box">
        <p class="hero-eyebrow" id="hero-eyebrow">2027 ANNUAL ART EXHIBITION</p>
        <h1 class="hero-title" id="hero-title">SYNAPSE &amp; SOUL</h1>
        <p class="hero-subtitle" id="hero-subtitle">AI世代 × 學生創意藝術大展</p>
        <p class="hero-en-sub" id="hero-en-sub">THE AI GENERATION × STUDENT CREATIVE ART EXHIBITION</p>

        <div class="hero-meta">
          <div id="hero-date-line">DATE : 2026.12.28 — 2027.01.08</div>
          <div id="hero-venue-line">VENUE : TAIPEI CONTEMPORARY ART CENTER / MAIN GALLERY</div>
        </div>

        <div class="hero-actions">
          <a href="#gallery" class="hero-cta">PORTFOLIO ↓</a>
          <span class="hero-stat-pill" id="hero-count-pill">36 PDF ARTWORKS</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== PAGE 02: Introduction ===== -->
  <section id="intro" class="intro-section">
    <div class="section-inner">
      <div class="intro-grid">
        <div>
          <span class="section-label">01 / INTRODUCTION</span>
          <h2 class="intro-heading" id="intro-heading">Step into the world of AI creativity.</h2>
          <p class="intro-text" id="intro-text">當想像遇上人工智慧，創作有了更多可能。每一件作品，都是創作者透過提問、嘗試與選擇，逐步形塑出的獨特視角。邀請觀眾走進這場數位展覽，透過線上翻閱 PDF 作品，欣賞不同創作者如何運用 AI 將想像轉化為完整的視覺敘事。</p>
          <div class="intro-stats">
            <div class="intro-stat">
              <strong id="stat-works">36</strong>
              <span>展出作品 / Works</span>
            </div>
            <div class="intro-stat">
              <strong id="stat-cats">4</strong>
              <span>展覽單元 / Curated Themes</span>
            </div>
            <div class="intro-stat">
              <strong>PDF.js</strong>
              <span>內嵌翻頁閱讀器</span>
            </div>
          </div>
        </div>

        <div class="intro-feature-card" id="intro-feature-card" role="button" tabindex="0" aria-label="開啟精選代表作品">
          <div class="intro-feature-media">
            <img id="intro-feature-img" alt="展覽代表性作品">
          </div>
          <div class="intro-feature-caption">
            <div>
              <h3 id="intro-feature-title">液態記憶的回聲</h3>
              <p id="intro-feature-sub">FEATURED WORK · NO.001 · 林予安</p>
            </div>
            <span class="intro-feature-tag">閱讀 PDF →</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== PAGE 03: Gallery ===== -->
  <section id="gallery" class="gallery-section">
    <div class="section-inner">
      <div class="gallery-header">
        <div>
          <span class="section-label">02 / EXHIBITION GALLERY</span>
          <h2 class="gallery-title">作品展示牆</h2>
        </div>
        <div class="gallery-count" id="gallery-count">顯示 36 / 36 件展出作品</div>
      </div>

      <div class="gallery-controls">
        <div class="filter-bar" id="filter-bar" role="tablist" aria-label="作品分類篩選"></div>
        <div class="search-sort-bar">
          <input type="search" id="search-input" class="search-input" placeholder="搜尋作品名稱、作者、AI 工具或編號…">
          <select id="sort-select" class="sort-select" aria-label="排序方式">
            <option value="order">排序：展覽編號</option>
            <option value="newest">排序：最新新增</option>
            <option value="title">排序：作品名稱</option>
          </select>
        </div>
      </div>

      <div class="gallery-grid" id="gallery-grid"></div>
    </div>
  </section>

  <!-- ===== PAGE 04: About the Exhibition ===== -->
  <section id="about" class="about-section">
    <div class="section-inner">
      <span class="section-label">03 / ABOUT THE EXHIBITION</span>
      <div class="about-grid">
        <div>
          <h2 class="about-title-zh" id="about-title-zh">創作始於想像，也成於選擇。</h2>
          <p class="about-title-en" id="about-title-en">Art is a process of imagination and choice.</p>
        </div>
        <div class="about-body" id="about-body">本次「SYNAPSE &amp; SOUL｜AI世代 × 學生創意藝術大展」希望透過多元作品，呈現創作者如何運用人工智慧探索不同的視覺表現。

AI 就像一束尚未被染色的白光，而創作者的生命經驗、文化背景與美學判斷，正是讓它折射出獨特光譜的玻璃。每一次提問、描述、調整與取捨，都留下創作者自己的思考。從最初的靈感到最終呈現的 PDF 作品，每件創作都記錄著一次獨特的實驗。</div>
      </div>

      <div class="about-pillars">
        <div class="pillar-item">
          <span>01 / INQUIRY</span>
          <h3>提問與凝視</h3>
          <p>在按下生成之前，先理解自己想說的故事、想探討的情緒與觀察的對象。</p>
        </div>
        <div class="pillar-item">
          <span>02 / REFRACTION</span>
          <h3>折射與迭代</h3>
          <p>反覆調整提示詞、構圖與視覺風格，讓同一套工具在不同創作者手中產生迥異光譜。</p>
        </div>
        <div class="pillar-item">
          <span>03 / CHOICE</span>
          <h3>選擇與成篇</h3>
          <p>透過篩選、編排與後製整合，完成能被長期保存與逐頁翻閱的完整 PDF 作品冊。</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== PAGE 05: Footer / Event Info ===== -->
  <footer id="info" class="footer-section">
    <div class="footer-inner">
      <div class="footer-grid">
        <div>
          <div class="footer-brand" id="footer-brand">SYNAPSE &amp; SOUL</div>
          <p class="footer-sub" id="footer-sub">AI世代 × 學生創意藝術大展<br>THE AI GENERATION × STUDENT CREATIVE ART EXHIBITION</p>
        </div>
        <div class="footer-info-list" id="footer-info-list"></div>
        <div class="footer-actions">
          <button type="button" class="nav-btn" id="footer-qr-btn">顯示展覽 QR Code</button>
          <button type="button" class="nav-btn" id="footer-admin-btn">開啟作品管理後台</button>
          <a href="#hero" class="nav-link" style="margin-top:6px;">↑ 回到頂端</a>
        </div>
      </div>
      <div class="footer-bottom">
        <span id="footer-copyright">作品著作權歸原創作者所有 © 2026–2027 SYNAPSE &amp; SOUL</span>
        <span>EXHIBITION DIGITAL ARCHIVE · PDF.JS READER</span>
      </div>
    </div>
  </footer>

  <!-- ===== Artwork Detail Modal (PDF.js Embedded Reader ONLY — No Download Button) ===== -->
  <div class="modal-backdrop" id="reader-backdrop" role="dialog" aria-modal="true" aria-labelledby="reader-work-title">
    <div class="reader-modal">
      <div class="reader-main">
        <div class="reader-toolbar">
          <div class="reader-tool-group">
            <button type="button" class="reader-btn" id="pdf-prev-btn" title="上一頁 (←)">‹ 上一頁</button>
            <input type="number" min="1" value="1" class="reader-page-input" id="pdf-page-input" aria-label="頁碼">
            <span class="reader-status-text" id="pdf-page-total">/ 1</span>
            <button type="button" class="reader-btn" id="pdf-next-btn" title="下一頁 (→)">下一頁 ›</button>
          </div>
          <div class="reader-tool-group">
            <button type="button" class="reader-btn" id="pdf-zoom-out-btn" title="縮小">－</button>
            <span class="reader-status-text" id="pdf-zoom-label">100%</span>
            <button type="button" class="reader-btn" id="pdf-zoom-in-btn" title="放大">＋</button>
            <button type="button" class="reader-btn" id="pdf-fit-btn" title="符合閱讀寬度">符合寬度</button>
          </div>
          <div class="reader-tool-group">
            <button type="button" class="reader-btn accent" id="pdf-newtab-btn" title="在瀏覽器新分頁開啟 PDF">在新分頁開啟 ↗</button>
          </div>
        </div>
        <div class="reader-canvas-wrap" id="reader-canvas-wrap">
          <canvas id="pdf-render-canvas"></canvas>
          <div class="reader-message" id="reader-message" style="display:none;"></div>
        </div>
      </div>

      <aside class="reader-side">
        <div class="reader-side-header">
          <span class="reader-side-label">PDF.JS ARCHIVE</span>
          <button type="button" class="modal-close-btn" id="reader-close-btn" aria-label="關閉視窗">×</button>
        </div>
        <div class="reader-side-body">
          <div class="reader-work-code" id="reader-work-code">NO.001</div>
          <h3 class="reader-work-title" id="reader-work-title"></h3>
          <p class="reader-work-author" id="reader-work-author"></p>
          <div>
            <span class="reader-tag" id="reader-work-cat"></span>
            <span class="reader-tag" id="reader-work-pages"></span>
          </div>

          <div class="reader-detail-block">
            <h4>創作理念 / Concept</h4>
            <p id="reader-work-concept"></p>
          </div>
          <div class="reader-detail-block" id="reader-tools-block">
            <h4>使用 AI 工具 / Tools</h4>
            <p id="reader-work-tools"></p>
          </div>
          <div class="reader-detail-block" id="reader-notes-block">
            <h4>補充資訊 / Notes</h4>
            <p id="reader-work-notes"></p>
          </div>
        </div>
        <div class="reader-side-footer">
          <button type="button" class="reader-btn" id="reader-prev-work" style="justify-content:center;">← 上一件</button>
          <button type="button" class="reader-btn" id="reader-next-work" style="justify-content:center;">下一件 →</button>
        </div>
      </aside>
    </div>
  </div>

  <!-- ===== QR Code Modal ===== -->
  <div class="modal-backdrop" id="qr-backdrop" role="dialog" aria-modal="true" aria-label="展覽分享 QR Code">
    <div class="qr-modal">
      <div class="qr-modal-head">
        <h3>展覽分享 QR Code</h3>
        <button type="button" class="modal-close-btn" id="qr-close-btn" aria-label="關閉視窗">×</button>
      </div>
      <div class="qr-box" id="qr-box">正在產生 QR Code…</div>
      <div class="qr-url-row">
        <input type="url" class="qr-url-input" id="qr-url-input" placeholder="https://your-site-url">
        <button type="button" class="reader-btn accent" id="qr-apply-btn">更新</button>
        <button type="button" class="reader-btn" id="qr-copy-btn">複製</button>
      </div>
      <p class="qr-hint">將網站部署至公開網址（例如 Netlify 或 GitHub Pages）後，把網址貼在上方並按「更新」，觀眾掃描即可直接進入本展覽。</p>
    </div>
  </div>

  <!-- ===== Admin CMS Modal ===== -->
  <div class="modal-backdrop" id="admin-backdrop" role="dialog" aria-modal="true" aria-label="作品與展覽管理後台">
    <div class="admin-modal">
      <div class="admin-head">
        <h2>管理後台 · EXHIBITION CMS</h2>
        <button type="button" class="modal-close-btn" id="admin-close-btn" aria-label="關閉管理後台">×</button>
      </div>
      <div class="admin-notice">
        <span>目前為瀏覽器本機儲存模式（IndexedDB），可穩定存放多份 PDF 作品原檔。所有變更僅保存在目前裝置與瀏覽器，建議定期匯出 JSON 備份。</span>
        <span id="storage-badge">載入中…</span>
      </div>
      <div class="admin-tabs">
        <button type="button" class="admin-tab active" data-tab="works">作品與 PDF 管理</button>
        <button type="button" class="admin-tab" data-tab="categories">分類管理</button>
        <button type="button" class="admin-tab" data-tab="site">展覽資訊與主視覺</button>
        <button type="button" class="admin-tab" data-tab="backup">備份與還原</button>
      </div>

      <div class="admin-body">
        <!-- Tab 1: Works CRUD -->
        <div class="admin-panel active" id="tab-works">
          <div class="form-card" id="work-form-card" style="display:none;">
            <h3 id="work-form-title">新增作品</h3>
            <form id="work-form">
              <input type="hidden" id="wf-id">
              <div class="form-grid">
                <div class="form-field">
                  <label for="wf-code">作品編號</label>
                  <input type="text" id="wf-code" required placeholder="例如 037">
                </div>
                <div class="form-field">
                  <label for="wf-status">展示狀態</label>
                  <select id="wf-status">
                    <option value="published">展出中</option>
                    <option value="hidden">隱藏（草稿）</option>
                  </select>
                </div>
                <div class="form-field">
                  <label for="wf-title">作品名稱 *</label>
                  <input type="text" id="wf-title" required placeholder="輸入作品名稱">
                </div>
                <div class="form-field">
                  <label for="wf-author">作者姓名 / 暱稱 *</label>
                  <input type="text" id="wf-author" required placeholder="輸入創作者姓名">
                </div>
                <div class="form-field">
                  <label for="wf-dept">系級 / 單位（選填）</label>
                  <input type="text" id="wf-dept" placeholder="例如 傳播藝術系">
                </div>
                <div class="form-field">
                  <label for="wf-category">作品分類</label>
                  <select id="wf-category" required></select>
                </div>
                <div class="form-field full">
                  <label for="wf-tools">使用的 AI 工具（選填）</label>
                  <input type="text" id="wf-tools" placeholder="例如 Midjourney / Stable Diffusion / Photoshop">
                </div>
                <div class="form-field full">
                  <label for="wf-concept">創作理念 *</label>
                  <textarea id="wf-concept" required placeholder="說明創作靈感、提問過程與視覺表現…"></textarea>
                </div>
                <div class="form-field full">
                  <label for="wf-notes">補充資訊（選填）</label>
                  <input type="text" id="wf-notes" placeholder="例如 含創作過程紀錄與提示詞對照">
                </div>

                <!-- PDF Upload -->
                <div class="form-field full">
                  <label>作品 PDF 檔案（.pdf）</label>
                  <div class="upload-dropzone" id="pdf-dropzone">
                    點擊這裡選擇或拖曳 <strong>.pdf 檔案</strong> 上傳<br>
                    <span style="font-size:12px;color:#666;">系統會自動透過 PDF.js 讀取頁數並產生第一頁卡片封面</span>
                    <input type="file" id="wf-pdf-input" accept="application/pdf,.pdf" style="display:none;">
                  </div>
                  <div class="upload-file-info" id="wf-pdf-info" style="display:none;">
                    <span id="wf-pdf-label"></span>
                    <button type="button" class="btn sm danger" id="wf-pdf-clear">移除此 PDF</button>
                  </div>
                </div>

                <!-- Optional Custom Cover -->
                <div class="form-field full">
                  <label>自訂封面縮圖（選填 JPG / PNG / WebP，留白則自動顯示 PDF 第一頁）</label>
                  <div style="display:flex;align-items:center;gap:12px;flex-wrap:wrap;">
                    <input type="file" id="wf-cover-input" accept="image/jpeg,image/png,image/webp">
                    <button type="button" class="btn sm" id="wf-cover-clear">清除自訂封面</button>
                    <span id="wf-cover-status" style="font-size:12px;color:#555;"></span>
                  </div>
                </div>
              </div>

              <div style="display:flex;gap:10px;margin-top:20px;">
                <button type="submit" class="btn dark">儲存作品</button>
                <button type="button" class="btn" id="wf-cancel-btn">取消</button>
              </div>
            </form>
          </div>

          <div class="admin-toolbar">
            <div>
              <strong id="admin-works-count">共 36 件作品</strong>
              <span style="font-size:12px;color:#666;margin-left:8px;">支援即時新增、編輯、刪除、排序與 PDF 上傳</span>
            </div>
            <button type="button" class="btn dark" id="btn-add-work">＋ 新增作品</button>
          </div>

          <div class="admin-table-wrap">
            <table class="admin-table">
              <thead>
                <tr>
                  <th style="width:54px;">封面</th>
                  <th style="width:70px;">編號</th>
                  <th>作品名稱</th>
                  <th>作者</th>
                  <th>分類</th>
                  <th style="width:82px;">檔案</th>
                  <th style="width:76px;">狀態</th>
                  <th style="width:190px;">操作</th>
                </tr>
              </thead>
              <tbody id="admin-works-tbody"></tbody>
            </table>
          </div>
        </div>

        <!-- Tab 2: Categories -->
        <div class="admin-panel" id="tab-categories">
          <div class="form-card" style="max-width:640px;">
            <h3>新增分類</h3>
            <div style="display:flex;gap:10px;">
              <input type="text" id="new-cat-input" placeholder="輸入新分類名稱（例如 建築、聲音）" style="flex:1;border:1px solid #c9ced6;padding:8px 11px;">
              <button type="button" class="btn dark" id="btn-add-cat">新增</button>
            </div>
          </div>
          <div class="cat-list" id="admin-cat-list"></div>
        </div>

        <!-- Tab 3: Site Metadata & Hero Poster -->
        <div class="admin-panel" id="tab-site">
          <form id="site-form" class="form-card">
            <h3>展覽基本資訊與文案設定</h3>
            <div class="form-grid">
              <div class="form-field">
                <label for="sf-eyebrow">年度標語</label>
                <input type="text" id="sf-eyebrow">
              </div>
              <div class="form-field">
                <label for="sf-title">英文主標題</label>
                <input type="text" id="sf-title">
              </div>
              <div class="form-field">
                <label for="sf-subtitle">中文副標題</label>
                <input type="text" id="sf-subtitle">
              </div>
              <div class="form-field">
                <label for="sf-ensub">英文長副標</label>
                <input type="text" id="sf-ensub">
              </div>
              <div class="form-field">
                <label for="sf-date">展覽日期</label>
                <input type="text" id="sf-date">
              </div>
              <div class="form-field">
                <label for="sf-venue">展覽地點</label>
                <input type="text" id="sf-venue">
              </div>
              <div class="form-field">
                <label for="sf-organizer">主辦單位</label>
                <input type="text" id="sf-organizer">
              </div>
              <div class="form-field">
                <label for="sf-coorganizer">協辦單位（選填）</label>
                <input type="text" id="sf-coorganizer" placeholder="未填寫則不顯示">
              </div>
              <div class="form-field">
                <label for="sf-advisor">指導老師（選填）</label>
                <input type="text" id="sf-advisor" placeholder="未填寫則不顯示">
              </div>
              <div class="form-field">
                <label for="sf-copyright">頁尾著作權聲明</label>
                <input type="text" id="sf-copyright">
              </div>
              <div class="form-field full">
                <label for="sf-intro-heading">PAGE 02 介紹標題</label>
                <input type="text" id="sf-intro-heading">
              </div>
              <div class="form-field full">
                <label for="sf-intro-text">PAGE 02 介紹內文</label>
                <textarea id="sf-intro-text"></textarea>
              </div>
              <div class="form-field">
                <label for="sf-about-zh">PAGE 04 理念中文標題</label>
                <input type="text" id="sf-about-zh">
              </div>
              <div class="form-field">
                <label for="sf-about-en">PAGE 04 理念英文副標</label>
                <input type="text" id="sf-about-en">
              </div>
              <div class="form-field full">
                <label for="sf-about-body">PAGE 04 理念內文</label>
                <textarea id="sf-about-body" style="min-height:120px;"></textarea>
              </div>
              <div class="form-field full">
                <label>首頁左側主視覺海報（已預設內嵌 hero-visual.webp）</label>
                <div style="display:flex;align-items:center;gap:12px;flex-wrap:wrap;">
                  <input type="file" id="sf-hero-input" accept="image/webp,image/jpeg,image/png">
                  <button type="button" class="btn sm" id="sf-hero-reset">還原預設海報</button>
                </div>
              </div>
            </div>
            <div style="margin-top:20px;">
              <button type="submit" class="btn dark">儲存展覽資訊</button>
            </div>
          </form>
        </div>

        <!-- Tab 4: Backup & Restore -->
        <div class="admin-panel" id="tab-backup">
          <div class="backup-cards">
            <div class="form-card">
              <h3>匯出資料備份（JSON）</h3>
              <p style="font-size:13px;color:#555;line-height:1.7;margin-bottom:14px;">
                可將所有展覽文字、分類與作品清單匯出成 `.json` 檔案保存，方便換電腦或搬移網站時匯入還原。
              </p>
              <label style="display:flex;align-items:center;gap:8px;font-size:13px;margin-bottom:16px;cursor:pointer;">
                <input type="checkbox" id="export-include-pdfs" checked>
                一併包含上傳的 PDF 檔案原檔（完整備份，檔案較大）
              </label>
              <button type="button" class="btn dark" id="btn-export-json">下載 JSON 備份檔</button>
            </div>

            <div class="form-card">
              <h3>匯入資料還原（JSON）</h3>
              <p style="font-size:13px;color:#555;line-height:1.7;margin-bottom:14px;">
                選擇先前匯出的 `.json` 備份檔，將作品、分類與展覽資訊還原至目前瀏覽器。
              </p>
              <input type="file" id="import-json-input" accept="application/json,.json" style="margin-bottom:12px;display:block;">
              <label style="display:flex;align-items:center;gap:8px;font-size:13px;margin-bottom:14px;cursor:pointer;">
                <input type="checkbox" id="import-replace-all" checked>
                完全取代現有資料（取消勾選則改為合併新增）
              </label>
            </div>

            <div class="form-card" style="grid-column:1 / -1;">
              <h3>重設展示資料</h3>
              <p style="font-size:13px;color:#555;line-height:1.7;margin-bottom:14px;">
                這會清除本機新增與修改的作品及上傳的 PDF 檔案，重新還原成最初的 36 件範例作品與預設展覽資訊。
              </p>
              <button type="button" class="btn danger" id="btn-reset-demo">重設為預設 36 件範例作品</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    (() => {
      "use strict";

      /* ===== Default Embedded Poster Data URI ===== */
      const DEFAULT_HERO_DATA_URI = document.getElementById("hero-poster-img").getAttribute("src");

      const DEFAULT_SITE_INFO = {
        eyebrow: "2027 ANNUAL ART EXHIBITION",
        title: "SYNAPSE & SOUL",
        subtitle: "AI世代 × 學生創意藝術大展",
        enSub: "THE AI GENERATION × STUDENT CREATIVE ART EXHIBITION",
        date: "2026.12.28 — 2027.01.08",
        venue: "TAIPEI CONTEMPORARY ART CENTER / MAIN GALLERY",
        organizer: "ACADEMY OF FINE ARTS & AI CREATIVE LAB",
        coorganizer: "",
        advisor: "",
        introHeading: "Step into the world of AI creativity.",
        introText: "當想像遇上人工智慧，創作有了更多可能。每一件作品，都是創作者透過提問、嘗試與選擇，逐步形塑出的獨特視角。邀請觀眾走進這場數位展覽，透過線上翻閱 PDF 作品，欣賞不同創作者如何運用 AI 將想像轉化為完整的視覺敘事。",
        aboutZh: "創作始於想像，也成於選擇。",
        aboutEn: "Art is a process of imagination and choice.",
        aboutBody: "本次「SYNAPSE & SOUL｜AI世代 × 學生創意藝術大展」希望透過多元作品，呈現創作者如何運用人工智慧探索不同的視覺表現。\n\nAI 就像一束尚未被染色的白光，而創作者的生命經驗、文化背景與美學判斷，正是讓它折射出獨特光譜的玻璃。每一次提問、描述、調整與取捨，都留下創作者自己的思考。從最初的靈感到最終呈現的 PDF 作品，每件創作都記錄著一次獨特的實驗。",
        copyright: "作品著作權歸原創作者所有 © 2026–2027 SYNAPSE & SOUL",
        qrUrl: ""
      };

      const DEFAULT_CATEGORIES = ["幻想", "人物", "自然", "實驗"];
      const RAW_SAMPLE_ARTWORKS = [{"code": "001", "title": "液態記憶的回聲", "author": "林予安", "dept": "視覺傳達設計系", "category": "幻想", "tools": "Midjourney v6 / Photoshop", "pages": 3, "seed": 101, "style": "orbs", "palette": ["#101828", "#3b82f6", "#a855f7", "#e2e8f0"], "concept": "想像當記憶不再是靜態檔案，而是像液態金屬般在腦神經突觸間流動、反射彼此。透過多輪提示詞迭代與光澤質地控制，呈現數位世代對「回憶失真卻更顯迷人」的感受。", "notes": "A3 輸出／數位編排 3 頁作品冊"}, {"code": "002", "title": "浮游圖書館", "author": "陳柏翰", "dept": "動畫與影像設計系", "category": "幻想", "tools": "Stable Diffusion / Illustrator", "pages": 2, "seed": 102, "style": "prism", "palette": ["#0f172a", "#1e293b", "#38bdf8", "#f472b6"], "concept": "在沒有重力的夜間閱覽室裡，所有未曾被讀完的故事都會化作半透明紙片漂浮升空。這件作品嘗試用冷色光譜與幾何折射表現知識的輕盈感。", "notes": "含角色視角與空間氛圍設定 2 頁"}, {"code": "003", "title": "玻璃海的潮汐", "author": "張家瑜", "dept": "數位媒體設計系", "category": "幻想", "tools": "Midjourney / Figma", "pages": 2, "seed": 103, "style": "waves", "palette": ["#082f49", "#0ea5e9", "#67e8f9", "#f8fafc"], "concept": "若整片海洋都由透明玻璃與折射光構成，每一次漲潮都會發出細碎如風鈴般的聲響。藉由生成式光影實驗探索介質轉換後的視覺張力。", "notes": "系列概念海報與色彩研究"}, {"code": "004", "title": "星穹織夢機", "author": "黃冠宇", "dept": "工業設計系", "category": "幻想", "tools": "Flux / Blender / Photoshop", "pages": 3, "seed": 104, "style": "orbit", "palette": ["#111827", "#4f46e5", "#ec4899", "#fde68a"], "concept": "一台虛構的夜間編織裝置，將人們睡前的零碎念頭轉譯成環狀軌道與微光絲線。融合機械精密度與詩意的超現實光暈。", "notes": "含裝置結構圖解與材質說明"}, {"code": "005", "title": "微光棲息地", "author": "吳思潔", "dept": "藝術與造形設計系", "category": "幻想", "tools": "Midjourney / InDesign", "pages": 2, "seed": 105, "style": "orbs", "palette": ["#14211a", "#10b981", "#a7f3d0", "#fef08a"], "concept": "描繪一座只在停電夜才會現身的都市角落，裡頭的微小生命靠著螢幕餘溫與反射光生長。反思我們與發光設備之間溫柔又微妙的共生關係。", "notes": "2 頁圖文敘事 PDF"}, {"code": "006", "title": "逆時鐘車站", "author": "劉宇軒", "dept": "建築與空間設計系", "category": "幻想", "tools": "Stable Diffusion XL / ControlNet", "pages": 2, "seed": 106, "style": "arch", "palette": ["#1c1917", "#78716c", "#f59e0b", "#fef3c7"], "concept": "一班永遠開往昨天的深夜列車停靠在沒有終點的月台。透過 ControlNet 鎖定透視結構，再由 AI 演繹黃昏光影與超現實雲霧。", "notes": "透視線稿至最終畫面對照"}, {"code": "007", "title": "鏡像溫室 09", "author": "蔡欣妤", "dept": "傳播藝術系", "category": "幻想", "tools": "Adobe Firefly / Lightroom", "pages": 3, "seed": 107, "style": "prism", "palette": ["#0c0a09", "#06b6d4", "#a3e635", "#fafafa"], "concept": "九重鏡面折疊而成的溫室裡，植物同時映照出四季的模樣。作品探討當影像可以被無限複製時，「真實的第一眼」究竟藏在哪裡。", "notes": "含三階段生成提示詞紀錄"}, {"code": "008", "title": "雲層上的郵局", "author": "許哲瑋", "dept": "創意設計學士班", "category": "幻想", "tools": "DALL·E 3 / Photoshop", "pages": 2, "seed": 108, "style": "waves", "palette": ["#1e1b4b", "#6366f1", "#fda4af", "#fffbeb"], "concept": "專門收容「沒有寄出去的訊息」的高空郵局。每封未送達的文字被摺成柔色雲片，等待下一陣合適的季風。", "notes": "2 頁繪本感作品提案"}, {"code": "009", "title": "沉默的銀色鯨魚", "author": "鄭雅雯", "dept": "美術系", "category": "幻想", "tools": "Midjourney / Procreate", "pages": 2, "seed": 109, "style": "orbit", "palette": ["#0a0f1c", "#64748b", "#cbd5e1", "#38bdf8"], "concept": "結合手繪骨架線條與液態金屬質感生成，一頭游梭在城市玻璃帷幕間的銀色巨鯨，象徵資訊洪流中依然安靜前行的想像力。", "notes": "手繪草圖與數位完稿結合"}, {"code": "010", "title": "無聲對話", "author": "楊宗翰", "dept": "傳播藝術系", "category": "人物", "tools": "Midjourney / Photoshop", "pages": 3, "seed": 201, "style": "portrait", "palette": ["#18181b", "#a1a1aa", "#f4f4f5", "#ef4444"], "concept": "在訊息已讀與未回的空隙裡，人物表情常藏在半掩的側影之中。運用高對比側逆光與一抹暖色光帶，凝結對話前的遲疑。", "notes": "人物情緒光影研究 3 頁"}, {"code": "011", "title": "光影中的第二張臉", "author": "謝佩珊", "dept": "視覺傳達設計系", "category": "人物", "tools": "Stable Diffusion / ControlNet", "pages": 2, "seed": 202, "style": "portrait", "palette": ["#111827", "#475569", "#e2e8f0", "#3b82f6"], "concept": "每個人在線下與線上都擁有一組微妙差異的輪廓。透過雙層透明疊影與冷色光斑，刻畫身份切換時的重疊感。", "notes": "含構圖比例與燈光示意"}, {"code": "012", "title": "午後三點零七分", "author": "周志豪", "dept": "電影與新媒體系", "category": "人物", "tools": "Adobe Firefly / DaVinci Resolve", "pages": 2, "seed": 203, "style": "portrait", "palette": ["#27272a", "#d97706", "#fde68a", "#fafaf9"], "concept": "借鏡電影分鏡的暖陽逆光語彙，捕捉窗邊閱讀時一瞬的靜謐。AI 協助模擬不同焦段的空氣顆粒感，再經人工細部調色定案。", "notes": "電影感色彩分級對照"}, {"code": "013", "title": "像素之外的眼神", "author": "王怡婷", "dept": "美術系", "category": "人物", "tools": "Flux / Clip Studio Paint", "pages": 3, "seed": 204, "style": "portrait", "palette": ["#09090b", "#8b5cf6", "#f472b6", "#f8fafc"], "concept": "反覆微調眼神高光與筆觸邊界，試圖讓生成肖像脫離「過度光滑的完美感」，找回略帶遲疑卻真實的人類視線。", "notes": "3 頁人工潤飾前後對比"}, {"code": "014", "title": "夜班車廂的獨白", "author": "郭子傑", "dept": "大眾傳播系", "category": "人物", "tools": "Midjourney / Lightroom", "pages": 2, "seed": 205, "style": "portrait", "palette": ["#0f172a", "#0ea5e9", "#fbbf24", "#e2e8f0"], "concept": "靈感源自深夜末班捷運裡滑著手機的乘客群像，玻璃倒影把車內冷白光與窗外街燈壓縮在同一個靜止瞬間。", "notes": "紀實攝影語言模擬研究"}, {"code": "015", "title": "摺紙肖像", "author": "洪語彤", "dept": "商品設計系", "category": "人物", "tools": "Midjourney / Illustrator", "pages": 2, "seed": 206, "style": "prism", "palette": ["#1c1917", "#e7e5e4", "#f97316", "#57534e"], "concept": "將人臉簡化為折疊的紙面與明暗轉折，每一道摺痕對應一段被壓縮的生活經驗。刻意保留紙纖維質感降低數位冷硬感。", "notes": "幾何切面肖像實驗"}, {"code": "016", "title": "雨衣下的少年", "author": "曾建宏", "dept": "動畫與影像設計系", "category": "人物", "tools": "Stable Diffusion / Photoshop", "pages": 3, "seed": 207, "style": "portrait", "palette": ["#0c1a1f", "#06b6d4", "#a5f3fc", "#f8fafc"], "concept": "透明雨衣折射街角招牌的冷暖光斑，呈現青春時期既想被看見、又想躲在薄膜後面的矛盾距離感。", "notes": "含角色情緒板與氛圍圖"}, {"code": "017", "title": "聽覺塑形", "author": "邱品蓁", "dept": "音樂與影音藝術系", "category": "人物", "tools": "Midjourney / TouchDesigner", "pages": 2, "seed": 208, "style": "orbit", "palette": ["#171717", "#ec4899", "#818cf8", "#fafafa"], "concept": "將一段人聲哼唱的音頻波形轉成圓環輪廓與光譜分布，讓閉眼傾聽的表情與聲音的形狀同時被看見。", "notes": "音畫轉換概念 2 頁"}, {"code": "018", "title": "靜候散場", "author": "廖柏宇", "dept": "戲劇與劇場設計系", "category": "人物", "tools": "Adobe Firefly / Photoshop", "pages": 2, "seed": 209, "style": "portrait", "palette": ["#0a0a0a", "#525252", "#fafafa", "#dc2626"], "concept": "舞台燈光熄滅後、只留一盞工作燈的劇場側幕，演員卸下角色前短暫的獨處時刻。致敬經典黑白電影的極簡光影。", "notes": "劇場燈光氛圍草圖集"}, {"code": "019", "title": "霧林呼吸曲線", "author": "徐佳穎", "dept": "景觀與環境設計系", "category": "自然", "tools": "Midjourney / Photoshop", "pages": 3, "seed": 301, "style": "waves", "palette": ["#0b1f1a", "#059669", "#6ee7b7", "#f0fdf4"], "concept": "觀察高山晨霧隨風移動的層次變化，把樹海轉譯成近似等高線的柔和曲線，邀請觀眾放慢呼吸節奏。", "notes": "含色彩採樣與構圖筆記"}, {"code": "020", "title": "礦脈與年輪", "author": "賴昱翔", "dept": "藝術與造形設計系", "category": "自然", "tools": "Stable Diffusion XL / InDesign", "pages": 2, "seed": 302, "style": "topo", "palette": ["#1c1917", "#78350f", "#d97706", "#fef3c7"], "concept": "將岩石切面與百年樹木年輪交融在同一個視界，對照地質尺度的沉穩與生命尺度的脆弱。", "notes": "2 頁自然紋理拼貼冊"}, {"code": "021", "title": "冰層下的光語", "author": "葉承恩", "dept": "視覺傳達設計系", "category": "自然", "tools": "Flux / Lightroom", "pages": 2, "seed": 303, "style": "prism", "palette": ["#082f49", "#0284c7", "#bae6fd", "#ffffff"], "concept": "模擬極地裂縫間陽光穿透冰層時的藍白散射，細微氣泡如同封存千年的時間註腳。", "notes": "極地冷色光學實驗"}, {"code": "022", "title": "潮間帶微觀", "author": "蘇詠晴", "dept": "海洋文化與設計系", "category": "自然", "tools": "Midjourney / Figma", "pages": 3, "seed": 304, "style": "waves", "palette": ["#0c1e26", "#0d9488", "#5eead4", "#fef9c3"], "concept": "以宏觀空拍角度重新詮釋退潮後的沙紋與海藻脈絡，讓原本容易忽略的海岸細節變成抽象自然畫布。", "notes": "3 頁地景與紋理對照"}, {"code": "023", "title": "夜光苔蘚地圖", "author": "莊逸凡", "dept": "生態與創意設計班", "category": "自然", "tools": "Stable Diffusion / Illustrator", "pages": 2, "seed": 305, "style": "topo", "palette": ["#052e16", "#22c55e", "#84cc16", "#f7fee7"], "concept": "假想氣候潮濕化後的微型森林群落，發光苔蘚沿著地表水路延伸，像一張活著的生態導覽圖。", "notes": "植物發光色系分析"}, {"code": "024", "title": "赤道黃昏線", "author": "呂宛庭", "dept": "攝影與視覺藝術系", "category": "自然", "tools": "Adobe Firefly / Lightroom", "pages": 2, "seed": 306, "style": "waves", "palette": ["#2a0f18", "#be123c", "#fb923c", "#fef3c7"], "concept": "捕捉晝夜交界瞬間被拉長的地平線光暈，探討數位渲染是否能還原肉眼抬頭看晚霞時的短暫感動。", "notes": "晚霞漸層光譜紀錄"}, {"code": "025", "title": "風蝕沙丘樂章", "author": "江昀哲", "dept": "建築與空間設計系", "category": "自然", "tools": "Midjourney / Rhino", "pages": 3, "seed": 307, "style": "topo", "palette": ["#291a10", "#b45309", "#f59e0b", "#fde68a"], "concept": "沙漠稜線其實是風寫下的五線譜。以曲線參數思維引導圖像生成，強調稜角與陰影的節奏感。", "notes": "3 頁形態與光影拆解"}, {"code": "026", "title": "雨後蕨影", "author": "何依潔", "dept": "平面設計系", "category": "自然", "tools": "Midjourney / Photoshop", "pages": 2, "seed": 308, "style": "waves", "palette": ["#0f1c15", "#16a34a", "#bbf7d0", "#f8fafc"], "concept": "以接近黑白攝影的高反差構圖保留嫩綠微光，展現台灣山區潮濕午後獨有的植物張力與靜氣。", "notes": "植物微距與質感編排"}, {"code": "027", "title": "熔岩冷卻之詩", "author": "沈致遠", "dept": "陶瓷與玻璃藝術組", "category": "自然", "tools": "Flux / Photoshop", "pages": 2, "seed": 309, "style": "orbs", "palette": ["#18181b", "#dc2626", "#fb923c", "#71717a"], "concept": "從黑曜岩與流動岩漿的冷熱邊界出發，想像火山口冷卻過程中誕生的天然玻璃釉色與裂紋。", "notes": "材質轉譯概念冊"}, {"code": "028", "title": "白光折射實驗室", "author": "羅郁涵", "dept": "傳播藝術系", "category": "實驗", "tools": "Midjourney / Processing", "pages": 3, "seed": 401, "style": "prism", "palette": ["#09090b", "#e4e4e7", "#38bdf8", "#f472b6"], "concept": "直接呼應本次展覽核心意象：AI 是一束未經染色的白光，惟有穿過創作者獨特的經驗與美學稜鏡，才能折射出不同的色散光譜。", "notes": "展覽概念延伸 3 頁 PDF"}, {"code": "029", "title": "錯誤代碼 404 的詩", "author": "宋韋廷", "dept": "資訊傳播與設計系", "category": "實驗", "tools": "ComfyUI / p5.js", "pages": 2, "seed": 402, "style": "grid", "palette": ["#09090b", "#22c55e", "#f4f4f5", "#52525b"], "concept": "刻意將系統報錯訊息與失真訊號轉換為視覺網格，探索不完美、斷裂與雜訊如何成為當代數位美學的一部分。", "notes": "演算規則與視覺對照"}, {"code": "030", "title": "網格解構 01–08", "author": "戴語珊", "dept": "視覺傳達設計系", "category": "實驗", "tools": "Figma / Stable Diffusion", "pages": 2, "seed": 403, "style": "grid", "palette": ["#111111", "#f5f5f5", "#ef4444", "#a3a3a3"], "concept": "以瑞士平面設計的嚴謹網格作為起始約束，再逐層交給 AI 進行局部錯位與破壞，觀察秩序與隨機的拉鋸。", "notes": "排版實驗八變體選錄"}, {"code": "031", "title": "液態字體：呼吸", "author": "潘信宏", "dept": "字體與編排設計組", "category": "實驗", "tools": "Runway / Illustrator", "pages": 3, "seed": 404, "style": "orbit", "palette": ["#0a0a0a", "#d4d4d8", "#6366f1", "#22d3ee"], "concept": "把筆畫骨架解放出來，讓文字不再只是承載語意的工具，而是會隨環境溫度彎曲、反射的立體雕塑。", "notes": "3 頁動態字體靜幀集"}, {"code": "032", "title": "摩爾紋空間", "author": "梁芮儀", "dept": "建築與空間設計系", "category": "實驗", "tools": "Grasshopper / Midjourney", "pages": 2, "seed": 405, "style": "grid", "palette": ["#09090b", "#a1a1aa", "#ffffff", "#3f3f46"], "concept": "重疊兩組略微旋轉的極細線條產生視覺干涉，在完全靜止的平面 PDF 上營造出會隨視線微微晃動的深度錯覺。", "notes": "視覺錯覺與線距測試"}, {"code": "033", "title": "非歐幾里得走廊", "author": "鐘子謙", "dept": "數位媒體設計系", "category": "實驗", "tools": "ControlNet / Blender", "pages": 2, "seed": 406, "style": "arch", "palette": ["#0f172a", "#94a3b8", "#f8fafc", "#38bdf8"], "concept": "挑戰透視邏輯的不可能空間，借鏡版畫與極簡建築攝影語彙，建構一條沒有明確內外之分的無限長廊。", "notes": "不可能空間透視草圖"}, {"code": "034", "title": "噪音雕塑", "author": "盧采潔", "dept": "藝術與造形設計系", "category": "實驗", "tools": "Stable Diffusion / TouchDesigner", "pages": 3, "seed": 407, "style": "topo", "palette": ["#0a0a0a", "#e5e5e5", "#8b5cf6", "#06b6d4"], "concept": "將城市尖峰時段的環境分貝紀錄輸入演算程式，生成如大理石褶皺般凝固下來的聲音表面紋理。", "notes": "聲音視覺化完整紀錄"}, {"code": "035", "title": "黑白對位法", "author": "馮家瑋", "dept": "傳播藝術系", "category": "實驗", "tools": "Midjourney / InDesign", "pages": 2, "seed": 408, "style": "arch", "palette": ["#000000", "#333333", "#999999", "#ffffff"], "concept": "向黑白電影的蒙太奇剪輯致敬，嚴格限制畫面只用純黑、灰階與少量白框，考驗在極限色彩條件下的視覺張力。", "notes": "灰階比例與留白研究"}, {"code": "036", "title": "透明邊界", "author": "施品妍", "dept": "創意設計學士班", "category": "實驗", "tools": "Flux / Photoshop", "pages": 3, "seed": 409, "style": "orbs", "palette": ["#111827", "#f43f5e", "#38bdf8", "#f8fafc"], "concept": "疊加半透明壓克力般的幾何體，觀察冷暖光交會處產生的第三種色彩。提醒觀者：真正的創作始終發生在邊界碰撞的那一瞬間。", "notes": "3 頁壓克力材質折射集"}];

      function buildDefaultArtworks() {
        return RAW_SAMPLE_ARTWORKS.map((w, idx) => ({
          id: "sample-" + w.code,
          code: w.code,
          title: w.title,
          author: w.author,
          dept: w.dept,
          category: w.category,
          tools: w.tools,
          concept: w.concept,
          notes: w.notes,
          status: "published",
          order: idx + 1,
          isSample: true,
          seed: w.seed,
          style: w.style,
          palette: w.palette,
          pageCount: w.pages,
          coverDataUrl: "",
          pdfFileName: "",
          pdfSize: 0,
          createdAt: Date.now() - (RAW_SAMPLE_ARTWORKS.length - idx) * 60000
        }));
      }

      /* ===== Safe Helpers ===== */
      function escapeHtml(str) {
        return String(str ?? "")
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;")
          .replace(/'/g, "&#39;");
      }

      function showToast(msg, ms = 2600) {
        const el = document.getElementById("toast");
        el.textContent = msg;
        el.classList.add("show");
        clearTimeout(showToast._t);
        showToast._t = setTimeout(() => el.classList.remove("show"), ms);
      }

      function formatBytes(bytes) {
        if (!bytes) return "0 B";
        if (bytes < 1024) return bytes + " B";
        if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + " KB";
        return (bytes / (1024 * 1024)).toFixed(2) + " MB";
      }

      function mulberry32(a) {
        return function () {
          let t = (a += 0x6D2B79F5);
          t = Math.imul(t ^ (t >>> 15), t | 1);
          t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
          return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
        };
      }

      function hexToRgba(hex, alpha) {
        const clean = hex.replace("#", "");
        const n = parseInt(clean.length === 3 ? clean.split("").map(c => c + c).join("") : clean, 16);
        return `rgba(${(n >> 16) & 255}, ${(n >> 8) & 255}, ${n & 255}, ${alpha})`;
      }

      /* ===== IndexedDB Storage Layer ===== */
      const DB_NAME = "synapse_soul_exhibition_db";
      const DB_VERSION = 1;
      let dbInstance = null;

      function openDB() {
        if (dbInstance) return Promise.resolve(dbInstance);
        return new Promise((resolve, reject) => {
          if (!("indexedDB" in window)) {
            reject(new Error("No IndexedDB"));
            return;
          }
          const req = indexedDB.open(DB_NAME, DB_VERSION);
          req.onupgradeneeded = (e) => {
            const db = e.target.result;
            if (!db.objectStoreNames.contains("meta")) db.createObjectStore("meta");
            if (!db.objectStoreNames.contains("artworks")) db.createObjectStore("artworks", { keyPath: "id" });
            if (!db.objectStoreNames.contains("pdfFiles")) db.createObjectStore("pdfFiles");
          };
          req.onsuccess = () => {
            dbInstance = req.result;
            resolve(dbInstance);
          };
          req.onerror = () => reject(req.error);
        });
      }

      async function idbGet(storeName, key) {
        try {
          const db = await openDB();
          return await new Promise((resolve, reject) => {
            const tx = db.transaction(storeName, "readonly");
            const req = tx.objectStore(storeName).get(key);
            req.onsuccess = () => resolve(req.result);
            req.onerror = () => reject(req.error);
          });
        } catch { return undefined; }
      }

      async function idbPut(storeName, value, key) {
        try {
          const db = await openDB();
          return await new Promise((resolve, reject) => {
            const tx = db.transaction(storeName, "readwrite");
            const store = tx.objectStore(storeName);
            const req = key !== undefined ? store.put(value, key) : store.put(value);
            req.onsuccess = () => resolve(req.result);
            req.onerror = () => reject(req.error);
          });
        } catch {}
      }

      async function idbDelete(storeName, key) {
        try {
          const db = await openDB();
          return await new Promise((resolve, reject) => {
            const tx = db.transaction(storeName, "readwrite");
            const req = tx.objectStore(storeName).delete(key);
            req.onsuccess = () => resolve();
            req.onerror = () => reject(req.error);
          });
        } catch {}
      }

      async function idbGetAll(storeName) {
        try {
          const db = await openDB();
          return await new Promise((resolve, reject) => {
            const tx = db.transaction(storeName, "readonly");
            const req = tx.objectStore(storeName).getAll();
            req.onsuccess = () => resolve(req.result || []);
            req.onerror = () => reject(req.error);
          });
        } catch { return []; }
      }

      async function idbClear(storeName) {
        try {
          const db = await openDB();
          return await new Promise((resolve, reject) => {
            const tx = db.transaction(storeName, "readwrite");
            const req = tx.objectStore(storeName).clear();
            req.onsuccess = () => resolve();
            req.onerror = () => reject(req.error);
          });
        } catch {}
      }

      /* ===== App State ===== */
      let state = {
        siteInfo: { ...DEFAULT_SITE_INFO },
        categories: [...DEFAULT_CATEGORIES],
        heroPoster: DEFAULT_HERO_DATA_URI,
        artworks: [],
        activeCategory: "ALL",
        searchQuery: "",
        sortBy: "order"
      };

      const sampleThumbCache = new Map();
      const samplePdfCache = new Map(); // id -> { bytes: Uint8Array, blobUrl: string }
      const uploadedBlobUrls = new Map(); // id -> blobUrl

      /* ===== Configure PDF.js ===== */
      function ensurePdfJsWorker() {
        if (window.pdfjsLib && !ensurePdfJsWorker._done) {
          try {
            window.pdfjsLib.GlobalWorkerOptions.workerSrc =
              "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";
            ensurePdfJsWorker._done = true;
          } catch {}
        }
      }

      async function loadPdfDocument(uint8Bytes) {
        ensurePdfJsWorker();
        if (!window.pdfjsLib) throw new Error("PDFJS_UNAVAILABLE");
        const copy1 = uint8Bytes.slice();
        try {
          return await window.pdfjsLib.getDocument({ data: copy1 }).promise;
        } catch (err) {
          // Graceful fallback when browser blocks cross-origin worker on local file://
          const copy2 = uint8Bytes.slice();
          return await window.pdfjsLib.getDocument({ data: copy2, disableWorker: true }).promise;
        }
      }

      /* ===== Procedural Colorful Editorial Artworks (4:5 Canvas) ===== */
      function paintArtworkCanvas(artwork, width = 600, height = 750, variant = 0) {
        const canvas = document.createElement("canvas");
        canvas.width = width;
        canvas.height = height;
        const ctx = canvas.getContext("2d");
        const rng = mulberry32((artwork.seed || 77) * 97 + variant * 503);
        const pal = artwork.palette && artwork.palette.length >= 4
          ? artwork.palette
          : ["#111827", "#3b82f6", "#a855f7", "#f8fafc"];

        // Rich gradient backdrop
        const bgGrad = ctx.createLinearGradient(0, 0, width, height);
        bgGrad.addColorStop(0, pal[0]);
        bgGrad.addColorStop(0.55, pal[1]);
        bgGrad.addColorStop(1, pal[0]);
        ctx.fillStyle = bgGrad;
        ctx.fillRect(0, 0, width, height);

        const style = artwork.style || "orbs";

        if (style === "orbs") {
          for (let i = 0; i < 6; i++) {
            const x = width * (0.15 + rng() * 0.7);
            const y = height * (0.15 + rng() * 0.7);
            const r = width * (0.18 + rng() * 0.34);
            const g = ctx.createRadialGradient(x - r * 0.3, y - r * 0.3, r * 0.05, x, y, r);
            g.addColorStop(0, hexToRgba(pal[3], 0.9));
            g.addColorStop(0.45, hexToRgba(pal[2], 0.58));
            g.addColorStop(1, hexToRgba(pal[1], 0));
            ctx.fillStyle = g;
            ctx.beginPath();
            ctx.arc(x, y, r, 0, Math.PI * 2);
            ctx.fill();
          }
          // Metallic chrome rings
          ctx.lineWidth = Math.max(1.5, width * 0.004);
          for (let i = 0; i < 4; i++) {
            ctx.strokeStyle = hexToRgba(pal[3], 0.25 + rng() * 0.45);
            ctx.beginPath();
            ctx.ellipse(
              width * (0.45 + rng() * 0.1),
              height * (0.4 + rng() * 0.2),
              width * (0.2 + rng() * 0.32),
              height * (0.1 + rng() * 0.26),
              rng() * Math.PI, 0, Math.PI * 2
            );
            ctx.stroke();
          }
        } else if (style === "prism") {
          for (let i = 0; i < 9; i++) {
            ctx.save();
            ctx.translate(width * rng(), height * rng());
            ctx.rotate(rng() * Math.PI);
            const w = width * (0.25 + rng() * 0.5);
            const h = height * (0.22 + rng() * 0.48);
            const g = ctx.createLinearGradient(-w / 2, -h / 2, w / 2, h / 2);
            g.addColorStop(0, hexToRgba(pal[3], 0.35));
            g.addColorStop(0.5, hexToRgba(pal[2], 0.45));
            g.addColorStop(1, hexToRgba(pal[1], 0.08));
            ctx.fillStyle = g;
            ctx.beginPath();
            ctx.moveTo(0, -h / 2);
            ctx.lineTo(w / 2, h / 2);
            ctx.lineTo(-w / 2, h / 2);
            ctx.closePath();
            ctx.fill();
            ctx.strokeStyle = hexToRgba(pal[3], 0.35);
            ctx.lineWidth = 1.2;
            ctx.stroke();
            ctx.restore();
          }
        } else if (style === "waves") {
          for (let layer = 0; layer < 8; layer++) {
            const baseY = height * (0.2 + layer * 0.1);
            ctx.beginPath();
            ctx.moveTo(0, height);
            for (let x = 0; x <= width; x += width / 24) {
              const amp = height * (0.03 + rng() * 0.05);
              const freq = 0.008 + layer * 0.0018;
              const phase = rng() * Math.PI * 2;
              const y = baseY + Math.sin(x * freq + phase) * amp + Math.cos(x * freq * 0.5) * amp * 0.6;
              ctx.lineTo(x, y);
            }
            ctx.lineTo(width, height);
            ctx.closePath();
            ctx.fillStyle = hexToRgba(layer % 2 === 0 ? pal[2] : pal[3], 0.12 + layer * 0.075);
            ctx.fill();
          }
          // Glowing sun/moon disc
          const sx = width * (0.3 + rng() * 0.4);
          const sy = height * (0.2 + rng() * 0.25);
          const sr = width * 0.14;
          const sg = ctx.createRadialGradient(sx, sy, 2, sx, sy, sr * 1.8);
          sg.addColorStop(0, hexToRgba(pal[3], 0.95));
          sg.addColorStop(0.5, hexToRgba(pal[2], 0.45));
          sg.addColorStop(1, hexToRgba(pal[2], 0));
          ctx.fillStyle = sg;
          ctx.beginPath();
          ctx.arc(sx, sy, sr * 1.8, 0, Math.PI * 2);
          ctx.fill();
        } else if (style === "orbit") {
          const cx = width * 0.5;
          const cy = height * 0.48;
          const coreG = ctx.createRadialGradient(cx, cy, width * 0.02, cx, cy, width * 0.46);
          coreG.addColorStop(0, hexToRgba(pal[3], 0.92));
          coreG.addColorStop(0.35, hexToRgba(pal[2], 0.62));
          coreG.addColorStop(1, hexToRgba(pal[0], 0));
          ctx.fillStyle = coreG;
          ctx.fillRect(0, 0, width, height);
          for (let i = 0; i < 16; i++) {
            ctx.strokeStyle = hexToRgba(i % 3 === 0 ? pal[3] : pal[2], 0.18 + rng() * 0.52);
            ctx.lineWidth = 1 + rng() * 2.5;
            ctx.beginPath();
            ctx.arc(cx, cy, width * (0.1 + i * 0.026), rng() * Math.PI, rng() * Math.PI + Math.PI * 1.35);
            ctx.stroke();
          }
          for (let i = 0; i < 24; i++) {
            const ang = rng() * Math.PI * 2;
            const dist = width * (0.12 + rng() * 0.36);
            ctx.fillStyle = hexToRgba(pal[3], 0.7);
            ctx.beginPath();
            ctx.arc(cx + Math.cos(ang) * dist, cy + Math.sin(ang) * dist, 1.5 + rng() * 3.5, 0, Math.PI * 2);
            ctx.fill();
          }
        } else if (style === "portrait") {
          // Moody editorial studio rim lighting + minimalist abstract human silhouette
          const rimX = width * (rng() > 0.5 ? 0.28 : 0.72);
          const rimG = ctx.createRadialGradient(rimX, height * 0.34, width * 0.02, rimX, height * 0.42, width * 0.62);
          rimG.addColorStop(0, hexToRgba(pal[2], 0.85));
          rimG.addColorStop(0.45, hexToRgba(pal[3], 0.3));
          rimG.addColorStop(1, hexToRgba(pal[0], 0));
          ctx.fillStyle = rimG;
          ctx.fillRect(0, 0, width, height);

          // Layered silhouette plane
          ctx.fillStyle = hexToRgba(pal[0], 0.82);
          ctx.beginPath();
          ctx.arc(width * 0.5, height * 0.36, width * 0.175, 0, Math.PI * 2);
          ctx.fill();
          ctx.beginPath();
          ctx.ellipse(width * 0.5, height * 0.82, width * 0.34, height * 0.3, 0, Math.PI, Math.PI * 2);
          ctx.fill();

          // Offset translucent color echo
          ctx.fillStyle = hexToRgba(pal[3], 0.18);
          ctx.beginPath();
          ctx.arc(width * (0.5 + (rng() > 0.5 ? 0.05 : -0.05)), height * 0.36, width * 0.175, 0, Math.PI * 2);
          ctx.fill();

          // Soft light slit
          ctx.strokeStyle = hexToRgba(pal[3], 0.55);
          ctx.lineWidth = width * 0.008;
          ctx.beginPath();
          ctx.moveTo(width * 0.18, height * 0.12);
          ctx.lineTo(width * 0.82, height * 0.88);
          ctx.stroke();
        } else if (style === "arch") {
          // Brutalist architectural light corridors
          ctx.fillStyle = hexToRgba(pal[0], 0.85);
          ctx.fillRect(0, 0, width, height);
          const vpX = width * (0.4 + rng() * 0.2);
          const vpY = height * (0.35 + rng() * 0.22);
          const beam = ctx.createLinearGradient(vpX, vpY, width, height);
          beam.addColorStop(0, hexToRgba(pal[3], 0.92));
          beam.addColorStop(0.55, hexToRgba(pal[2], 0.42));
          beam.addColorStop(1, hexToRgba(pal[0], 0));
          ctx.fillStyle = beam;
          ctx.beginPath();
          ctx.moveTo(vpX, vpY);
          ctx.lineTo(width, height * 0.15);
          ctx.lineTo(width, height);
          ctx.lineTo(width * 0.25, height);
          ctx.closePath();
          ctx.fill();
          for (let i = 1; i <= 7; i++) {
            const s = i / 7;
            const x = vpX * (1 - s);
            const y = vpY * (1 - s);
            ctx.strokeStyle = hexToRgba(pal[3], 0.16 + s * 0.35);
            ctx.lineWidth = 1.4;
            ctx.strokeRect(x, y, width - x * 2, height - y * 2);
          }
        } else if (style === "topo") {
          // Organic contour lines
          ctx.lineWidth = Math.max(1.2, width * 0.003);
          for (let i = 0; i < 20; i++) {
            const r = width * (0.05 + i * 0.036);
            ctx.strokeStyle = hexToRgba(i % 4 === 0 ? pal[3] : pal[2], 0.22 + (i / 20) * 0.55);
            ctx.beginPath();
            for (let a = 0; a <= Math.PI * 2 + 0.1; a += 0.15) {
              const wobble = Math.sin(a * 3 + i * 0.4) * width * 0.03 + Math.cos(a * 5 - i * 0.2) * width * 0.015;
              const px = width * 0.5 + Math.cos(a) * (r + wobble);
              const py = height * 0.5 + Math.sin(a) * (r * 1.18 + wobble);
              if (a === 0) ctx.moveTo(px, py);
              else ctx.lineTo(px, py);
            }
            ctx.closePath();
            ctx.stroke();
          }
        } else if (style === "grid") {
          // Swiss modernist / Moiré interference lines
          const cols = 6;
          const rows = 8;
          const cw = width / cols;
          const ch = height / rows;
          for (let r = 0; r < rows; r++) {
            for (let c = 0; c < cols; c++) {
              if (rng() > 0.62) {
                ctx.fillStyle = hexToRgba(pal[Math.floor(rng() * 3) + 1], 0.3 + rng() * 0.55);
                ctx.fillRect(c * cw + 2, r * ch + 2, cw - 4, ch - 4);
              }
            }
          }
          ctx.strokeStyle = hexToRgba(pal[3], 0.32);
          ctx.lineWidth = 1;
          for (let i = -10; i < 30; i++) {
            ctx.beginPath();
            ctx.moveTo(i * width * 0.04, 0);
            ctx.lineTo(i * width * 0.04 + width * 0.2, height);
            ctx.stroke();
          }
        }

        // Subtle editorial vignette + top/bottom fine frame
        const vig = ctx.createRadialGradient(width / 2, height / 2, width * 0.25, width / 2, height / 2, height * 0.72);
        vig.addColorStop(0, "rgba(0,0,0,0)");
        vig.addColorStop(1, "rgba(0,0,0,0.42)");
        ctx.fillStyle = vig;
        ctx.fillRect(0, 0, width, height);

        if (variant > 0) {
          ctx.strokeStyle = "rgba(255,255,255,0.45)";
          ctx.lineWidth = 1.5;
          ctx.strokeRect(width * 0.06, height * 0.05, width * 0.88, height * 0.9);
        }

        return canvas;
      }

      function paintSampleInfoPage(artwork, width = 800, height = 1000) {
        const canvas = document.createElement("canvas");
        canvas.width = width;
        canvas.height = height;
        const ctx = canvas.getContext("2d");

        ctx.fillStyle = "#F4F5F7";
        ctx.fillRect(0, 0, width, height);

        // Editorial dark header band
        ctx.fillStyle = "#090909";
        ctx.fillRect(0, 0, width, 130);
        ctx.fillStyle = "#BBBBBB";
        ctx.font = '600 18px "Helvetica Neue", Arial, "Noto Sans TC", sans-serif';
        ctx.fillText("SYNAPSE & SOUL  /  2026.12.28 — 2027.01.08", 56, 56);
        ctx.fillStyle = "#FFFFFF";
        ctx.font = '700 22px "Helvetica Neue", Arial, "Noto Sans TC", sans-serif';
        ctx.fillText(`NO.${artwork.code}  ·  ${artwork.category}`, 56, 94);

        // Title & author
        ctx.fillStyle = "#090909";
        ctx.font = '900 44px "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif';
        ctx.fillText(artwork.title, 56, 224);

        ctx.fillStyle = "#444444";
        ctx.font = '500 24px "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif';
        const authorLine = artwork.dept ? `${artwork.author}  ｜  ${artwork.dept}` : artwork.author;
        ctx.fillText(authorLine, 56, 272);

        // Hairline divider
        ctx.strokeStyle = "#111111";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.moveTo(56, 306);
        ctx.lineTo(width - 56, 306);
        ctx.stroke();

        // Concept section
        ctx.fillStyle = "#666666";
        ctx.font = '700 16px "Helvetica Neue", Arial, "Noto Sans TC", sans-serif';
        ctx.fillText("CREATIVE CONCEPT  /  創作理念", 56, 356);

        ctx.fillStyle = "#1F2937";
        ctx.font = '400 24px "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif';
        const text = artwork.concept || "";
        const maxWidth = width - 112;
        let line = "";
        let y = 408;
        for (const ch of text) {
          if (ch === "\n") {
            ctx.fillText(line, 56, y);
            line = "";
            y += 42;
            continue;
          }
          const test = line + ch;
          if (ctx.measureText(test).width > maxWidth) {
            ctx.fillText(line, 56, y);
            line = ch;
            y += 42;
          } else {
            line = test;
          }
        }
        if (line) {
          ctx.fillText(line, 56, y);
          y += 42;
        }

        // Metadata box
        const boxY = Math.max(y + 52, 650);
        ctx.fillStyle = "#FFFFFF";
        ctx.fillRect(56, boxY, width - 112, 180);
        ctx.strokeStyle = "#D4D7DC";
        ctx.lineWidth = 1.5;
        ctx.strokeRect(56, boxY, width - 112, 180);

        ctx.fillStyle = "#666666";
        ctx.font = '700 15px "Helvetica Neue", Arial, "Noto Sans TC", sans-serif';
        ctx.fillText("AI TOOLS / 使用工具", 84, boxY + 48);
        ctx.fillStyle = "#111111";
        ctx.font = '500 22px "Helvetica Neue", Arial, "Noto Sans TC", sans-serif';
        ctx.fillText(artwork.tools || "—", 84, boxY + 86);

        ctx.fillStyle = "#666666";
        ctx.font = '700 15px "Helvetica Neue", Arial, "Noto Sans TC", sans-serif';
        ctx.fillText("EDITION NOTES / 補充資訊", 84, boxY + 130);
        ctx.fillStyle = "#111111";
        ctx.font = '400 20px "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif';
        ctx.fillText(artwork.notes || "數位藝術展覽作品冊", 84, boxY + 162);

        // Mini color palette swatches
        const pal = artwork.palette || ["#111", "#444", "#888", "#eee"];
        pal.forEach((hex, idx) => {
          ctx.fillStyle = hex;
          ctx.fillRect(56 + idx * 70, 882, 58, 34);
          ctx.strokeStyle = "#ccc";
          ctx.strokeRect(56 + idx * 70, 882, 58, 34);
        });

        ctx.fillStyle = "#777777";
        ctx.font = '400 15px "Helvetica Neue", Arial, "Noto Sans TC", sans-serif';
        ctx.fillText("PAGE 02  ·  EXHIBITION ARCHIVE  ·  作品著作權歸原創作者所有", 56, 956);

        return canvas;
      }

      /* ===== Pure JS Valid Multi-Page PDF 1.4 Builder ===== */
      function canvasToJpegBytes(canvas, quality = 0.86) {
        const dataUrl = canvas.toDataURL("image/jpeg", quality);
        const b64 = dataUrl.split(",")[1];
        const bin = atob(b64);
        const out = new Uint8Array(bin.length);
        for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
        return out;
      }

      function buildPdfFromCanvases(canvases) {
        const enc = new TextEncoder();
        const chunks = [];
        let offset = 0;
        const pushStr = (s) => {
          const b = enc.encode(s);
          chunks.push(b);
          offset += b.length;
        };
        const pushBytes = (b) => {
          chunks.push(b);
          offset += b.length;
        };

        const W = 595; // 4:5 editorial plate ratio
        const H = 744;
        const pageCount = canvases.length;
        const totalObjs = 2 + pageCount * 3; // Catalog(1), Pages(2), per page: Page, Image, Content
        const offsets = new Array(totalObjs + 1).fill(0);

        pushStr("%PDF-1.4\n");
        pushBytes(new Uint8Array([0x25, 0xE2, 0xE3, 0xCF, 0xD3, 0x0A]));

        offsets[1] = offset;
        pushStr("1 0 obj\n<< /Type /Catalog /Pages 2 0 R >>\nendobj\n");

        const kids = canvases.map((_, i) => `${3 + i * 3} 0 R`).join(" ");
        offsets[2] = offset;
        pushStr(`2 0 obj\n<< /Type /Pages /Kids [ ${kids} ] /Count ${pageCount} >>\nendobj\n`);

        canvases.forEach((canvas, i) => {
          const pageObj = 3 + i * 3;
          const imgObj = pageObj + 1;
          const contentObj = pageObj + 2;
          const jpegBytes = canvasToJpegBytes(canvas, 0.86);

          offsets[pageObj] = offset;
          pushStr(
            `${pageObj} 0 obj\n` +
            `<< /Type /Page /Parent 2 0 R /MediaBox [0 0 ${W} ${H}] ` +
            `/Resources << /XObject << /Im1 ${imgObj} 0 R >> >> /Contents ${contentObj} 0 R >>\n` +
            `endobj\n`
          );

          offsets[imgObj] = offset;
          pushStr(
            `${imgObj} 0 obj\n` +
            `<< /Type /XObject /Subtype /Image /Width ${canvas.width} /Height ${canvas.height} ` +
            `/ColorSpace /DeviceRGB /BitsPerComponent 8 /Filter /DCTDecode /Length ${jpegBytes.length} >>\nstream\n`
          );
          pushBytes(jpegBytes);
          pushStr("\nendstream\nendobj\n");

          const cmd = `q\n${W} 0 0 ${H} 0 0 cm\n/Im1 Do\nQ\n`;
          offsets[contentObj] = offset;
          pushStr(
            `${contentObj} 0 obj\n<< /Length ${cmd.length} >>\nstream\n${cmd}endstream\nendobj\n`
          );
        });

        const xrefOffset = offset;
        pushStr(`xref\n0 ${totalObjs + 1}\n`);
        pushStr("0000000000 65535 f \n");
        for (let i = 1; i <= totalObjs; i++) {
          pushStr(String(offsets[i]).padStart(10, "0") + " 00000 n \n");
        }
        pushStr(`trailer\n<< /Size ${totalObjs + 1} /Root 1 0 R >>\nstartxref\n${xrefOffset}\n%%EOF\n`);

        const result = new Uint8Array(offset);
        let pos = 0;
        for (const c of chunks) {
          result.set(c, pos);
          pos += c.length;
        }
        return result;
      }

      function getSampleThumb(artwork) {
        if (artwork.coverDataUrl) return artwork.coverDataUrl;
        const key = artwork.id + "|" + (artwork.seed || 1) + "|" + (artwork.style || "");
        if (!sampleThumbCache.has(key)) {
          const cv = paintArtworkCanvas(artwork, 480, 600, 0);
          sampleThumbCache.set(key, cv.toDataURL("image/jpeg", 0.84));
        }
        return sampleThumbCache.get(key);
      }

      async function getArtworkPdfData(artwork) {
        // Real uploaded PDF stored in IndexedDB
        const storedBlob = await idbGet("pdfFiles", artwork.id);
        if (storedBlob) {
          let bytes;
          if (storedBlob instanceof Uint8Array) bytes = storedBlob;
          else if (storedBlob instanceof ArrayBuffer) bytes = new Uint8Array(storedBlob);
          else if (storedBlob.arrayBuffer) bytes = new Uint8Array(await storedBlob.arrayBuffer());
          if (bytes) {
            if (!uploadedBlobUrls.has(artwork.id)) {
              const b = new Blob([bytes], { type: "application/pdf" });
              uploadedBlobUrls.set(artwork.id, URL.createObjectURL(b));
            }
            return { bytes, blobUrl: uploadedBlobUrls.get(artwork.id) };
          }
        }

        // Built-in sample artwork -> lazily build real multi-page PDF 1.4
        if (samplePdfCache.has(artwork.id)) {
          return samplePdfCache.get(artwork.id);
        }
        const pages = [
          paintArtworkCanvas(artwork, 800, 1000, 0),
          paintSampleInfoPage(artwork, 800, 1000)
        ];
        if ((artwork.pageCount || 2) >= 3) {
          const p3 = paintArtworkCanvas(artwork, 800, 1000, 1);
          const ctx3 = p3.getContext("2d");
          ctx3.fillStyle = "rgba(9,9,9,0.72)";
          ctx3.fillRect(48, 860, 704, 82);
          ctx3.fillStyle = "#fff";
          ctx3.font = '700 20px "Helvetica Neue", Arial, "Noto Sans TC", sans-serif';
          ctx3.fillText(`PAGE 03  ·  VISUAL VARIATION / 風格延伸研究`, 74, 898);
          ctx3.fillStyle = "#cccccc";
          ctx3.font = '400 16px "Noto Sans TC", sans-serif';
          ctx3.fillText(`${artwork.title}  —  ${artwork.author}`, 74, 926);
          pages.push(p3);
        }
        const bytes = buildPdfFromCanvases(pages);
        const blobUrl = URL.createObjectURL(new Blob([bytes], { type: "application/pdf" }));
        const entry = { bytes, blobUrl };
        samplePdfCache.set(artwork.id, entry);
        return entry;
      }

      /* ===== Render Public Site ===== */
      function renderSiteInfo() {
        const s = state.siteInfo;
        document.title = `${s.title}｜${s.subtitle}`;
        document.getElementById("nav-brand").textContent = s.title;
        document.getElementById("hero-eyebrow").textContent = s.eyebrow;
        document.getElementById("hero-title").textContent = s.title;
        document.getElementById("hero-subtitle").textContent = s.subtitle;
        document.getElementById("hero-en-sub").textContent = s.enSub;
        document.getElementById("hero-date-line").textContent = "DATE : " + s.date;
        document.getElementById("hero-venue-line").textContent = "VENUE : " + s.venue;
        document.getElementById("hero-poster-img").src = state.heroPoster || DEFAULT_HERO_DATA_URI;

        document.getElementById("intro-heading").textContent = s.introHeading;
        document.getElementById("intro-text").textContent = s.introText;
        document.getElementById("about-title-zh").textContent = s.aboutZh;
        document.getElementById("about-title-en").textContent = s.aboutEn;
        document.getElementById("about-body").textContent = s.aboutBody;

        document.getElementById("footer-brand").textContent = s.title;
        document.getElementById("footer-sub").innerHTML = `${escapeHtml(s.subtitle)}<br>${escapeHtml(s.enSub)}`;
        document.getElementById("footer-copyright").textContent = s.copyright;

        const rows = [
          ["展覽日期", s.date],
          ["展覽地點", s.venue],
          ["主辦單位", s.organizer]
        ];
        if (s.coorganizer && s.coorganizer.trim()) rows.push(["協辦單位", s.coorganizer.trim()]);
        if (s.advisor && s.advisor.trim()) rows.push(["指導老師", s.advisor.trim()]);

        document.getElementById("footer-info-list").innerHTML = rows
          .map(([label, val]) => `<div><strong>${escapeHtml(label)}</strong>${escapeHtml(val)}</div>`)
          .join("");
      }

      function getPublishedArtworks() {
        return state.artworks.filter(w => w.status !== "hidden");
      }

      function getFilteredArtworks() {
        const q = state.searchQuery.trim().toLowerCase();
        let list = getPublishedArtworks();
        if (state.activeCategory !== "ALL") {
          list = list.filter(w => w.category === state.activeCategory);
        }
        if (q) {
          list = list.filter(w =>
            [w.code, w.title, w.author, w.dept, w.category, w.tools, w.concept]
              .join(" ")
              .toLowerCase()
              .includes(q)
          );
        }
        if (state.sortBy === "newest") {
          list = [...list].sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
        } else if (state.sortBy === "title") {
          list = [...list].sort((a, b) => a.title.localeCompare(b.title, "zh-Hant"));
        } else {
          list = [...list].sort((a, b) => (a.order || 999) - (b.order || 999));
        }
        return list;
      }

      function renderFilters() {
        const bar = document.getElementById("filter-bar");
        const published = getPublishedArtworks();
        const items = [{ key: "ALL", label: `全部作品 (${published.length})` }];
        state.categories.forEach(cat => {
          const count = published.filter(w => w.category === cat).length;
          items.push({ key: cat, label: `${cat} (${count})` });
        });
        bar.innerHTML = items.map(it =>
          `<button type="button" class="filter-btn ${state.activeCategory === it.key ? "active" : ""}" data-cat="${escapeHtml(it.key)}">${escapeHtml(it.label)}</button>`
        ).join("");

        bar.querySelectorAll(".filter-btn").forEach(btn => {
          btn.addEventListener("click", () => {
            state.activeCategory = btn.dataset.cat;
            renderFilters();
            renderGallery();
          });
        });
      }

      function renderHeroAndIntroStats() {
        const pub = getPublishedArtworks();
        document.getElementById("hero-count-pill").textContent = `${pub.length} PDF ARTWORKS`;
        document.getElementById("stat-works").textContent = String(pub.length);
        document.getElementById("stat-cats").textContent = String(state.categories.length);

        const feat = pub[0];
        const card = document.getElementById("intro-feature-card");
        if (feat) {
          card.style.display = "block";
          const img = document.getElementById("intro-feature-img");
          img.src = feat.coverDataUrl || getSampleThumb(feat);
          document.getElementById("intro-feature-title").textContent = feat.title;
          document.getElementById("intro-feature-sub").textContent = `FEATURED WORK · NO.${feat.code} · ${feat.author}`;
          card.onclick = () => openReader(feat.id);
          card.onkeydown = (e) => { if (e.key === "Enter" || e.key === " ") { e.preventDefault(); openReader(feat.id); } };
        } else {
          card.style.display = "none";
        }
      }

      function renderGallery() {
        const grid = document.getElementById("gallery-grid");
        const pubTotal = getPublishedArtworks().length;
        const list = getFilteredArtworks();
        document.getElementById("gallery-count").textContent = `顯示 ${list.length} / ${pubTotal} 件展出作品`;

        if (list.length === 0) {
          grid.innerHTML = `<div class="empty-state"><p>找不到符合條件的作品，試試清除搜尋關鍵字或切換分類。</p><button type="button" class="btn dark" id="clear-filter-btn">顯示全部作品</button></div>`;
          const clr = document.getElementById("clear-filter-btn");
          if (clr) clr.onclick = () => {
            state.activeCategory = "ALL";
            state.searchQuery = "";
            document.getElementById("search-input").value = "";
            renderFilters();
            renderGallery();
          };
          return;
        }

        grid.innerHTML = list.map(w => {
          const thumbSrc = w.coverDataUrl || (w.isSample ? getSampleThumb(w) : "");
          const pagesLabel = w.pageCount ? `PDF · ${w.pageCount}P` : "PDF";
          return `
            <article class="art-card" data-id="${escapeHtml(w.id)}" tabindex="0" role="button" aria-label="開啟作品：${escapeHtml(w.title)}">
              <div class="art-thumb-wrap">
                ${thumbSrc
                  ? `<img class="art-thumb-img" src="${thumbSrc}" alt="${escapeHtml(w.title)}" loading="lazy">`
                  : `<div class="art-thumb-placeholder"><strong>PDF ARCHIVE</strong><span style="margin-top:6px;">${escapeHtml(w.title)}</span></div>`
                }
                <span class="art-pdf-badge">${escapeHtml(pagesLabel)}</span>
                <div class="art-hover-cue">點擊翻閱 PDF 作品 →</div>
              </div>
              <div class="art-meta-top">
                <span>NO.${escapeHtml(w.code)}</span>
                <span class="art-cat-tag">${escapeHtml(w.category)}</span>
              </div>
              <h3 class="art-title">${escapeHtml(w.title)}</h3>
              <p class="art-author">${escapeHtml(w.author)}</p>
            </article>
          `;
        }).join("");

        grid.querySelectorAll(".art-card").forEach(card => {
          const id = card.dataset.id;
          card.addEventListener("click", () => openReader(id));
          card.addEventListener("keydown", (e) => {
            if (e.key === "Enter" || e.key === " ") {
              e.preventDefault();
              openReader(id);
            }
          });
        });
      }

      function renderAllPublic() {
        renderSiteInfo();
        renderHeroAndIntroStats();
        renderFilters();
        renderGallery();
      }

      /* ===== PDF.js Embedded Reader ===== */
      let readerState = {
        artworkId: null,
        pdfDoc: null,
        blobUrl: null,
        pageNum: 1,
        pageCount: 1,
        scale: 1,
        fitMode: true,
        renderTask: null,
        sessionId: 0
      };

      const readerBackdrop = document.getElementById("reader-backdrop");
      const pdfCanvas = document.getElementById("pdf-render-canvas");
      const pdfMsg = document.getElementById("reader-message");
      const canvasWrap = document.getElementById("reader-canvas-wrap");

      function updateReaderToolbar() {
        document.getElementById("pdf-page-input").value = readerState.pageNum;
        document.getElementById("pdf-page-input").max = readerState.pageCount;
        document.getElementById("pdf-page-total").textContent = `/ ${readerState.pageCount}`;
        document.getElementById("pdf-prev-btn").disabled = readerState.pageNum <= 1 || !readerState.pdfDoc;
        document.getElementById("pdf-next-btn").disabled = readerState.pageNum >= readerState.pageCount || !readerState.pdfDoc;
        document.getElementById("pdf-zoom-label").textContent = Math.round(readerState.scale * 100) + "%";
        document.getElementById("pdf-newtab-btn").disabled = !readerState.blobUrl;
      }

      async function renderPdfPage(num) {
        const doc = readerState.pdfDoc;
        const sid = readerState.sessionId;
        if (!doc) return;
        const clamped = Math.max(1, Math.min(doc.numPages, num));
        readerState.pageNum = clamped;

        if (readerState.renderTask) {
          try { readerState.renderTask.cancel(); } catch {}
          readerState.renderTask = null;
        }

        const page = await doc.getPage(clamped);
        if (sid !== readerState.sessionId) return;

        if (readerState.fitMode) {
          const vpBase = page.getViewport({ scale: 1 });
          const availW = Math.max(260, canvasWrap.clientWidth - 48);
          const availH = Math.max(300, canvasWrap.clientHeight - 48);
          const scaleW = availW / vpBase.width;
          const scaleH = availH / vpBase.height;
          readerState.scale = Math.max(0.45, Math.min(1.8, Math.min(scaleW, scaleH)));
        }

        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        const viewport = page.getViewport({ scale: readerState.scale });
        pdfCanvas.width = Math.floor(viewport.width * dpr);
        pdfCanvas.height = Math.floor(viewport.height * dpr);
        pdfCanvas.style.width = Math.floor(viewport.width) + "px";
        pdfCanvas.style.height = Math.floor(viewport.height) + "px";

        const ctx = pdfCanvas.getContext("2d");
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        pdfCanvas.style.display = "block";
        pdfMsg.style.display = "none";

        const task = page.render({ canvasContext: ctx, viewport });
        readerState.renderTask = task;
        updateReaderToolbar();
        try {
          await task.promise;
        } catch (err) {
          if (err && err.name === "RenderingCancelledException") return;
          throw err;
        } finally {
          if (readerState.renderTask === task) readerState.renderTask = null;
        }
      }

      async function openReader(artworkId) {
        const artwork = state.artworks.find(w => w.id === artworkId);
        if (!artwork) return;

        const sid = ++readerState.sessionId;
        readerState.artworkId = artworkId;
        readerState.pdfDoc = null;
        readerState.blobUrl = null;
        readerState.pageNum = 1;
        readerState.pageCount = artwork.pageCount || 1;
        readerState.fitMode = true;
        readerState.scale = 1;

        document.getElementById("reader-work-code").textContent = `NO.${artwork.code}`;
        document.getElementById("reader-work-title").textContent = artwork.title;
        document.getElementById("reader-work-author").textContent = artwork.dept
          ? `${artwork.author}｜${artwork.dept}`
          : artwork.author;
        document.getElementById("reader-work-cat").textContent = artwork.category;
        document.getElementById("reader-work-pages").textContent = `${artwork.pageCount || 1} 頁 PDF`;
        document.getElementById("reader-work-concept").textContent = artwork.concept || "—";

        const toolsBlock = document.getElementById("reader-tools-block");
        if (artwork.tools && artwork.tools.trim()) {
          toolsBlock.style.display = "block";
          document.getElementById("reader-work-tools").textContent = artwork.tools;
        } else {
          toolsBlock.style.display = "none";
        }
        const notesBlock = document.getElementById("reader-notes-block");
        if (artwork.notes && artwork.notes.trim()) {
          notesBlock.style.display = "block";
          document.getElementById("reader-work-notes").textContent = artwork.notes;
        } else {
          notesBlock.style.display = "none";
        }

        pdfCanvas.style.display = "none";
        pdfMsg.style.display = "block";
        pdfMsg.innerHTML = `<strong>正在載入 PDF 作品…</strong>請稍候片刻。`;
        readerBackdrop.classList.add("open");
        document.body.style.overflow = "hidden";
        updateReaderToolbar();

        try {
          const { bytes, blobUrl } = await getArtworkPdfData(artwork);
          if (sid !== readerState.sessionId) return;
          readerState.blobUrl = blobUrl;

          const doc = await loadPdfDocument(bytes);
          if (sid !== readerState.sessionId) return;
          readerState.pdfDoc = doc;
          readerState.pageCount = doc.numPages;
          document.getElementById("reader-work-pages").textContent = `${doc.numPages} 頁 PDF`;
          await renderPdfPage(1);
        } catch (err) {
          if (sid !== readerState.sessionId) return;
          pdfCanvas.style.display = "none";
          pdfMsg.style.display = "block";
          pdfMsg.innerHTML =
            `<strong>無法連線載入 PDF.js 引擎</strong>` +
            `請確認網路連線，或點擊右上角「在新分頁開啟 ↗」使用瀏覽器內建閱讀器直接檢視完整 PDF 檔案。`;
          updateReaderToolbar();
        }
      }

      function closeReader() {
        readerState.sessionId++;
        if (readerState.renderTask) {
          try { readerState.renderTask.cancel(); } catch {}
          readerState.renderTask = null;
        }
        readerBackdrop.classList.remove("open");
        document.body.style.overflow = "";
      }

      function navigateReaderWork(delta) {
        const list = getFilteredArtworks();
        const pool = list.length ? list : getPublishedArtworks();
        const idx = pool.findIndex(w => w.id === readerState.artworkId);
        if (idx === -1 || pool.length <= 1) return;
        const nextIdx = (idx + delta + pool.length) % pool.length;
        openReader(pool[nextIdx].id);
      }

      document.getElementById("reader-close-btn").onclick = closeReader;
      readerBackdrop.addEventListener("click", (e) => { if (e.target === readerBackdrop) closeReader(); });
      document.getElementById("pdf-prev-btn").onclick = () => renderPdfPage(readerState.pageNum - 1);
      document.getElementById("pdf-next-btn").onclick = () => renderPdfPage(readerState.pageNum + 1);
      document.getElementById("pdf-page-input").onchange = (e) => renderPdfPage(parseInt(e.target.value, 10) || 1);
      document.getElementById("pdf-zoom-in-btn").onclick = () => {
        readerState.fitMode = false;
        readerState.scale = Math.min(3, readerState.scale + 0.2);
        renderPdfPage(readerState.pageNum);
      };
      document.getElementById("pdf-zoom-out-btn").onclick = () => {
        readerState.fitMode = false;
        readerState.scale = Math.max(0.4, readerState.scale - 0.2);
        renderPdfPage(readerState.pageNum);
      };
      document.getElementById("pdf-fit-btn").onclick = () => {
        readerState.fitMode = true;
        renderPdfPage(readerState.pageNum);
      };
      document.getElementById("pdf-newtab-btn").onclick = () => {
        if (readerState.blobUrl) window.open(readerState.blobUrl, "_blank", "noopener");
      };
      document.getElementById("reader-prev-work").onclick = () => navigateReaderWork(-1);
      document.getElementById("reader-next-work").onclick = () => navigateReaderWork(1);

      /* ===== QR Code Modal ===== */
      const qrBackdrop = document.getElementById("qr-backdrop");
      function getDefaultQrUrl() {
        if (state.siteInfo.qrUrl && state.siteInfo.qrUrl.trim()) return state.siteInfo.qrUrl.trim();
        if (location.protocol.startsWith("http")) return location.href.split("#")[0];
        return "https://synapse-and-soul.netlify.app";
      }
      function renderQr(url) {
        const box = document.getElementById("qr-box");
        box.innerHTML = "";
        if (window.QRCode) {
          new window.QRCode(box, {
            text: url,
            width: 180,
            height: 180,
            colorDark: "#090909",
            colorLight: "#ffffff",
            correctLevel: window.QRCode.CorrectLevel.M
          });
        } else {
          box.innerHTML = `<div style="padding:12px;line-height:1.6;">無法連線載入 QR 產生器<br><small style="word-break:break-all;color:#555;">${escapeHtml(url)}</small></div>`;
        }
      }
      function openQr() {
        const url = getDefaultQrUrl();
        document.getElementById("qr-url-input").value = url;
        qrBackdrop.classList.add("open");
        document.body.style.overflow = "hidden";
        renderQr(url);
      }
      function closeQr() {
        qrBackdrop.classList.remove("open");
        document.body.style.overflow = "";
      }
      document.getElementById("open-qr-btn").onclick = openQr;
      document.getElementById("footer-qr-btn").onclick = openQr;
      document.getElementById("qr-close-btn").onclick = closeQr;
      qrBackdrop.addEventListener("click", (e) => { if (e.target === qrBackdrop) closeQr(); });
      document.getElementById("qr-apply-btn").onclick = async () => {
        const url = document.getElementById("qr-url-input").value.trim();
        if (!/^https?:\/\//i.test(url)) {
          showToast("請輸入以 http:// 或 https:// 開頭的公開網址");
          return;
        }
        state.siteInfo.qrUrl = url;
        await idbPut("meta", state.siteInfo, "siteInfo");
        renderQr(url);
        showToast("已更新 QR Code 網址");
      };
      document.getElementById("qr-copy-btn").onclick = async () => {
        const url = document.getElementById("qr-url-input").value.trim();
        try {
          await navigator.clipboard.writeText(url);
          showToast("網址已複製到剪貼簿");
        } catch {
          showToast("請手動選取網址複製");
        }
      };

      /* ===== Admin CMS ===== */
      const adminBackdrop = document.getElementById("admin-backdrop");
      let pendingPdfFile = null; // { bytes: Uint8Array, name, size, pageCount, autoCoverUrl }
      let pendingPdfRemoved = false;
      let pendingCoverDataUrl = null;
      let pendingCoverCleared = false;

      function openAdmin() {
        adminBackdrop.classList.add("open");
        document.body.style.overflow = "hidden";
        refreshAdminAll();
      }
      function closeAdmin() {
        adminBackdrop.classList.remove("open");
        document.body.style.overflow = "";
      }
      document.getElementById("open-admin-btn").onclick = openAdmin;
      document.getElementById("footer-admin-btn").onclick = openAdmin;
      document.getElementById("admin-close-btn").onclick = closeAdmin;
      adminBackdrop.addEventListener("click", (e) => { if (e.target === adminBackdrop) closeAdmin(); });

      document.querySelectorAll(".admin-tab").forEach(tab => {
        tab.addEventListener("click", () => {
          document.querySelectorAll(".admin-tab").forEach(t => t.classList.remove("active"));
          document.querySelectorAll(".admin-panel").forEach(p => p.classList.remove("active"));
          tab.classList.add("active");
          document.getElementById("tab-" + tab.dataset.tab).classList.add("active");
        });
      });

      function populateCategorySelect() {
        const sel = document.getElementById("wf-category");
        sel.innerHTML = state.categories
          .map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`)
          .join("");
      }

      async function updateStorageBadge() {
        const uploadedCount = state.artworks.filter(w => !w.isSample || w.pdfFileName).length;
        document.getElementById("storage-badge").textContent =
          `共 ${state.artworks.length} 件作品（自訂 PDF：${uploadedCount}）`;
      }

      function renderAdminWorksTable() {
        const sorted = [...state.artworks].sort((a, b) => (a.order || 999) - (b.order || 999));
        document.getElementById("admin-works-count").textContent = `共 ${sorted.length} 件作品`;
        const tbody = document.getElementById("admin-works-tbody");
        tbody.innerHTML = sorted.map((w, idx) => {
          const thumb = w.coverDataUrl || (w.isSample ? getSampleThumb(w) : "");
          const fileInfo = w.pdfFileName ? `自訂 ${w.pageCount || "?"}P` : `範例 ${w.pageCount || 2}P`;
          return `
            <tr>
              <td>${thumb ? `<img class="admin-mini-thumb" src="${thumb}" alt="">` : `<div class="admin-mini-thumb"></div>`}</td>
              <td>${escapeHtml(w.code)}</td>
              <td><strong>${escapeHtml(w.title)}</strong></td>
              <td>${escapeHtml(w.author)}</td>
              <td>${escapeHtml(w.category)}</td>
              <td>${escapeHtml(fileInfo)}</td>
              <td><span class="status-pill ${w.status !== "hidden" ? "published" : ""}">${w.status !== "hidden" ? "展出中" : "隱藏"}</span></td>
              <td>
                <button type="button" class="btn sm" data-act="up" data-id="${escapeHtml(w.id)}" ${idx === 0 ? "disabled" : ""}>↑</button>
                <button type="button" class="btn sm" data-act="down" data-id="${escapeHtml(w.id)}" ${idx === sorted.length - 1 ? "disabled" : ""}>↓</button>
                <button type="button" class="btn sm" data-act="edit" data-id="${escapeHtml(w.id)}">編輯</button>
                <button type="button" class="btn sm danger" data-act="del" data-id="${escapeHtml(w.id)}">刪除</button>
              </td>
            </tr>
          `;
        }).join("");

        tbody.querySelectorAll("button[data-act]").forEach(btn => {
          const { act, id } = btn.dataset;
          btn.onclick = async () => {
            if (act === "edit") openWorkForm(id);
            else if (act === "del") await deleteWork(id);
            else if (act === "up" || act === "down") await moveWork(id, act === "up" ? -1 : 1);
          };
        });
      }

      function renderAdminCategories() {
        const list = document.getElementById("admin-cat-list");
        list.innerHTML = state.categories.map(cat => {
          const count = state.artworks.filter(w => w.category === cat).length;
          return `
            <div class="cat-row">
              <div><strong>${escapeHtml(cat)}</strong> <span style="font-size:12px;color:#666;margin-left:8px;">${count} 件作品</span></div>
              <div style="display:flex;gap:8px;">
                <button type="button" class="btn sm" data-rename="${escapeHtml(cat)}">重新命名</button>
                <button type="button" class="btn sm danger" data-delcat="${escapeHtml(cat)}" ${state.categories.length <= 1 ? "disabled" : ""}>刪除</button>
              </div>
            </div>
          `;
        }).join("");

        list.querySelectorAll("button[data-rename]").forEach(btn => {
          btn.onclick = async () => {
            const oldName = btn.dataset.rename;
            const newName = prompt(`將分類「${oldName}」修改為：`, oldName);
            if (!newName || !newName.trim() || newName.trim() === oldName) return;
            const clean = newName.trim();
            if (state.categories.includes(clean)) {
              showToast("分類名稱已存在");
              return;
            }
            state.categories = state.categories.map(c => c === oldName ? clean : c);
            state.artworks.forEach(w => { if (w.category === oldName) w.category = clean; });
            await persistCategoriesAndWorks();
            if (state.activeCategory === oldName) state.activeCategory = clean;
            refreshAdminAll();
            renderAllPublic();
            showToast("已更新分類名稱");
          };
        });

        list.querySelectorAll("button[data-delcat]").forEach(btn => {
          btn.onclick = async () => {
            const target = btn.dataset.delcat;
            if (state.categories.length <= 1) return;
            const fallback = state.categories.find(c => c !== target);
            const affected = state.artworks.filter(w => w.category === target).length;
            if (!confirm(`確定刪除分類「${target}」？${affected > 0 ? `底下 ${affected} 件作品將自動移至「${fallback}」。` : ""}`)) return;
            state.categories = state.categories.filter(c => c !== target);
            state.artworks.forEach(w => { if (w.category === target) w.category = fallback; });
            if (state.activeCategory === target) state.activeCategory = "ALL";
            await persistCategoriesAndWorks();
            refreshAdminAll();
            renderAllPublic();
            showToast("已刪除分類");
          };
        });
      }

      document.getElementById("btn-add-cat").onclick = async () => {
        const inp = document.getElementById("new-cat-input");
        const val = inp.value.trim();
        if (!val) return;
        if (state.categories.includes(val)) {
          showToast("這個分類已經存在囉");
          return;
        }
        state.categories.push(val);
        await idbPut("meta", state.categories, "categories");
        inp.value = "";
        refreshAdminAll();
        renderAllPublic();
        showToast(`已新增分類「${val}」`);
      };

      function populateSiteForm() {
        const s = state.siteInfo;
        document.getElementById("sf-eyebrow").value = s.eyebrow;
        document.getElementById("sf-title").value = s.title;
        document.getElementById("sf-subtitle").value = s.subtitle;
        document.getElementById("sf-ensub").value = s.enSub;
        document.getElementById("sf-date").value = s.date;
        document.getElementById("sf-venue").value = s.venue;
        document.getElementById("sf-organizer").value = s.organizer;
        document.getElementById("sf-coorganizer").value = s.coorganizer || "";
        document.getElementById("sf-advisor").value = s.advisor || "";
        document.getElementById("sf-copyright").value = s.copyright;
        document.getElementById("sf-intro-heading").value = s.introHeading;
        document.getElementById("sf-intro-text").value = s.introText;
        document.getElementById("sf-about-zh").value = s.aboutZh;
        document.getElementById("sf-about-en").value = s.aboutEn;
        document.getElementById("sf-about-body").value = s.aboutBody;
      }

      document.getElementById("site-form").onsubmit = async (e) => {
        e.preventDefault();
        state.siteInfo = {
          ...state.siteInfo,
          eyebrow: document.getElementById("sf-eyebrow").value.trim(),
          title: document.getElementById("sf-title").value.trim(),
          subtitle: document.getElementById("sf-subtitle").value.trim(),
          enSub: document.getElementById("sf-ensub").value.trim(),
          date: document.getElementById("sf-date").value.trim(),
          venue: document.getElementById("sf-venue").value.trim(),
          organizer: document.getElementById("sf-organizer").value.trim(),
          coorganizer: document.getElementById("sf-coorganizer").value.trim(),
          advisor: document.getElementById("sf-advisor").value.trim(),
          copyright: document.getElementById("sf-copyright").value.trim(),
          introHeading: document.getElementById("sf-intro-heading").value.trim(),
          introText: document.getElementById("sf-intro-text").value.trim(),
          aboutZh: document.getElementById("sf-about-zh").value.trim(),
          aboutEn: document.getElementById("sf-about-en").value.trim(),
          aboutBody: document.getElementById("sf-about-body").value.trim()
        };
        await idbPut("meta", state.siteInfo, "siteInfo");
        renderSiteInfo();
        showToast("已儲存展覽資訊設定");
      };

      document.getElementById("sf-hero-input").onchange = async (e) => {
        const file = e.target.files[0];
        if (!file) return;
        const dataUrl = await compressImageFile(file, 1600, 0.88);
        state.heroPoster = dataUrl;
        await idbPut("meta", dataUrl, "heroPoster");
        renderSiteInfo();
        showToast("已更新首頁主視覺海報");
      };
      document.getElementById("sf-hero-reset").onclick = async () => {
        state.heroPoster = DEFAULT_HERO_DATA_URI;
        await idbDelete("meta", "heroPoster");
        document.getElementById("sf-hero-input").value = "";
        renderSiteInfo();
        showToast("已還原預設內嵌海報");
      };

      function refreshAdminAll() {
        populateCategorySelect();
        renderAdminWorksTable();
        renderAdminCategories();
        populateSiteForm();
        updateStorageBadge();
      }

      /* ===== Work Form + Real PDF Upload ===== */
      function resetPendingUploads() {
        pendingPdfFile = null;
        pendingPdfRemoved = false;
        pendingCoverDataUrl = null;
        pendingCoverCleared = false;
        document.getElementById("wf-pdf-input").value = "";
        document.getElementById("wf-cover-input").value = "";
        document.getElementById("wf-cover-status").textContent = "";
      }

      function suggestNextCode() {
        const nums = state.artworks.map(w => parseInt(w.code, 10)).filter(n => !isNaN(n));
        const next = nums.length ? Math.max(...nums) + 1 : 1;
        return String(next).padStart(3, "0");
      }

      function openWorkForm(artworkId = null) {
        resetPendingUploads();
        populateCategorySelect();
        const card = document.getElementById("work-form-card");
        card.style.display = "block";
        card.scrollIntoView({ behavior: "smooth", block: "nearest" });

        if (!artworkId) {
          document.getElementById("work-form-title").textContent = "新增作品";
          document.getElementById("wf-id").value = "";
          document.getElementById("wf-code").value = suggestNextCode();
          document.getElementById("wf-status").value = "published";
          document.getElementById("wf-title").value = "";
          document.getElementById("wf-author").value = "";
          document.getElementById("wf-dept").value = "";
          document.getElementById("wf-category").value = state.categories[0] || "";
          document.getElementById("wf-tools").value = "";
          document.getElementById("wf-concept").value = "";
          document.getElementById("wf-notes").value = "";
          document.getElementById("wf-pdf-info").style.display = "none";
          return;
        }

        const w = state.artworks.find(x => x.id === artworkId);
        if (!w) return;
        document.getElementById("work-form-title").textContent = `編輯作品 · NO.${w.code}`;
        document.getElementById("wf-id").value = w.id;
        document.getElementById("wf-code").value = w.code;
        document.getElementById("wf-status").value = w.status || "published";
        document.getElementById("wf-title").value = w.title;
        document.getElementById("wf-author").value = w.author;
        document.getElementById("wf-dept").value = w.dept || "";
        document.getElementById("wf-category").value = w.category;
        document.getElementById("wf-tools").value = w.tools || "";
        document.getElementById("wf-concept").value = w.concept || "";
        document.getElementById("wf-notes").value = w.notes || "";

        const pdfInfo = document.getElementById("wf-pdf-info");
        if (w.pdfFileName) {
          pdfInfo.style.display = "flex";
          document.getElementById("wf-pdf-label").textContent =
            `已附檔案：${w.pdfFileName}（${formatBytes(w.pdfSize)}，${w.pageCount || "?"} 頁）`;
        } else {
          pdfInfo.style.display = "none";
        }
        if (w.coverDataUrl) {
          document.getElementById("wf-cover-status").textContent = "目前已有封面縮圖";
        }
      }

      document.getElementById("btn-add-work").onclick = () => openWorkForm(null);
      document.getElementById("wf-cancel-btn").onclick = () => {
        document.getElementById("work-form-card").style.display = "none";
        resetPendingUploads();
      };

      const dropzone = document.getElementById("pdf-dropzone");
      const pdfInput = document.getElementById("wf-pdf-input");
      dropzone.onclick = () => pdfInput.click();
      dropzone.addEventListener("dragover", (e) => { e.preventDefault(); dropzone.style.borderColor = "#090909"; });
      dropzone.addEventListener("dragleave", () => { dropzone.style.borderColor = "#888"; });
      dropzone.addEventListener("drop", (e) => {
        e.preventDefault();
        dropzone.style.borderColor = "#888";
        if (e.dataTransfer.files && e.dataTransfer.files[0]) handlePdfUploadFile(e.dataTransfer.files[0]);
      });
      pdfInput.onchange = (e) => { if (e.target.files[0]) handlePdfUploadFile(e.target.files[0]); };

      async function handlePdfUploadFile(file) {
        if (!file.name.toLowerCase().endsWith(".pdf") && file.type !== "application/pdf") {
          showToast("請上傳 .pdf 格式的檔案");
          return;
        }
        const pdfInfo = document.getElementById("wf-pdf-info");
        pdfInfo.style.display = "flex";
        document.getElementById("wf-pdf-label").textContent = `讀取中：${file.name}…`;

        try {
          const buf = await file.arrayBuffer();
          const bytes = new Uint8Array(buf);
          let pageCount = 1;
          let autoCoverUrl = "";

          try {
            const doc = await loadPdfDocument(bytes);
            pageCount = doc.numPages;
            const page1 = await doc.getPage(1);
            const baseVp = page1.getViewport({ scale: 1 });
            const scale = Math.min(1.5, 560 / baseVp.width);
            const vp = page1.getViewport({ scale });
            const cv = document.createElement("canvas");
            cv.width = Math.floor(vp.width);
            cv.height = Math.floor(vp.height);
            await page1.render({ canvasContext: cv.getContext("2d"), viewport: vp }).promise;
            autoCoverUrl = cv.toDataURL("image/jpeg", 0.84);
          } catch {}

          pendingPdfFile = {
            bytes,
            name: file.name,
            size: file.size,
            pageCount,
            autoCoverUrl
          };
          pendingPdfRemoved = false;
          document.getElementById("wf-pdf-label").textContent =
            `準備儲存：${file.name}（${formatBytes(file.size)}，${pageCount} 頁${autoCoverUrl ? "，已擷取第 1 頁封面" : ""}）`;
          if (!document.getElementById("wf-title").value.trim()) {
            document.getElementById("wf-title").value = file.name.replace(/\.pdf$/i, "");
          }
        } catch {
          showToast("讀取 PDF 失敗，請確認檔案未損毀");
          pdfInfo.style.display = "none";
        }
      }

      document.getElementById("wf-pdf-clear").onclick = () => {
        pendingPdfFile = null;
        pendingPdfRemoved = true;
        document.getElementById("wf-pdf-input").value = "";
        document.getElementById("wf-pdf-info").style.display = "none";
      };

      function compressImageFile(file, maxDim = 900, quality = 0.86) {
        return new Promise((resolve, reject) => {
          const reader = new FileReader();
          reader.onload = () => {
            const img = new Image();
            img.onload = () => {
              let { width, height } = img;
              if (width > maxDim || height > maxDim) {
                const ratio = Math.min(maxDim / width, maxDim / height);
                width = Math.round(width * ratio);
                height = Math.round(height * ratio);
              }
              const cv = document.createElement("canvas");
              cv.width = width;
              cv.height = height;
              cv.getContext("2d").drawImage(img, 0, 0, width, height);
              resolve(cv.toDataURL("image/webp", quality));
            };
            img.onerror = reject;
            img.src = reader.result;
          };
          reader.onerror = reject;
          reader.readAsDataURL(file);
        });
      }

      document.getElementById("wf-cover-input").onchange = async (e) => {
        const f = e.target.files[0];
        if (!f) return;
        pendingCoverDataUrl = await compressImageFile(f, 800, 0.85);
        pendingCoverCleared = false;
        document.getElementById("wf-cover-status").textContent = `已選取自訂封面：${f.name}`;
      };
      document.getElementById("wf-cover-clear").onclick = () => {
        pendingCoverDataUrl = null;
        pendingCoverCleared = true;
        document.getElementById("wf-cover-input").value = "";
        document.getElementById("wf-cover-status").textContent = "儲存時將清除自訂封面";
      };

      document.getElementById("work-form").onsubmit = async (e) => {
        e.preventDefault();
        const existingId = document.getElementById("wf-id").value;
        const isNew = !existingId;
        const id = isNew ? "work-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6) : existingId;

        let record;
        if (isNew) {
          record = {
            id,
            order: state.artworks.length + 1,
            isSample: !pendingPdfFile,
            seed: Math.floor(Math.random() * 9000) + 500,
            style: ["orbs", "prism", "waves", "orbit", "portrait", "arch", "topo", "grid"][Math.floor(Math.random() * 8)],
            palette: ["#111827", "#3b82f6", "#a855f7", "#f8fafc"],
            pageCount: 2,
            coverDataUrl: "",
            pdfFileName: "",
            pdfSize: 0,
            createdAt: Date.now()
          };
        } else {
          record = { ...state.artworks.find(w => w.id === existingId) };
        }

        record.code = document.getElementById("wf-code").value.trim() || "000";
        record.status = document.getElementById("wf-status").value;
        record.title = document.getElementById("wf-title").value.trim();
        record.author = document.getElementById("wf-author").value.trim();
        record.dept = document.getElementById("wf-dept").value.trim();
        record.category = document.getElementById("wf-category").value;
        record.tools = document.getElementById("wf-tools").value.trim();
        record.concept = document.getElementById("wf-concept").value.trim();
        record.notes = document.getElementById("wf-notes").value.trim();

        if (pendingPdfFile) {
          await idbPut("pdfFiles", new Blob([pendingPdfFile.bytes], { type: "application/pdf" }), id);
          if (uploadedBlobUrls.has(id)) {
            URL.revokeObjectURL(uploadedBlobUrls.get(id));
            uploadedBlobUrls.delete(id);
          }
          record.pdfFileName = pendingPdfFile.name;
          record.pdfSize = pendingPdfFile.size;
          record.pageCount = pendingPdfFile.pageCount;
          record.isSample = false;
          if (!pendingCoverDataUrl && pendingPdfFile.autoCoverUrl) {
            record.coverDataUrl = pendingPdfFile.autoCoverUrl;
          }
        } else if (pendingPdfRemoved) {
          await idbDelete("pdfFiles", id);
          if (uploadedBlobUrls.has(id)) {
            URL.revokeObjectURL(uploadedBlobUrls.get(id));
            uploadedBlobUrls.delete(id);
          }
          record.pdfFileName = "";
          record.pdfSize = 0;
        }

        if (pendingCoverDataUrl) record.coverDataUrl = pendingCoverDataUrl;
        else if (pendingCoverCleared) record.coverDataUrl = "";

        // Clear cached sample PDF so edits reflect on page 2 info sheet
        if (samplePdfCache.has(id)) {
          URL.revokeObjectURL(samplePdfCache.get(id).blobUrl);
          samplePdfCache.delete(id);
        }

        await idbPut("artworks", record);
        if (isNew) state.artworks.push(record);
        else state.artworks = state.artworks.map(w => w.id === id ? record : w);

        document.getElementById("work-form-card").style.display = "none";
        resetPendingUploads();
        refreshAdminAll();
        renderAllPublic();
        showToast(isNew ? "已新增作品" : "已儲存作品更新");
      };

      async function deleteWork(id) {
        const w = state.artworks.find(x => x.id === id);
        if (!w || !confirm(`確定要刪除「${w.title}」？此動作無法復原。`)) return;
        state.artworks = state.artworks.filter(x => x.id !== id);
        await idbDelete("artworks", id);
        await idbDelete("pdfFiles", id);
        if (uploadedBlobUrls.has(id)) {
          URL.revokeObjectURL(uploadedBlobUrls.get(id));
          uploadedBlobUrls.delete(id);
        }
        refreshAdminAll();
        renderAllPublic();
        showToast("已刪除作品");
      }

      async function moveWork(id, delta) {
        const sorted = [...state.artworks].sort((a, b) => (a.order || 999) - (b.order || 999));
        const idx = sorted.findIndex(w => w.id === id);
        const swapIdx = idx + delta;
        if (idx === -1 || swapIdx < 0 || swapIdx >= sorted.length) return;
        const temp = sorted[idx];
        sorted[idx] = sorted[swapIdx];
        sorted[swapIdx] = temp;
        sorted.forEach((w, i) => { w.order = i + 1; });
        state.artworks = sorted;
        for (const w of state.artworks) await idbPut("artworks", w);
        renderAdminWorksTable();
        renderAllPublic();
      }

      async function persistCategoriesAndWorks() {
        await idbPut("meta", state.categories, "categories");
        for (const w of state.artworks) await idbPut("artworks", w);
      }

      /* ===== Backup Export / Import / Reset ===== */
      function bytesToBase64(bytes) {
        let bin = "";
        const chunk = 0x8000;
        for (let i = 0; i < bytes.length; i += chunk) {
          bin += String.fromCharCode.apply(null, bytes.subarray(i, i + chunk));
        }
        return btoa(bin);
      }
      function base64ToBytes(b64) {
        const bin = atob(b64);
        const out = new Uint8Array(bin.length);
        for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
        return out;
      }

      document.getElementById("btn-export-json").onclick = async () => {
        const includePdfs = document.getElementById("export-include-pdfs").checked;
        const payload = {
          version: 2,
          exportedAt: new Date().toISOString(),
          siteInfo: state.siteInfo,
          categories: state.categories,
          artworks: state.artworks,
          pdfs: {}
        };
        if (includePdfs) {
          for (const w of state.artworks) {
            const blob = await idbGet("pdfFiles", w.id);
            if (blob) {
              let bytes = null;
              if (blob instanceof Uint8Array) bytes = blob;
              else if (blob instanceof ArrayBuffer) bytes = new Uint8Array(blob);
              else if (blob.arrayBuffer) bytes = new Uint8Array(await blob.arrayBuffer());
              if (bytes) payload.pdfs[w.id] = bytesToBase64(bytes);
            }
          }
        }
        const jsonBlob = new Blob([JSON.stringify(payload)], { type: "application/json;charset=utf-8" });
        const url = URL.createObjectURL(jsonBlob);
        const a = document.createElement("a");
        a.href = url;
        a.download = `synapse-soul-backup-${new Date().toISOString().slice(0, 10)}.json`;
        a.click();
        setTimeout(() => URL.revokeObjectURL(url), 1000);
        showToast("已下載 JSON 備份檔");
      };

      document.getElementById("import-json-input").onchange = async (e) => {
        const file = e.target.files[0];
        if (!file) return;
        try {
          const text = await file.text();
          const data = JSON.parse(text);
          if (!Array.isArray(data.artworks)) throw new Error("FORMAT");
          const replaceAll = document.getElementById("import-replace-all").checked;

          if (replaceAll) {
            await idbClear("artworks");
            await idbClear("pdfFiles");
            state.artworks = [];
          }
          if (data.siteInfo) {
            state.siteInfo = { ...DEFAULT_SITE_INFO, ...data.siteInfo };
            await idbPut("meta", state.siteInfo, "siteInfo");
          }
          if (Array.isArray(data.categories) && data.categories.length) {
            state.categories = data.categories;
            await idbPut("meta", state.categories, "categories");
          }

          for (const w of data.artworks) {
            await idbPut("artworks", w);
            const idx = state.artworks.findIndex(x => x.id === w.id);
            if (idx >= 0) state.artworks[idx] = w;
            else state.artworks.push(w);
          }

          if (data.pdfs && typeof data.pdfs === "object") {
            for (const [wid, b64] of Object.entries(data.pdfs)) {
              const bytes = base64ToBytes(b64);
              await idbPut("pdfFiles", new Blob([bytes], { type: "application/pdf" }), wid);
            }
          }

          samplePdfCache.clear();
          uploadedBlobUrls.forEach(u => URL.revokeObjectURL(u));
          uploadedBlobUrls.clear();
          e.target.value = "";
          refreshAdminAll();
          renderAllPublic();
          showToast(`已成功匯入 ${data.artworks.length} 件作品資料`);
        } catch {
          showToast("匯入失敗，請確認是有效的 JSON 備份檔");
        }
      };

      document.getElementById("btn-reset-demo").onclick = async () => {
        if (!confirm("確定清除本機所有自訂資料與上傳的 PDF，還原成預設 36 件範例作品？")) return;
        await idbClear("artworks");
        await idbClear("pdfFiles");
        await idbDelete("meta", "heroPoster");
        state.siteInfo = { ...DEFAULT_SITE_INFO };
        state.categories = [...DEFAULT_CATEGORIES];
        state.heroPoster = DEFAULT_HERO_DATA_URI;
        state.artworks = buildDefaultArtworks();
        state.activeCategory = "ALL";
        await idbPut("meta", state.siteInfo, "siteInfo");
        await idbPut("meta", state.categories, "categories");
        await idbPut("meta", true, "initialized");
        for (const w of state.artworks) await idbPut("artworks", w);
        samplePdfCache.clear();
        uploadedBlobUrls.forEach(u => URL.revokeObjectURL(u));
        uploadedBlobUrls.clear();
        refreshAdminAll();
        renderAllPublic();
        showToast("已還原為預設 36 件範例展覽");
      };

      /* ===== Global Events ===== */
      window.addEventListener("scroll", () => {
        document.getElementById("navbar").classList.toggle("scrolled", window.scrollY > 40);
      }, { passive: true });

      document.getElementById("nav-mobile-toggle").onclick = () => {
        document.getElementById("nav-links").classList.toggle("open");
      };
      document.querySelectorAll("#nav-links a, #nav-links button").forEach(el => {
        el.addEventListener("click", () => document.getElementById("nav-links").classList.remove("open"));
      });

      let searchTimer;
      document.getElementById("search-input").addEventListener("input", (e) => {
        clearTimeout(searchTimer);
        searchTimer = setTimeout(() => {
          state.searchQuery = e.target.value;
          renderGallery();
        }, 120);
      });
      document.getElementById("sort-select").addEventListener("change", (e) => {
        state.sortBy = e.target.value;
        renderGallery();
      });

      document.addEventListener("keydown", (e) => {
        if (e.key === "Escape") {
          if (readerBackdrop.classList.contains("open")) closeReader();
          else if (qrBackdrop.classList.contains("open")) closeQr();
          else if (adminBackdrop.classList.contains("open")) closeAdmin();
          return;
        }
        if (readerBackdrop.classList.contains("open") && e.target.tagName !== "INPUT") {
          if (e.key === "ArrowLeft" || e.key === "PageUp") { e.preventDefault(); renderPdfPage(readerState.pageNum - 1); }
          else if (e.key === "ArrowRight" || e.key === "PageDown") { e.preventDefault(); renderPdfPage(readerState.pageNum + 1); }
          else if (e.key === "+" || e.key === "=") {
            readerState.fitMode = false;
            readerState.scale = Math.min(3, readerState.scale + 0.2);
            renderPdfPage(readerState.pageNum);
          } else if (e.key === "-") {
            readerState.fitMode = false;
            readerState.scale = Math.max(0.4, readerState.scale - 0.2);
            renderPdfPage(readerState.pageNum);
          }
        }
      });

      /* ===== Bootstrap ===== */
      async function init() {
        try {
          const initialized = await idbGet("meta", "initialized");
          if (initialized) {
            const savedInfo = await idbGet("meta", "siteInfo");
            const savedCats = await idbGet("meta", "categories");
            const savedHero = await idbGet("meta", "heroPoster");
            const savedWorks = await idbGetAll("artworks");
            if (savedInfo) state.siteInfo = { ...DEFAULT_SITE_INFO, ...savedInfo };
            if (Array.isArray(savedCats) && savedCats.length) state.categories = savedCats;
            if (savedHero) state.heroPoster = savedHero;
            if (Array.isArray(savedWorks) && savedWorks.length) {
              state.artworks = savedWorks;
            } else {
              state.artworks = buildDefaultArtworks();
            }
          } else {
            state.artworks = buildDefaultArtworks();
            await idbPut("meta", state.siteInfo, "siteInfo");
            await idbPut("meta", state.categories, "categories");
            await idbPut("meta", true, "initialized");
            for (const w of state.artworks) await idbPut("artworks", w);
          }
        } catch {
          state.artworks = buildDefaultArtworks();
        }
        renderAllPublic();
      }

      init();
    })();
  </script>
</body>
</html>
