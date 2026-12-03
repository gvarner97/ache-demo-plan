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

    body { font-family: var(--font); background: var(--gray-50); color: var(--gray-900); line-height: 1.6; }

    header {
      background: linear-gradient(135deg, var(--sf-blue-dark) 0%, var(--sf-blue) 100%);
      color: white; padding: 48px 40px 40px;
    }
    .header-inner { max-width: 1100px; margin: 0 auto; }
    .header-eyebrow { font-size: 12px; font-weight: 600; letter-spacing: 1.5px; text-transform: uppercase; opacity: 0.75; margin-bottom: 10px; }
    header h1 { font-size: 36px; font-weight: 700; line-height: 1.2; margin-bottom: 8px; }
    header .subtitle { font-size: 16px; opacity: 0.85; margin-bottom: 28px; }
    .header-meta { display: flex; gap: 12px; flex-wrap: wrap; }
    .meta-pill { background: rgba(255,255,255,0.15); border: 1px solid rgba(255,255,255,0.25); border-radius: 20px; padding: 6px 14px; font-size: 13px; font-weight: 500; }

    main { max-width: 1100px; margin: 0 auto; padding: 40px 40px 80px; }
    section { margin-bottom: 56px; }
    .section-label { font-size: 11px; font-weight: 700; letter-spacing: 1.5px; text-transform: uppercase; color: var(--sf-blue); margin-bottom: 8px; }
    h2 { font-size: 26px; font-weight: 700; color: var(--gray-900); margin-bottom: 24px; }
    h3 { font-size: 16px; font-weight: 700; color: var(--gray-800); margin-bottom: 8px; }

    .card { background: white; border-radius: var(--radius); box-shadow: var(--shadow); padding: 24px; border: 1px solid var(--gray-200); }
    .card-grid { display: grid; gap: 16px; }
    .card-grid-2 { grid-template-columns: repeat(2, 1fr); }
    .card-grid-3 { grid-template-columns: repeat(3, 1fr); }

    @media (max-width: 768px) {
      .card-grid-2, .card-grid-3 { grid-template-columns: 1fr; }
      header { padding: 32px 20px; }
      main { padding: 24px 20px 60px; }
    }

    .stakeholder-card { background: white; border-radius: var(--radius); box-shadow: var(--shadow); padding: 20px; border: 1px solid var(--gray-200); border-top: 4px solid var(--sf-blue); }
    .stakeholder-card .name { font-size: 15px; font-weight: 700; margin-bottom: 2px; }
    .stakeholder-card .role { font-size: 12px; color: var(--sf-blue); font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 10px; }
    .stakeholder-card .focus { font-size: 13px; color: var(--gray-600); line-height: 1.5; }
    .stakeholder-card .wants { margin-top: 10px; display: flex; flex-wrap: wrap; gap: 6px; }
    .tag { font-size: 11px; font-weight: 600; padding: 3px 9px; border-radius: 20px; background: var(--sf-blue-light); color: var(--sf-blue); }

    .pain-card { background: white; border-radius: var(--radius); box-shadow: var(--shadow); padding: 20px 24px; border: 1px solid var(--gray-200); border-left: 4px solid var(--sf-red); }
    .pain-card h3 { color: var(--sf-red); margin-bottom: 10px; }
    .pain-card ul { padding-left: 16px; }
    .pain-card ul li { font-size: 13px; color: var(--gray-800); margin-bottom: 6px; line-height: 1.5; }

    .highlight-box { background: var(--sf-blue-light); border: 1px solid #b3d9f7; border-radius: var(--radius); padding: 20px 24px; font-size: 14px; color: var(--sf-blue-dark); line-height: 1.6; margin-bottom: 24px; }
    .highlight-box strong { display: block; font-size: 15px; margin-bottom: 4px; }

    /* Journey */
    .journey-wrapper { background: white; border-radius: var(--radius); box-shadow: var(--shadow); border: 1px solid var(--gray-200); overflow: hidden; margin-bottom: 32px; }
    .journey-header { color: white; padding: 20px 28px; }
    .journey-header h3 { color: white; font-size: 18px; margin-bottom: 4px; }
    .journey-header p { font-size: 13px; opacity: 0.85; }
    .journey-header.fin { background: linear-gradient(135deg, #0d6644, var(--fin-green)); }
    .journey-header.bridge { background: linear-gradient(135deg, #1a4f7a, var(--sf-blue)); }
    .journey-header.phone { background: linear-gradient(135deg, #5a2d9e, var(--sf-purple)); }

    .journey-steps { padding: 28px; display: flex; flex-direction: column; }
    .journey-step { display: flex; gap: 20px; position: relative; }
    .journey-step:not(:last-child)::after { content: ''; position: absolute; left: 19px; top: 44px; bottom: -24px; width: 2px; background: var(--gray-200); z-index: 0; }
    .step-icon { width: 40px; height: 40px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; position: relative; z-index: 1; border: 3px solid white; box-shadow: 0 0 0 2px var(--gray-200); margin-top: 4px; }
    .step-body { flex: 1; padding-bottom: 32px; }
    .step-act { font-size: 10px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; margin-bottom: 4px; }
    .step-title { font-size: 16px; font-weight: 700; color: var(--gray-900); margin-bottom: 6px; }
    .step-desc { font-size: 13px; color: var(--gray-600); line-height: 1.6; margin-bottom: 10px; }
    .step-talk-track { background: var(--gray-50); border-left: 3px solid var(--gray-300); border-radius: 0 6px 6px 0; padding: 12px 14px; font-size: 13px; color: var(--gray-700); font-style: italic; line-height: 1.6; margin-top: 10px; }
    .step-talk-track strong { font-style: normal; font-size: 10px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--gray-500); display: block; margin-bottom: 4px; }
    .step-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 10px; }
    .product-tag { font-size: 11px; font-weight: 600; padding: 3px 9px; border-radius: 20px; }
    .tag-service { background: #e8f4fd; color: var(--sf-blue); }
    .tag-agentforce { background: #f3ecfd; color: var(--sf-purple); }
    .tag-slack { background: #f0e6f1; color: var(--sf-slack); }
    .tag-fin { background: var(--fin-green-light); color: var(--fin-green); }
    .tag-einstein { background: #fdf3e6; color: #b35900; }
    .tag-nba { background: #fff0f5; color: #c2185b; }

    .deflection-badge { display: inline-flex; align-items: center; gap: 6px; background: #e6f9f0; color: var(--sf-green); border: 1px solid #b3e8cc; border-radius: 20px; padding: 4px 12px; font-size: 12px; font-weight: 600; margin-top: 8px; }

    /* Chat bubble mockup */
    .chat-mockup { background: white; border: 1px solid var(--gray-200); border-radius: 10px; overflow: hidden; margin-top: 12px; max-width: 440px; }
    .chat-header { color: white; padding: 8px 14px; font-size: 12px; font-weight: 700; }
    .chat-header.fin-chat { background: var(--fin-green); }
    .chat-body { padding: 12px; display: flex; flex-direction: column; gap: 8px; }
    .chat-member { align-self: flex-end; background: #f1f1f1; border-radius: 12px 12px 2px 12px; padding: 8px 12px; font-size: 12px; max-width: 82%; color: var(--gray-800); }
    .chat-fin { align-self: flex-start; background: var(--fin-green-light); border-radius: 12px 12px 12px 2px; padding: 8px 12px; font-size: 12px; max-width: 88%; color: var(--gray-800); line-height: 1.6; }
    .chat-system { align-self: center; background: #fff4e6; border: 1px solid #ffd97a; border-radius: 8px; padding: 5px 12px; font-size: 11px; font-weight: 600; color: #7a4000; }

    /* Case record */
    .case-record { background: white; border-radius: var(--radius); box-shadow: var(--shadow-md); border: 1px solid var(--gray-200); overflow: hidden; }
    .case-record-header { background: var(--sf-blue-dark); color: white; padding: 12px 20px; display: flex; justify-content: space-between; align-items: center; }
    .case-record-header .case-num { font-size: 12px; opacity: 0.75; }
    .case-record-header .case-title { font-size: 15px; font-weight: 700; }
    .case-record-header .case-status { background: #fe9339; color: white; border-radius: 20px; padding: 3px 12px; font-size: 11px; font-weight: 700; }
    .case-record-body { display: grid; grid-template-columns: 1fr 1fr; }
    .case-col { padding: 20px 24px; }
    .case-col:first-child { border-right: 1px solid var(--gray-200); }
    .case-field { margin-bottom: 14px; }
    .case-field-label { font-size: 10px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--gray-500); margin-bottom: 3px; }
    .case-field-value { font-size: 13px; color: var(--gray-900); font-weight: 500; }
    .case-field-value.highlight { color: var(--sf-blue); font-weight: 600; }
    .case-field-value.red { color: var(--sf-red); font-weight: 600; }
    .sla-warn { color: var(--sf-orange); font-weight: 600; font-size: 12px; }
    .sla-ok { color: var(--sf-green); font-weight: 600; font-size: 12px; }
    .sla-breach { color: var(--sf-red); font-weight: 600; font-size: 12px; }
    .case-timeline { border-top: 1px solid var(--gray-200); padding: 16px 24px; grid-column: 1 / -1; }
    .case-timeline h4 { font-size: 11px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--gray-500); margin-bottom: 12px; }
    .timeline-item { display: flex; gap: 12px; margin-bottom: 10px; align-items: flex-start; }
    .timeline-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--sf-blue); flex-shrink: 0; margin-top: 5px; }
    .timeline-dot.green { background: var(--sf-green); }
    .timeline-dot.orange { background: var(--sf-orange); }
    .timeline-dot.purple { background: var(--sf-purple); }
    .timeline-text { font-size: 12px; color: var(--gray-700); line-height: 1.5; }
    .timeline-time { font-size: 11px; color: var(--gray-400); }
    .swarm-panel { border-top: 1px solid var(--gray-200); grid-column: 1 / -1; padding: 16px 24px; background: #faf5ff; }
    .swarm-panel h4 { font-size: 11px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--sf-slack); margin-bottom: 12px; display: flex; align-items: center; gap: 6px; }
    .swarm-message { background: white; border: 1px solid #e8d5f5; border-radius: 8px; padding: 10px 14px; margin-bottom: 8px; }
    .swarm-sender { font-size: 12px; font-weight: 700; color: var(--sf-slack); margin-bottom: 2px; }
    .swarm-text { font-size: 13px; color: var(--gray-700); line-height: 1.5; }
    .swarm-time { font-size: 11px; color: var(--gray-400); }

    /* Case list */
    .case-list-view { background: white; border-radius: var(--radius); box-shadow: var(--shadow-md); border: 1px solid var(--gray-200); overflow: hidden; }
    .list-header { background: var(--gray-50); border-bottom: 1px solid var(--gray-200); padding: 12px 20px; display: flex; justify-content: space-between; align-items: center; }
    .list-header-title { font-size: 14px; font-weight: 700; color: var(--gray-900); }
    .list-header-meta { font-size: 12px; color: var(--gray-500); }
    .list-filters { padding: 10px 20px; border-bottom: 1px solid var(--gray-200); display: flex; gap: 8px; flex-wrap: wrap; }
    .filter-chip { font-size: 11px; font-weight: 600; padding: 4px 10px; border-radius: 20px; border: 1px solid var(--gray-300); background: white; color: var(--gray-700); }
    .filter-chip.active { background: var(--sf-blue); color: white; border-color: var(--sf-blue); }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    thead th { background: var(--gray-50); border-bottom: 2px solid var(--gray-200); padding: 10px 16px; text-align: left; font-size: 11px; font-weight: 700; letter-spacing: 0.5px; text-transform: uppercase; color: var(--gray-500); }
    tbody tr { border-bottom: 1px solid var(--gray-100); }
    tbody tr:hover { background: var(--sf-blue-light); }
    tbody td { padding: 11px 16px; color: var(--gray-800); vertical-align: middle; }
    .case-link { color: var(--sf-blue); font-weight: 600; text-decoration: none; }
    .status-badge { font-size: 11px; font-weight: 700; padding: 3px 9px; border-radius: 20px; white-space: nowrap; }
    .status-new { background: #fff4e6; color: #7a4000; }
    .status-open { background: #e8f4fd; color: var(--sf-blue-dark); }
    .status-waiting { background: #f3ecfd; color: #4a1a8c; }
    .status-escalated { background: #fdf0f0; color: var(--sf-red); }

    /* Objections */
    .objection-card { background: white; border-radius: var(--radius); box-shadow: var(--shadow); border: 1px solid var(--gray-200); overflow: hidden; }
    .objection-q { background: #fff8e6; border-bottom: 1px solid #ffe8a0; padding: 14px 20px; font-size: 14px; font-weight: 600; color: #7a5000; }
    .objection-a { padding: 14px 20px; font-size: 13px; color: var(--gray-700); line-height: 1.6; }

    /* Closing personas */
    .persona-closer { background: white; border-radius: var(--radius); box-shadow: var(--shadow); border: 1px solid var(--gray-200); padding: 20px 24px; display: flex; gap: 14px; align-items: flex-start; }
    .persona-icon { font-size: 28px; flex-shrink: 0; }
    .persona-name { font-size: 13px; font-weight: 700; color: var(--sf-blue); margin-bottom: 4px; }
    .persona-line { font-size: 14px; color: var(--gray-700); font-style: italic; line-height: 1.5; }

    /* Org prep checklist */
    .prep-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
    .prep-list li { display: flex; align-items: flex-start; gap: 12px; font-size: 14px; color: var(--gray-800); line-height: 1.5; padding: 10px 14px; border-radius: 8px; border: 1px solid var(--gray-200); cursor: pointer; transition: background 0.15s; }
    .prep-list li:hover { background: var(--gray-50); }
    .prep-list li.done { background: #f0faf4; border-color: #b3dfc4; color: var(--gray-500); text-decoration: line-through; }
    .prep-list li.done .prep-check { background: var(--sf-green); border-color: var(--sf-green); color: white; }
    .prep-check { width: 22px; height: 22px; border-radius: 6px; border: 2px solid var(--gray-300); background: white; display: flex; align-items: center; justify-content: center; flex-shrink: 0; margin-top: 1px; font-size: 13px; font-weight: 700; transition: all 0.15s; }
    .prep-progress { display: flex; align-items: center; gap: 12px; margin-bottom: 16px; }
    .prep-progress-bar { flex: 1; height: 6px; background: var(--gray-200); border-radius: 3px; overflow: hidden; }
    .prep-progress-fill { height: 100%; background: var(--sf-green); border-radius: 3px; transition: width 0.3s ease; width: 0%; }
    .prep-progress-label { font-size: 12px; color: var(--gray-500); white-space: nowrap; }

    @keyframes pulse { 0%, 100% { transform: scale(1); opacity: 1; } 50% { transform: scale(1.15); opacity: 0.8; } }

    footer { background: var(--gray-800); color: var(--gray-400); text-align: center; padding: 20px; font-size: 12px; }
  </style>
</head>
<body>

<header>
  <div class="header-inner">
    <div class="header-eyebrow">Salesforce Solution Engineering</div>
    <h1>ACHE — Service Cloud Demo Plan</h1>
    <p class="subtitle">American College of Healthcare Executives · Tailored Demo</p>
    <div class="header-meta">
      <span class="meta-pill">📅 Week of Dec 7, 2026</span>
      <span class="meta-pill">⏱ 60–75 min</span>
      <span class="meta-pill">🎯 Replace Zendesk + Ring Central</span>
      <span class="meta-pill">🧵 One member. Three touchpoints. One system.</span>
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
      ACHE's 5-person customer service team juggles three systems — Zendesk, Ring Central, and Salesforce — to serve members. Their Salesforce setup is essentially blank after their August 1 go-live. They've outgrown Zendesk and are frustrated with Ring Central. Everything should land in Service Cloud.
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
          <li>Call recordings expire after 30 days — agents write manual notes</li>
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
          <li>No Knowledge base — troubleshooting steps in people's heads</li>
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
          <span class="tag">CTI / Screen Pop</span><span class="tag">No IVR fees</span><span class="tag">Cost efficiency</span>
        </div>
      </div>
      <div class="stakeholder-card">
        <div class="name">Lisa Lagger</div>
        <div class="role">VP / Business Leader</div>
        <div class="focus">Relationship-driven mindset. Wants CSRs empowered to cross-sell and build relationships. 50/50 self-service vision.</div>
        <div class="wants">
          <span class="tag">Member 360°</span><span class="tag">Self-service</span><span class="tag">Cross-selling</span>
        </div>
      </div>
      <div class="stakeholder-card">
        <div class="name">Dawn</div>
        <div class="role">Customer Service Manager</div>
        <div class="focus">Day-to-day ops owner. Most vocal about pain points. Wants a working wallboard, organized queue, and FTE forecasting data.</div>
        <div class="wants">
          <span class="tag">Real-time wallboard</span><span class="tag">Queue management</span><span class="tag">FTE forecasting</span>
        </div>
      </div>
      <div class="stakeholder-card">
        <div class="name">Lori Trusiak</div>
        <div class="role">Chief Data Officer</div>
        <div class="focus">Focused on membership retention and churn prediction. 3% growth but losing higher-dues members. Non-renewal data via Qualtrics — no predictive capability.</div>
        <div class="wants">
          <span class="tag">Churn signals</span><span class="tag">Retention analytics</span><span class="tag">Marketing Cloud</span>
        </div>
      </div>
      <div class="stakeholder-card">
        <div class="name">Abraham Ortega</div>
        <div class="role">Cross Peak Solutions (SI)</div>
        <div class="focus">Built the current "vanilla" Salesforce setup. Position Service Cloud as the natural next layer on the foundation already built.</div>
        <div class="wants">
          <span class="tag">Implementation path</span><span class="tag">Config over code</span>
        </div>
      </div>
    </div>
  </section>

  <!-- OPENING -->
  <section>
    <div class="section-label">Opening · 5 min</div>
    <h2>The Mirror</h2>
    <div class="card">
      <p style="font-size:14px;color:var(--gray-600);margin-bottom:16px;">No screen share. Recite their own words back before showing anything.</p>
      <div style="background:var(--gray-50);border-left:4px solid var(--sf-blue);border-radius:0 8px 8px 0;padding:16px 20px;font-size:14px;color:var(--gray-700);font-style:italic;line-height:1.7;">
        "Before we show you anything, we want to start with what we heard last week — because the best demos feel less like a pitch and more like a mirror. Dawn, you've got a team of five handling 50+ calls a day, 165 tickets in the queue after a holiday, and your agents are toggling between two systems just to serve one member. Glenn, you asked Ring Central to adjust an IVR menu and got a $5,000 invoice. Lisa, customer service is where relationships are built or broken — and right now your team doesn't have the visibility to build them. Lori, you have 3% membership growth but you're losing your highest-dues-paying members, and you can't yet predict who's about to leave. Today we're going to follow one member — from their first question on your website, to a proactive call your team makes before they even think about leaving, to an inbound call that gets resolved without anyone dropping the ball. One member. Three touchpoints. One system. Let's get into it."
      </div>
    </div>
  </section>

  <!-- JOURNEY 1 -->
  <section>
    <div class="section-label">Journey 1 · ~15 min</div>
    <h2>The Fin AI Agent — Self-Service &amp; Live Escalation</h2>

    <div class="journey-wrapper">
      <div class="journey-header fin">
        <h3>🤖 Journey 1 — Fin AI Agent on ACHE.org</h3>
        <p>Two FACHE questions answered instantly from the Knowledge base. A third requires a human — Fin escalates live to Omni-Channel.</p>
      </div>
      <div class="journey-steps">

        <div class="journey-step">
          <div class="step-icon" style="background:var(--fin-green-light);">📋</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--fin-green);">Step 1 · Deflection</div>
            <div class="step-title">"My sponsor submitted verification 2 weeks ago — is there a delay?"</div>
            <div class="step-desc">A member mid-FACHE application opens the Fin chat widget on ACHE.org. They're concerned their portal still shows pending after their sponsor submitted two weeks ago. Fin pulls the standard processing timeline from the Knowledge base and answers immediately — no human involved, no case created.</div>
            <div class="chat-mockup">
              <div class="chat-header fin-chat">💬 ACHE Member Support · Powered by Fin</div>
              <div class="chat-body">
                <div class="chat-member">My sponsor submitted their verification 2 weeks ago but my application portal still shows pending — is there a delay?</div>
                <div class="chat-fin">Sponsor verification submissions are reviewed on a rolling basis. Standard processing time is <strong>3–4 weeks</strong> from submission. If your sponsor submitted 2 weeks ago, your application is within the normal window — you can expect an update by week 4. Is there anything else I can help with?</div>
              </div>
            </div>
            <div class="deflection-badge" style="margin-top:10px;">✓ Deflected — answered from Knowledge Base, no agent time</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "This is a nuanced process question — not a password reset. Fin knew the answer because it's connected to your Knowledge base. That's one fewer case in Dawn's queue, and one fewer member left waiting 48 hours for a reply."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-fin">Fin AI Agent</span>
              <span class="product-tag tag-service">Knowledge Base</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:var(--fin-green-light);">⏱️</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--fin-green);">Step 2 · Second Deflection</div>
            <div class="step-title">"It's been 3 weeks past the stated timeline — can someone look into my application?"</div>
            <div class="step-desc">A week later the same member is back — the timeline has passed. Fin still handles it: explains that members past the 4-week window can submit a formal status inquiry and provides the path forward. Deflected again, but with urgency acknowledged and a clear next step.</div>
            <div class="chat-mockup">
              <div class="chat-header fin-chat">💬 ACHE Member Support · Powered by Fin</div>
              <div class="chat-body">
                <div class="chat-member">I checked and my portal still shows pending even though it's been 3 weeks past the stated timeline — can someone look into my specific application?</div>
                <div class="chat-fin">I understand — that's past the standard window. Members in this situation are eligible to submit a formal <strong>status inquiry</strong>, which typically receives a response within <strong>2 business days</strong>. I can connect you with a credentialing specialist right now, or I can help you submit the inquiry form. Which would you prefer?</div>
              </div>
            </div>
            <div class="deflection-badge" style="margin-top:10px;">✓ Deflected — escalation path offered</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Fin is still handling it — but notice it's already offering a human option. It's not forcing the member down a dead end. It's giving them a choice. That 50/50 self-service balance Lisa described — this is what it looks like in practice."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-fin">Fin AI Agent</span>
              <span class="product-tag tag-service">Knowledge Base</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:#fdf3e6;">🚨</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-orange);">Step 3 · Live Escalation to Omni-Channel</div>
            <div class="step-title">"My sponsor says they submitted but I never got a confirmation — can you verify it was received?"</div>
            <div class="step-desc">Now the member asks something Fin genuinely cannot answer — it requires accessing their specific application record. Fin routes the conversation live to the Credential Queue in Omni-Channel. A CSR accepts with the full 3-message transcript already on screen. A case auto-creates. The member never repeats themselves.</div>
            <div class="chat-mockup">
              <div class="chat-header fin-chat">💬 ACHE Member Support · Powered by Fin</div>
              <div class="chat-body">
                <div class="chat-member">My sponsor says they submitted but I never got a confirmation email — can you verify it was actually received on your end?</div>
                <div class="chat-fin">Verifying sponsor submission receipt requires access to your application record — I want to make sure this gets resolved correctly. I'm connecting you with a credentialing specialist right now. They'll have our full conversation, so you won't need to repeat anything. <strong>One moment…</strong></div>
                <div class="chat-system">↗ Routing to Omni-Channel · FACHE Credential Queue</div>
              </div>
            </div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Fin knows its limits. The moment this became account-specific, it handed off — warmly, with full context. The CSR doesn't ask 'how can I help you today.' They open the conversation and say: 'I can see you're concerned your sponsor submission wasn't received — let me pull up your application right now.'"
            </div>
            <div class="step-tags">
              <span class="product-tag tag-fin">Fin AI Agent</span>
              <span class="product-tag tag-service">Omni-Channel</span>
              <span class="product-tag tag-service">Service Cloud</span>
              <span class="product-tag tag-einstein">Einstein Classification</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- THE BRIDGE -->
  <section>
    <div class="section-label">The Bridge · ~8 min</div>
    <h2>The CSR's Morning — Before the Phone Rings</h2>
    <div class="highlight-box">
      <strong>Transition moment</strong>
      That chat case was resolved. Now it's the next morning. A CSR logs into Salesforce — and before they make a single call, the system already tells them exactly who needs attention and why.
    </div>

    <div class="journey-wrapper">
      <div class="journey-header bridge">
        <h3>🖥️ The CSR Homepage</h3>
        <p>Open cases, overnight queue, and Einstein Next Best Action — proactive signals before the phone even rings.</p>
      </div>
      <div class="journey-steps">

        <div class="journey-step">
          <div class="step-icon" style="background:var(--sf-blue-light);">☀️</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-blue);">Step 1 · The CSR Homepage</div>
            <div class="step-title">Log in — cases, overnight queue, and proactive outreach signals in one view</div>
            <div class="step-desc">The CSR opens Salesforce. Left: their open cases sorted by SLA urgency. Right: an Einstein Next Best Action panel — members flagged for proactive outreach based on keyword signals in cases, renewal timing, case volume, and event history. The system surfaces who to call before the member ever picks up the phone.</div>

            <!-- Homepage mockup -->
            <div style="margin-top:16px;background:var(--gray-50);border:1px solid var(--gray-200);border-radius:12px;overflow:hidden;box-shadow:var(--shadow-md);">
              <div style="background:#032d60;color:white;padding:8px 16px;display:flex;align-items:center;gap:14px;font-size:12px;">
                <span style="font-weight:700;font-size:14px;">⚡ Salesforce</span>
                <span style="opacity:0.6;">Home</span><span style="opacity:0.6;">Cases</span><span style="opacity:0.6;">Contacts</span><span style="opacity:0.6;">Reports</span>
                <div style="margin-left:auto;display:flex;align-items:center;gap:8px;">
                  <div style="width:8px;height:8px;border-radius:50%;background:#2e844a;"></div>
                  <span style="opacity:0.8;">Available — Jess S.</span>
                </div>
              </div>
              <div style="display:grid;grid-template-columns:1fr 1fr;gap:0;">
                <div style="padding:16px;border-right:1px solid var(--gray-200);">
                  <div style="font-size:11px;font-weight:700;letter-spacing:1px;text-transform:uppercase;color:var(--gray-500);margin-bottom:10px;">My Open Cases</div>
                  <div style="background:#fff8e6;border:1px solid #ffd97a;border-left:4px solid var(--sf-orange);border-radius:8px;padding:10px 12px;margin-bottom:8px;">
                    <div style="display:flex;justify-content:space-between;margin-bottom:3px;">
                      <div style="font-size:12px;font-weight:700;color:var(--sf-orange);">🌙 Overnight escalation · CS-2026-04820</div>
                      <div style="font-size:11px;color:var(--gray-400);">3h ago</div>
                    </div>
                    <div style="font-size:13px;font-weight:600;color:var(--gray-900);margin-bottom:2px;">FACHE Credential — Sponsor Verification Not Confirmed</div>
                    <div style="font-size:12px;color:var(--gray-600);">Michael Torres · Fellow · via Fin AI Chat · Full transcript attached</div>
                    <div style="font-size:11px;color:var(--sf-orange);font-weight:600;margin-top:4px;">⚠ SLA: 21h left</div>
                  </div>
                  <div style="background:white;border:1px solid var(--gray-200);border-radius:8px;padding:10px 12px;margin-bottom:8px;">
                    <div style="display:flex;justify-content:space-between;margin-bottom:3px;">
                      <div style="font-size:11px;color:var(--gray-400);">CS-2026-04812</div>
                      <span style="font-size:11px;font-weight:700;padding:2px 8px;border-radius:20px;background:#e8f4fd;color:var(--sf-blue-dark);">Open</span>
                    </div>
                    <div style="font-size:13px;font-weight:600;color:var(--gray-900);margin-bottom:2px;">FACHE Credential — Application Status</div>
                    <div style="font-size:12px;color:var(--gray-600);">Thomas Brennan · <span style="color:var(--sf-green);">✓ 36h left</span></div>
                  </div>
                  <div style="background:white;border:1px solid var(--gray-200);border-radius:8px;padding:10px 12px;">
                    <div style="display:flex;justify-content:space-between;margin-bottom:3px;">
                      <div style="font-size:11px;color:var(--gray-400);">CS-2026-04804</div>
                      <span style="font-size:11px;font-weight:700;padding:2px 8px;border-radius:20px;background:#e8f4fd;color:var(--sf-blue-dark);">Open</span>
                    </div>
                    <div style="font-size:13px;font-weight:600;color:var(--gray-900);margin-bottom:2px;">Membership — Annual Renewal Question</div>
                    <div style="font-size:12px;color:var(--gray-600);">Dr. James Holt · <span style="color:var(--sf-green);">✓ 44h left</span></div>
                  </div>
                </div>
                <div style="padding:16px;">
                  <div style="font-size:11px;font-weight:700;letter-spacing:1px;text-transform:uppercase;color:#c2185b;margin-bottom:10px;">✦ Next Best Action — Members to Watch</div>
                  <div style="background:white;border:1px solid #f5b8d0;border-radius:8px;padding:10px 12px;margin-bottom:8px;">
                    <div style="display:flex;justify-content:space-between;margin-bottom:4px;">
                      <div style="font-size:13px;font-weight:700;color:var(--gray-900);">Dr. Sarah Chen, FACHE</div>
                      <div style="font-size:11px;color:var(--sf-red);font-weight:600;">Renewal 45d</div>
                    </div>
                    <div style="font-size:12px;color:var(--gray-600);margin-bottom:6px;">Fellow · 11-year member · 3 cases / 90 days</div>
                    <div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
                      <span style="font-size:10px;font-weight:700;padding:2px 7px;border-radius:20px;background:#fdf0f0;color:var(--sf-red);">🔴 Renewal at risk</span>
                      <span style="font-size:10px;font-weight:700;padding:2px 7px;border-radius:20px;background:#f3ecfd;color:var(--sf-purple);">keyword: "FACHE board"</span>
                      <span style="font-size:10px;font-weight:700;padding:2px 7px;border-radius:20px;background:#fff4e6;color:#7a4000;">3+ cases / 90d</span>
                    </div>
                    <div style="background:#fff0f5;border:1px solid #f5b8d0;border-radius:6px;padding:7px 10px;font-size:12px;color:#880e4f;">
                      <strong style="display:block;margin-bottom:2px;">✦ Recommended Action</strong>
                      Proactive outbound call — acknowledge credential journey, offer concierge renewal support
                    </div>
                  </div>
                  <div style="background:white;border:1px solid #f5b8d0;border-radius:8px;padding:10px 12px;margin-bottom:8px;">
                    <div style="display:flex;justify-content:space-between;margin-bottom:4px;">
                      <div style="font-size:13px;font-weight:700;color:var(--gray-900);">Dr. Priya Nair</div>
                      <div style="font-size:11px;color:var(--sf-orange);font-weight:600;">Renewal 58d</div>
                    </div>
                    <div style="font-size:12px;color:var(--gray-600);margin-bottom:6px;">Member · Congress 2025 attendee · No 2026 reg</div>
                    <div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
                      <span style="font-size:10px;font-weight:700;padding:2px 7px;border-radius:20px;background:#e6f9f0;color:var(--sf-green);">Congress 2026 upsell</span>
                      <span style="font-size:10px;font-weight:700;padding:2px 7px;border-radius:20px;background:#f3ecfd;color:var(--sf-purple);">keyword: "conference"</span>
                    </div>
                    <div style="background:#fff0f5;border:1px solid #f5b8d0;border-radius:6px;padding:7px 10px;font-size:12px;color:#880e4f;">
                      <strong style="display:block;margin-bottom:2px;">✦ Recommended Action</strong>
                      Outbound call — Congress 2026 early registration, mention returning attendee discount
                    </div>
                  </div>
                  <div style="background:white;border:1px solid #f5b8d0;border-radius:8px;padding:10px 12px;">
                    <div style="display:flex;justify-content:space-between;margin-bottom:4px;">
                      <div style="font-size:13px;font-weight:700;color:var(--gray-900);">Marcus Webb</div>
                      <div style="font-size:11px;color:var(--gray-400);font-weight:600;">Renewal 90d</div>
                    </div>
                    <div style="font-size:12px;color:var(--gray-600);margin-bottom:6px;">Associate Member · Asked about FACHE requirements</div>
                    <div style="display:flex;flex-wrap:wrap;gap:4px;margin-bottom:8px;">
                      <span style="font-size:10px;font-weight:700;padding:2px 7px;border-radius:20px;background:#e8f4fd;color:var(--sf-blue);">FACHE upgrade path</span>
                      <span style="font-size:10px;font-weight:700;padding:2px 7px;border-radius:20px;background:#f3ecfd;color:var(--sf-purple);">keyword: "how do I become"</span>
                    </div>
                    <div style="background:#fff0f5;border:1px solid #f5b8d0;border-radius:6px;padding:7px 10px;font-size:12px;color:#880e4f;">
                      <strong style="display:block;margin-bottom:2px;">✦ Recommended Action</strong>
                      Outbound call — walk through FACHE eligibility, offer to connect with credentialing advisor
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="step-talk-track" style="margin-top:14px;">
              <strong>Talk Track</strong>
              "Lisa, this is where cross-selling actually happens — not at the end of a reactive call, but before the member ever picks up the phone. The system is reading the signals: keyword mentions in cases, renewal timing, case volume, event history. It's surfacing the right member to the right rep at the right moment. That's white-glove service at scale."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-service">Service Cloud</span>
              <span class="product-tag tag-nba">Einstein Next Best Action</span>
              <span class="product-tag tag-einstein">Einstein</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:#fdf3e6;">🤖</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-orange);">Step 2 · Agentforce Talk Track</div>
            <div class="step-title">CSR clicks Dr. Sarah Chen — Agentforce drafts the outbound talk track</div>
            <div class="step-desc">The CSR clicks on Dr. Sarah Chen from the Next Best Action panel. Her Contact record opens with her case history, renewal date, and credential status visible. Agentforce reads the context and surfaces a suggested talk track for the outbound call right on the record.</div>
            <div style="background:#f9f4ff;border:1px solid #d4b8f5;border-radius:10px;padding:16px 18px;margin-top:12px;">
              <div style="font-size:10px;font-weight:700;letter-spacing:1px;text-transform:uppercase;color:var(--sf-purple);margin-bottom:10px;">✦ Agentforce — Suggested Outbound Talk Track</div>
              <div style="font-size:13px;color:var(--gray-800);line-height:1.7;font-style:italic;">"Hi Dr. Chen, this is [Name] from ACHE Member Services. I'm reaching out because I know you're in the middle of your FACHE certification journey, and I wanted to personally make sure everything is on track for you — especially with your renewal coming up in January. I'd love to take a few minutes to walk through where things stand and make sure there's nothing holding you up…"</div>
              <div style="margin-top:10px;font-size:12px;color:var(--gray-600);">
                <strong style="color:var(--gray-700);">Key context:</strong> 3 credential cases in 90 days · Renewal Jan 15 · No open blockers · Last case closed Oct 14
              </div>
            </div>
            <div class="step-talk-track" style="margin-top:12px;">
              <strong>Talk Track</strong>
              "The rep didn't write that opening. Agentforce read the case history, understood the context, and drafted it. The agent's job is to show up informed and empathetic — not to spend five minutes preparing for a two-minute call."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-agentforce">Agentforce</span>
              <span class="product-tag tag-service">Service Cloud</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:var(--fin-green-light);">📞</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--fin-green);">Step 3 · Outbound Call — No Answer</div>
            <div class="step-title">CSR dials Sarah via Agentforce Contact Center — voicemail, callback task created</div>
            <div class="step-desc">The CSR initiates the outbound call directly from the Contact record via Agentforce Contact Center. Sarah doesn't pick up. The CSR leaves a voicemail. The call is auto-logged on the record — duration, outcome, timestamp. A callback task is automatically created and assigned. Nothing falls through the cracks.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Glenn — that call was placed directly from Salesforce. No dialing manually, no switching to Ring Central, no writing a note afterward. The call log is on the record. The callback task is in the queue. If Sarah calls back and a different rep picks up, they see everything."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-agentforce">Agentforce Contact Center</span>
              <span class="product-tag tag-service">Service Cloud</span>
            </div>
          </div>
        </div>

        <div class="journey-step">
          <div class="step-icon" style="background:#f3ecfd;">📲</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-purple);">Step 4 · Incoming Call — Omni-Channel</div>
            <div class="step-title">20 minutes later — Sarah calls back. Screen pop fires. This is Journey 2.</div>
            <div class="step-desc">An inbound call notification appears in the CSR's Omni-Channel widget. Agentforce Contact Center matches Sarah's number to her record instantly. The CSR accepts.</div>
            <div style="background:white;border:1px solid var(--gray-200);border-radius:10px;overflow:hidden;margin-top:12px;max-width:340px;box-shadow:var(--shadow-md);">
              <div style="background:var(--sf-blue-dark);color:white;padding:10px 14px;font-size:12px;font-weight:700;display:flex;align-items:center;gap:8px;"><span>⬤</span> Omni-Channel — Available</div>
              <div style="padding:14px 16px;">
                <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px;">
                  <div style="width:36px;height:36px;border-radius:50%;background:#f3ecfd;display:flex;align-items:center;justify-content:center;font-size:18px;animation:pulse 1.5s infinite;">📞</div>
                  <div>
                    <div style="font-size:13px;font-weight:700;color:var(--gray-900);">Incoming Call</div>
                    <div style="font-size:12px;color:var(--sf-purple);font-weight:600;">Dr. Sarah Chen · +1 (312) 555-0184</div>
                  </div>
                </div>
                <div style="display:flex;gap:8px;">
                  <div style="flex:1;background:var(--sf-green);color:white;border-radius:6px;padding:8px;text-align:center;font-size:12px;font-weight:700;">Accept</div>
                  <div style="flex:1;background:#fdf0f0;color:var(--sf-red);border:1px solid #f5c6c6;border-radius:6px;padding:8px;text-align:center;font-size:12px;font-weight:700;">Decline</div>
                </div>
              </div>
            </div>
            <div class="step-talk-track" style="margin-top:12px;">
              <strong>Talk Track</strong>
              "While the agent was working their queue, an inbound call came in — already matched to Dr. Sarah Chen's record before they said a word. Let's follow that call. This is Journey 2."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-agentforce">Agentforce Contact Center</span>
              <span class="product-tag tag-service">Omni-Channel</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- JOURNEY 2 -->
  <section>
    <div class="section-label">Journey 2 · ~20 min</div>
    <h2>Agentforce Contact Center — Inbound Call, Case &amp; Swarm</h2>

    <div class="journey-wrapper">
      <div class="journey-header phone">
        <h3>📞 Journey 2 — Agentforce Contact Center</h3>
        <p>Dr. Sarah Chen calls in. Screen pop. Rich case record. Internal escalation via Slack Swarm — without leaving Salesforce.</p>
      </div>
      <div class="journey-steps">

        <div class="journey-step">
          <div class="step-icon" style="background:#f3ecfd;">📲</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-purple);">Step 1 · Screen Pop</div>
            <div class="step-title">Sarah's record surfaces before the agent says a word</div>
            <div class="step-desc">The agent accepts the call. Agentforce Contact Center matches Sarah's phone number to her Contact record and surfaces it instantly — 11-year member, Fellow, renewal in 45 days, 3 prior cases, prior call logged from 20 minutes ago. The agent sees the full picture before saying hello.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Glenn — this is what you described wanting. No 'can I get your member ID?' No looking her up while she waits. The record is already there. And because the outbound call from 20 minutes ago is logged on the same record, the agent sees the full picture — this isn't a cold inbound, it's a continuation."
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
            <div class="step-title">Agent opens a rich case — member tier, renewal, SLA, full history</div>
            <div class="step-desc">The agent creates a case directly from the call. Show the record in detail — this is the direct contrast with Zendesk. Everything in one place: membership tier, renewal date, prior cases, SLA clock, call association, description. No toggling to another system.</div>
            <div class="step-tags"><span class="product-tag tag-service">Service Cloud</span></div>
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
            <div class="case-title">FACHE Credential — Application Status &amp; Sponsor Verification</div>
          </div>
          <div class="case-status">In Progress</div>
        </div>
        <div class="case-record-body">
          <div class="case-col">
            <div class="case-field"><div class="case-field-label">Member</div><div class="case-field-value highlight">Dr. Sarah Chen, FACHE</div></div>
            <div class="case-field"><div class="case-field-label">Membership Tier</div><div class="case-field-value">Fellow — 11-year member</div></div>
            <div class="case-field"><div class="case-field-label">Renewal Date</div><div class="case-field-value red">Jan 15, 2027 — 45 days</div></div>
            <div class="case-field"><div class="case-field-label">Case Type</div><div class="case-field-value">FACHE Credential</div></div>
            <div class="case-field"><div class="case-field-label">Origin</div><div class="case-field-value">📞 Inbound Phone Call</div></div>
            <div class="case-field"><div class="case-field-label">Assigned To</div><div class="case-field-value">Dawn T. · Credential Queue</div></div>
          </div>
          <div class="case-col">
            <div class="case-field"><div class="case-field-label">SLA Status</div><div class="case-field-value sla-warn">⚠ 31 hrs remaining (of 48 hr SLA)</div></div>
            <div class="case-field"><div class="case-field-label">Priority</div><div class="case-field-value red">High — Renewal at Risk</div></div>
            <div class="case-field"><div class="case-field-label">Prior Cases (90 days)</div><div class="case-field-value">3 cases — Credential (×2), Event Reg</div></div>
            <div class="case-field"><div class="case-field-label">Call Duration</div><div class="case-field-value">4m 32s · Auto-logged</div></div>
            <div class="case-field"><div class="case-field-label">Description</div><div class="case-field-value">Member submitted FACHE application materials 7 weeks ago. Sponsor claims to have submitted verification but member never received confirmation. Requesting verification of receipt and status update before Dec 10 board review.</div></div>
          </div>
          <div class="case-timeline">
            <h4>Activity Timeline</h4>
            <div class="timeline-item">
              <div class="timeline-dot purple"></div>
              <div><div class="timeline-text">📞 Inbound call logged — Agentforce Contact Center · 4m 32s</div><div class="timeline-time">Today, 2:14 PM</div></div>
            </div>
            <div class="timeline-item">
              <div class="timeline-dot orange"></div>
              <div><div class="timeline-text">📞 Outbound call — no answer, voicemail left · 0m 48s</div><div class="timeline-time">Today, 1:52 PM</div></div>
            </div>
            <div class="timeline-item">
              <div class="timeline-dot orange"></div>
              <div><div class="timeline-text">Case opened and routed to Credential Queue by Omni-Channel</div><div class="timeline-time">Today, 2:15 PM</div></div>
            </div>
            <div class="timeline-item">
              <div class="timeline-dot"></div>
              <div><div class="timeline-text">Prior case closed: FACHE Credential — Application status inquiry (Oct 14)</div><div class="timeline-time">Oct 14, 2026</div></div>
            </div>
            <div class="timeline-item">
              <div class="timeline-dot green"></div>
              <div><div class="timeline-text">Prior case closed: Event Registration — Congress 2026 registration question (Sep 2)</div><div class="timeline-time">Sep 2, 2026</div></div>
            </div>
          </div>
          <div class="swarm-panel">
            <h4>💬 Slack Swarm — Active</h4>
            <div class="swarm-message">
              <div style="display:flex;justify-content:space-between;align-items:baseline;">
                <div class="swarm-sender">Dawn T. (CS Rep)</div><div class="swarm-time">2:16 PM</div>
              </div>
              <div class="swarm-text">Hey @credentials-team — Dr. Sarah Chen (11-year Fellow, renewal Jan 15) has an urgent issue. Her sponsor claims to have submitted verification 7 weeks ago but she never received confirmation. She's worried about missing the Dec 10 board review. Can someone check the submission queue? Case #CS-2026-04821.</div>
            </div>
            <div class="swarm-message">
              <div style="display:flex;justify-content:space-between;align-items:baseline;">
                <div class="swarm-sender">James R. (Credentials)</div><div class="swarm-time">2:24 PM</div>
              </div>
              <div class="swarm-text">Found it — submission was received but got stuck in a manual review queue due to a formatting issue on the sponsor form. She's confirmed for the Dec 10 slate. I'll send her the confirmation email now and update the case.</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="journey-wrapper">
      <div class="journey-steps" style="padding-top:20px;">

        <div class="journey-step">
          <div class="step-icon" style="background:#f0e6f1;">💬</div>
          <div class="step-body">
            <div class="step-act" style="color:var(--sf-slack);">Step 3 · Slack Swarm on the Case Record</div>
            <div class="step-title">Internal escalation — without leaving Salesforce</div>
            <div class="step-desc">The case requires the Credentials team to look up Sarah's submission. Without leaving Salesforce, the agent launches a Slack Swarm directly from the Case record. The Credentials team responds in minutes. The resolution is captured back on the case automatically.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "No email side-channel. No case sitting for 48 hours waiting on a reply. The Credentials team doesn't need to be in Salesforce — they just get a Slack message. The whole conversation threads back to this record. Dawn, this is the internal escalation path your team doesn't have today."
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
            <div class="step-act" style="color:var(--gray-600);">Step 4 · Dawn's Case List &amp; Supervisor View</div>
            <div class="step-title">Zoom out — Dawn's queue and real-time wallboard</div>
            <div class="step-desc">Pivot to Dawn's Case list view: every open case, SLA health, assigned rep, case type — at a glance. Then show the Omni-Channel Supervisor view: live agent status, queue depth, handle times. This is the wallboard she described. The Ring Central one is non-functional. This one is live.</div>
            <div class="step-talk-track">
              <strong>Talk Track</strong>
              "Dawn, this is your view — every case your team is working, the SLA clock on each one. And this is the wallboard that actually works. Live queue depth, agent availability, abandon rate — in Salesforce, not on a broken monitor in the corner of the office."
            </div>
            <div class="step-tags">
              <span class="product-tag tag-service">Case List View</span>
              <span class="product-tag tag-service">Omni-Channel Supervisor</span>
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- CASE LIST VIEW -->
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
        </div>
        <table>
          <thead>
            <tr><th>Case #</th><th>Member</th><th>Type</th><th>Status</th><th>Assigned To</th><th>SLA</th></tr>
          </thead>
          <tbody>
            <tr><td><a class="case-link" href="#">CS-2026-04821</a></td><td>Dr. Sarah Chen</td><td>FACHE Credential</td><td><span class="status-badge status-escalated">Escalated</span></td><td>Dawn T.</td><td><span class="sla-warn">⚠ 31h left</span></td></tr>
            <tr><td><a class="case-link" href="#">CS-2026-04819</a></td><td>Marcus Webb</td><td>Membership</td><td><span class="status-badge status-waiting">Waiting — Internal</span></td><td>Jess S.</td><td><span class="sla-warn">⚠ 18h left</span></td></tr>
            <tr><td><a class="case-link" href="#">CS-2026-04815</a></td><td>Dr. Priya Nair</td><td>Event Registration</td><td><span class="status-badge status-open">Open</span></td><td>Marcus L.</td><td><span class="sla-ok">✓ 40h left</span></td></tr>
            <tr><td><a class="case-link" href="#">CS-2026-04812</a></td><td>Thomas Brennan</td><td>FACHE Credential</td><td><span class="status-badge status-open">Open</span></td><td>Dawn T.</td><td><span class="sla-ok">✓ 36h left</span></td></tr>
            <tr><td><a class="case-link" href="#">CS-2026-04808</a></td><td>Linda Osei</td><td>Membership</td><td><span class="status-badge status-new">New — Unassigned</span></td><td>—</td><td><span class="sla-breach">🔴 2h left</span></td></tr>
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
        <p style="font-size:13px;color:var(--gray-600);line-height:1.6;margin-bottom:10px;">Show Dawn's real-time supervisor view — live agent status (available, on call, wrap-up), queue depth by channel, longest wait time, handle time. This is the working wallboard she described. The Ring Central one is non-functional; this one is live.</p>
        <p style="font-size:12px;color:var(--sf-purple);font-weight:600;">Talk Track: "Dawn, this is the monitor that actually works. Live. In Salesforce. No third-party panel."</p>
      </div>
      <div class="card" style="border-top:4px solid var(--sf-blue);">
        <h3 style="color:var(--sf-blue);margin-bottom:8px;">📊 Service Executive Dashboard</h3>
        <p style="font-size:13px;color:var(--gray-600);line-height:1.6;margin-bottom:10px;">Cases by status, avg handle time, SLA compliance rate, case volume trend by week — on-demand. Toggle to show members with 3+ cases flagged for proactive outreach. No overnight batch.</p>
        <p style="font-size:12px;color:var(--sf-blue);font-weight:600;">Talk Track: "Glenn, Lisa — this is the view you use to tell the story of your service org to leadership. No pulling data from two systems."</p>
      </div>
    </div>
    <div class="card-grid card-grid-2">
      <div class="card">
        <h3 style="color:var(--sf-blue);margin-bottom:8px;">🏷 Flexible Categorization (Live Demo)</h3>
        <p style="font-size:13px;color:var(--gray-600);line-height:1.6;">Add a new Case Type picklist value live — "Board Review Inquiry." Historical data stays intact, all existing reports still work. Direct contrast with the Zendesk anti-pattern Dawn described.</p>
      </div>
      <div class="card">
        <h3 style="color:var(--sf-blue);margin-bottom:8px;">🔴 Lori's Churn Signal</h3>
        <p style="font-size:13px;color:var(--gray-600);line-height:1.6;">Members with 3+ unresolved cases in 90 days within 60 days of renewal = churn risk flag. Feeds into a Marketing Cloud retention campaign. Dr. Sarah Chen is on this list — but because the system caught her proactively, she's already been contacted.</p>
      </div>
    </div>
  </section>

  <!-- CLOSING -->
  <section>
    <div class="section-label">Closing · 5 min</div>
    <h2>One Line Per Person</h2>
    <div class="card-grid card-grid-2">
      <div class="persona-closer">
        <div class="persona-icon">⚙️</div>
        <div>
          <div class="persona-name">Glenn Murphy</div>
          <div class="persona-line">"No more $5,000 IVR invoices. Calls placed and received in Salesforce. Every interaction auto-logged."</div>
        </div>
      </div>
      <div class="persona-closer">
        <div class="persona-icon">🤝</div>
        <div>
          <div class="persona-name">Lisa Lagger</div>
          <div class="persona-line">"Your team stopped reacting and started reaching out. Cross-selling happens before the member even picks up the phone."</div>
        </div>
      </div>
      <div class="persona-closer">
        <div class="persona-icon">🖥️</div>
        <div>
          <div class="persona-name">Dawn</div>
          <div class="persona-line">"Your team stops toggling. The queue organizes itself. The wallboard works. The SLA clock is on every case."</div>
        </div>
      </div>
      <div class="persona-closer">
        <div class="persona-icon">📈</div>
        <div>
          <div class="persona-name">Lori Trusiak</div>
          <div class="persona-line">"Dr. Sarah Chen was a churn risk this morning. By 2pm, someone had already called her. That's the retention model you described — built on data you already have."</div>
        </div>
      </div>
      <div class="persona-closer">
        <div class="persona-icon">🏗️</div>
        <div>
          <div class="persona-name">Abraham Ortega</div>
          <div class="persona-line">"Everything you saw today is configuration on the foundation you already built. No rework. The next layer is already here."</div>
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
        <div class="objection-a">Agentforce Contact Center can go live while Ring Central is still active — transition over time. Partner Contact Center is also an option: keep RC as the carrier, integrate it into Salesforce for screen pop and case logging. Either way, no more $5K IVR change fees.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "How hard is this to implement?"</div>
        <div class="objection-a">Your member data is already in Salesforce. Case routing, Slack swarming, Agentforce Contact Center, and Einstein Next Best Action are configuration, not custom code. A focused implementation is 8–12 weeks.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "What does this cost?"</div>
        <div class="objection-a">Service Cloud is licensed per user. Agentforce Contact Center is usage-based (per minute). We can model that directly against what you're paying Ring Central today.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "Does the other team need Salesforce to join a Swarm?"</div>
        <div class="objection-a">No. Anyone with Slack can join a swarm — Finance, Credentials, Legal. No Salesforce license needed on their end.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "Can our 5-person team actually manage this?"</div>
        <div class="objection-a">The whole point is that it manages itself more. Routing, classification, logging, next best action — automated. You're not adding complexity, you're removing the two extra systems they juggle today.</div>
      </div>
      <div class="objection-card">
        <div class="objection-q">❓ "How does Fin know what to answer?"</div>
        <div class="objection-a">Fin is connected to your Salesforce Knowledge base. You control what it knows. When you add a new article, Fin can answer it. When a question falls outside the Knowledge base, it escalates — it never guesses.</div>
      </div>
    </div>
  </section>

  <!-- ORG PREP -->
  <section>
    <div class="section-label">Org Prep</div>
    <h2>Setup Checklist</h2>
    <p style="font-size:14px;color:var(--gray-600);margin-bottom:16px;">Using the trailsignup org · Estimated 5–6 hours · Click to check off as you go</p>
    <div class="card">
      <div class="prep-progress">
        <div class="prep-progress-bar"><div class="prep-progress-fill" id="prep-fill"></div></div>
        <div class="prep-progress-label" id="prep-label">0 of 15 complete</div>
      </div>
      <ul class="prep-list" id="prep-list">
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure Fin AI Agent on a demo web page — connect to Knowledge base; configure FACHE credential topic handling and live escalation routing to Omni-Channel Credential Queue</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Create Knowledge articles: (1) FACHE sponsor verification processing timeline, (2) how to submit a status inquiry past the 4-week window — both published to Fin</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Create member records: <strong>Michael Torres</strong> (Fellow, Fin chat case with sponsor verification transcript) and <strong>Dr. Sarah Chen</strong> (Fellow, 11-year member, renewal Jan 15 2027, 3 backdated cases)</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Populate Case queue with 10–15 cases across 4 categories with varied SLA states (green, amber, red) for the list view</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Enable Omni-Channel + 3 routing queues: FACHE Credential, Membership/General, Board Review</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Add Case Type picklist: FACHE Credential · Membership · Event Registration · Board Review Inquiry</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Enable Einstein Case Classification (learning mode is fine)</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure Einstein Next Best Action on the CSR Homepage — 3 recommendation strategies: (1) Renewal at risk + 3+ cases, (2) Congress upsell via event history, (3) FACHE upgrade path via keyword</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure Agentforce (Einstein Copilot) on the Contact/Case record — set up talk track recommendation action reading case history and renewal data</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure Agentforce Contact Center with a trial number — screen pop tied to Dr. Sarah Chen's Contact record via phone number match; test inbound and outbound call logging</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Configure Slack Swarming on the Case record layout — add Swarm button and conversation panel to the page</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Enable Omni-Channel Supervisor view — confirm live agent status tiles, queue depth, and handle time display correctly</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Build Service Executive Dashboard: cases by status, avg handle time, SLA compliance %, weekly volume trend, churn-risk member list</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Customize the Case record layout — member tier, renewal date, prior case count, call duration, SLA indicator, Slack Swarm panel, Agentforce talk track panel</li>
        <li onclick="togglePrep(this)"><span class="prep-check">✓</span>Customize CSR Homepage layout — My Cases component (sorted by SLA), Einstein Next Best Action component (Members to Watch), Omni-Channel widget visible</li>
      </ul>
    </div>
  </section>

</main>

<footer>ACHE · Salesforce Service Cloud · Demo Plan · Prepared by Grant Varner · Dec 2026</footer>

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

</body>
</html>
