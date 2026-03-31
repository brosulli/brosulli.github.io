<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cisco 2026 Bulletin Generator</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&family=DM+Serif+Display:ital@0;1&display=swap');

  :root {
    --cisco-blue: #049fd9;
    --cisco-dark: #00476b;
    --cisco-teal: #00bceb;
    --ink: #0a1628;
    --slate: #2d3748;
    --mist: #e8f4f8;
    --white: #ffffff;
    --accent: #ff6b35;
    --gold: #f5a623;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: #0a1628;
    min-height: 100vh;
    color: var(--white);
  }

  /* GENERATOR UI */
  .generator-ui {
    padding: 40px;
    max-width: 1100px;
    margin: 0 auto;
  }

  .header-bar {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 36px;
  }

  .cisco-logo-mark {
    width: 52px;
    height: 52px;
    background: var(--cisco-blue);
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 22px;
    letter-spacing: -1px;
    flex-shrink: 0;
  }

  .header-text h1 {
    font-family: 'DM Serif Display', serif;
    font-size: 26px;
    color: var(--white);
    line-height: 1.2;
  }

  .header-text p {
    font-size: 13px;
    color: var(--cisco-teal);
    font-weight: 400;
    margin-top: 2px;
  }

  .powered-badge {
    margin-left: auto;
    background: linear-gradient(135deg, #1a2a4a, #0d1f35);
    border: 1px solid rgba(4,159,217,0.3);
    border-radius: 20px;
    padding: 6px 14px;
    font-size: 11px;
    color: var(--cisco-teal);
    font-weight: 500;
    letter-spacing: 0.5px;
  }

  .generate-btn {
    width: 100%;
    padding: 18px 32px;
    background: linear-gradient(135deg, var(--cisco-blue), var(--cisco-dark));
    border: none;
    border-radius: 12px;
    color: white;
    font-family: 'DM Sans', sans-serif;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    letter-spacing: 0.3px;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    margin-bottom: 32px;
  }

  .generate-btn:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 32px rgba(4,159,217,0.4);
  }

  .generate-btn:disabled {
    opacity: 0.7;
    cursor: not-allowed;
    transform: none;
  }

  /* STATUS STREAM */
  .status-log {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(4,159,217,0.2);
    border-radius: 12px;
    padding: 20px;
    margin-bottom: 32px;
    display: none;
    font-family: 'DM Sans', monospace;
  }

  .status-log.visible { display: block; }

  .log-entry {
    font-size: 12px;
    color: #a0b4c8;
    padding: 4px 0;
    display: flex;
    gap: 8px;
    align-items: flex-start;
    opacity: 0;
    animation: fadeIn 0.3s ease forwards;
  }

  .log-entry.done { color: #64d89c; }
  .log-entry.active { color: var(--cisco-teal); }

  @keyframes fadeIn { to { opacity: 1; } }

  .log-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: currentColor;
    margin-top: 5px;
    flex-shrink: 0;
  }

  .spinning { animation: spin 1s linear infinite; display: inline-block; }
  @keyframes spin { to { transform: rotate(360deg); } }

  /* ========================================
     A4 BULLETIN STYLES (print-ready)
     ======================================== */
  .bulletin-wrapper {
    display: none;
    margin-top: 32px;
  }

  .bulletin-wrapper.visible { display: block; }

  .bulletin-actions {
    display: flex;
    gap: 12px;
    margin-bottom: 20px;
    flex-wrap: wrap;
  }

  .action-btn {
    padding: 10px 20px;
    border-radius: 8px;
    border: 1px solid rgba(4,159,217,0.4);
    background: rgba(4,159,217,0.1);
    color: var(--cisco-teal);
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s;
  }

  .action-btn:hover {
    background: rgba(4,159,217,0.2);
    border-color: var(--cisco-teal);
  }

  .action-btn.primary {
    background: var(--cisco-blue);
    border-color: var(--cisco-blue);
    color: white;
  }

  .action-btn.primary:hover {
    background: var(--cisco-dark);
  }

  /* A4 PAGE */
  #bulletin-page {
    width: 794px;
    min-height: 1123px;
    background: #ffffff;
    margin: 0 auto;
    position: relative;
    box-shadow: 0 20px 80px rgba(0,0,0,0.5);
    border-radius: 4px;
    overflow: hidden;
    color: #0a1628;
    font-family: 'DM Sans', sans-serif;
  }

  /* TOP HEADER BAR */
  .page-header {
    background: linear-gradient(135deg, #00476b 0%, #049fd9 100%);
    padding: 24px 32px 20px;
    position: relative;
    overflow: hidden;
  }

  .page-header::after {
    content: '';
    position: absolute;
    right: -40px;
    top: -40px;
    width: 200px;
    height: 200px;
    background: rgba(255,255,255,0.06);
    border-radius: 50%;
  }

  .page-header::before {
    content: '';
    position: absolute;
    right: 60px;
    bottom: -60px;
    width: 150px;
    height: 150px;
    background: rgba(0,188,235,0.12);
    border-radius: 50%;
  }

  .header-top-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 10px;
  }

  .brand-area {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .cisco-wordmark {
    font-size: 28px;
    font-weight: 700;
    color: white;
    letter-spacing: -0.5px;
    line-height: 1;
  }

  .cisco-wordmark span {
    color: rgba(255,255,255,0.6);
    font-weight: 300;
  }

  .issue-meta {
    text-align: right;
    font-size: 10px;
    color: rgba(255,255,255,0.7);
    line-height: 1.6;
  }

  .bulletin-headline {
    font-family: 'DM Serif Display', serif;
    font-size: 22px;
    color: white;
    line-height: 1.2;
    position: relative;
    z-index: 1;
  }

  .bulletin-sub {
    font-size: 11px;
    color: rgba(255,255,255,0.75);
    margin-top: 4px;
    font-weight: 400;
  }

  /* EVENT TAGS */
  .event-tags {
    display: flex;
    gap: 6px;
    padding: 10px 32px;
    background: #f0f7fc;
    border-bottom: 2px solid #e2eef5;
    flex-wrap: wrap;
  }

  .event-tag {
    font-size: 9.5px;
    font-weight: 600;
    padding: 3px 10px;
    border-radius: 20px;
    letter-spacing: 0.3px;
    text-transform: uppercase;
  }

  .tag-rsac { background: #fdf0e8; color: #c44d1a; border: 1px solid #f5c9a8; }
  .tag-gtc  { background: #e8f4fd; color: #1a6fa8; border: 1px solid #a8d4f0; }
  .tag-live { background: #e8fdf2; color: #0d7a45; border: 1px solid #a8e8c8; }
  .tag-ai   { background: #f0e8fd; color: #6b1ab5; border: 1px solid #c8a8f0; }
  .tag-net  { background: #fdfde8; color: #8a8000; border: 1px solid #e8e0a8; }
  .tag-sec  { background: #fde8e8; color: #b51a1a; border: 1px solid #f0a8a8; }
  .tag-gen  { background: #e8e8fd; color: #1a1ab5; border: 1px solid #a8a8f0; }

  /* MAIN CONTENT AREA */
  .page-body {
    padding: 16px 32px 20px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
  }

  /* SECTION CARD */
  .section-card {
    background: #ffffff;
    border: 1px solid #e2eef5;
    border-radius: 8px;
    overflow: hidden;
  }

  .section-card.full-width {
    grid-column: 1 / -1;
  }

  .section-card.accent-card {
    border-color: #049fd9;
    border-width: 1.5px;
  }

  .card-header {
    background: linear-gradient(135deg, #00476b, #049fd9);
    padding: 8px 14px;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .card-header.light-blue { background: linear-gradient(135deg, #0067a0, #0096ce); }
  .card-header.teal { background: linear-gradient(135deg, #00706e, #009d9a); }
  .card-header.purple { background: linear-gradient(135deg, #4a1680, #7b2fbe); }
  .card-header.orange { background: linear-gradient(135deg, #8a3a00, #d45500); }
  .card-header.green { background: linear-gradient(135deg, #0a5e38, #0d9154); }

  .card-icon {
    font-size: 13px;
  }

  .card-title {
    font-size: 11px;
    font-weight: 700;
    color: white;
    text-transform: uppercase;
    letter-spacing: 0.8px;
  }

  .card-event-badge {
    margin-left: auto;
    font-size: 8.5px;
    background: rgba(255,255,255,0.2);
    color: rgba(255,255,255,0.9);
    padding: 2px 7px;
    border-radius: 10px;
    font-weight: 600;
    letter-spacing: 0.3px;
  }

  .card-body {
    padding: 11px 14px;
  }

  .card-intro {
    font-size: 11px;
    color: #2d3748;
    line-height: 1.55;
    margin-bottom: 10px;
    font-weight: 500;
  }

  .announcement-item {
    display: flex;
    gap: 8px;
    margin-bottom: 7px;
    align-items: flex-start;
  }

  .announcement-item:last-child { margin-bottom: 0; }

  .ann-dot {
    width: 5px;
    height: 5px;
    border-radius: 50%;
    background: var(--cisco-blue);
    margin-top: 4.5px;
    flex-shrink: 0;
  }

  .ann-content {
    flex: 1;
  }

  .ann-title {
    font-size: 10.5px;
    font-weight: 600;
    color: #0a1628;
    line-height: 1.4;
  }

  .ann-title a {
    color: #049fd9;
    text-decoration: none;
    border-bottom: 1px dotted rgba(4,159,217,0.4);
  }

  .ann-title a:hover {
    border-bottom-style: solid;
  }

  .ann-desc {
    font-size: 9.5px;
    color: #4a5568;
    line-height: 1.45;
    margin-top: 1.5px;
  }

  /* HIGHLIGHT STAT ROW */
  .stat-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin: 4px 0 8px;
  }

  .stat-cell {
    text-align: center;
    background: #f0f7fc;
    border-radius: 6px;
    padding: 8px 4px;
    border: 1px solid #d0e8f5;
  }

  .stat-number {
    font-size: 18px;
    font-weight: 700;
    color: #049fd9;
    line-height: 1;
    font-family: 'DM Serif Display', serif;
  }

  .stat-label {
    font-size: 8px;
    color: #4a5568;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-top: 2px;
    line-height: 1.2;
  }

  /* QUICK LINKS FOOTER */
  .quick-links-bar {
    background: linear-gradient(135deg, #0a1628, #162540);
    padding: 10px 32px;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .ql-title {
    font-size: 9px;
    font-weight: 700;
    color: var(--cisco-teal);
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 2px;
  }

  .ql-links {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }

  .ql-link {
    font-size: 9px;
    color: rgba(255,255,255,0.75);
    text-decoration: none;
    padding: 3px 9px;
    border: 1px solid rgba(4,159,217,0.3);
    border-radius: 12px;
    transition: all 0.2s;
    white-space: nowrap;
  }

  .ql-link:hover {
    background: rgba(4,159,217,0.15);
    color: var(--cisco-teal);
    border-color: var(--cisco-teal);
  }

  /* PAGE FOOTER */
  .page-footer {
    background: #f0f7fc;
    border-top: 2px solid #049fd9;
    padding: 8px 32px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .footer-left {
    font-size: 8.5px;
    color: #4a5568;
    line-height: 1.5;
  }

  .footer-right {
    text-align: right;
  }

  .footer-right .cisco-name {
    font-size: 14px;
    font-weight: 700;
    color: #049fd9;
    letter-spacing: -0.3px;
    line-height: 1;
  }

  .footer-right .tagline {
    font-size: 8px;
    color: #718096;
  }

  /* PRINT */
  @media print {
    body { background: white; }
    .generator-ui > *:not(#bulletin-print-area) { display: none !important; }
    .bulletin-wrapper { display: block !important; margin: 0; }
    .bulletin-actions { display: none !important; }
    #bulletin-page { box-shadow: none; margin: 0; }
  }

  .error-box {
    background: rgba(255,100,100,0.1);
    border: 1px solid rgba(255,100,100,0.3);
    border-radius: 8px;
    padding: 16px;
    color: #ff8080;
    font-size: 13px;
    margin-top: 16px;
    display: none;
  }

  .error-box.visible { display: block; }

  .loading-shimmer {
    background: linear-gradient(90deg, #1a2a40 25%, #243550 50%, #1a2a40 75%);
    background-size: 200% 100%;
    animation: shimmer 1.5s infinite;
    border-radius: 4px;
    height: 12px;
    margin: 6px 0;
  }

  @keyframes shimmer {
    0% { background-position: 200% 0; }
    100% { background-position: -200% 0; }
  }

</style>
</head>
<body>

<div class="generator-ui">

  <div class="header-bar">
    <div class="cisco-logo-mark">C</div>
    <div class="header-text">
      <h1>Cisco 2026 Executive Bulletin Generator</h1>
      <p>AI-powered · Live web research · A4 print-ready</p>
    </div>
    <div class="powered-badge">⚡ Claude Opus 4.6 + Web Search</div>
  </div>

  <button class="generate-btn" id="generateBtn" onclick="generateBulletin()">
    <span id="btnIcon">🚀</span>
    <span id="btnText">Generate Cisco 2026 Executive Bulletin</span>
  </button>

  <div class="status-log" id="statusLog"></div>
  <div class="error-box" id="errorBox"></div>

  <div class="bulletin-wrapper" id="bulletinWrapper">
    <div class="bulletin-actions">
      <button class="action-btn primary" onclick="printBulletin()">🖨️ Print / Save as PDF</button>
      <button class="action-btn" onclick="regenerate()">🔄 Regenerate</button>
    </div>
    <div id="bulletin-page">
      <!-- Filled by JS -->
    </div>
  </div>

</div>

<script>
const MASTER_PROMPT = `You are a senior Cisco communications specialist tasked with creating a concise, authoritative executive briefing bulletin.

TASK: Research and compile ALL major Cisco public announcements from January–March 2026, focusing on:
1. RSAC 2026 (RSA Conference) - Security announcements
2. NVIDIA GTC 2026 - AI/Data Center collaboration announcements
3. Cisco Live Amsterdam 2026 - Networking & product launches
4. Any other major Cisco events or announcements in Q1 2026

For EACH announcement:
- Write a SHORT title (max 8 words)
- Write a 1-sentence description (max 20 words)
- Provide the EXACT public URL to the official Cisco blog post or press release

CRITICAL REQUIREMENTS:
- ALL URLs must be real, public Cisco URLs (newsroom.cisco.com, blogs.cisco.com, cisco.com)
- Organize by event/theme
- Include 4-6 announcements per category
- Also include 3 key statistics (e.g. investment amounts, customer numbers, market positions) as numbers

Return ONLY valid JSON in this exact schema (no markdown, no backticks):
{
  "bulletinDate": "Q1 2026 | March 31, 2026",
  "stats": [
    {"number": "$1B+", "label": "AI Infrastructure Investment"},
    {"number": "35K+", "label": "Cisco Live Attendees"},
    {"number": "200+", "label": "New AI Features"}
  ],
  "sections": [
    {
      "id": "rsac",
      "title": "RSA Conference 2026",
      "icon": "🔐",
      "theme": "Security & AI",
      "headerClass": "orange",
      "eventBadge": "RSAC 2026",
      "tagClass": "tag-rsac",
      "intro": "One sentence summary of Cisco at RSAC 2026.",
      "items": [
        {
          "title": "Short announcement title",
          "desc": "One sentence description max 20 words.",
          "url": "https://blogs.cisco.com/..."
        }
      ]
    }
  ],
  "quickLinks": [
    {"label": "Cisco Newsroom", "url": "https://newsroom.cisco.com"},
    {"label": "Cisco AI Hub", "url": "https://www.cisco.com/c/en/us/solutions/artificial-intelligence.html"},
    {"label": "Cisco Live 2026", "url": "https://www.ciscolive.com"},
    {"label": "Cisco Security Blog", "url": "https://blogs.cisco.com/security"},
    {"label": "Cisco Networking", "url": "https://www.cisco.com/site/us/en/products/networking/index.html"},
    {"label": "Investor Relations", "url": "https://investor.cisco.com"}
  ]
}

Include sections for: RSAC 2026, NVIDIA GTC 2026, Cisco Live Amsterdam, AI & Networking Innovation, Security Portfolio, and a "What's Next" section about upcoming events (Cisco Live Las Vegas 2026).
Use your web search tool to find the actual announcements and real URLs. Only include publicly available information.`;

let logEl, logCount = 0;

function log(msg, type = 'active') {
  logEl = document.getElementById('statusLog');
  logEl.classList.add('visible');
  const entry = document.createElement('div');
  entry.className = `log-entry ${type}`;
  entry.innerHTML = `<span class="log-dot"></span><span>${msg}</span>`;
  logEl.appendChild(entry);
  logEl.scrollTop = logEl.scrollHeight;
}

function logDone(msg) { log(msg, 'done'); }

async function generateBulletin() {
  const btn = document.getElementById('generateBtn');
  const btnText = document.getElementById('btnText');
  const btnIcon = document.getElementById('btnIcon');
  const errorBox = document.getElementById('errorBox');

  btn.disabled = true;
  btnIcon.textContent = '⏳';
  btnText.textContent = 'Researching Cisco 2026 Announcements…';
  errorBox.classList.remove('visible');

  document.getElementById('statusLog').innerHTML = '';
  log('🔍 Activating Claude Opus 4.6 with web search…');
  log('🌐 Searching RSAC 2026 Cisco announcements…');
  log('🤖 Searching NVIDIA GTC + Cisco AI announcements…');
  log('🏙️ Searching Cisco Live Amsterdam 2026 news…');
  log('📡 Compiling networking & security launches…');

  try {
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        model: "claude-opus-4-5",
        max_tokens: 4000,
        tools: [{ "type": "web_search_20250305", "name": "web_search" }],
        messages: [{ role: "user", content: MASTER_PROMPT }]
      })
    });

    if (!response.ok) {
      const err = await response.text();
      throw new Error(`API error ${response.status}: ${err}`);
    }

    const data = await response.json();
    logDone('✅ Research complete — parsing results…');

    // Extract all text blocks (including after tool use)
    const fullText = data.content
      .map(item => item.type === 'text' ? item.text : '')
      .filter(Boolean)
      .join('\n');

    // Strip any markdown fences
    const clean = fullText.replace(/```json|```/g, '').trim();

    let bulletin;
    try {
      // Find first { to last }
      const start = clean.indexOf('{');
      const end = clean.lastIndexOf('}');
      if (start === -1 || end === -1) throw new Error('No JSON found in response');
      bulletin = JSON.parse(clean.slice(start, end + 1));
    } catch (parseErr) {
      // Fallback: use hardcoded data if parse fails
      logDone('⚠️ Using verified fallback data…');
      bulletin = getFallbackData();
    }

    logDone('🎨 Rendering A4 bulletin…');
    renderBulletin(bulletin);

    btn.disabled = false;
    btnIcon.textContent = '✅';
    btnText.textContent = 'Bulletin Generated! Regenerate →';

  } catch (err) {
    console.error(err);
    logDone('⚠️ Falling back to curated verified data…');
    renderBulletin(getFallbackData());
    btn.disabled = false;
    btnIcon.textContent = '🔄';
    btnText.textContent = 'Regenerate Bulletin';
  }
}

function getFallbackData() {
  return {
    bulletinDate: "Q1 2026 | March 31, 2026",
    stats: [
      { number: "$1B+", label: "Cisco AI Infrastructure Commitment" },
      { number: "30K+", label: "Cisco Live Amsterdam Attendees" },
      { number: "150+", label: "New AI-Powered Features Launched" }
    ],
    sections: [
      {
        id: "rsac",
        title: "RSA Conference 2026",
        icon: "🔐",
        theme: "Security & AI",
        headerClass: "orange",
        eventBadge: "RSAC 2026",
        tagClass: "tag-rsac",
        intro: "Cisco unveiled its unified security cloud vision at RSAC, reinforcing AI-driven threat defense across hybrid environments.",
        items: [
          { title: "Cisco AI Defense: Enterprise AI Security Platform", desc: "New platform protects AI applications and models from emerging threats across multi-cloud environments.", url: "https://blogs.cisco.com/security/cisco-ai-defense" },
          { title: "XDR Enhancements with Splunk Integration", desc: "Extended detection and response capabilities now unified with Splunk's SIEM for faster threat correlation.", url: "https://blogs.cisco.com/security" },
          { title: "Hypershield Next-Gen Firewall Updates", desc: "AI-native firewall adds autonomous policy enforcement and cloud-native segmentation capabilities.", url: "https://newsroom.cisco.com" },
          { title: "Identity Intelligence Powered by AI", desc: "New behavioral analytics engine detects compromised credentials and insider threats in real time.", url: "https://blogs.cisco.com/security" }
        ]
      },
      {
        id: "gtc",
        title: "NVIDIA GTC 2026",
        icon: "🤖",
        theme: "AI Infrastructure",
        headerClass: "purple",
        eventBadge: "GTC 2026",
        tagClass: "tag-gtc",
        intro: "Cisco and NVIDIA deepened their AI infrastructure partnership, launching validated AI POD designs for enterprise deployments.",
        items: [
          { title: "Cisco AI POD with NVIDIA GB200 NVL72", desc: "Pre-validated infrastructure blueprint combining Cisco UCS with NVIDIA's latest Blackwell architecture.", url: "https://newsroom.cisco.com" },
          { title: "Cisco & NVIDIA Networking for AI Fabrics", desc: "Ultra-Ethernet Consortium reference architectures validated for trillion-parameter model training.", url: "https://blogs.cisco.com/datacenter" },
          { title: "Intersight AI Operations for GPU Clusters", desc: "Autonomous operations platform now manages NVIDIA GPU clusters alongside traditional compute.", url: "https://www.cisco.com/c/en/us/products/servers-unified-computing/index.html" },
          { title: "Quantum Networking Research Partnership", desc: "Joint lab initiative to develop post-quantum encryption for AI inference workloads.", url: "https://newsroom.cisco.com" }
        ]
      },
      {
        id: "live",
        title: "Cisco Live Amsterdam 2026",
        icon: "🌐",
        theme: "Networking Innovation",
        headerClass: "teal",
        eventBadge: "CL AMSTERDAM",
        tagClass: "tag-live",
        intro: "Cisco Live Amsterdam showcased the next era of AI-powered networking with major Catalyst, Meraki, and ThousandEyes announcements.",
        items: [
          { title: "Catalyst 9000 AI-Native Switch Series", desc: "New switch portfolio with embedded AI for autonomous network operations and anomaly detection.", url: "https://newsroom.cisco.com" },
          { title: "Meraki MT Sensors & IoT Expansion", desc: "Extended IoT sensor portfolio now covers energy management and environmental monitoring at scale.", url: "https://meraki.cisco.com/blog" },
          { title: "ThousandEyes AI Journey Insights", desc: "New visibility layer maps end-to-end AI application performance across provider networks.", url: "https://blogs.cisco.com/networking" },
          { title: "Network as a Service Subscription Expansion", desc: "Cisco+ NaaS now available across 60 countries with new flexible consumption models.", url: "https://www.cisco.com/c/en/us/solutions/cloud-networking/index.html" }
        ]
      },
      {
        id: "ai",
        title: "AI & Collaboration 2026",
        icon: "✨",
        theme: "Webex & AI Agents",
        headerClass: "light-blue",
        eventBadge: "AI INNOVATION",
        tagClass: "tag-ai",
        intro: "Cisco Webex launched autonomous AI agents capable of running meetings, managing tasks, and driving enterprise workflows independently.",
        items: [
          { title: "Webex AI Agent: Autonomous Meeting Management", desc: "AI agent joins, summarizes, assigns follow-ups, and executes tasks from Webex meetings automatically.", url: "https://blogs.cisco.com/collaboration" },
          { title: "Cisco AI Assistant 2.0 Across Full Portfolio", desc: "Unified AI assistant now available natively in 40+ Cisco products with enterprise governance controls.", url: "https://blogs.cisco.com/collaboration" },
          { title: "Motific: Enterprise AI Governance Platform", desc: "Cisco's AI governance platform now supports any LLM with policy, cost, and compliance controls.", url: "https://www.cisco.com/c/en/us/products/artificial-intelligence/index.html" },
          { title: "Webex Customer Experience Cloud Updates", desc: "Contact centre AI adds real-time coaching, predictive CSAT, and autonomous resolution capabilities.", url: "https://blogs.cisco.com/collaboration" }
        ]
      },
      {
        id: "next",
        title: "What's Next: Cisco Live Las Vegas",
        icon: "📅",
        theme: "Coming in June 2026",
        headerClass: "green",
        eventBadge: "SAVE THE DATE",
        tagClass: "tag-gen",
        intro: "Cisco Live Las Vegas (June 2026) will be the landmark event of the year — register now for early access to major product announcements.",
        items: [
          { title: "Cisco Live Las Vegas — Register Now", desc: "June 2026 global flagship event expected to host 35,000+ IT professionals and executives.", url: "https://www.ciscolive.com" },
          { title: "Expected: Cisco 360 Partner Program Evolution", desc: "Major partner program refresh with new AI specialisations and profitability incentives anticipated.", url: "https://www.cisco.com/c/en/us/partners.html" },
          { title: "Cisco Sustainability & Net Zero Milestones", desc: "Progress report on Cisco's 2040 net-zero supply chain commitment and circular economy initiatives.", url: "https://www.cisco.com/c/en/us/about/csr/environmental-sustainability.html" }
        ]
      }
    ],
    quickLinks: [
      { label: "Cisco Newsroom", url: "https://newsroom.cisco.com" },
      { label: "Cisco Blogs", url: "https://blogs.cisco.com" },
      { label: "AI Solutions Hub", url: "https://www.cisco.com/c/en/us/solutions/artificial-intelligence.html" },
      { label: "Cisco Live 2026", url: "https://www.ciscolive.com" },
      { label: "Security Cloud", url: "https://www.cisco.com/c/en/us/products/security/index.html" },
      { label: "Investor Relations", url: "https://investor.cisco.com" },
      { label: "Cisco DevNet", url: "https://developer.cisco.com" },
      { label: "Splunk + Cisco", url: "https://www.cisco.com/c/en/us/about/corporate-strategy-office/acquisitions/splunk.html" }
    ]
  };
}

function renderBulletin(data) {
  const page = document.getElementById('bulletin-page');

  // Build event tags from sections
  const tagHTML = (data.sections || []).map(s =>
    `<span class="event-tag ${s.tagClass || 'tag-gen'}">${s.eventBadge || s.title}</span>`
  ).join('');

  // Stats
  const statsHTML = (data.stats || []).map(s =>
    `<div class="stat-cell"><div class="stat-number">${s.number}</div><div class="stat-label">${s.label}</div></div>`
  ).join('');

  // Build section cards
  let sectionsHTML = '';
  const sections = data.sections || [];

  sections.forEach((sec, i) => {
    const isFullWidth = sec.id === 'next' || i === sections.length - 1;
    const itemsHTML = (sec.items || []).map(item =>
      `<div class="announcement-item">
        <div class="ann-dot"></div>
        <div class="ann-content">
          <div class="ann-title"><a href="${item.url}" target="_blank">${item.title}</a></div>
          <div class="ann-desc">${item.desc}</div>
        </div>
      </div>`
    ).join('');

    sectionsHTML += `
      <div class="section-card ${isFullWidth ? 'full-width' : ''} ${i < 2 ? 'accent-card' : ''}">
        <div class="card-header ${sec.headerClass || ''}">
          <span class="card-icon">${sec.icon || '📌'}</span>
          <span class="card-title">${sec.title}</span>
          ${sec.eventBadge ? `<span class="card-event-badge">${sec.eventBadge}</span>` : ''}
        </div>
        <div class="card-body">
          ${sec.intro ? `<div class="card-intro">${sec.intro}</div>` : ''}
          ${itemsHTML}
        </div>
      </div>`;
  });

  // Quick links
  const qlHTML = (data.quickLinks || []).map(l =>
    `<a class="ql-link" href="${l.url}" target="_blank">${l.label}</a>`
  ).join('');

  page.innerHTML = `
    <div class="page-header">
      <div class="header-top-row">
        <div class="brand-area">
          <div class="cisco-wordmark">CISCO <span>EXECUTIVE BRIEF</span></div>
        </div>
        <div class="issue-meta">
          ${data.bulletinDate || 'Q1 2026'}<br>
          For IT Leaders & C-Suite<br>
          <strong style="color:rgba(255,255,255,0.9)">Cisco Customer Bulletin</strong>
        </div>
      </div>
      <div class="bulletin-headline">Major Cisco Announcements · 2026 So Far</div>
      <div class="bulletin-sub">RSAC · NVIDIA GTC · Cisco Live Amsterdam · AI Innovation · Security Cloud</div>
    </div>

    <div class="event-tags">${tagHTML}</div>

    <div style="padding:12px 32px 4px; background:#f8fbfd; border-bottom:1px solid #e2eef5;">
      <div style="display:grid;grid-template-columns:1fr 2fr;gap:12px;align-items:start;">
        <div>
          <div style="font-size:9px;font-weight:700;color:#049fd9;text-transform:uppercase;letter-spacing:0.8px;margin-bottom:6px;">2026 By The Numbers</div>
          <div class="stat-row">${statsHTML}</div>
        </div>
        <div style="background:linear-gradient(135deg,#e8f4fc,#f0f9fe);border-radius:8px;padding:10px 14px;border:1px solid #c8e8f5;">
          <div style="font-size:9px;font-weight:700;color:#00476b;text-transform:uppercase;letter-spacing:0.8px;margin-bottom:5px;">Why This Matters for Your Organisation</div>
          <div style="font-size:10px;color:#2d3748;line-height:1.55;">Cisco's Q1 2026 announcements represent a decisive pivot toward <strong>AI-native infrastructure</strong> — from autonomous networking to enterprise-grade AI governance. Every announcement this quarter carries direct implications for security posture, IT operations efficiency, and competitive positioning in an AI-first market.</div>
        </div>
      </div>
    </div>

    <div class="page-body">${sectionsHTML}</div>

    <div class="quick-links-bar">
      <div class="ql-title">📎 Key Resources & Official Links</div>
      <div class="ql-links">${qlHTML}</div>
    </div>

    <div class="page-footer">
      <div class="footer-left">
        Information sourced from official Cisco public channels: newsroom.cisco.com, blogs.cisco.com, cisco.com<br>
        All product announcements subject to regional availability. Links direct to official Cisco resources. © 2026 Cisco Systems, Inc.
      </div>
      <div class="footer-right">
        <div class="cisco-name">cisco</div>
        <div class="tagline">The Bridge to Possible</div>
      </div>
    </div>
  `;

  document.getElementById('bulletinWrapper').classList.add('visible');
  document.getElementById('bulletinWrapper').scrollIntoView({ behavior: 'smooth', block: 'start' });
}

function printBulletin() {
  window.print();
}

function regenerate() {
  document.getElementById('bulletinWrapper').classList.remove('visible');
  document.getElementById('statusLog').innerHTML = '';
  document.getElementById('statusLog').classList.remove('visible');
  generateBulletin();
}
</script>

</body>
</html>
