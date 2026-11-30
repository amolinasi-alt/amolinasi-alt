# Simulador de Serie de Fourier
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Simulador de Serie de Fourier — Voltaje [V]</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: #f8fafc;
      color: #1e293b;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }
    header {
      background: #ffffff;
      border-bottom: 1px solid #e2e8f0;
      padding: 0 24px;
      height: 56px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .brand { display: flex; align-items: center; gap: 10px; }
    .logo {
      width: 28px; height: 28px; border-radius: 8px;
      background: #2563eb; color: #fff;
      display: flex; align-items: center; justify-content: center;
      font-weight: 700; font-size: 16px;
    }
    .brand h1 { font-size: 15px; font-weight: 600; color: #0f172a; }
    .badge {
      font-size: 11px; font-weight: 600; padding: 3px 9px;
      border-radius: 999px; background: #eff6ff; color: #1d4ed8;
      border: 1px solid #dbeafe;
    }
    .btn-export {
      padding: 6px 12px; border-radius: 8px; font-size: 12px; font-weight: 500;
      color: #475569; background: #fff; border: 1px solid #cbd5e1; cursor: pointer;
    }
    .btn-export:hover { background: #f1f5f9; color: #0f172a; }
    main {
      max-width: 1140px; width: 100%; margin: 0 auto; padding: 24px;
      display: grid; grid-template-columns: 320px 1fr; gap: 24px; align-items: start;
    }
    @media (max-width: 860px) { main { grid-template-columns: 1fr; } }
    .card {
      background: #ffffff; border: 1px solid #e2e8f0;
      border-radius: 16px; box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
    }
    .sidebar { padding: 20px; display: flex; flex-direction: column; gap: 18px; }
    .label {
      display: block; font-size: 11px; font-weight: 700;
      text-transform: uppercase; letter-spacing: 0.05em; color: #64748b; margin-bottom: 8px;
    }
    select {
      width: 100%; padding: 10px 12px; border-radius: 10px;
      border: 1px solid #cbd5e1; background: #f8fafc;
      font-size: 13px; font-weight: 500; color: #0f172a; outline: none;
    }
    select:focus { border-color: #2563eb; background: #fff; }
    .desc { font-size: 12px; color: #64748b; line-height: 1.5; margin-top: 8px; }
    hr { border: none; border-top: 1px solid #f1f5f9; }
    .slider-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
    .n-pill {
      font-family: monospace; font-size: 13px; font-weight: 700;
      color: #2563eb; background: #eff6ff; padding: 2px 8px; border-radius: 6px;
    }
    input[type="range"] { width: 100%; accent-color: #2563eb; cursor: pointer; }
    .presets { display: grid; grid-template-columns: repeat(6, 1fr); gap: 6px; margin-top: 10px; }
    .preset-btn {
      padding: 5px 0; border-radius: 7px; font-family: monospace; font-size: 12px;
      border: 1px solid #e2e8f0; background: #fff; color: #475569; cursor: pointer;
    }
    .preset-btn.active { border-color: #2563eb; background: #eff6ff; color: #1d4ed8; font-weight: 700; }
    .toggle-row { display: flex; justify-content: space-between; align-items: center; font-size: 13px; color: #475569; }
    .metrics { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .metric-box { background: #f8fafc; border: 1px solid #f1f5f9; border-radius: 10px; padding: 10px; }
    .metric-title { font-size: 11px; color: #64748b; }
    .metric-val { font-family: monospace; font-size: 12px; font-weight: 700; color: #0f172a; margin-top: 3px; }
    .plot-card { overflow: hidden; }
    .plot-top {
      padding: 12px 20px; border-bottom: 1px solid #f1f5f9;
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px;
    }
    .tabs { background: #f1f5f9; padding: 4px; border-radius: 10px; display: flex; gap: 4px; }
    .tab-btn {
      padding: 5px 12px; border-radius: 7px; border: none; font-size: 12px;
      font-weight: 600; cursor: pointer; background: transparent; color: #64748b;
    }
    .tab-btn.active { background: #fff; color: #0f172a; box-shadow: 0 1px 2px rgba(0,0,0,0.06); }
    .readout { font-family: monospace; font-size: 12px; color: #64748b; display: flex; gap: 14px; }
    .readout strong { color: #0f172a; }
    .readout strong.blue { color: #2563eb; }
    .canvas-wrap { width: 100%; height: 400px; position: relative; background: #fff; }
    canvas { width: 100%; height: 100%; display: block; }
    .plot-footer {
      padding: 12px 20px; background: #f8fafc; border-top: 1px solid #f1f5f9;
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 8px;
      font-size: 12px; color: #64748b;
    }
    .formula { font-family: monospace; color: #0f172a; font-weight: 600; }
    .legend { display: flex; gap: 14px; }
    .legend span { display: inline-flex; align-items: center; gap: 6px; }
    .line-orig { width: 14px; border-top: 2px dashed #94a3b8; }
    .line-approx { width: 14px; border-top: 2px solid #2563eb; }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">∿</div>
      <h1>Simulador de Serie de Fourier</h1>
      <span class="badge">Señal en Voltaje [V]</span>
    </div>
    <button id="btnExportPNG" class="btn-export" type="button">Guardar PNG</button>
  </header>

  <main>
    <aside class="card sidebar">
      <div>
        <label class="label" for="signalSelect">Ejercicio del Taller</label>
        <select id="signalSelect">
          <option value="ej13">Ej. 13 — Cuadrada (T = 3 s, ±2 V)</option>
          <option value="ej14a">Ej. 14a — Triangular (T₀ = 2 s, ±1 V)</option>
          <option value="ej14b">Ej. 14b — Exponencial e^(-t/2) (T₀ = π s)</option>
          <option value="ej14c">Ej. 14c — Tren de pulsos (T₀ = 4 s, 0–1 V)</option>
        </select>
        <p id="signalDesc" class="desc"></p>
      </div>

      <hr />

      <div>
        <div class="slider-header">
          <span class="label" style="margin:0;">Armónicos (N)</span>
          <span id="nBadge" class="n-pill">N = 10</span>
        </div>
        <input id="nSlider" type="range" min="1" max="100" value="10" />
        <div class="presets">
          <button type="button" data-n="1" class="preset-btn">1</button>
          <button type="button" data-n="3" class="preset-btn">3</button>
          <button type="button" data-n="10" class="preset-btn active">10</button>
          <button type="button" data-n="30" class="preset-btn">30</button>
          <button type="button" data-n="80" class="preset-btn">80</button>
          <button type="button" data-n="100" class="preset-btn">100</button>
        </div>
      </div>

      <hr />

      <label class="toggle-row">
        <span>Mostrar señal original v(t)</span>
        <input id="toggleOriginal" type="checkbox" checked />
      </label>

      <div class="metrics">
        <div class="metric-box">
          <div class="metric-title">Nivel DC (a₀)</div>
          <div id="metricDC" class="metric-val">0.000 V</div>
        </div>
        <div class="metric-box">
          <div class="metric-title">Voltaje RMS</div>
          <div id="metricRMS" class="metric-val">0.000 V</div>
        </div>
        <div class="metric-box">
          <div class="metric-title">Periodo T₀</div>
          <div id="metricT0" class="metric-val">3.00 s</div>
        </div>
      </div>
    </aside>

    <section class="card plot-card">
      <div class="plot-top">
        <div class="tabs">
          <button id="tabTime" type="button" class="tab-btn active">Onda v(t) [V]</button>
          <button id="tabSpec" type="button" class="tab-btn">Espectro Cₙ [V]</button>
        </div>
        <div id="readoutBar" class="readout">
          <span>t = <strong id="readT">0.000 s</strong></span>
          <span>vₙ(t) = <strong id="readVn" class="blue">0.000 V</strong></span>
          <span>v(t) = <strong id="readV">0.000 V</strong></span>
        </div>
      </div>

      <div class="canvas-wrap">
        <canvas id="mainCanvas"></canvas>
      </div>

      <div class="plot-footer">
        <div>Serie: <span id="formulaText" class="formula"></span></div>
        <div class="legend">
          <span><i class="line-orig"></i> Original</span>
          <span style="color:#1d4ed8;font-weight:600;"><i class="line-approx"></i> Serie N armónicos</span>
        </div>
      </div>
    </section>
  </main>

  <script>
    const SIGNALS = {
      ej13: {
        desc: "Señal cuadrada centrada en t = 0 con periodo T = 3 s y amplitud de ±2 V.",
        T0: 3, tMin: -4.5, tMax: 4.5, yMin: -2.6, yMax: 2.6, a0: 0,
        formula: "vₙ(t) = Σ [8/(nπ)·sen(nπ/2)] cos(2πnt/3)",
        original(t) {
          return Math.cos((2 * Math.PI * t) / 3) >= 0 ? 2 : -2;
        },
        coeff(n) {
          return { an: (8 / (n * Math.PI)) * Math.sin((n * Math.PI) / 2), bn: 0 };
        }
      },
      ej14a: {
        desc: "Señal triangular impar con T₀ = 2 s: 2t en [-0.5, 0.5] y -2t + 2 en [0.5, 1.5].",
        T0: 2, tMin: -2, tMax: 2, yMin: -1.4, yMax: 1.4, a0: 0,
        formula: "vₙ(t) = Σ [8/(n²π²)·sen(nπ/2)] sen(nπt)",
        original(t) {
          const tau = ((t + 0.5) % 2 + 2) % 2 - 0.5;
          return tau <= 0.5 ? 2 * tau : -2 * tau + 2;
        },
        coeff(n) {
          return { an: 0, bn: (8 / (n * n * Math.PI * Math.PI)) * Math.sin((n * Math.PI) / 2) };
        }
      },
      ej14b: {
        desc: "Señal x₂(t) = e^(-t/2) definida en 0 ≤ t < π con periodo fundamental T₀ = π s.",
        T0: Math.PI, tMin: -Math.PI, tMax: 2 * Math.PI, yMin: -0.2, yMax: 1.25,
        a0: (2 / Math.PI) * (1 - Math.exp(-Math.PI / 2)),
        formula: "vₙ(t) = a₀ + Σ [aₙ cos(2nt) + bₙ sen(2nt)]",
        original(t) {
          const tau = ((t % Math.PI) + Math.PI) % Math.PI;
          return Math.exp(-tau / 2);
        },
        coeff(n) {
          const k = 1 - Math.exp(-Math.PI / 2);
          const denom = Math.PI * (1 + 16 * n * n);
          return { an: (4 * k) / denom, bn: (16 * n * k) / denom };
        }
      },
      ej14c: {
        desc: "Pulsos unipolares de 0 V a +1 V con periodo T₀ = 4 s (activos en [-2, 0] y [2, 4]).",
        T0: 4, tMin: -6, tMax: 8, yMin: -0.3, yMax: 1.35, a0: 0.5,
        formula: "vₙ(t) = 0.5 + Σ [((-1)ⁿ - 1)/(nπ)] sen(nπt/2)",
        original(t) {
          const tau = ((t % 4) + 4) % 4;
          return tau >= 2 ? 1 : 0;
        },
        coeff(n) {
          return { an: 0, bn: (Math.pow(-1, n) - 1) / (n * Math.PI) };
        }
      }
    };

    const state = { key: 'ej13', N: 10, showOriginal: true, tab: 'time', hoverX: null };
    const canvas = document.getElementById('mainCanvas');
    const ctx = canvas.getContext('2d');

    function evalFourier(sig, t, N) {
      const w0 = (2 * Math.PI) / sig.T0;
      let sum = sig.a0;
      for (let n = 1; n <= N; n++) {
        const { an, bn } = sig.coeff(n);
        if (an !== 0) sum += an * Math.cos(n * w0 * t);
        if (bn !== 0) sum += bn * Math.sin(n * w0 * t);
      }
      return sum;
    }

    function computeRMS(sig, N) {
      let sq = sig.a0 * sig.a0;
      for (let n = 1; n <= N; n++) {
        const { an, bn } = sig.coeff(n);
        sq += 0.5 * (an * an + bn * bn);
      }
      return Math.sqrt(sq);
    }

    function updateMetrics() {
      const sig = SIGNALS[state.key];
      document.getElementById('signalDesc').textContent = sig.desc;
      document.getElementById('formulaText').textContent = sig.formula;
      document.getElementById('metricDC').textContent = sig.a0.toFixed(3) + ' V';
      document.getElementById('metricRMS').textContent = computeRMS(sig, state.N).toFixed(3) + ' V';
      document.getElementById('metricT0').textContent = state.key === 'ej14b' ? 'π s (3.14)' : sig.T0.toFixed(2) + ' s';
    }

    function drawTimeDomain(w, h) {
      const sig = SIGNALS[state.key];
      const pad = { top: 24, right: 24, bottom: 42, left: 64 };
      const pw = w - pad.left - pad.right;
      const ph = h - pad.top - pad.bottom;
      const mapX = t => pad.left + ((t - sig.tMin) / (sig.tMax - sig.tMin)) * pw;
      const mapY = v => pad.top + ((sig.yMax - v) / (sig.yMax - sig.yMin)) * ph;

      ctx.strokeStyle = '#f1f5f9';
      ctx.lineWidth = 1;
      ctx.font = '11px monospace';
      ctx.fillStyle = '#64748b';
      ctx.textAlign = 'right';
      ctx.textBaseline = 'middle';

      for (let i = 0; i <= 6; i++) {
        const v = sig.yMin + (i / 6) * (sig.yMax - sig.yMin);
        const y = mapY(v);
        ctx.beginPath(); ctx.moveTo(pad.left, y); ctx.lineTo(w - pad.right, y); ctx.stroke();
        ctx.fillText(v.toFixed(1) + ' V', pad.left - 8, y);
      }

      ctx.textAlign = 'center';
      ctx.textBaseline = 'top';
      for (let i = 0; i <= 8; i++) {
        const t = sig.tMin + (i / 8) * (sig.tMax - sig.tMin);
        const x = mapX(t);
        ctx.beginPath(); ctx.moveTo(x, pad.top); ctx.lineTo(x, h - pad.bottom); ctx.stroke();
        ctx.fillText(t.toFixed(2), x, h - pad.bottom + 8);
      }

      ctx.strokeStyle = '#cbd5e1';
      ctx.lineWidth = 1.2;
      if (sig.yMin <= 0 && sig.yMax >= 0) {
        const y0 = mapY(0);
        ctx.beginPath(); ctx.moveTo(pad.left, y0); ctx.lineTo(w - pad.right, y0); ctx.stroke();
      }
      if (sig.tMin <= 0 && sig.tMax >= 0) {
        const x0 = mapX(0);
        ctx.beginPath(); ctx.moveTo(x0, pad.top); ctx.lineTo(x0, h - pad.bottom); ctx.stroke();
      }

      ctx.fillStyle = '#475569';
      ctx.font = '600 11px sans-serif';
      ctx.fillText('Tiempo t [s]', pad.left + pw / 2, h - 14);

      ctx.save();
      ctx.translate(16, pad.top + ph / 2);
      ctx.rotate(-Math.PI / 2);
      ctx.fillText('Voltaje v(t) [V]', 0, 0);
      ctx.restore();

      const samples = 900;
      if (state.showOriginal) {
        ctx.save();
        ctx.strokeStyle = '#94a3b8';
        ctx.lineWidth = 1.6;
        ctx.setLineDash([5, 4]);
        ctx.beginPath();
        for (let i = 0; i <= samples; i++) {
          const t = sig.tMin + (i / samples) * (sig.tMax - sig.tMin);
          const x = mapX(t), y = mapY(sig.original(t));
          if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
        }
        ctx.stroke();
        ctx.restore();
      }

      ctx.save();
      ctx.strokeStyle = '#2563eb';
      ctx.lineWidth = 2.2;
      ctx.beginPath();
      for (let i = 0; i <= samples; i++) {
        const t = sig.tMin + (i / samples) * (sig.tMax - sig.tMin);
        const x = mapX(t), y = mapY(evalFourier(sig, t, state.N));
        if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
      }
      ctx.stroke();
      ctx.restore();

      if (state.hoverX !== null && state.hoverX >= pad.left && state.hoverX <= w - pad.right) {
        const tHover = sig.tMin + ((state.hoverX - pad.left) / pw) * (sig.tMax - sig.tMin);
        const vnHover = evalFourier(sig, tHover, state.N);
        const vOrigHover = sig.original(tHover);
        const xPos = mapX(tHover), yPos = mapY(vnHover);

        ctx.save();
        ctx.strokeStyle = '#93c5fd';
        ctx.setLineDash([3, 3]);
        ctx.beginPath(); ctx.moveTo(xPos, pad.top); ctx.lineTo(xPos, h - pad.bottom); ctx.stroke();
        ctx.restore();

        ctx.fillStyle = '#2563eb';
        ctx.beginPath(); ctx.arc(xPos, yPos, 4.5, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#fff'; ctx.lineWidth = 1.5; ctx.stroke();

        document.getElementById('readT').textContent = tHover.toFixed(3) + ' s';
        document.getElementById('readVn').textContent = vnHover.toFixed(3) + ' V';
        document.getElementById('readV').textContent = vOrigHover.toFixed(3) + ' V';
      }
    }

    function drawSpectrum(w, h) {
      const sig = SIGNALS[state.key];
      const pad = { top: 24, right: 24, bottom: 42, left: 64 };
      const pw = w - pad.left - pad.right;
      const ph = h - pad.top - pad.bottom;

      const maxN = Math.min(state.N, 40);
      const coeffs = [{ n: 0, c: Math.abs(sig.a0) }];
      let maxC = Math.max(Math.abs(sig.a0), 0.1);

      for (let n = 1; n <= maxN; n++) {
        const { an, bn } = sig.coeff(n);
        const cn = Math.hypot(an, bn);
        if (cn > maxC) maxC = cn;
        coeffs.push({ n, c: cn });
      }
      maxC *= 1.15;

      const mapX = n => pad.left + ((n + 0.5) / (maxN + 1)) * pw;
      const mapY = c => pad.top + ((maxC - c) / maxC) * ph;

      ctx.strokeStyle = '#f1f5f9';
      ctx.font = '11px monospace';
      ctx.fillStyle = '#64748b';
      ctx.textAlign = 'right';
      ctx.textBaseline = 'middle';

      for (let i = 0; i <= 5; i++) {
        const c = (i / 5) * maxC;
        const y = mapY(c);
        ctx.beginPath(); ctx.moveTo(pad.left, y); ctx.lineTo(w - pad.right, y); ctx.stroke();
        ctx.fillText(c.toFixed(2) + ' V', pad.left - 8, y);
      }

      const y0 = mapY(0);
      ctx.strokeStyle = '#cbd5e1';
      ctx.beginPath(); ctx.moveTo(pad.left, y0); ctx.lineTo(w - pad.right, y0); ctx.stroke();

      ctx.textAlign = 'center';
      ctx.textBaseline = 'top';
      const stepLabel = maxN <= 15 ? 1 : maxN <= 30 ? 2 : 5;

      coeffs.forEach(item => {
        const x = mapX(item.n), y = mapY(item.c);
        ctx.strokeStyle = '#2563eb'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(x, y0); ctx.lineTo(x, y); ctx.stroke();
        ctx.fillStyle = '#2563eb';
        ctx.beginPath(); ctx.arc(x, y, 4, 0, Math.PI * 2); ctx.fill();
        if (item.n % stepLabel === 0) {
          ctx.fillStyle = '#64748b';
          ctx.fillText(item.n, x, y0 + 8);
        }
      });

      ctx.fillStyle = '#475569';
      ctx.font = '600 11px sans-serif';
      ctx.fillText('Índice del Armónico (n)', pad.left + pw / 2, h - 14);

      ctx.save();
      ctx.translate(16, pad.top + ph / 2);
      ctx.rotate(-Math.PI / 2);
      ctx.fillText('Amplitud Espectral Cₙ [V]', 0, 0);
      ctx.restore();
    }

    function render() {
      const rect = canvas.parentElement.getBoundingClientRect();
      const dpr = window.devicePixelRatio || 1;
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, rect.width, rect.height);
      if (state.tab === 'time') drawTimeDomain(rect.width, rect.height);
      else drawSpectrum(rect.width, rect.height);
    }

    function setHarmonics(val) {
      state.N = Math.max(1, Math.min(100, parseInt(val, 10) || 1));
      document.getElementById('nSlider').value = state.N;
      document.getElementById('nBadge').textContent = 'N = ' + state.N;
      document.querySelectorAll('.preset-btn').forEach(btn => {
        btn.classList.toggle('active', parseInt(btn.dataset.n, 10) === state.N);
      });
      updateMetrics();
      render();
    }

    document.getElementById('signalSelect').addEventListener('change', e => {
      state.key = e.target.value;
      updateMetrics();
      render();
    });
    document.getElementById('nSlider').addEventListener('input', e => setHarmonics(e.target.value));
    document.querySelectorAll('.preset-btn').forEach(btn => {
      btn.addEventListener('click', () => setHarmonics(btn.dataset.n));
    });
    document.getElementById('toggleOriginal').addEventListener('change', e => {
      state.showOriginal = e.target.checked;
      render();
    });
    document.getElementById('tabTime').addEventListener('click', () => {
      state.tab = 'time';
      document.getElementById('tabTime').classList.add('active');
      document.getElementById('tabSpec').classList.remove('active');
      document.getElementById('readoutBar').style.visibility = 'visible';
      render();
    });
    document.getElementById('tabSpec').addEventListener('click', () => {
      state.tab = 'spec';
      document.getElementById('tabSpec').classList.add('active');
      document.getElementById('tabTime').classList.remove('active');
      document.getElementById('readoutBar').style.visibility = 'hidden';
      render();
    });
    canvas.addEventListener('mousemove', e => {
      const rect = canvas.getBoundingClientRect();
      state.hoverX = e.clientX - rect.left;
      if (state.tab === 'time') render();
    });
    canvas.addEventListener('mouseleave', () => {
      state.hoverX = null;
      if (state.tab === 'time') render();
    });
    document.getElementById('btnExportPNG').addEventListener('click', () => {
      const link = document.createElement('a');
      link.download = `fourier_${state.key}_N${state.N}.png`;
      link.href = canvas.toDataURL('image/png');
      link.click();
    });

    window.addEventListener('resize', render);
    updateMetrics();
    render();
  </script>
</body>
</html>
