<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ACHE — Service Cloud Demo Plan</title>
  <style>
    :root {
      --sf-blue: #0176d3;
      --sf-blue-dark: #014486;
      --sf-blue-light: #e8f4fd;
      --sf-teal: #06a59a;
      --sf-purple: #9050e9;
      --sf-orange: #fe9339;
      --sf-green: #2e844a;
      --sf-red: #c23934;
      --sf-slack: #4a154b;
      --fin-green: #1a7f5a;
      --fin-green-light: #e6f5f0;
      --gray-50: #f8f9fa;
      --gray-100: #f1f3f5;
      --gray-200: #e9ecef;
      --gray-400: #adb5bd;
      --gray-600: #6c757d;
      --gray-800: #343a40;
      --gray-900: #212529;
      --font: 'Segoe UI', system-ui, -apple-system, sans-serif;
      --radius: 12px;
      --shadow: 0 2px 8px rgba(0,0,0,0.08);
      --shadow-md: 0 4px 16px rgba(0,0,0,0.12);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: var(--font);
      background: var(--gray-50);
      color: var(--gray-900);
      line-height: 1.6;
    }

    /* ── Header ── */
    header {
      background: linear-gradient(135deg, var(--sf-blue-dark) 0%, var(--sf-blue) 100%);
      color: white;
      padding: 48px 40px 40px;
    }
    .header-inner { max-width: 1100px; margin: 0 auto; }
    .header-eyebrow {
      font-size: 12px; font-weight: 600; letter-spacing: 1.5px;
      text-transform: uppercase; opacity: 0.75; margin-bottom: 10px;
    }
    header h1 { font-size: 36px; font-weight: 700; line-height: 1.2; margin-bottom: 8px; }
    header .subtitle { font-size: 16px; opacity: 0.85; margin-bottom: 28px; }
    .header-meta { display: flex; gap: 12px; flex-wrap: wrap; }
    .meta-pill {
      background: rgba(255,255,255,0.15);
      border: 1px solid rgba(255,255,255,0.25);
      border-radius: 20px; padding: 6px 14px;
      font-size: 13px; font-weight: 500;
    }

    /* ── Layout ── */
    main { max-width: 1100px; margin: 0 auto; padding: 40px 40px 80px; }
    section { margin-bottom: 56px; }
    .section-label {
      font-size: 11px; font-weight: 700; letter-spacing: 1.5px;
      text-transform: uppercase; color: var(--sf-blue); margin-bottom: 8px;
    }
    h2 { font-size: 26px; font-weight: 700; color: var(--gray-900); margin-bottom: 24px; }
    h3 { font-size: 16px; font-weight: 700; color: var(--gray-800); margin-bottom: 8px; }

    /* ── Cards ── */
    .card {
      background: white; border-radius: var(--radius);
      box-shadow: var(--shadow); padding: 24px;
      border: 1px solid var(--gray-200);
    }
    .card-grid { display: grid; gap: 16px; }
    .card-grid-2 { grid-template-columns: repeat(2, 1fr); }
    .card-grid-3 { grid-template-columns: repeat(3, 1fr); }
    @media (max-width: 768px) {
      .card-grid-2, .card-grid-3 { grid-template-columns: 1fr; }
      header { padding: 32px 20px; }
      main { padding: 24px 20px 60px; }
    }

    /* ── Stakeholder Cards ── */
    .stakeholder-card {
      background: white; border-radius: var(--radius);
      box-shadow: var(--shadow); padding: 20px;
      border: 1px solid var(--gray-200);
      border-top: 4px solid var(--sf-blue);
    }
    .stakeholder-card .name { font-size: 15px; font-weight: 700; margin-bottom: 2px; }
    .stakeholder-card .role {
      font-size: 12px; color: var(--sf-blue); font-weight: 600;
      text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 10px;
    }
    .stakeholder-card .focus { font-size: 13px; color: var(--gray-600); line-height: 1.5; }
    .stakeholder-card .wants { margin-top: 10px; display: flex; flex-wrap: wrap; gap: 6px; }
    .tag {
      font-size: 11px; font-weight: 600; padding: 3px 9px;
      border-radius: 20px; background: var(--sf-blue-light); color: var(--sf-blue);
    }

    /* ── Pain Cards ── */
    .pain-card {
      background: white; border-radius: var(--radius);
      box-shadow: var(--shadow); padding: 20px 24px;
      border: 1px solid var(--gray-200); border-left: 4px solid var(--sf-red);
    }
    .pain-card h3 { color: var(--sf-red); margin-bottom: 10px; }
    .pain-card ul { padding-left: 16px; }
    .pain-card ul li { font-size: 13px; color: var(--gray-800); margin-bottom: 6px; line-height: 1.5; }

    /* ── Highlight box ── */
    .highlight-box {
      background: var(--sf-blue-light); border: 1px solid #b3d9f7;
      border-radius: var(--radius); padding: 20px 24px;
      font-size: 14px; color: var(--sf-blue-dark); line-height: 1.6; margin-bottom: 24px;
    }
    .highlight-box strong { display: block; font-size: 15px; margin-bottom: 4px; }

    /* ── Journey containers ── */
    .journey-wrapper {
      background: white; border-radius: var(--radius);
      box-shadow: var(--shadow); border: 1px solid var(--gray-200); overflow: hidden;
      margin-bottom: 32px;
    }
    .journey-header { color: white; padding: 20px 28px; }
    .journey-header h3 { color: white; font-size: 18px; margin-bottom: 4px; }
    .journey-header p { font-size: 13px; opacity: 0.85; }
    .journey-header.fin { background: linear-gradient(135deg, #0d6644, var(--fin-green)); }
    .journey-header.phone { background: linear-gradient(135deg, #5a2d9e, var(--sf-purple)); }

    .journey-steps { padding: 28px; display: flex; flex-direction: column; }

    .journey-step { display: flex; gap: 20px; position: relative; }
    .journey-step:not(:last-child)::after {
      content: ''; position: absolute; left: 19px; top: 44px; bottom: -24px;
      width: 2px; background: var(--gray-200); z-index: 0;
    }

    .step-icon {
      width: 40px; height: 40px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 18px; flex-shrink: 0; position: relative; z-index: 1;
      border: 3px solid white; box-shadow: 0 0 0 2px var(--gray-200);
      margin-top: 4px;
    }

    .step-body { flex: 1; padding-bottom: 32px; }
    .step-act { font-size: 10px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; margin-bottom: 4px; }
    .step-title { font-size: 16px; font-weight: 700; color: var(--gray-900); margin-bottom: 6px; }
    .step-desc { font-size: 13px; color: var(--gray-600); line-height: 1.6; margin-bottom: 10px; }

    .step-talk-track {
      background: var(--gray-50); border-left: 3px solid var(--gray-300);
      border-radius: 0 6px 6px 0; padding: 12px 14px;
      font-size: 13px; color: var(--gray-700); font-style: italic; line-height: 1.6; margin-top: 10px;
    }
    .step-talk-track strong {
      font-style: normal; font-size: 10px; font-weight: 700;
      letter-spacing: 1px; text-transform: uppercase; color: var(--gray-500);
      display: block; margin-bottom: 4px;
    }

    .step-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 10px; }
    .product-tag { font-size: 11px; font-weight: 600; padding: 3px 9px; border-radius: 20px; }
    .tag-service { background: #e8f4fd; color: var(--sf-blue); }
    .tag-agentforce { background: #f3ecfd; color: var(--sf-purple); }
    .tag-slack { background: #f0e6f1; color: var(--sf-slack); }
    .tag-fin { background: var(--fin-green-light); color: var(--fin-green); }
    .tag-einstein { background: #fdf3e6; color: #b35900; }

    .deflection-badge {
      display: inline-flex; align-items: center; gap: 6px;
      background: #e6f9f0; color: var(--sf-green);
      border: 1px solid #b3e8cc; border-radius: 20px;
      padding: 4px 12px; font-size: 12px; font-weight: 600; margin-top: 8px;
    }

    /* ── Case Record Mockup ── */
    .case-record {
      background: white; border-radius: var(--radius);
      box-shadow: var(--shadow-md); border: 1px solid var(--gray-200); overflow: hidden;
    }
    .case-record-header {
      background: var(--sf-blue-dark); color: white;
      padding: 12px 20px; display: flex; justify-content: space-between; align-items: center;
    }
    .case-record-header .case-num { font-size: 12px; opacity: 0.75; }
    .case-record-header .case-title { font-size: 15px; font-weight: 700; }
    .case-record-header .case-status {
      background: #fe9339; color: white; border-radius: 20px;
      padding: 3px 12px; font-size: 11px; font-weight: 700;
    }
    .case-record-body { display: grid; grid-template-columns: 1fr 1fr; }
    .case-col { padding: 20px 24px; }
    .case-col:first-child { border-right: 1px solid var(--gray-200); }
    .case-field { margin-bottom: 14px; }
    .case-field-label {
      font-size: 10px; font-weight: 700; letter-spacing: 1px;
      text-transform: uppercase; color: var(--gray-500); margin-bottom: 3px;
    }
    .case-field-value { font-size: 13px; color: var(--gray-900); font-weight: 500; }
    .case-field-value.highlight { color: var(--sf-blue); font-weight: 600; }
    .case-field-value.red { color: var(--sf-red); font-weight: 600; }
    .case-field-value.green { color: var(--sf-green); font-weight: 600; }
    .case-timeline {
      border-top: 1px solid var(--gray-200); padding: 16px 24px;
      grid-column: 1 / -1;
    }
    .case-timeline h4 { font-size: 11px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--gray-500); margin-bottom: 12px; }
    .timeline-item { display: flex; gap: 12px; margin-bottom: 10px; align-items: flex-start; }
    .timeline-dot {
      width: 8px; height: 8px; border-radius: 50%;
      background: var(--sf-blue); flex-shrink: 0; margin-top: 5px;
    }
    .timeline-dot.green { background: var(--sf-green); }
    .timeline-dot.orange { background: var(--sf-orange); }
    .timeline-dot.purple { background: var(--sf-purple); }
    .timeline-text { font-size: 12px; color: var(--gray-700); line-height: 1.5; }
    .timeline-time { font-size: 11px; color: var(--gray-400); }

    .swarm-panel {
      border-top: 1px solid var(--gray-200);
      grid-column: 1 / -1; padding: 16px 24px;
      background: #faf5ff;
    }
    .swarm-panel h4 {
      font-size: 11px; font-weight: 700; letter-spacing: 1px;
      text-transform: uppercase; color: var(--sf-slack); margin-bottom: 12px;
      display: flex; align-items: center; gap: 6px;
    }
    .swarm-message {
      background: white; border: 1px solid #e8d5f5;
      border-radius: 8px; padding: 10px 14px; margin-bottom: 8px;
    }
    .swarm-sender { font-size: 12px; font-weight: 700; color: var(--sf-slack); margin-bottom: 2px; }
    .swarm-text { font-size: 13px; color: var(--gray-700); line-height: 1.5; }
    .swarm-time { font-size: 11px; color: var(--gray-400); }

    /* ── Case list view ── */
    .case-list-view {
      background: white; border-radius: var(--radius);
      box-shadow: var(--shadow-md); border: 1px solid var(--gray-200); overflow: hidden;
    }
    .list-header {
      background: var(--gray-50); border-bottom: 1px solid var(--gray-200);
      padding: 12px 20px; display: flex; justify-content: space-between; align-items: center;
    }
    .list-header-title { font-size: 14px; font-weight: 700; color: var(--gray-900); }
    .list-header-meta { font-size: 12px; color: var(--gray-500); }
    .list-filters {
      padding: 10px 20px; border-bottom: 1px solid var(--gray-200);
      display: flex; gap: 8px; flex-wrap: wrap;
    }
    .filter-chip {
      font-size: 11px; font-weight: 600; padding: 4px 10px;
      border-radius: 20px; border: 1px solid var(--gray-300);
      background: white; color: var(--gray-700); cursor: default;
    }
    .filter-chip.active { background: var(--sf-blue); color: white; border-color: var(--sf-blue); }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    thead th {
      background: var(--gray-50); border-bottom: 2px solid var(--gray-200);
      padding: 10px 16px; text-align: left; font-size: 11px;
      font-weight: 700; letter-spacing: 0.5px; text-transform: uppercase; color: var(--gray-500);
    }
    tbody tr { border-bottom: 1px solid var(--gray-100); }
    tbody tr:hover { background: var(--sf-blue-light); }
    tbody td { padding: 11px 16px; color: var(--gray-800); vertical-align: middle; }
    .case-link { color: var(--sf-blue); font-weight: 600; text-decoration: none; }
    .status-badge {
      font-size: 11px; font-weight: 700; padding: 3px 9px;
      border-radius: 20px; white-space: nowrap;
    }
    .status-new { background: #fff4e6; color: #7a4000; }
    .status-open { background: #e8f4fd; color: var(--sf-blue-dark); }
    .status-waiting { background: #f3ecfd; color: #4a1a8c; }
    .status-escalated { background: #fdf0f0; color: var(--sf-red); }
    .sla-ok { color: var(--sf-green); font-weight: 600; font-size: 12px; }
    .sla-warn { color: var(--sf-orange); font-weight: 600; font-size: 12px; }
    .sla-breach { color: var(--sf-red); font-weight: 600; font-size: 12px; }

    /* ── Objections ── */
    .objection-card {
      background: white; border-radius: var(--radius);
      box-shadow: var(--shadow); border: 1px solid var(--gray-200); overflow: hidden;
    }
    .objection-q {
      background: #fff8e6; border-bottom: 1px solid #ffe8a0;
      padding: 14px 20px; font-size: 14px; font-weight: 600; color: #7a5000;
    }
    .objection-a { padding: 14px 20px; font-size: 13px; color: var(--gray-700); line-height: 1.6; }

    /* ── Org prep checklist ── */
    .prep-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
    .prep-list li {
      display: flex; align-items: flex-start; gap: 12px;
      font-size: 14px; color: var(--gray-800); line-height: 1.5;
      padding: 10px 14px; border-radius: 8px; border: 1px solid var(--gray-200);
      cursor: pointer; transition: background 0.15s;
    }
    .prep-list li:hover { background: var(--gray-50); }
    .prep-list li.done {
      background: #f0faf4; border-color: #b3dfc4; color: var(--gray-500);
      text-decoration: line-through;
    }
    .prep-list li.done .prep-check { background: var(--sf-green); border-color: var(--sf-green); color: white; }
    .prep-check {
      width: 22px; height: 22px; border-radius: 6px;
      border: 2px solid var(--gray-300); background: white;
      display: flex; align-items: center; justify-content: center;
      flex-shrink: 0; margin-top: 1px; font-size: 13px; font-weight: 700;
      transition: all 0.15s;
    }
    .prep-progress {
      display: flex; align-items: center; gap: 12px; margin-bottom: 16px;
    }
    .prep-progress-bar {
      flex: 1; height: 6px; background: var(--gray-200); border-radius: 3px; overflow: hidden;
    }
    .prep-progress-fill {
      height: 100%; background: var(--sf-green); border-radius: 3px;
      transition: width 0.3s ease; width: 0%;
    }
    .prep-progress-label { font-size: 12px; color: var(--gray-500); white-space: nowrap; }

    /* ── Closing personas ── */
    .persona-closer {
      background: white; border-radius: var(--radius);
      box-shadow: var(--shadow); border: 1px solid var(--gray-200);
      padding: 20px 24px; display: flex; gap: 14px; align-items: flex-start;
    }
    .persona-icon { font-size: 28px; flex-shrink: 0; }
    .persona-name { font-size: 13px; font-weight: 700; color: var(--sf-blue); margin-bottom: 4px; }
    .persona-line { font-size: 14px; color: var(--gray-700); font-style: italic; line-height: 1.5; }

    footer { background: var(--gray-800); color: var(--gray-400); text-align: center; padding: 20px; font-size: 12px; }
  </style>
</head>
<body>

<!-- HEADER -->
<header>
  <div class="header-inner">
    <div class="header-eyebrow">Salesforce Solution Engineering</div>
    <h1>ACHE — Service Cloud Demo Plan</h1>
    <p class="subtitle">American College of Healthcare Executives · Tailored Demo</p>
    <div class="header-meta">
      <span class="meta-pill">📅 Week of Dec 7, 2026</span>
      <span class="meta-pill">⏱ 60–75 min</span>
      <span class="meta-pill">🎯 Replace Zendesk + Ring Central</span>
      <span class="meta-pill">🧵 Two journeys. One system.</span>
    </div>
  </div>
</header>

<main>

  <!-- DISCOVERY -->
  <section>
    <div class="section-label">Discovery Summary</div>
    <h2>What We Heard</h2>
    <div class="highlight-box">
      <strong>The core problem</strong>
      ACHE's customer service team of 5 juggles three systems — Zendesk, Ring Central, and Salesforce — to serve members. Their Salesforce setup is essentially blank after their August 1 go-live. They've outgrown Zendesk and are frustrated with Ring Central. Everything lands in Service Cloud.
    </div>
    <div class="card-grid card-grid-3">
      <div class="pain-card">
        <h3>⚠️ Zendesk</h3>
        <ul>
          <li>Can't rename ticket categories without splitting historical data</li>
          <li>Reports require overnight batch runs — no on-demand</li>
          <li>No unified member view — agents toggle between two systems</li>
          <li>165 unassigned tickets post-holiday, 48-hr SLA at risk</li>
          <li>Internal escalations done via email side-channels</li>
          <li>Broken survey feature</li>
        </ul>
      </div>
      <div class="pain-card">
        <h3>⚠️ Ring Central</h3>
        <ul>
          <li>$5,000 minimum fee to adjust an IVR menu</li>
          <li>Call recordings expire after 30 days — agents write manual notes for every call</li>
          <li>No call-type categorization in reports</li>
          <li>Real-time wallboard is non-functional</li>
          <li>50+ calls/day, 4 agents — no CTI, no screen pop</li>
        </ul>
      </div>
      <div class="pain-card">
        <h3>⚠️ Salesforce</h3>
        <ul>
          <li>August 1 go-live — setup is "essentially blank"</li>
          <li>Prior SI left only a few basic case queues</li>
          <li>No Knowledge base — troubleshooting steps in people's heads only</li>
          <li>CS/IT/Finance still on Zendesk; everyone else on Salesforce</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- STAKEHOLDERS -->
  <section>
    <div class="section-label">Stakeholders</div>
    <h2>Who's in the Room</h2>
    <div class="card-grid card-grid-3">
      <div class="stakeholder-card">
        <div class="name">Glenn Murphy</div>
        <div class="role">IT Leadership · Decision Maker</div>
        <div class="focus">Frustrated with Ring Central's complexity and cost. Described current SF setup as "vanilla." Wants inbound calls to auto-open Salesforce records.</div>
        <div class="wants">
          <span class="tag">CTI / Screen Pop</span>
          <span class="tag">No IVR fees</span>
          <span class="tag">Cost efficiency</span>
        </div>
      </div>
      <div class="stakeholder-card">
        <div class="name">Lisa Lagger</div>
        <div class="role">VP / Business Leader</div>
        <div class="focus">Relationship-driven mindset. Wants CSRs empowered to cross-sell and build relationships. 50/50 self-service vision.</div>
        <div class="wants">
          <span class="tag">Member 360°</span>
          <span class="tag">Self-service</span>
          <span class="tag">Cross-selling</span>
        </div>
      </div>
      <div class="stakeholder-card">
        <div class="name">Dawn</div>
        <div class="role">Customer Service Manager</div>
        <div class="focus">Day-to-day ops owner. Most vocal about pain points. Wants a working wallboard, organized queue, and FTE forecasting data.</div>
        <div class="wants">
          <span class="tag">Real-time wallboard</span>
          <span class="tag">Queue management</span>
          <span class="tag">FTE forecasting</span>
        </div>
      </div>
      <div class="stakeholder-card">
        <div class="name">Lori Trusiak</div>
        <div class="role">Chief Data Officer</div>
        <div class="focus">Focused on membership retention and churn prediction. 3% growth but losing higher-dues members. Non-renewal data via Qualtrics — no predictive capability.</div>
        <div class="wants">
          <span class="tag">Churn signals</span>
          <span class="tag">Retention analytics</span>
          <span class="tag">Marketing Cloud</span>
        </div>
      </div>
      <div class="stakeholder-card">
        <div class="name">Abraham Ortega</div>
        <div class="role">Cross Peak Solutions (SI)</div>
        <div class="focus">Built the current "vanilla" Salesforce setup. Position Service Cloud as the natural next layer on the foundation already built.</div>
        <div class="wants">
          <span class="tag">Implementation path</span>
          <span class="tag">Config over code</span>
        </div>
      </div>
    </div>
  </section>

  <!-- OPENING -->
  <section>
    <div class="section-label">Opening · 5 min</div>
    <h2>The Mirror</h2>
    <div class="card">
      <p style="font-size:14px;color:var(--gray-600);margin-bottom:16px;">No screen share. Recite their own words back before showing anything. Validate the discovery to build immediate trust.</p>
      <div style="background:var(--gray-50);border-left:4px solid var(--sf-blue);border-radius:0 8px 8px 0;padding:16px 20px;font-size:14px;color:var(--gray-700);font-style:italic;line-height:1.7;">
        "Before we show you anything, we want to start with what we heard last week — because the best demos feel less like a pitch and more like a mirror. Dawn, you've got a team of five handling 50+ calls a day, 165 tickets in the queue after a holiday, and your agents are toggling between two systems just to serve one member. Glenn, you asked Ring Central to adjust an IVR menu and got a $5,000 invoice. Lisa, customer service is where relationships are built or broken — and right now your team doesn't have the visibility to build them. Lori, you have 3% membership growth but you're losing your highest-dues-paying members, and you can't yet predict who's about to leave. Today we're going to show you two stories — a member who gets help without ever reaching your team, and a member who calls in and gets the best service experience of their relationship with ACHE. Let's get into it."
      </div>
    </div>
  </section>

  <!-- JOURNEY 1 -->
  <section>
    <div class="section-label">Journey 1 · ~15 min</div>
    <h2>The Fin AI Agent — Self-Service &amp; After-Hours Escalation</h2>

    <div class="journey-wrapper">
      <div class="journey-header fin">
        <h3>🤖 Journey 1 — The Fin AI Agent</h3>
        <p>A routine question gets deflected instantly. A billing question after hours creates a case and callback request — no agent needed in the moment.</p>
      </div>
      <div class="journey-steps">

        <div class="journey-step">
          <div class="step-icon" style="background:var(--fin-green-light);">🔐</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--fin-green);">Step 1 · Deflection</div>
            <div class="step-title">Member asks how to reset their password — resolved instantly</div>
            <div class="step-desc">A member opens the Fin chat widget on the ACHE website and asks how to reset their member portal password. Fin pulls the answer from the Knowledge base and responds in seconds — no human involved, no case created, nothing touches Dawn's queue.</div>
            <div class="deflection-badge">✓ Deflected — no case, no agent time</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "This is the self-service half of the 50/50 balance Lisa described. Busy healthcare executives don't want to wait 48 hours for a reply to a routine question. Fin answers it right now, at any hour, without touching Dawn's queue."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-fin">Fin AI Agent</span>
              <span class="product-tag tag-service">Knowledge Base</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:#fdf3e6;">💳</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-orange);">Step 2 · After-Hours Escalation Attempt</div>
            <div class="step-title">Same member follows up with a billing question — after 5pm</div>
            <div class="step-desc">The member then asks about a billing discrepancy on their membership dues invoice. Fin recognizes this requires a human agent but it's after business hours — no agents are available. Rather than leaving the member without a path forward, Fin offers to create a case and schedule a callback for the next business day.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Fin doesn't just say 'sorry, we're closed.' It offers a path forward. The member stays on the interaction, Fin captures everything, and your team wakes up tomorrow morning with a fully-formed case in the queue — no manual intake, no missed context."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-fin">Fin AI Agent</span>
              <span class="product-tag tag-service">Service Cloud</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:var(--sf-blue-light);">📂</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-blue);">Step 3 · Case + Callback Request Created</div>
            <div class="step-title">A case auto-creates with a callback request — ready for tomorrow</div>
            <div class="step-desc">Service Cloud creates a case pre-populated with the member's identity, the full Fin conversation transcript, case type auto-classified by Einstein as "Billing," and a callback request task assigned to the billing queue. When the team arrives in the morning, it's waiting for them — prioritized, categorized, and ready to work.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Dawn, that case arrived in the queue already categorized, the full chat history attached, and a callback task assigned to the right rep. The member gets called back first thing tomorrow. No one dropped the ball overnight because there was nothing to drop — Fin handled the hand-off automatically."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-service">Service Cloud</span>
              <span class="product-tag tag-einstein">Einstein Classification</span>
              <span class="product-tag tag-fin">Fin AI Agent</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- JOURNEY 2 -->
  <section>
    <div class="section-label">Journey 2 · ~25 min</div>
    <h2>The Inbound Phone Call — Screen Pop, Case &amp; Swarm</h2>

    <div class="journey-wrapper">
      <div class="journey-header phone">
        <h3>📞 Journey 2 — Agentforce Contact Center</h3>
        <p>A member calls in. The agent has full context before saying hello.</p>
      </div>
      <div class="journey-steps">

        <div class="journey-step">
          <div class="step-icon" style="background:#f3ecfd;">📲</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-purple);">Step 1 · Screen Pop</div>
            <div class="step-title">Dr. Sarah Chen calls in — her record surfaces instantly</div>
            <div class="step-desc">Dr. Sarah Chen — a dues-paying FACHE member coming up on renewal — calls the ACHE member services line. Before the agent says a word, Agentforce Contact Center matches her phone number to her Salesforce Contact record and surfaces it on screen.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Glenn, this is exactly what you described wanting — inbound calls that automatically open matching records in Salesforce. No 'can I get your member ID?' No looking her up. Agentforce Contact Center is native to the platform. No third-party integration. No $5,000 IVR change fee. When you need to adjust your call menu, you do it here."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-agentforce">Agentforce Contact Center</span>
              <span class="product-tag tag-service">Service Cloud</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:var(--sf-blue-light);">📋</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-blue);">Step 2 · The Case Record</div>
            <div class="step-title">Agent opens a rich, fully-detailed Case record</div>
            <div class="step-desc">The agent creates a case directly from the call. The record is rich — membership tier, renewal date, prior cases, call association, SLA clock, internal notes, case history all in one place. Show this in detail — this is the contrast with Zendesk.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "This is what your team would see on every case. Prior interactions, member status, SLA timer, the call that opened it — all on one record. No toggling to Salesforce to look up member details. No toggling to Ring Central to find the call. It's all here."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-service">Service Cloud</span>
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- CASE RECORD MOCKUP -->
    <div style="margin-bottom:32px;">
      <p style="font-size:12px;font-weight:700;letter-spacing:1px;text-transform:uppercase;color:var(--gray-500);margin-bottom:12px;">What to show — Case Record Detail</p>
      <div class="case-record">
        <div class="case-record-header">
          <div>
            <div class="case-num">Case · #CS-2026-04821</div>
            <div class="case-title">FACHE Credential — Application Status Inquiry</div>
          </div>
          <div class="case-status">In Progress</div>
        </div>
        <div class="case-record-body">
          <div class="case-col">
            <div class="case-field">
              <div class="case-field-label">Member</div>
              <div class="case-field-value highlight">Dr. Sarah Chen, FACHE</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Membership Tier</div>
              <div class="case-field-value">Fellow — 11-year member</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Renewal Date</div>
              <div class="case-field-value red">Jan 15, 2027 — 45 days</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Case Type</div>
              <div class="case-field-value">FACHE Credential</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Origin</div>
              <div class="case-field-value">📞 Inbound Phone Call</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Assigned To</div>
              <div class="case-field-value">Dawn T. · Credential Queue</div>
            </div>
          </div>
          <div class="case-col">
            <div class="case-field">
              <div class="case-field-label">SLA Status</div>
              <div class="case-field-value sla-warn">⚠ 31 hrs remaining (of 48 hr SLA)</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Priority</div>
              <div class="case-field-value red">High — Renewal at Risk</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Prior Cases (90 days)</div>
              <div class="case-field-value">3 cases — Credential (×2), Event Reg</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Call Duration</div>
              <div class="case-field-value">4m 32s · Auto-logged</div>
            </div>
            <div class="case-field">
              <div class="case-field-label">Description</div>
              <div class="case-field-value">Member submitted FACHE application materials 3 weeks ago. No confirmation received. Requesting status update and timeline for board review.</div>
            </div>
          </div>
          <div class="case-timeline">
            <h4>Activity Timeline</h4>
            <div class="timeline-item">
              <div class="timeline-dot purple"></div>
              <div>
                <div class="timeline-text">📞 Inbound call logged — Agentforce Contact Center · 4m 32s</div>
                <div class="timeline-time">Today, 2:14 PM</div>
              </div>
            </div>
            <div class="timeline-item">
              <div class="timeline-dot orange"></div>
              <div>
                <div class="timeline-text">Case opened and assigned to Credential Queue by Omni-Channel routing</div>
                <div class="timeline-time">Today, 2:15 PM</div>
              </div>
            </div>
            <div class="timeline-item">
              <div class="timeline-dot"></div>
              <div>
                <div class="timeline-text">Prior case closed: FACHE Credential — Password reset for application portal (Oct 14)</div>
                <div class="timeline-time">Oct 14, 2026</div>
              </div>
            </div>
            <div class="timeline-item">
              <div class="timeline-dot green"></div>
              <div>
                <div class="timeline-text">Prior case closed: Event Registration — Congress 2026 registration question (Sep 2)</div>
                <div class="timeline-time">Sep 2, 2026</div>
              </div>
            </div>
          </div>
          <div class="swarm-panel">
            <h4>💬 Slack Swarm — Active</h4>
            <div class="swarm-message">
              <div style="display:flex;justify-content:space-between;align-items:baseline;">
                <div class="swarm-sender">Dawn T. (CS Rep)</div>
                <div class="swarm-time">2:16 PM</div>
              </div>
              <div class="swarm-text">Hey @credentials-team — Dr. Sarah Chen (11-year Fellow, renewal in 45 days) hasn't received confirmation on her FACHE application submitted ~3 weeks ago. Can someone check the board review queue? Case #CS-2026-04821.</div>
            </div>
            <div class="swarm-message">
              <div style="display:flex;justify-content:space-between;align-items:baseline;">
                <div class="swarm-sender">James R. (Credentials)</div>
                <div class="swarm-time">2:23 PM</div>
              </div>
              <div class="swarm-text">Found it — she's on the Dec 10 board review slate. Confirmation email should have gone out but looks like it didn't. I'll resend now and update the case.</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- CONTINUE JOURNEY 2 -->
    <div class="journey-wrapper">
      <div class="journey-steps" style="padding-top:20px;">

        <div class="journey-step">
          <div class="step-icon" style="background:#f0e6f1;">💬</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-slack);">Step 3 · Internal Escalation</div>
            <div class="step-title">Agent launches a Slack Swarm directly from the Case record</div>
            <div class="step-desc">The case requires input from the Credentials team — they need to check the board review queue. Without leaving Salesforce, the agent launches a Slack Swarm from the Case record. The Credentials team joins, confirms her status in minutes, and the resolution is captured back on the case.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "No email side-channel. No case on hold for 48 hours waiting for a reply that never comes. The Credentials team doesn't need to be in Salesforce — they just get a Slack message. The whole conversation threads back to this record. Glenn, same transparency you'd want in a ticketing system, in the tool your team already uses."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-slack">Slack Swarming</span>
              <span class="product-tag tag-service">Service Cloud</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:var(--gray-100);">📊</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--gray-600);">Step 4 · Dawn's View</div>
            <div class="step-title">Pivot to the Case List View — Dawn's queue at a glance</div>
            <div class="step-desc">Zoom out to Dawn's Case list view. She can see every open case across the team — status, SLA health, case type, assigned rep — without opening individual records. This is her morning view, her management tool, her replacement for the Zendesk queue she described.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Dawn, this is your view. Every case your team is working, the SLA clock on each one, who owns it, and what type it is. The 165-ticket backlog you described after Thanksgiving — this is how you work through it without anyone missing a critical member."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-service">Case List View</span>
              <span class="product-tag tag-service">Omni-Channel</span>
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- CASE LIST VIEW MOCKUP -->
    <div style="margin-bottom:32px;">
      <p style="font-size:12px;font-weight:700;letter-spacing:1px;text-transform:uppercase;color:var(--gray-500);margin-bottom:12px;">What to show — Dawn's Case List View</p>
      <div class="case-list-view">
        <div class="list-header">
          <div class="list-header-title">All Open Cases — Dawn's Queue</div>
          <div class="list-header-meta">14 records · Sorted by SLA remaining</div>
        </div>
        <div class="list-filters">
          <span class="filter-chip active">All Open</span>
          <span class="filter-chip">FACHE Credential</span>
          <span class="filter-chip">Membership</span>
          <span class="filter-chip">Event Registration</span>
          <span class="filter-chip">Escalated</span>
          <span class="filter-chip">Waiting</span>
        </div>
        <table>
          <thead>
            <tr>
              <th>Case #</th>
              <th>Member</th>
              <th>Type</th>
              <th>Status</th>
              <th>Assigned To</th>
              <th>SLA</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><a class="case-link" href="#">CS-2026-04821</a></td>
              <td>Dr. Sarah Chen</td>
              <td>FACHE Credential</td>
              <td><span class="status-badge status-escalated">Escalated</span></td>
              <td>Dawn T.</td>
              <td><span class="sla-warn">⚠ 31h left</span></td>
            </tr>
            <tr>
              <td><a class="case-link" href="#">CS-2026-04819</a></td>
              <td>Marcus Webb</td>
              <td>Membership</td>
              <td><span class="status-badge status-waiting">Waiting — Internal</span></td>
              <td>Jess S.</td>
              <td><span class="sla-warn">⚠ 18h left</span></td>
            </tr>
            <tr>
              <td><a class="case-link" href="#">CS-2026-04815</a></td>
              <td>Dr. Priya Nair</td>
              <td>Event Registration</td>
              <td><span class="status-badge status-open">Open</span></td>
              <td>Marcus L.</td>
              <td><span class="sla-ok">✓ 40h left</span></td>
            </tr>
            <tr>
              <td><a class="case-link" href="#">CS-2026-04812</a></td>
              <td>Thomas Brennan</td>
              <td>FACHE Credential</td>
              <td><span class="status-badge status-open">Open</span></td>
              <td>Dawn T.</td>
              <td><span class="sla-ok">✓ 36h left</span></td>
            </tr>
            <tr>
              <td><a class="case-link" href="#">CS-2026-04808</a></td>
              <td>Linda Osei</td>
              <td>Membership</td>
              <td><span class="status-badge status-new">New — Unassigned</span></td>
              <td>—</td>
              <td><span class="sla-breach">🔴 2h left</span></td>
            </tr>
            <tr>
              <td><a class="case-link" href="#">CS-2026-04804</a></td>
              <td>Dr. James Holt</td>
              <td>FACHE Credential</td>
              <td><span class="status-badge status-open">Open</span></td>
              <td>Jess S.</td>
              <td><span class="sla-ok">✓ 44h left</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

  </section>

  <!-- REPORTING -->
  <section>
    <div class="section-label">Reporting &amp; Analytics · ~8 min</div>
    <h2>Reporting &amp; Analytics</h2>
    <div class="card-grid card-grid-2" style="margin-bottom:20px;">
      <div class="card" style="border-top:4px solid var(--sf-purple);">
        <h3 style="color:var(--sf-purple);margin-bottom:8px;">📡 Omni-Channel Supervisor</h3>
        <p style="font-size:13px;color:var(--gray-600);line-height:1.6;margin-bottom:10px;">Show Dawn's real-time supervisor view — live agent status (available, on call, wrap-up), queue depth by channel, longest wait time, and handle time. This is the working wallboard she described. The Ring Central one is non-functional; this one is live.</p>
        <p style="font-size:12px;color:var(--sf-purple);font-weight:600;">Talk Track: "Dawn, this is the monitor that actually works. Live. In Salesforce. No third-party panel."</p>
      </div>
      <div class="card" style="border-top:4px solid var(--sf-blue);">
        <h3 style="color:var(--sf-blue);margin-bottom:8px;">📊 Service Executive Dashboard</h3>
        <p style="font-size:13px;color:var(--gray-600);line-height:1.6;margin-bottom:10px;">Show the Service Executive Dashboard — cases by status, avg handle time, SLA compliance rate, case volume trend by week. On-demand, not overnight batch. Toggle Lisa to show the cross-sell opportunity view: members with 3+ cases flagged for proactive outreach.</p>
        <p style="font-size:12px;color:var(--sf-blue);font-weight:600;">Talk Track: "Glenn, Lisa — this is the view you get to tell the story of your service org to leadership. No pulling data from two systems."</p>
      </div>
    </div>
    <div class="card-grid card-grid-2">
      <div class="card">
        <h3 style="color:var(--sf-blue);margin-bottom:8px;">🏷 Flexible Categorization (Live Demo)</h3>
        <p style="font-size:13px;color:var(--gray-600);line-height:1.6;">Add a new Case Type picklist value live — "Billing Inquiry." Historical data stays intact, all existing reports still work. Direct contrast with the Zendesk anti-pattern Dawn described.</p>
      </div>
      <div class="card">
        <h3 style="color:var(--sf-blue);margin-bottom:8px;">🔴 Lori's Churn Signal</h3>
        <p style="font-size:13px;color:var(--gray-600);line-height:1.6;">Members with 3+ unresolved cases in 90 days within 60 days of renewal = churn risk flag. Feeds directly into a Marketing Cloud retention campaign. Dr. Sarah Chen is on this list.</p>
      </div>
    </div>
  </section>

  <!-- CLOSING LINES -->
  <section>
    <div class="section-label">Closing · 5 min</div>
    <h2>One Line Per Person</h2>
    <div class="card-grid card-grid-2">
      <div class="persona-closer">
        <div class="persona-icon">⚙️</div>
        <div>
          <div class="persona-name">Glenn Murphy</div>
          <div class="persona-line">"No more $5,000 IVR invoices. You control your call routing here."</div>
        </div>
      </div>
      <div class="persona-closer">
        <div class="persona-icon">🤝</div>
        <div>
          <div class="persona-name">Lisa Lagger</div>
          <div class="persona-line">"Every rep sees the full relationship before they say hello. Cross-selling starts from a position of knowledge, not guesswork."</div>
        </div>
      </div>
      <div class="persona-closer">
        <div class="persona-icon">🖥️</div>
        <div>
          <div class="persona-name">Dawn</div>
          <div class="persona-line">"Your team stops toggling. The queue organizes itself. The SLA clock is visible on every single case."</div>
        </div>
      </div>
      <div class="persona-closer">
        <div class="persona-icon">📈</div>
        <div>
          <div class="persona-name">Lori Trusiak</div>
          <div class="persona-line">"You have the data foundation to build the retention model you described — the moment you go live."</div>
        </div>
      </div>
      <div class="persona-closer">
        <div class="persona-icon">🏗️</div>
        <div>
          <div class="persona-name">Abraham Ortega</div>
          <div class="persona-line">"You've already built the Salesforce foundation. Service Cloud is the next layer — and because the core data is already there, the implementation is faster than starting from scratch."</div>
        </div>
      </div>
    </div>
  </section>

  <!-- OBJECTIONS -->
  <section>
    <div class="section-label">Q&amp;A Prep</div>
    <h2>Anticipated Objections</h2>
    <div class="card-grid card-grid-2">
      <div class="objection-card">
        <div class="objection-q">❓ "What happens to our Ring Central contract?"</div>
        <div class="objection-a">Agentforce Contact Center can go live while Ring Central is still active — transition over time, not all at once. Partner Contact Center is also an option if you want to keep RC as the carrier and just integrate it into Salesforce.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "How hard is this to implement?"</div>
        <div class="objection-a">Your member data is already in Salesforce. Case routing, Slack swarming, and Agentforce Contact Center are configuration, not custom code. A focused implementation is 8–12 weeks.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "What does this cost?"</div>
        <div class="objection-a">Service Cloud is licensed per user. Agentforce Contact Center has usage-based pricing (per minute). We can model that against what you're currently paying Ring Central today.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "Does the other team need to be in Salesforce to join a Swarm?"</div>
        <div class="objection-a">No. Anyone with Slack can be pulled into a swarm. They don't need a Salesforce license — Finance, Credentials, Legal — anyone.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "Can our 5-person team actually manage this?"</div>
        <div class="objection-a">The whole point is that it manages itself more. Routing, classification, logging — automated. You're not adding complexity, you're removing the two extra systems they juggle today.</div>
      </div>
    </div>
  </section>

  <!-- ORG PREP -->
  <section>
    <div class="section-label">Org Prep</div>
    <h2>Setup Checklist</h2>
    <p style="font-size:14px;color:var(--gray-600);margin-bottom:16px;">Using the trailsignup org · Estimated 4–5 hours · Click to check off as you go</p>
    <div class="card">
      <div class="prep-progress">
        <div class="prep-progress-bar"><div class="prep-progress-fill" id="prep-fill"></div></div>
        <div class="prep-progress-label" id="prep-label">0 of 13 complete</div>
      </div>
      <ul class="prep-list" id="prep-list">
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure Fin AI Agent on a demo web page — connect to Knowledge base; set up password reset deflection flow and after-hours billing escalation flow</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Create Knowledge article: <em>"How to Reset Your ACHE Member Portal Password"</em> — published to Fin and to the internal agent Knowledge base</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure after-hours business hours in Fin — escalations outside 9–5 CST auto-create a case + callback task instead of routing to a live agent</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Create <strong>Dr. Sarah Chen</strong> Contact record — dues-paying FACHE Fellow, renewal Jan 15 2027, 3 backdated cases (credential ×2, event registration), billing question chat transcript attached</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Populate Case queue with 10–15 cases across 4 categories to show a realistic list view with varied SLA states (green, amber, red)</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Enable Omni-Channel + 3 routing queues: FACHE Credential, Membership/General, Billing</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Add Case Type picklist: FACHE Credential · Membership · Event Registration · Password Reset · Billing Inquiry</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Enable Einstein Case Classification (learning mode is fine)</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure Slack Swarming on the Case record layout — add the Swarm button and the conversation panel to the page</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure Agentforce Contact Center with a trial number; set up screen pop tied to Dr. Sarah Chen's Contact record via phone number match</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Enable Omni-Channel Supervisor view — confirm live agent status tiles, queue depth, and longest wait time display correctly</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Build Service Executive Dashboard: cases by status, avg handle time, SLA compliance %, weekly volume trend, churn-risk member list</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Customize the Case record layout to show all fields in the mockup — member tier, renewal date, prior case count, call duration, SLA indicator, Slack Swarm panel</li>
      </ul>
    </div>
  </section>

  <script>
    function togglePrep(el) {
      el.classList.toggle('done');
      updateProgress();
    }
    function updateProgress() {
      const items = document.querySelectorAll('#prep-list li');
      const done = document.querySelectorAll('#prep-list li.done').length;
      const pct = Math.round((done / items.length) * 100);
      document.getElementById('prep-fill').style.width = pct + '%';
      document.getElementById('prep-label').textContent = done + ' of ' + items.length + ' complete';
    }
  </script>

</main>

<footer>
  ACHE · Salesforce Service Cloud · Demo Plan · Prepared by Grant Varner · Dec 2026
</footer>

</body>
</html>
