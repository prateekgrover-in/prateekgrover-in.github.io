---
title: "University of Central Florida, Research Intern"
date: 2021-12-01
_build:
  list: never
features: ["-toc"]
---

<style>
.detail-header { margin-bottom: 1.5rem; }
.detail-header-inner { display: flex; justify-content: space-between; align-items: center; gap: 1.5rem; }
.detail-header-left { flex: 1 1 0; min-width: 0; }
.detail-org { font-size: 1.35em; font-weight: 700; letter-spacing: -0.02em; color: #111; line-height: 1.2; margin-bottom: 0.3rem; }
.detail-sub { font-size: 0.8em; color: #999; margin-bottom: 0.3rem; }
.detail-role { font-size: 0.92em; font-weight: 500; color: #444; margin-bottom: 0.15rem; }
.detail-duration { font-size: 0.78em; color: #bbb; letter-spacing: 0.01em; }
.detail-header-right { flex-shrink: 0; }
.detail-header-right img { max-height: 50px; width: auto; display: block; }
.detail-tags { display: flex; flex-wrap: wrap; gap: 0.35rem; margin: 1rem 0 1.2rem; }
.detail-tag { font-size: 0.78em; padding: 0.25rem 0.75rem; border-radius: 3px; background: transparent; color: #232323; text-transform: uppercase; letter-spacing: 0.04em; border: 1px solid #232323; }
.detail-section { margin: 2rem 0; }
.detail-section h3 { font-size: 0.72em; text-transform: uppercase; letter-spacing: 0.1em; color: #bbb; margin: 0 0 1.2rem 0; padding-bottom: 0.5rem; border-bottom: 1px dashed #ebebeb; }
.bullet-list { list-style: none; padding: 0; margin: 0; }
.bullet-list li { padding: 0.35rem 0 0.35rem 1.2em; position: relative; font-size: 0.93em; line-height: 1.6; color: #333; }
.bullet-list li::before { content: "•"; position: absolute; left: 0; color: #aaa; }
.tech-chips { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 0.5rem; }
.tech-chip { font-size: 0.8em; padding: 0.2rem 0.65rem; border-radius: 3px; background: #232323; color: #fff; font-family: monospace; }
.back-link { font-size: 0.85em; color: #7e7e7e; text-decoration: none; display: inline-block; margin-bottom: 1.5rem; }
.back-link:hover { color: #232323; }
.note-box { background: #f9f9f9; border-left: 3px solid #232323; padding: 0.8rem 1rem; font-size: 0.88em; color: #444; margin: 1.5rem 0; line-height: 1.6; }
.detail-graphic { margin: 0 0 1.5rem; border-radius: 6px; overflow: hidden; height: 200px; position: relative; }
.detail-graphic svg { position: absolute; top: 0; left: 0; width: 100%; height: 100%; }
</style>

<a class="back-link" href="/#experience">← Back</a>

<div class="detail-header">
  <div class="detail-header-inner">
    <div class="detail-header-left">
      <div class="detail-org">University of Central Florida</div>
      <div class="detail-sub">Center for Research in Computer Vision (CRCV)</div>
      <div class="detail-role">Research Intern</div>
      <div class="detail-duration">Dec 2021 – May 2022 &nbsp;·&nbsp; Orlando, United States</div>
    </div>
    <div class="detail-header-right">
      <img src="/ucf_crcv.png" alt="UCF CRCV">
    </div>
  </div>
</div>

<div class="note-box">
This work formed my bachelor's thesis at BITS Pilani, <em>Towards an end-to-end solution for object segmentation and tracking in biomedical imaging</em>.
</div>

<div class="detail-tags">
  <span class="detail-tag">Research</span>
  <span class="detail-tag">ML / AI</span>
</div>

<div class="detail-graphic" id="ucf-graphic">
<svg viewBox="0 0 800 200" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <radialGradient id="ucf-bg" cx="45%" cy="45%" r="65%">
      <stop offset="0%" stop-color="#fdf5f5"/><stop offset="100%" stop-color="#ffffff"/>
    </radialGradient>
    <filter id="ucf-glow"><feGaussianBlur stdDeviation="3" result="blur"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
  </defs>
  <rect width="800" height="200" fill="url(#ucf-bg)"/>
  <!-- ═══ LEFT: INPUT EMBRYO + MASK ═══ -->
  <rect x="16" y="10" width="140" height="130" rx="4" fill="#fafafa" stroke="#dc2626" stroke-width="0.6" opacity="0.4"/>
  <text x="22" y="22" fill="#999999" font-size="6" font-family="monospace" opacity="0.5">input: mouse embryo</text>
  <!-- Faint embryo shape -->
  <ellipse cx="86" cy="78" rx="48" ry="40" fill="#dc2626" opacity="0.035"/>
  <ellipse cx="78" cy="72" rx="22" ry="18" fill="#dc2626" opacity="0.025"/>
  <!-- Segmentation mask patches, outer ring (pink) -->
  <rect x="50" y="42" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.5" rx="0.5"><animate attributeName="opacity" values="0.25;0.6;0.25" dur="3s" repeatCount="indefinite"/></rect>
  <rect x="63" y="42" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.5" rx="0.5"><animate attributeName="opacity" values="0.25;0.6;0.25" dur="3.3s" repeatCount="indefinite"/></rect>
  <rect x="76" y="42" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.5" rx="0.5"><animate attributeName="opacity" values="0.25;0.6;0.25" dur="2.8s" repeatCount="indefinite"/></rect>
  <rect x="89" y="42" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.45" rx="0.5"><animate attributeName="opacity" values="0.2;0.55;0.2" dur="3.5s" repeatCount="indefinite"/></rect>
  <rect x="50" y="55" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.45" rx="0.5"><animate attributeName="opacity" values="0.2;0.55;0.2" dur="3.6s" repeatCount="indefinite"/></rect>
  <rect x="89" y="55" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.45" rx="0.5"><animate attributeName="opacity" values="0.2;0.55;0.2" dur="3.1s" repeatCount="indefinite"/></rect>
  <rect x="50" y="68" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.45" rx="0.5"><animate attributeName="opacity" values="0.2;0.55;0.2" dur="2.6s" repeatCount="indefinite"/></rect>
  <rect x="89" y="68" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.45" rx="0.5"><animate attributeName="opacity" values="0.2;0.55;0.2" dur="3.4s" repeatCount="indefinite"/></rect>
  <rect x="50" y="81" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.45" rx="0.5"><animate attributeName="opacity" values="0.2;0.55;0.2" dur="2.9s" repeatCount="indefinite"/></rect>
  <rect x="63" y="81" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.5" rx="0.5"><animate attributeName="opacity" values="0.25;0.6;0.25" dur="3.2s" repeatCount="indefinite"/></rect>
  <rect x="76" y="81" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.5" rx="0.5"><animate attributeName="opacity" values="0.25;0.6;0.25" dur="3.7s" repeatCount="indefinite"/></rect>
  <rect x="89" y="81" width="11" height="11" fill="#f472b640" stroke="#f472b6" stroke-width="0.4" opacity="0.45" rx="0.5"><animate attributeName="opacity" values="0.2;0.55;0.2" dur="2.7s" repeatCount="indefinite"/></rect>
  <!-- Inner cyan mask -->
  <rect x="63" y="55" width="11" height="11" fill="#06b6d450" stroke="#06b6d4" stroke-width="0.4" opacity="0.55" rx="0.5"><animate attributeName="opacity" values="0.3;0.65;0.3" dur="3.8s" repeatCount="indefinite"/></rect>
  <rect x="76" y="55" width="11" height="11" fill="#06b6d450" stroke="#06b6d4" stroke-width="0.4" opacity="0.55" rx="0.5"><animate attributeName="opacity" values="0.3;0.65;0.3" dur="3.2s" repeatCount="indefinite"/></rect>
  <rect x="63" y="68" width="11" height="11" fill="#06b6d450" stroke="#06b6d4" stroke-width="0.4" opacity="0.55" rx="0.5"><animate attributeName="opacity" values="0.3;0.65;0.3" dur="2.9s" repeatCount="indefinite"/></rect>
  <rect x="76" y="68" width="11" height="11" fill="#06b6d450" stroke="#06b6d4" stroke-width="0.4" opacity="0.55" rx="0.5"><animate attributeName="opacity" values="0.3;0.65;0.3" dur="4.1s" repeatCount="indefinite"/></rect>
  <!-- Contour rings -->
  <ellipse cx="75" cy="68" rx="28" ry="24" fill="none" stroke="#f87171" stroke-width="1.2" opacity="0.3" stroke-dasharray="2,2"><animate attributeName="rx" values="26;30;26" dur="4s" repeatCount="indefinite"/></ellipse>
  <ellipse cx="75" cy="68" rx="42" ry="36" fill="none" stroke="#fb923c" stroke-width="0.6" opacity="0.18" stroke-dasharray="2,2"/>
  <!-- Distance map rings -->
  <ellipse cx="75" cy="68" rx="14" ry="12" fill="none" stroke="#fbbf24" stroke-width="0.3" opacity="0.1"/>
  <ellipse cx="75" cy="68" rx="22" ry="18" fill="none" stroke="#fbbf24" stroke-width="0.25" opacity="0.07"/>
  <!-- ═══ CENTER: U-NET + VIT ARCHITECTURE (dominant) ═══ -->
  <rect x="175" y="10" width="440" height="130" rx="5" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.45"/>
  <text x="185" y="23" fill="#f97316" font-size="7" font-family="monospace" opacity="0.6">U-Net + Vision Transformer</text>
  <!-- Encoder (orange, left side): 5 layers getting deeper -->
  <!-- L0: 4 nodes -->
  <circle cx="205" cy="48" r="5" fill="#fafafa" stroke="#f97316" stroke-width="0.9" opacity="0.6"/><circle cx="205" cy="48" r="2" fill="#fb923c" opacity="0.5"><animate attributeName="opacity" values="0.2;0.7;0.2" dur="2s" repeatCount="indefinite"/></circle>
  <circle cx="205" cy="68" r="5" fill="#fafafa" stroke="#f97316" stroke-width="0.9" opacity="0.6"/><circle cx="205" cy="68" r="2" fill="#fb923c" opacity="0.5"><animate attributeName="opacity" values="0.2;0.7;0.2" dur="2.3s" repeatCount="indefinite"/></circle>
  <circle cx="205" cy="88" r="5" fill="#fafafa" stroke="#f97316" stroke-width="0.9" opacity="0.6"/><circle cx="205" cy="88" r="2" fill="#fb923c" opacity="0.5"><animate attributeName="opacity" values="0.2;0.7;0.2" dur="2.6s" repeatCount="indefinite"/></circle>
  <circle cx="205" cy="108" r="5" fill="#fafafa" stroke="#f97316" stroke-width="0.9" opacity="0.6"/><circle cx="205" cy="108" r="2" fill="#fb923c" opacity="0.5"><animate attributeName="opacity" values="0.2;0.7;0.2" dur="1.8s" repeatCount="indefinite"/></circle>
  <!-- L1: 6 nodes -->
  <circle cx="245" cy="40" r="4.5" fill="#fafafa" stroke="#f97316" stroke-width="0.8" opacity="0.55"/><circle cx="245" cy="40" r="1.8" fill="#fb923c" opacity="0.4"/>
  <circle cx="245" cy="56" r="4.5" fill="#fafafa" stroke="#f97316" stroke-width="0.8" opacity="0.55"/><circle cx="245" cy="56" r="1.8" fill="#fb923c" opacity="0.4"/>
  <circle cx="245" cy="72" r="4.5" fill="#fafafa" stroke="#f97316" stroke-width="0.8" opacity="0.55"/><circle cx="245" cy="72" r="1.8" fill="#fb923c" opacity="0.4"/>
  <circle cx="245" cy="88" r="4.5" fill="#fafafa" stroke="#f97316" stroke-width="0.8" opacity="0.55"/><circle cx="245" cy="88" r="1.8" fill="#fb923c" opacity="0.4"/>
  <circle cx="245" cy="104" r="4.5" fill="#fafafa" stroke="#f97316" stroke-width="0.8" opacity="0.55"/><circle cx="245" cy="104" r="1.8" fill="#fb923c" opacity="0.4"/>
  <circle cx="245" cy="120" r="4.5" fill="#fafafa" stroke="#f97316" stroke-width="0.8" opacity="0.55"/><circle cx="245" cy="120" r="1.8" fill="#fb923c" opacity="0.4"/>
  <!-- L2: 8 nodes (widest) -->
  <circle cx="290" cy="34" r="4" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.5"/><circle cx="290" cy="34" r="1.5" fill="#fb923c" opacity="0.35"/>
  <circle cx="290" cy="48" r="4" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.5"/><circle cx="290" cy="48" r="1.5" fill="#fb923c" opacity="0.35"/>
  <circle cx="290" cy="62" r="4" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.5"/><circle cx="290" cy="62" r="1.5" fill="#fb923c" opacity="0.35"/>
  <circle cx="290" cy="76" r="4" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.5"/><circle cx="290" cy="76" r="1.5" fill="#fb923c" opacity="0.35"/>
  <circle cx="290" cy="90" r="4" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.5"/><circle cx="290" cy="90" r="1.5" fill="#fb923c" opacity="0.35"/>
  <circle cx="290" cy="104" r="4" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.5"/><circle cx="290" cy="104" r="1.5" fill="#fb923c" opacity="0.35"/>
  <circle cx="290" cy="118" r="4" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.5"/><circle cx="290" cy="118" r="1.5" fill="#fb923c" opacity="0.35"/>
  <circle cx="290" cy="132" r="4" fill="#fafafa" stroke="#f97316" stroke-width="0.7" opacity="0.5"/><circle cx="290" cy="132" r="1.5" fill="#fb923c" opacity="0.35"/>
  <!-- Bottleneck: ViT attention block -->
  <rect x="320" y="50" width="60" height="60" rx="3" fill="#fafafa" stroke="#f97316" stroke-width="0.5" opacity="0.3"/>
  <text x="328" y="62" fill="#f97316" font-size="5.5" font-family="monospace" opacity="0.4">ViT</text>
  <!-- Self-attention grid -->
  <rect x="328" y="66" width="8" height="8" rx="1" fill="#f97316" opacity="0.08" stroke="#f97316" stroke-width="0.2"/>
  <rect x="338" y="66" width="8" height="8" rx="1" fill="#f97316" opacity="0.12" stroke="#f97316" stroke-width="0.2"/>
  <rect x="348" y="66" width="8" height="8" rx="1" fill="#f97316" opacity="0.06" stroke="#f97316" stroke-width="0.2"/>
  <rect x="358" y="66" width="8" height="8" rx="1" fill="#f97316" opacity="0.1" stroke="#f97316" stroke-width="0.2"/>
  <rect x="328" y="76" width="8" height="8" rx="1" fill="#f97316" opacity="0.1" stroke="#f97316" stroke-width="0.2"/>
  <rect x="338" y="76" width="8" height="8" rx="1" fill="#f97316" opacity="0.06" stroke="#f97316" stroke-width="0.2"/>
  <rect x="348" y="76" width="8" height="8" rx="1" fill="#f97316" opacity="0.14" stroke="#f97316" stroke-width="0.2"/>
  <rect x="358" y="76" width="8" height="8" rx="1" fill="#f97316" opacity="0.08" stroke="#f97316" stroke-width="0.2"/>
  <rect x="328" y="86" width="8" height="8" rx="1" fill="#f97316" opacity="0.07" stroke="#f97316" stroke-width="0.2"/>
  <rect x="338" y="86" width="8" height="8" rx="1" fill="#f97316" opacity="0.11" stroke="#f97316" stroke-width="0.2"/>
  <rect x="348" y="86" width="8" height="8" rx="1" fill="#f97316" opacity="0.05" stroke="#f97316" stroke-width="0.2"/>
  <rect x="358" y="86" width="8" height="8" rx="1" fill="#f97316" opacity="0.13" stroke="#f97316" stroke-width="0.2"/>
  <rect x="328" y="96" width="8" height="8" rx="1" fill="#f97316" opacity="0.12" stroke="#f97316" stroke-width="0.2"/>
  <rect x="338" y="96" width="8" height="8" rx="1" fill="#f97316" opacity="0.08" stroke="#f97316" stroke-width="0.2"/>
  <rect x="348" y="96" width="8" height="8" rx="1" fill="#f97316" opacity="0.1" stroke="#f97316" stroke-width="0.2"/>
  <rect x="358" y="96" width="8" height="8" rx="1" fill="#f97316" opacity="0.06" stroke="#f97316" stroke-width="0.2"/>
  <!-- Decoder (cyan, right side): mirrors encoder -->
  <!-- L3: 8 nodes -->
  <circle cx="415" cy="34" r="4" fill="#fafafa" stroke="#06b6d4" stroke-width="0.7" opacity="0.5"/><circle cx="415" cy="34" r="1.5" fill="#22d3ee" opacity="0.35"/>
  <circle cx="415" cy="48" r="4" fill="#fafafa" stroke="#06b6d4" stroke-width="0.7" opacity="0.5"/><circle cx="415" cy="48" r="1.5" fill="#22d3ee" opacity="0.35"/>
  <circle cx="415" cy="62" r="4" fill="#fafafa" stroke="#06b6d4" stroke-width="0.7" opacity="0.5"/><circle cx="415" cy="62" r="1.5" fill="#22d3ee" opacity="0.35"/>
  <circle cx="415" cy="76" r="4" fill="#fafafa" stroke="#06b6d4" stroke-width="0.7" opacity="0.5"/><circle cx="415" cy="76" r="1.5" fill="#22d3ee" opacity="0.35"/>
  <circle cx="415" cy="90" r="4" fill="#fafafa" stroke="#06b6d4" stroke-width="0.7" opacity="0.5"/><circle cx="415" cy="90" r="1.5" fill="#22d3ee" opacity="0.35"/>
  <circle cx="415" cy="104" r="4" fill="#fafafa" stroke="#06b6d4" stroke-width="0.7" opacity="0.5"/><circle cx="415" cy="104" r="1.5" fill="#22d3ee" opacity="0.35"/>
  <circle cx="415" cy="118" r="4" fill="#fafafa" stroke="#06b6d4" stroke-width="0.7" opacity="0.5"/><circle cx="415" cy="118" r="1.5" fill="#22d3ee" opacity="0.35"/>
  <circle cx="415" cy="132" r="4" fill="#fafafa" stroke="#06b6d4" stroke-width="0.7" opacity="0.5"/><circle cx="415" cy="132" r="1.5" fill="#22d3ee" opacity="0.35"/>
  <!-- L4: 6 nodes -->
  <circle cx="460" cy="40" r="4.5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.8" opacity="0.55"/><circle cx="460" cy="40" r="1.8" fill="#22d3ee" opacity="0.4"/>
  <circle cx="460" cy="56" r="4.5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.8" opacity="0.55"/><circle cx="460" cy="56" r="1.8" fill="#22d3ee" opacity="0.4"/>
  <circle cx="460" cy="72" r="4.5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.8" opacity="0.55"/><circle cx="460" cy="72" r="1.8" fill="#22d3ee" opacity="0.4"/>
  <circle cx="460" cy="88" r="4.5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.8" opacity="0.55"/><circle cx="460" cy="88" r="1.8" fill="#22d3ee" opacity="0.4"/>
  <circle cx="460" cy="104" r="4.5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.8" opacity="0.55"/><circle cx="460" cy="104" r="1.8" fill="#22d3ee" opacity="0.4"/>
  <circle cx="460" cy="120" r="4.5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.8" opacity="0.55"/><circle cx="460" cy="120" r="1.8" fill="#22d3ee" opacity="0.4"/>
  <!-- L5: 4 output nodes -->
  <circle cx="500" cy="48" r="5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.9" opacity="0.6"/><circle cx="500" cy="48" r="2" fill="#22d3ee" opacity="0.5"><animate attributeName="opacity" values="0.2;0.7;0.2" dur="2.2s" repeatCount="indefinite"/></circle>
  <circle cx="500" cy="68" r="5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.9" opacity="0.6"/><circle cx="500" cy="68" r="2" fill="#22d3ee" opacity="0.5"><animate attributeName="opacity" values="0.2;0.7;0.2" dur="2.5s" repeatCount="indefinite"/></circle>
  <circle cx="500" cy="88" r="5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.9" opacity="0.6"/><circle cx="500" cy="88" r="2" fill="#22d3ee" opacity="0.5"><animate attributeName="opacity" values="0.2;0.7;0.2" dur="1.9s" repeatCount="indefinite"/></circle>
  <circle cx="500" cy="108" r="5" fill="#fafafa" stroke="#06b6d4" stroke-width="0.9" opacity="0.6"/><circle cx="500" cy="108" r="2" fill="#22d3ee" opacity="0.5"><animate attributeName="opacity" values="0.2;0.7;0.2" dur="2.8s" repeatCount="indefinite"/></circle>
  <!-- Sparse connection lines encoder -->
  <line x1="210" y1="48" x2="241" y2="40" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="210" y1="68" x2="241" y2="56" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="210" y1="68" x2="241" y2="72" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="210" y1="88" x2="241" y2="88" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="210" y1="108" x2="241" y2="104" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="210" y1="108" x2="241" y2="120" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="250" y1="40" x2="286" y2="34" stroke="#f97316" stroke-width="0.2" opacity="0.08"/>
  <line x1="250" y1="56" x2="286" y2="48" stroke="#f97316" stroke-width="0.2" opacity="0.08"/>
  <line x1="250" y1="72" x2="286" y2="76" stroke="#f97316" stroke-width="0.2" opacity="0.08"/>
  <line x1="250" y1="88" x2="286" y2="90" stroke="#f97316" stroke-width="0.2" opacity="0.08"/>
  <line x1="250" y1="104" x2="286" y2="104" stroke="#f97316" stroke-width="0.2" opacity="0.08"/>
  <line x1="250" y1="120" x2="286" y2="118" stroke="#f97316" stroke-width="0.2" opacity="0.08"/>
  <line x1="250" y1="120" x2="286" y2="132" stroke="#f97316" stroke-width="0.2" opacity="0.08"/>
  <!-- Connections into bottleneck -->
  <line x1="294" y1="62" x2="320" y2="70" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="294" y1="76" x2="320" y2="80" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="294" y1="90" x2="320" y2="85" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <line x1="294" y1="104" x2="320" y2="95" stroke="#f97316" stroke-width="0.25" opacity="0.1"/>
  <!-- Connections out of bottleneck -->
  <line x1="380" y1="70" x2="411" y2="62" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <line x1="380" y1="80" x2="411" y2="76" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <line x1="380" y1="85" x2="411" y2="90" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <line x1="380" y1="95" x2="411" y2="104" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <!-- Sparse decoder connections -->
  <line x1="419" y1="34" x2="456" y2="40" stroke="#06b6d4" stroke-width="0.2" opacity="0.08"/>
  <line x1="419" y1="48" x2="456" y2="56" stroke="#06b6d4" stroke-width="0.2" opacity="0.08"/>
  <line x1="419" y1="76" x2="456" y2="72" stroke="#06b6d4" stroke-width="0.2" opacity="0.08"/>
  <line x1="419" y1="90" x2="456" y2="88" stroke="#06b6d4" stroke-width="0.2" opacity="0.08"/>
  <line x1="419" y1="104" x2="456" y2="104" stroke="#06b6d4" stroke-width="0.2" opacity="0.08"/>
  <line x1="419" y1="118" x2="456" y2="120" stroke="#06b6d4" stroke-width="0.2" opacity="0.08"/>
  <line x1="419" y1="132" x2="456" y2="120" stroke="#06b6d4" stroke-width="0.2" opacity="0.08"/>
  <line x1="464" y1="40" x2="496" y2="48" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <line x1="464" y1="56" x2="496" y2="48" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <line x1="464" y1="72" x2="496" y2="68" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <line x1="464" y1="88" x2="496" y2="88" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <line x1="464" y1="104" x2="496" y2="108" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <line x1="464" y1="120" x2="496" y2="108" stroke="#06b6d4" stroke-width="0.25" opacity="0.1"/>
  <!-- Skip connections (golden arcs over the top) -->
  <path d="M205,36 Q350,0 500,36" fill="none" stroke="#fbbf24" stroke-width="0.9" opacity="0.2" stroke-dasharray="3,3"><animate attributeName="stroke-dashoffset" values="0;6" dur="2s" repeatCount="indefinite"/></path>
  <path d="M245,30 Q350,4 460,30" fill="none" stroke="#fbbf24" stroke-width="0.7" opacity="0.15" stroke-dasharray="3,3"><animate attributeName="stroke-dashoffset" values="0;6" dur="2.3s" repeatCount="indefinite"/></path>
  <path d="M290,26 Q350,10 415,26" fill="none" stroke="#fbbf24" stroke-width="0.5" opacity="0.1" stroke-dasharray="3,3"><animate attributeName="stroke-dashoffset" values="0;6" dur="2.6s" repeatCount="indefinite"/></path>
  <!-- Labels -->
  <text x="195" y="130" fill="#f97316" font-size="6" font-family="monospace" opacity="0.4">encoder</text>
  <text x="480" y="130" fill="#06b6d4" font-size="6" font-family="monospace" opacity="0.4">decoder</text>
  <text x="330" y="130" fill="#fbbf24" font-size="5.5" font-family="monospace" opacity="0.35">skip connections</text>
  <!-- Arrow out of network -->
  <line x1="510" y1="78" x2="530" y2="78" stroke="#06b6d4" stroke-width="0.8" opacity="0.35"/>
  <polygon points="530,74 538,78 530,82" fill="#06b6d4" opacity="0.35"/>
  <!-- Output mask preview -->
  <rect x="540" y="40" width="60" height="50" rx="3" fill="#fafafa" stroke="#06b6d4" stroke-width="0.5" opacity="0.35"/>
  <ellipse cx="570" cy="64" rx="22" ry="16" fill="#06b6d4" opacity="0.1" stroke="#06b6d4" stroke-width="0.8" opacity="0.4"/>
  <ellipse cx="565" cy="60" rx="10" ry="7" fill="#f472b6" opacity="0.08" stroke="#f472b6" stroke-width="0.6" opacity="0.35"/>
  <text x="548" y="100" fill="#999999" font-size="5.5" font-family="monospace" opacity="0.4">prediction</text>
  <!-- ═══ BOTTOM: ACCURACY METRICS ═══ -->
  <rect x="16" y="148" width="598" height="42" rx="4" fill="#fafafa" stroke="#dc2626" stroke-width="0.5" opacity="0.35"/>
  <text x="24" y="161" fill="#999999" font-size="6" font-family="monospace" opacity="0.5">accuracy metrics</text>
  <!-- Bars -->
  <rect x="24" y="166" width="90" height="18" rx="2.5" fill="#f97316" opacity="0.06"/>
  <rect x="24" y="166" width="85" height="18" rx="2.5" fill="none" stroke="#f97316" stroke-width="0.4" opacity="0.3"/>
  <text x="50" y="178" fill="#fb923c" font-size="7.5" font-family="monospace" text-anchor="middle" opacity="0.65">0.94</text>
  <text x="50" y="188" fill="#888888" font-size="5.5" font-family="monospace" text-anchor="middle" opacity="0.45">Dice</text>
  <rect x="130" y="166" width="90" height="18" rx="2.5" fill="#f97316" opacity="0.05"/>
  <rect x="130" y="166" width="80" height="18" rx="2.5" fill="none" stroke="#f97316" stroke-width="0.4" opacity="0.25"/>
  <text x="156" y="178" fill="#fb923c" font-size="7.5" font-family="monospace" text-anchor="middle" opacity="0.6">0.89</text>
  <text x="156" y="188" fill="#888888" font-size="5.5" font-family="monospace" text-anchor="middle" opacity="0.45">IoU</text>
  <rect x="236" y="166" width="90" height="18" rx="2.5" fill="#f97316" opacity="0.06"/>
  <rect x="236" y="166" width="87" height="18" rx="2.5" fill="none" stroke="#f97316" stroke-width="0.4" opacity="0.3"/>
  <text x="262" y="178" fill="#fb923c" font-size="7.5" font-family="monospace" text-anchor="middle" opacity="0.65">0.96</text>
  <text x="262" y="188" fill="#888888" font-size="5.5" font-family="monospace" text-anchor="middle" opacity="0.45">Prec</text>
  <rect x="342" y="166" width="90" height="18" rx="2.5" fill="#f97316" opacity="0.055"/>
  <rect x="342" y="166" width="83" height="18" rx="2.5" fill="none" stroke="#f97316" stroke-width="0.4" opacity="0.28"/>
  <text x="368" y="178" fill="#fb923c" font-size="7.5" font-family="monospace" text-anchor="middle" opacity="0.6">0.92</text>
  <text x="368" y="188" fill="#888888" font-size="5.5" font-family="monospace" text-anchor="middle" opacity="0.45">Recall</text>
  <rect x="448" y="166" width="90" height="18" rx="2.5" fill="#f97316" opacity="0.06"/>
  <rect x="448" y="166" width="85" height="18" rx="2.5" fill="none" stroke="#f97316" stroke-width="0.4" opacity="0.3"/>
  <text x="474" y="178" fill="#fb923c" font-size="7.5" font-family="monospace" text-anchor="middle" opacity="0.65">0.94</text>
  <text x="474" y="188" fill="#888888" font-size="5.5" font-family="monospace" text-anchor="middle" opacity="0.45">F1</text>
  <!-- ═══ RIGHT: ACCURACY BURST + EMBRYO HINT ═══ -->
  <circle cx="680" cy="80" r="2" fill="#34d399" opacity="0" filter="url(#ucf-glow)"><animate attributeName="cx" values="680;710;680" dur="3s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;0.8;0" dur="3s" repeatCount="indefinite"/></circle>
  <circle cx="680" cy="80" r="2" fill="#34d399" opacity="0" filter="url(#ucf-glow)"><animate attributeName="cx" values="680;650;680" dur="3s" begin="0.5s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;0.8;0" dur="3s" begin="0.5s" repeatCount="indefinite"/></circle>
  <circle cx="680" cy="80" r="2" fill="#34d399" opacity="0" filter="url(#ucf-glow)"><animate attributeName="cy" values="80;50;80" dur="3s" begin="1s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;0.8;0" dur="3s" begin="1s" repeatCount="indefinite"/></circle>
  <circle cx="680" cy="80" r="2" fill="#34d399" opacity="0" filter="url(#ucf-glow)"><animate attributeName="cy" values="80;110;80" dur="3s" begin="1.5s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;0.8;0" dur="3s" begin="1.5s" repeatCount="indefinite"/></circle>
  <circle cx="680" cy="80" r="2" fill="#34d399" opacity="0" filter="url(#ucf-glow)"><animate attributeName="cx" values="680;705;680" dur="3s" begin="0.25s" repeatCount="indefinite"/><animate attributeName="cy" values="80;55;80" dur="3s" begin="0.25s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;0.7;0" dur="3s" begin="0.25s" repeatCount="indefinite"/></circle>
  <circle cx="680" cy="80" r="2" fill="#34d399" opacity="0" filter="url(#ucf-glow)"><animate attributeName="cx" values="680;655;680" dur="3s" begin="0.75s" repeatCount="indefinite"/><animate attributeName="cy" values="80;105;80" dur="3s" begin="0.75s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;0.7;0" dur="3s" begin="0.75s" repeatCount="indefinite"/></circle>
  <circle cx="680" cy="80" r="2" fill="#34d399" opacity="0" filter="url(#ucf-glow)"><animate attributeName="cx" values="680;655;680" dur="3s" begin="1.25s" repeatCount="indefinite"/><animate attributeName="cy" values="80;55;80" dur="3s" begin="1.25s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;0.7;0" dur="3s" begin="1.25s" repeatCount="indefinite"/></circle>
  <circle cx="680" cy="80" r="2" fill="#34d399" opacity="0" filter="url(#ucf-glow)"><animate attributeName="cx" values="680;705;680" dur="3s" begin="1.75s" repeatCount="indefinite"/><animate attributeName="cy" values="80;105;80" dur="3s" begin="1.75s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;0.7;0" dur="3s" begin="1.75s" repeatCount="indefinite"/></circle>
  <!-- Faint embryo outline far right -->
  <ellipse cx="740" cy="100" rx="40" ry="55" fill="#dc2626" opacity="0.015"/>
  <ellipse cx="740" cy="100" rx="40" ry="55" fill="none" stroke="#dc2626" stroke-width="0.3" opacity="0.06"/>
  <ellipse cx="732" cy="90" rx="16" ry="25" fill="#dc2626" opacity="0.01"/>
  <!-- Corner accents -->
  <line x1="0" y1="0" x2="35" y2="0" stroke="#f97316" stroke-width="1.5" opacity="0.12"/>
  <line x1="0" y1="0" x2="0" y2="25" stroke="#f97316" stroke-width="1.5" opacity="0.12"/>
  <line x1="800" y1="200" x2="765" y2="200" stroke="#f97316" stroke-width="1.5" opacity="0.12"/>
  <line x1="800" y1="200" x2="800" y2="175" stroke="#f97316" stroke-width="1.5" opacity="0.12"/>
</svg>
</div>

<div class="detail-section">
<h3>Context</h3>
Segmenting cells in 3D volumetric microscopy is a problem to which models trained on natural images do not transfer. The data is sparse, the boundaries between touching cells are ambiguous, and annotation is expensive enough that datasets remain small. This project set out to establish what current methods could achieve on a new dataset of early-stage mouse embryos, and then to improve upon them.
</div>

<div class="detail-section">
<h3>Contributions</h3>
<ul class="bullet-list">
  <li>Benchmarked instance segmentation models on a novel 3D dataset of early-stage mouse embryos, establishing baselines the group could build on.</li>
  <li>Designed a U-Net in PyTorch predicting hybrid contour and distance-map representations rather than binary masks directly, giving the network an explicit signal about where cells separate, which is where segmentation typically fails on densely packed volumes.</li>
  <li>Investigated Vision Transformer (ViT) architectures for multi-frame segmentation to capture spatiotemporal context beyond individual time frames.</li>
</ul>
</div>

<div class="detail-section">
<h3>Publication</h3>
Nunley H., Shao B., Denberg D., <strong>Grover P.</strong>, Singh J., Avdeeva M., et al.
<em>Nuclear instance segmentation and tracking for preimplantation mouse embryos.</em>
<strong>Development</strong>, 2024, 151(21): dev202817.
<a href="https://doi.org/10.1242/dev.202817">DOI</a> ·
<a href="https://blastospim.flatironinstitute.org/html/">Project site</a>
</div>

<div class="detail-section">
<h3>Reflections</h3>
Accuracy remained high in early frames and degraded as the embryo grew denser and more occluded. Segmenting each timepoint in isolation discards precisely the information that resolves these cases: the neighbouring frames. This observation led me towards tracking.
</div>

<div class="detail-section">
<h3>Technologies</h3>
<div class="tech-chips">
  <span class="tech-chip">Python</span>
  <span class="tech-chip">PyTorch</span>
  <span class="tech-chip">U-Net</span>
  <span class="tech-chip">Vision Transformers</span>
  <span class="tech-chip">NumPy</span>
  <span class="tech-chip">scikit-image</span>
  <span class="tech-chip">3D volumetric data</span>
</div>
</div>
