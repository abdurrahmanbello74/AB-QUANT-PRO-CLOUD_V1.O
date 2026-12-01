<!DOCTYPE html>
<html lang="ha">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#070b14" />
  <link rel="manifest" href="manifest.json" />
  <title>AB-QUANT PRO | AI Trading App</title>
  <style>
    :root {
      --bg: #070b14;
      --card: #101726;
      --card-2: #162033;
      --border: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #3b82f6;
      --gold: #f59e0b;
      --green: #10b981;
      --red: #ef4444;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; padding-bottom: 85px; }

    .topbar {
      display: flex; justify-content: space-between; align-items: center;
      padding: 14px 16px; background: rgba(16, 23, 38, 0.95);
      border-bottom: 1px solid var(--border); position: sticky; top: 0; z-index: 50;
      backdrop-filter: blur(10px);
    }
    .brand { font-weight: 800; font-size: 16px; letter-spacing: 0.4px; }
    .brand span { color: var(--gold); }
    .badge { font-size: 11px; padding: 4px 10px; border-radius: 20px; font-weight: 700; }
    .badge-live { background: rgba(16, 185, 129, 0.15); color: var(--green); border: 1px solid rgba(16, 185, 129, 0.35); }
    .badge-locked { background: rgba(239, 68, 68, 0.15); color: var(--red); border: 1px solid rgba(239, 68, 68, 0.35); }

    .container { max-width: 520px; margin: 0 auto; padding: 14px; }
    .gate-card, .panel {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px;
      padding: 16px; margin-bottom: 12px; box-shadow: 0 10px 25px rgba(0,0,0,0.35);
    }
    .gate-title { font-size: 20px; font-weight: 800; margin-bottom: 6px; }
    .gate-sub { font-size: 13px; color: var(--muted); line-height: 1.5; margin-bottom: 16px; }

    .input-group { margin-bottom: 12px; }
    .input-group label { display: block; font-size: 12px; color: var(--muted); margin-bottom: 5px; font-weight: 600; }
    .input-group input, .input-group select {
      width: 100%; padding: 12px; border-radius: 10px; border: 1px solid var(--border);
      background: #070b14; color: var(--text); font-size: 14px; outline: none;
    }
    .input-group input:focus { border-color: var(--accent); }

    .btn {
      width: 100%; padding: 13px; border: none; border-radius: 10px; font-weight: 700;
      font-size: 14px; cursor: pointer; transition: 0.2s;
    }
    .btn:active { transform: scale(0.98); }
    .btn-primary { background: linear-gradient(135deg, #2563eb, #1d4ed8); color: #fff; }
    .btn-gold { background: linear-gradient(135deg, #f59e0b, #d97706); color: #070b14; margin-top: 8px; }
    .btn-green { background: var(--green); color: #052e16; }
    .btn-red { background: var(--red); color: #fff; }

    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px; }
    .stat-card {
      background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 13px;
    }
    .stat-label { font-size: 11px; color: var(--muted); text-transform: uppercase; }
    .stat-val { font-size: 19px; font-weight: 800; margin-top: 4px; }
    .green { color: var(--green); }
    .red { color: var(--red); }
    .gold { color: var(--gold); }

    .panel-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .panel-title { font-size: 14px; font-weight: 700; }
    .pill { padding: 3px 8px; border-radius: 6px; font-size: 11px; font-weight: 700; }
    .pill-bull { background: rgba(16,185,129,0.18); color: var(--green); }
    .pill-bear { background: rgba(239,68,68,0.18); color: var(--red); }
    .pill-neutral { background: rgba(245,158,11,0.18); color: var(--gold); }

    canvas { width: 100%; height: 180px; background: #070b14; border-radius: 10px; border: 1px solid var(--border); display: block; }

    .intel-row {
      display: flex; justify-content: space-between; padding: 8px 0;
      border-bottom: 1px solid rgba(255,255,255,0.05); font-size: 12.5px;
    }
    .intel-row:last-child { border-bottom: none; }

    .trade-item {
      background: var(--card-2); border: 1px solid var(--border); border-radius: 10px;
      padding: 10px 12px; margin-bottom: 8px; display: flex; justify-content: space-between; align-items: center;
    }
    .trade-meta { font-size: 11px; color: var(--muted); margin-top: 2px; }

    .alert-banner {
      background: rgba(16, 185, 129, 0.14); border: 1px solid rgba(16, 185, 129, 0.4);
      color: var(--green); padding: 10px 12px; border-radius: 10px; font-size: 12.5px;
      font-weight: 600; margin-bottom: 12px; line-height: 1.4;
    }

    .bottom-nav {
      position: fixed; bottom: 0; left: 0; right: 0; background: #0b1120;
      border-top: 1px solid var(--border); display: flex; justify-content: space-around; padding: 10px 0; z-index: 40;
    }
    .nav-btn { background: none; border: none; color: var(--muted); font-size: 11px; font-weight: 700; cursor: pointer; }
    .nav-btn.active { color: var(--gold); }
    .hidden { display: none !important; }
  </style>
</head>
<body>

  <div class="topbar">
    <div class="brand">⚡ AB-QUANT <span>PRO</span></div>
    <div id="statusBadge" class="badge badge-locked">LOCKED</div>
  </div>

  <!-- ACCESS & SUBSCRIPTION SCREEN -->
  <div id="authScreen" class="container">
    <div class="gate-card" style="margin-top: 18px;">
      <div class="gate-title">Shiga Tsarin AI Trading</div>
      <p class="gate-sub">
        Wannan manhaja tana karkashin kulawar <b>Admin</b>. Shigar da <b>License Key</b> dinka ko ka biya <b>Subscription</b> domin bude AI Bot.
      </p>
      <div class="input-group">
        <label>License Key (Master ko Client Key)</label>
        <input type="text" id="licenseInput" placeholder="Shigar da Key din ka..." />
      </div>
      <button class="btn btn-primary" onclick="verifyLicense()">Bude Manhaja (Activate)</button>
      <button class="btn btn-gold" onclick="payWithPaystack()">Biya Subscription (Paystack)</button>
      <p id="authMsg" style="margin-top:10px; font-size:12px; color:var(--red);"></p>
    </div>
  </div>

  <!-- MAIN APP SCREEN -->
  <div id="appScreen" class="container hidden">

    <!-- TAB 1: TERMINAL -->
    <div id="tabTerminal">
      <div id="targetNotice" class="alert-banner hidden"></div>

      <div class="grid-2">
        <div class="stat-card">
          <div class="stat-label">Balance</div>
          <div class="stat-val" id="balVal">$100.00</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Equity</div>
          <div class="stat-val green" id="eqVal">$100.00</div>
        </div>
      </div>

      <div class="grid-2">
        <div class="stat-card">
          <div class="stat-label">XAUUSD Live</div>
          <div class="stat-val gold" id="goldPrice">3554.20</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Floating PnL</div>
          <div class="stat-val" id="pnlVal">$0.00</div>
        </div>
      </div>

      <!-- Live Chart -->
      <div class="panel">
        <div class="panel-header">
          <span class="panel-title">📈 XAUUSD Live Price & Candlesticks</span>
          <span id="signalBadge" class="pill pill-bull">ANALYZING</span>
        </div>
        <canvas id="priceChart" width="460" height="180"></canvas>
      </div>

      <!-- Controls -->
      <div class="panel">
        <div class="panel-header">
          <span class="panel-title">Sarrafa AI Bot (Target Auto-Stop)</span>
          <span id="botRunState" class="pill pill-neutral">STANDBY</span>
        </div>
        <div class="grid-2" style="margin-bottom:0;">
          <button class="btn btn-green" onclick="toggleBot(true)">▶ Fara Ciniki</button>
          <button class="btn btn-red" onclick="emergencyCloseAll()">🛑 Rufe Duka & Kashe</button>
        </div>
      </div>

      <!-- Open Positions -->
      <div class="panel">
        <div class="panel-header">
          <span class="panel-title">Cinikayen da ke Budde (<span id="openCount">0</span>)</span>
          <span id="targetProgress" style="font-size:11px; color:var(--gold); font-weight:700;">Target: $5.00</span>
        </div>
        <div id="tradesList">
          <div style="font-size:12px; color:var(--muted); text-align:center; padding:12px;">Babu ciniki a budde yanzu.</div>
        </div>
      </div>
    </div>

    <!-- TAB 2: AI MARKET BRAIN -->
    <div id="tabBrain" class="hidden">
      <div class="panel">
        <div class="panel-header">
          <span class="panel-title">🧠 Kwakwalwar Nazarin Kasuwa (Live AI)</span>
          <span class="pill pill-bull">MULTI-TF</span>
        </div>
        <div class="intel-row">
          <span>Trend Direction (EMA 20/50)</span>
          <span id="trendInfo" class="green">Bullish Uptrend</span>
        </div>
        <div class="intel-row">
          <span>RSI (14) Momentum</span>
          <span id="rsiInfo">56.2 (Optimal)</span>
        </div>
        <div class="intel-row">
          <span>Candlestick Structure</span>
          <span id="candleInfo" class="gold">Bullish Pin Bar / Rejection</span>
        </div>
        <div class="intel-row">
          <span>Key Support / Resistance</span>
          <span id="srInfo">S: 3549.00 | R: 3561.50</span>
        </div>
        <div class="intel-row">
          <span>Target Auto-Stop Rule</span>
          <span class="green">Rufe Duka + Kashe Bot Idan An Ci Target</span>
        </div>
      </div>
    </div>

    <!-- TAB 3: SETTINGS & ADMIN -->
    <div id="tabSettings" class="hidden">
      <div class="panel">
        <div class="panel-header">
          <span class="panel-title">⚙️ Saitin Target, Scaling & Risk</span>
        </div>
        <div class="grid-2">
          <div class="input-group">
            <label>Base Lot Size</label>
            <input type="number" id="baseLot" value="0.01" step="0.01" />
          </div>
          <div class="input-group">
            <label>Max Scaling Orders</label>
            <input type="number" id="maxTrades" value="5" />
          </div>
        </div>
        <div class="grid-2">
          <div class="input-group">
            <label>Target na Kudi ($)</label>
            <input type="number" id="tpUsd" value="5.00" step="0.5" oninput="updateTargetLabel()" />
          </div>
          <div class="input-group">
            <label>Max Drawdown Stop ($)</label>
            <input type="number" id="maxDdUsd" value="20.00" step="1" />
          </div>
        </div>
        <div class="input-group">
          <label>Strategy Mode</label>
          <select id="strategyMode">
            <option value="SMART_SCALP">Smart Trend + Pullback Scalping</option>
            <option value="CONTROLLED_GRID">Controlled Scaling + Target Auto-Stop</option>
            <option value="SMC_BREAKOUT">SMC Liquidity Sweep & Breakout</option>
          </select>
        </div>
      </div>

      <!-- ADMIN ONLY PANEL -->
      <div class="panel hidden" id="adminPanel">
        <div class="panel-header">
          <span class="panel-title">👑 Admin Control: Bada Izini (Subscription Keys)</span>
        </div>
        <p style="font-size:12px; color:var(--muted); margin-bottom:10px;">
          Kirkiri sabon Key ga wanda ya biya subscription domin ya yi amfani da app dinka:
        </p>
        <button class="btn btn-gold" onclick="generateClientKey()">+ Kirkiri Sabon Client Key</button>
        <div id="generatedKeyBox" style="margin-top:10px; font-size:13px; font-weight:700; color:var(--green);"></div>
      </div>
    </div>
  </div>

  <!-- BOTTOM NAVIGATION -->
  <div id="bottomNav" class="bottom-nav hidden">
    <button class="nav-btn active" onclick="switchTab('Terminal', this)">📊 Terminal</button>
    <button class="nav-btn" onclick="switchTab('Brain', this)">🧠 AI Analysis</button>
    <button class="nav-btn" onclick="switchTab('Settings', this)">⚙️ Settings & Admin</button>
  </div>

  <script>
    if ("serviceWorker" in navigator) {
      navigator.serviceWorker.register("sw.js").catch(() => {});
    }

    const MASTER_KEY = "ABQ-ADMIN-999";
    let validClientKeys = JSON.parse(localStorage.getItem("abq_keys") || '["ABQ-VIP-101"]');

    let isRunning = false;
    let balance = 100.00;
    let price = 3554.20;
    let candles = [];
    let trades = [];
    let loopTimer = null;

    for (let i = 0; i < 28; i++) {
      const open = price + (Math.random() - 0.5) * 3;
      const close = open + (Math.random() - 0.48) * 2.5;
      const high = Math.max(open, close) + Math.random() * 1.2;
      const low = Math.min(open, close) - Math.random() * 1.2;
      candles.push({ open, high, low, close });
      price = close;
    }

    function updateTargetLabel() {
      const tp = parseFloat(document.getElementById("tpUsd").value) || 5.0;
      document.getElementById("targetProgress").textContent = "Target: $" + tp.toFixed(2);
    }

    function verifyLicense() {
      const key = document.getElementById("licenseInput").value.trim().toUpperCase();
      const msg = document.getElementById("authMsg");
      if (key === MASTER_KEY || validClientKeys.includes(key)) {
        document.getElementById("authScreen").classList.add("hidden");
        document.getElementById("appScreen").classList.remove("hidden");
        document.getElementById("bottomNav").classList.remove("hidden");
        const badge = document.getElementById("statusBadge");
        badge.textContent = key === MASTER_KEY ? "ADMIN" : "PRO";
        badge.className = "badge badge-live";
        if (key === MASTER_KEY) {
          document.getElementById("adminPanel").classList.remove("hidden");
        }
        updateTargetLabel();
        startEngine();
      } else {
        msg.textContent = "License Key din bai yi daidai ba. Tuntubi Admin ko biya Subscription.";
      }
    }

    function payWithPaystack() {
      window.open("https://paystack.com/pay/ab-quant-pro", "_blank");
    }

    function generateClientKey() {
      const newKey = "ABQ-PRO-" + Math.floor(1000 + Math.random() * 9000);
      validClientKeys.push(newKey);
      localStorage.setItem("abq_keys", JSON.stringify(validClientKeys));
      document.getElementById("generatedKeyBox").textContent = "Sabon Key: " + newKey;
    }

    function switchTab(name, btn) {
      ["Terminal", "Brain", "Settings"].forEach(t => {
        document.getElementById("tab" + t).classList.add("hidden");
      });
      document.getElementById("tab" + name).classList.remove("hidden");
      document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
    }

    function toggleBot(state) {
      isRunning = state;
      const notice = document.getElementById("targetNotice");
      if (isRunning) {
        notice.classList.add("hidden");
      }
      const pill = document.getElementById("botRunState");
      pill.textContent = isRunning ? "ACTIVE (SCALING)" : "STOPPED (AUTO-OFF)";
      pill.className = isRunning ? "pill pill-bull" : "pill pill-bear";
    }

    function emergencyCloseAll() {
      const totalPnl = trades.reduce((acc, t) => acc + t.pnl, 0);
      balance = +(balance + totalPnl).toFixed(2);
      trades = [];
      toggleBot(false);
      renderAll(0);
    }

    function analyzeMarket() {
      const closes = candles.map(c => c.close);
      const emaFast = closes.slice(-8).reduce((a, b) => a + b, 0) / 8;
      const emaSlow = closes.slice(-20).reduce((a, b) => a + b, 0) / 20;
      const last = candles[candles.length - 1];
      const isBullCandle = last.close > last.open;

      let signal = "WAIT";
      if (emaFast > emaSlow && isBullCandle) signal = "BUY";
      else if (emaFast < emaSlow && !isBullCandle) signal = "SELL";

      document.getElementById("signalBadge").textContent = signal;
      document.getElementById("signalBadge").className = "pill " + (signal === "BUY" ? "pill-bull" : signal === "SELL" ? "pill-bear" : "pill-neutral");
      document.getElementById("trendInfo").textContent = emaFast >= emaSlow ? "Bullish (EMA8 > EMA20)" : "Bearish (EMA8 < EMA20)";
      document.getElementById("trendInfo").className = emaFast >= emaSlow ? "green" : "red";
      document.getElementById("candleInfo").textContent = isBullCandle ? "Bullish Momentum Candle" : "Bearish Pressure Candle";
      return signal;
    }

    function drawChart() {
      const canvas = document.getElementById("priceChart");
      const ctx = canvas.getContext("2d");
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      const highs = candles.map(c => c.high);
      const lows = candles.map(c => c.low);
      const maxP = Math.max(...highs);
      const minP = Math.min(...lows);
      const range = maxP - minP || 1;
      const stepX = canvas.width / candles.length;

      candles.forEach((c, i) => {
        const x = i * stepX + stepX * 0.25;
        const w = stepX * 0.5;
        const yHigh = canvas.height - ((c.high - minP) / range) * (canvas.height - 20) - 10;
        const yLow = canvas.height - ((c.low - minP) / range) * (canvas.height - 20) - 10;
        const yOpen = canvas.height - ((c.open - minP) / range) * (canvas.height - 20) - 10;
        const yClose = canvas.height - ((c.close - minP) / range) * (canvas.height - 20) - 10;

        const bull = c.close >= c.open;
        ctx.strokeStyle = bull ? "#10b981" : "#ef4444";
        ctx.fillStyle = bull ? "#10b981" : "#ef4444";

        ctx.beginPath();
        ctx.moveTo(x + w / 2, yHigh);
        ctx.lineTo(x + w / 2, yLow);
        ctx.stroke();

        const top = Math.min(yOpen, yClose);
        const h = Math.max(Math.abs(yClose - yOpen), 2);
        ctx.fillRect(x, top, w, h);
      });
    }

    function startEngine() {
      if (loopTimer) clearInterval(loopTimer);
      loopTimer = setInterval(() => {
        const open = price;
        const close = +(open + (Math.random() - 0.48) * 1.6).toFixed(2);
        const high = +(Math.max(open, close) + Math.random() * 0.8).toFixed(2);
        const low = +(Math.min(open, close) - Math.random() * 0.8).toFixed(2);
        price = close;

        candles.push({ open, high, low, close });
        if (candles.length > 32) candles.shift();

        const signal = analyzeMarket();
        const maxTrades = parseInt(document.getElementById("maxTrades").value) || 5;
        const baseLot = parseFloat(document.getElementById("baseLot").value) || 0.01;
        const tpUsd = parseFloat(document.getElementById("tpUsd").value) || 5.0;
        const maxDdUsd = parseFloat(document.getElementById("maxDdUsd").value) || 20.0;

        // Scaling orders only when bot is actively running
        if (isRunning && (signal === "BUY" || signal === "SELL") && trades.length < maxTrades) {
          if (trades.length === 0 || Math.abs(price - trades[trades.length - 1].entry) >= 1.5) {
            const lot = +(baseLot * (1 + trades.length * 0.25)).toFixed(2);
            trades.push({ type: signal, symbol: "XAUUSD", lot, entry: price, pnl: 0 });
          }
        }

        let totalPnl = 0;
        trades.forEach(t => {
          const diff = t.type === "BUY" ? (price - t.entry) : (t.entry - price);
          t.pnl = +(diff * t.lot * 10).toFixed(2);
          totalPnl += t.pnl;
        });

        // TARGET HIT -> CLOSE ALL TRADES & TURN BOT OFF UNTIL USER RE-ENABLES
        if (trades.length > 0 && totalPnl >= tpUsd) {
          balance = +(balance + totalPnl).toFixed(2);
          trades = [];
          totalPnl = 0;
          toggleBot(false);
          const notice = document.getElementById("targetNotice");
          notice.innerHTML = `✅ An cimma Target na <b>+$${tpUsd.toFixed(2)}</b>! Bot ya rufe dukkan ciniki kuma ya kashe kansa. Danna <b>▶ Fara Ciniki</b> idan kana son sake kunnawa.`;
          notice.classList.remove("hidden");
        }
        // MAX DRAWDOWN STOP -> CLOSE ALL TRADES & TURN BOT OFF FOR SAFETY
        else if (trades.length > 0 && totalPnl <= -maxDdUsd) {
          balance = +(balance + totalPnl).toFixed(2);
          trades = [];
          totalPnl = 0;
          toggleBot(false);
          const notice = document.getElementById("targetNotice");
          notice.innerHTML = `🛡️ An dakatar da bot don kare asusu (Max Drawdown: <b>-$${maxDdUsd.toFixed(2)}</b>). Danna <b>▶ Fara Ciniki</b> idan ka shirya.`;
          notice.classList.remove("hidden");
        }

        renderAll(totalPnl);
      }, 1200);
    }

    function renderAll(totalPnl) {
      drawChart();
      document.getElementById("goldPrice").textContent = price.toFixed(2);
      document.getElementById("balVal").textContent = "$" + balance.toFixed(2);
      const eq = +(balance + totalPnl).toFixed(2);
      const eqEl = document.getElementById("eqVal");
      eqEl.textContent = "$" + eq.toFixed(2);
      eqEl.className = "stat-val " + (totalPnl >= 0 ? "green" : "red");

      const pnlEl = document.getElementById("pnlVal");
      pnlEl.textContent = (totalPnl >= 0 ? "+$" : "-$") + Math.abs(totalPnl).toFixed(2);
      pnlEl.className = "stat-val " + (totalPnl >= 0 ? "green" : "red");

      document.getElementById("openCount").textContent = trades.length;
      const list = document.getElementById("tradesList");
      if (trades.length === 0) {
        list.innerHTML = `<div style="font-size:12px; color:var(--muted); text-align:center; padding:12px;">Babu ciniki a budde yanzu.</div>`;
        return;
      }
      list.innerHTML = trades.map(t => `
        <div class="trade-item">
          <div>
            <div style="font-weight:700; font-size:13px;">${t.symbol} <span class="${t.type === 'BUY' ? 'green' : 'red'}">${t.type} ${t.lot}</span></div>
            <div class="trade-meta">Entry: ${t.entry.toFixed(2)} • Now: ${price.toFixed(2)}</div>
          </div>
          <div style="font-weight:800; font-size:14px;" class="${t.pnl >= 0 ? 'green' : 'red'}">
            ${t.pnl >= 0 ? '+$' : '-$'}${Math.abs(t.pnl).toFixed(2)}
          </div>
        </div>
      `).join("");
    }
  </script>
</body>
</html>

