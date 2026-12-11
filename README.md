<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="theme-color" content="#0f172a" />
  <title>24H Fasting Clock</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --sleep: #6366f1;
      --workout: #f97316;
      --fast: #0ea5e9;
      --meal: #10b981;
      --accent: #38bdf8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body {
      background: var(--bg);
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
      padding: 16px;
    }
    .container { width: 100%; max-width: 440px; display: flex; flex-direction: column; gap: 14px; }
    header { text-align: center; }
    header h1 { font-size: 1.35rem; font-weight: 700; letter-spacing: -0.02em; }
    header p { font-size: 0.85rem; color: var(--muted); margin-top: 2px; }

    .clock-card {
      background: var(--card);
      border-radius: 20px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      align-items: center;
      box-shadow: 0 10px 25px rgba(0,0,0,0.3);
      position: relative;
    }
    svg { width: 100%; max-width: 310px; height: auto; overflow: visible; }

    .status-box {
      text-align: center;
      margin-top: 10px;
      width: 100%;
    }
    .current-phase {
      font-size: 1.15rem;
      font-weight: 700;
      display: inline-block;
      padding: 5px 16px;
      border-radius: 999px;
      margin-bottom: 6px;
    }
    .live-time { font-size: 1.85rem; font-weight: 800; font-variant-numeric: tabular-nums; }
    .next-event { font-size: 0.9rem; color: var(--muted); margin-top: 4px; }

    .controls { display: flex; gap: 10px; width: 100%; }
    button {
      flex: 1;
      border: none;
      border-radius: 14px;
      padding: 14px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.1s, opacity 0.2s;
    }
    button:active { transform: scale(0.98); }
    #startBtn { background: var(--meal); color: #052e16; }
    #startBtn.active { background: #334155; color: var(--text); }
    #testSoundBtn { background: #334155; color: var(--text); flex: 0.45; font-size: 0.85rem; }

    .alert-banner {
      display: none;
      background: #f59e0b;
      color: #1e1b4b;
      padding: 14px;
      border-radius: 14px;
      font-weight: 700;
      text-align: center;
      animation: pulse 1.2s infinite;
      cursor: pointer;
    }
    @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.82; } }

    .schedule-card {
      background: var(--card);
      border-radius: 18px;
      padding: 14px 16px;
    }
    .schedule-card h2 { font-size: 0.9rem; color: var(--muted); margin-bottom: 10px; text-transform: uppercase; letter-spacing: 0.05em; }
    .event-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 0;
      border-bottom: 1px solid rgba(255,255,255,0.06);
    }
    .event-item:last-child { border-bottom: none; }
    .event-left { display: flex; align-items: center; gap: 10px; }
    .dot { width: 12px; height: 12px; border-radius: 50%; flex-shrink: 0; }
    .event-title { font-weight: 600; font-size: 0.95rem; }
    .event-sub { font-size: 0.78rem; color: var(--muted); }
    .event-time { font-size: 0.82rem; font-weight: 600; color: var(--accent); text-align: right; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>24-Hour Fasting & Routine Clock</h1>
      <p>17h Fast • 2 Meals (500–600 kcal) • 30m Workout</p>
    </header>

    <div id="alertBanner" class="alert-banner" onclick="dismissAlert()">
      <div id="alertText">Event Reminder!</div>
      <div style="font-size:0.75rem; font-weight:500; margin-top:4px;">Tap to dismiss</div>
    </div>

    <div class="clock-card">
      <svg id="clockSvg" viewBox="-165 -165 330 330"></svg>
      <div class="status-box">
        <div id="phaseBadge" class="current-phase">Fasting Window</div>
        <div id="liveTime" class="live-time">--:--:--</div>
        <div id="nextEventText" class="next-event">Next: --</div>
      </div>
    </div>

    <div class="controls">
      <button id="startBtn" onclick="toggleClock()">Start Clock & Alerts</button>
      <button id="testSoundBtn" onclick="playChime(true)">Test Chime</button>
    </div>

    <div class="schedule-card">
      <h2>Daily Timeline</h2>
      <div id="scheduleList"></div>
    </div>
  </div>

  <script>
    const SCHEDULE = [
      { start: 0,    end: 360,  name: "Sleep",            sub: "Rest & recovery",                color: "#6366f1", timeStr: "10:00 PM – 6:00 AM" },
      { start: 360,  end: 390,  name: "Morning Workout",  sub: "30 min fasted training",         color: "#f97316", timeStr: "6:00 AM – 6:30 AM" },
      { start: 390,  end: 720,  name: "Fasting Window",   sub: "Water, black coffee, tea",       color: "#0ea5e9", timeStr: "6:30 AM – 12:00 PM" },
      { start: 720,  end: 780,  name: "Meal 1",           sub: "Target: 500–600 kcal (Protein)", color: "#10b981", timeStr: "12:00 PM – 1:00 PM" },
      { start: 780,  end: 1080, name: "Fasting Window",   sub: "Hydrate between meals",          color: "#0ea5e9", timeStr: "1:00 PM – 6:00 PM" },
      { start: 1080, end: 1140, name: "Meal 2",           sub: "Target: 500–600 kcal (Balanced)",color: "#10b981", timeStr: "6:00 PM – 7:00 PM" },
      { start: 1140, end: 1320, name: "Evening Fast",     sub: "Wind down • Water / herbal tea", color: "#0ea5e9", timeStr: "7:00 PM – 10:00 PM" },
      { start: 1320, end: 1440, name: "Sleep",            sub: "Rest & recovery",                color: "#6366f1", timeStr: "10:00 PM – 6:00 AM" }
    ];

    const DISPLAY_EVENTS = [
      SCHEDULE[1],
      SCHEDULE[2],
      SCHEDULE[3],
      SCHEDULE[4],
      SCHEDULE[5],
      SCHEDULE[6],
      SCHEDULE[0]
    ];

    let alertsEnabled = false;
    let lastTriggeredMinute = -1;
    let audioCtx = null;

    function polarToCartesian(r, angleDeg) {
      const rad = (angleDeg - 90) * Math.PI / 180.0;
      return { x: r * Math.cos(rad), y: r * Math.sin(rad) };
    }

    function createArcPath(rOuter, rInner, startMin, endMin) {
      const startAngle = (startMin / 1440) * 360;
      const endAngle = (endMin / 1440) * 360;
      const largeArc = (endAngle - startAngle) > 180 ? 1 : 0;

      const p1 = polarToCartesian(rOuter, startAngle);
      const p2 = polarToCartesian(rOuter, endAngle);
      const p3 = polarToCartesian(rInner, endAngle);
      const p4 = polarToCartesian(rInner, startAngle);

      return [
        `M ${p1.x} ${p1.y}`,
        `A ${rOuter} ${rOuter} 0 ${largeArc} 1 ${p2.x} ${p2.y}`,
        `L ${p3.x} ${p3.y}`,
        `A ${rInner} ${rInner} 0 ${largeArc} 0 ${p4.x} ${p4.y}`,
        "Z"
      ].join(" ");
    }

    function drawClock() {
      const svg = document.getElementById("clockSvg");
      let html = "";

      SCHEDULE.forEach(seg => {
        html += `<path d="${createArcPath(122, 72, seg.start, seg.end)}" fill="${seg.color}" stroke="#1e293b" stroke-width="1.5" />`;
      });

      for (let h = 0; h < 24; h++) {
        const angle = (h / 24) * 360;
        const pIn = polarToCartesian(125, angle);
        const pOut = polarToCartesian(h % 6 === 0 ? 133 : 129, angle);
        html += `<line x1="${pIn.x}" y1="${pIn.y}" x2="${pOut.x}" y2="${pOut.y}" stroke="#94a3b8" stroke-width="${h % 6 === 0 ? 2 : 1}" />`;

        if (h % 2 === 0) {
          const pText = polarToCartesian(147, angle);
          const label = h === 0 ? "12a" : h === 12 ? "12p" : h < 12 ? `${h}a` : `${h - 12}p`;
          html += `<text x="${pText.x}" y="${pText.y}" fill="#cbd5e1" font-size="10.5" font-weight="${h % 6 === 0 ? '700' : '400'}" text-anchor="middle" dominant-baseline="middle">${label}</text>`;
        }
      }

      html += `<line id="timeHand" x1="0" y1="0" x2="0" y2="-118" stroke="#ffffff" stroke-width="3" stroke-linecap="round" />`;
      html += `<circle cx="0" cy="0" r="6" fill="#ffffff" />`;
      svg.innerHTML = html;
    }

    function renderScheduleList() {
      const list = document.getElementById("scheduleList");
      list.innerHTML = DISPLAY_EVENTS.map(ev => `
        <div class="event-item">
          <div class="event-left">
            <span class="dot" style="background:${ev.color}"></span>
            <div>
              <div class="event-title">${ev.name}</div>
              <div class="event-sub">${ev.sub}</div>
            </div>
          </div>
          <div class="event-time">${ev.timeStr}</div>
        </div>
      `).join("");
    }

    function playChime(isTest = false) {
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (audioCtx.state === "suspended") audioCtx.resume();

        const notes = [523.25, 659.25, 783.99];
        notes.forEach((freq, i) => {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(freq, audioCtx.currentTime + i * 0.16);
          gain.gain.setValueAtTime(0.25, audioCtx.currentTime + i * 0.16);
          gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + i * 0.16 + 0.6);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(audioCtx.currentTime + i * 0.16);
          osc.stop(audioCtx.currentTime + i * 0.16 + 0.65);
        });
        if (isTest) showBanner("Chime test successful! Alerts are ready.");
      } catch (e) {
        console.log("Audio blocked until user taps screen.");
      }
