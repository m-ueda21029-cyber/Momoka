# Momoka
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>使用電気量モニター</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body { font-family: system-ui, -apple-system, "Hiragino Kaku Gothic ProN", sans-serif; margin: 16px; }
    .row { display:flex; gap:16px; flex-wrap: wrap; align-items: center; }
    .card { border:1px solid #ddd; border-radius: 12px; padding: 12px 14px; }
    .big { font-size: 28px; font-weight: 700; }
    .warn { border-color: #ff6b6b; box-shadow: 0 0 0 3px rgba(255,107,107,.15); }
    button { padding:10px 14px; border-radius: 10px; border:1px solid #ccc; background:#fff; cursor:pointer; }
    input[type="number"]{ padding:8px 10px; border-radius: 10px; border:1px solid #ccc; width:120px; }
    .muted{ color:#666; font-size: 12px; }
    .badge{ display:inline-block; padding:2px 8px; border-radius: 999px; border:1px solid #ccc; font-size:12px; }
    .red{ border-color:#ff6b6b; color:#b00020; }
    .green{ border-color:#7bd389; color:#0b6b2a; }
  </style>
</head>
<body>
  <h1>使用電気量モニター（デモ）</h1>

  <div class="row">
    <div id="statusCard" class="card">
      <div class="muted">現在の消費電力</div>
      <div class="big"><span id="nowW">--</span> W</div>
      <div style="margin-top:6px;">
        <span id="badge" class="badge green">OK</span>
      </div>
    </div>

    <div class="card">
      <div class="muted">しきい値（これ以上で警告）</div>
      <div class="row" style="gap:10px;">
        <input id="threshold" type="number" value="800" min="1" step="10" /> W
        <button id="startBtn">監視開始（音ON）</button>
        <button id="stopBtn" disabled>停止</button>
      </div>
      <div class="muted" style="margin-top:8px;">
        ※ブラウザの仕様で、音を鳴らすには最初にボタン操作が必要です。
      </div>
    </div>
  </div>

  <div class="card" style="margin-top:16px;">
    <canvas id="chart" height="120"></canvas>
  </div>

  <script>
    // ====== 設定 ======
    const INTERVAL_MS = 1000;      // 更新間隔
    const KEEP_POINTS = 60;        // 表示点数（秒）
    const HOLD_SECONDS = 3;        // 何秒連続で超えたら警告するか（誤検知対策）

    // ====== 状態 ======
    let timer = null;
    let overCount = 0;
    let audioCtx = null;

    // ====== UI ======
    const nowWEl = document.getElementById("nowW");
    const thresholdEl = document.getElementById("threshold");
    const statusCard = document.getElementById("statusCard");
    const badge = document.getElementById("badge");
    const startBtn = document.getElementById("startBtn");
    const stopBtn = document.getElementById("stopBtn");

    // ====== Chart.js ======
    const labels = [];
    const dataW = [];
    const ctx = document.getElementById("chart").getContext("2d");
    const chart = new Chart(ctx, {
      type: "line",
      data: {
        labels,
        datasets: [{
          label: "消費電力 (W)",
          data: dataW,
          tension: 0.25,
          pointRadius: 0,
        }]
      },
      options: {
        animation: false,
        responsive: true,
        scales: {
          y: { beginAtZero: true }
        }
      }
    });

    // ====== ダミー電力データ（ここを後で実データに差し替える） ======
    function getPowerW_demo() {
      // ベース + 揺らぎ + たまにピーク
      const base = 350 + 120 * Math.sin(Date.now() / 3500);
      const noise = (Math.random() - 0.5) * 80;
      const spike = (Math.random() < 0.08) ? (400 + Math.random() * 600) : 0;
      return Math.max(0, Math.round(base + noise + spike));
    }

    // ====== 警告音（Web Audio） ======
    function beep() {
      if (!audioCtx) return;
      const o = audioCtx.createOscillator();
      const g = audioCtx.createGain();
      o.connect(g);
      g.connect(audioCtx.destination);

      const t = audioCtx.currentTime;
      o.frequency.setValueAtTime(880, t);
      g.gain.setValueAtTime(0.0001, t);
      g.gain.exponentialRampToValueAtTime(0.15, t + 0.01);
      g.gain.exponentialRampToValueAtTime(0.0001, t + 0.25);

      o.start(t);
      o.stop(t + 0.26);
    }

    function setWarnUI(isWarn) {
      statusCard.classList.toggle("warn", isWarn);
      badge.className = "badge " + (isWarn ? "red" : "green");
      badge.textContent = isWarn ? "警告：しきい値超え" : "OK";
    }

    function tick() {
      const w = getPowerW_demo();
      const th = Number(thresholdEl.value || 0);

      nowWEl.textContent = w.toString();

      // 連続超過カウント
      if (th > 0 && w >= th) overCount++;
      else overCount = 0;

      const isWarn = overCount >= HOLD_SECONDS;
      setWarnUI(isWarn);

      if (isWarn) beep();

      // グラフ更新
      const timeLabel = new Date().toLocaleTimeString("ja-JP", { hour12:false });
      labels.push(timeLabel);
      dataW.push(w);

      if (labels.length > KEEP_POINTS) { labels.shift(); dataW.shift(); }
      chart.update();
    }

    startBtn.addEventListener("click", async () => {
      // 音を出せるようにする（ユーザー操作が必要）
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      if (audioCtx.state === "suspended") await audioCtx.resume();

      if (timer) clearInterval(timer);
      overCount = 0;
      setWarnUI(false);

      timer = setInterval(tick, INTERVAL_MS);
      tick();

      startBtn.disabled = true;
      stopBtn.disabled = false;
    });

    stopBtn.addEventListener("click", () => {
      if (timer) clearInterval(timer);
      timer = null;
      overCount = 0;
      setWarnUI(false);

      startBtn.disabled = false;
      stopBtn.disabled = true;
    });
  </script>
</body>
</html>
