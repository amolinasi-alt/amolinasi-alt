<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Simulador de Series de Fourier — Voltaje [V]</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          }
        }
      }
    };
  </script>
  <style>
    /* Deslizador minimalista estilo Explerify */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type="range"]::-webkit-slider-runnable-track {
      height: 6px;
      border-radius: 999px;
      background: #e2e8f0;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      margin-top: -6px;
      height: 18px;
      width: 18px;
      border-radius: 50%;
      background: #2563eb;
      border: 2.5px solid #ffffff;
      box-shadow: 0 2px 6px rgba(37, 99, 235, 0.35);
      transition: transform 0.15s ease, background-color 0.15s ease;
    }
    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.12);
      background: #1d4ed8;
    }
    canvas {
      touch-action: pan-y;
    }
  </style>
</head>
<body class="bg-[#f8fafc] text-slate-800 font-sans min-h-screen antialiased selection:bg-blue-100 selection:text-blue-900">

  <!-- Barra Superior Compacta -->
  <header class="bg-white/90 backdrop-blur-md border-b border-[#e2e8f0] sticky top-0 z-30">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-14 flex items-center justify-between gap-3">
      <div class="flex items-center gap-2.5">
        <div class="w-8 h-8 rounded-lg bg-blue-600 text-white flex items-center justify-center shadow-sm">
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 12h3l3-7 4 14 3-7h5" />
          </svg>
        </div>
        <div class="flex items-baseline gap-2.5">
          <h1 class="text-sm sm:text-base font-bold tracking-tight text-slate-900">Simulador de Series de Fourier</h1>
          <span class="hidden sm:inline-block text-xs font-medium text-slate-400">• Señal en Voltaje [V]</span>
        </div>
      </div>

      <button id="btnExportPNG" type="button" class="px-3 py-1.5 rounded-lg text-xs font-medium text-slate-600 hover:text-slate-900 bg-white hover:bg-slate-50 border border-[#e2e8f0] shadow-xs transition flex items-center gap-1.5">
        <svg class="w-3.5 h-3.5 text-slate-500" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
        </svg>
        <span>Descargar PNG</span>
      </button>
    </div>
  </header>

  <!-- Contenedor Principal -->
  <main class="max-w-6xl mx-auto px-4 sm:px-6 py-6">
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

      <!-- Panel de Control Lateral Izquierdo (Compacto, 3 cols en desktop -> ~25%) -->
      <aside class="lg:col-span-3 space-y-4">

        <!-- 1. Selector de Señal del Taller -->
        <div class="bg-white border border-[#e2e8f0] rounded-2xl p-4 shadow-xs">
          <span class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-2.5">
            Señal del Taller
          </span>
          <div id="signalTabs" class="flex flex-col gap-1.5">
            <!-- Generado dinámicamente -->
          </div>
        </div>

        <!-- 2. Control de Armónicos N -->
        <div class="bg-white border border-[#e2e8f0] rounded-2xl p-4 shadow-xs space-y-3.5">
          <div class="flex items-baseline justify-between">
            <label for="sliderN" class="text-xs font-semibold text-slate-600">Armónicos</label>
            <span id="displayN" class="font-mono text-xl font-bold text-blue-600">N = 10</span>
          </div>

          <input id="sliderN" type="range" min="1" max="100" value="10" class="w-full" />

          <div>
            <span class="block text-[11px] text-slate-400 mb-1.5">Valores rápidos del taller:</span>
            <div id="presetNGrid" class="grid grid-cols-3 gap-1.5">
              <button type="button" data-n="1" class="n-btn py-1.5 rounded-lg font-mono text-xs font-medium border border-[#e2e8f0] bg-slate-50 text-slate-600 hover:bg-slate-100 transition">1</button>
              <button type="button" data-n="3" class="n-btn py-1.5 rounded-lg font-mono text-xs font-medium border border-[#e2e8f0] bg-slate-50 text-slate-600 hover:bg-slate-100 transition">3</button>
              <button type="button" data-n="10" class="n-btn py-1.5 rounded-lg font-mono text-xs font-semibold border border-blue-200 bg-blue-50 text-blue-700 transition">10</button>
              <button type="button" data-n="30" class="n-btn py-1.5 rounded-lg font-mono text-xs font-medium border border-[#e2e8f0] bg-slate-50 text-slate-600 hover:bg-slate-100 transition">30</button>
              <button type="button" data-n="80" class="n-btn py-1.5 rounded-lg font-mono text-xs font-medium border border-[#e2e8f0] bg-slate-50 text-slate-600 hover:bg-slate-100 transition">80</button>
              <button type="button" data-n="100" class="n-btn py-1.5 rounded-lg font-mono text-xs font-medium border border-[#e2e8f0] bg-slate-50 text-slate-600 hover:bg-slate-100 transition">100</button>
            </div>
          </div>
        </div>

        <!-- 3. Opciones de Visualización -->
        <div class="bg-white border border-[#e2e8f0] rounded-2xl p-4 shadow-xs space-y-3">
          <!-- Pestañas discretas: Forma de onda vs Espectro -->
          <div>
            <span class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-2">
              Vista de Gráfica
            </span>
            <div class="grid grid-cols-2 p-1 rounded-xl bg-slate-100 border border-slate-200/70 text-xs font-medium">
              <button id="tabWave" type="button" class="py-1.5 px-2 rounded-lg bg-white text-slate-900 shadow-xs transition">
                Onda v(t) [V]
              </button>
              <button id="tabSpectrum" type="button" class="py-1.5 px-2 rounded-lg text-slate-500 hover:text-slate-800 transition">
                Espectro C<sub>n</sub>
              </button>
            </div>
          </div>

          <!-- Interruptor limpio para mostrar/ocultar señal original -->
          <div id="originalToggleRow" class="pt-1 border-t border-slate-100 flex items-center justify-between">
            <span class="text-xs font-medium text-slate-700">Mostrar original v(t)</span>
            <button id="toggleOriginalBtn" type="button" role="switch" aria-checked="true" class="relative inline-flex h-5 w-9 shrink-0 cursor-pointer rounded-full border-2 border-transparent bg-blue-600 transition-colors duration-200 focus:outline-none">
              <span id="toggleOriginalKnob" class="pointer-events-none inline-block h-4 w-4 transform rounded-full bg-white shadow-xs transition duration-200 translate-x-4"></span>
            </button>
          </div>
        </div>

      </aside>

      <!-- Área Principal Protagonista (9 cols en desktop -> 75% de la pantalla) -->
      <section class="lg:col-span-9 bg-white border border-[#e2e8f0] rounded-2xl shadow-xs overflow-hidden flex flex-col">

        <!-- Cabecera limpia de la gráfica -->
        <div class="px-5 py-3.5 border-b border-[#e2e8f0] flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 id="chartTitle" class="text-sm font-semibold text-slate-900">Ej. 13 · Cuadrada (±2 V, T = 3 s)</h2>
            <p id="chartSubtitle" class="text-xs text-slate-500 mt-0.5">Aproximación de Fourier v<sub>N</sub>(t) en Voltios con N = 10 armónicos</p>
          </div>

          <!-- Leyenda minimalista -->
          <div id="waveLegend" class="flex items-center gap-4 text-xs">
            <div class="flex items-center gap-1.5">
              <span class="w-4 h-0.5 bg-[#2563eb] inline-block rounded-full"></span>
              <span class="font-medium text-slate-700">Fourier v<sub>N</sub>(t) [V]</span>
            </div>
            <div id="legendOrigItem" class="flex items-center gap-1.5">
              <span class="w-4 h-0.5 border-t-2 border-dashed border-[#f97316] inline-block"></span>
              <span class="text-slate-500">Original v(t) [V]</span>
            </div>
          </div>
        </div>

        <!-- Lienzo de Alta Resolución -->
        <div class="relative w-full h-[360px] sm:h-[430px] bg-white select-none">
          <canvas id="mainCanvas" class="w-full h-full block cursor-crosshair"></canvas>

          <!-- Tooltip flotante limpio -->
          <div id="hoverTooltip" class="pointer-events-none hidden absolute z-20 bg-white/95 backdrop-blur-md border border-[#e2e8f0] rounded-xl px-3 py-2 shadow-lg text-xs font-mono min-w-[185px]">
            <div id="ttRow1" class="flex items-center justify-between text-slate-500 pb-1 mb-1 border-b border-slate-100">
              <span>Tiempo t:</span>
              <span id="ttVal1" class="font-semibold text-slate-900">0.000 s</span>
            </div>
            <div id="ttRow2" class="flex items-center justify-between py-0.5">
              <span class="text-[#2563eb] font-medium">Fourier v<sub>N</sub>(t):</span>
              <span id="ttVal2" class="font-bold text-[#2563eb]">0.000 V</span>
            </div>
            <div id="ttRow3" class="flex items-center justify-between py-0.5">
              <span class="text-[#f97316]">Original v(t):</span>
              <span id="ttVal3" class="font-semibold text-slate-700">0.000 V</span>
            </div>
          </div>
        </div>

        <!-- Pie de tarjeta minimalista: 3 métricas clave + expresión matemática compacta -->
        <div class="bg-slate-50/70 border-t border-[#e2e8f0] px-5 py-3.5 flex flex-col md:flex-row md:items-center justify-between gap-4">
          <!-- 3 Métricas Clave en Voltios -->
          <div class="grid grid-cols-3 gap-4 sm:gap-6">
            <div>
              <span class="block text-[11px] font-medium text-slate-400">Nivel DC (a<sub>0</sub>)</span>
              <span id="metricDC" class="font-mono text-sm font-bold text-slate-800">0.000 V</span>
            </div>
            <div>
              <span class="block text-[11px] font-medium text-slate-400">Voltaje RMS</span>
              <span id="metricRMS" class="font-mono text-sm font-bold text-slate-800">1.949 V</span>
            </div>
            <div>
              <span class="block text-[11px] font-medium text-slate-400">Voltaje Pico</span>
              <span id="metricPeak" class="font-mono text-sm font-bold text-blue-600">2.358 V</span>
            </div>
          </div>

          <!-- Expresión Matemática Compacta -->
          <div class="md:text-right">
            <span class="block text-[11px] font-medium text-slate-400">Serie Trigonométrica Activa</span>
            <code id="formulaCompact" class="font-mono text-xs text-slate-700 bg-white px-2.5 py-1 rounded-lg border border-[#e2e8f0] inline-block mt-0.5">
              v_N(t) = ∑ (8 / nπ)·sin(nπ/2)·cos(2πnt/3)
            </code>
          </div>
        </div>

      </section>
    </div>
  </main>

  <script>
    /**
     * ============================================================================
     * SIMULADOR DE SERIES DE FOURIER EN VOLTAJE — MODELO ANALÍTICO EXACTO
     * ============================================================================
     */

    const SIGNALS = [
      {
        id: 'ej13',
        tabLabel: 'Ej. 13 · Cuadrada (±2 V, T=3s)',
        title: 'Ej. 13 · Cuadrada (±2 V, T = 3 s)',
        period: 3.0,
        tRange: [-4.5, 4.5], // 3 periodos centrados en el origen
        vRange: [-2.8, 2.8],
        vTicks: [-2, -1, 0, 1, 2],
        formula: 'v_N(t) = ∑ (8 / nπ)·sin(nπ/2)·cos(2πnt / 3)  [V]',
        // Señal original exacta v(t)
        evalOriginal(t) {
          const T = 3.0;
          const tau = ((t + T / 2) % T + T) % T - T / 2;
          return Math.abs(tau) < 0.75 ? 2.0 : -2.0;
        },
        // Coeficientes exactos: a0 = 0, an = (8/(n*pi))*sin(n*pi/2), bn = 0
        getCoeffs(maxN) {
          const a0 = 0;
          const an = new Float64Array(maxN + 1);
          const bn = new Float64Array(maxN + 1);
          for (let n = 1; n <= maxN; n++) {
            an[n] = (8 / (n * Math.PI)) * Math.sin((n * Math.PI) / 2);
            bn[n] = 0;
          }
          return { a0, an, bn };
        }
      },
      {
        id: 'ej14a',
        tabLabel: 'Ej. 14a · Triangular (±1 V, T₀=2s)',
        title: 'Ej. 14a · Triangular (±1 V, T₀ = 2 s)',
        period: 2.0,
        tRange: [-3.0, 3.0], // 3 periodos
        vRange: [-1.4, 1.4],
        vTicks: [-1, -0.5, 0, 0.5, 1],
        formula: 'v_N(t) = ∑ (8 / n²π²)·sin(nπ/2)·sin(πnt)  [V]',
        // x1(t) = 2t para -0.5 <= t <= 0.5 y -2t+2 para 0.5 <= t <= 1.5, T0 = 2 s
        evalOriginal(t) {
          const T = 2.0;
          const tau = ((t + 0.5) % T + T) % T - 0.5;
          return tau <= 0.5 ? 2 * tau : -2 * tau + 2;
        },
        // Coeficientes exactos: a0 = 0, an = 0, bn = (8/(n^2*pi^2))*sin(n*pi/2)
        getCoeffs(maxN) {
          const a0 = 0;
          const an = new Float64Array(maxN + 1);
          const bn = new Float64Array(maxN + 1);
          for (let n = 1; n <= maxN; n++) {
            an[n] = 0;
            bn[n] = (8 / (n * n * Math.PI * Math.PI)) * Math.sin((n * Math.PI) / 2);
          }
          return { a0, an, bn };
        }
      },
      {
        id: 'ej14b',
        tabLabel: 'Ej. 14b · Exponencial e^(-t/2) (T₀=πs)',
        title: 'Ej. 14b · Exponencial e^(-t/2) (T₀ = π s)',
        period: Math.PI,
        tRange: [-Math.PI, 2 * Math.PI], // 3 periodos
        vRange: [-0.25, 1.25],
        vTicks: [0, 0.25, 0.5, 0.75, 1.0],
        formula: 'v_N(t) = a₀ + ∑ [a_n·cos(2nt) + b_n·sin(2nt)]  [V]',
        // x2(t) = e^(-t/2) en 0 <= t <= pi, T0 = pi s
        evalOriginal(t) {
          const T = Math.PI;
          const tau = ((t % T) + T) % T;
          return Math.exp(-tau / 2);
        },
        // Coeficientes exactos:
        // a0 = 2*(1 - e^(-pi/2))/pi
        // an = 4*(1 - e^(-pi/2))/(pi*(1 + 16*n^2))
        // bn = 16*n*(1 - e^(-pi/2))/(pi*(1 + 16*n^2))
        getCoeffs(maxN) {
          const factor = (1 - Math.exp(-Math.PI / 2)) / Math.PI;
          const a0 = 2 * factor;
          const an = new Float64Array(maxN + 1);
          const bn = new Float64Array(maxN + 1);
          for (let n = 1; n <= maxN; n++) {
            const denom = 1 + 16 * n * n;
            an[n] = (4 * factor) / denom;
            bn[n] = (16 * n * factor) / denom;
          }
          return { a0, an, bn };
        }
      },
      {
        id: 'ej14c',
        tabLabel: 'Ej. 14c · Trapecio (0–1 V, T₀=12s)',
        title: 'Ej. 14c · Trapecio (0–1 V, T₀ = 12 s)',
        period: 12.0,
        tRange: [-18.0, 18.0], // 3 periodos centrados en el origen
        vRange: [-0.25, 1.25],
        vTicks: [0, 0.25, 0.5, 0.75, 1.0],
        formula: 'v_N(t) = 0.5 + ∑ (6/n²π²)[cos(nπ/3)-cos(2nπ/3)]cos(πnt/6)',
        // Trapecio par en [-6, 6] con T0 = 12 s:
        // 1 V en |t| <= 2, rampa lineal de 1 V a 0 V en 2 < |t| < 4, 0 V en 4 <= |t| <= 6
        evalOriginal(t) {
          const T = 12.0;
          const tau = Math.abs(((t + 6) % T + T) % T - 6);
          if (tau <= 2) return 1.0;
          if (tau < 4) return 1.0 - (tau - 2) / 2.0;
          return 0.0;
        },
        // Coeficientes exactos: a0 = 0.5 V, an = (6/(n^2*pi^2))*(cos(n*pi/3) - cos(2*n*pi/3)), bn = 0
        getCoeffs(maxN) {
          const a0 = 0.5;
          const an = new Float64Array(maxN + 1);
          const bn = new Float64Array(maxN + 1);
          for (let n = 1; n <= maxN; n++) {
            an[n] = (6 / (n * n * Math.PI * Math.PI)) *
                    (Math.cos((n * Math.PI) / 3) - Math.cos((2 * n * Math.PI) / 3));
            bn[n] = 0;
          }
          return { a0, an, bn };
        }
      }
    ];

    // Estado de la aplicación
    const state = {
      signalId: 'ej13',
      N: 10,
      viewMode: 'wave', // 'wave' | 'spectrum'
      showOriginal: true,
      hoverX: null,
      coeffs: null
    };

    // Referencias DOM
    const dom = {
      signalTabs: document.getElementById('signalTabs'),
      sliderN: document.getElementById('sliderN'),
      displayN: document.getElementById('displayN'),
      presetBtns: document.querySelectorAll('.n-btn'),
      tabWave: document.getElementById('tabWave'),
      tabSpectrum: document.getElementById('tabSpectrum'),
      originalToggleRow: document.getElementById('originalToggleRow'),
      toggleOriginalBtn: document.getElementById('toggleOriginalBtn'),
      toggleOriginalKnob: document.getElementById('toggleOriginalKnob'),
      chartTitle: document.getElementById('chartTitle'),
      chartSubtitle: document.getElementById('chartSubtitle'),
      waveLegend: document.getElementById('waveLegend'),
      legendOrigItem: document.getElementById('legendOrigItem'),
      mainCanvas: document.getElementById('mainCanvas'),
      hoverTooltip: document.getElementById('hoverTooltip'),
      ttRow1: document.getElementById('ttRow1'),
      ttRow2: document.getElementById('ttRow2'),
      ttRow3: document.getElementById('ttRow3'),
      ttVal1: document.getElementById('ttVal1'),
      ttVal2: document.getElementById('ttVal2'),
      ttVal3: document.getElementById('ttVal3'),
      metricDC: document.getElementById('metricDC'),
      metricRMS: document.getElementById('metricRMS'),
      metricPeak: document.getElementById('metricPeak'),
      formulaCompact: document.getElementById('formulaCompact'),
      btnExportPNG: document.getElementById('btnExportPNG')
    };

    function getActiveSignal() {
      return SIGNALS.find(s => s.id === state.signalId) || SIGNALS[0];
    }

    /**
     * Evalúa la serie truncada v_N(t) en Voltios
     */
    function evalFourier(t, N) {
      const sig = getActiveSignal();
      const { a0, an, bn } = state.coeffs;
      const w0 = (2 * Math.PI) / sig.period;
      let sum = a0;
      for (let n = 1; n <= N; n++) {
        const arg = n * w0 * t;
        sum += an[n] * Math.cos(arg) + bn[n] * Math.sin(arg);
      }
      return sum;
    }

    /**
     * Calcula Nivel DC, Voltaje RMS y Voltaje Pico sobre un periodo completo
     */
    function updateFooterMetrics() {
      const sig = getActiveSignal();
      const T = sig.period;
      const samples = 1200;
      let sumSq = 0;
      let maxAbsV = 0;

      for (let i = 0; i < samples; i++) {
        const t = (i / samples) * T;
        const v = evalFourier(t, state.N);
        sumSq += v * v;
        if (Math.abs(v) > maxAbsV) maxAbsV = Math.abs(v);
      }

      const vRms = Math.sqrt(sumSq / samples);
      dom.metricDC.textContent = `${state.coeffs.a0.toFixed(3)} V`;
      dom.metricRMS.textContent = `${vRms.toFixed(3)} V`;
      dom.metricPeak.textContent = `${maxAbsV.toFixed(3)} V`;
      dom.formulaCompact.textContent = sig.formula;
    }

    /**
     * Renderiza las pestañas del selector de señales
     */
    function renderSignalTabs() {
      dom.signalTabs.innerHTML = SIGNALS.map(sig => {
        const isSelected = sig.id === state.signalId;
        return `
          <button
            type="button"
            data-id="${sig.id}"
            class="w-full text-left px-3 py-2.5 rounded-xl text-xs transition-all border ${
              isSelected
                ? 'bg-blue-50/90 border-blue-200 text-blue-700 font-semibold shadow-2xs'
                : 'bg-white border-transparent text-slate-600 hover:bg-slate-50 hover:text-slate-900 font-medium'
            }"
          >
            ${sig.tabLabel}
          </button>
        `;
      }).join('');

      dom.signalTabs.querySelectorAll('button').forEach(btn => {
        btn.addEventListener('click', () => {
          state.signalId = btn.dataset.id;
          state.coeffs = getActiveSignal().getCoeffs(100);
          renderSignalTabs();
          updateUIHeaders();
          updateFooterMetrics();
          drawCanvas();
        });
      });
    }

    /**
     * Sincroniza encabezados, botones de armónicos y estados de pestañas
     */
    function updateUIHeaders() {
      const sig = getActiveSignal();
      dom.displayN.textContent = `N = ${state.N}`;
      dom.sliderN.value = state.N;

      dom.presetBtns.forEach(btn => {
        const val = parseInt(btn.dataset.n, 10);
        if (val === state.N) {
          btn.className = 'n-btn py-1.5 rounded-lg font-mono text-xs font-semibold border border-blue-200 bg-blue-50 text-blue-700 transition';
        } else {
          btn.className = 'n-btn py-1.5 rounded-lg font-mono text-xs font-medium border border-[#e2e8f0] bg-slate-50 text-slate-600 hover:bg-slate-100 transition';
        }
      });

      dom.chartTitle.textContent = sig.title;
      if (state.viewMode === 'wave') {
        dom.chartSubtitle.textContent = `Aproximación de Fourier v_N(t) en Voltios con N = ${state.N} armónico${state.N > 1 ? 's' : ''}`;
        dom.tabWave.className = 'py-1.5 px-2 rounded-lg bg-white text-slate-900 shadow-xs transition';
        dom.tabSpectrum.className = 'py-1.5 px-2 rounded-lg text-slate-500 hover:text-slate-800 transition';
        dom.waveLegend.classList.remove('hidden');
        dom.originalToggleRow.classList.remove('opacity-40', 'pointer-events-none');
      } else {
        dom.chartSubtitle.textContent = `Espectro de amplitud discreto C_n [V] hasta n = ${Math.min(Math.max(state.N, 15), 40)}`;
        dom.tabSpectrum.className = 'py-1.5 px-2 rounded-lg bg-white text-slate-900 shadow-xs transition';
        dom.tabWave.className = 'py-1.5 px-2 rounded-lg text-slate-500 hover:text-slate-800 transition';
        dom.waveLegend.classList.add('hidden');
        dom.originalToggleRow.classList.add('opacity-40', 'pointer-events-none');
      }

      dom.legendOrigItem.classList.toggle('hidden', !state.showOriginal);
    }

    /**
     * Configura Canvas con nitidez Retina / High-DPI
     */
    function prepareCanvas(canvas) {
      const rect = canvas.getBoundingClientRect();
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      const w = Math.max(10, Math.floor(rect.width));
      const h = Math.max(10, Math.floor(rect.height));
      if (canvas.width !== w * dpr || canvas.height !== h * dpr) {
        canvas.width = w * dpr;
        canvas.height = h * dpr;
      }
      const ctx = canvas.getContext('2d');
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      return { ctx, w, h };
    }

    /**
     * Dibuja la gráfica activa (Forma de Onda en Voltaje o Espectro Cn)
     */
    function drawCanvas() {
      if (state.viewMode === 'wave') {
        drawWaveform();
      } else {
        drawSpectrum();
      }
    }

    /**
     * ============================================================================
     * GRÁFICA 1: FORMA DE ONDA EN VOLTAJE v(t) [V] vs TIEMPO t [s]
     * ============================================================================
     */
    function drawWaveform() {
      const { ctx, w, h } = prepareCanvas(dom.mainCanvas);
      const sig = getActiveSignal();

      const padLeft = 72;
      const padRight = 28;
      const padTop = 28;
      const padBottom = 44;
      const plotW = w - padLeft - padRight;
      const plotH = h - padTop - padBottom;

      // Fondo blanco limpio
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, w, h);

      const [tMin, tMax] = sig.tRange;
      const [vMin, vMax] = sig.vRange;

      const mapX = (t) => padLeft + ((t - tMin) / (tMax - tMin)) * plotW;
      const mapY = (v) => padTop + ((vMax - v) / (vMax - vMin)) * plotH;

      // 1. Cuadrícula horizontal y etiquetas explícitas de Voltaje (+2.0 V, 0.0 V, etc.)
      ctx.font = '11px "JetBrains Mono", monospace';
      ctx.textAlign = 'right';
      ctx.textBaseline = 'middle';

      sig.vTicks.forEach(v => {
        const y = mapY(v);
        const isZero = Math.abs(v) < 1e-6;

        ctx.beginPath();
        ctx.moveTo(padLeft, y);
        ctx.lineTo(padLeft + plotW, y);
        ctx.strokeStyle = isZero ? '#cbd5e1' : '#f1f5f9';
        ctx.lineWidth = isZero ? 1.4 : 1;
        ctx.stroke();

        ctx.fillStyle = isZero ? '#0f172a' : '#64748b';
        const sign = v > 0.001 ? '+' : '';
        ctx.fillText(`${sign}${v.toFixed(1)} V`, padLeft - 10, y);
      });

      // Título rotado del Eje Y: "Voltaje v(t) [V]"
      ctx.save();
      ctx.translate(18, padTop + plotH / 2);
      ctx.rotate(-Math.PI / 2);
      ctx.textAlign = 'center';
      ctx.font = '600 11px "Inter", sans-serif';
      ctx.fillStyle = '#475569';
      ctx.fillText('Voltaje v(t) [V]', 0, 0);
      ctx.restore();

      // 2. Cuadrícula vertical y etiquetas de Tiempo t [s]
      const tStep = sig.period / 2;
      const firstTick = Math.ceil(tMin / tStep) * tStep;
      ctx.font = '11px "JetBrains Mono", monospace';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'top';

      for (let t = firstTick; t <= tMax + 1e-5; t += tStep) {
        const x = mapX(t);
        const isZero = Math.abs(t) < 1e-5;

        ctx.beginPath();
        ctx.moveTo(x, padTop);
        ctx.lineTo(x, padTop + plotH);
        ctx.strokeStyle = isZero ? '#cbd5e1' : '#f1f5f9';
        ctx.lineWidth = isZero ? 1.4 : 1;
        ctx.stroke();

        ctx.fillStyle = isZero ? '#0f172a' : '#64748b';
        const label = sig.id === 'ej14b'
          ? `${(t / Math.PI).toFixed(1)}π`
          : `${Number(t.toFixed(2))}s`;
        ctx.fillText(label, x, padTop + plotH + 8);
      }

      // Título del Eje X: "Tiempo t [s]"
      ctx.font = '600 11px "Inter", sans-serif';
      ctx.fillStyle = '#475569';
      ctx.fillText('Tiempo t [s]', padLeft + plotW / 2, padTop + plotH + 26);

      // Recortar área de dibujo
      ctx.save();
      ctx.beginPath();
      ctx.rect(padLeft, padTop, plotW, plotH);
      ctx.clip();

      // 3. Trazo discontinuo coral para la señal original v(t) [V]
      if (state.showOriginal) {
        ctx.beginPath();
        ctx.setLineDash([5, 4]);
        const steps = Math.max(700, plotW * 2);
        for (let i = 0; i <= steps; i++) {
          const t = tMin + (i / steps) * (tMax - tMin);
          const v = sig.evalOriginal(t);
          const px = mapX(t);
          const py = mapY(v);
          if (i === 0) ctx.moveTo(px, py);
          else ctx.lineTo(px, py);
        }
        ctx.strokeStyle = '#f97316';
        ctx.lineWidth = 1.75;
        ctx.stroke();
        ctx.setLineDash([]);
      }

      // 4. Trazo azul vibrante (#2563eb) para la serie de Fourier v_N(t) [V]
      ctx.beginPath();
      const steps = Math.max(800, plotW * 2);
      for (let i = 0; i <= steps; i++) {
        const t = tMin + (i / steps) * (tMax - tMin);
        const v = evalFourier(t, state.N);
        const px = mapX(t);
        const py = mapY(v);
        if (i === 0) ctx.moveTo(px, py);
        else ctx.lineTo(px, py);
      }
      ctx.strokeStyle = '#2563eb';
      ctx.lineWidth = 2.4;
      ctx.stroke();

      // 5. Cursor interactivo limpio
      if (state.hoverX !== null && state.hoverX >= padLeft && state.hoverX <= padLeft + plotW) {
        const hoverT = tMin + ((state.hoverX - padLeft) / plotW) * (tMax - tMin);
        const vOrig = sig.evalOriginal(hoverT);
        const vFour = evalFourier(hoverT, state.N);

        // Línea vertical sutil
        ctx.beginPath();
        ctx.moveTo(state.hoverX, padTop);
        ctx.lineTo(state.hoverX, padTop + plotH);
        ctx.strokeStyle = '#94a3b8';
        ctx.lineWidth = 1;
        ctx.setLineDash([3, 3]);
        ctx.stroke();
        ctx.setLineDash([]);

        if (state.showOriginal) {
          ctx.beginPath();
          ctx.arc(state.hoverX, mapY(vOrig), 4, 0, Math.PI * 2);
          ctx.fillStyle = '#f97316';
          ctx.fill();
          ctx.strokeStyle = '#ffffff';
          ctx.lineWidth = 1.5;
          ctx.stroke();
        }

        ctx.beginPath();
        ctx.arc(state.hoverX, mapY(vFour), 5, 0, Math.PI * 2);
        ctx.fillStyle = '#2563eb';
        ctx.fill();
        ctx.strokeStyle = '#ffffff';
        ctx.lineWidth = 1.8;
        ctx.stroke();

        // Actualizar tooltip
        dom.ttRow1.innerHTML = `<span>Tiempo t:</span><span class="font-semibold text-slate-900">${hoverT.toFixed(3)} s</span>`;
        dom.ttRow2.innerHTML = `<span class="text-[#2563eb] font-medium">Fourier v<sub>N</sub>(t):</span><span class="font-bold text-[#2563eb]">${vFour >= 0 ? '+' : ''}${vFour.toFixed(3)} V</span>`;
        if (state.showOriginal) {
          dom.ttRow3.classList.remove('hidden');
          dom.ttRow3.innerHTML = `<span class="text-[#f97316]">Original v(t):</span><span class="font-semibold text-slate-700">${vOrig >= 0 ? '+' : ''}${vOrig.toFixed(3)} V</span>`;
        } else {
          dom.ttRow3.classList.add('hidden');
        }
      }

      ctx.restore();

      // Borde sutil del área de gráfica
      ctx.strokeStyle = '#e2e8f0';
      ctx.lineWidth = 1;
      ctx.strokeRect(padLeft, padTop, plotW, plotH);
    }

    /**
     * ============================================================================
     * GRÁFICA 2: ESPECTRO DE AMPLITUD C_n [V] vs ARMÓNICO n
     * ============================================================================
     */
    function drawSpectrum() {
      const { ctx, w, h } = prepareCanvas(dom.mainCanvas);
      const { a0, an, bn } = state.coeffs;

      const padLeft = 72;
      const padRight = 28;
      const padTop = 28;
      const padBottom = 44;
      const plotW = w - padLeft - padRight;
      const plotH = h - padTop - padBottom;

      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, w, h);

      const maxHarm = Math.min(Math.max(state.N, 15), 40);
      const Cn = new Float64Array(maxHarm + 1);
      Cn[0] = Math.abs(a0);
      let maxC = Math.max(0.5, Cn[0]);

      for (let n = 1; n <= maxHarm; n++) {
        Cn[n] = Math.hypot(an[n], bn[n]);
        if (Cn[n] > maxC) maxC = Cn[n];
      }
      maxC = Math.ceil(maxC * 1.15 * 4) / 4;

      // Líneas guía horizontales
      ctx.font = '11px "JetBrains Mono", monospace';
      ctx.textAlign = 'right';
      ctx.textBaseline = 'middle';

      for (let i = 0; i <= 4; i++) {
        const val = (maxC * i) / 4;
        const y = padTop + plotH - (i / 4) * plotH;
        ctx.beginPath();
        ctx.moveTo(padLeft, y);
        ctx.lineTo(padLeft + plotW, y);
        ctx.strokeStyle = i === 0 ? '#cbd5e1' : '#f1f5f9';
        ctx.lineWidth = i === 0 ? 1.4 : 1;
        ctx.stroke();

        ctx.fillStyle = '#64748b';
        ctx.fillText(`${val.toFixed(2)} V`, padLeft - 10, y);
      }

      // Título rotado del Eje Y
      ctx.save();
      ctx.translate(18, padTop + plotH / 2);
      ctx.rotate(-Math.PI / 2);
      ctx.textAlign = 'center';
      ctx.font = '600 11px "Inter", sans-serif';
      ctx.fillStyle = '#475569';
      ctx.fillText('Amplitud Cₙ [V]', 0, 0);
      ctx.restore();

      // Tallos (Stem plot)
      const stepX = plotW / (maxHarm + 1);
      ctx.font = '11px "JetBrains Mono", monospace';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'top';

      let hoveredN = null;

      for (let n = 0; n <= maxHarm; n++) {
        const x = padLeft + (n + 0.5) * stepX;
        const barH = (Cn[n] / maxC) * plotH;
        const yTop = padTop + plotH - barH;
        const active = n <= state.N;

        if (state.hoverX !== null && Math.abs(state.hoverX - x) <= stepX * 0.45) {
          hoveredN = n;
        }

        ctx.beginPath();
        ctx.moveTo(x, padTop + plotH);
        ctx.lineTo(x, yTop);
        ctx.strokeStyle = active ? '#2563eb' : '#cbd5e1';
        ctx.lineWidth = maxHarm > 25 ? 2 : 2.6;
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(x, yTop, maxHarm > 25 ? 3 : 4, 0, Math.PI * 2);
        ctx.fillStyle = active ? '#2563eb' : '#94a3b8';
        ctx.fill();

        const labelStep = maxHarm <= 20 ? 1 : 5;
        if (n % labelStep === 0) {
          ctx.fillStyle = '#64748b';
          ctx.fillText(`${n}`, x, padTop + plotH + 8);
        }
      }

      // Título Eje X
      ctx.font = '600 11px "Inter", sans-serif';
      ctx.fillStyle = '#475569';
      ctx.fillText('Índice de Armónico (n)', padLeft + plotW / 2, padTop + plotH + 26);

      // Resaltar armónico bajo el cursor
      if (hoveredN !== null) {
        const x = padLeft + (hoveredN + 0.5) * stepX;
        const yTop = padTop + plotH - (Cn[hoveredN] / maxC) * plotH;

        ctx.beginPath();
        ctx.arc(x, yTop, 6, 0, Math.PI * 2);
        ctx.fillStyle = '#1d4ed8';
        ctx.fill();
        ctx.strokeStyle = '#ffffff';
        ctx.lineWidth = 2;
        ctx.stroke();

        dom.ttRow1.innerHTML = `<span>Armónico n:</span><span class="font-semibold text-slate-900">${hoveredN}</span>`;
        dom.ttRow2.innerHTML = `<span class="text-[#2563eb] font-medium">Magnitud C<sub>${hoveredN}</sub>:</span><span class="font-bold text-[#2563eb]">${Cn[hoveredN].toFixed(4)} V</span>`;
        dom.ttRow3.classList.add('hidden');
      }

      ctx.strokeStyle = '#e2e8f0';
      ctx.lineWidth = 1;
      ctx.strokeRect(padLeft, padTop, plotW, plotH);
    }

    /**
     * Eventos de usuario
     */
    function initEvents() {
      dom.sliderN.addEventListener('input', (e) => {
        state.N = parseInt(e.target.value, 10);
        updateUIHeaders();
        updateFooterMetrics();
        drawCanvas();
      });

      dom.presetBtns.forEach(btn => {
        btn.addEventListener('click', () => {
          state.N = parseInt(btn.dataset.n, 10);
          updateUIHeaders();
          updateFooterMetrics();
          drawCanvas();
        });
      });

      dom.tabWave.addEventListener('click', () => {
        state.viewMode = 'wave';
        updateUIHeaders();
        drawCanvas();
      });

      dom.tabSpectrum.addEventListener('click', () => {
        state.viewMode = 'spectrum';
        updateUIHeaders();
        drawCanvas();
      });

      dom.toggleOriginalBtn.addEventListener('click', () => {
        state.showOriginal = !state.showOriginal;
        dom.toggleOriginalBtn.setAttribute('aria-checked', String(state.showOriginal));
        dom.toggleOriginalBtn.classList.toggle('bg-blue-600', state.showOriginal);
        dom.toggleOriginalBtn.classList.toggle('bg-slate-200', !state.showOriginal);
        dom.toggleOriginalKnob.classList.toggle('translate-x-4', state.showOriginal);
        dom.toggleOriginalKnob.classList.toggle('translate-x-0', !state.showOriginal);
        updateUIHeaders();
        drawCanvas();
      });

      dom.btnExportPNG.addEventListener('click', () => {
        const link = document.createElement('a');
        link.download = `Fourier_${state.signalId}_N${state.N}.png`;
        link.href = dom.mainCanvas.toDataURL('image/png');
        link.click();
      });

      const handlePointer = (clientX, clientY) => {
        const rect = dom.mainCanvas.getBoundingClientRect();
        const x = clientX - rect.left;
        const y = clientY - rect.top;

        if (x >= 72 && x <= rect.width - 28 && y >= 20 && y <= rect.height - 20) {
          state.hoverX = x;
          dom.hoverTooltip.classList.remove('hidden');

          const tipW = 195;
          const tipH = 88;
          const left = x + 14 + tipW > rect.width - 10 ? x - tipW - 14 : x + 14;
          const top = Math.max(16, Math.min(y - tipH / 2, rect.height - tipH - 16));

          dom.hoverTooltip.style.left = `${left}px`;
          dom.hoverTooltip.style.top = `${top}px`;
          drawCanvas();
        } else {
          state.hoverX = null;
          dom.hoverTooltip.classList.add('hidden');
          drawCanvas();
        }
      };

      dom.mainCanvas.addEventListener('mousemove', (e) => handlePointer(e.clientX, e.clientY));
      dom.mainCanvas.addEventListener('mouseleave', () => {
        state.hoverX = null;
        dom.hoverTooltip.classList.add('hidden');
        drawCanvas();
      });
      dom.mainCanvas.addEventListener('touchstart', (e) => {
        if (e.touches.length > 0) handlePointer(e.touches[0].clientX, e.touches[0].clientY);
      }, { passive: true });
      dom.mainCanvas.addEventListener('touchmove', (e) => {
        if (e.touches.length > 0) handlePointer(e.touches[0].clientX, e.touches[0].clientY);
      }, { passive: true });
      dom.mainCanvas.addEventListener('touchend', () => {
        state.hoverX = null;
        dom.hoverTooltip.classList.add('hidden');
        drawCanvas();
      });

      window.addEventListener('resize', drawCanvas);
    }

    // Arranque inicial
    window.addEventListener('DOMContentLoaded', () => {
      state.coeffs = getActiveSignal().getCoeffs(100);
      renderSignalTabs();
      initEvents();
      updateUIHeaders();
      updateFooterMetrics();
      drawCanvas();
    });
  </script>
</body>
</html>
