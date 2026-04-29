# Balcony Detailing Services — Elementor HTML/CSS Build

This file contains a complete WordPress Elementor HTML widget block for `balconydetailing.ca`.

## How to use

1. Open the page in WordPress Elementor.
2. Add an **HTML** widget where you want this landing page to appear.
3. Copy the full code block below and paste it into the widget.
4. Update any image URLs later only if you replace the live WordPress media files.

Notes:
- The supplied BDS logo is embedded directly as a base64 image, so it does not need a separate upload.
- Social links are updated to Facebook, Instagram, and TikTok.
- The Zenbooker inline widget and popup buttons use the supplied booking URL.
- Portfolio, Privacy Policy, and Terms of Service links are included in the navigation/footer.
- The before/after gallery now uses the supplied BAFG shortcodes: `[bafg id="508"]`, `[bafg id="514"]`, `[bafg id="520"]`, `[bafg id="558"]`, `[bafg id="567"]`, and `[bafg id="574"]`.
- The GTA service area has been updated to include only active service cities in the map, hotspots, and area chips.
- Additional mobile optimization CSS, a compact mobile menu, and a Light/Dark mode switch are included.

```html
<!--
BALCONY DETAILING SERVICES — ELEMENTOR HTML BLOCK
Paste everything in this code block into an Elementor HTML widget.
The logo is embedded as a data URI, so no extra upload is required.
-->

<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700;800;900&family=Space+Mono:wght@400;700&family=Cormorant+Garamond:wght@600;700&display=swap" rel="stylesheet">
<link href="https://cdn.zenbooker.com/widget/latest/zenbooker.css" rel="stylesheet">
<style>
  .bds-page,
  .bds-page * { box-sizing: border-box; }

  .bds-page {
    --bds-bg: #070d1a;
    --bds-bg-2: #0a1225;
    --bds-card: #0d1b39;
    --bds-card-2: #102b5d;
    --bds-line: rgba(0, 212, 255, .2);
    --bds-cyan: #00d4ff;
    --bds-mint: #00f9d3;
    --bds-white: #f3f7ff;
    --bds-muted: #91a3c3;
    --bds-soft: rgba(255,255,255,.72);
    --bds-shadow: 0 24px 80px rgba(0,0,0,.34);
    font-family: "Outfit", Arial, sans-serif;
    background: var(--bds-bg);
    color: var(--bds-white);
    overflow: hidden;
  }

  .bds-page a { color: inherit; text-decoration: none; }
  .bds-page img { max-width: 100%; display: block; }

  .bds-container { width: min(1180px, calc(100% - 40px)); margin: 0 auto; }

  .bds-eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    font-family: "Space Mono", monospace;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--bds-cyan);
    margin-bottom: 15px;
  }

  .bds-eyebrow:before,
  .bds-eyebrow:after {
    content: "";
    width: 34px;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--bds-cyan));
    opacity: .8;
  }
  .bds-eyebrow:after { background: linear-gradient(90deg, var(--bds-cyan), transparent); }

  .bds-heading {
    margin: 0;
    font-family: "Cormorant Garamond", Georgia, serif;
    font-size: clamp(42px, 6vw, 74px);
    line-height: .92;
    font-weight: 700;
    letter-spacing: -.04em;
  }

  .bds-heading span,
  .bds-gradient,
  .bds-heading em {
    font-style: italic;
    background: linear-gradient(135deg, var(--bds-cyan), var(--bds-mint));
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
  }

  .bds-subtitle {
    margin: 18px auto 0;
    max-width: 670px;
    color: var(--bds-muted);
    font-size: 17px;
    line-height: 1.65;
  }

  .bds-btn,
  .bds-page .zenbooker-inline-button.bds-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 48px;
    padding: 0 24px;
    border-radius: 10px;
    font-size: 14px;
    font-weight: 900;
    letter-spacing: .08em;
    text-transform: uppercase;
    cursor: pointer;
    transition: transform .25s ease, box-shadow .25s ease, border-color .25s ease;
    border: 1px solid transparent;
  }

  .bds-btn:hover { transform: translateY(-2px); }

  .bds-btn-primary,
  .bds-page .zenbooker-inline-button.bds-btn-primary {
    color: #06101e !important;
    background: linear-gradient(135deg, var(--bds-mint), var(--bds-cyan));
    box-shadow: 0 16px 38px rgba(0, 249, 211, .18);
  }

  .bds-btn-outline {
    color: var(--bds-mint);
    border-color: rgba(0,249,211,.6);
    background: rgba(0,249,211,.04);
  }

  .bds-btn-outline:hover { border-color: var(--bds-mint); box-shadow: 0 0 28px rgba(0,249,211,.16); }

  .bds-topbar {
    position: sticky;
    top: 0;
    z-index: 40;
    background: rgba(7, 13, 26, .88);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid rgba(255,255,255,.06);
  }

  .bds-nav {
    min-height: 92px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 28px;
  }

  .bds-logo img { width: 180px; height: auto; }

  .bds-menu {
    display: flex;
    align-items: center;
    gap: 34px;
    font-size: 14px;
    font-weight: 800;
  }

  .bds-menu a { color: rgba(255,255,255,.84); transition: color .2s ease; }
  .bds-menu a:hover { color: var(--bds-cyan); }

  .bds-hero {
    position: relative;
    min-height: 725px;
    display: flex;
    align-items: center;
    overflow: hidden;
    isolation: isolate;
    background:
      radial-gradient(circle at 70% 30%, rgba(0,212,255,.18), transparent 26%),
      linear-gradient(90deg, rgba(7,13,26,.95) 0%, rgba(7,13,26,.84) 48%, rgba(7,13,26,.7) 100%),
      url("https://balconydetailing.ca/wp-content/uploads/2026/04/IMG_0719-scaled.jpg") center / cover no-repeat;
  }

  .bds-hero:before {
    content: "";
    position: absolute;
    inset: 0;
    background: linear-gradient(180deg, rgba(7,13,26,.2), rgba(7,13,26,.96));
    z-index: -1;
  }

  .bds-hero-content { max-width: 820px; padding: 92px 0 130px; }

  .bds-hero h1 {
    margin: 0;
    max-width: 780px;
    font-size: clamp(54px, 8vw, 105px);
    line-height: .9;
    letter-spacing: -.055em;
    font-weight: 900;
  }

  .bds-hero h1 span { color: var(--bds-cyan); }

  .bds-hero p {
    margin: 26px 0 34px;
    max-width: 620px;
    color: rgba(255,255,255,.9);
    font-family: Georgia, serif;
    font-size: 19px;
    line-height: 1.55;
  }

  .bds-hero-card {
    position: absolute;
    right: max(38px, calc((100vw - 1180px) / 2));
    top: 190px;
    width: min(330px, 30vw);
    padding: 24px;
    border-radius: 16px;
    border: 1px solid rgba(255,255,255,.12);
    background: rgba(255,255,255,.12);
    backdrop-filter: blur(14px);
    box-shadow: var(--bds-shadow);
  }

  .bds-hero-card strong { color: var(--bds-cyan); display: block; margin-bottom: 10px; }
  .bds-hero-card p { margin: 0; font-family: "Outfit", Arial, sans-serif; font-size: 15px; color: var(--bds-white); }

  .bds-social-rail {
    position: absolute;
    left: max(18px, calc((100vw - 1280px) / 2));
    top: 345px;
    z-index: 5;
    display: grid;
    gap: 12px;
  }

  .bds-social-rail a,
  .bds-footer-social a {
    width: 31px;
    height: 31px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    border-radius: 8px;
    color: var(--bds-cyan);
    background: rgba(0,212,255,.07);
    border: 1px solid rgba(0,212,255,.18);
    font-weight: 900;
    transition: transform .2s ease, background .2s ease;
  }
  .bds-social-rail a:hover,
  .bds-footer-social a:hover { transform: translateY(-2px); background: rgba(0,212,255,.16); }

  .bds-wave-white,
  .bds-wave-dark {
    position: relative;
    height: 90px;
    margin-top: -88px;
    z-index: 4;
    pointer-events: none;
  }
  .bds-wave-white:before,
  .bds-wave-dark:before {
    content: "";
    position: absolute;
    inset: 0;
    background-repeat: no-repeat;
    background-size: 100% 100%;
  }
  .bds-wave-white:before {
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 1440 130' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath fill='%23ffffff' d='M0 67c83-34 142-38 222-6 108 43 157 21 255-10 112-36 190-12 283 20 107 37 175 30 281-13 87-35 165-31 246 0 60 23 108 27 153 17v55H0z'/%3E%3Cpath d='M0 53c83-34 142-38 222-6 108 43 157 21 255-10 112-36 190-12 283 20 107 37 175 30 281-13 87-35 165-31 246 0 60 23 108 27 153 17' fill='none' stroke='%23070d1a' stroke-width='4' opacity='.85'/%3E%3Cpath d='M55 61c42-10 73-9 118 6M401 34c45-12 75-11 117 2M740 76c55 15 93 14 145-3M1098 45c45-11 77-9 116 7' fill='none' stroke='%23070d1a' stroke-width='4' stroke-linecap='round' opacity='.85'/%3E%3C/svg%3E");
  }
  .bds-wave-dark:before {
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 1440 130' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath fill='%23070d1a' d='M0 67c83-34 142-38 222-6 108 43 157 21 255-10 112-36 190-12 283 20 107 37 175 30 281-13 87-35 165-31 246 0 60 23 108 27 153 17v55H0z'/%3E%3Cpath d='M0 53c83-34 142-38 222-6 108 43 157 21 255-10 112-36 190-12 283 20 107 37 175 30 281-13 87-35 165-31 246 0 60 23 108 27 153 17' fill='none' stroke='%23ffffff' stroke-width='4' opacity='.85'/%3E%3Cpath d='M55 61c42-10 73-9 118 6M401 34c45-12 75-11 117 2M740 76c55 15 93 14 145-3M1098 45c45-11 77-9 116 7' fill='none' stroke='%23ffffff' stroke-width='4' stroke-linecap='round' opacity='.85'/%3E%3C/svg%3E");
  }

  .bds-section { position: relative; padding: 110px 0; }
  .bds-section-light { background: #fff; color: #0b1020; }
  .bds-section-dark { background: var(--bds-bg); }
  .bds-section-center { text-align: center; }

  .bds-section-light .bds-heading { color: #141927; }
  .bds-section-light .bds-subtitle { color: #3e4b61; }

  .bds-service-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 28px;
    margin-top: 54px;
  }

  .bds-service-card {
    position: relative;
    min-height: 430px;
    overflow: hidden;
    border-radius: 16px;
    background: #0b1328;
    color: #fff;
    box-shadow: 0 24px 55px rgba(7,13,26,.14);
  }
  .bds-service-card:before {
    content: "";
    position: absolute;
    inset: 0;
    background: linear-gradient(180deg, rgba(7,13,26,.04), rgba(7,13,26,.28) 34%, rgba(7,13,26,.96) 63%);
    z-index: 1;
  }
  .bds-service-card img { width: 100%; height: 100%; object-fit: cover; position: absolute; inset: 0; }
  .bds-service-card-body { position: absolute; z-index: 2; left: 28px; right: 28px; bottom: 28px; text-align: left; }
  .bds-service-num { font-family: "Space Mono", monospace; color: var(--bds-cyan); font-weight: 700; font-size: 12px; letter-spacing: .16em; }
  .bds-service-card h3 { margin: 8px 0 12px; font-size: 26px; line-height: 1.05; }
  .bds-service-card p { color: rgba(255,255,255,.78); line-height: 1.55; margin: 0 0 22px; }

  .bds-enhancements { padding-top: 120px; }
  .bds-enhancement-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 18px;
    margin-top: 56px;
  }
  .bds-enhancement-card {
    min-height: 122px;
    display: grid;
    grid-template-columns: 48px 1fr;
    gap: 14px;
    align-items: flex-start;
    padding: 22px;
    border-radius: 12px;
    background: linear-gradient(135deg, rgba(20,45,96,.88), rgba(10,23,50,.95));
    border: 1px solid rgba(0,212,255,.09);
    box-shadow: inset 0 1px rgba(255,255,255,.04);
    text-align: left;
  }
  .bds-enhancement-card img { width: 40px; height: 40px; object-fit: contain; filter: drop-shadow(0 0 13px rgba(0,212,255,.5)); }
  .bds-enhancement-card h3 { font-size: 15px; margin: 0 0 7px; }
  .bds-enhancement-card p { margin: 0; color: var(--bds-muted); font-size: 13px; line-height: 1.45; }

  .bds-story-grid {
    display: grid;
    grid-template-columns: minmax(0, 1.05fr) minmax(320px, .78fr);
    gap: 70px;
    align-items: center;
    margin-top: 45px;
  }
  .bds-story-copy { text-align: left; color: rgba(255,255,255,.78); font-size: 17px; line-height: 1.75; }
  .bds-story-copy p { margin: 0 0 18px; }
  .bds-story-copy strong { color: #fff; }
  .bds-founder-card {
    border-radius: 18px;
    padding: 28px;
    background: linear-gradient(180deg, #10265a, #071126);
    border: 1px solid rgba(0,212,255,.15);
    box-shadow: var(--bds-shadow);
  }
  .bds-founder-card img { border-radius: 10px; width: 100%; aspect-ratio: 3 / 4; object-fit: cover; object-position: center; }
  .bds-founder-card h3 { margin: 22px 0 2px; font-size: 32px; }
  .bds-founder-card span { color: var(--bds-mint); font-weight: 800; font-size: 14px; }

  .bds-map-section {
    position: relative;
    padding: 110px 20px 120px;
    max-width: 1400px;
    margin: 0 auto;
    overflow: hidden;
  }
  .bds-map-section:before {
    content: "";
    position: absolute;
    top: 50%; left: 50%;
    width: 900px; height: 900px;
    transform: translate(-50%, -50%);
    background: radial-gradient(circle, rgba(0,212,255,.06) 0%, transparent 70%);
    pointer-events: none;
  }
  .bds-map-wrapper { position: relative; width: 100%; max-width: 1100px; margin: 58px auto 0; aspect-ratio: 1.55 / 1; }
  .bds-gta-map { width: 100%; height: 100%; filter: drop-shadow(0 0 30px rgba(0,212,255,.08)); }
  .bds-region-path { fill: rgba(13,21,40,.45); stroke: rgba(0,212,255,.27); stroke-width: 1; transition: fill .4s ease, stroke .4s ease; }
  .bds-hotspot { cursor: pointer; }
  .bds-pulse-ring { fill: none; stroke: var(--bds-cyan); stroke-width: 1; opacity: 0; transform-origin: center; animation: bdsPulseRing 3s ease-out infinite; }
  .bds-hotspot:nth-child(odd) .bds-pulse-ring { animation-delay: 0s; }
  .bds-hotspot:nth-child(even) .bds-pulse-ring { animation-delay: 1.5s; }
  .bds-dot-outer { fill: rgba(0,212,255,.27); transition: all .3s ease; }
  .bds-dot-inner { fill: var(--bds-cyan); transition: all .3s ease; filter: drop-shadow(0 0 3px var(--bds-cyan)); }
  .bds-label-text { fill: var(--bds-muted); font-family: "Outfit", sans-serif; font-size: 10px; font-weight: 700; letter-spacing: 1.5px; text-transform: uppercase; transition: all .35s ease; pointer-events: none; }
  .bds-hotspot:hover .bds-dot-outer { fill: rgba(0,212,255,.55); r: 14; filter: drop-shadow(0 0 20px var(--bds-cyan)) drop-shadow(0 0 40px var(--bds-cyan)); }
  .bds-hotspot:hover .bds-dot-inner { fill: #fff; filter: drop-shadow(0 0 8px #fff) drop-shadow(0 0 20px var(--bds-cyan)); }
  .bds-hotspot:hover .bds-label-text { fill: #fff; font-size: 11px; filter: drop-shadow(0 0 6px var(--bds-cyan)); }
  .bds-glow-bg { fill: var(--bds-cyan); opacity: 0; transition: opacity .35s ease; filter: blur(12px); }
  .bds-hotspot:hover .bds-glow-bg { opacity: .35; }
  .bds-map-tooltip {
    position: absolute;
    background: linear-gradient(135deg, rgba(19,28,51,.94), rgba(13,21,40,.94));
    border: 1px solid rgba(0,212,255,.27);
    border-radius: 10px;
    padding: 14px 20px;
    pointer-events: none;
    opacity: 0;
    transform: translateY(8px);
    transition: opacity .25s ease, transform .25s ease;
    z-index: 10;
    backdrop-filter: blur(12px);
    box-shadow: 0 0 30px rgba(0,212,255,.08), 0 8px 32px rgba(0,0,0,.4);
    white-space: nowrap;
  }
  .bds-map-tooltip.visible { opacity: 1; transform: translateY(0); }
  .bds-tooltip-name { font-weight: 800; font-size: 15px; color: var(--bds-white); margin-bottom: 3px; }
  .bds-tooltip-tag { font-family: "Space Mono", monospace; font-size: 10px; color: var(--bds-cyan); letter-spacing: 2px; text-transform: uppercase; }
  .bds-areas-strip { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-top: 50px; position: relative; z-index: 2; }
  .bds-area-chip { font-family: "Space Mono", monospace; font-size: 11px; letter-spacing: 1.5px; text-transform: uppercase; color: var(--bds-muted); border: 1px solid rgba(255,255,255,.09); border-radius: 100px; padding: 8px 18px; background: rgba(255,255,255,.035); transition: all .3s ease; cursor: default; }
  .bds-area-chip:hover { border-color: var(--bds-cyan); color: var(--bds-cyan); background: rgba(0,212,255,.04); box-shadow: 0 0 20px rgba(0,212,255,.08); }
  .bds-grid-pattern line { stroke: rgba(255,255,255,.025); stroke-width: .5; }

  @keyframes bdsPulseRing {
    0% { r: 6; opacity: .6; stroke-width: 2; }
    100% { r: 22; opacity: 0; stroke-width: .5; }
  }

  .bds-reviews { background: #fff; color: #0b1020; }
  .bds-review-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 20px; margin-top: 44px; }
  .bds-review-card { text-align: left; border-radius: 14px; padding: 24px; background: #f6f8fb; border: 1px solid #e8edf4; box-shadow: 0 12px 35px rgba(14,25,50,.08); }
  .bds-stars { color: #f6b700; letter-spacing: 1px; font-size: 18px; margin: 9px 0 12px; }
  .bds-review-card h3 { margin: 0; font-size: 18px; }
  .bds-review-card p { margin: 0; color: #41506a; line-height: 1.55; }
  .bds-google { font-family: "Space Mono", monospace; font-size: 11px; color: #67738b; text-transform: uppercase; letter-spacing: 1px; }

  .bds-booking { background: var(--bds-bg); text-align: center; padding-top: 132px; }
  .bk-wrap { margin-top: 46px; }
  .zen-wrapper { width: 100%; box-shadow: 0 4px 40px rgba(0,212,255,.06); border: 1px solid rgba(0,212,255,.12); margin: auto; max-width: 960px; overflow: hidden; position: relative; border-radius: 14px; background: #fff; }
  .zenbooker-inline-widget { min-width: 320px; height: 850px; border: 0; vertical-align: bottom; border-radius: 14px; }

  .bds-gallery-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 18px; margin-top: 52px; }
  .bds-before-after { --pos: 50%; position: relative; aspect-ratio: 4/5; overflow: hidden; border-radius: 4px; background: #0b1328; box-shadow: 0 18px 50px rgba(0,0,0,.25); }
  .bds-before-after img { width: 100%; height: 100%; object-fit: cover; position: absolute; inset: 0; }
  .bds-before-after .bds-after { clip-path: inset(0 0 0 var(--pos)); }
  .bds-divider { position: absolute; top: 0; bottom: 0; left: var(--pos); width: 3px; background: rgba(255,255,255,.88); z-index: 4; transform: translateX(-50%); }
  .bds-divider:after { content: "↔"; position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 38px; height: 38px; display: flex; align-items: center; justify-content: center; border-radius: 999px; background: rgba(255,255,255,.88); color: #0b1020; font-weight: 900; box-shadow: 0 4px 16px rgba(0,0,0,.28); }
  .bds-before-after input { position: absolute; inset: 0; z-index: 5; opacity: 0; cursor: ew-resize; width: 100%; height: 100%; }

  .bds-steps-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 54px; margin-top: 78px; }
  .bds-step-icon { width: 76px; height: 76px; margin: 0 auto 22px; display: flex; align-items: center; justify-content: center; border-radius: 999px; background: radial-gradient(circle, rgba(0,212,255,.22), rgba(19,48,105,.9)); color: var(--bds-cyan); font-size: 28px; }
  .bds-step h3 { margin: 0 0 12px; font-size: 19px; }
  .bds-step p { margin: 0; color: var(--bds-muted); line-height: 1.6; }

  .bds-faq { padding-top: 120px; }
  .bds-faq .bds-container { max-width: 1050px; }
  .bds-faq-header { text-align: left; margin-bottom: 54px; }
  .bds-faq-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
  .bds-faq-grid details { border-radius: 12px; background: #10275a; border: 1px solid rgba(0,212,255,.08); overflow: hidden; }
  .bds-faq-grid summary { list-style: none; cursor: pointer; padding: 22px 58px 22px 24px; position: relative; font-weight: 900; }
  .bds-faq-grid summary::-webkit-details-marker { display: none; }
  .bds-faq-grid summary:after { content: "+"; position: absolute; right: 24px; top: 50%; transform: translateY(-50%); color: var(--bds-cyan); font-size: 22px; }
  .bds-faq-grid details[open] summary:after { content: "–"; }
  .bds-faq-grid details p { margin: 0; padding: 0 24px 24px; color: var(--bds-muted); line-height: 1.6; }

  .bds-footer { padding: 78px 0 42px; border-top: 1px solid rgba(255,255,255,.06); background: #070d1a; }
  .bds-footer-grid { display: grid; grid-template-columns: 1.4fr .7fr .7fr .7fr; gap: 56px; }
  .bds-footer h3 { margin: 0 0 18px; font-size: 20px; letter-spacing: .16em; text-transform: uppercase; }
  .bds-footer h4 { margin: 0 0 18px; font-family: "Space Mono", monospace; font-size: 12px; letter-spacing: 4px; text-transform: uppercase; color: var(--bds-cyan); }
  .bds-footer p,
  .bds-footer li { color: var(--bds-muted); line-height: 1.65; }
  .bds-footer ul { list-style: none; padding: 0; margin: 0; display: grid; gap: 10px; }
  .bds-footer a:hover { color: var(--bds-cyan); }
  .bds-footer-social { display: flex; gap: 10px; margin-top: 20px; }
  .bds-legal { margin-top: 60px; padding-top: 28px; border-top: 1px solid rgba(255,255,255,.06); display: flex; justify-content: space-between; gap: 20px; color: #63708a; font-size: 13px; }

  @media (max-width: 1024px) {
    .bds-menu { display: none; }
    .bds-hero-card { position: static; width: auto; max-width: 420px; margin-top: 10px; }
    .bds-hero-content { padding-bottom: 130px; }
    .bds-service-grid,
    .bds-gallery-grid { grid-template-columns: 1fr 1fr; }
    .bds-enhancement-grid { grid-template-columns: 1fr 1fr; }
    .bds-story-grid { grid-template-columns: 1fr; }
    .bds-review-grid { grid-template-columns: 1fr 1fr; }
    .bds-footer-grid { grid-template-columns: 1fr 1fr; }
  }

  @media (max-width: 768px) {
    .bds-container { width: min(100% - 28px, 1180px); }
    .bds-nav { min-height: 80px; }
    .bds-logo img { width: 152px; }
    .bds-topbar .bds-btn { min-height: 42px; padding: 0 14px; font-size: 12px; }
    .bds-hero { min-height: auto; }
    .bds-hero-content { padding: 72px 0 115px; }
    .bds-hero h1 { font-size: clamp(45px, 15vw, 70px); }
    .bds-social-rail { display: none; }
    .bds-section { padding: 82px 0; }
    .bds-service-grid,
    .bds-enhancement-grid,
    .bds-gallery-grid,
    .bds-steps-grid,
    .bds-faq-grid,
    .bds-review-grid,
    .bds-footer-grid { grid-template-columns: 1fr; }
    .bds-map-section { padding: 80px 14px; }
    .bds-label-text { font-size: 7.5px; letter-spacing: 1px; }
    .bds-area-chip { font-size: 9px; padding: 6px 12px; }
    .bds-legal { flex-direction: column; }
    .zenbooker-inline-widget { height: 760px; }
  }

  @media (max-width: 480px) {
    .bds-label-text { display: none; }
    .bds-heading { font-size: 42px; }
  }

  /* Light/Dark mode switch + final mobile polish */
  .bds-nav-actions {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 12px;
    flex-shrink: 0;
  }

  .bds-theme-toggle {
    min-height: 44px;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 0 14px;
    border-radius: 999px;
    border: 1px solid rgba(0,212,255,.28);
    background: rgba(255,255,255,.055);
    color: var(--bds-white);
    font-family: "Outfit", Arial, sans-serif;
    font-size: 13px;
    font-weight: 900;
    letter-spacing: .04em;
    cursor: pointer;
    box-shadow: inset 0 1px rgba(255,255,255,.08);
    transition: transform .22s ease, border-color .22s ease, background .22s ease, color .22s ease;
  }

  .bds-theme-toggle:hover,
  .bds-theme-toggle:focus-visible {
    transform: translateY(-1px);
    border-color: var(--bds-cyan);
    outline: none;
  }

  .bds-theme-icon {
    width: 24px;
    height: 24px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    border-radius: 999px;
    background: rgba(0,212,255,.14);
    color: var(--bds-cyan);
    line-height: 1;
  }

  .bds-bafg-widget {
    min-width: 0;
    overflow: hidden;
    border-radius: 6px;
    background: rgba(255,255,255,.04);
    box-shadow: 0 18px 50px rgba(0,0,0,.25);
  }

  .bds-bafg-widget img,
  .bds-bafg-widget iframe,
  .bds-bafg-widget video,
  .bds-bafg-widget canvas {
    max-width: 100% !important;
    height: auto;
  }

  .bds-page.bds-theme-light {
    --bds-bg: #f5f8ff;
    --bds-bg-2: #ffffff;
    --bds-card: #ffffff;
    --bds-card-2: #eaf3ff;
    --bds-line: rgba(0, 91, 138, .18);
    --bds-white: #0b1222;
    --bds-muted: #465875;
    --bds-soft: rgba(11,18,34,.76);
    background: #f5f8ff;
    color: #0b1222;
  }

  .bds-page.bds-theme-light .bds-topbar {
    background: rgba(255,255,255,.9);
    border-bottom-color: rgba(13,38,70,.1);
  }

  .bds-page.bds-theme-light .bds-menu a { color: rgba(11,18,34,.82); }
  .bds-page.bds-theme-light .bds-menu a:hover { color: #006b93; }
  .bds-page.bds-theme-light .bds-theme-toggle {
    color: #0b1222;
    background: rgba(0,91,138,.06);
    border-color: rgba(0,91,138,.22);
  }
  .bds-page.bds-theme-light .bds-theme-icon { background: rgba(0,212,255,.16); }

  .bds-page.bds-theme-light .bds-section-dark,
  .bds-page.bds-theme-light .bds-footer {
    background: #f5f8ff;
    color: #0b1222;
  }

  .bds-page.bds-theme-light .bds-section-light {
    background: #ffffff;
    color: #0b1222;
  }

  .bds-page.bds-theme-light .bds-story-copy,
  .bds-page.bds-theme-light .bds-story-copy strong,
  .bds-page.bds-theme-light .bds-footer h3,
  .bds-page.bds-theme-light .bds-step h3,
  .bds-page.bds-theme-light .bds-faq-grid summary { color: #0b1222; }

  .bds-page.bds-theme-light .bds-story-copy p,
  .bds-page.bds-theme-light .bds-step p,
  .bds-page.bds-theme-light .bds-footer p,
  .bds-page.bds-theme-light .bds-footer li,
  .bds-page.bds-theme-light .bds-faq-grid details p { color: #465875; }

  .bds-page.bds-theme-light .bds-enhancement-card,
  .bds-page.bds-theme-light .bds-founder-card,
  .bds-page.bds-theme-light .bds-review-card,
  .bds-page.bds-theme-light .bds-faq-grid details,
  .bds-page.bds-theme-light .bds-bafg-widget {
    background: linear-gradient(180deg, #ffffff, #eef5ff);
    border-color: rgba(0,91,138,.14);
    box-shadow: 0 18px 45px rgba(11,18,34,.08);
  }

  .bds-page.bds-theme-light .bds-map-tooltip {
    background: rgba(255,255,255,.94);
    box-shadow: 0 16px 34px rgba(11,18,34,.14);
  }

  .bds-page.bds-theme-light .bds-tooltip-name { color: #0b1222; }
  .bds-page.bds-theme-light .bds-region-path { fill: rgba(255,255,255,.5); stroke: rgba(0,91,138,.22); }
  .bds-page.bds-theme-light .bds-area-chip { color: #465875; border-color: rgba(13,38,70,.13); background: rgba(255,255,255,.72); }
  .bds-page.bds-theme-light .bds-grid-pattern line { stroke: rgba(13,38,70,.055); }
  .bds-page.bds-theme-light .bds-legal { border-top-color: rgba(13,38,70,.1); color: #66758f; }

  @media (max-width: 1024px) {
    .bds-nav { gap: 16px; }
    .bds-nav-actions { margin-left: auto; }
    .bds-service-card { min-height: 390px; }
    .bds-map-wrapper { max-width: 100%; }
  }

  @media (max-width: 768px) {
    .bds-page { overflow-x: clip; }
    .bds-nav { min-height: 74px; gap: 10px; }
    .bds-nav-actions { gap: 8px; }
    .bds-theme-toggle { min-height: 40px; padding: 0 10px; font-size: 12px; }
    .bds-theme-icon { width: 22px; height: 22px; }
    .bds-hero { background-position: center top; }
    .bds-hero p { font-size: 16px; }
    .bds-hero-card { max-width: none; }
    .bds-service-card { min-height: 405px; }
    .bds-service-card-body { left: 22px; right: 22px; bottom: 22px; }
    .bds-enhancement-card { grid-template-columns: 40px 1fr; padding: 18px; }
    .bds-story-grid { gap: 36px; }
    .bds-founder-card { padding: 18px; }
    .bds-map-wrapper {
      aspect-ratio: auto;
      overflow-x: auto;
      overflow-y: hidden;
      -webkit-overflow-scrolling: touch;
      padding-bottom: 10px;
    }
    .bds-gta-map { min-width: 720px; height: auto; }
    .bds-map-tooltip { display: none; }
    .bds-shortcode-grid { gap: 20px; }
    .bds-bafg-widget { border-radius: 10px; }
    .bds-faq-grid summary { padding: 18px 52px 18px 18px; }
    .bds-faq-grid details p { padding: 0 18px 18px; }
    .bds-legal span:last-child { display: flex; flex-wrap: wrap; gap: 8px 12px; }
    .zen-wrapper { border-radius: 12px !important; }
  }

  @media (max-width: 520px) {
    .bds-topbar .bds-btn { min-height: 38px; padding: 0 12px; font-size: 11px; }
    .bds-theme-label { display: none; }
    .bds-theme-toggle { width: 40px; padding: 0; justify-content: center; }
    .bds-hero-content { padding-top: 58px; }
    .bds-hero h1 { font-size: clamp(38px, 14vw, 56px); }
    .bds-heading { font-size: 38px; }
    .bds-subtitle { font-size: 15px; line-height: 1.55; }
    .bds-btn { width: 100%; }
    .bds-nav-actions .bds-btn { width: auto; white-space: nowrap; }
    .bds-service-card { min-height: 380px; }
    .bds-gallery-grid { margin-top: 34px; }
    .bds-step-icon { width: 64px; height: 64px; }
    .bds-footer { padding-bottom: 34px; }
  }


  /* Mobile menu add-on */
  .bds-mobile-toggle {
    min-height: 44px;
    display: none;
    align-items: center;
    gap: 8px;
    padding: 0 14px;
    border-radius: 999px;
    border: 1px solid rgba(0,212,255,.28);
    background: rgba(255,255,255,.055);
    color: var(--bds-white);
    font-family: "Outfit", Arial, sans-serif;
    font-size: 13px;
    font-weight: 900;
    letter-spacing: .04em;
    cursor: pointer;
    box-shadow: inset 0 1px rgba(255,255,255,.08);
    transition: transform .22s ease, border-color .22s ease, background .22s ease, color .22s ease;
  }

  .bds-mobile-toggle:hover,
  .bds-mobile-toggle:focus-visible {
    transform: translateY(-1px);
    border-color: var(--bds-cyan);
    outline: none;
  }

  .bds-mobile-panel {
    display: none;
    width: min(1180px, calc(100% - 40px));
    margin: -4px auto 16px;
    padding: 12px;
    border-radius: 16px;
    border: 1px solid rgba(0,212,255,.16);
    background: rgba(7,13,26,.96);
    backdrop-filter: blur(16px);
    box-shadow: 0 20px 60px rgba(0,0,0,.32);
  }

  .bds-mobile-panel a {
    display: flex;
    align-items: center;
    min-height: 46px;
    padding: 0 14px;
    border-radius: 12px;
    color: rgba(255,255,255,.86);
    font-weight: 800;
  }

  .bds-mobile-panel a:hover,
  .bds-mobile-panel a:focus-visible {
    color: var(--bds-cyan);
    background: rgba(0,212,255,.08);
    outline: none;
  }

  .bds-mobile-panel .bds-mobile-book {
    justify-content: center;
    margin-top: 4px;
    color: #06101e;
    background: linear-gradient(135deg, var(--bds-mint), var(--bds-cyan));
  }

  .bds-page.bds-theme-light .bds-mobile-toggle,
  .bds-page.bds-theme-light .bds-mobile-panel {
    color: #0b1222;
    background: rgba(255,255,255,.95);
    border-color: rgba(0,91,138,.18);
    box-shadow: 0 16px 34px rgba(11,18,34,.1);
  }

  .bds-page.bds-theme-light .bds-mobile-panel a { color: rgba(11,18,34,.82); }
  .bds-page.bds-theme-light .bds-mobile-panel a:hover,
  .bds-page.bds-theme-light .bds-mobile-panel a:focus-visible { color: #006b93; background: rgba(0,91,138,.08); }
  .bds-page.bds-theme-light .bds-mobile-panel .bds-mobile-book { color: #06101e; }

  @media (max-width: 1024px) {
    .bds-mobile-toggle { display: inline-flex; }
    .bds-mobile-panel.is-open { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 6px; }
  }

  @media (max-width: 768px) {
    .bds-mobile-panel { width: min(100% - 28px, 1180px); margin-bottom: 12px; }
    .bds-mobile-panel.is-open { grid-template-columns: 1fr; }
  }

  @media (max-width: 520px) {
    .bds-topbar .bds-nav-actions > .bds-btn { display: none; }
    .bds-mobile-label { display: none; }
    .bds-mobile-toggle { width: 40px; padding: 0; justify-content: center; }
    .bds-mobile-panel .bds-mobile-book { display: flex; }
  }

</style>

<div class="bds-page" id="bds-home" data-theme="dark">
  <header class="bds-topbar">
    <div class="bds-container bds-nav">
      <a class="bds-logo" href="#bds-home" aria-label="Balcony Detailing Services home">
        <img src="data:image/png;base64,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" alt="Balcony Detailing Services logo">
      </a>
      <nav class="bds-menu" aria-label="Primary navigation">
        <a href="#bds-services">Services</a>
        <a href="#bds-why-us">Why Us</a>
        <a href="#bds-how-it-works">How It Works</a>
        <a href="https://balconydetailing.ca/portfolio/">Portfolio</a>
        <a href="#bds-reviews">Reviews</a>
        <a href="#bds-faq">FAQ</a>
      </nav>
      <div class="bds-nav-actions">
        <button class="bds-theme-toggle" id="bds-theme-toggle" type="button" aria-label="Switch to light mode" aria-pressed="false">
          <span class="bds-theme-icon" aria-hidden="true">☾</span>
          <span class="bds-theme-label">Light</span>
        </button>
        <button class="bds-mobile-toggle" id="bds-mobile-toggle" type="button" aria-controls="bds-mobile-panel" aria-expanded="false"><span aria-hidden="true">☰</span><span class="bds-mobile-label">Menu</span></button>
        <a class="bds-btn bds-btn-primary zenbooker-inline-button" id="TQaz-trigger" href="#bds-booking" onclick="if(window.Zenbooker){Zenbooker.showPopupWidget('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true');}else{window.open('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true','_blank');}return false;">Book Online</a>
      </div>
    </div>
    <div class="bds-mobile-panel" id="bds-mobile-panel" aria-label="Mobile navigation">
      <a href="#bds-services">Services</a>
      <a href="#bds-why-us">Why Us</a>
      <a href="#bds-how-it-works">How It Works</a>
      <a href="#bds-reviews">Reviews</a>
      <a href="https://balconydetailing.ca/portfolio/">Portfolio</a>
      <a href="#bds-faq">FAQ</a>
      <a href="https://balconydetailing.ca/privacy-policy/">Privacy Policy</a>
      <a href="https://balconydetailing.ca/terms-of-service/">Terms of Service</a>
      <a class="bds-mobile-book" href="#bds-booking" onclick="if(window.Zenbooker){Zenbooker.showPopupWidget('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true');}else{window.open('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true','_blank');}return false;">Book Online</a>
    </div>
  </header>

  <section class="bds-hero">
    <div class="bds-social-rail" aria-label="Social links">
      <a href="https://www.facebook.com/people/Toronto-Balcony-Detailing/61587934444983/" target="_blank" rel="noopener" aria-label="Facebook">f</a>
      <a href="https://www.instagram.com/balconydetailing.ca/" target="_blank" rel="noopener" aria-label="Instagram">◎</a>
      <a href="https://www.tiktok.com/@balconydetailingtoronto" target="_blank" rel="noopener" aria-label="TikTok">♪</a>
    </div>
    <div class="bds-container">
      <div class="bds-hero-content">
        <div class="bds-eyebrow">Toronto's no water runoff balcony specialists</div>
        <h1>Your Balcony Isn't Dirty- <span>It's Neglected.</span></h1>
        <p>Condo balcony detailing across Toronto using a no water runoff system that keeps your neighbours and leaves your space spotless.</p>
        <a class="bds-btn bds-btn-primary zenbooker-inline-button" href="#bds-booking" onclick="if(window.Zenbooker){Zenbooker.showPopupWidget('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true');}else{window.open('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true','_blank');}return false;">Book Online</a>
      </div>
      <aside class="bds-hero-card" aria-label="Eco system note">
        <strong>Eco System</strong>
        <p>We bring it back to life. <span class="bds-gradient">No water runoff.</span></p>
      </aside>
    </div>
  </section>

  <div class="bds-wave-white" aria-hidden="true"></div>

  <section class="bds-section bds-section-light bds-section-center" id="bds-services">
    <div class="bds-container">
      <div class="bds-eyebrow">What We Do</div>
      <h2 class="bds-heading">Our <span>Services</span></h2>
      <p class="bds-subtitle">Every job gets the same obsessive attention — the difference is the space. Pick yours, tell us the size and condition, and we handle the rest.</p>

      <div class="bds-service-grid">
        <article class="bds-service-card">
          <img src="https://balconydetailing.ca/wp-content/uploads/2026/04/IMG_0719-scaled.jpg" alt="Clean condo balcony after balcony detailing">
          <div class="bds-service-card-body">
            <div class="bds-service-num">01</div>
            <h3>Balcony Detailing</h3>
            <p>Built for standard condo balconies — typically narrower spaces without built-in drainage. We deep-clean every surface, railing, and corner. Final pricing confirmed based on actual square footage measured on-site.</p>
            <a class="bds-btn bds-btn-outline zenbooker-inline-button" href="#bds-booking" onclick="if(window.Zenbooker){Zenbooker.showPopupWidget('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true');}else{window.open('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true','_blank');}return false;">Book the Service</a>
          </div>
        </article>

        <article class="bds-service-card">
          <img src="https://balconydetailing.ca/wp-content/uploads/2026/04/IMG_1189-scaled.jpg" alt="Terrace detailing project before cleaning">
          <div class="bds-service-card-body">
            <div class="bds-service-num">02</div>
            <h3>Terrace Detailing</h3>
            <p>These areas typically experience heavier exposure and require detailed floor and surface cleaning. Pricing is based on square footage and condition, with final confirmation on site prior to service.</p>
            <a class="bds-btn bds-btn-outline zenbooker-inline-button" href="#bds-booking" onclick="if(window.Zenbooker){Zenbooker.showPopupWidget('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true');}else{window.open('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true','_blank');}return false;">Book the Service</a>
          </div>
        </article>

        <article class="bds-service-card">
          <img src="https://balconydetailing.ca/wp-content/uploads/2026/04/IMG_1125-scaled.jpg" alt="Detailed balcony glass and floor surfaces">
          <div class="bds-service-card-body">
            <div class="bds-service-num">03</div>
            <h3>Balcony &amp; Terrace Winterization</h3>
            <p>Seasonal prep to protect your balcony from winter damage. Reduces risk of costly repairs from ice and debris.</p>
            <a class="bds-btn bds-btn-outline zenbooker-inline-button" href="#bds-booking" onclick="if(window.Zenbooker){Zenbooker.showPopupWidget('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true');}else{window.open('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true','_blank');}return false;">Book the Service</a>
          </div>
        </article>
      </div>
    </div>
  </section>

  <div class="bds-wave-dark" aria-hidden="true"></div>

  <section class="bds-section bds-section-dark bds-section-center bds-enhancements">
    <div class="bds-container">
      <h2 class="bds-heading">Optional<br><span>Enhancements</span></h2>
      <p class="bds-subtitle">Every balcony is different. Add what yours needs — specialty add-ons for a restoration-level finish.</p>

      <div class="bds-enhancement-grid">
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/1.png" alt=""><div><h3>Patio Furniture Cleaning</h3><p>Up to 6 pieces included. Additional pieces $10 each.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/2.png" alt=""><div><h3>Interior Window Cleaning</h3><p>Streak-free for up to 6 interior panes. Additional panes $10 each.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/3.png" alt=""><div><h3>Concrete Floor Deep Cleaning</h3><p>Deep extraction of grime and stains to restore your concrete's appearance.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/4.png" alt=""><div><h3>Hard Water Stain Removal</h3><p>Removes mineral buildup on glass. Up to 6 panes. Additional panes $20 each.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/5.png" alt=""><div><h3>Exterior BBQ Cleaning</h3><p>Removes grease and surface buildup for a refreshed appearance.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/6.png" alt=""><div><h3>Tile Rejuvenation</h3><p>Deep treatment to refresh and restore tile appearance. Up to 100 sq ft.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/7.png" alt=""><div><h3>Tile Removal</h3><p>Careful removal of existing tiles to prep the surface for deep cleaning and reassembly.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/8.png" alt=""><div><h3>High Ceilings</h3><p>Extended cleaning for ceilings up to 10 ft high.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/9.png" alt=""><div><h3>Second Level Windows</h3><p>Cleaning for windows up to 20 ft high.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/10.png" alt=""><div><h3>Spider Deterrent Spray</h3><p>Treatment to repel spiders and prevent webs from returning.</p></div></article>
        <article class="bds-enhancement-card"><img src="https://balconydetailing.ca/wp-content/uploads/2026/04/Dark-Blue-and-Gold-Minimalist-Profesional-Home-Decor-Logo.png" alt=""><div><h3>Premium Finishing Scent</h3><p>Natural deodorizing finish for a fresh, clean scent when you step outside.</p></div></article>
      </div>
    </div>
  </section>

  <section class="bds-section bds-section-dark" id="bds-why-us">
    <div class="bds-container">
      <div class="bds-story-grid">
        <div>
          <h2 class="bds-heading">Built From<br><span>Real Experience</span></h2>
          <div class="bds-story-copy">
            <p>Dust builds up. Bird droppings pile on. Grime settles into every corner. Before you know it, the space you are paying for becomes one you avoid.</p>
            <p><strong>Most people stop using their balcony because it gets too far gone.</strong></p>
            <p>I’ve been there myself.</p>
            <p>As a condo homeowner in Toronto, I tried to clean it properly. Quick rinses didn’t work, every time I put it off, it got worse.</p>
            <p><strong>That is when I realized the problem. It’s not effort. It’s the method.</strong></p>
            <p>After more than 15 years in auto detailing, I know what a true deep clean requires. Precision, the right process, and attention to every surface.</p>
            <p><strong>Balconies are not being cleaned properly. They are being rushed.</strong></p>
            <p>That is why BDS exists.</p>
            <p><strong>We don’t do quick washes. We deliver a true detailing level clean designed specifically for condos.</strong></p>
            <p>We use a no water runoff system, so your balcony is cleaned safely without affecting the units below or causing issues with neighbours.</p>
            <p><strong>No shortcuts. Just results.</strong></p>
            <p>The result is simple.</p>
            <p><strong>A balcony you’re actually proud of and want to use again.</strong></p>
          </div>
        </div>

        <aside class="bds-founder-card">
          <img src="https://balconydetailing.ca/wp-content/uploads/2026/03/IMG_2675.jpeg" alt="John Hoang cleaning balcony windows">
          <h3>John Hoang</h3>
          <span>Founder, BDS</span>
        </aside>
      </div>
    </div>
  </section>

  <section class="bds-map-section bds-section-center" id="bds-service-area">
    <div class="bds-container">
      <div class="bds-eyebrow">Coverage</div>
      <h2 class="bds-heading">We Service<br><span>All of the GTA</span></h2>
      <p class="bds-subtitle">From Mississauga to Scarborough, Vaughan to Whitby — if you're in the Greater Toronto Area, we come to you.</p>
    </div>

    <div class="bds-map-wrapper" id="bds-map-wrapper">
      <svg class="bds-gta-map" viewBox="0 0 1000 645" xmlns="http://www.w3.org/2000/svg" aria-label="GTA service area map">
        <defs>
          <radialGradient id="bds-glow-grad" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stop-color="#00d4ff" stop-opacity="0.15"/>
            <stop offset="100%" stop-color="#00d4ff" stop-opacity="0"/>
          </radialGradient>
        </defs>

        <g class="bds-grid-pattern">
          <line x1="0" y1="100" x2="1000" y2="100"/><line x1="0" y1="200" x2="1000" y2="200"/><line x1="0" y1="300" x2="1000" y2="300"/><line x1="0" y1="400" x2="1000" y2="400"/><line x1="0" y1="500" x2="1000" y2="500"/>
          <line x1="200" y1="0" x2="200" y2="645"/><line x1="400" y1="0" x2="400" y2="645"/><line x1="600" y1="0" x2="600" y2="645"/><line x1="800" y1="0" x2="800" y2="645"/>
        </g>

        <ellipse cx="500" cy="350" rx="400" ry="250" fill="url(#bds-glow-grad)"/>

        <path class="bds-region-path" d="M170,320 L180,190 L270,170 L310,200 L320,350 L310,430 L280,470 L180,440 Z"/>
        <path class="bds-region-path" d="M340,50 L370,70 L350,190 L420,200 L460,80 L410,40 Z"/>
        <path class="bds-region-path" d="M460,80 L420,200 L540,210 L570,90 L520,60 Z"/>
        <path class="bds-region-path" d="M570,90 L540,210 L640,220 L700,240 L720,130 L670,70 Z"/>
        <path class="bds-region-path" d="M310,200 L350,190 L420,200 L430,310 L420,380 L370,430 L320,350 Z"/>
        <path class="bds-region-path" d="M420,200 L540,210 L560,310 L530,360 L430,310 Z"/>
        <path class="bds-region-path" d="M430,310 L530,360 L560,310 L640,330 L660,400 L640,470 L590,510 L520,530 L470,520 L420,480 L370,430 L420,380 Z"/>
        <path class="bds-region-path" d="M640,220 L560,310 L640,330 L660,400 L700,420 L760,400 L800,340 L780,250 L720,230 Z"/>
        <path class="bds-region-path" d="M780,250 L800,340 L870,320 L880,240 L830,210 Z"/>
        <path class="bds-region-path" d="M830,210 L880,240 L870,320 L930,300 L940,220 L890,190 Z"/>
        <path class="bds-region-path" d="M890,190 L940,220 L930,300 L980,280 L990,200 L950,160 Z"/>

        <path d="M30,480 Q200,530 400,540 Q550,545 640,470 Q720,440 800,400 Q850,380 990,340 L990,645 L30,645 Z" fill="rgba(6,9,21,.55)" stroke="none"/>
        <path d="M30,480 Q200,530 400,540 Q550,545 640,470 Q720,440 800,400 Q850,380 990,340" fill="none" stroke="rgba(0,212,255,.14)" stroke-width="1.5" stroke-dasharray="6,4"/>
        <text x="500" y="600" fill="rgba(255,255,255,.04)" font-family="'Space Mono', monospace" font-size="14" letter-spacing="8" text-anchor="middle">LAKE ONTARIO</text>

        <g class="bds-hotspot" data-name="Downtown Toronto" data-tag="Core Service Area"><circle class="bds-glow-bg" cx="490" cy="460" r="25"/><circle class="bds-pulse-ring" cx="490" cy="460" r="6"/><circle class="bds-dot-outer" cx="490" cy="460" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="490" cy="460" r="4"/><text class="bds-label-text" x="490" y="488" text-anchor="middle">Downtown Toronto</text></g>
        <g class="bds-hotspot" data-name="Midtown Toronto" data-tag="Central Hub"><circle class="bds-glow-bg" cx="490" cy="385" r="25"/><circle class="bds-pulse-ring" cx="490" cy="385" r="6"/><circle class="bds-dot-outer" cx="490" cy="385" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="490" cy="385" r="4"/><text class="bds-label-text" x="490" y="375" text-anchor="middle">Midtown Toronto</text></g>
        <g class="bds-hotspot" data-name="North York" data-tag="Full Coverage"><circle class="bds-glow-bg" cx="490" cy="270" r="25"/><circle class="bds-pulse-ring" cx="490" cy="270" r="6"/><circle class="bds-dot-outer" cx="490" cy="270" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="490" cy="270" r="4"/><text class="bds-label-text" x="490" y="260" text-anchor="middle">North York</text></g>
        <g class="bds-hotspot" data-name="Scarborough" data-tag="East Toronto"><circle class="bds-glow-bg" cx="720" cy="320" r="25"/><circle class="bds-pulse-ring" cx="720" cy="320" r="6"/><circle class="bds-dot-outer" cx="720" cy="320" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="720" cy="320" r="4"/><text class="bds-label-text" x="720" y="310" text-anchor="middle">Scarborough</text></g>
        <g class="bds-hotspot" data-name="Etobicoke" data-tag="West Toronto"><circle class="bds-glow-bg" cx="380" cy="310" r="25"/><circle class="bds-pulse-ring" cx="380" cy="310" r="6"/><circle class="bds-dot-outer" cx="380" cy="310" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="380" cy="310" r="4"/><text class="bds-label-text" x="380" y="300" text-anchor="middle">Etobicoke</text></g>
        <g class="bds-hotspot" data-name="Mississauga" data-tag="Peel Region"><circle class="bds-glow-bg" cx="250" cy="350" r="25"/><circle class="bds-pulse-ring" cx="250" cy="350" r="6"/><circle class="bds-dot-outer" cx="250" cy="350" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="250" cy="350" r="4"/><text class="bds-label-text" x="250" y="340" text-anchor="middle">Mississauga</text></g>
        <g class="bds-hotspot" data-name="Vaughan" data-tag="York Region"><circle class="bds-glow-bg" cx="400" cy="130" r="25"/><circle class="bds-pulse-ring" cx="400" cy="130" r="6"/><circle class="bds-dot-outer" cx="400" cy="130" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="400" cy="130" r="4"/><text class="bds-label-text" x="400" y="120" text-anchor="middle">Vaughan</text></g>
        <g class="bds-hotspot" data-name="Markham" data-tag="York Region"><circle class="bds-glow-bg" cx="660" cy="170" r="25"/><circle class="bds-pulse-ring" cx="660" cy="170" r="6"/><circle class="bds-dot-outer" cx="660" cy="170" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="660" cy="170" r="4"/><text class="bds-label-text" x="660" y="160" text-anchor="middle">Markham</text></g>
        <g class="bds-hotspot" data-name="Richmond Hill" data-tag="York Region"><circle class="bds-glow-bg" cx="520" cy="150" r="25"/><circle class="bds-pulse-ring" cx="520" cy="150" r="6"/><circle class="bds-dot-outer" cx="520" cy="150" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="520" cy="150" r="4"/><text class="bds-label-text" x="520" y="140" text-anchor="middle">Richmond Hill</text></g>
        <g class="bds-hotspot" data-name="Pickering" data-tag="Durham Region"><circle class="bds-glow-bg" cx="830" cy="285" r="25"/><circle class="bds-pulse-ring" cx="830" cy="285" r="6"/><circle class="bds-dot-outer" cx="830" cy="285" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="830" cy="285" r="4"/><text class="bds-label-text" x="830" y="275" text-anchor="middle">Pickering</text></g>
        <g class="bds-hotspot" data-name="Ajax" data-tag="Durham Region"><circle class="bds-glow-bg" cx="905" cy="255" r="25"/><circle class="bds-pulse-ring" cx="905" cy="255" r="6"/><circle class="bds-dot-outer" cx="905" cy="255" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="905" cy="255" r="4"/><text class="bds-label-text" x="905" y="245" text-anchor="middle">Ajax</text></g>
        <g class="bds-hotspot" data-name="Whitby" data-tag="Durham Region"><circle class="bds-glow-bg" cx="950" cy="220" r="25"/><circle class="bds-pulse-ring" cx="950" cy="220" r="6"/><circle class="bds-dot-outer" cx="950" cy="220" r="8" opacity="0.3"/><circle class="bds-dot-inner" cx="950" cy="220" r="4"/><text class="bds-label-text" x="950" y="210" text-anchor="middle">Whitby</text></g>
      </svg>

      <div class="bds-map-tooltip" id="bds-tooltip"><div class="bds-tooltip-name" id="bds-tooltip-name"></div><div class="bds-tooltip-tag" id="bds-tooltip-tag"></div></div>
    </div>

    <div class="bds-areas-strip">
      <span class="bds-area-chip">Downtown Toronto</span><span class="bds-area-chip">Midtown Toronto</span><span class="bds-area-chip">North York</span><span class="bds-area-chip">Scarborough</span><span class="bds-area-chip">Etobicoke</span><span class="bds-area-chip">Mississauga</span><span class="bds-area-chip">Vaughan</span><span class="bds-area-chip">Markham</span><span class="bds-area-chip">Richmond Hill</span><span class="bds-area-chip">Pickering</span><span class="bds-area-chip">Ajax</span><span class="bds-area-chip">Whitby</span>
    </div>
  </section>

  <div class="bds-wave-white" aria-hidden="true"></div>

  <section class="bds-section bds-reviews bds-section-center" id="bds-reviews">
    <div class="bds-container">
      <div class="bds-eyebrow">Reviews</div>
      <h2 class="bds-heading">Trusted By<br><span>Toronto Condos</span></h2>
      <p class="bds-subtitle">Real client feedback from balcony detailing projects across the GTA.</p>
      <div class="bds-review-grid">
        <article class="bds-review-card"><div class="bds-google">Google Review</div><div class="bds-stars">★★★★★</div><h3>Julie Yoon</h3><p>I had an amazing experience! John and his team completely exceeded my expectations. They were thorough, detail oriented, and professional from start to finish.</p></article>
        <article class="bds-review-card"><div class="bds-google">Google Review</div><div class="bds-stars">★★★★★</div><h3>Keirston Principio</h3><p>The balcony was in rough shape. John came in and handled it properly — no shortcuts, no rushed job. You can tell he actually cares about the end result.</p></article>
        <article class="bds-review-card"><div class="bds-google">Google Review</div><div class="bds-stars">★★★★★</div><h3>Jassika Sharma</h3><p>I had an amazing experience with Balcony Detailing Services. John was incredibly professional, and my balcony feels brand new again!</p></article>
        <article class="bds-review-card"><div class="bds-google">Google Review</div><div class="bds-stars">★★★★★</div><h3>Kevin Crigger</h3><p>A service like no other in Toronto. Easy to book, great attention to detail, and always a pleasure to work with.</p></article>
      </div>
    </div>
  </section>

  <div class="bds-wave-dark" aria-hidden="true"></div>

  <section class="bds-section bds-booking" id="bds-booking">
    <div class="bds-container">
      <div class="bds-eyebrow">Book Online</div>
      <h2 class="bds-heading">Pick Your Service.<br><span>Pick Your Date. Done.</span></h2>
      <p class="bds-subtitle">Select your space, tell us the size and condition, add enhancements, and choose a time. Confirmation is instant.</p>

      <div class="bk-wrap">
        <div class="zen-wrapper">
          <div class="zenbooker-inline-widget" data-url="https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true" style="min-width:320px;height:850px;border:0;vertical-align:bottom;border-radius:14px;"></div>
        </div>
      </div>
    </div>
  </section>

  <section class="bds-section bds-section-dark bds-section-center" id="bds-gallery">
    <div class="bds-container">
      <div class="bds-eyebrow">Before &amp; After</div>
      <h2 class="bds-heading">See the Difference:<br><span>Real Balcony Cleaning Across Toronto</span></h2>
      <p class="bds-subtitle">Swipe through real before-and-after balcony detailing transformations using the supplied BAFG widgets.</p>
      <div class="bds-gallery-grid bds-shortcode-grid">
        <div class="bds-bafg-widget">[bafg id="508"]</div>
        <div class="bds-bafg-widget">[bafg id="514"]</div>
        <div class="bds-bafg-widget">[bafg id="520"]</div>
        <div class="bds-bafg-widget">[bafg id="558"]</div>
        <div class="bds-bafg-widget">[bafg id="567"]</div>
        <div class="bds-bafg-widget">[bafg id="574"]</div>
      </div>
      <p style="margin-top:34px"><a class="bds-btn bds-btn-outline" href="https://balconydetailing.ca/portfolio/">View Full Portfolio</a></p>
    </div>
  </section>

  <section class="bds-section bds-section-dark bds-section-center" id="bds-how-it-works">
    <div class="bds-container">
      <div class="bds-eyebrow">How It Works</div>
      <h2 class="bds-heading">Three Steps.<br><span>Zero Hassle.</span></h2>
      <p class="bds-subtitle">No phone tag. No estimates that never arrive. Book online, we show up, your space is restored.</p>

      <div class="bds-steps-grid">
        <article class="bds-step"><div class="bds-step-icon">▣</div><h3>Book Online</h3><p>Select your balcony size, condition, and any optional enhancements. Pick a date. Instant confirmation — no account, no calls.</p></article>
        <article class="bds-step"><div class="bds-step-icon">✓</div><h3>Receive Confirmation</h3><p>Get your service window and details instantly. Reminder the day before. Text when we're en route. You always know what's happening.</p></article>
        <article class="bds-step"><div class="bds-step-icon">⌂</div><h3>We Detail Your Space</h3><p>Our team arrives on schedule and completes the service. Every surface, every corner, every detail — handled. Walk out and enjoy.</p></article>
      </div>
    </div>
  </section>

  <section class="bds-section bds-section-dark bds-faq" id="bds-faq">
    <div class="bds-container">
      <div class="bds-faq-header">
        <div class="bds-eyebrow">Common Questions</div>
        <h2 class="bds-heading">Before You<br><span>Book</span></h2>
        <p class="bds-subtitle" style="margin-left:0">Everything you need to know — from what we bring to what happens if it rains.</p>
      </div>

      <div class="bds-faq-grid">
        <details><summary>What time will you arrive?</summary><p>We book in morning and afternoon windows. You'll get a confirmation with your time, and we'll text when we're en route.</p></details>
        <details><summary>Do I need to be home?</summary><p>Not necessarily. As long as we have safe access to your balcony, you're good. Many condo residents coordinate with their concierge.</p></details>
        <details><summary>How should I prepare my balcony?</summary><p>Move fragile items and loose plants inside. Large furniture can stay — we work around it. Less clutter means a deeper clean.</p></details>
        <details><summary>Is the online quote final?</summary><p>It's an estimate based on size and condition you select. Final pricing is confirmed on-site. If there's any adjustment, we confirm before starting.</p></details>
        <details><summary>What's included in Balcony Detailing?</summary><p>A full surface-by-surface deep clean — floor, railings, glass, walls, ceiling, and drainage. We remove dirt, droppings, mildew, and grime. A reset, not a rinse.</p></details>
        <details><summary>Are your products safe for pets?</summary><p>Yes. Everything is biodegradable and non-toxic. Safe for pets, children, and most outdoor plants.</p></details>
        <details><summary>What if it rains?</summary><p>Heavy rain = free reschedule. We monitor forecasts and contact you in advance. Light rain doesn't stop us.</p></details>
        <details><summary>How long does a typical job take?</summary><p>Most balconies: 1–2 hours. Larger terraces or heavy neglect: up to 3 hours. We estimate when you book.</p></details>
        <details><summary>Do you need condo board approval?</summary><p>Depends on your building. We carry full insurance and WSIB clearance — we're happy to coordinate with management.</p></details>
        <details><summary>How do I pay?</summary><p>No upfront payment. You only pay when the job is done right. Trusted by clients across Toronto.</p></details>
      </div>
    </div>
  </section>

  <footer class="bds-footer">
    <div class="bds-container">
      <div class="bds-footer-grid">
        <div>
          <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAALQAAAAyCAIAAAB6RmagAAAAIGNIUk0AAHomAACAhAAA+gAAAIDoAAB1MAAA6mAAADqYAAAXcJy6UTwAAAAGYktHRAD/AP8A/6C9p5MAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAAHdElNRQfqBB0UCR4cGjZAAAAay0lEQVR42u1dd3RU1dbf+9w7JZMOBAgJRfyUR2gJJTTlIYgoCIIUQYJiRZ8FxAIWVIooVUV8fogC6qM8BKUICkoVEBEpIVQDCSEQUkifeu85+/vj3JnMTBKMT/O+pSt7ZWXN3HvuKfv87j67nLMHQyKbQvVERADAGFu5fPGgQbcBIhAhIlyTBOfPTZm2+KNPoI7+zMSucY+I0EcMAAABJDKIQPOSR/NomiaIfA8iY6+98lx0dBR44fWrREC+Ro0L3s9BNRARkrcEABEFFfNeQb/Ka0qVKqmuDv97VE0JeQH96yGsGCARVdc1Y0SVaw7mRM1H9p+QWrlbxvR7cQAAEh7+pa5cyfv2u50up1sAcc6tFnObtgldkzsioCwfERHetWunb77ZXo2YCZg8AEBAAAHAvOWNesCvG/4sNkr43fTvLUAA36vqAfrw519/YCVB5QO/EgEiESECyg++SgNq8PJTvmkEUDFAgwkSCYiKr9uIDAyGBLRNSFjxDb0jrS0KAAdBBaf8mFEFb0+eOvvK629dLSzyXYmPbfLmrFciIyIQgJCAQEEmuWZUTiTnuvrOXEuMVZ4/o8vVlDLaNGBXmcivNiJAIGIIVKmwH3oCAI2ICIis4gqTMPF70LsoIwByzuVFVVUBQNd1RVEUpmi65mWLsFgsmqYJISwWs67rOicCVBXFbDY7nU5ZyGI2h0WEqciKS8vcbvd/Nus1pABwNG/afMKTDzduFONlHgIJXddnvvm2ECKQ9RTToMH0VydHRUcaRRkiY06nE5kCJIQQ96WMTBk9XAhRVl5++PDxI8eOHzl2XNf1KvvRJDa2efM4RAUEXcrJybqY7RWt0PK65o0axhxPO1VutyOBNcRyU89uuVfyUtNOel8dDLXZevboFhkRnldQcPRoaklpqcVk6dEjuVmzOF3Xf0nPOHz4mM71Zk2bduva+eDBnzOzslTV3KVz4g0tm3+74/shg27ftWf/qTO/EFGbhFaDBvTf+t3OY6kniCgiIvyVl541qyZN0y5kZe/Zuz/txGlBdEuvnmNGDVNNqtmsIsKCdz+8Z8SQltc1Z0xlCjLEPd8fmPf2IpvN9u6CNwqvFk15ZYYQAhHH3Te6XbuEZ1+Y+tgj43rd3P3piS/m5uUTQFho6CdL3vn8yy07dn2//KN3z5+7OGfewqxLlwb0v/WRh8cMv+chj6Z379b52UmPt4iPR4a5eVcfHv/M5ZwrchX6VUXw94IjpkH0Hf37NG/uU1EJADVNe3/xsoCFk4iIQkND+vfvG9u4oZ94DBDR8hF5ZeyYkWVl5Vu++W7GrAUZmReC5AcR3Z8yatKEh3Jy8xwOd3h46Kuvz123fhMAWM2W+bOnd0tOnP7G20uXr3BrnubNmq5ZtWTL19vH3P+4FAw3tLzuzVkvd+2SdOaXjKjIqLcXLv5yw+bZs6YOGXzH8bQT0VH1YmNjlny8Yva89zonJS6Y8/q5jAuDhqYAwX0po27umbxj9/7EpPb3jBx61/D7PG7PjNdfRKJln6yW/Q8NtY1/ZGxGZvaPPx4aMvj2ZyY8+vyU6V9u2NymTetBd/ZbsfoLl9NNiE6nK/tSDmNs9Mghmq7/a8Xa8xmZiMozE/4xZPBtLpf26Yo1aSdOEdGN/9Oye3ISY0pCqxu6d+0YarMRAQIwxjoktj2Semr/Dwe7dO54U8/uTMFJz0+NianfoX07BNbyuuZL/nd+2vHTU16elZef3zGxnc658a7WzvoSAA4pKQMlhBckQcUA/ERw1et00Nfw8LCRw+/q3Cmx34Dhubn5Qf1QTIqqWBe+9/H2Xd8vXjRn4IBbN27+RtO0qKiIjoltFZWNHH7Xps1bsy/nMIaqqlhDzIyAEGw224wZL/fp3eupiVO2btsdERVeVFTSoX3bEcMGLvrn8kUfLA2zWae8MHHc/fesXrNeCIHIkjq0GT1q2KpVa4UQjDEhxMfLVmxZ/+krLzzz2ep1PXp0+scTU/IK8iVqdU0Xgu/f/9NTEyfHNKj37xUfPv3EQ1s2bwPA4tKymbMWFBWXyCGcOHk6NNR2S9/eIPQ3575bXm6Pbdxw9Mi7Tp0+FxUZ3rNbctqJU5InjKlApAup1zFEIADOOQAyhkAgOHk0z91D7lj+6WoAYAiE1LNHcmR4xFtzFx1NPQ4AqWknCUAyAWtH86jRMg+VtHdEn2L1G/qFiNe3bPH4Iw9UpY0SMW53OR12JwArLS3lnANhx6QO5Y7yNWs3d2if0KF9AhAJAYJIQVWqpW0S/pbcpX3ayVP//nxjQWHB+XOZRUVFXbskaR596fKVxcXF2Zdzl326KiIiPKHVDVyQIDp3LnP8gykN6jfQPG4EQsDDh4/t++HwvSlDZ74+JT09c9eefb4OC0EAqChIgnLzCjZv2d76bzdERUdzoUdHRLz4wsTpUye/MOnJqIhIyQpd0xREBCSirl07N2oYs23bzt3f/3Drrb0UpgCAIJKmnxCEKDUSOX4SJBRFAQSdxNrP1x8+kvrMhPGKSQFgDPC6Fk3z8guyLmYDwJh7R0x5/unhdw0StamQ/oop63Q6S8vKdZ1XMliQSNgdDrvd7rA77Maf3eFwOBwOu91ebnfY7Y5yu8PtdvuhiohozL3DVFUJRA1wIcyqaeHbbxz9eWerVi23fbubiJDB2JThB348/PHylTl5+WNGDzebzATEkCGT9izUqxcZFhpy/nyWzj3g1eUbNWxYVm4vKysHAALKy8t3udz16kfpuiZATJ02R9M9M6ZNNplMAAhIGufPvzgNUL2pZ/J773/sEwayxwjEFKPmopISs8lksZoFF8gwKjJCNakC0Wtek657ABkiMsaG3z3YbDbl5OZdzLrUrVtSu7atZRmGiICCa4DIGDNMWyGABEOpGmNOzpUpU2clJyeNGj6EMWAApaXlVovZarUAQHhY6JhRQ+++e4DPFKoNcKjXuOdwOO5/+OntO/boOg8ADQARXcjK7tqzv6qq0uZiCouNbRRqC0FAQhBc5OTmORzOxo0aPvHYuIceSAE0JERkRERMTIOcnCv+FYLQNZ1PfHbq+vVbJk14/L13Z/297126Lm7t0ys7+9LsmS+F2ax9b7n5f65vwbkgQlVRJFSv5OQVFduTEhMiIyJLSstURSWgtBOnHnxgVNs2rX84eEhlrEunjlazOf3chTCbjREILsY/MXnDumWhttCrVwsRGRKc/SV929YdffrcdODAzwBAIIU9MIYIzGqxhtlCo6Iiht414Fjqycs5OYKopKz8rXnvFRYWIoLT5ZZWDwkBAMjw+pYtenTvePHipUcfTuGciNPI4YNT006CNHsR3B5NVbBpfJzL4/a43UXFpUDMpJqk/0NV1RMnzsye897sWVM9bo9iNm39dtdTTz70wnNPLvn4X1u37Rh85+2qohAAwq+7Jf8AcAQDkKHm0TweT5CaiYgASAROl9O3QLRo1mz92k/i45p49VMaOmLct9t3l5aWfrR05b2jhttsIeB1mYRYLP7tIAAXpChKUod2TrujU1L7cns51/ioe4YWFRXNmPUOFzzMZnv+2SdTxoxY/skqQLzxxpYL5s5UFLZs+crpM+e98tKE9WuXH/o5rUmThlu+3v7N1u0jhg1a9tHbu/b8GB5uS+6SuHHT1p+PHO3VozsgAMNjqWmz5y6a9tpkxuQiAABotzvAu1oiEBAQgtRLbunVfeP6zxo3alBUWDRh0mu6zjnnDepHfbFmmeAcEeYtXLxixedAwuP2kA0QsG/vXuXljsFDxl64mE1Ejz86btzYe1as/sLt8ng0jYgcDqfC1E+WLSKiI0dTH3psUmFRsVtz65wXFBTaHS5EWP7p6uTOid27J5tN5tNnfpn4zNQXnnvirg3/UhT16tXCLVu+Qwhyr9QaOII1Sq9hL4Wkf5l69aI7d0wsKi7Sdc4Yi4+PGzZ0QNP4OABAZILE1YKi/Qd+ko/ouh5owRJUQrqu60T00IOjH3xgVElx2esz5uZdvdrnlh679x78csNmWSYh4cakpA5i2YqSUnuYzTZs6J2c881fbVuxaq3D4Xp5yoQH7h+VeuJEud1RWl7+/JRp016dPHjgbS6X85ttO2e+scDlcufk5u7b+1NOzhUiWrn6i/r16zduGONyOGX9O3fuc7mcpWWlPswigMvtWbb83xrXNU0rLCxe9+Wm8xmZAHDs2PFF7y/lgkgQkJ7+SwYAaJq2dNnKiIgIl9udmXVh+sx5l3KuyFduw6ZvOCeP2711266zZ89zLrZu25GfX8A513U9JyevrLRs2oz5OVdyi4pLJk56OTPzAuecI7w09c12bRNKykqF4Ju2bD10+GjX5M6httBDP/18Jj0dakdmGAzwj6106ZT06dJFzZrFy68Oh2P0fY99t303Y2zVp4sHDujnQ4/L5bpaWKzrGglCxPCI8KjICGZ4hNDj8bw6bfZ7//wIAIgoofXfdm5bFx4e7qs2ueftGZkX/PvRJLZxi/g4DkQELrf7zNl0t9vdtk3rkuLSi5cuyTING8Q0iKl37lxm69atAAQJECQyM7PKyu2M4fXXXRcRGV5QcDXrYrYgQqAG9es3jY/TdZ51MbuktIQITCZTvejowuJiXdMAwGKxWC3m0rIyKTFVVTWpJqfbCQRIhqsbEUMsVp10wUk6sgyZ4tXCpKNNKuzSB0pIfm9WzchbmqoIXVXtKZByvpYWFEnX0jkMJ5SxFgTcslqtcU0aB48MgIjOnct448131m3YJI0saasZsRkvIisP6PLlnMs5VyTffSNOO3HKjymYV5Cfm5+PCEePpXqvG1JICDqbng4+jzsAABRcLSy4WujtGACArut5+T4rmtxut9SX5VNc13VNlw5uOcHSw+t0uwL6aihPFdERpArnMiHIeEoVXn+vVRLsKfbDURVPUYXDncDPfe7zKPwWEP4mCrBWqorkVMQK4Jq3fC6vpk2bPP/cPzp3SvTzWwevI4JEcGXGUk++eIEv/oaIXmdpZVh5PdtGjNBfbZIRIt+Y0BczIr8CPiYb5Sr8SV5fTuDL6jXqvb3zXsDAWFwAh7xxQe8UYzAzsaKs97u/18AX0KjSnYH/JXBUbrbCmVHF0A1eSxb5xmCxWBJat1q3+uO4uCYVJYODnHitNqHizTL+Vxk6qyJgFiDijMCKEb3zwrca/c2rZcsgWEDH/Qt5VWojYEZA3ohKQMsS0OQVvAG9rWboVUuS6ocMAeVrhdSaFKqMDLvdnnMlT3ADIYxh/XrRMkYvKTo6euSwQW8vXAzel7JWV8cqGebDtbSu0WuHVBFeAwBjEhkAIBAjEECArLpe+wcHAivxxRoNvaS2A+u1RzUCB1TCx779Bx98ZGJxaQkYzgC1W5dOy5a8ExfvkxaQlNje/3n/yv4LMEEAk0lt3yahaYv4Kzn5R48dd7lcDLBTx8To6EjG2Okz6ZkXslRV7X1Tz6h6kR6P69Tp9PMZF0wmtV/f3qnHTlzIzkbEcWPv2bDpm8Ki4qTE9pGREbt27wUAq9V6a5+be/fqmZdX8OHSz4qLSxrGxDzz9HjVZFJVdvhI6mcrPg+xWlPuHdG61Q0eXVu5cu3xk6drf9B/MNXIfU5ElaOpAoQQggiIgHP9x0M/px4/6f9IXGwjqEbk+QzjWiIJ5TGjR8yYNqVB/Xp33t43Pi4WAGw224cfzO/dq2f7tq3r16+HBGFhoTOnT27SuFH3rl327NzYr19vzvmoEUOee/YfkeHh7dslTHjqMbvDCQAdE9sNvKMvEERHRX32yfsTnxq/Z++BvILCiIgIJIiKirxzQL9du/Z+u3338bRTBNDrph7D7x60acu3W7ft1Dj/nSP6f6FqJYd3G5KhrHk8Hl3XGWMkiEB4PB5pxBIAkEBkRKT7hfURERVF+hnNFpPJrEqLT1YYuAHA2OUQYrEiQ8aYd/OZXN6ZohhXpFMaERWmICJTmKIwVVGZQagoyoWsiwVXi6SwDw8LNVssTofji41fZ2RmAUh/J547n1F4tTgjI1Oq/pzE2fTzWRezxz86pnFMA03T16xdv2DujDWfb+jf75Z16za5XC5E1LmOCiOgjp063HpLj+H3PLp95/eGLYEgBA8NtQ4ceJvVYl2xai0Anc/M1HU+ZfLTZ06fXfTBUjlSs9k0ctiQmIYx0nWkmlQFmaKqUp8VQiCCEIKIiARDVXrlpSMOABRFIfJpxOL8+azVa9ZB1QZwbYJDurrlTBHRS6/OemveIqnJE0BZeXm53W5gBxkDBLnbJVCXUhXWrGl8yr0jLGaLb/eWEGR3OgLaQuzetUu3bp0ZopDRDiIiYSh6DDkXBCC4IBK6rkuzRBeC60IxtAISgrjgpWVlBVcLJbM+Wvavixcv9+yRPO6+lLVfbFy8ZDkKAUQ33tAyL7rw4KEjAMWCk0k1jU0Z0btXt3nz/3ftF18BwO7vD+zd98OokUM6dUoclfKoYehyblFVRHA6XUTQoH6Dio1ciEIIl8u95KPPCCj70mUETD+XkfLA440bNry9f593FswYOHgMAGiavn3HHkVRBAnZSeG3zdGQxEJ4rSwSFVCo2DRpLPFE3pB9belz15AcYLWGvD1nRmlZedAmTWNXnJ8SLoSYM38hBa4hCNi/f593506PiYnxOQYQ0e12FxYWBzW3b/+B/QcO+rVSrUu4Wv1O7tzzY5bZZNrw1dcbvvr6ifEPdEpsBwACARj78KMV6RnnARgCQ0TO+WvT5r4zf2bvv9/8zrsfAlFxScnadVvmvDU1Ly/v4sVLhi+DSFFMAHj06PETpzMmTRy/74cDbdu0PnX67IWsbAkSh8vJAKwWCwL06N61W7cuK1d8znXNhIqv8zm5udeckZr6LSQz/f/XLjhIahBeViNjzZvH17Cj9evVC9qSR0ANoqNjY2ONrZMSVQhHjqVV1mBIhiXB5/QJ3koLv/p+BNkgRCNH3v3Ywyk5eQVxsY1fnzYHCDjnTqfjy3XLSIhV/97w1tx3PLpWbre73a458xcu+ef8OwbcuvaLTQi0a8++w0eOpR4/I99mRCgpLsvNzQMAu8M+dOjYCU89vGL5B7m5+a/NnAcA9nJHWtrpqVMmapo4fTZ99rx37XZ7yxbxixfPz8vNf2Xa7CBHpz8EAqf2WmP0L+n/ctaS5Ahwn3dK6vDZsvebN2/q13XyxicrNW+8pyhF+tPPvHT7bX3vHNDP5ys8eOjIsk9WffDeHH++lJaWDRl+38GfjtTUc/P7HIDhYWE2W0hJSanL6wlVFIUxBkRccCEICVBhcpmXK7qo8FYFyS7/rvhuVtm/Svv2/DxxvzLc3yIDaklg+CjYQwpeX57PjejTFfy8jV7++JEgr3/Xz6NHQlYIAOByudZv/Lp7rwEHD9UYGfC7kAEAZeXluXn5LrcbvBPDOdc0TdN1IQx/l9SOEVFCxM+te42uXMNxDEG+OO8FrMlE/qbJrm3XUcCyIoTgUhEiAd59G4wxAxMMvfAI3BJGSCQ41wGC95BKduu6nnE+a+NXW2cvWOgXFv+v+sTq6D+gAHCcy7jw9MQXbSFWLgi9AQ7GGBIJQoYggBBAeM8MSQOTMSRBqWknBw/s718b53zXnn2jUh5xuT3Z2ZfSz12QsdD/squ0jv5jCgBHWVn5zt17KxdijL324nM9b0qW1jaR2Lv/p9lzF9odDt/hgPDwsLi42MDayi5dzrl0Ocf47h+6rOXFso7+EAoyZau2EhExoU2rbl07+2Y0Pj6+UcMYl8sNAIrCrBbrjTde375dgn8VJ06dDaylwpipQ8afgmoaWwnCTXxc7NgxI3wWZvChQgDOxZrPv/z/Hl0d/S6qETiqfNEr29zGZwAA2P39vuMn/nyhpjryp5qH7KuITVdZWAiRfi7jlVff/POGqutIUk2XlStXci9kZcugBgTKCenKEEK4Ne3kqbM7d+35+usdl3Nz69SKPzvhtZO3SCKi8LCwkJAQxKoNDSLinLvcHqfTSSTqfBh/DaoROK5NFSk96gzUvxb9AZtuKqulddrGX4P+AHBUhkKd/Phr0B8pOeroL0a1u5ezjv7UVAeOOqqW6sBRR9VSHTjqqFqqA0cdVUt14KijaqkOHHVULdWBo46qJeafQ5JIBCWj/cPaqTjp4L9BWZ5Ar8gUD2Bscv9jGgugoIMwUJE+gqreaE6+B6tKik8yxULQfuvA1oJS6/sX9s/6Xf1Aqrrn98MBVQzsGteC2q22gYoqVJPJhACqqgKQpmmMoaqaffwwTiKB/JkEj1k1cTLOSNZklvw7xTkXgsxmExdCpq8wDgcYyTOMXAkCSAgBxBEVBCQgk6IwhQGCIO/Bp2uSrmuIzKSoMqUQF8YPOnCdqyYVABhDv2nynr3xbqhGYN6DFpJ7KLdbEwHnHL3p6M0mlbwTLjg38jzJ8w1CZuZkqqoIITjnRMRAQcYYA6Yo4H+iSfYBjRSUuq4zhpxAdlpwIbPYKowxxmTmNERUVCZTo/uqMj6jL31QAJzkoeaK44AyBTuiFAcEjAvOCOW5DIUpggQiqgpjyJApzGIxh5DV5XKpKjOZLQQCvTmf5AYOTVNNTNWEUFVWQ3D49gjJXjhdLgCw2UIE54pq0jRdGOF99B2ZEUBc04CQMVXi0mpSTGYTIePEhS5+tUEhTC6X22wxM4aKqgKRzgUn8rg9VqsVERRFEUaOHt95LR9MkQCBBJIgZDItja7rxvEWDzBgjCkAFGK1AAMuBBAIwbkQgogxBQA8bjcJoSioKCwkJMTtcno0jQEwBiaTSVEVRVH8p1HmxEJEIsF1nQCAKbqucxK6hytMYQzNZhUVBdxu4BwRzFary+WW0stPKPui4vKMQAU4AABAGM0gAlGIxYIMOecEggvw6MCQyS6pJlXnXGUKAyR56kTTdAaK1WLVNI3rGgKTFcmzJwCgmtTfKjAqjo4hMsYsZrMg4XG5FFXVdd1kUhnz5jLypi2UUEECFBWpbcGX/urXGxSMKWaz6na5kRhxDgpTjIP6RhkCQmDeE3tkHP5HhkAAxIgAGDEFgZjkrdE48xtNBfQZgnHI37tpwch9S6TruhBcUVVERogkQFVMJIwDQQozJsvXeSnChSBAIARB4D1KDYJI0zVBUpAo6GOM39h9vyVCZPw4SdD5oOCNNjKfJjAiIY8koXehl4nv/g8FlcbLpq9e8wAAACV0RVh0ZGF0ZTpjcmVhdGUAMjAyNi0wNC0yOVQyMDowOToxMyswMDowMH57Wu0AAAAldEVYdGRhdGU6bW9kaWZ5ADIwMjYtMDQtMjlUMjA6MDk6MTMrMDA6MDAPJuJRAAAAKHRFWHRkYXRlOnRpbWVzdGFtcAAyMDI2LTA0LTI5VDIwOjA5OjMwKzAwOjAwK/7ebgAAAABJRU5ErkJggg==" alt="Balcony Detailing Services logo" style="width:190px;margin-bottom:22px;">
          <h3>Balcony Detailing Services</h3>
          <p>Toronto's dedicated balcony cleaning and restoration specialists. Serving the GTA with professional-grade detailing care for every outdoor surface.</p>
          <div class="bds-footer-social" aria-label="Social links">
            <a href="https://www.facebook.com/people/Toronto-Balcony-Detailing/61587934444983/" target="_blank" rel="noopener" aria-label="Facebook">f</a>
            <a href="https://www.instagram.com/balconydetailing.ca/" target="_blank" rel="noopener" aria-label="Instagram">◎</a>
            <a href="https://www.tiktok.com/@balconydetailingtoronto" target="_blank" rel="noopener" aria-label="TikTok">♪</a>
          </div>
        </div>
        <div><h4>Services</h4><ul><li><a href="#bds-services">Condo Balconies</a></li><li><a href="#bds-services">Decks &amp; Patios</a></li><li><a href="#bds-services">Pressure Washing</a></li><li><a href="#bds-services">Deep Surface Cleaning</a></li><li><a href="#bds-services">Seasonal Maintenance</a></li></ul></div>
        <div><h4>Company</h4><ul><li><a href="#bds-why-us">Why BDS</a></li><li><a href="#bds-how-it-works">How It Works</a></li><li><a href="https://balconydetailing.ca/portfolio/">Portfolio</a></li><li><a href="#bds-reviews">Reviews</a></li><li><a href="#bds-service-area">Service Areas</a></li><li><a href="#bds-faq">FAQ</a></li><li><a href="https://balconydetailing.ca/privacy-policy/">Privacy Policy</a></li><li><a href="https://balconydetailing.ca/terms-of-service/">Terms of Service</a></li></ul></div>
        <div><h4>Contact</h4><ul><li><a href="tel:+16472978822">(647) 297-8822</a></li><li><a href="mailto:info@balconydetailing.ca">info@balconydetailing.ca</a></li><li><a href="#bds-booking" onclick="if(window.Zenbooker){Zenbooker.showPopupWidget('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true');}else{window.open('https://widget.zenbooker.com/book/1771520908264x163171118022798370?embed=true','_blank');}return false;">Book Online</a></li></ul></div>
      </div>
      <div class="bds-legal"><span>© 2026 BDS – Balcony Detailing Services. All rights reserved. Toronto, Ontario.</span><span><a href="https://balconydetailing.ca/portfolio/">Portfolio</a> · <a href="https://balconydetailing.ca/privacy-policy/">Privacy Policy</a> · <a href="https://balconydetailing.ca/terms-of-service/">Terms of Service</a></span></div>
    </div>
  </footer>
</div>

<script src="https://cdn.zenbooker.com/widget/latest/zenbooker.js" type="text/javascript"></script>
<script>
(function(){
  var root = document.querySelector('.bds-page');
  if(!root) return;

  root.querySelectorAll('.bds-before-after').forEach(function(card){
    var range = card.querySelector('input[type="range"]');
    if(!range) return;
    function update(){ card.style.setProperty('--pos', range.value + '%'); }
    range.addEventListener('input', update);
    update();
  });

  var tooltip = root.querySelector('#bds-tooltip');
  var tooltipName = root.querySelector('#bds-tooltip-name');
  var tooltipTag = root.querySelector('#bds-tooltip-tag');
  var mapWrapper = root.querySelector('#bds-map-wrapper');

  if(tooltip && tooltipName && tooltipTag && mapWrapper){
    root.querySelectorAll('.bds-hotspot').forEach(function(hotspot){
      hotspot.addEventListener('mouseenter', function(){
        tooltipName.textContent = hotspot.getAttribute('data-name') || '';
        tooltipTag.textContent = hotspot.getAttribute('data-tag') || '';
        tooltip.classList.add('visible');
      });

      hotspot.addEventListener('mousemove', function(e){
        var rect = mapWrapper.getBoundingClientRect();
        var x = e.clientX - rect.left + 16;
        var y = e.clientY - rect.top - 50;
        if (x + 190 > rect.width) x = e.clientX - rect.left - 200;
        if (y < 0) y = e.clientY - rect.top + 16;
        tooltip.style.left = x + 'px';
        tooltip.style.top = y + 'px';
      });

      hotspot.addEventListener('mouseleave', function(){ tooltip.classList.remove('visible'); });
    });
  }

  root.querySelectorAll('.bds-area-chip').forEach(function(chip){
    chip.addEventListener('mouseenter', function(){
      var name = chip.textContent.trim();
      root.querySelectorAll('.bds-hotspot').forEach(function(h){
        if(h.getAttribute('data-name') === name){
          var outer = h.querySelector('.bds-dot-outer');
          var inner = h.querySelector('.bds-dot-inner');
          var label = h.querySelector('.bds-label-text');
          if(outer){ outer.style.fill = 'rgba(0,212,255,.55)'; outer.setAttribute('r','14'); }
          if(inner){ inner.style.fill = '#ffffff'; }
          if(label){ label.style.fill = '#ffffff'; }
        }
      });
    });

    chip.addEventListener('mouseleave', function(){
      root.querySelectorAll('.bds-hotspot').forEach(function(h){
        var outer = h.querySelector('.bds-dot-outer');
        var inner = h.querySelector('.bds-dot-inner');
        var label = h.querySelector('.bds-label-text');
        if(outer){ outer.style.fill = ''; outer.setAttribute('r','8'); }
        if(inner){ inner.style.fill = ''; }
        if(label){ label.style.fill = ''; }
      });
    });
  });

  var mobileToggle = root.querySelector('#bds-mobile-toggle');
  var mobilePanel = root.querySelector('#bds-mobile-panel');
  function bdsSetMobileMenu(open){
    if(!mobileToggle || !mobilePanel) return;
    mobilePanel.classList.toggle('is-open', !!open);
    mobileToggle.setAttribute('aria-expanded', open ? 'true' : 'false');
  }
  if(mobileToggle && mobilePanel){
    mobileToggle.addEventListener('click', function(){
      bdsSetMobileMenu(!mobilePanel.classList.contains('is-open'));
    });
    mobilePanel.querySelectorAll('a').forEach(function(link){
      link.addEventListener('click', function(){ bdsSetMobileMenu(false); });
    });
    document.addEventListener('keydown', function(e){
      if(e.key === 'Escape') bdsSetMobileMenu(false);
    });
  }

  var themeToggle = root.querySelector('#bds-theme-toggle');
  var themeLabel = themeToggle ? themeToggle.querySelector('.bds-theme-label') : null;
  var themeIcon = themeToggle ? themeToggle.querySelector('.bds-theme-icon') : null;

  function bdsApplyTheme(theme){
    var isLight = theme === 'light';
    root.classList.toggle('bds-theme-light', isLight);
    root.setAttribute('data-theme', isLight ? 'light' : 'dark');
    if(themeToggle){
      themeToggle.setAttribute('aria-pressed', isLight ? 'true' : 'false');
      themeToggle.setAttribute('aria-label', isLight ? 'Switch to dark mode' : 'Switch to light mode');
    }
    if(themeLabel){ themeLabel.textContent = isLight ? 'Dark' : 'Light'; }
    if(themeIcon){ themeIcon.textContent = isLight ? '☀' : '☾'; }
  }

  var savedBdsTheme = null;
  try { savedBdsTheme = localStorage.getItem('bds-theme'); } catch(e) {}
  bdsApplyTheme(savedBdsTheme === 'light' ? 'light' : 'dark');

  if(themeToggle){
    themeToggle.addEventListener('click', function(){
      var nextTheme = root.classList.contains('bds-theme-light') ? 'dark' : 'light';
      bdsApplyTheme(nextTheme);
      try { localStorage.setItem('bds-theme', nextTheme); } catch(e) {}
    });
  }

})();
</script>

```
