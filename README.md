<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Quiniela Pumas" />
  <meta name="theme-color" content="#002B5C" />
  <title>Quiniela Pumas UNAM — Clausura 2027</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            pumas: {
              navy: '#002B5C',
              dark: '#001B3B',
              mid: '#0A3A73',
              gold: '#B58B3B',
              goldLight: '#D6B065',
              goldSoft: '#FAF6EE',
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #F1F5F9;
      color: #0F172A;
    }
    .custom-scroll::-webkit-scrollbar {
      height: 6px;
      width: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: #E2E8F0;
      border-radius: 999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: #94A3B8;
      border-radius: 999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: #002B5C;
    }
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"] {
      -moz-appearance: textfield;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Custom Confirmation Modal -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 border border-slate-200">
      <div class="flex items-center gap-3 mb-3">
        <div class="w-10 h-10 rounded-full bg-red-100 text-red-600 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>
        </div>
        <h3 id="confirm-modal-title" class="text-lg font-bold text-slate-900">Confirmar acción</h3>
      </div>
      <p id="confirm-modal-message" class="text-sm text-slate-600 mb-6"></p>
      <div class="flex justify-end gap-3">
        <button id="confirm-modal-cancel" type="button" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition">Cancelar</button>
        <button id="confirm-modal-ok" type="button" class="px-4 py-2 rounded-xl text-sm font-semibold text-white bg-red-600 hover:bg-red-700 transition">Confirmar</button>
      </div>
    </div>
  </div>

  <!-- Session / Login Modal -->
  <div id="auth-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full overflow-hidden border border-slate-200">
      <div class="bg-gradient-to-r from-pumas-dark to-pumas-navy p-5 text-white flex items-center justify-between border-b-2 border-pumas-gold">
        <div>
          <h3 class="text-lg font-extrabold">Cambiar de Sesión</h3>
          <p class="text-xs text-slate-300">Identifícate para cargar tu quiniela o administrar</p>
        </div>
        <button id="auth-modal-close" type="button" class="p-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white transition" aria-label="Cerrar">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <div class="p-5 space-y-4">
        <div class="grid grid-cols-3 gap-1.5 bg-slate-100 p-1 rounded-xl">
          <button type="button" data-role="guest" class="role-tab py-2 rounded-lg text-xs font-bold transition">👀 Visitante</button>
          <button type="button" data-role="player" class="role-tab py-2 rounded-lg text-xs font-bold transition">⚽ Jugador</button>
          <button type="button" data-role="admin" class="role-tab py-2 rounded-lg text-xs font-bold transition">🛡️ Admin</button>
        </div>

        <!-- Guest Panel -->
        <div id="role-panel-guest" class="role-panel space-y-3">
          <p class="text-sm text-slate-600">En modo <strong>Visitante</strong> puedes consultar la tabla general, la matriz y las jornadas en tiempo real en solo lectura.</p>
          <button id="btn-login-guest" type="button" class="w-full py-2.5 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-bold text-sm transition">
            Continuar como Visitante
          </button>
        </div>

        <!-- Player Panel -->
        <div id="role-panel-player" class="role-panel hidden space-y-3">
          <div>
            <label for="login-player-select" class="block text-xs font-bold uppercase text-slate-500 mb-1">Selecciona tu nombre</label>
            <select id="login-player-select" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-pumas-gold">
            </select>
          </div>
          <div>
            <label for="login-player-pin" class="block text-xs font-bold uppercase text-slate-500 mb-1">Tu PIN de 4 dígitos</label>
            <input id="login-player-pin" type="password" inputmode="numeric" maxlength="4" placeholder="••••"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-center text-lg font-black tracking-[0.5em] text-pumas-navy focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
          </div>
          <p id="login-player-error" class="hidden text-xs font-semibold text-red-600 bg-red-50 border border-red-200 rounded-lg px-3 py-2"></p>
          <button id="btn-login-player" type="button" class="w-full py-2.5 rounded-xl bg-pumas-gold hover:bg-pumas-goldLight text-pumas-dark font-extrabold text-sm transition shadow-sm">
            Entrar como Jugador
          </button>
        </div>

        <!-- Admin Panel -->
        <div id="role-panel-admin" class="role-panel hidden space-y-3">
          <div>
            <label for="login-admin-pin" class="block text-xs font-bold uppercase text-slate-500 mb-1">PIN de Administrador</label>
            <input id="login-admin-pin" type="password" inputmode="numeric" maxlength="6" placeholder="••••"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-center text-lg font-black tracking-[0.5em] text-pumas-navy focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
            <p class="text-[11px] text-slate-400 mt-1 text-center">PIN inicial por defecto: <strong>2027</strong></p>
          </div>
          <p id="login-admin-error" class="hidden text-xs font-semibold text-red-600 bg-red-50 border border-red-200 rounded-lg px-3 py-2"></p>
          <button id="btn-login-admin" type="button" class="w-full py-2.5 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-extrabold text-sm transition shadow-sm">
            Entrar como Administrador
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Top Header -->
  <header class="bg-gradient-to-r from-pumas-dark via-pumas-navy to-pumas-dark text-white shadow-lg border-b-4 border-pumas-gold sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3">
      <div class="flex flex-col gap-3">
        <!-- Row 1: Brand + Connection + Session -->
        <div class="flex items-center justify-between gap-3">
          <div class="flex items-center gap-3 min-w-0">
            <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-full bg-white border-2 border-pumas-gold flex items-center justify-center shrink-0 shadow-md overflow-hidden p-1">
              <img
                id="pumas-header-logo"
                src="https://upload.wikimedia.org/wikipedia/en/b/b5/Pumas_unam.png"
                alt="Escudo Pumas UNAM"
                class="w-full h-full object-contain"
                onerror="if(!this.dataset.fb1){this.dataset.fb1='1';this.src='https://a.espncdn.com/i/teamlogos/soccer/500/233.png';}else{this.classList.add('hidden');document.getElementById('pumas-svg-fallback').classList.remove('hidden');}"
              />
              <svg id="pumas-svg-fallback" class="hidden w-9 h-9 text-pumas-navy" viewBox="0 0 64 64" fill="currentColor" aria-hidden="true">
                <path d="M12 10c-3 0-6 3-6 7 0 6 4 12 6 16 2 5 1 11 5 16 4 5 10 7 15 7s11-2 15-7c4-5 3-11 5-16 2-4 6-10 6-16 0-4-3-7-6-7-4 0-7 3-10 5-3-1-6-2-10-2s-7 1-10 2c-3-2-6-5-10-5zm9 17a4 4 0 110 8 4 4 0 010-8zm22 0a4 4 0 110 8 4 4 0 010-8zm-11 10c4 0 7 2 7 5 0 2-2 4-4 4h-6c-2 0-4-2-4-4 0-3 3-5 7-5z"/>
              </svg>
            </div>
            <div class="min-w-0">
              <div class="flex items-center gap-2">
                <h1 class="text-base sm:text-xl font-extrabold tracking-tight text-white truncate">Quiniela Pumas</h1>
                <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-bold bg-pumas-gold/25 text-pumas-goldLight border border-pumas-gold/50">
                  Clausura 2027
                </span>
              </div>
              <div class="flex items-center gap-2 text-[11px] text-slate-300">
                <span id="conn-dot" class="w-2 h-2 rounded-full bg-amber-400 animate-pulse inline-block"></span>
                <span id="conn-text">Conectando en tiempo real...</span>
              </div>
            </div>
          </div>

          <button id="btn-open-auth" type="button" class="flex items-center gap-2 px-3 py-2 rounded-xl bg-pumas-gold/20 hover:bg-pumas-gold/35 border border-pumas-gold/70 transition text-left shrink-0 shadow-sm">
            <span id="session-icon" class="text-base">👀</span>
            <div class="leading-tight">
              <span id="session-label" class="block text-xs font-extrabold text-white">Visitante</span>
              <span class="block text-[10px] text-pumas-goldLight font-bold">Entrar / Cambiar ▾</span>
            </div>
          </button>
        </div>

        <!-- Row 2: 6 Navigation Tabs -->
        <nav class="flex items-center gap-1.5 bg-white/10 p-1 rounded-xl overflow-x-auto custom-scroll" aria-label="Secciones">
          <button type="button" data-tab="dashboard" class="tab-btn flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition whitespace-nowrap">
            🏆 Tabla General
          </button>
          <button type="button" data-tab="pretemporada" class="tab-btn flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition whitespace-nowrap">
            📋 Pretemporada
          </button>
          <button type="button" data-tab="jornadas" class="tab-btn flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition whitespace-nowrap">
            ⚽ Jornadas
          </button>
          <button type="button" data-tab="concachampions" class="tab-btn flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition whitespace-nowrap">
            🌎 Concachampions
          </button>
          <button type="button" data-tab="matriz" class="tab-btn flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition whitespace-nowrap">
            📊 Matriz
          </button>
          <button type="button" data-tab="admin" class="tab-btn flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition whitespace-nowrap">
            🛡️ Admin
          </button>
        </nav>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-5">

    <!-- Banner de Diagnóstico de Nube -->
    <div id="cloud-error-banner" class="hidden mb-5 bg-red-50 border-2 border-red-300 text-red-900 rounded-2xl p-4 shadow-sm">
      <div class="flex items-start justify-between gap-3">
        <div class="space-y-1">
          <p class="text-sm font-extrabold text-red-800">⚠️ Los cambios NO se están guardando en la nube</p>
          <p id="cloud-error-detail" class="text-xs text-red-700 font-medium leading-relaxed"></p>
        </div>
        <button id="btn-close-cloud-error" type="button" class="text-red-600 hover:text-red-800 font-bold text-xs px-2.5 py-1 rounded-lg bg-red-100 shrink-0">Cerrar</button>
      </div>
    </div>

    <!-- ==================== TAB 1: DASHBOARD / TABLA GENERAL ==================== -->
    <section id="tab-dashboard" class="tab-panel space-y-5">
      <!-- KPI Cards -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
          <p class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Jornadas Jugadas</p>
          <div class="mt-1.5 flex items-baseline gap-1.5">
            <span id="kpi-played" class="text-2xl sm:text-3xl font-black text-pumas-navy">0</span>
            <span class="text-xs font-bold text-slate-400">/ 17</span>
          </div>
          <p id="kpi-pumas-record" class="mt-1.5 text-xs font-medium text-slate-600">0V · 0E · 0D</p>
        </div>

        <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
          <p class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Pts Reales Pumas</p>
          <div class="mt-1.5 flex items-baseline gap-1.5">
            <span id="kpi-pumas-pts" class="text-2xl sm:text-3xl font-black text-pumas-gold">0</span>
            <span class="text-xs font-bold text-slate-400">pts</span>
          </div>
          <p id="kpi-bonus-summary" class="mt-1.5 text-xs font-medium text-emerald-700 truncate">Bono +6: Pendiente</p>
        </div>

        <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
          <p class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Líder Actual</p>
          <div class="mt-1.5">
            <span id="kpi-leader-name" class="text-xl sm:text-2xl font-black text-slate-900 block truncate">—</span>
          </div>
          <p id="kpi-leader-pts" class="mt-1.5 text-xs font-bold text-pumas-navy">0 pts totales</p>
        </div>

        <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
          <p class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Próximo Partido</p>
          <div class="mt-1.5">
            <span id="kpi-next-match" class="text-base sm:text-lg font-black text-pumas-navy block truncate">J1 vs Atl. San Luis</span>
          </div>
          <p id="kpi-next-meta" class="mt-1.5 text-xs font-medium text-slate-500 truncate">Sáb 9 Ene · 17:00 H · Visita</p>
        </div>
      </div>

      <!-- Leaderboard Card -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
        <div class="p-4 sm:p-5 border-b border-slate-200 flex flex-col gap-3">
          <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
            <div>
              <h2 id="leaderboard-title" class="text-lg font-extrabold text-pumas-navy">Tabla General — Clausura 2027</h2>
              <p id="leaderboard-subtitle" class="text-xs text-slate-500 mt-0.5">
                Exacto = 3 pts (exclusivos) · Solo Resultado = 1 pt · Bono +6 pts al más cercano a puntos reales de Pumas
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-2.5">
              <label id="dashboard-bonus-wrap" class="inline-flex items-center gap-2 px-3 py-2 rounded-xl bg-pumas-goldSoft border border-pumas-gold/40 cursor-pointer select-none">
                <input type="checkbox" id="dashboard-toggle-bonus" class="w-4 h-4 accent-pumas-navy rounded cursor-pointer" />
                <span class="text-xs font-bold text-pumas-navy">Mostrar Bono +6</span>
              </label>
              <button id="btn-copy-whatsapp" type="button" class="inline-flex items-center justify-center gap-2 px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs sm:text-sm transition shadow-sm active:scale-95">
                <span>📋 Copiar WhatsApp</span>
              </button>
            </div>
          </div>

          <!-- Selector de Competencia -->
          <div class="inline-flex items-center gap-1 bg-slate-100 p-1 rounded-xl self-start">
            <button type="button" data-filter="liga" class="dash-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold transition">
              🇲🇽 Liga MX
            </button>
            <button type="button" data-filter="conca" class="dash-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold transition">
              🌎 Concachampions
            </button>
            <button type="button" data-filter="combinada" class="dash-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold transition">
              🏆 Combinada
            </button>
          </div>
        </div>

        <div class="overflow-x-auto custom-scroll">
          <table class="w-full text-left border-collapse">
            <thead id="leaderboard-head"></thead>
            <tbody id="leaderboard-body" class="divide-y divide-slate-100 text-sm"></tbody>
          </table>
        </div>
      </div>

      <!-- Evolution Chart Card -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-4 sm:p-5">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-1 mb-4">
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-pumas-navy">Evolución de Puntos por Jornada (Liga MX)</h2>
            <p class="text-xs text-slate-500">Puntos acumulados de partidos (J1–J17)</p>
          </div>
          <span class="text-[11px] text-slate-400">Toca un nombre en la leyenda para filtrar</span>
        </div>
        <div class="relative w-full h-64 sm:h-80">
          <canvas id="evolution-chart"></canvas>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: PRETEMPORADA ==================== -->
    <section id="tab-pretemporada" class="tab-panel hidden space-y-5">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-4 sm:p-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-pumas-navy">Pretemporada — Predicciones de Temporada (17 Jornadas)</h2>
            <p class="text-xs text-slate-500">Elige Gana Pumas (✓ = 3 pts), Empate (= = 1 pt) o Pierde (✕ = 0 pts) directo aquí, sin subir fotos.</p>
          </div>
          <div class="flex items-center gap-2 self-start sm:self-auto">
            <span id="preseason-lock-badge" class="inline-flex items-center px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800">
              🔓 Abierta para captura
            </span>
            <button id="btn-preseason-admin-lock" type="button" class="hidden px-3 py-1 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white text-xs font-bold transition">
              🔒 Bloquear Pretemporada
            </button>
          </div>
        </div>
        <div id="preseason-players-status" class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-8 gap-2"></div>
      </div>

      <!-- Active Editor Header -->
      <div class="bg-gradient-to-r from-pumas-dark via-pumas-navy to-pumas-mid text-white rounded-2xl p-4 sm:p-5 shadow-md border border-pumas-gold/40 flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div>
          <span class="text-[11px] font-bold uppercase tracking-wider text-pumas-goldLight">Editando / Visualizando</span>
          <div class="flex items-center gap-3 mt-1 flex-wrap">
            <h3 id="preseason-target-name" class="text-xl font-black">Inicia sesión para llenar tu quiniela</h3>
            <select id="preseason-admin-player-select" class="hidden px-3 py-1.5 rounded-xl bg-white text-pumas-navy text-xs font-extrabold focus:outline-none"></select>
          </div>
        </div>

        <div class="flex items-center gap-4">
          <div class="bg-white/10 rounded-xl px-4 py-2 text-center border border-white/15">
            <span class="block text-[10px] font-bold uppercase text-slate-300">Progreso</span>
            <span id="preseason-progress-txt" class="text-lg font-black text-white">0 / 17</span>
          </div>
          <div class="bg-pumas-gold/20 rounded-xl px-4 py-2 text-center border border-pumas-gold/50">
            <span class="block text-[10px] font-bold uppercase text-pumas-goldLight">Pts Pumas</span>
            <span id="preseason-pts-txt" class="text-lg font-black text-pumas-goldLight">0 pts</span>
          </div>
        </div>
      </div>

      <!-- Guest Callout -->
      <div id="preseason-guest-callout" class="hidden bg-pumas-goldSoft border border-pumas-gold/50 rounded-2xl p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <span class="text-2xl">🔐</span>
          <div>
            <p class="text-sm font-extrabold text-pumas-navy">Inicia sesión con tu PIN para llenar tu Quiniela Inicial</p>
            <p class="text-xs text-slate-600">Tus 17 pronósticos se guardan automáticamente en la nube al seleccionarlos.</p>
          </div>
        </div>
        <button id="btn-preseason-login" type="button" class="px-4 py-2.5 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-bold text-xs shrink-0 transition">
          Iniciar Sesión
        </button>
      </div>

      <!-- 17 Matches Grid -->
      <div id="preseason-matches-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>
    </section>

    <!-- ==================== TAB 3: JORNADAS (LIGA MX) ==================== -->
    <section id="tab-jornadas" class="tab-panel hidden space-y-5">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-3.5 sm:p-4">
        <div class="flex items-center justify-between mb-2.5">
          <h2 class="text-xs font-extrabold text-pumas-navy uppercase tracking-wider">Jornadas Clausura 2027</h2>
          <div class="flex items-center gap-2.5 text-[11px] text-slate-500 font-medium">
            <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-emerald-500"></span> Finalizada</span>
            <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-amber-500"></span> Cerrada</span>
            <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-blue-500"></span> Abierta</span>
          </div>
        </div>
        <div id="match-selector" class="flex gap-2 overflow-x-auto pb-2 custom-scroll"></div>
      </div>

      <!-- Match Header Card -->
      <div class="bg-gradient-to-br from-pumas-dark via-pumas-navy to-pumas-mid text-white rounded-2xl shadow-lg p-5 border border-pumas-gold/40">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <span id="match-badge-j" class="px-2.5 py-0.5 rounded-lg bg-pumas-gold text-pumas-dark font-black text-xs">J1</span>
              <span id="match-badge-cond" class="px-2.5 py-0.5 rounded-lg bg-white/15 text-white font-semibold text-xs">VISITA</span>
              <span id="match-status-pill" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-500/20 text-blue-200 border border-blue-400/40">Abierta</span>
            </div>
            <h3 id="match-title" class="text-xl sm:text-2xl font-black mt-2 tracking-tight">Atlético de San Luis vs Pumas UNAM</h3>
            <p id="match-meta" class="text-xs sm:text-sm text-pumas-goldLight mt-0.5">Sáb 9 Ene · 17:00 H · Estadio E.L.F.</p>
          </div>

          <div class="bg-white/10 rounded-2xl p-3.5 border border-white/15 flex flex-col items-center gap-2 min-w-[230px]">
            <span class="text-[10px] font-bold uppercase tracking-wider text-pumas-goldLight">Marcador Oficial (Pumas - Rival)</span>
            <div class="flex items-center gap-3 text-2xl font-black">
              <span id="official-pumas-txt">—</span>
              <span class="text-white/50 text-lg">-</span>
              <span id="official-rival-txt">—</span>
            </div>
            <div id="match-admin-controls" class="hidden w-full pt-2 border-t border-white/15 space-y-2">
              <div class="flex items-center justify-center gap-2">
                <input id="admin-real-pumas" type="number" min="0" max="20" placeholder="P" class="w-12 h-9 text-center font-black rounded-lg bg-white text-pumas-navy text-sm" />
                <span class="font-bold">-</span>
                <input id="admin-real-rival" type="number" min="0" max="20" placeholder="R" class="w-12 h-9 text-center font-black rounded-lg bg-white text-pumas-navy text-sm" />
                <button id="btn-admin-save-real" type="button" class="px-3 h-9 rounded-lg bg-pumas-gold hover:bg-pumas-goldLight text-pumas-dark font-extrabold text-xs">Guardar</button>
              </div>
              <div class="flex items-center justify-center gap-2">
                <button id="btn-admin-toggle-close" type="button" class="flex-1 py-1.5 px-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white font-bold text-[11px] transition">🔒 Cerrar Jornada</button>
                <button id="btn-admin-clear-real" type="button" class="py-1.5 px-2.5 rounded-lg bg-red-500/30 hover:bg-red-500/50 text-red-100 font-bold text-[11px] transition">Borrar</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Guest Banner -->
      <div id="guest-banner" class="hidden bg-pumas-goldSoft border border-pumas-gold/50 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <span class="text-2xl">🔐</span>
          <div>
            <p class="text-sm font-extrabold text-pumas-navy">¿Quieres cargar tu marcador exacto?</p>
            <p class="text-xs text-slate-600">Inicia sesión con tu nombre y PIN de 4 dígitos para guardar tu pronóstico.</p>
          </div>
        </div>
        <button id="btn-banner-login" type="button" class="px-4 py-2 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-bold text-xs shrink-0 transition">
          Iniciar Sesión
        </button>
      </div>

      <!-- 8 Participants Cards -->
      <div id="participants-match-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- ==================== TAB 4: CONCACHAMPIONS 2027 ==================== -->
    <section id="tab-concachampions" class="tab-panel hidden space-y-5">
      <!-- Encabezado Concachampions (sin bono de ronda) -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-4 sm:p-5">
        <h2 class="text-base sm:text-lg font-extrabold text-pumas-navy">🌎 Copa de Campeones Concacaf 2027</h2>
        <p class="text-xs text-slate-500 mt-0.5">Misma puntuación que Liga MX: <strong>3 pts</strong> marcador exacto (exclusivos) · <strong>1 pt</strong> resultado en 90' (Gana, Empata o Pierde).</p>
      </div>

      <!-- Selector de Partidos Concachampions + Controles Admin (sin tocar GitHub) -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-3.5 sm:p-4 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h3 class="text-xs font-extrabold text-pumas-navy uppercase tracking-wider">Partidos Concachampions 2027</h3>
            <p class="text-[11px] text-slate-400">Si Pumas avanza, el Admin puede agregar nuevas rondas aquí directo en la nube.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button id="btn-conca-quick-octavos" type="button" class="hidden px-3 py-1.5 rounded-xl bg-pumas-gold hover:bg-pumas-goldLight text-pumas-dark font-extrabold text-xs transition shadow-sm">
              ⚡ + Octavos (Ida y Vuelta)
            </button>
            <button id="btn-conca-toggle-add" type="button" class="hidden px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs transition shadow-sm">
              + Agregar Partido Manual
            </button>
          </div>
        </div>

        <!-- Formulario Admin para agregar o editar un partido en la nube -->
        <div id="conca-form-box" class="hidden bg-slate-50 border border-pumas-navy/20 rounded-xl p-3.5 space-y-3">
          <div class="flex items-center justify-between">
            <h4 id="conca-form-title" class="text-xs font-extrabold text-pumas-navy uppercase">Nuevo Partido de Concachampions</h4>
            <button id="btn-conca-cancel-form" type="button" class="text-xs font-bold text-slate-500 hover:text-slate-800">Cancelar</button>
          </div>
          <input type="hidden" id="conca-edit-id" value="" />
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2.5">
            <input id="conca-new-round" type="text" placeholder="Ronda (ej. Octavos · Ida)" class="px-3 py-2 rounded-lg border border-slate-300 text-xs font-semibold bg-white" />
            <input id="conca-new-rival" type="text" placeholder="Rival (ej. Toluca)" class="px-3 py-2 rounded-lg border border-slate-300 text-xs font-semibold bg-white" />
            <input id="conca-new-date" type="text" placeholder="Fecha (ej. Mar 11 Mar)" class="px-3 py-2 rounded-lg border border-slate-300 text-xs font-semibold bg-white" />
            <input id="conca-new-time" type="text" placeholder="Hora (ej. 20:00 H)" class="px-3 py-2 rounded-lg border border-slate-300 text-xs font-semibold bg-white" />
            <input id="conca-new-stadium" type="text" placeholder="Estadio (ej. E.O.U.)" class="px-3 py-2 rounded-lg border border-slate-300 text-xs font-semibold bg-white" />
            <select id="conca-new-cond" class="px-3 py-2 rounded-lg border border-slate-300 text-xs font-bold bg-white">
              <option value="Local">Local</option>
              <option value="Visita">Visita</option>
            </select>
          </div>
          <div class="flex justify-end">
            <button id="btn-conca-save-form" type="button" class="px-4 py-2 rounded-lg bg-pumas-navy hover:bg-pumas-dark text-white font-extrabold text-xs transition shadow-sm">
              💾 Guardar Partido en la Nube
            </button>
          </div>
        </div>

        <div id="conca-match-selector" class="flex gap-2 overflow-x-auto pb-1.5 custom-scroll"></div>
      </div>

      <!-- Encabezado del Partido Concachampions Seleccionado -->
      <div class="bg-gradient-to-br from-[#021C38] via-pumas-navy to-[#0B4F4A] text-white rounded-2xl shadow-lg p-5 border border-pumas-gold/50">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <span id="conca-badge-round" class="px-2.5 py-0.5 rounded-lg bg-pumas-gold text-pumas-dark font-black text-xs">1ra Ronda · Ida</span>
              <span id="conca-badge-cond" class="px-2.5 py-0.5 rounded-lg bg-white/15 text-white font-semibold text-xs">VISITA</span>
              <span id="conca-status-pill" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-500/20 text-blue-200 border border-blue-400/40">Abierto</span>
            </div>
            <h3 id="conca-match-title" class="text-xl sm:text-2xl font-black mt-2 tracking-tight">Portmore United vs Pumas UNAM</h3>
            <p id="conca-match-meta" class="text-xs sm:text-sm text-pumas-goldLight mt-0.5">Jue 18 Feb · 17:00 H · Estadio Sabina Park</p>

            <!-- Botones Admin para editar o borrar este partido sin tocar código -->
            <div id="conca-match-meta-admin" class="hidden flex items-center gap-2 mt-3">
              <button id="btn-conca-edit-current" type="button" class="px-3 py-1 rounded-lg bg-white/15 hover:bg-white/25 text-white text-[11px] font-bold transition">
                ✏️ Editar datos
              </button>
              <button id="btn-conca-delete-current" type="button" class="px-3 py-1 rounded-lg bg-red-500/30 hover:bg-red-500/50 text-red-100 text-[11px] font-bold transition">
                🗑️ Eliminar partido
              </button>
            </div>
          </div>

          <!-- Marcador Oficial / Controles Admin -->
          <div class="bg-white/10 rounded-2xl p-3.5 border border-white/15 flex flex-col items-center gap-2 min-w-[230px]">
            <span class="text-[10px] font-bold uppercase tracking-wider text-pumas-goldLight">Marcador 90' (Pumas - Rival)</span>
            <div class="flex items-center gap-3 text-2xl font-black">
              <span id="conca-official-pumas">—</span>
              <span class="text-white/50 text-lg">-</span>
              <span id="conca-official-rival">—</span>
            </div>
            <div id="conca-match-admin-controls" class="hidden w-full pt-2 border-t border-white/15 space-y-2">
              <div class="flex items-center justify-center gap-2">
                <input id="conca-admin-real-pumas" type="number" min="0" max="20" placeholder="P" class="w-12 h-9 text-center font-black rounded-lg bg-white text-pumas-navy text-sm" />
                <span class="font-bold">-</span>
                <input id="conca-admin-real-rival" type="number" min="0" max="20" placeholder="R" class="w-12 h-9 text-center font-black rounded-lg bg-white text-pumas-navy text-sm" />
                <button id="btn-conca-save-real" type="button" class="px-3 h-9 rounded-lg bg-pumas-gold hover:bg-pumas-goldLight text-pumas-dark font-extrabold text-xs">Guardar</button>
              </div>
              <div class="flex items-center justify-center gap-2">
                <button id="btn-conca-toggle-close" type="button" class="flex-1 py-1.5 px-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white font-bold text-[11px] transition">🔒 Cerrar</button>
                <button id="btn-conca-clear-real" type="button" class="py-1.5 px-2.5 rounded-lg bg-red-500/30 hover:bg-red-500/50 text-red-100 font-bold text-[11px] transition">Borrar</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Aviso para Visitantes -->
      <div id="conca-guest-banner" class="hidden bg-pumas-goldSoft border border-pumas-gold/50 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <span class="text-2xl">🔐</span>
          <div>
            <p class="text-sm font-extrabold text-pumas-navy">¿Quieres cargar tu pronóstico de Concachampions?</p>
            <p class="text-xs text-slate-600">Inicia sesión con tu nombre y PIN de 4 dígitos para guardar tu marcador exacto.</p>
          </div>
        </div>
        <button id="btn-conca-banner-login" type="button" class="px-4 py-2 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-bold text-xs shrink-0 transition">
          Iniciar Sesión
        </button>
      </div>

      <!-- Tarjetas de los 8 Participantes -->
      <div id="conca-participants-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- ==================== TAB 5: MATRIZ DE TEMPORADA ==================== -->
    <section id="tab-matriz" class="tab-panel hidden space-y-4">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
        <div class="p-4 sm:p-5 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div>
            <h2 class="text-lg font-extrabold text-pumas-navy">Matriz Completa — Clausura 2027 y Concachampions</h2>
            <p class="text-xs text-slate-500 mt-0.5">Liga MX (J1–J17) + Concachampions: resultado (✓ Victoria, = Empate, ✕ Derrota), marcadores revelados y puntos por partido.</p>
          </div>
          <div class="flex flex-wrap items-center gap-1.5 text-[11px] font-bold">
            <span class="px-2 py-1 rounded-lg bg-emerald-100 text-emerald-800">✓ Victoria (3)</span>
            <span class="px-2 py-1 rounded-lg bg-blue-100 text-blue-800">= Empate (1)</span>
            <span class="px-2 py-1 rounded-lg bg-red-100 text-red-800">✕ Derrota (0)</span>
          </div>
        </div>

        <div class="overflow-x-auto custom-scroll">
          <table class="w-full text-left border-collapse text-xs">
            <thead id="matrix-head"></thead>
            <tbody id="matrix-body" class="divide-y divide-slate-100"></tbody>
            <tfoot id="matrix-foot" class="bg-pumas-navy text-white font-bold"></tfoot>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 6: PANEL ADMIN ==================== -->
    <section id="tab-admin" class="tab-panel hidden space-y-6">
      <div id="admin-locked-view" class="bg-white rounded-2xl shadow-sm border border-slate-200 p-8 text-center max-w-md mx-auto my-8">
        <div class="w-14 h-14 rounded-2xl bg-pumas-navy/10 text-pumas-navy flex items-center justify-center mx-auto mb-4 text-3xl">🛡️</div>
        <h2 class="text-xl font-extrabold text-pumas-navy">Panel de Administrador</h2>
        <p class="text-sm text-slate-600 mt-1 mb-5">Ingresa con el PIN de Administrador (inicial: <strong>2027</strong>) para gestionar el torneo.</p>
        <button id="btn-open-admin-login" type="button" class="w-full py-3 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-extrabold text-sm transition shadow-sm">
          Ingresar como Administrador
        </button>
      </div>

      <div id="admin-unlocked-view" class="hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Rules & Security -->
          <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-4">
            <h3 class="text-base font-extrabold text-pumas-navy">Reglas y Seguridad</h3>

            <label class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">
              <div>
                <span class="block text-xs font-bold text-slate-900">Bloquear Quiniela Inicial</span>
                <span class="block text-[11px] text-slate-500">Impide editar los 17 pronósticos base</span>
              </div>
              <input type="checkbox" id="admin-toggle-lock-preseason" class="w-5 h-5 accent-pumas-navy rounded cursor-pointer" />
            </label>

            <label class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">
              <div>
                <span class="block text-xs font-bold text-slate-900">Sistema Anti-Copia</span>
                <span class="block text-[11px] text-slate-500">Oculta marcadores en partidos abiertos</span>
              </div>
              <input type="checkbox" id="admin-toggle-hide" class="w-5 h-5 accent-pumas-navy rounded cursor-pointer" />
            </label>

            <label class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">
              <div>
                <span class="block text-xs font-bold text-slate-900">Aplicar Bono +6 pts</span>
                <span class="block text-[11px] text-slate-500">Suma +6 al más cercano a pts de Pumas</span>
              </div>
              <input type="checkbox" id="admin-toggle-bonus" class="w-5 h-5 accent-pumas-navy rounded cursor-pointer" />
            </label>

            <div class="pt-2 border-t border-slate-100">
              <label for="admin-pin-input" class="block text-xs font-bold text-slate-600 mb-1">Cambiar PIN de Administrador</label>
              <div class="flex gap-2">
                <input id="admin-pin-input" type="text" maxlength="6" class="flex-1 px-3 py-2 rounded-xl border border-slate-300 text-sm font-bold text-pumas-navy" />
                <button id="btn-save-admin-pin" type="button" class="px-4 py-2 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-bold text-xs">Guardar</button>
              </div>
            </div>
          </div>

          <!-- Participants & PINs -->
          <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <h3 class="text-base font-extrabold text-pumas-navy">Participantes y PINs de Acceso</h3>
                <p class="text-xs text-slate-500">Edita nombres o PINs de 4 dígitos. Los cambios se sincronizan al instante.</p>
              </div>
              <button id="btn-copy-pins" type="button" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs transition shrink-0">
                📋 Copiar accesos para WhatsApp
              </button>
            </div>

            <div id="admin-participants-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
          </div>
        </div>

        <!-- Match Control & Tools -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
          <div class="p-5 border-b border-slate-200 flex flex-col lg:flex-row lg:items-center justify-between gap-3">
            <div>
              <h3 class="text-base font-extrabold text-pumas-navy">Control de Jornadas y Marcadores Oficiales (Liga MX)</h3>
              <p class="text-xs text-slate-500">Abre/cierra jornadas individuales y captura el marcador final (Pumas - Rival).</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button id="btn-admin-demo" type="button" class="px-3.5 py-2 rounded-xl bg-pumas-gold hover:bg-pumas-goldLight text-pumas-dark font-extrabold text-xs transition">
                ⚡ Cargar Prueba (J1–J3)
              </button>
              <button id="btn-admin-export" type="button" class="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-300 font-bold text-xs transition">
                💾 Exportar JSON
              </button>
              <button id="btn-admin-reset" type="button" class="px-3.5 py-2 rounded-xl bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 font-bold text-xs transition">
                🔄 Reiniciar Torneo
              </button>
            </div>
          </div>

          <div class="overflow-x-auto custom-scroll">
            <table class="w-full text-left border-collapse text-xs">
              <thead>
                <tr class="bg-slate-50 text-[11px] font-bold uppercase text-slate-500 border-b border-slate-200">
                  <th class="py-3 px-4">Jornada / Rival</th>
                  <th class="py-3 px-3 text-center">Estado</th>
                  <th class="py-3 px-3 text-center">Control</th>
                  <th class="py-3 px-4 text-center">Marcador Oficial (Pumas - Rival)</th>
                </tr>
              </thead>
              <tbody id="admin-matches-body" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200 py-4 mt-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
      <p class="font-bold text-pumas-navy">Quiniela Pumas UNAM · Clausura 2027 & Concachampions</p>
      <p>Club Universidad Nacional · Sincronización en tiempo real</p>
    </div>
  </footer>

  <!-- ==================== FIREBASE & APP LOGIC ==================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { initializeFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // ==========================================
    // 0. CONFIGURACIÓN DE TU NUBE (FIREBASE)
    // ==========================================
    const MANUAL_FIREBASE_CONFIG = {
      apiKey: "AIzaSyBdtlHk9sJK252NuXv9rJ19M0xDCX1j9Dk",
      authDomain: "quiniela-pumas-2027.firebaseapp.com",
      projectId: "quiniela-pumas-2027",
      storageBucket: "quiniela-pumas-2027.firebasestorage.app",
      messagingSenderId: "157190363703",
      appId: "1:157190363703:web:302cdef1dd6cbbac737db2",
      measurementId: "G-ZFEVWVJRZK"
    };

    // ==========================================
    // 1. CALENDARIO OFICIAL CLAUSURA 2027 & CONCACHAMPIONS
    // ==========================================
    const MATCHES = [
      { id: 1,  jornada: 'J1',  date: 'Sáb 9 Ene',  time: '17:00 H', condition: 'Visita', stadium: 'E.L.F.',     rival: 'Atlético de San Luis' },
      { id: 2,  jornada: 'J2',  date: 'Dom 17 Ene', time: '12:00 H', condition: 'Local',  stadium: 'E.O.U.',     rival: 'FC Juárez' },
      { id: 3,  jornada: 'J3',  date: 'Dom 24 Ene', time: '19:00 H', condition: 'Visita', stadium: 'E.C.',       rival: 'Querétaro' },
      { id: 4,  jornada: 'J4',  date: 'Vie 29 Ene', time: '21:00 H', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Atlas' },
      { id: 5,  jornada: 'J5',  date: 'Dom 7 Feb',  time: '21:00 H', condition: 'Visita', stadium: 'E.N.C.',     rival: 'León' },
      { id: 6,  jornada: 'J6',  date: 'Sáb 13 Feb', time: '17:00 H', condition: 'Visita', stadium: 'E.H.',       rival: 'Pachuca' },
      { id: 7,  jornada: 'J7',  date: 'Dom 21 Feb', time: '12:00 H', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Atlante' },
      { id: 8,  jornada: 'J8',  date: 'Dom 28 Feb', time: '17:00 H', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Santos' },
      { id: 9,  jornada: 'J9',  date: 'Vie 5 Mar',  time: '21:00 H', condition: 'Visita', stadium: 'E.V.',       rival: 'Necaxa' },
      { id: 10, jornada: 'J10', date: 'Vie 12 Mar', time: '21:00 H', condition: 'Visita', stadium: 'E.U.',       rival: 'Tigres' },
      { id: 11, jornada: 'J11', date: 'Dom 21 Mar', time: '19:00 H', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Tijuana' },
      { id: 12, jornada: 'J12', date: 'Sáb 3 Abr',  time: '21:00 H', condition: 'Visita', stadium: 'E.B.',       rival: 'Cruz Azul' },
      { id: 13, jornada: 'J13', date: 'Dom 11 Abr', time: '12:00 H', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Puebla' },
      { id: 14, jornada: 'J14', date: 'Sáb 17 Abr', time: '19:00 H', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Chivas' },
      { id: 15, jornada: 'J15', date: 'Sáb 24 Abr', time: '21:00 H', condition: 'Visita', stadium: 'E.B.',       rival: 'América' },
      { id: 16, jornada: 'J16', date: 'Sáb 1 May',  time: '19:00 H', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Toluca' },
      { id: 17, jornada: 'J17', date: 'Sáb 8 May',  time: '21:00 H', condition: 'Visita', stadium: 'E.B.B.V.A.', rival: 'Monterrey' }
    ];

    const EMPTY_PREDS = () => Array(17).fill(null);

    const DEFAULT_PARTICIPANTS = [
      { id: 'p1', name: 'Emilio',    pin: '1111', color: '#002B5C', preds: EMPTY_PREDS() },
      { id: 'p2', name: 'Carlos',    pin: '2222', color: '#2563EB', preds: EMPTY_PREDS() },
      { id: 'p3', name: 'Barush',    pin: '3333', color: '#B58B3B', preds: EMPTY_PREDS() },
      { id: 'p4', name: 'Toño Papá', pin: '4444', color: '#059669', preds: EMPTY_PREDS() },
      { id: 'p5', name: 'Toño',      pin: '5555', color: '#7C3AED', preds: EMPTY_PREDS() },
      { id: 'p6', name: 'David',     pin: '6666', color: '#DC2626', preds: EMPTY_PREDS() },
      { id: 'p7', name: 'David Jr',  pin: '7777', color: '#EA580C', preds: EMPTY_PREDS() },
      { id: 'p8', name: 'Alex',      pin: '8888', color: '#0891B2', preds: EMPTY_PREDS() }
    ];

    const QUICK_PICKS = {
      V: [[1,0], [2,0], [2,1], [3,1], [3,0]],
      E: [[0,0], [1,1], [2,2]],
      D: [[0,1], [0,2], [1,2], [1,3]]
    };

    const CONCA_QUICK_PICKS = [[2,0], [2,1], [1,0], [3,0], [1,1], [0,1]];
    const DEFAULT_CONCA_MATCHES = [
      { id: 'c1', round: '1ra Ronda · Ida',    date: 'Jue 18 Feb', time: '17:00 H', condition: 'Visita', stadium: 'Sabina Park', rival: 'Portmore United' },
      { id: 'c2', round: '1ra Ronda · Vuelta', date: 'Jue 25 Feb', time: '21:00 H', condition: 'Local',  stadium: 'E.O.U.',      rival: 'Portmore United' }
    ];

    // ==========================================
    // 2. ESTADO DE LA APLICACIÓN
    // ==========================================
    let db = null;
    let auth = null;
    let currentUser = null;
    let cloudReady = false;
    let lastAuthErrorCode = '';
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'quiniela-pumas-2027';

    const state = {
      activeTab: 'dashboard',
      dashboardFilter: 'liga', // 'liga' | 'conca' | 'combinada'
      selectedMatchId: 1,
      selectedConcaMatchId: 'c1',
      adminPreseasonPlayerId: 'p1',
      session: { role: 'guest', playerId: null },
      config: {
        adminPin: '2027',
        preseasonLocked: false,
        hideOpenPredictions: true,
        applyBonus: true,
        participants: JSON.parse(JSON.stringify(DEFAULT_PARTICIPANTS))
      },
      matchesData: {
        realScores: {},
        closedMatches: {}
      },
      predictions: {},
      conca: {
        matches: JSON.parse(JSON.stringify(DEFAULT_CONCA_MATCHES)),
        realScores: {},
        closedMatches: {},
        predictions: {}
      }
    };

    let evolutionChart = null;

    // Referencias estrictas de Firestore
    function getConfigDocRef() {
      return doc(db, 'artifacts', appId, 'public', 'data', 'quiniela_pumas_cl2027', 'config');
    }
    function getMatchesDocRef() {
      return doc(db, 'artifacts', appId, 'public', 'data', 'quiniela_pumas_cl2027', 'matches');
    }
    function getPredictionsDocRef() {
      return doc(db, 'artifacts', appId, 'public', 'data', 'quiniela_pumas_cl2027', 'predictions');
    }
    function getConcaDocRef() {
      return doc(db, 'artifacts', appId, 'public', 'data', 'quiniela_pumas_cl2027', 'concachampions');
    }

    // ==========================================
    // 3. CONEXIÓN FIREBASE Y SINCRONIZACIÓN
    // ==========================================
    function setConnectionStatus(status, text) {
      const dot = document.getElementById('conn-dot');
      const label = document.getElementById('conn-text');
      if (label) label.textContent = text;
      if (!dot) return;
      if (status === 'online') {
        dot.className = 'w-2 h-2 rounded-full bg-emerald-400 inline-block';
      } else if (status === 'error') {
        dot.className = 'w-2 h-2 rounded-full bg-red-500 inline-block';
      } else {
        dot.className = 'w-2 h-2 rounded-full bg-amber-400 animate-pulse inline-block';
      }
    }

    function showCloudErrorBanner(msg) {
      const banner = document.getElementById('cloud-error-banner');
      const detail = document.getElementById('cloud-error-detail');
      if (banner && detail) {
        detail.textContent = msg;
        banner.classList.remove('hidden');
      }
    }

    function hideCloudErrorBanner() {
      const banner = document.getElementById('cloud-error-banner');
      if (banner) banner.classList.add('hidden');
    }

    function normalizeParticipants(arr) {
      if (!Array.isArray(arr) || arr.length !== 8) {
        return JSON.parse(JSON.stringify(DEFAULT_PARTICIPANTS));
      }
      return arr.map((p, idx) => ({
        id: p.id || DEFAULT_PARTICIPANTS[idx].id,
        name: p.name || DEFAULT_PARTICIPANTS[idx].name,
        pin: p.pin || DEFAULT_PARTICIPANTS[idx].pin,
        color: p.color || DEFAULT_PARTICIPANTS[idx].color,
        preds: Array.isArray(p.preds) && p.preds.length === 17 ? p.preds : EMPTY_PREDS()
      }));
    }

    async function initFirebase() {
      try {
        const firebaseConfig = (typeof __firebase_config !== 'undefined' && __firebase_config)
          ? JSON.parse(__firebase_config)
          : MANUAL_FIREBASE_CONFIG;

        const app = initializeApp(firebaseConfig);
        db = initializeFirestore(app, { experimentalForceLongPolling: true });
        auth = getAuth(app);

        // Intentar autenticación (anónima o custom token)
        try {
          if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
            await signInWithCustomToken(auth, __initial_auth_token);
          } else {
            await signInAnonymously(auth);
          }
          currentUser = auth.currentUser;
        } catch (authErr) {
          console.warn('Auth warning:', authErr);
          lastAuthErrorCode = authErr.code || authErr.message || 'auth-error';
        }

        cloudReady = true;

        // Suscripción en tiempo real: Config
        onSnapshot(getConfigDocRef(), (snap) => {
          if (snap.exists()) {
            const data = snap.data();
            state.config = {
              adminPin: data.adminPin || '2027',
              preseasonLocked: Boolean(data.preseasonLocked),
              hideOpenPredictions: data.hideOpenPredictions !== undefined ? data.hideOpenPredictions : true,
              applyBonus: data.applyBonus !== undefined ? data.applyBonus : true,
              participants: normalizeParticipants(data.participants)
            };
          }
          hideCloudErrorBanner();
          setConnectionStatus('online', 'En vivo 🟢 · Sincronizado');
          renderAll();
        }, (err) => {
          console.error('Config snapshot error:', err);
          setConnectionStatus('error', 'Sin permiso en la nube');
          showCloudErrorBanner(`Código: ${err.code || 'error'}. Revisa tus Reglas de Firestore y que "Anónimo" esté habilitado en Authentication.`);
        });

        // Suscripción en tiempo real: Matches Liga MX
        onSnapshot(getMatchesDocRef(), (snap) => {
          if (snap.exists()) {
            const data = snap.data();
            state.matchesData = {
              realScores: data.realScores || {},
              closedMatches: data.closedMatches || {}
            };
          } else {
            state.matchesData = { realScores: {}, closedMatches: {} };
          }
          renderAll();
        }, (err) => {
          console.error('Matches snapshot error:', err);
        });

        // Suscripción en tiempo real: Predicciones Liga MX
        onSnapshot(getPredictionsDocRef(), (snap) => {
          state.predictions = snap.exists() ? (snap.data() || {}) : {};
          renderAll();
        }, (err) => {
          console.error('Predictions snapshot error:', err);
        });

        // Suscripción en tiempo real: Concachampions (documento independiente)
        onSnapshot(getConcaDocRef(), (snap) => {
          if (snap.exists()) {
            const d = snap.data();
            const list = Array.isArray(d.matches) && d.matches.length > 0
              ? d.matches
              : JSON.parse(JSON.stringify(DEFAULT_CONCA_MATCHES));
            state.conca = {
              matches: list,
              realScores: d.realScores || {},
              closedMatches: d.closedMatches || {},
              predictions: d.predictions || {}
            };
            if (!state.conca.matches.some(m => m.id === state.selectedConcaMatchId)) {
              state.selectedConcaMatchId = state.conca.matches[0].id;
            }
          }
          renderAll();
        }, (err) => {
          console.error('Concachampions snapshot error:', err);
        });

      } catch (err) {
        console.error('Firebase init error:', err);
        setConnectionStatus('error', 'Modo local (sin conexión)');
        showCloudErrorBanner(`No se pudo iniciar la nube (${err.message || err}).`);
        renderAll();
      }
    }

    async function handleCloudWriteError(err, label) {
      console.error(`Error saving ${label}:`, err);
      const code = err.code || 'desconocido';
      showCloudErrorBanner(`No se pudo guardar ${label} (${code}). ${lastAuthErrorCode ? 'Auth: ' + lastAuthErrorCode + '. ' : ''}Verifica las Reglas de Firestore en Firebase.`);
      showToast(`Error al guardar (${code}).`, 'error');
    }

    async function saveConfigToCloud() {
      renderAll();
      if (!db || !cloudReady) return true;
      try {
        await setDoc(getConfigDocRef(), state.config);
        hideCloudErrorBanner();
        return true;
      } catch (err) {
        handleCloudWriteError(err, 'configuración');
        return false;
      }
    }

    async function saveMatchesToCloud() {
      renderAll();
      if (!db || !cloudReady) return true;
      try {
        await setDoc(getMatchesDocRef(), state.matchesData);
        hideCloudErrorBanner();
        return true;
      } catch (err) {
        handleCloudWriteError(err, 'jornadas');
        return false;
      }
    }

    async function saveSinglePredictionToCloud(matchId, playerId, pumas, rival) {
      const key = `${matchId}_${playerId}`;
      state.predictions[key] = { pumas, rival, updatedAt: Date.now() };
      renderAll();
      if (!db || !cloudReady) return true;
      try {
        await setDoc(getPredictionsDocRef(), {
          [key]: { pumas, rival, updatedAt: Date.now() }
        }, { merge: true });
        hideCloudErrorBanner();
        return true;
      } catch (err) {
        handleCloudWriteError(err, 'pronóstico');
        return false;
      }
    }

    async function saveConcaToCloud() {
      renderAll();
      if (!db || !cloudReady) return true;
      try {
        await setDoc(getConcaDocRef(), state.conca);
        hideCloudErrorBanner();
        return true;
      } catch (err) {
        handleCloudWriteError(err, 'Concachampions');
        return false;
      }
    }

    // ==========================================
    // 4. LÓGICA DE PUNTUACIÓN Y ANÁLISIS
    // ==========================================
    function getOutcomeFromScore(pumas, rival) {
      if (pumas > rival) return 'V';
      if (pumas === rival) return 'E';
      return 'D';
    }

    function getPredictedTotalPoints(preds) {
      return (preds || []).reduce((sum, p) => sum + (p === 'V' ? 3 : p === 'E' ? 1 : 0), 0);
    }

    function getPreseasonCompletedCount(preds) {
      return (preds || []).filter(p => p === 'V' || p === 'E' || p === 'D').length;
    }

    function isExactScoreValidForPred(pumas, rival, seasonPred) {
      const p = Number(pumas);
      const r = Number(rival);
      if (Number.isNaN(p) || Number.isNaN(r) || p < 0 || r < 0) return false;
      if (seasonPred === 'V') return p > r;
      if (seasonPred === 'E') return p === r;
      if (seasonPred === 'D') return p < r;
      return false;
    }

    function getMatchStatus(matchId) {
      const real = state.matchesData.realScores[matchId];
      if (real && real.pumas !== null && real.pumas !== undefined && real.rival !== null && real.rival !== undefined) {
        return 'finished';
      }
      if (state.matchesData.closedMatches[matchId]) {
        return 'closed';
      }
      return 'open';
    }

    function getPrediction(matchId, playerId) {
      return state.predictions[`${matchId}_${playerId}`] || null;
    }

    function computeMatchParticipantPoints(matchId, participant) {
      const real = state.matchesData.realScores[matchId];
      if (!real || real.pumas === null || real.rival === null || real.pumas === undefined) {
        return { points: null, type: 'pending' };
      }

      const realP = Number(real.pumas);
      const realR = Number(real.rival);
      const realOutcome = getOutcomeFromScore(realP, realR);
      const seasonPred = participant.preds[matchId - 1];
      const exact = getPrediction(matchId, participant.id);

      if (exact && exact.pumas !== null && exact.rival !== null && seasonPred) {
        const ep = Number(exact.pumas);
        const er = Number(exact.rival);
        if (isExactScoreValidForPred(ep, er, seasonPred) && ep === realP && er === realR) {
          return { points: 3, type: 'exact' };
        }
      }

      if (seasonPred && seasonPred === realOutcome) {
        return { points: 1, type: 'outcome' };
      }
      return { points: 0, type: 'miss' };
    }

    function computeAnalytics() {
      let pumasRealPts = 0, pumasV = 0, pumasE = 0, pumasD = 0, playedCount = 0;

      MATCHES.forEach(m => {
        const real = state.matchesData.realScores[m.id];
        if (real && real.pumas !== null && real.rival !== null && real.pumas !== undefined) {
          playedCount++;
          const out = getOutcomeFromScore(Number(real.pumas), Number(real.rival));
          if (out === 'V') { pumasRealPts += 3; pumasV++; }
          else if (out === 'E') { pumasRealPts += 1; pumasE++; }
          else { pumasD++; }
        }
      });

      const rows = state.config.participants.map(p => {
        let matchPts = 0, exactCount = 0, outcomeCount = 0, missCount = 0;
        const cumulative = [];

        MATCHES.forEach(m => {
          const res = computeMatchParticipantPoints(m.id, p);
          if (res.points !== null) {
            matchPts += res.points;
            if (res.type === 'exact') exactCount++;
            else if (res.type === 'outcome') outcomeCount++;
            else missCount++;
            cumulative.push(matchPts);
          } else {
            cumulative.push(null);
          }
        });

        const predPumasPts = getPredictedTotalPoints(p.preds);
        const completedPreseason = getPreseasonCompletedCount(p.preds);
        const diff = Math.abs(pumasRealPts - predPumasPts);

        return {
          participant: p,
          matchPts,
          bonusPts: 0,
          totalPts: matchPts,
          exactCount,
          outcomeCount,
          missCount,
          predPumasPts,
          completedPreseason,
          diff,
          isBonusWinner: false,
          cumulative
        };
      });

      let minDiff = Infinity;
      const eligibleRows = rows.filter(r => r.completedPreseason > 0);
      if (playedCount > 0 && eligibleRows.length > 0) {
        eligibleRows.forEach(r => { if (r.diff < minDiff) minDiff = r.diff; });
        eligibleRows.forEach(r => {
          if (r.diff === minDiff) {
            r.isBonusWinner = true;
            if (state.config.applyBonus) {
              r.bonusPts = 6;
              r.totalPts = r.matchPts + 6;
            }
          }
        });
      }

      rows.sort((a, b) => {
        if (b.totalPts !== a.totalPts) return b.totalPts - a.totalPts;
        if (b.exactCount !== a.exactCount) return b.exactCount - a.exactCount;
        if (a.diff !== b.diff) return a.diff - b.diff;
        return a.participant.name.localeCompare(b.participant.name);
      });

      const nextMatch = MATCHES.find(m => getMatchStatus(m.id) !== 'finished') || null;
      const bonusWinners = playedCount > 0 ? rows.filter(r => r.isBonusWinner) : [];

      return { pumasRealPts, pumasV, pumasE, pumasD, playedCount, minDiff, bonusWinners, nextMatch, rows };
    }

    // ---- Analítica de Concachampions ----
    function getConcaMatchStatus(matchId) {
      const real = state.conca.realScores[matchId];
      if (real && real.pumas !== null && real.pumas !== undefined && real.rival !== null && real.rival !== undefined) {
        return 'finished';
      }
      if (state.conca.closedMatches[matchId]) return 'closed';
      return 'open';
    }

    function getConcaPrediction(matchId, playerId) {
      return state.conca.predictions[`${matchId}_${playerId}`] || null;
    }

    function computeConcaMatchPoints(matchId, playerId) {
      const real = state.conca.realScores[matchId];
      if (!real || real.pumas === null || real.rival === null || real.pumas === undefined) {
        return { points: null, type: 'pending' };
      }
      const pred = getConcaPrediction(matchId, playerId);
      if (!pred || pred.pumas === null || pred.rival === null) {
        return { points: 0, type: 'miss' };
      }
      const rp = Number(real.pumas), rr = Number(real.rival);
      const pp = Number(pred.pumas), pr = Number(pred.rival);
      if (pp === rp && pr === rr) return { points: 3, type: 'exact' };
      if (getOutcomeFromScore(pp, pr) === getOutcomeFromScore(rp, rr)) return { points: 1, type: 'outcome' };
      return { points: 0, type: 'miss' };
    }

    function computeConcaAnalytics() {
      let playedCount = 0;
      state.conca.matches.forEach(m => {
        if (getConcaMatchStatus(m.id) === 'finished') playedCount++;
      });

      const rows = state.config.participants.map(p => {
        let matchPts = 0, exactCount = 0, outcomeCount = 0;
        state.conca.matches.forEach(m => {
          const res = computeConcaMatchPoints(m.id, p.id);
          if (res.points !== null) {
            matchPts += res.points;
            if (res.type === 'exact') exactCount++;
            else if (res.type === 'outcome') outcomeCount++;
          }
        });
        return {
          participant: p,
          matchPts,
          exactCount,
          outcomeCount,
          totalPts: matchPts
        };
      });

      rows.sort((a, b) => {
        if (b.totalPts !== a.totalPts) return b.totalPts - a.totalPts;
        if (b.exactCount !== a.exactCount) return b.exactCount - a.exactCount;
        return a.participant.name.localeCompare(b.participant.name);
      });

      return { playedCount, totalMatches: state.conca.matches.length, rows };
    }

    function computeCombinedAnalytics() {
      const liga = computeAnalytics();
      const conca = computeConcaAnalytics();
      const concaMap = {};
      conca.rows.forEach(r => { concaMap[r.participant.id] = r; });

      const rows = liga.rows.map(lr => {
        const cr = concaMap[lr.participant.id] || { totalPts: 0, exactCount: 0, outcomeCount: 0 };
        return {
          participant: lr.participant,
          ligaPts: lr.totalPts,
          concaPts: cr.totalPts,
          exactCount: lr.exactCount + cr.exactCount,
          outcomeCount: lr.outcomeCount + cr.outcomeCount,
          totalPts: lr.totalPts + cr.totalPts
        };
      });

      rows.sort((a, b) => {
        if (b.totalPts !== a.totalPts) return b.totalPts - a.totalPts;
        if (b.exactCount !== a.exactCount) return b.exactCount - a.exactCount;
        return a.participant.name.localeCompare(b.participant.name);
      });

      return { liga, conca, rows };
    }

    // ==========================================
    // 5. UTILIDADES DE INTERFAZ
    // ==========================================
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const colors = {
        success: 'bg-pumas-navy text-white border-l-4 border-pumas-gold',
        error: 'bg-red-600 text-white border-l-4 border-red-900',
        info: 'bg-slate-800 text-white border-l-4 border-blue-400'
      };
      el.className = `pointer-events-auto px-4 py-3 rounded-xl shadow-lg text-sm font-semibold transition-all duration-300 ${colors[type] || colors.info}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => el.remove(), 300);
      }, 2800);
    }

    function showConfirmModal(title, message, onConfirm) {
      const modal = document.getElementById('confirm-modal');
      document.getElementById('confirm-modal-title').textContent = title;
      document.getElementById('confirm-modal-message').textContent = message;
      modal.classList.remove('hidden');
      modal.classList.add('flex');

      const cancelBtn = document.getElementById('confirm-modal-cancel');
      const okBtn = document.getElementById('confirm-modal-ok');

      const cleanup = () => {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
        cancelBtn.onclick = null;
        okBtn.onclick = null;
      };
      cancelBtn.onclick = cleanup;
      okBtn.onclick = () => { cleanup(); onConfirm(); };
    }

    function copyTextToClipboard(text, successMsg) {
      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast(successMsg);
      } catch (err) {
        showToast('No se pudo copiar al portapapeles.', 'error');
      } finally {
        textarea.remove();
      }
    }

    function getPredBadgeHtml(pred, compact = false) {
      if (pred === 'V') {
        return `<span class="inline-flex items-center gap-1 ${compact ? 'px-1.5 py-0.5 text-[10px]' : 'px-2 py-0.5 text-xs'} rounded-lg font-bold bg-emerald-100 text-emerald-800 border border-emerald-200">✓ ${compact ? '' : 'Victoria'}</span>`;
      }
      if (pred === 'E') {
        return `<span class="inline-flex items-center gap-1 ${compact ? 'px-1.5 py-0.5 text-[10px]' : 'px-2 py-0.5 text-xs'} rounded-lg font-bold bg-blue-100 text-blue-800 border border-blue-200">= ${compact ? '' : 'Empate'}</span>`;
      }
      if (pred === 'D') {
        return `<span class="inline-flex items-center gap-1 ${compact ? 'px-1.5 py-0.5 text-[10px]' : 'px-2 py-0.5 text-xs'} rounded-lg font-bold bg-red-100 text-red-800 border border-red-200">✕ ${compact ? '' : 'Derrota'}</span>`;
      }
      return `<span class="inline-flex items-center ${compact ? 'px-1.5 py-0.5 text-[10px]' : 'px-2 py-0.5 text-xs'} rounded-lg font-semibold bg-slate-100 text-slate-400">Sin elegir</span>`;
    }

    // ==========================================
    // 6. FUNCIONES DE RENDERIZADO
    // ==========================================
    function renderHeaderSession() {
      const iconEl = document.getElementById('session-icon');
      const labelEl = document.getElementById('session-label');
      if (state.session.role === 'admin') {
        iconEl.textContent = '🛡️';
        labelEl.textContent = 'Administrador';
      } else if (state.session.role === 'player') {
        const p = state.config.participants.find(x => x.id === state.session.playerId);
        iconEl.textContent = '⚽';
        labelEl.textContent = p ? p.name : 'Jugador';
      } else {
        iconEl.textContent = '👀';
        labelEl.textContent = 'Visitante';
      }
    }

    function renderTabs() {
      document.querySelectorAll('.tab-btn').forEach(btn => {
        const isActive = btn.dataset.tab === state.activeTab;
        btn.className = isActive
          ? 'tab-btn flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-bold transition whitespace-nowrap bg-pumas-gold text-pumas-dark shadow-sm'
          : 'tab-btn flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition whitespace-nowrap text-slate-200 hover:bg-white/10 hover:text-white';
      });
      document.querySelectorAll('.tab-panel').forEach(panel => {
        panel.classList.toggle('hidden', panel.id !== `tab-${state.activeTab}`);
      });
    }

    function renderDashboard() {
      const a = computeAnalytics();
      const ca = computeConcaAnalytics();
      const comb = computeCombinedAnalytics();

      // KPIs (siempre muestran resumen Liga MX)
      document.getElementById('kpi-played').textContent = a.playedCount;
      document.getElementById('kpi-pumas-record').textContent = `${a.pumasV}V · ${a.pumasE}E · ${a.pumasD}D`;
      document.getElementById('kpi-pumas-pts').textContent = a.pumasRealPts;

      if (a.playedCount > 0 && a.bonusWinners.length > 0) {
        const names = a.bonusWinners.map(w => w.participant.name).join(', ');
        document.getElementById('kpi-bonus-summary').textContent = `Bono +6: ${names} (±${a.minDiff})`;
      } else {
        document.getElementById('kpi-bonus-summary').textContent = 'Bono +6: Pendiente';
      }

      if (a.nextMatch) {
        document.getElementById('kpi-next-match').textContent = `${a.nextMatch.jornada} vs ${a.nextMatch.rival}`;
        document.getElementById('kpi-next-meta').textContent = `${a.nextMatch.date} · ${a.nextMatch.time} · ${a.nextMatch.condition}`;
      } else {
        document.getElementById('kpi-next-match').textContent = 'Torneo Finalizado';
        document.getElementById('kpi-next-meta').textContent = '17 / 17 jornadas completas';
      }

      // Actualizar botones de filtro
      document.querySelectorAll('.dash-filter-btn').forEach(btn => {
        const active = btn.dataset.filter === state.dashboardFilter;
        btn.className = active
          ? 'dash-filter-btn px-3 py-1.5 rounded-lg text-xs font-extrabold transition bg-pumas-navy text-white shadow-sm'
          : 'dash-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold transition text-slate-600 hover:bg-white';
      });

      const bonusWrap = document.getElementById('dashboard-bonus-wrap');
      const bonusChk = document.getElementById('dashboard-toggle-bonus');
      bonusChk.checked = state.config.applyBonus;
      bonusWrap.classList.toggle('hidden', state.dashboardFilter === 'conca');

      const titleEl = document.getElementById('leaderboard-title');
      const subEl = document.getElementById('leaderboard-subtitle');
      const thead = document.getElementById('leaderboard-head');
      const tbody = document.getElementById('leaderboard-body');

      if (state.dashboardFilter === 'liga') {
        titleEl.textContent = 'Tabla General — Liga MX Clausura 2027';
        subEl.textContent = 'Exacto = 3 pts (exclusivos) · Solo Resultado = 1 pt · Bono +6 pts al más cercano a puntos reales de Pumas';

        if (a.playedCount > 0) {
          document.getElementById('kpi-leader-name').textContent = a.rows[0].participant.name;
          document.getElementById('kpi-leader-pts').textContent = `${a.rows[0].totalPts} pts (${a.rows[0].exactCount} exactos)`;
        } else {
          document.getElementById('kpi-leader-name').textContent = 'Sin iniciar';
          document.getElementById('kpi-leader-pts').textContent = '0 pts totales';
        }

        thead.innerHTML = `
          <tr class="bg-slate-50 text-[11px] font-bold uppercase tracking-wider text-slate-500 border-b border-slate-200">
            <th class="py-3 px-3 text-center w-12">Pos</th>
            <th class="py-3 px-3">Jugador</th>
            <th class="py-3 px-2.5 text-center">Pred. Pumas</th>
            <th class="py-3 px-2.5 text-center">Dif.</th>
            <th class="py-3 px-2.5 text-center">🎯 Exactos</th>
            <th class="py-3 px-2.5 text-center">✅ Res.</th>
            <th class="py-3 px-2.5 text-center">Bono +6</th>
            <th class="py-3 px-3 text-center bg-pumas-navy/5 text-pumas-navy">Total</th>
          </tr>
        `;

        tbody.innerHTML = a.rows.map((r, idx) => {
          const pos = idx + 1;
          const medal = pos === 1 ? '🥇' : pos === 2 ? '🥈' : pos === 3 ? '🥉' : `<span class="font-bold text-slate-500">${pos}</span>`;
          const isMe = state.session.role === 'player' && state.session.playerId === r.participant.id;
          const bonusCell = r.bonusPts > 0
            ? `<span class="px-2 py-0.5 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800">+6</span>`
            : `<span class="text-slate-300">—</span>`;

          return `
            <tr class="${isMe ? 'bg-pumas-goldSoft/60' : 'hover:bg-slate-50'} transition">
              <td class="py-3 px-3 text-center text-base">${medal}</td>
              <td class="py-3 px-3">
                <div class="flex items-center gap-2">
                  <span class="w-3 h-3 rounded-full shrink-0" style="background-color:${r.participant.color}"></span>
                  <span class="font-bold text-slate-900">${escapeHtml(r.participant.name)}</span>
                  ${isMe ? '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-pumas-navy text-white">TÚ</span>' : ''}
                </div>
              </td>
              <td class="py-3 px-2.5 text-center text-slate-600 font-medium">${r.completedPreseason > 0 ? r.predPumasPts : '—'}</td>
              <td class="py-3 px-2.5 text-center">
                ${a.playedCount > 0 && r.completedPreseason > 0
                  ? `<span class="px-1.5 py-0.5 rounded text-xs font-bold ${r.isBonusWinner ? 'bg-pumas-goldSoft text-pumas-navy border border-pumas-gold/40' : 'bg-slate-100 text-slate-600'}">±${r.diff}</span>`
                  : '<span class="text-slate-300">—</span>'}
              </td>
              <td class="py-3 px-2.5 text-center font-bold text-emerald-700">${r.exactCount}</td>
              <td class="py-3 px-2.5 text-center font-semibold text-blue-700">${r.outcomeCount}</td>
              <td class="py-3 px-2.5 text-center">${bonusCell}</td>
              <td class="py-3 px-3 text-center bg-pumas-navy/5 font-black text-base text-pumas-navy">${r.totalPts}</td>
            </tr>
          `;
        }).join('');

      } else if (state.dashboardFilter === 'conca') {
        titleEl.textContent = 'Tabla Concachampions 2027';
        subEl.textContent = `Partidos jugados: ${ca.playedCount}/${ca.totalMatches} · Exacto = 3 pts (exclusivos) · Solo Resultado (V/E/D en 90') = 1 pt`;

        if (ca.playedCount > 0) {
          document.getElementById('kpi-leader-name').textContent = ca.rows[0].participant.name;
          document.getElementById('kpi-leader-pts').textContent = `${ca.rows[0].totalPts} pts (Concachampions)`;
        } else {
          document.getElementById('kpi-leader-name').textContent = 'Sin iniciar';
          document.getElementById('kpi-leader-pts').textContent = '0 pts Concachampions';
        }

        thead.innerHTML = `
          <tr class="bg-slate-50 text-[11px] font-bold uppercase tracking-wider text-slate-500 border-b border-slate-200">
            <th class="py-3 px-3 text-center w-12">Pos</th>
            <th class="py-3 px-3">Jugador</th>
            <th class="py-3 px-2.5 text-center">🎯 Exactos</th>
            <th class="py-3 px-2.5 text-center">✅ Res.</th>
            <th class="py-3 px-3 text-center bg-pumas-navy/5 text-pumas-navy">Total</th>
          </tr>
        `;

        tbody.innerHTML = ca.rows.map((r, idx) => {
          const pos = idx + 1;
          const medal = pos === 1 ? '🥇' : pos === 2 ? '🥈' : pos === 3 ? '🥉' : `<span class="font-bold text-slate-500">${pos}</span>`;
          const isMe = state.session.role === 'player' && state.session.playerId === r.participant.id;
          return `
            <tr class="${isMe ? 'bg-pumas-goldSoft/60' : 'hover:bg-slate-50'} transition">
              <td class="py-3 px-3 text-center text-base">${medal}</td>
              <td class="py-3 px-3">
                <div class="flex items-center gap-2">
                  <span class="w-3 h-3 rounded-full shrink-0" style="background-color:${r.participant.color}"></span>
                  <span class="font-bold text-slate-900">${escapeHtml(r.participant.name)}</span>
                  ${isMe ? '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-pumas-navy text-white">TÚ</span>' : ''}
                </div>
              </td>
              <td class="py-3 px-2.5 text-center font-bold text-emerald-700">${r.exactCount}</td>
              <td class="py-3 px-2.5 text-center font-semibold text-blue-700">${r.outcomeCount}</td>
              <td class="py-3 px-3 text-center bg-pumas-navy/5 font-black text-base text-pumas-navy">${r.totalPts}</td>
            </tr>
          `;
        }).join('');

      } else {
        titleEl.textContent = 'Tabla Combinada — Liga MX + Concachampions 2027';
        subEl.textContent = 'Suma total de puntos acumulados en ambos torneos oficiales del semestre.';

        if (a.playedCount > 0 || ca.playedCount > 0) {
          document.getElementById('kpi-leader-name').textContent = comb.rows[0].participant.name;
          document.getElementById('kpi-leader-pts').textContent = `${comb.rows[0].totalPts} pts combinados`;
        } else {
          document.getElementById('kpi-leader-name').textContent = 'Sin iniciar';
          document.getElementById('kpi-leader-pts').textContent = '0 pts totales';
        }

        thead.innerHTML = `
          <tr class="bg-slate-50 text-[11px] font-bold uppercase tracking-wider text-slate-500 border-b border-slate-200">
            <th class="py-3 px-3 text-center w-12">Pos</th>
            <th class="py-3 px-3">Jugador</th>
            <th class="py-3 px-2.5 text-center">🇲🇽 Liga MX</th>
            <th class="py-3 px-2.5 text-center">🌎 Conca</th>
            <th class="py-3 px-2.5 text-center">🎯 Exactos</th>
            <th class="py-3 px-2.5 text-center">✅ Res.</th>
            <th class="py-3 px-3 text-center bg-pumas-navy/5 text-pumas-navy">Total</th>
          </tr>
        `;

        tbody.innerHTML = comb.rows.map((r, idx) => {
          const pos = idx + 1;
          const medal = pos === 1 ? '🥇' : pos === 2 ? '🥈' : pos === 3 ? '🥉' : `<span class="font-bold text-slate-500">${pos}</span>`;
          const isMe = state.session.role === 'player' && state.session.playerId === r.participant.id;
          return `
            <tr class="${isMe ? 'bg-pumas-goldSoft/60' : 'hover:bg-slate-50'} transition">
              <td class="py-3 px-3 text-center text-base">${medal}</td>
              <td class="py-3 px-3">
                <div class="flex items-center gap-2">
                  <span class="w-3 h-3 rounded-full shrink-0" style="background-color:${r.participant.color}"></span>
                  <span class="font-bold text-slate-900">${escapeHtml(r.participant.name)}</span>
                  ${isMe ? '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-pumas-navy text-white">TÚ</span>' : ''}
                </div>
              </td>
              <td class="py-3 px-2.5 text-center font-bold text-slate-700">${r.ligaPts}</td>
              <td class="py-3 px-2.5 text-center font-bold text-teal-700">${r.concaPts}</td>
              <td class="py-3 px-2.5 text-center font-bold text-emerald-700">${r.exactCount}</td>
              <td class="py-3 px-2.5 text-center font-semibold text-blue-700">${r.outcomeCount}</td>
              <td class="py-3 px-3 text-center bg-pumas-navy/5 font-black text-base text-pumas-navy">${r.totalPts}</td>
            </tr>
          `;
        }).join('');
      }

      renderEvolutionChart(a);
    }

    function renderEvolutionChart(analytics) {
      const canvas = document.getElementById('evolution-chart');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      const labels = MATCHES.map(m => m.jornada);
      const datasets = analytics.rows.map(r => ({
        label: r.participant.name,
        data: r.cumulative,
        borderColor: r.participant.color,
        backgroundColor: r.participant.color,
        borderWidth: 2.5,
        pointRadius: 3,
        pointHoverRadius: 6,
        tension: 0.25,
        spanGaps: false
      }));

      if (evolutionChart) evolutionChart.destroy();

      evolutionChart = new Chart(ctx, {
        type: 'line',
        data: { labels, datasets },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: 'index', intersect: false },
          plugins: {
            legend: {
              position: 'bottom',
              labels: { usePointStyle: true, boxWidth: 8, padding: 14, font: { family: 'Inter', size: 11, weight: '600' } }
            }
          },
          scales: {
            y: { beginAtZero: true, ticks: { stepSize: 1, font: { family: 'Inter', size: 11 } }, grid: { color: '#E2E8F0' } },
            x: { ticks: { font: { family: 'Inter', size: 11, weight: '600' } }, grid: { display: false } }
          }
        }
      });
    }

    function renderPretemporada() {
      const isLocked = state.config.preseasonLocked;
      const isAdmin = state.session.role === 'admin';
      const isPlayer = state.session.role === 'player';

      const badge = document.getElementById('preseason-lock-badge');
      badge.textContent = isLocked ? '🔒 Pretemporada Bloqueada' : '🔓 Abierta para captura';
      badge.className = isLocked
        ? 'inline-flex items-center px-3 py-1 rounded-full text-xs font-extrabold bg-amber-100 text-amber-800'
        : 'inline-flex items-center px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800';

      const lockBtn = document.getElementById('btn-preseason-admin-lock');
      lockBtn.classList.toggle('hidden', !isAdmin);
      lockBtn.textContent = isLocked ? '🔓 Desbloquear Pretemporada' : '🔒 Bloquear Pretemporada';

      // Status cards of all 8 players
      const statusContainer = document.getElementById('preseason-players-status');
      statusContainer.innerHTML = state.config.participants.map(p => {
        const done = getPreseasonCompletedCount(p.preds);
        const pts = getPredictedTotalPoints(p.preds);
        const complete = done === 17;
        return `
          <div class="p-2.5 rounded-xl border ${complete ? 'bg-emerald-50 border-emerald-200' : 'bg-slate-50 border-slate-200'} text-center">
            <div class="flex items-center justify-center gap-1.5">
              <span class="w-2.5 h-2.5 rounded-full shrink-0" style="background-color:${p.color}"></span>
              <span class="text-xs font-extrabold text-slate-900 truncate">${escapeHtml(p.name)}</span>
            </div>
            <p class="text-[11px] font-bold mt-1 ${complete ? 'text-emerald-700' : 'text-slate-500'}">${done}/17 · ${pts} pts</p>
          </div>
        `;
      }).join('');

      // Determine target participant
      let targetPlayer = null;
      const adminSel = document.getElementById('preseason-admin-player-select');
      if (isAdmin) {
        adminSel.classList.remove('hidden');
        adminSel.innerHTML = state.config.participants.map(p =>
          `<option value="${p.id}" ${p.id === state.adminPreseasonPlayerId ? 'selected' : ''}>${escapeHtml(p.name)}</option>`
        ).join('');
        targetPlayer = state.config.participants.find(p => p.id === state.adminPreseasonPlayerId) || state.config.participants[0];
      } else {
        adminSel.classList.add('hidden');
        if (isPlayer) {
          targetPlayer = state.config.participants.find(p => p.id === state.session.playerId) || null;
        }
      }

      document.getElementById('preseason-guest-callout').classList.toggle('hidden', Boolean(targetPlayer));

      const grid = document.getElementById('preseason-matches-grid');
      if (!targetPlayer) {
        document.getElementById('preseason-target-name').textContent = 'Inicia sesión para llenar tu quiniela';
        document.getElementById('preseason-progress-txt').textContent = '0 / 17';
        document.getElementById('preseason-pts-txt').textContent = '0 pts';
        grid.innerHTML = '';
        return;
      }

      const canEdit = isAdmin || (isPlayer && !isLocked);
      document.getElementById('preseason-target-name').textContent = targetPlayer.name + (canEdit ? '' : ' (Solo lectura)');
      document.getElementById('preseason-progress-txt').textContent = `${getPreseasonCompletedCount(targetPlayer.preds)} / 17`;
      document.getElementById('preseason-pts-txt').textContent = `${getPredictedTotalPoints(targetPlayer.preds)} pts`;

      grid.innerHTML = MATCHES.map((m, idx) => {
        const cur = targetPlayer.preds[idx];
        return `
          <div class="bg-white rounded-2xl p-3.5 shadow-sm border border-slate-200/80 flex flex-col justify-between gap-2.5">
            <div class="flex items-start justify-between gap-2">
              <div>
                <div class="flex items-center gap-1.5">
                  <span class="px-2 py-0.5 rounded-md bg-pumas-navy text-white text-[10px] font-black">${m.jornada}</span>
                  <span class="px-1.5 py-0.5 rounded-md text-[10px] font-bold ${m.condition === 'Local' ? 'bg-pumas-goldSoft text-pumas-navy' : 'bg-slate-100 text-slate-600'}">${m.condition}</span>
                </div>
                <p class="text-sm font-extrabold text-slate-900 mt-1">${escapeHtml(m.rival)}</p>
                <p class="text-[11px] text-slate-400">${m.date} · ${m.time}</p>
              </div>
              <div>${getPredBadgeHtml(cur, true)}</div>
            </div>
            <div class="grid grid-cols-3 gap-1.5">
              <button type="button" data-idx="${idx}" data-val="V" ${!canEdit ? 'disabled' : ''}
                class="pre-pick-btn py-2 rounded-xl text-xs font-extrabold border transition ${
                  cur === 'V'
                    ? 'bg-emerald-600 text-white border-emerald-600 shadow-sm'
                    : 'bg-slate-50 text-slate-700 border-slate-200 hover:bg-emerald-50'
                } ${!canEdit ? 'opacity-60 cursor-not-allowed' : ''}">✓ Gana</button>
              <button type="button" data-idx="${idx}" data-val="E" ${!canEdit ? 'disabled' : ''}
                class="pre-pick-btn py-2 rounded-xl text-xs font-extrabold border transition ${
                  cur === 'E'
                    ? 'bg-blue-600 text-white border-blue-600 shadow-sm'
                    : 'bg-slate-50 text-slate-700 border-slate-200 hover:bg-blue-50'
                } ${!canEdit ? 'opacity-60 cursor-not-allowed' : ''}">= Empate</button>
              <button type="button" data-idx="${idx}" data-val="D" ${!canEdit ? 'disabled' : ''}
                class="pre-pick-btn py-2 rounded-xl text-xs font-extrabold border transition ${
                  cur === 'D'
                    ? 'bg-red-600 text-white border-red-600 shadow-sm'
                    : 'bg-slate-50 text-slate-700 border-slate-200 hover:bg-red-50'
                } ${!canEdit ? 'opacity-60 cursor-not-allowed' : ''}">✕ Pierde</button>
            </div>
          </div>
        `;
      }).join('');

      if (canEdit) {
        grid.querySelectorAll('.pre-pick-btn').forEach(btn => {
          btn.addEventListener('click', async () => {
            const idx = Number(btn.dataset.idx);
            const val = btn.dataset.val;
            targetPlayer.preds[idx] = val;
            await saveConfigToCloud();
          });
        });
      }
    }

    function renderJornadas() {
      const selector = document.getElementById('match-selector');
      selector.innerHTML = MATCHES.map(m => {
        const status = getMatchStatus(m.id);
        const real = state.matchesData.realScores[m.id];
        const isSelected = m.id === state.selectedMatchId;
        const dotColor = status === 'finished' ? 'bg-emerald-400' : status === 'closed' ? 'bg-amber-400' : 'bg-blue-400';

        return `
          <button type="button" data-match-id="${m.id}" class="match-select-btn shrink-0 px-3 py-2 rounded-xl border text-left transition min-w-[92px] ${
            isSelected
              ? 'bg-pumas-navy text-white border-pumas-navy shadow-md'
              : 'bg-slate-50 hover:bg-slate-100 text-slate-700 border-slate-200'
          }">
            <div class="flex items-center justify-between gap-1.5">
              <span class="text-xs font-extrabold">${m.jornada}</span>
              <span class="w-2 h-2 rounded-full ${dotColor}"></span>
            </div>
            <p class="text-[11px] font-medium truncate mt-0.5 ${isSelected ? 'text-pumas-goldLight' : 'text-slate-500'}">${escapeHtml(m.rival)}</p>
            ${status === 'finished' ? `<p class="text-[11px] font-black mt-0.5 ${isSelected ? 'text-white' : 'text-pumas-navy'}">${real.pumas} - ${real.rival}</p>` : ''}
          </button>
        `;
      }).join('');

      selector.querySelectorAll('.match-select-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.selectedMatchId = Number(btn.dataset.matchId);
          renderJornadas();
        });
      });

      const match = MATCHES.find(m => m.id === state.selectedMatchId);
      const status = getMatchStatus(match.id);
      const real = state.matchesData.realScores[match.id];

      document.getElementById('match-badge-j').textContent = match.jornada;
      document.getElementById('match-badge-cond').textContent = match.condition.toUpperCase();
      document.getElementById('match-title').textContent = match.condition === 'Local'
        ? `Pumas UNAM vs ${match.rival}`
        : `${match.rival} vs Pumas UNAM`;
      document.getElementById('match-meta').textContent = `${match.date} · ${match.time} · Estadio ${match.stadium}`;

      const pill = document.getElementById('match-status-pill');
      if (status === 'finished') {
        pill.textContent = 'Finalizada';
        pill.className = 'px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-200 border border-emerald-400/40';
        document.getElementById('official-pumas-txt').textContent = real.pumas;
        document.getElementById('official-rival-txt').textContent = real.rival;
      } else if (status === 'closed') {
        pill.textContent = 'Cerrada 🔒';
        pill.className = 'px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-500/20 text-amber-200 border border-amber-400/40';
        document.getElementById('official-pumas-txt').textContent = '—';
        document.getElementById('official-rival-txt').textContent = '—';
      } else {
        pill.textContent = 'Abierta';
        pill.className = 'px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-500/20 text-blue-200 border border-blue-400/40';
        document.getElementById('official-pumas-txt').textContent = '—';
        document.getElementById('official-rival-txt').textContent = '—';
      }

      const adminCtrl = document.getElementById('match-admin-controls');
      if (state.session.role === 'admin') {
        adminCtrl.classList.remove('hidden');
        document.getElementById('admin-real-pumas').value = status === 'finished' ? real.pumas : '';
        document.getElementById('admin-real-rival').value = status === 'finished' ? real.rival : '';
        document.getElementById('btn-admin-toggle-close').textContent = state.matchesData.closedMatches[match.id] ? '🔓 Abrir Jornada' : '🔒 Cerrar Jornada';
      } else {
        adminCtrl.classList.add('hidden');
      }

      document.getElementById('guest-banner').classList.toggle('hidden', state.session.role !== 'guest' || status !== 'open');

      const orderedParticipants = [...state.config.participants];
      if (state.session.role === 'player') {
        orderedParticipants.sort((a, b) => (a.id === state.session.playerId ? -1 : b.id === state.session.playerId ? 1 : 0));
      }

      const grid = document.getElementById('participants-match-grid');
      grid.innerHTML = orderedParticipants.map(p => {
        const seasonPred = p.preds[match.id - 1];
        const saved = getPrediction(match.id, p.id);
        const isMe = state.session.role === 'player' && state.session.playerId === p.id;
        const isAdmin = state.session.role === 'admin';
        const canEdit = (isMe && status === 'open') || (isAdmin && status !== 'finished');
        const shouldHide = status === 'open' && state.config.hideOpenPredictions && !isMe && !isAdmin;
        const res = computeMatchParticipantPoints(match.id, p);

        let statusBadge = '';
        if (res.type === 'exact') statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-emerald-100 text-emerald-800">+3 🎯 Exacto</span>`;
        else if (res.type === 'outcome') statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-blue-100 text-blue-800">+1 ✅ Resultado</span>`;
        else if (res.type === 'miss') statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-red-50 text-red-600">0 ❌</span>`;
        else if (saved) statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">Guardado ✓</span>`;
        else statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-500">Pendiente</span>`;

        let bodyHtml = '';
        if (canEdit) {
          if (!seasonPred) {
            bodyHtml = `
              <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-800 font-semibold">
                Primero elige Victoria, Empate o Derrota en la pestaña <strong>📋 Pretemporada</strong> para poder capturar marcador exacto.
              </div>
            `;
          } else {
            const curP = saved ? saved.pumas : '';
            const curR = saved ? saved.rival : '';
            const quickBtns = QUICK_PICKS[seasonPred].map(([qp, qr]) => `
              <button type="button" data-pid="${p.id}" data-qp="${qp}" data-qr="${qr}"
                class="quick-pick-btn px-2.5 py-1 rounded-lg text-xs font-bold border transition ${
                  saved && Number(saved.pumas) === qp && Number(saved.rival) === qr
                    ? 'bg-pumas-navy text-white border-pumas-navy'
                    : 'bg-white hover:bg-pumas-goldSoft text-slate-700 border-slate-200'
                }">${qp}-${qr}</button>
            `).join('');

            bodyHtml = `
              <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-3">
                <div class="flex items-center justify-between gap-2">
                  <div class="flex items-center gap-2">
                    <div class="text-center">
                      <span class="block text-[10px] font-bold uppercase text-pumas-navy">Pumas</span>
                      <input type="number" min="0" max="20" placeholder="—" id="inp-p-${p.id}" value="${curP}"
                        class="w-14 h-11 text-center text-lg font-black rounded-xl bg-white border border-slate-300 text-pumas-navy focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
                    </div>
                    <span class="font-black text-slate-400 mt-3">-</span>
                    <div class="text-center">
                      <span class="block text-[10px] font-bold uppercase text-slate-500 truncate max-w-[75px]">${escapeHtml(match.rival)}</span>
                      <input type="number" min="0" max="20" placeholder="—" id="inp-r-${p.id}" value="${curR}"
                        class="w-14 h-11 text-center text-lg font-black rounded-xl bg-white border border-slate-300 text-slate-800 focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
                    </div>
                  </div>
                  <button type="button" data-pid="${p.id}" class="btn-save-pred px-4 py-2.5 rounded-xl bg-pumas-gold hover:bg-pumas-goldLight text-pumas-dark font-extrabold text-xs shadow-sm transition active:scale-95">
                    💾 Guardar
                  </button>
                </div>
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="text-[10px] font-bold uppercase text-slate-400 mr-1">Rápido:</span>
                  ${quickBtns}
                </div>
                <p id="err-${p.id}" class="hidden text-xs font-semibold text-red-600 bg-red-50 border border-red-200 rounded-lg px-2.5 py-1.5"></p>
              </div>
            `;
          }
        } else if (saved) {
          bodyHtml = shouldHide
            ? `<div class="bg-slate-50 p-3 rounded-xl border border-slate-200 flex items-center justify-between">
                 <span class="text-xs font-semibold text-slate-500">Pronóstico oculto (Anti-Copia)</span>
                 <span class="px-3 py-1 rounded-lg bg-slate-200 text-slate-700 font-black text-sm">Enviado 🔒 (? - ?)</span>
               </div>`
            : `<div class="bg-slate-50 p-3 rounded-xl border border-slate-200 flex items-center justify-between">
                 <span class="text-xs font-semibold text-slate-500">Marcador pronosticado</span>
                 <span class="px-3 py-1 rounded-lg bg-pumas-navy text-white font-black text-base">${saved.pumas} - ${saved.rival}</span>
               </div>`;
        } else {
          bodyHtml = `<div class="bg-slate-50 p-3 rounded-xl border border-dashed border-slate-300 text-center text-xs text-slate-400 font-medium">Sin marcador capturado todavía</div>`;
        }

        return `
          <div class="bg-white rounded-2xl p-4 shadow-sm border ${isMe ? 'border-pumas-gold ring-2 ring-pumas-gold/30 md:col-span-2' : 'border-slate-200/80'} flex flex-col justify-between gap-3">
            <div class="flex items-start justify-between gap-2">
              <div class="flex items-center gap-2.5">
                <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background-color:${p.color}"></span>
                <div>
                  <div class="flex items-center gap-1.5">
                    <h4 class="font-extrabold text-slate-900 text-sm">${escapeHtml(p.name)}</h4>
                    ${isMe ? '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-pumas-navy text-white">TU PRONÓSTICO</span>' : ''}
                  </div>
                  <div class="mt-1">${getPredBadgeHtml(seasonPred)}</div>
                </div>
              </div>
              <div>${statusBadge}</div>
            </div>
            ${bodyHtml}
          </div>
        `;
      }).join('');

      grid.querySelectorAll('.btn-save-pred').forEach(btn => {
        btn.addEventListener('click', async () => {
          const pid = btn.dataset.pid;
          const p = state.config.participants.find(x => x.id === pid);
          const seasonPred = p.preds[match.id - 1];
          const pVal = document.getElementById(`inp-p-${pid}`).value;
          const rVal = document.getElementById(`inp-r-${pid}`).value;
          const errEl = document.getElementById(`err-${pid}`);

          if (pVal === '' || rVal === '') {
            errEl.textContent = 'Ingresa ambos marcadores.';
            errEl.classList.remove('hidden');
            return;
          }
          const gp = parseInt(pVal, 10);
          const gr = parseInt(rVal, 10);
          if (!isExactScoreValidForPred(gp, gr, seasonPred)) {
            const rule = seasonPred === 'V' ? 'Pumas debe anotar MÁS goles.' : seasonPred === 'E' ? 'Debe ser un EMPATE.' : 'Pumas debe anotar MENOS goles.';
            errEl.textContent = `Marcador inválido para tu predicción de pretemporada. ${rule}`;
            errEl.classList.remove('hidden');
            return;
          }
          errEl.classList.add('hidden');
          const ok = await saveSinglePredictionToCloud(match.id, pid, gp, gr);
          if (ok) showToast(`Pronóstico guardado (${gp} - ${gr}).`);
        });
      });

      grid.querySelectorAll('.quick-pick-btn').forEach(btn => {
        btn.addEventListener('click', async () => {
          const pid = btn.dataset.pid;
          const qp = Number(btn.dataset.qp);
          const qr = Number(btn.dataset.qr);
          const ok = await saveSinglePredictionToCloud(match.id, pid, qp, qr);
          if (ok) showToast(`Pronóstico guardado (${qp} - ${qr}).`);
        });
      });
    }

    // ---- Renderizado de Concachampions ----
    function renderConcachampions() {
      const isAdmin = state.session.role === 'admin';
      const isPlayer = state.session.role === 'player';

      // Botones admin para agregar partidos
      document.getElementById('btn-conca-toggle-add').classList.toggle('hidden', !isAdmin);
      document.getElementById('btn-conca-quick-octavos').classList.toggle('hidden', !isAdmin);
      document.getElementById('conca-match-meta-admin').classList.toggle('hidden', !isAdmin);

      // Selector horizontal de partidos Concachampions
      const selector = document.getElementById('conca-match-selector');
      selector.innerHTML = state.conca.matches.map(m => {
        const st = getConcaMatchStatus(m.id);
        const real = state.conca.realScores[m.id];
        const isSel = m.id === state.selectedConcaMatchId;
        const dotColor = st === 'finished' ? 'bg-emerald-400' : st === 'closed' ? 'bg-amber-400' : 'bg-blue-400';

        return `
          <button type="button" data-cmid="${m.id}" class="conca-select-btn shrink-0 px-3 py-2 rounded-xl border text-left transition min-w-[135px] ${
            isSel ? 'bg-pumas-navy text-white border-pumas-navy shadow-md' : 'bg-slate-50 hover:bg-slate-100 text-slate-700 border-slate-200'
          }">
            <div class="flex items-center justify-between gap-1.5">
              <span class="text-[11px] font-extrabold truncate">${escapeHtml(m.round)}</span>
              <span class="w-2 h-2 rounded-full shrink-0 ${dotColor}"></span>
            </div>
            <p class="text-xs font-bold truncate mt-0.5 ${isSel ? 'text-pumas-goldLight' : 'text-slate-600'}">vs ${escapeHtml(m.rival)}</p>
            ${st === 'finished' ? `<p class="text-[11px] font-black mt-0.5 ${isSel ? 'text-white' : 'text-pumas-navy'}">${real.pumas} - ${real.rival}</p>` : ''}
          </button>
        `;
      }).join('');

      selector.querySelectorAll('.conca-select-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.selectedConcaMatchId = btn.dataset.cmid;
          renderConcachampions();
        });
      });

      const match = state.conca.matches.find(m => m.id === state.selectedConcaMatchId) || state.conca.matches[0];
      if (!match) return;
      state.selectedConcaMatchId = match.id;

      const status = getConcaMatchStatus(match.id);
      const real = state.conca.realScores[match.id];

      document.getElementById('conca-badge-round').textContent = match.round;
      document.getElementById('conca-badge-cond').textContent = (match.condition || 'Local').toUpperCase();
      document.getElementById('conca-match-title').textContent = match.condition === 'Local'
        ? `Pumas UNAM vs ${match.rival}`
        : `${match.rival} vs Pumas UNAM`;
      document.getElementById('conca-match-meta').textContent = `${match.date || 'Por definir'} · ${match.time || 'Por definir'} · Estadio ${match.stadium || 'Por definir'}`;

      const pill = document.getElementById('conca-status-pill');
      if (status === 'finished') {
        pill.textContent = 'Finalizado';
        pill.className = 'px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-200 border border-emerald-400/40';
        document.getElementById('conca-official-pumas').textContent = real.pumas;
        document.getElementById('conca-official-rival').textContent = real.rival;
      } else if (status === 'closed') {
        pill.textContent = 'Cerrado 🔒';
        pill.className = 'px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-500/20 text-amber-200 border border-amber-400/40';
        document.getElementById('conca-official-pumas').textContent = '—';
        document.getElementById('conca-official-rival').textContent = '—';
      } else {
        pill.textContent = 'Abierto';
        pill.className = 'px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-500/20 text-blue-200 border border-blue-400/40';
        document.getElementById('conca-official-pumas').textContent = '—';
        document.getElementById('conca-official-rival').textContent = '—';
      }

      const adminCtrl = document.getElementById('conca-match-admin-controls');
      adminCtrl.classList.toggle('hidden', !isAdmin);
      if (isAdmin) {
        document.getElementById('conca-admin-real-pumas').value = status === 'finished' ? real.pumas : '';
        document.getElementById('conca-admin-real-rival').value = status === 'finished' ? real.rival : '';
        document.getElementById('btn-conca-toggle-close').textContent = state.conca.closedMatches[match.id] ? '🔓 Abrir' : '🔒 Cerrar';
      }

      document.getElementById('conca-guest-banner').classList.toggle('hidden', state.session.role !== 'guest' || status !== 'open');

      // Tarjetas de los 8 jugadores
      const ordered = [...state.config.participants];
      if (isPlayer) {
        ordered.sort((a, b) => (a.id === state.session.playerId ? -1 : b.id === state.session.playerId ? 1 : 0));
      }

      const grid = document.getElementById('conca-participants-grid');
      grid.innerHTML = ordered.map(p => {
        const saved = getConcaPrediction(match.id, p.id);
        const isMe = isPlayer && state.session.playerId === p.id;
        const canEdit = (isMe && status === 'open') || (isAdmin && status !== 'finished');
        const shouldHide = status === 'open' && state.config.hideOpenPredictions && !isMe && !isAdmin;
        const res = computeConcaMatchPoints(match.id, p.id);

        let badge = '';
        if (res.type === 'exact') badge = `<span class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-emerald-100 text-emerald-800">+3 🎯 Exacto</span>`;
        else if (res.type === 'outcome') badge = `<span class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-blue-100 text-blue-800">+1 ✅ Resultado</span>`;
        else if (res.type === 'miss') badge = `<span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-red-50 text-red-600">0 ❌</span>`;
        else if (saved) badge = `<span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">Guardado ✓</span>`;
        else badge = `<span class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-500">Pendiente</span>`;

        let bodyHtml = '';
        if (canEdit) {
          const curP = saved ? saved.pumas : '';
          const curR = saved ? saved.rival : '';
          const quickBtns = CONCA_QUICK_PICKS.map(([qp, qr]) => `
            <button type="button" data-pid="${p.id}" data-qp="${qp}" data-qr="${qr}"
              class="conca-quick-btn px-2.5 py-1 rounded-lg text-xs font-bold border transition ${
                saved && Number(saved.pumas) === qp && Number(saved.rival) === qr
                  ? 'bg-pumas-navy text-white border-pumas-navy'
                  : 'bg-white hover:bg-pumas-goldSoft text-slate-700 border-slate-200'
              }">${qp}-${qr}</button>
          `).join('');

          bodyHtml = `
            <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-3">
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <div class="text-center">
                    <span class="block text-[10px] font-bold uppercase text-pumas-navy">Pumas</span>
                    <input type="number" min="0" max="20" placeholder="—" id="conca-p-${p.id}" value="${curP}"
                      class="w-14 h-11 text-center text-lg font-black rounded-xl bg-white border border-slate-300 text-pumas-navy focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
                  </div>
                  <span class="font-black text-slate-400 mt-3">-</span>
                  <div class="text-center">
                    <span class="block text-[10px] font-bold uppercase text-slate-500 truncate max-w-[80px]">${escapeHtml(match.rival)}</span>
                    <input type="number" min="0" max="20" placeholder="—" id="conca-r-${p.id}" value="${curR}"
                      class="w-14 h-11 text-center text-lg font-black rounded-xl bg-white border border-slate-300 text-slate-800 focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
                  </div>
                </div>
                <button type="button" data-pid="${p.id}" class="btn-conca-save-pred px-4 py-2.5 rounded-xl bg-pumas-gold hover:bg-pumas-goldLight text-pumas-dark font-extrabold text-xs shadow-sm transition active:scale-95">
                  💾 Guardar
                </button>
              </div>
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-[10px] font-bold uppercase text-slate-400 mr-1">Rápido:</span>
                ${quickBtns}
              </div>
            </div>
          `;
        } else if (saved) {
          bodyHtml = shouldHide
            ? `<div class="bg-slate-50 p-3 rounded-xl border border-slate-200 flex items-center justify-between">
                 <span class="text-xs font-semibold text-slate-500">Pronóstico oculto (Anti-Copia)</span>
                 <span class="px-3 py-1 rounded-lg bg-slate-200 text-slate-700 font-black text-sm">Enviado 🔒 (? - ?)</span>
               </div>`
            : `<div class="bg-slate-50 p-3 rounded-xl border border-slate-200 flex items-center justify-between">
                 <span class="text-xs font-semibold text-slate-500">Marcador pronosticado</span>
                 <span class="px-3 py-1 rounded-lg bg-pumas-navy text-white font-black text-base">${saved.pumas} - ${saved.rival}</span>
               </div>`;
        } else {
          bodyHtml = `<div class="bg-slate-50 p-3 rounded-xl border border-dashed border-slate-300 text-center text-xs text-slate-400 font-medium">Sin marcador capturado todavía</div>`;
        }

        return `
          <div class="bg-white rounded-2xl p-4 shadow-sm border ${isMe ? 'border-pumas-gold ring-2 ring-pumas-gold/30 md:col-span-2' : 'border-slate-200/80'} flex flex-col justify-between gap-3">
            <div class="flex items-start justify-between gap-2">
              <div class="flex items-center gap-2.5">
                <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background-color:${p.color}"></span>
                <div>
                  <div class="flex items-center gap-1.5">
                    <h4 class="font-extrabold text-slate-900 text-sm">${escapeHtml(p.name)}</h4>
                    ${isMe ? '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-pumas-navy text-white">TU PRONÓSTICO</span>' : ''}
                  </div>
                  <p class="text-[11px] text-slate-400 mt-0.5">Pronóstico libre (90 min)</p>
                </div>
              </div>
              <div>${badge}</div>
            </div>
            ${bodyHtml}
          </div>
        `;
      }).join('');

      grid.querySelectorAll('.btn-conca-save-pred').forEach(btn => {
        btn.addEventListener('click', async () => {
          const pid = btn.dataset.pid;
          const pv = document.getElementById(`conca-p-${pid}`).value;
          const rv = document.getElementById(`conca-r-${pid}`).value;
          if (pv === '' || rv === '') {
            showToast('Ingresa ambos marcadores.', 'error');
            return;
          }
          const gp = parseInt(pv, 10), gr = parseInt(rv, 10);
          if (Number.isNaN(gp) || Number.isNaN(gr) || gp < 0 || gr < 0) {
            showToast('Marcador inválido.', 'error');
            return;
          }
          state.conca.predictions[`${match.id}_${pid}`] = { pumas: gp, rival: gr, updatedAt: Date.now() };
          const ok = await saveConcaToCloud();
          if (ok) showToast(`Pronóstico Concachampions guardado (${gp} - ${gr}).`);
        });
      });

      grid.querySelectorAll('.conca-quick-btn').forEach(btn => {
        btn.addEventListener('click', async () => {
          const pid = btn.dataset.pid;
          const qp = Number(btn.dataset.qp), qr = Number(btn.dataset.qr);
          state.conca.predictions[`${match.id}_${pid}`] = { pumas: qp, rival: qr, updatedAt: Date.now() };
          const ok = await saveConcaToCloud();
          if (ok) showToast(`Pronóstico Concachampions guardado (${qp} - ${qr}).`);
        });
      });
    }

    function renderMatrix() {
      const thead = document.getElementById('matrix-head');
      const tbody = document.getElementById('matrix-body');
      const tfoot = document.getElementById('matrix-foot');

      thead.innerHTML = `
        <tr class="bg-slate-50 text-[11px] font-bold uppercase text-slate-600 border-b border-slate-200">
          <th class="py-3 px-3 sticky left-0 bg-slate-50 z-10 min-w-[140px]">Partido</th>
          <th class="py-3 px-2 text-center min-w-[64px]">Real</th>
          ${state.config.participants.map(p => `
            <th class="py-3 px-2 text-center min-w-[84px]">
              <div class="flex flex-col items-center">
                <span class="w-2.5 h-2.5 rounded-full mb-1" style="background-color:${p.color}"></span>
                <span class="text-slate-900 font-extrabold">${escapeHtml(p.name)}</span>
              </div>
            </th>
          `).join('')}
        </tr>
      `;

      const ligaRowsHtml = MATCHES.map(m => {
        const status = getMatchStatus(m.id);
        const real = state.matchesData.realScores[m.id];

        return `
          <tr class="hover:bg-slate-50/70">
            <td class="py-2.5 px-3 sticky left-0 bg-white border-r border-slate-100">
              <div class="flex items-center gap-1.5">
                <span class="font-black text-pumas-navy">${m.jornada}</span>
                <span class="font-semibold text-slate-800 truncate">${escapeHtml(m.rival)}</span>
              </div>
              <span class="text-[10px] text-slate-400">${m.condition} · ${m.date}</span>
            </td>
            <td class="py-2.5 px-2 text-center font-black ${status === 'finished' ? 'text-pumas-navy bg-pumas-goldSoft/60' : 'text-slate-300'}">
              ${status === 'finished' ? `${real.pumas}-${real.rival}` : '—'}
            </td>
            ${state.config.participants.map(p => {
              const pred = p.preds[m.id - 1];
              const saved = getPrediction(m.id, p.id);
              const isMe = state.session.role === 'player' && state.session.playerId === p.id;
              const isAdmin = state.session.role === 'admin';
              const shouldHide = status === 'open' && state.config.hideOpenPredictions && !isMe && !isAdmin;
              const res = computeMatchParticipantPoints(m.id, p);

              let ptsTag = '';
              if (res.type === 'exact') ptsTag = `<span class="text-[10px] font-black text-emerald-700 bg-emerald-100 px-1 rounded">+3</span>`;
              else if (res.type === 'outcome') ptsTag = `<span class="text-[10px] font-bold text-blue-700 bg-blue-100 px-1 rounded">+1</span>`;
              else if (res.type === 'miss') ptsTag = `<span class="text-[10px] font-semibold text-red-500">0</span>`;

              const scoreTxt = saved ? (shouldHide ? '🔒' : `${saved.pumas}-${saved.rival}`) : '';

              return `
                <td class="py-2 px-1.5 text-center border-l border-slate-100">
                  <div class="flex flex-col items-center gap-0.5">
                    <div class="flex items-center gap-1">
                      ${getPredBadgeHtml(pred, true)}
                      ${ptsTag}
                    </div>
                    ${scoreTxt ? `<span class="text-[11px] font-bold text-slate-700">${scoreTxt}</span>` : ''}
                  </div>
                </td>
              `;
            }).join('')}
          </tr>
        `;
      }).join('');

      // Separador y partidos de Concachampions en la Matriz
      const concaHeaderRow = `
        <tr class="bg-teal-900 text-white">
          <td colspan="${state.config.participants.length + 2}" class="py-2 px-3 text-[11px] font-extrabold uppercase tracking-wider">
            🌎 Concachampions 2027 · Eliminación Directa (3 pts exacto · 1 pt resultado 90')
          </td>
        </tr>
      `;

      const concaRowsHtml = state.conca.matches.map(m => {
        const status = getConcaMatchStatus(m.id);
        const real = state.conca.realScores[m.id];

        return `
          <tr class="bg-teal-50/30 hover:bg-teal-50/70">
            <td class="py-2.5 px-3 sticky left-0 bg-teal-50/90 border-r border-slate-100">
              <div class="flex items-center gap-1.5">
                <span class="font-black text-teal-800">${escapeHtml(m.round)}</span>
              </div>
              <span class="block font-semibold text-slate-800 truncate">vs ${escapeHtml(m.rival)}</span>
              <span class="text-[10px] text-slate-500">${escapeHtml(m.condition || 'Local')} · ${escapeHtml(m.date || '')}</span>
            </td>
            <td class="py-2.5 px-2 text-center font-black ${status === 'finished' ? 'text-teal-900 bg-pumas-goldSoft/60' : 'text-slate-300'}">
              ${status === 'finished' ? `${real.pumas}-${real.rival}` : '—'}
            </td>
            ${state.config.participants.map(p => {
              const saved = getConcaPrediction(m.id, p.id);
              const isMe = state.session.role === 'player' && state.session.playerId === p.id;
              const isAdmin = state.session.role === 'admin';
              const shouldHide = status === 'open' && state.config.hideOpenPredictions && !isMe && !isAdmin;
              const res = computeConcaMatchPoints(m.id, p.id);

              let ptsTag = '';
              if (res.type === 'exact') ptsTag = `<span class="text-[10px] font-black text-emerald-700 bg-emerald-100 px-1 rounded">+3</span>`;
              else if (res.type === 'outcome') ptsTag = `<span class="text-[10px] font-bold text-blue-700 bg-blue-100 px-1 rounded">+1</span>`;
              else if (res.type === 'miss') ptsTag = `<span class="text-[10px] font-semibold text-red-500">0</span>`;

              if (!saved) {
                return `
                  <td class="py-2 px-1.5 text-center border-l border-slate-100">
                    <div class="flex flex-col items-center gap-0.5">
                      <span class="text-slate-300">—</span>
                      ${ptsTag}
                    </div>
                  </td>
                `;
              }

              if (shouldHide) {
                return `
                  <td class="py-2 px-1.5 text-center border-l border-slate-100">
                    <span class="text-xs font-bold text-slate-500">🔒</span>
                  </td>
                `;
              }

              const predOutcome = getOutcomeFromScore(Number(saved.pumas), Number(saved.rival));
              return `
                <td class="py-2 px-1.5 text-center border-l border-slate-100">
                  <div class="flex flex-col items-center gap-0.5">
                    <div class="flex items-center gap-1">
                      ${getPredBadgeHtml(predOutcome, true)}
                      ${ptsTag}
                    </div>
                    <span class="text-[11px] font-bold text-slate-700">${saved.pumas}-${saved.rival}</span>
                  </div>
                </td>
              `;
            }).join('')}
          </tr>
        `;
      }).join('');

      tbody.innerHTML = ligaRowsHtml + concaHeaderRow + concaRowsHtml;

      tfoot.innerHTML = `
        <tr>
          <td class="py-3 px-3 sticky left-0 bg-pumas-navy z-10">Pts Predichos Pumas (Liga MX)</td>
          <td class="py-3 px-2 text-center text-pumas-goldLight">${computeAnalytics().pumasRealPts} real</td>
          ${state.config.participants.map(p => `
            <td class="py-3 px-2 text-center text-pumas-goldLight text-sm font-black">${getPredictedTotalPoints(p.preds)}</td>
          `).join('')}
        </tr>
      `;
    }

    function renderAdminPanel() {
      const isAdmin = state.session.role === 'admin';
      document.getElementById('admin-locked-view').classList.toggle('hidden', isAdmin);
      document.getElementById('admin-unlocked-view').classList.toggle('hidden', !isAdmin);
      if (!isAdmin) return;

      document.getElementById('admin-toggle-lock-preseason').checked = state.config.preseasonLocked;
      document.getElementById('admin-toggle-hide').checked = state.config.hideOpenPredictions;
      document.getElementById('admin-toggle-bonus').checked = state.config.applyBonus;
      document.getElementById('admin-pin-input').value = state.config.adminPin;

      const pList = document.getElementById('admin-participants-list');
      pList.innerHTML = state.config.participants.map(p => `
        <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center gap-2.5">
          <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background-color:${p.color}"></span>
          <div class="flex-1 min-w-0">
            <span class="block text-[10px] font-bold uppercase text-slate-400">Pretemp: ${getPreseasonCompletedCount(p.preds)}/17 · ${getPredictedTotalPoints(p.preds)} pts</span>
            <input type="text" data-pid="${p.id}" data-field="name" value="${escapeHtml(p.name)}" maxlength="20"
              class="admin-p-input w-full mt-0.5 px-2.5 py-1 rounded-lg bg-white border border-slate-300 text-xs font-bold text-slate-900" />
          </div>
          <div class="w-20">
            <span class="block text-[10px] font-bold uppercase text-slate-400 text-center">PIN</span>
            <input type="text" data-pid="${p.id}" data-field="pin" value="${escapeHtml(p.pin)}" maxlength="4" inputmode="numeric"
              class="admin-p-input w-full mt-0.5 px-2 py-1 rounded-lg bg-white border border-slate-300 text-xs font-black text-center text-pumas-navy tracking-widest" />
          </div>
        </div>
      `).join('');

      pList.querySelectorAll('.admin-p-input').forEach(inp => {
        inp.addEventListener('change', async (e) => {
          const pid = e.target.dataset.pid;
          const field = e.target.dataset.field;
          const val = e.target.value.trim();
          const target = state.config.participants.find(x => x.id === pid);
          if (!target || !val) { renderAdminPanel(); return; }
          target[field] = val;
          const ok = await saveConfigToCloud();
          if (ok) showToast(`Actualizado (${target.name}).`);
        });
      });

      const mBody = document.getElementById('admin-matches-body');
      mBody.innerHTML = MATCHES.map(m => {
        const status = getMatchStatus(m.id);
        const real = state.matchesData.realScores[m.id];
        const isClosed = Boolean(state.matchesData.closedMatches[m.id]);

        const badge = status === 'finished'
          ? '<span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800 font-bold">Finalizada</span>'
          : isClosed
            ? '<span class="px-2 py-0.5 rounded-full bg-amber-100 text-amber-800 font-bold">Cerrada 🔒</span>'
            : '<span class="px-2 py-0.5 rounded-full bg-blue-100 text-blue-800 font-bold">Abierta</span>';

        return `
          <tr class="hover:bg-slate-50">
            <td class="py-2.5 px-4">
              <span class="font-black text-pumas-navy">${m.jornada}</span> · <span class="font-bold text-slate-800">${escapeHtml(m.rival)}</span>
              <span class="block text-[10px] text-slate-400">${m.date} · ${m.condition}</span>
            </td>
            <td class="py-2.5 px-3 text-center">${badge}</td>
            <td class="py-2.5 px-3 text-center">
              <button type="button" data-mid="${m.id}" class="btn-row-toggle-close px-2.5 py-1 rounded-lg text-[11px] font-bold border transition ${
                isClosed ? 'bg-blue-50 text-blue-700 border-blue-200 hover:bg-blue-100' : 'bg-amber-50 text-amber-800 border-amber-200 hover:bg-amber-100'
              }">${isClosed ? '🔓 Abrir' : '🔒 Cerrar'}</button>
            </td>
            <td class="py-2.5 px-4">
              <div class="flex items-center justify-center gap-1.5">
                <input type="number" min="0" max="20" id="row-p-${m.id}" value="${status === 'finished' ? real.pumas : ''}" placeholder="P"
                  class="w-11 h-8 text-center font-black rounded-lg border border-slate-300 text-pumas-navy" />
                <span class="font-bold text-slate-400">-</span>
                <input type="number" min="0" max="20" id="row-r-${m.id}" value="${status === 'finished' ? real.rival : ''}" placeholder="R"
                  class="w-11 h-8 text-center font-black rounded-lg border border-slate-300 text-slate-800" />
                <button type="button" data-mid="${m.id}" class="btn-row-save-real px-2.5 h-8 rounded-lg bg-pumas-navy hover:bg-pumas-dark text-white font-bold text-[11px]">OK</button>
              </div>
            </td>
          </tr>
        `;
      }).join('');

      mBody.querySelectorAll('.btn-row-toggle-close').forEach(btn => {
        btn.addEventListener('click', async () => {
          const mid = Number(btn.dataset.mid);
          state.matchesData.closedMatches[mid] = !state.matchesData.closedMatches[mid];
          const ok = await saveMatchesToCloud();
          if (ok) showToast(`Jornada ${mid} ${state.matchesData.closedMatches[mid] ? 'cerrada' : 'abierta'}.`);
        });
      });

      mBody.querySelectorAll('.btn-row-save-real').forEach(btn => {
        btn.addEventListener('click', async () => {
          const mid = Number(btn.dataset.mid);
          const pv = document.getElementById(`row-p-${mid}`).value;
          const rv = document.getElementById(`row-r-${mid}`).value;
          if (pv === '' || rv === '') {
            delete state.matchesData.realScores[mid];
          } else {
            state.matchesData.realScores[mid] = { pumas: parseInt(pv, 10), rival: parseInt(rv, 10) };
            state.matchesData.closedMatches[mid] = true;
          }
          const ok = await saveMatchesToCloud();
          if (ok) showToast(`Marcador oficial de J${mid} actualizado.`);
        });
      });
    }

    function renderAll() {
      renderHeaderSession();
      renderTabs();
      if (state.activeTab === 'dashboard') renderDashboard();
      if (state.activeTab === 'pretemporada') renderPretemporada();
      if (state.activeTab === 'jornadas') renderJornadas();
      if (state.activeTab === 'concachampions') renderConcachampions();
      if (state.activeTab === 'matriz') renderMatrix();
      if (state.activeTab === 'admin') renderAdminPanel();
    }

    // ==========================================
    // 7. MODAL DE SESIÓN Y EVENTOS GLOBALES
    // ==========================================
    let selectedModalRole = 'player';

    function openAuthModal(defaultRole = 'player') {
      selectedModalRole = defaultRole;
      const modal = document.getElementById('auth-modal');
      const select = document.getElementById('login-player-select');
      select.innerHTML = state.config.participants.map(p => `<option value="${p.id}">${escapeHtml(p.name)}</option>`).join('');
      document.getElementById('login-player-pin').value = '';
      document.getElementById('login-admin-pin').value = '';
      document.getElementById('login-player-error').classList.add('hidden');
      document.getElementById('login-admin-error').classList.add('hidden');
      updateAuthModalTabs();
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeAuthModal() {
      const modal = document.getElementById('auth-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function updateAuthModalTabs() {
      document.querySelectorAll('.role-tab').forEach(t => {
        const active = t.dataset.role === selectedModalRole;
        t.className = active
          ? 'role-tab py-2 rounded-lg text-xs font-extrabold bg-pumas-navy text-white shadow-sm transition'
          : 'role-tab py-2 rounded-lg text-xs font-bold text-slate-600 hover:bg-white transition';
      });
      document.querySelectorAll('.role-panel').forEach(p => {
        p.classList.toggle('hidden', p.id !== `role-panel-${selectedModalRole}`);
      });
    }

    function openConcaForm(editMatch = null) {
      const box = document.getElementById('conca-form-box');
      const title = document.getElementById('conca-form-title');
      document.getElementById('conca-edit-id').value = editMatch ? editMatch.id : '';
      document.getElementById('conca-new-round').value = editMatch ? editMatch.round : '';
      document.getElementById('conca-new-rival').value = editMatch ? editMatch.rival : '';
      document.getElementById('conca-new-date').value = editMatch ? editMatch.date : '';
      document.getElementById('conca-new-time').value = editMatch ? editMatch.time : '';
      document.getElementById('conca-new-stadium').value = editMatch ? (editMatch.stadium || '') : '';
      document.getElementById('conca-new-cond').value = editMatch ? (editMatch.condition || 'Local') : 'Local';
      title.textContent = editMatch ? `Editando: ${editMatch.round}` : 'Nuevo Partido de Concachampions';
      box.classList.remove('hidden');
    }

    function initEvents() {
      // Cerrar banner de error
      document.getElementById('btn-close-cloud-error').addEventListener('click', hideCloudErrorBanner);

      // Pestañas principales
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.activeTab = btn.dataset.tab;
          renderAll();
        });
      });

      // Filtro de Tabla General (Liga MX / Concachampions / Combinada)
      document.querySelectorAll('.dash-filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.dashboardFilter = btn.dataset.filter;
          renderDashboard();
        });
      });

      // Toggle Bono +6 desde Dashboard
      document.getElementById('dashboard-toggle-bonus').addEventListener('change', async (e) => {
        state.config.applyBonus = e.target.checked;
        if (state.session.role === 'admin') {
          await saveConfigToCloud();
        } else {
          renderDashboard();
        }
      });

      // Triggers del modal de sesión
      document.getElementById('btn-open-auth').addEventListener('click', () => openAuthModal('player'));
      document.getElementById('btn-preseason-login').addEventListener('click', () => openAuthModal('player'));
      document.getElementById('btn-banner-login').addEventListener('click', () => openAuthModal('player'));
      document.getElementById('btn-conca-banner-login').addEventListener('click', () => openAuthModal('player'));
      document.getElementById('btn-open-admin-login').addEventListener('click', () => openAuthModal('admin'));
      document.getElementById('auth-modal-close').addEventListener('click', closeAuthModal);

      document.querySelectorAll('.role-tab').forEach(tab => {
        tab.addEventListener('click', () => {
          selectedModalRole = tab.dataset.role;
          updateAuthModalTabs();
        });
      });

      // Login Visitante
      document.getElementById('btn-login-guest').addEventListener('click', () => {
        state.session = { role: 'guest', playerId: null };
        closeAuthModal();
        renderAll();
        showToast('Modo Visitante activado.', 'info');
      });

      // Login Jugador
      document.getElementById('btn-login-player').addEventListener('click', () => {
        const pid = document.getElementById('login-player-select').value;
        const pin = document.getElementById('login-player-pin').value.trim();
        const err = document.getElementById('login-player-error');
        const player = state.config.participants.find(x => x.id === pid);

        if (!player || player.pin !== pin) {
          err.textContent = 'PIN incorrecto. Verifica tu PIN de 4 dígitos.';
          err.classList.remove('hidden');
          return;
        }
        state.session = { role: 'player', playerId: player.id };
        closeAuthModal();
        renderAll();
        showToast(`¡Bienvenido, ${player.name}!`);
      });

      // Login Admin
      document.getElementById('btn-login-admin').addEventListener('click', () => {
        const pin = document.getElementById('login-admin-pin').value.trim();
        const err = document.getElementById('login-admin-error');
        if (pin !== state.config.adminPin) {
          err.textContent = 'PIN de Administrador incorrecto.';
          err.classList.remove('hidden');
          return;
        }
        state.session = { role: 'admin', playerId: null };
        closeAuthModal();
        renderAll();
        showToast('Sesión de Administrador iniciada.');
      });

      // Copiar tabla para WhatsApp según el filtro activo
      document.getElementById('btn-copy-whatsapp').addEventListener('click', () => {
        let text = '';
        if (state.dashboardFilter === 'liga') {
          const a = computeAnalytics();
          text = `🐾 *QUINIELA PUMAS — CLAUSURA 2027* 🐾\n📊 Jornadas: ${a.playedCount}/17 | Pumas: ${a.pumasRealPts} pts\n\n`;
          a.rows.forEach((r, idx) => {
            const medal = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : `${idx + 1}.`;
            text += `${medal} *${r.participant.name}* — *${r.totalPts} pts* (🎯${r.exactCount} | ✅${r.outcomeCount}${r.bonusPts > 0 ? ' | +6 Bono' : ''})\n`;
          });
        } else if (state.dashboardFilter === 'conca') {
          const ca = computeConcaAnalytics();
          text = `🌎 *QUINIELA PUMAS — CONCACHAMPIONS 2027* 🌎\n📊 Partidos: ${ca.playedCount}/${ca.totalMatches}\n\n`;
          ca.rows.forEach((r, idx) => {
            const medal = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : `${idx + 1}.`;
            text += `${medal} *${r.participant.name}* — *${r.totalPts} pts* (🎯${r.exactCount} | ✅${r.outcomeCount})\n`;
          });
        } else {
          const comb = computeCombinedAnalytics();
          text = `🏆 *QUINIELA PUMAS 2027 — TABLA COMBINADA* 🏆\n(Liga MX + Concachampions)\n\n`;
          comb.rows.forEach((r, idx) => {
            const medal = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : `${idx + 1}.`;
            text += `${medal} *${r.participant.name}* — *${r.totalPts} pts* (🇲🇽${r.ligaPts} + 🌎${r.concaPts})\n`;
          });
        }
        copyTextToClipboard(text, 'Tabla copiada para WhatsApp.');
      });

      // Pretemporada: selector admin y bloqueo rápido
      document.getElementById('preseason-admin-player-select').addEventListener('change', (e) => {
        state.adminPreseasonPlayerId = e.target.value;
        renderPretemporada();
      });

      document.getElementById('btn-preseason-admin-lock').addEventListener('click', async () => {
        state.config.preseasonLocked = !state.config.preseasonLocked;
        const ok = await saveConfigToCloud();
        if (ok) showToast(state.config.preseasonLocked ? 'Pretemporada bloqueada 🔒' : 'Pretemporada abierta 🔓');
      });

      // Jornadas Liga MX: controles Admin en cabecera
      document.getElementById('btn-admin-save-real').addEventListener('click', async () => {
        const pv = document.getElementById('admin-real-pumas').value;
        const rv = document.getElementById('admin-real-rival').value;
        if (pv === '' || rv === '') { showToast('Ingresa ambos marcadores.', 'error'); return; }
        state.matchesData.realScores[state.selectedMatchId] = { pumas: parseInt(pv, 10), rival: parseInt(rv, 10) };
        state.matchesData.closedMatches[state.selectedMatchId] = true;
        const ok = await saveMatchesToCloud();
        if (ok) showToast(`Marcador oficial de J${state.selectedMatchId} guardado.`);
      });

      document.getElementById('btn-admin-clear-real').addEventListener('click', async () => {
        delete state.matchesData.realScores[state.selectedMatchId];
        const ok = await saveMatchesToCloud();
        if (ok) showToast(`Marcador oficial de J${state.selectedMatchId} borrado.`, 'info');
      });

      document.getElementById('btn-admin-toggle-close').addEventListener('click', async () => {
        const mid = state.selectedMatchId;
        state.matchesData.closedMatches[mid] = !state.matchesData.closedMatches[mid];
        const ok = await saveMatchesToCloud();
        if (ok) showToast(`Jornada ${mid} ${state.matchesData.closedMatches[mid] ? 'cerrada' : 'abierta'}.`);
      });

      // ---- Concachampions: Controles Admin (100% en la nube sin tocar GitHub) ----
      document.getElementById('btn-conca-toggle-add').addEventListener('click', () => {
        openConcaForm(null);
      });

      document.getElementById('btn-conca-cancel-form').addEventListener('click', () => {
        document.getElementById('conca-form-box').classList.add('hidden');
      });

      // Botón rápido: Agregar Octavos de Final (Ida y Vuelta vs Toluca) con un clic
      document.getElementById('btn-conca-quick-octavos').addEventListener('click', async () => {
        const ts = Date.now();
        const ida = { id: `c_${ts}_1`, round: 'Octavos · Ida', date: 'Mar 11 Mar', time: 'Por definir', condition: 'Local', stadium: 'E.O.U.', rival: 'Toluca' };
        const vuelta = { id: `c_${ts}_2`, round: 'Octavos · Vuelta', date: 'Mar 18 Mar', time: 'Por definir', condition: 'Visita', stadium: 'Nemesio Diez', rival: 'Toluca' };
        state.conca.matches.push(ida, vuelta);
        state.selectedConcaMatchId = ida.id;
        const ok = await saveConcaToCloud();
        if (ok) showToast('¡Octavos vs Toluca (Ida y Vuelta) agregados! Puedes editar fecha/hora con ✏️.');
      });

      // Guardar partido nuevo o editado de Concachampions
      document.getElementById('btn-conca-save-form').addEventListener('click', async () => {
        const editId = document.getElementById('conca-edit-id').value;
        const round = document.getElementById('conca-new-round').value.trim();
        const rival = document.getElementById('conca-new-rival').value.trim();
        const date = document.getElementById('conca-new-date').value.trim() || 'Por definir';
        const time = document.getElementById('conca-new-time').value.trim() || 'Por definir';
        const cond = document.getElementById('conca-new-cond').value;
        const stadium = document.getElementById('conca-new-stadium').value.trim() || (cond === 'Local' ? 'E.O.U.' : 'Visitante');

        if (!round || !rival) {
          showToast('Escribe al menos la Ronda y el Rival.', 'error');
          return;
        }

        if (editId) {
          const idx = state.conca.matches.findIndex(m => m.id === editId);
          if (idx !== -1) {
            state.conca.matches[idx] = { ...state.conca.matches[idx], round, rival, date, time, condition: cond, stadium };
          }
        } else {
          const newId = 'c_' + Date.now();
          state.conca.matches.push({ id: newId, round, rival, date, time, condition: cond, stadium });
          state.selectedConcaMatchId = newId;
        }

        document.getElementById('conca-form-box').classList.add('hidden');
        const ok = await saveConcaToCloud();
        if (ok) showToast(editId ? 'Partido actualizado en la nube.' : 'Nuevo partido agregado en la nube.');
      });

      // Editar partido seleccionado de Concachampions
      document.getElementById('btn-conca-edit-current').addEventListener('click', () => {
        const match = state.conca.matches.find(m => m.id === state.selectedConcaMatchId);
        if (match) openConcaForm(match);
      });

      // Eliminar partido seleccionado de Concachampions
      document.getElementById('btn-conca-delete-current').addEventListener('click', () => {
        if (state.conca.matches.length <= 1) {
          showToast('Debe quedar al menos 1 partido en Concachampions.', 'error');
          return;
        }
        const match = state.conca.matches.find(m => m.id === state.selectedConcaMatchId);
        if (!match) return;
        showConfirmModal(
          `Eliminar ${match.round}`,
          `¿Seguro que deseas eliminar "${match.round} vs ${match.rival}" y sus pronósticos asociados?`,
          async () => {
            state.conca.matches = state.conca.matches.filter(m => m.id !== match.id);
            delete state.conca.realScores[match.id];
            delete state.conca.closedMatches[match.id];
            state.selectedConcaMatchId = state.conca.matches[0].id;
            const ok = await saveConcaToCloud();
            if (ok) showToast('Partido eliminado.', 'info');
          }
        );
      });

      // Marcador oficial y cierre de Concachampions
      document.getElementById('btn-conca-save-real').addEventListener('click', async () => {
        const pv = document.getElementById('conca-admin-real-pumas').value;
        const rv = document.getElementById('conca-admin-real-rival').value;
        if (pv === '' || rv === '') { showToast('Ingresa ambos marcadores.', 'error'); return; }
        state.conca.realScores[state.selectedConcaMatchId] = { pumas: parseInt(pv, 10), rival: parseInt(rv, 10) };
        state.conca.closedMatches[state.selectedConcaMatchId] = true;
        const ok = await saveConcaToCloud();
        if (ok) showToast('Marcador oficial de Concachampions guardado.');
      });

      document.getElementById('btn-conca-clear-real').addEventListener('click', async () => {
        delete state.conca.realScores[state.selectedConcaMatchId];
        const ok = await saveConcaToCloud();
        if (ok) showToast('Marcador oficial borrado.', 'info');
      });

      document.getElementById('btn-conca-toggle-close').addEventListener('click', async () => {
        const mid = state.selectedConcaMatchId;
        state.conca.closedMatches[mid] = !state.conca.closedMatches[mid];
        const ok = await saveConcaToCloud();
        if (ok) showToast(state.conca.closedMatches[mid] ? 'Partido cerrado 🔒' : 'Partido abierto 🔓');
      });

      // ---- Panel Admin Global ----
      document.getElementById('admin-toggle-lock-preseason').addEventListener('change', async (e) => {
        state.config.preseasonLocked = e.target.checked;
        const ok = await saveConfigToCloud();
        if (ok) showToast(state.config.preseasonLocked ? 'Pretemporada bloqueada 🔒' : 'Pretemporada abierta 🔓');
      });

      document.getElementById('admin-toggle-hide').addEventListener('change', async (e) => {
        state.config.hideOpenPredictions = e.target.checked;
        const ok = await saveConfigToCloud();
        if (ok) showToast('Sistema Anti-Copia actualizado.');
      });

      document.getElementById('admin-toggle-bonus').addEventListener('change', async (e) => {
        state.config.applyBonus = e.target.checked;
        const ok = await saveConfigToCloud();
        if (ok) showToast('Configuración de Bono +6 actualizada.');
      });

      document.getElementById('btn-save-admin-pin').addEventListener('click', async () => {
        const newPin = document.getElementById('admin-pin-input').value.trim();
        if (newPin.length < 4) { showToast('El PIN debe tener al menos 4 dígitos.', 'error'); return; }
        state.config.adminPin = newPin;
        const ok = await saveConfigToCloud();
        if (ok) showToast('PIN de Administrador actualizado.');
      });

      document.getElementById('btn-copy-pins').addEventListener('click', () => {
        let text = `🔐 *ACCESOS QUINIELA PUMAS CLAUSURA 2027*\n\n`;
        state.config.participants.forEach(p => {
          text += `• *${p.name}*: PIN ${p.pin}\n`;
        });
        copyTextToClipboard(text, 'Lista de PINs copiada para WhatsApp.');
      });

      document.getElementById('btn-admin-export').addEventListener('click', () => {
        const payload = JSON.stringify({ config: state.config, matchesData: state.matchesData, predictions: state.predictions, conca: state.conca }, null, 2);
        const blob = new Blob([payload], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'respaldo_quiniela_pumas_2027.json';
        a.click();
        URL.revokeObjectURL(url);
        showToast('Respaldo JSON descargado.');
      });

      document.getElementById('btn-admin-demo').addEventListener('click', async () => {
        const demoOutcomes = ['V', 'E', 'V', 'V', 'E', 'D', 'V', 'V', 'E', 'D', 'V', 'E', 'V', 'V', 'D', 'E', 'D'];
        state.config.participants.forEach((p, idx) => {
          if (getPreseasonCompletedCount(p.preds) === 0) {
            p.preds = demoOutcomes.map((o, i) => (i + idx) % 5 === 0 ? 'E' : o);
          }
        });
        state.matchesData.realScores[1] = { pumas: 2, rival: 1 };
        state.matchesData.realScores[2] = { pumas: 1, rival: 1 };
        state.matchesData.realScores[3] = { pumas: 2, rival: 0 };
        state.matchesData.closedMatches[1] = true;
        state.matchesData.closedMatches[2] = true;
        state.matchesData.closedMatches[3] = true;

        await saveConfigToCloud();
        await saveMatchesToCloud();
        showToast('Datos de prueba cargados (J1–J3).');
      });

      document.getElementById('btn-admin-reset').addEventListener('click', () => {
        showConfirmModal(
          'Reiniciar resultados y pronósticos',
          'Se borrarán todos los marcadores oficiales, cierres y pronósticos de Liga MX (los nombres, PINs y pretemporada se conservan).',
          async () => {
            state.matchesData = { realScores: {}, closedMatches: {} };
            state.predictions = {};
            await saveMatchesToCloud();
            if (db && cloudReady) {
              try { await setDoc(getPredictionsDocRef(), {}); } catch (e) { console.error(e); }
            }
            showToast('Resultados y pronósticos reiniciados.', 'info');
          }
        );
      });
    }

    // Bootstrap inmediato: la interfaz responde desde el primer instante
    window.addEventListener('DOMContentLoaded', () => {
      initEvents();
      renderAll();
      initFirebase();
    });
  </script>
</body>
</html>
