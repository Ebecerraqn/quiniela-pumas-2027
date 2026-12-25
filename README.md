<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Quiniela Pumas" />
  <meta name="theme-color" content="#002B5C" />
  <link rel="apple-touch-icon" href="https://a.espncdn.com/i/teamlogos/soccer/500/233.png" />
  <link rel="icon" type="image/png" href="https://a.espncdn.com/i/teamlogos/soccer/500/233.png" />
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
              dark: '#001A38',
              gold: '#B58B3B',
              goldLight: '#D8B15B',
              goldSoft: '#FBF6E6',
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

  <!-- Custom Confirmation Modal (never uses alert/confirm) -->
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

  <!-- Modal Agregar / Editar Partido Concachampions -->
  <div id="conca-match-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full overflow-hidden border border-slate-200">
      <div class="bg-gradient-to-r from-pumas-dark to-pumas-navy p-5 text-white flex items-center justify-between border-b-2 border-pumas-gold">
        <div>
          <h3 id="conca-modal-title" class="text-lg font-extrabold">Agregar Partido Concachampions</h3>
          <p class="text-xs text-slate-300">Se guarda en la nube sin tocar código</p>
        </div>
        <button id="conca-modal-close" type="button" class="p-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white transition" aria-label="Cerrar">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div class="p-5 space-y-3">
        <input type="hidden" id="conca-edit-id" value="" />
        <div>
          <label class="block text-xs font-bold uppercase text-slate-500 mb-1">Ronda</label>
          <input id="conca-inp-round" type="text" placeholder="Ej. Octavos · Ida" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
        </div>
        <div>
          <label class="block text-xs font-bold uppercase text-slate-500 mb-1">Rival</label>
          <input id="conca-inp-rival" type="text" placeholder="Ej. Toluca" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-500 mb-1">Fecha</label>
            <input id="conca-inp-date" type="text" placeholder="Ej. Mar 10 Mar" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-500 mb-1">Hora</label>
            <input id="conca-inp-time" type="text" placeholder="Ej. 20:00 H" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-500 mb-1">Condición Pumas</label>
            <select id="conca-inp-cond" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-900 bg-white focus:outline-none focus:ring-2 focus:ring-pumas-gold">
              <option value="Local">Local</option>
              <option value="Visita">Visita</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-500 mb-1">Estadio</label>
            <input id="conca-inp-stadium" type="text" placeholder="Ej. E.O.U." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
          </div>
        </div>
        <div>
          <label for="conca-inp-kickoff" class="block text-xs font-bold uppercase text-slate-500 mb-1">Cierre automático (opcional)</label>
          <input id="conca-inp-kickoff" type="datetime-local" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-900 focus:outline-none focus:ring-2 focus:ring-pumas-gold" />
        </div>
        <div class="pt-2 flex justify-end gap-2">
          <button id="conca-modal-cancel" type="button" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition">Cancelar</button>
          <button id="conca-modal-save" type="button" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-pumas-navy hover:bg-pumas-dark text-white transition">💾 Guardar Partido</button>
        </div>
      </div>
    </div>
  </div>

  <!-- Session / Login Modal -->
  <div id="auth-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full overflow-hidden border border-slate-200">
      <div class="bg-gradient-to-r from-pumas-dark to-pumas-navy p-5 text-white flex items-center justify-between border-b-2 border-pumas-gold">
        <div>
          <h3 class="text-lg font-extrabold">Cambiar de Sesión</h3>
          <p class="text-xs text-slate-300">Identifícate para cargar tus pronósticos o administrar</p>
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
            <select id="login-player-select" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-pumas-gold"></select>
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
            <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-white/10 border border-pumas-gold/60 flex items-center justify-center shrink-0 overflow-hidden p-1 shadow-inner">
              <img src="https://a.espncdn.com/i/teamlogos/soccer/500/233.png" alt="Escudo Pumas UNAM"
                class="w-full h-full object-contain"
                onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://commons.wikimedia.org/wiki/Special:FilePath/Pumas_logo.svg';}else{this.style.display='none';this.nextElementSibling.style.display='block';}" />
              <svg style="display:none" class="w-6 h-6 text-pumas-goldLight" viewBox="0 0 64 64" fill="currentColor" aria-hidden="true">
                <path d="M12 10c-3 0-6 3-6 7 0 6 4 12 6 16 2 5 1 11 5 16 4 5 10 7 15 7s11-2 15-7c4-5 3-11 5-16 2-4 6-10 6-16 0-4-3-7-6-7-4 0-7 3-10 5-3-1-6-2-10-2s-7 1-10 2c-3-2-6-5-10-5zm9 17a4 4 0 110 8 4 4 0 010-8zm22 0a4 4 0 110 8 4 4 0 010-8zm-11 10c4 0 7 2 7 5 0 2-2 4-4 4h-6c-2 0-4-2-4-4 0-3 3-5 7-5z"/>
              </svg>
            </div>
            <div class="min-w-0">
              <div class="flex items-center gap-2">
                <h1 class="text-base sm:text-xl font-extrabold tracking-tight text-white truncate">Quiniela Pumas</h1>
                <span class="hidden md:inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-bold bg-pumas-gold/20 text-pumas-goldLight border border-pumas-gold/40">
                  Clausura 2027
                </span>
              </div>
              <div class="flex items-center gap-2 text-[11px] text-slate-300">
                <span id="conn-dot" class="w-2 h-2 rounded-full bg-amber-400 animate-pulse inline-block"></span>
                <span id="conn-text">Conectando en tiempo real...</span>
              </div>
            </div>
          </div>

          <button id="btn-open-auth" type="button" class="flex items-center gap-2 px-3 py-2 rounded-xl bg-white/10 hover:bg-white/20 border border-pumas-gold/50 transition text-left shrink-0">
            <span id="session-icon" class="text-base">👀</span>
            <div class="leading-tight">
              <span id="session-label" class="block text-xs font-extrabold text-white">Visitante</span>
              <span class="block text-[10px] text-pumas-goldLight font-semibold">Entrar / Cambiar ▾</span>
            </div>
          </button>
        </div>

        <!-- Row 2: Navigation Tabs -->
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
          <button type="button" data-tab="admin" class="tab-btn hidden flex-1 sm:flex-none px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition whitespace-nowrap">
            🛡️ Admin
          </button>
        </nav>
      </div>
    </div>
  </header>

  <!-- Cloud Error Banner -->
  <div id="cloud-error-banner" class="hidden bg-red-50 border-b border-red-200 px-4 py-2.5">
    <div class="max-w-7xl mx-auto flex items-center justify-between gap-3 text-xs text-red-800">
      <div class="flex items-center gap-2">
        <span class="font-black">⚠️ Aviso de nube:</span>
        <span id="cloud-error-text">No se pudo conectar con Firebase.</span>
      </div>
      <button id="btn-close-cloud-error" type="button" class="px-2 py-1 rounded-lg bg-red-100 hover:bg-red-200 font-bold text-red-900 shrink-0">Cerrar</button>
    </div>
  </div>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-5">

    <!-- ==================== TAB 1: TABLA GENERAL ==================== -->
    <section id="tab-dashboard" class="tab-panel space-y-5">
      <!-- Tournament Filter -->
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div class="inline-flex bg-white p-1 rounded-xl shadow-sm border border-slate-200 gap-1">
          <button type="button" data-filter="liga" class="dash-filter-btn px-3.5 py-2 rounded-lg text-xs font-extrabold transition">🇲🇽 Liga MX</button>
          <button type="button" data-filter="conca" class="dash-filter-btn px-3.5 py-2 rounded-lg text-xs font-extrabold transition">🌎 Concachampions</button>
          <button type="button" data-filter="combinada" class="dash-filter-btn px-3.5 py-2 rounded-lg text-xs font-extrabold transition">🏆 Combinada</button>
        </div>
        <button id="btn-copy-whatsapp" type="button" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs sm:text-sm transition shadow-sm active:scale-95">
          <span>📋 Copiar para WhatsApp</span>
        </button>
      </div>

      <!-- KPI Cards -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
          <p id="kpi-played-label" class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Jornadas Jugadas</p>
          <div class="mt-1.5 flex items-baseline gap-1.5">
            <span id="kpi-played" class="text-2xl sm:text-3xl font-black text-pumas-navy">0</span>
            <span id="kpi-played-total" class="text-xs font-bold text-slate-400">/ 17</span>
          </div>
          <p id="kpi-pumas-record" class="mt-1.5 text-xs font-medium text-slate-600">0V · 0E · 0D</p>
        </div>

        <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
          <p id="kpi-pumas-pts-label" class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Pts Reales Pumas</p>
          <div class="mt-1.5 flex items-baseline gap-1.5">
            <span id="kpi-pumas-pts" class="text-2xl sm:text-3xl font-black text-pumas-gold">0</span>
            <span class="text-xs font-bold text-slate-400">pts</span>
          </div>
          <p id="kpi-bonus-summary" class="mt-1.5 text-xs font-medium text-emerald-700 truncate">Bono +6: Sin iniciar</p>
        </div>

        <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
          <p class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Líder Quiniela</p>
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
        <div class="p-4 sm:p-5 border-b border-slate-200">
          <h2 id="leaderboard-title" class="text-lg font-extrabold text-pumas-navy">Tabla General — Liga MX Clausura 2027</h2>
          <p id="leaderboard-subtitle" class="text-xs text-slate-500 mt-0.5">
            Exacto = 3 pts (exclusivos) · Solo Resultado = 1 pt · Bono +6 pts al más cercano a puntos reales de Pumas
          </p>
        </div>

        <div class="overflow-x-auto custom-scroll">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr id="leaderboard-head-row" class="bg-slate-50 text-[11px] font-bold uppercase tracking-wider text-slate-500 border-b border-slate-200"></tr>
            </thead>
            <tbody id="leaderboard-body" class="divide-y divide-slate-100 text-sm"></tbody>
          </table>
        </div>
      </div>

      <!-- Evolution Chart Card -->
      <div id="evolution-chart-card" class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-4 sm:p-5">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-1 mb-4">
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-pumas-navy">Evolución Acumulada por Jornada (Liga MX)</h2>
            <p class="text-xs text-slate-500">Puntos acumulados de partidos (J1–J17)</p>
          </div>
          <span class="text-[11px] text-slate-400">Toca un nombre para filtrar</span>
        </div>
        <div class="relative w-full h-64 sm:h-80">
          <canvas id="evolution-chart"></canvas>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: PRETEMPORADA ==================== -->
    <section id="tab-pretemporada" class="tab-panel hidden space-y-5">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-4 sm:p-5 space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <h2 class="text-lg font-extrabold text-pumas-navy">Predicciones de Pretemporada (J1–J17)</h2>
              <span id="preseason-lock-badge" class="inline-flex items-center px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800">🔓 Abierta</span>
            </div>
            <p class="text-xs text-slate-500 mt-1">Elige si Pumas Gana (3 pts), Empata (1 pt) o Pierde (0 pts) en cada jornada. Se guarda automáticamente al tocar cada botón.</p>
          </div>

          <div id="preseason-admin-controls" class="hidden flex flex-wrap items-center gap-2">
            <select id="preseason-admin-player" class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-bold text-slate-900"></select>
            <button id="btn-preseason-toggle-lock" type="button" class="px-3.5 py-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-extrabold text-xs transition">
              🔒 Bloquear Pretemporada
            </button>
          </div>
        </div>

        <!-- Guest Prompt -->
        <div id="preseason-guest-box" class="hidden bg-pumas-goldSoft border border-pumas-gold/50 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <span class="text-2xl">📋</span>
            <div>
              <p class="text-sm font-extrabold text-pumas-navy">Inicia sesión para llenar tu Pretemporada</p>
              <p class="text-xs text-slate-600">Elige tu nombre e ingresa tu PIN de 4 dígitos para capturar tus 17 resultados.</p>
            </div>
          </div>
          <button id="btn-preseason-login" type="button" class="px-4 py-2 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-bold text-xs shrink-0 transition">
            Iniciar Sesión
          </button>
        </div>

        <!-- Active Player Summary -->
        <div id="preseason-summary-bar" class="hidden bg-slate-50 border border-slate-200 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <p class="text-xs font-bold uppercase text-slate-500">Capturando para</p>
            <p id="preseason-player-name" class="text-base font-black text-pumas-navy">—</p>
          </div>
          <div class="flex items-center gap-4">
            <div class="text-center">
              <span class="block text-[10px] font-bold uppercase text-slate-500">Progreso</span>
              <span id="preseason-progress" class="text-base font-black text-slate-900">0 / 17</span>
            </div>
            <div class="text-center bg-pumas-navy text-white px-3.5 py-1.5 rounded-xl">
              <span class="block text-[10px] font-bold uppercase text-pumas-goldLight">Pts Pumas</span>
              <span id="preseason-pts" class="text-base font-black">0</span>
            </div>
          </div>
        </div>

        <!-- 17 Match Cards -->
        <div id="preseason-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3"></div>
      </div>
    </section>

    <!-- ==================== TAB 3: JORNADAS LIGA MX ==================== -->
    <section id="tab-jornadas" class="tab-panel hidden space-y-5">
      <!-- Horizontal Match Selector -->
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
      <div class="bg-gradient-to-br from-pumas-dark via-pumas-navy to-[#003A7A] text-white rounded-2xl shadow-lg p-5 border border-pumas-gold/40">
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
            <span class="text-[10px] font-bold uppercase tracking-wider text-pumas-goldLight">Marcador Oficial</span>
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

      <!-- Indicador de quién falta -->
      <div id="jornadas-missing-bar" class="hidden rounded-2xl px-4 py-3 border flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs"></div>

      <!-- 8 Participants Cards -->
      <div id="participants-match-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- ==================== TAB 4: CONCACHAMPIONS 2027 ==================== -->
    <section id="tab-concachampions" class="tab-panel hidden space-y-5">
      <!-- Admin Toolbar Concachampions -->
      <div id="conca-admin-toolbar" class="hidden bg-white rounded-2xl shadow-sm border border-pumas-gold/50 p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h3 class="text-sm font-extrabold text-pumas-navy">🛡️ Gestión de Partidos Concachampions</h3>
          <p class="text-xs text-slate-500">Agrega nuevas rondas conforme avance Pumas sin volver a tocar GitHub.</p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button id="btn-conca-add-octavos" type="button" class="px-3.5 py-2 rounded-xl bg-pumas-gold hover:bg-pumas-goldLight text-pumas-dark font-extrabold text-xs transition">
            ⚡ + Octavos (Ida y Vuelta)
          </button>
          <button id="btn-conca-add-manual" type="button" class="px-3.5 py-2 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-bold text-xs transition">
            + Agregar Partido Manual
          </button>
        </div>
      </div>

      <!-- Selector horizontal Concachampions -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-3.5 sm:p-4">
        <div class="flex items-center justify-between mb-2.5">
          <h2 class="text-xs font-extrabold text-pumas-navy uppercase tracking-wider">🌎 Copa de Campeones Concacaf 2027</h2>
          <span class="text-[11px] font-semibold text-slate-500">3 pts Exacto · 1 pt Resultado (90')</span>
        </div>
        <div id="conca-match-selector" class="flex gap-2 overflow-x-auto pb-2 custom-scroll"></div>
      </div>

      <!-- Cabecera del partido Concachampions -->
      <div class="bg-gradient-to-br from-[#001A38] via-[#002B5C] to-[#0B4F6C] text-white rounded-2xl shadow-lg p-5 border border-pumas-gold/40">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <span id="conca-badge-round" class="px-2.5 py-0.5 rounded-lg bg-pumas-gold text-pumas-dark font-black text-xs">1ra Ronda · Ida</span>
              <span id="conca-badge-cond" class="px-2.5 py-0.5 rounded-lg bg-white/15 text-white font-semibold text-xs">VISITA</span>
              <span id="conca-status-pill" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-500/20 text-blue-200 border border-blue-400/40">Abierta</span>
            </div>
            <h3 id="conca-match-title" class="text-xl sm:text-2xl font-black mt-2 tracking-tight">Portmore United vs Pumas UNAM</h3>
            <p id="conca-match-meta" class="text-xs sm:text-sm text-pumas-goldLight mt-0.5">Jue 18 Feb · 17:00 H · Sabina Park</p>
            <div id="conca-match-edit-btns" class="hidden flex items-center gap-2 mt-3">
              <button id="btn-conca-edit-match" type="button" class="px-2.5 py-1 rounded-lg bg-white/15 hover:bg-white/25 text-white text-[11px] font-bold transition">✏️ Editar datos</button>
              <button id="btn-conca-delete-match" type="button" class="px-2.5 py-1 rounded-lg bg-red-500/30 hover:bg-red-500/50 text-red-100 text-[11px] font-bold transition">🗑️ Eliminar partido</button>
            </div>
          </div>

          <div class="bg-white/10 rounded-2xl p-3.5 border border-white/15 flex flex-col items-center gap-2 min-w-[230px]">
            <span class="text-[10px] font-bold uppercase tracking-wider text-pumas-goldLight">Marcador Oficial (90')</span>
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

      <!-- Aviso Visitante Concachampions -->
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

      <!-- Indicador de quién falta Concachampions -->
      <div id="conca-missing-bar" class="hidden rounded-2xl px-4 py-3 border flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs"></div>

      <!-- Tarjetas de los 8 Participantes Concachampions -->
      <div id="conca-participants-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- ==================== TAB 5: MATRIZ UNIFICADA ==================== -->
    <section id="tab-matriz" class="tab-panel hidden space-y-5">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
        <div class="p-4 sm:p-5 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div>
            <h2 class="text-lg font-extrabold text-pumas-navy">Matriz Completa — Clausura 2027 + Concachampions</h2>
            <p class="text-xs text-slate-500 mt-0.5">Predicción base (✓ Victoria, = Empate, ✕ Derrota), marcadores y puntos por partido.</p>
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
      <!-- Locked State -->
      <div id="admin-locked-view" class="bg-white rounded-2xl shadow-sm border border-slate-200 p-8 text-center max-w-md mx-auto my-8">
        <div class="w-14 h-14 rounded-2xl bg-pumas-navy/10 text-pumas-navy flex items-center justify-center mx-auto mb-4 text-3xl">🛡️</div>
        <h2 class="text-xl font-extrabold text-pumas-navy">Panel de Administrador</h2>
        <p class="text-sm text-slate-600 mt-1 mb-5">Ingresa con el PIN de Administrador para gestionar jornadas, marcadores oficiales, nombres y PINs.</p>
        <button id="btn-open-admin-login" type="button" class="w-full py-3 rounded-xl bg-pumas-navy hover:bg-pumas-dark text-white font-extrabold text-sm transition shadow-sm">
          Ingresar como Administrador
        </button>
      </div>

      <!-- Unlocked Admin Content -->
      <div id="admin-unlocked-view" class="hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Reglas y Seguridad -->
          <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-4">
            <h3 class="text-base font-extrabold text-pumas-navy">Reglas y Seguridad</h3>

            <label class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">
              <div>
                <span class="block text-xs font-bold text-slate-900">Bloquear Pretemporada</span>
                <span class="block text-[11px] text-slate-500">Impide editar las 17 predicciones base</span>
              </div>
              <input type="checkbox" id="admin-toggle-preseason" class="w-5 h-5 accent-pumas-navy rounded cursor-pointer" />
            </label>

            <label class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">
              <div>
                <span class="block text-xs font-bold text-slate-900">Ocultar pronósticos (Anti-Copia)</span>
                <span class="block text-[11px] text-slate-500">Muestra "? - ?" en partidos abiertos</span>
              </div>
              <input type="checkbox" id="admin-toggle-hide" class="w-5 h-5 accent-pumas-navy rounded cursor-pointer" />
            </label>

            <label class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">
              <div>
                <span class="block text-xs font-bold text-slate-900">Aplicar Bono +6 pts (Liga MX)</span>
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

          <!-- Participantes y PINs -->
          <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <h3 class="text-base font-extrabold text-pumas-navy">Participantes y PINs de Acceso</h3>
                <p class="text-xs text-slate-500">Edita nombres o cambia los PINs de 4 dígitos en tiempo real.</p>
              </div>
              <button id="btn-copy-pins" type="button" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs transition shrink-0">
                📋 Copiar accesos
              </button>
            </div>
            <div id="admin-participants-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
          </div>
        </div>

        <!-- Control de Jornadas Liga MX -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
          <div class="p-5 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <h3 class="text-base font-extrabold text-pumas-navy">Control de Jornadas y Marcadores Oficiales</h3>
              <p class="text-xs text-slate-500">Abre/cierra jornadas manualmente o captura el marcador final (0–20).</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button id="btn-admin-export" type="button" class="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-xs transition">
                📥 Exportar JSON
              </button>
              <button id="btn-admin-reset" type="button" class="px-3.5 py-2 rounded-xl bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 font-bold text-xs transition">
                🔄 Reiniciar Resultados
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
      <p class="font-bold text-pumas-navy">Quiniela Pumas UNAM · Clausura 2027 + Concachampions</p>
      <p>Sincronización colaborativa en tiempo real</p>
    </div>
  </footer>

  <!-- ==================== FIREBASE & APP LOGIC ==================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { initializeFirestore, doc, setDoc, onSnapshot, deleteField } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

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
      { id: 1,  jornada: 'J1',  date: 'Sáb 9 Ene',  time: '17:00 H', kickoff: '2027-01-09T17:00:00-06:00', condition: 'Visita', stadium: 'E.L.F.',     rival: 'Atlético de San Luis' },
      { id: 2,  jornada: 'J2',  date: 'Dom 17 Ene', time: '12:00 H', kickoff: '2027-01-17T12:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',     rival: 'FC Juárez' },
      { id: 3,  jornada: 'J3',  date: 'Dom 24 Ene', time: '19:00 H', kickoff: '2027-01-24T19:00:00-06:00', condition: 'Visita', stadium: 'E.C.',       rival: 'Querétaro' },
      { id: 4,  jornada: 'J4',  date: 'Vie 29 Ene', time: '21:00 H', kickoff: '2027-01-29T21:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Atlas' },
      { id: 5,  jornada: 'J5',  date: 'Dom 7 Feb',  time: '21:00 H', kickoff: '2027-02-07T21:00:00-06:00', condition: 'Visita', stadium: 'E.N.C.',     rival: 'León' },
      { id: 6,  jornada: 'J6',  date: 'Sáb 13 Feb', time: '17:00 H', kickoff: '2027-02-13T17:00:00-06:00', condition: 'Visita', stadium: 'E.H.',       rival: 'Pachuca' },
      { id: 7,  jornada: 'J7',  date: 'Dom 21 Feb', time: '12:00 H', kickoff: '2027-02-21T12:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Atlante' },
      { id: 8,  jornada: 'J8',  date: 'Dom 28 Feb', time: '17:00 H', kickoff: '2027-02-28T17:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Santos' },
      { id: 9,  jornada: 'J9',  date: 'Vie 5 Mar',  time: '21:00 H', kickoff: '2027-03-05T21:00:00-06:00', condition: 'Visita', stadium: 'E.V.',       rival: 'Necaxa' },
      { id: 10, jornada: 'J10', date: 'Vie 12 Mar', time: '21:00 H', kickoff: '2027-03-12T21:00:00-06:00', condition: 'Visita', stadium: 'E.U.',       rival: 'Tigres' },
      { id: 11, jornada: 'J11', date: 'Dom 21 Mar', time: '19:00 H', kickoff: '2027-03-21T19:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Tijuana' },
      { id: 12, jornada: 'J12', date: 'Sáb 3 Abr',  time: '21:00 H', kickoff: '2027-04-03T21:00:00-06:00', condition: 'Visita', stadium: 'E.B.',       rival: 'Cruz Azul' },
      { id: 13, jornada: 'J13', date: 'Dom 11 Abr', time: '12:00 H', kickoff: '2027-04-11T12:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Puebla' },
      { id: 14, jornada: 'J14', date: 'Sáb 17 Abr', time: '19:00 H', kickoff: '2027-04-17T19:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Chivas' },
      { id: 15, jornada: 'J15', date: 'Sáb 24 Abr', time: '21:00 H', kickoff: '2027-04-24T21:00:00-06:00', condition: 'Visita', stadium: 'E.B.',       rival: 'América' },
      { id: 16, jornada: 'J16', date: 'Sáb 1 May',  time: '19:00 H', kickoff: '2027-05-01T19:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',     rival: 'Toluca' },
      { id: 17, jornada: 'J17', date: 'Sáb 8 May',  time: '21:00 H', kickoff: '2027-05-08T21:00:00-06:00', condition: 'Visita', stadium: 'E.B.B.V.A.', rival: 'Monterrey' }
    ];

    const J1_KICKOFF_MS = new Date(MATCHES[0].kickoff).getTime();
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
      { id: 'c1', round: '1ra Ronda · Ida',    date: 'Jue 18 Feb', time: '17:00 H', kickoff: '2027-02-18T17:00:00-06:00', condition: 'Visita', stadium: 'Sabina Park', rival: 'Portmore United' },
      { id: 'c2', round: '1ra Ronda · Vuelta', date: 'Jue 25 Feb', time: '21:00 H', kickoff: '2027-02-25T21:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',      rival: 'Portmore United' }
    ];

    // ==========================================
    // 2. ESTADO DE LA APLICACIÓN
    // ==========================================
    let db = null;
    let auth = null;
    let currentUser = null;
    let cloudReady = false;
    let pendingRender = false;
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
        preseasonForceOpen: false,
        hideOpenPredictions: true,
        applyBonus: true,
        participants: JSON.parse(JSON.stringify(DEFAULT_PARTICIPANTS))
      },
      preseasonPicks: {},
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
    const SESSION_STORAGE_KEY = 'quiniela_pumas_cl2027_session';

    // Guardar y restaurar sesión activa al recargar la página
    function saveSessionToStorage() {
      try {
        if (state.session.role === 'guest') {
          sessionStorage.removeItem(SESSION_STORAGE_KEY);
        } else {
          sessionStorage.setItem(SESSION_STORAGE_KEY, JSON.stringify(state.session));
        }
      } catch (e) {}
    }

    function restoreSessionFromStorage() {
      try {
        const raw = sessionStorage.getItem(SESSION_STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        if (parsed && (parsed.role === 'admin' || (parsed.role === 'player' && parsed.playerId))) {
          state.session = { role: parsed.role, playerId: parsed.playerId || null };
        }
      } catch (e) {}
    }

    // Referencias estrictas de Firestore (RULE 1)
    function getConfigDocRef() {
      return doc(db, 'artifacts', appId, 'public', 'data', 'quiniela_pumas_cl2027', 'config');
    }
    function getPreseasonDocRef() {
      return doc(db, 'artifacts', appId, 'public', 'data', 'quiniela_pumas_cl2027', 'preseason');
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

    // Protección contra borrado mientras el usuario teclea en un input
    function isUserTypingInMain() {
      const el = document.activeElement;
      if (!el) return false;
      const inMain = Boolean(el.closest && el.closest('main'));
      if (!inMain) return false;
      if (el.tagName === 'TEXTAREA') return true;
      if (el.tagName === 'INPUT') {
        const t = (el.type || '').toLowerCase();
        return t === 'text' || t === 'number' || t === 'password' || t === 'search';
      }
      return false;
    }

    function scheduleRender() {
      if (isUserTypingInMain()) {
        pendingRender = true;
        return;
      }
      pendingRender = false;
      renderAll();
    }

    function normalizeParticipants(rawList) {
      if (!Array.isArray(rawList) || rawList.length !== 8) {
        return JSON.parse(JSON.stringify(DEFAULT_PARTICIPANTS));
      }
      return rawList.map((p, idx) => {
        const def = DEFAULT_PARTICIPANTS[idx];
        const preds = Array.isArray(p.preds) && p.preds.length === 17 ? [...p.preds] : EMPTY_PREDS();
        return {
          id: p.id || def.id,
          name: p.name || def.name,
          pin: p.pin || def.pin,
          color: p.color || def.color,
          preds
        };
      });
    }

    function applyPreseasonOverrides() {
      if (!state.preseasonPicks || !state.config.participants) return;
      state.config.participants.forEach(p => {
        if (!Array.isArray(p.preds) || p.preds.length !== 17) p.preds = EMPTY_PREDS();
        for (let i = 0; i < 17; i++) {
          const val = state.preseasonPicks[`${p.id}_${i}`];
          if (val === 'V' || val === 'E' || val === 'D') {
            p.preds[i] = val;
          }
        }
      });
    }

    // ==========================================
    // 3. FIREBASE INIT & SINCRONIZACIÓN EN VIVO
    // ==========================================
    function setConnectionStatus(status, text) {
      const dot = document.getElementById('conn-dot');
      const label = document.getElementById('conn-text');
      if (label) label.textContent = text;
      if (!dot) return;
      if (status === 'online') dot.className = 'w-2 h-2 rounded-full bg-emerald-400 inline-block';
      else if (status === 'error') dot.className = 'w-2 h-2 rounded-full bg-red-500 inline-block';
      else dot.className = 'w-2 h-2 rounded-full bg-amber-400 animate-pulse inline-block';
    }

    function showCloudErrorBanner(msg) {
      const banner = document.getElementById('cloud-error-banner');
      const txt = document.getElementById('cloud-error-text');
      if (txt) txt.textContent = msg;
      if (banner) banner.classList.remove('hidden');
    }

    function hideCloudErrorBanner() {
      const banner = document.getElementById('cloud-error-banner');
      if (banner) banner.classList.add('hidden');
    }

    function handleCloudWriteError(err, label) {
      console.error(`Error guardando ${label}:`, err);
      const code = err?.code || 'error';
      showCloudErrorBanner(`No se pudo guardar ${label} (${code}). Verifica tus Reglas de Firestore y configuración de Firebase.`);
      showToast(`Error al guardar ${label} en la nube.`, 'error');
    }

    function resolveFirebaseConfig() {
      if (typeof __firebase_config !== 'undefined' && __firebase_config) {
        try {
          return JSON.parse(__firebase_config);
        } catch (e) {
          console.error('Error parseando __firebase_config:', e);
        }
      }
      if (MANUAL_FIREBASE_CONFIG.apiKey && !MANUAL_FIREBASE_CONFIG.apiKey.startsWith('PEGA_AQUI')) {
        return MANUAL_FIREBASE_CONFIG;
      }
      return null;
    }

    async function initFirebase() {
      try {
        const firebaseConfig = resolveFirebaseConfig();
        if (!firebaseConfig) {
          setConnectionStatus('error', 'Modo local (pega tu firebaseConfig para sincronizar)');
          showCloudErrorBanner('Estás en modo local. Para conectar con tu base de datos en GitHub Pages, pega tus 6 datos de firebaseConfig al inicio del <script>.');
          return;
        }

        const app = initializeApp(firebaseConfig);
        db = initializeFirestore(app, { experimentalForceLongPolling: true });
        auth = getAuth(app);

        // RULE 3: Autenticar primero
        try {
          if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
            await signInWithCustomToken(auth, __initial_auth_token);
          } else {
            await signInAnonymously(auth);
          }
          currentUser = auth.currentUser;
        } catch (authErr) {
          console.warn('Auth warning:', authErr);
          currentUser = auth.currentUser || null;
        }

        cloudReady = true;

        // Suscripción: Config
        onSnapshot(getConfigDocRef(), (snap) => {
          if (snap.exists()) {
            const data = snap.data();
            state.config = {
              adminPin: data.adminPin || '2027',
              preseasonLocked: Boolean(data.preseasonLocked),
              preseasonForceOpen: Boolean(data.preseasonForceOpen),
              hideOpenPredictions: data.hideOpenPredictions !== undefined ? data.hideOpenPredictions : true,
              applyBonus: data.applyBonus !== undefined ? data.applyBonus : true,
              participants: normalizeParticipants(data.participants)
            };
            applyPreseasonOverrides();
          }
          hideCloudErrorBanner();
          setConnectionStatus('online', 'En vivo 🟢 · Sincronizado');
          scheduleRender();
        }, (err) => {
          console.error('Config snapshot error:', err);
          setConnectionStatus('error', 'Sin permiso en la nube');
          showCloudErrorBanner(`Código: ${err.code || 'error'}. Revisa tus Reglas de Firestore y que "Anónimo" esté habilitado.`);
        });

        // Suscripción: Pretemporada atómica
        onSnapshot(getPreseasonDocRef(), (snap) => {
          state.preseasonPicks = snap.exists() ? (snap.data() || {}) : {};
          applyPreseasonOverrides();
          scheduleRender();
        }, (err) => {
          console.error('Preseason snapshot error:', err);
        });

        // Suscripción: Matches Liga MX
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
          scheduleRender();
        }, (err) => {
          console.error('Matches snapshot error:', err);
        });

        // Suscripción: Predicciones Liga MX
        onSnapshot(getPredictionsDocRef(), (snap) => {
          state.predictions = snap.exists() ? (snap.data() || {}) : {};
          scheduleRender();
        }, (err) => {
          console.error('Predictions snapshot error:', err);
        });

        // Suscripción: Concachampions
        onSnapshot(getConcaDocRef(), (snap) => {
          if (snap.exists()) {
            const d = snap.data();
            const list = Array.isArray(d.matches) && d.matches.length > 0
              ? d.matches.map(m => {
                  const def = DEFAULT_CONCA_MATCHES.find(dm => dm.id === m.id);
                  return def && !m.kickoff ? { ...m, kickoff: def.kickoff } : m;
                })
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
          scheduleRender();
        }, (err) => {
          console.error('Concachampions snapshot error:', err);
        });

      } catch (err) {
        console.error('Firebase init error:', err);
        setConnectionStatus('error', 'Sin conexión a la nube');
        showCloudErrorBanner(`Error de conexión: ${err.message || err}`);
      }
    }

    // Escritores a Firestore
    async function saveConfigToCloud(deferRender = false) {
      if (deferRender) scheduleRender();
      else renderAll();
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

    async function saveSinglePreseasonPickToCloud(playerId, idx, val) {
      const key = `${playerId}_${idx}`;
      state.preseasonPicks[key] = val;
      applyPreseasonOverrides();
      renderAll();
      if (!db || !cloudReady) return true;
      try {
        await setDoc(getPreseasonDocRef(), { [key]: val }, { merge: true });
        hideCloudErrorBanner();
        return true;
      } catch (err) {
        handleCloudWriteError(err, 'pretemporada');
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
      const payload = { pumas, rival, updatedAt: Date.now() };
      state.predictions[key] = payload;
      renderAll();
      if (!db || !cloudReady) return true;
      try {
        await setDoc(getPredictionsDocRef(), { [key]: payload }, { merge: true });
        hideCloudErrorBanner();
        return true;
      } catch (err) {
        handleCloudWriteError(err, 'pronóstico');
        return false;
      }
    }

    async function saveSingleConcaPredictionToCloud(matchId, playerId, pumas, rival) {
      const key = `${matchId}_${playerId}`;
      const payload = { pumas, rival, updatedAt: Date.now() };
      state.conca.predictions[key] = payload;
      renderAll();
      if (!db || !cloudReady) return true;
      try {
        await setDoc(getConcaDocRef(), { predictions: { [key]: payload } }, { merge: true });
        hideCloudErrorBanner();
        return true;
      } catch (err) {
        handleCloudWriteError(err, 'pronóstico Concachampions');
        return false;
      }
    }

    async function saveConcaPartialToCloud(partialObj, label = 'Concachampions') {
      renderAll();
      if (!db || !cloudReady) return true;
      try {
        await setDoc(getConcaDocRef(), partialObj, { merge: true });
        hideCloudErrorBanner();
        return true;
      } catch (err) {
        handleCloudWriteError(err, label);
        return false;
      }
    }

    // ==========================================
    // 4. LÓGICA DE PUNTUACIÓN Y VALIDACIONES
    // ==========================================
    function isValidScorePair(pumas, rival) {
      return Number.isInteger(pumas) && Number.isInteger(rival) && pumas >= 0 && rival >= 0 && pumas <= 20 && rival <= 20;
    }

    function isPreseasonLockedEffective() {
      if (state.config.preseasonLocked) return true;
      if (state.config.preseasonForceOpen) return false;
      return Date.now() >= J1_KICKOFF_MS;
    }

    function getOutcomeFromScore(pumas, rival) {
      if (pumas > rival) return 'V';
      if (pumas === rival) return 'E';
      return 'D';
    }

    function getPreseasonCompletedCount(preds) {
      return (preds || []).filter(p => p === 'V' || p === 'E' || p === 'D').length;
    }

    function getPredictedTotalPoints(preds) {
      return (preds || []).reduce((sum, p) => sum + (p === 'V' ? 3 : p === 'E' ? 1 : 0), 0);
    }

    function isExactScoreValidForPred(pumas, rival, seasonPred) {
      if (!isValidScorePair(pumas, rival)) return false;
      if (seasonPred === 'V') return pumas > rival;
      if (seasonPred === 'E') return pumas === rival;
      if (seasonPred === 'D') return pumas < rival;
      return false;
    }

    function getMatchStatus(matchId) {
      const real = state.matchesData.realScores[matchId];
      if (real && real.pumas !== null && real.pumas !== undefined && real.rival !== null && real.rival !== undefined) {
        return 'finished';
      }
      const manual = state.matchesData.closedMatches[matchId];
      if (manual === true) return 'closed';
      if (manual === false) return 'open';
      const match = MATCHES.find(m => m.id === matchId);
      if (match && match.kickoff && Date.now() >= new Date(match.kickoff).getTime()) {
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

      if (exact && exact.pumas !== null && exact.rival !== null) {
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

    function getConcaMatchStatus(matchId) {
      const real = state.conca.realScores[matchId];
      if (real && real.pumas !== null && real.pumas !== undefined && real.rival !== null && real.rival !== undefined) {
        return 'finished';
      }
      const manual = state.conca.closedMatches[matchId];
      if (manual === true) return 'closed';
      if (manual === false) return 'open';
      const match = state.conca.matches.find(m => m.id === matchId);
      if (match && match.kickoff && Date.now() >= new Date(match.kickoff).getTime()) {
        return 'closed';
      }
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
      const realP = Number(real.pumas);
      const realR = Number(real.rival);
      const pred = getConcaPrediction(matchId, playerId);
      if (!pred || pred.pumas === null || pred.rival === null) {
        return { points: 0, type: 'miss' };
      }
      const ep = Number(pred.pumas);
      const er = Number(pred.rival);
      if (ep === realP && er === realR) return { points: 3, type: 'exact' };
      if (getOutcomeFromScore(ep, er) === getOutcomeFromScore(realP, realR)) return { points: 1, type: 'outcome' };
      return { points: 0, type: 'miss' };
    }

    function computeLigaAnalytics() {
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
        const completed = getPreseasonCompletedCount(p.preds);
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
          completed,
          diff,
          isBonusWinner: false,
          cumulative
        };
      });

      let minDiff = Infinity;
      if (playedCount > 0) {
        rows.forEach(r => { if (r.completed > 0 && r.diff < minDiff) minDiff = r.diff; });
        rows.forEach(r => {
          if (r.completed > 0 && r.diff === minDiff) {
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
      return { pumasRealPts, pumasV, pumasE, pumasD, playedCount, totalMatches: MATCHES.length, minDiff, bonusWinners, nextMatch, rows };
    }

    function computeConcaAnalytics() {
      let pumasRealPts = 0, pumasV = 0, pumasE = 0, pumasD = 0, playedCount = 0;

      state.conca.matches.forEach(m => {
        const real = state.conca.realScores[m.id];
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
        state.conca.matches.forEach(m => {
          const res = computeConcaMatchPoints(m.id, p.id);
          if (res.points !== null) {
            matchPts += res.points;
            if (res.type === 'exact') exactCount++;
            else if (res.type === 'outcome') outcomeCount++;
            else missCount++;
          }
        });
        return {
          participant: p,
          matchPts,
          bonusPts: 0,
          totalPts: matchPts,
          exactCount,
          outcomeCount,
          missCount
        };
      });

      rows.sort((a, b) => {
        if (b.totalPts !== a.totalPts) return b.totalPts - a.totalPts;
        if (b.exactCount !== a.exactCount) return b.exactCount - a.exactCount;
        return a.participant.name.localeCompare(b.participant.name);
      });

      const nextMatch = state.conca.matches.find(m => getConcaMatchStatus(m.id) !== 'finished') || null;
      return { pumasRealPts, pumasV, pumasE, pumasD, playedCount, totalMatches: state.conca.matches.length, nextMatch, rows };
    }

    function computeCombinedAnalytics() {
      const liga = computeLigaAnalytics();
      const conca = computeConcaAnalytics();

      const rows = state.config.participants.map(p => {
        const lr = liga.rows.find(x => x.participant.id === p.id);
        const cr = conca.rows.find(x => x.participant.id === p.id);
        return {
          participant: p,
          ligaPts: lr.totalPts,
          concaPts: cr.totalPts,
          exactCount: lr.exactCount + cr.exactCount,
          outcomeCount: lr.outcomeCount + cr.outcomeCount,
          bonusPts: lr.bonusPts,
          totalPts: lr.totalPts + cr.totalPts
        };
      });

      rows.sort((a, b) => {
        if (b.totalPts !== a.totalPts) return b.totalPts - a.totalPts;
        if (b.exactCount !== a.exactCount) return b.exactCount - a.exactCount;
        return a.participant.name.localeCompare(b.participant.name);
      });

      return {
        playedCount: liga.playedCount + conca.playedCount,
        totalMatches: liga.totalMatches + conca.totalMatches,
        pumasRealPts: liga.pumasRealPts + conca.pumasRealPts,
        pumasV: liga.pumasV + conca.pumasV,
        pumasE: liga.pumasE + conca.pumasE,
        pumasD: liga.pumasD + conca.pumasD,
        nextMatch: liga.nextMatch || conca.nextMatch,
        rows,
        liga
      };
    }

    // ==========================================
    // 5. UI HELPERS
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
      const fallbackCopy = () => {
        const textarea = document.createElement('textarea');
        textarea.value = text;
        textarea.setAttribute('readonly', '');
        textarea.style.position = 'fixed';
        textarea.style.top = '-9999px';
        textarea.style.opacity = '0';
        document.body.appendChild(textarea);
        textarea.focus();
        textarea.select();
        try { textarea.setSelectionRange(0, 99999); } catch (e) {}
        try {
          document.execCommand('copy');
          showToast(successMsg);
        } catch (err) {
          showToast('No se pudo copiar al portapapeles.', 'error');
        } finally {
          textarea.remove();
        }
      };

      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(text).then(() => showToast(successMsg)).catch(fallbackCopy);
      } else {
        fallbackCopy();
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

    function renderMissingBar(containerId, missingNames, matchLabel) {
      const bar = document.getElementById(containerId);
      if (!bar) return;
      if (missingNames.length === 0) {
        bar.className = 'rounded-2xl px-4 py-2.5 border bg-emerald-50 border-emerald-200 text-emerald-800 flex items-center justify-between gap-2 text-xs font-bold';
        bar.innerHTML = `<span>✅ ¡Los 8 jugadores ya mandaron su marcador para ${escapeHtml(matchLabel)}!</span>`;
        return;
      }
      bar.className = 'rounded-2xl px-4 py-2.5 border bg-amber-50 border-amber-200 text-amber-900 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs';
      bar.innerHTML = `
        <div class="font-semibold">
          <span class="font-extrabold">⏳ Faltan ${missingNames.length} por mandar marcador:</span>
          <span>${missingNames.map(n => escapeHtml(n)).join(', ')}</span>
        </div>
        <button type="button" class="btn-copy-missing px-3 py-1.5 rounded-lg bg-amber-600 hover:bg-amber-700 text-white font-bold text-[11px] shrink-0 transition">
          📋 Recordar en WhatsApp
        </button>
      `;
      const btn = bar.querySelector('.btn-copy-missing');
      if (btn) {
        btn.addEventListener('click', () => {
          const msg = `⏰ *Recordatorio Quiniela Pumas (${matchLabel})*\nFaltan por mandar marcador: ${missingNames.join(', ')}\n🌐 https://ebecerraqn.github.io/quiniela-pumas-2027/`;
          copyTextToClipboard(msg, 'Recordatorio copiado para WhatsApp.');
        });
      }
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
      const isAdmin = state.session.role === 'admin';
      if (!isAdmin && state.activeTab === 'admin') {
        state.activeTab = 'dashboard';
      }
      document.querySelectorAll('.tab-btn').forEach(btn => {
        if (btn.dataset.tab === 'admin' && !isAdmin) {
          btn.className = 'tab-btn hidden';
          return;
        }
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
      // Filter buttons
      document.querySelectorAll('.dash-filter-btn').forEach(btn => {
        const active = btn.dataset.filter === state.dashboardFilter;
        btn.className = active
          ? 'dash-filter-btn px-3.5 py-2 rounded-lg text-xs font-extrabold transition bg-pumas-navy text-white shadow-sm'
          : 'dash-filter-btn px-3.5 py-2 rounded-lg text-xs font-bold transition text-slate-600 hover:bg-slate-100';
      });

      const theadRow = document.getElementById('leaderboard-head-row');
      const tbody = document.getElementById('leaderboard-body');
      const chartCard = document.getElementById('evolution-chart-card');

      if (state.dashboardFilter === 'liga') {
        const a = computeLigaAnalytics();
        document.getElementById('kpi-played-label').textContent = 'Jornadas Jugadas';
        document.getElementById('kpi-played').textContent = a.playedCount;
        document.getElementById('kpi-played-total').textContent = `/ ${a.totalMatches}`;
        document.getElementById('kpi-pumas-record').textContent = `${a.pumasV}V · ${a.pumasE}E · ${a.pumasD}D`;
        document.getElementById('kpi-pumas-pts').textContent = a.pumasRealPts;
        document.getElementById('kpi-bonus-summary').textContent = a.playedCount > 0 && a.bonusWinners.length > 0
          ? `Bono +6: ${a.bonusWinners.map(w => w.participant.name).join(', ')} (±${a.minDiff})`
          : 'Bono +6: Sin partidos';
        document.getElementById('kpi-leader-name').textContent = a.playedCount > 0 ? a.rows[0].participant.name : 'Sin iniciar';
        document.getElementById('kpi-leader-pts').textContent = a.playedCount > 0 ? `${a.rows[0].totalPts} pts (${a.rows[0].exactCount} exactos)` : '0 pts totales';
        document.getElementById('kpi-next-match').textContent = a.nextMatch ? `${a.nextMatch.jornada} vs ${a.nextMatch.rival}` : 'Torneo Finalizado';
        document.getElementById('kpi-next-meta').textContent = a.nextMatch ? `${a.nextMatch.date} · ${a.nextMatch.time} · ${a.nextMatch.condition}` : '17 / 17 completas';

        document.getElementById('leaderboard-title').textContent = 'Tabla General — Liga MX Clausura 2027';
        document.getElementById('leaderboard-subtitle').textContent = 'Exacto = 3 pts (exclusivos) · Solo Resultado = 1 pt · Bono +6 pts al más cercano a puntos reales de Pumas';

        theadRow.innerHTML = `
          <th class="py-3 px-3 text-center w-12">Pos</th>
          <th class="py-3 px-3">Participante</th>
          <th class="py-3 px-2.5 text-center">Pts Quin.</th>
          <th class="py-3 px-2.5 text-center">🎯 Exact.</th>
          <th class="py-3 px-2.5 text-center">✅ Res.</th>
          <th class="py-3 px-2.5 text-center">Pred. Pumas</th>
          <th class="py-3 px-2.5 text-center">Dif.</th>
          <th class="py-3 px-2.5 text-center">Bono +6</th>
          <th class="py-3 px-3 text-center bg-pumas-navy/5 text-pumas-navy">Total</th>
        `;

        tbody.innerHTML = a.rows.map((r, idx) => {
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
              <td class="py-3 px-2.5 text-center font-semibold text-slate-700">${r.matchPts}</td>
              <td class="py-3 px-2.5 text-center font-bold text-emerald-700">${r.exactCount}</td>
              <td class="py-3 px-2.5 text-center font-semibold text-blue-700">${r.outcomeCount}</td>
              <td class="py-3 px-2.5 text-center text-slate-600 font-medium">${r.completed > 0 ? r.predPumasPts : '—'}</td>
              <td class="py-3 px-2.5 text-center">
                ${a.playedCount > 0 && r.completed > 0 ? `<span class="px-1.5 py-0.5 rounded text-xs font-bold ${r.isBonusWinner ? 'bg-pumas-goldSoft text-pumas-navy border border-pumas-gold/40' : 'bg-slate-100 text-slate-600'}">±${r.diff}</span>` : '<span class="text-slate-300">—</span>'}
              </td>
              <td class="py-3 px-2.5 text-center">${r.bonusPts > 0 ? '<span class="px-2 py-0.5 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800">+6</span>' : '<span class="text-slate-300">—</span>'}</td>
              <td class="py-3 px-3 text-center bg-pumas-navy/5 font-black text-base text-pumas-navy">${r.totalPts}</td>
            </tr>
          `;
        }).join('');

        chartCard.classList.remove('hidden');
        renderEvolutionChart(a);

      } else if (state.dashboardFilter === 'conca') {
        const c = computeConcaAnalytics();
        document.getElementById('kpi-played-label').textContent = 'Partidos Concachampions';
        document.getElementById('kpi-played').textContent = c.playedCount;
        document.getElementById('kpi-played-total').textContent = `/ ${c.totalMatches}`;
        document.getElementById('kpi-pumas-record').textContent = `${c.pumasV}V · ${c.pumasE}E · ${c.pumasD}D`;
        document.getElementById('kpi-pumas-pts').textContent = c.pumasRealPts;
        document.getElementById('kpi-bonus-summary').textContent = 'Solo exacto (3) y resultado (1)';
        document.getElementById('kpi-leader-name').textContent = c.playedCount > 0 ? c.rows[0].participant.name : 'Sin iniciar';
        document.getElementById('kpi-leader-pts').textContent = c.playedCount > 0 ? `${c.rows[0].totalPts} pts (${c.rows[0].exactCount} exactos)` : '0 pts totales';
        document.getElementById('kpi-next-match').textContent = c.nextMatch ? `${c.nextMatch.round}` : 'Sin pendientes';
        document.getElementById('kpi-next-meta').textContent = c.nextMatch ? `vs ${c.nextMatch.rival} · ${c.nextMatch.date}` : `${c.totalMatches} jugados`;

        document.getElementById('leaderboard-title').textContent = 'Tabla General — 🌎 Concachampions 2027';
        document.getElementById('leaderboard-subtitle').textContent = 'Exacto = 3 pts (exclusivos) · Solo Resultado en 90\' = 1 pt';

        theadRow.innerHTML = `
          <th class="py-3 px-3 text-center w-12">Pos</th>
          <th class="py-3 px-3">Participante</th>
          <th class="py-3 px-2.5 text-center">🎯 Exact.</th>
          <th class="py-3 px-2.5 text-center">✅ Res.</th>
          <th class="py-3 px-3 text-center bg-pumas-navy/5 text-pumas-navy">Total</th>
        `;

        tbody.innerHTML = c.rows.map((r, idx) => {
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

        chartCard.classList.add('hidden');

      } else {
        const comb = computeCombinedAnalytics();
        document.getElementById('kpi-played-label').textContent = 'Partidos Totales';
        document.getElementById('kpi-played').textContent = comb.playedCount;
        document.getElementById('kpi-played-total').textContent = `/ ${comb.totalMatches}`;
        document.getElementById('kpi-pumas-record').textContent = `${comb.pumasV}V · ${comb.pumasE}E · ${comb.pumasD}D`;
        document.getElementById('kpi-pumas-pts').textContent = comb.pumasRealPts;
        document.getElementById('kpi-bonus-summary').textContent = 'Liga MX + Concachampions';
        document.getElementById('kpi-leader-name').textContent = comb.playedCount > 0 ? comb.rows[0].participant.name : 'Sin iniciar';
        document.getElementById('kpi-leader-pts').textContent = comb.playedCount > 0 ? `${comb.rows[0].totalPts} pts acumulados` : '0 pts totales';
        document.getElementById('kpi-next-match').textContent = comb.nextMatch ? (comb.nextMatch.jornada ? `${comb.nextMatch.jornada} vs ${comb.nextMatch.rival}` : `${comb.nextMatch.round}`) : 'Finalizado';
        document.getElementById('kpi-next-meta').textContent = comb.nextMatch ? `${comb.nextMatch.date} · ${comb.nextMatch.time}` : 'Todo jugado';

        document.getElementById('leaderboard-title').textContent = 'Tabla Combinada — Liga MX + Concachampions 2027';
        document.getElementById('leaderboard-subtitle').textContent = 'Suma total de puntos obtenidos en ambos torneos';

        theadRow.innerHTML = `
          <th class="py-3 px-3 text-center w-12">Pos</th>
          <th class="py-3 px-3">Participante</th>
          <th class="py-3 px-2.5 text-center">🇲🇽 Liga MX</th>
          <th class="py-3 px-2.5 text-center">🌎 Conca</th>
          <th class="py-3 px-2.5 text-center">🎯 Exact.</th>
          <th class="py-3 px-2.5 text-center">✅ Res.</th>
          <th class="py-3 px-3 text-center bg-pumas-navy/5 text-pumas-navy">Total</th>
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
              <td class="py-3 px-2.5 text-center font-semibold text-slate-700">${r.ligaPts}</td>
              <td class="py-3 px-2.5 text-center font-semibold text-slate-700">${r.concaPts}</td>
              <td class="py-3 px-2.5 text-center font-bold text-emerald-700">${r.exactCount}</td>
              <td class="py-3 px-2.5 text-center font-semibold text-blue-700">${r.outcomeCount}</td>
              <td class="py-3 px-3 text-center bg-pumas-navy/5 font-black text-base text-pumas-navy">${r.totalPts}</td>
            </tr>
          `;
        }).join('');

        chartCard.classList.remove('hidden');
        renderEvolutionChart(comb.liga);
      }
    }

    function renderEvolutionChart(analytics) {
      const ctx = document.getElementById('evolution-chart').getContext('2d');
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
          animation: false,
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
      const isLocked = isPreseasonLockedEffective();
      const isAutoLocked = !state.config.preseasonLocked && !state.config.preseasonForceOpen && Date.now() >= J1_KICKOFF_MS;
      const isAdmin = state.session.role === 'admin';
      const isPlayer = state.session.role === 'player';

      const badge = document.getElementById('preseason-lock-badge');
      badge.textContent = isAutoLocked
        ? '🔒 Bloqueada (Torneo iniciado)'
        : isLocked
          ? '🔒 Pretemporada Bloqueada'
          : '🔓 Abierta para captura';
      badge.className = isLocked
        ? 'inline-flex items-center px-3 py-1 rounded-full text-xs font-extrabold bg-amber-100 text-amber-800'
        : 'inline-flex items-center px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800';

      const adminControls = document.getElementById('preseason-admin-controls');
      adminControls.classList.toggle('hidden', !isAdmin);
      if (isAdmin) {
        const sel = document.getElementById('preseason-admin-player');
        sel.innerHTML = state.config.participants.map(p =>
          `<option value="${p.id}" ${p.id === state.adminPreseasonPlayerId ? 'selected' : ''}>${escapeHtml(p.name)} (${getPreseasonCompletedCount(p.preds)}/17)</option>`
        ).join('');
        document.getElementById('btn-preseason-toggle-lock').textContent = isLocked ? '🔓 Desbloquear' : '🔒 Bloquear Pretemporada';
      }

      const guestBox = document.getElementById('preseason-guest-box');
      const summaryBar = document.getElementById('preseason-summary-bar');
      const grid = document.getElementById('preseason-grid');

      if (!isPlayer && !isAdmin) {
        guestBox.classList.remove('hidden');
        summaryBar.classList.add('hidden');
        grid.innerHTML = '';
        return;
      }

      guestBox.classList.add('hidden');
      summaryBar.classList.remove('hidden');

      const targetId = isAdmin ? state.adminPreseasonPlayerId : state.session.playerId;
      const targetPlayer = state.config.participants.find(p => p.id === targetId) || state.config.participants[0];
      const canEdit = isAdmin || !isLocked;

      document.getElementById('preseason-player-name').textContent = targetPlayer.name;
      document.getElementById('preseason-progress').textContent = `${getPreseasonCompletedCount(targetPlayer.preds)} / 17`;
      document.getElementById('preseason-pts').textContent = getPredictedTotalPoints(targetPlayer.preds);

      grid.innerHTML = MATCHES.map((m, idx) => {
        const current = targetPlayer.preds[idx];
        const btnCls = (val, activeCls) => `pre-pick-btn flex-1 py-2 rounded-xl text-xs font-extrabold border transition ${
          current === val ? activeCls : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-100'
        } ${!canEdit ? 'opacity-70 cursor-not-allowed' : 'active:scale-95'}`;

        return `
          <div class="bg-slate-50 rounded-2xl p-3.5 border border-slate-200 flex flex-col justify-between gap-2.5">
            <div>
              <div class="flex items-center justify-between text-[11px]">
                <span class="font-black text-pumas-navy">${m.jornada} · ${m.condition.toUpperCase()}</span>
                <span class="text-slate-400 font-semibold">${m.date}</span>
              </div>
              <p class="text-sm font-extrabold text-slate-900 mt-0.5 truncate">vs ${escapeHtml(m.rival)}</p>
            </div>
            <div class="flex items-center gap-1.5">
              <button type="button" ${!canEdit ? 'disabled' : ''} data-idx="${idx}" data-val="V" class="${btnCls('V', 'bg-emerald-600 text-white border-emerald-600 shadow-sm')}">✓ Gana (3)</button>
              <button type="button" ${!canEdit ? 'disabled' : ''} data-idx="${idx}" data-val="E" class="${btnCls('E', 'bg-blue-600 text-white border-blue-600 shadow-sm')}">= Emp (1)</button>
              <button type="button" ${!canEdit ? 'disabled' : ''} data-idx="${idx}" data-val="D" class="${btnCls('D', 'bg-red-600 text-white border-red-600 shadow-sm')}">✕ Pierde</button>
            </div>
          </div>
        `;
      }).join('');

      if (canEdit) {
        grid.querySelectorAll('.pre-pick-btn').forEach(btn => {
          btn.addEventListener('click', async () => {
            const idx = Number(btn.dataset.idx);
            const val = btn.dataset.val;
            await saveSinglePreseasonPickToCloud(targetPlayer.id, idx, val);
          });
        });
      }
    }

    function renderJornadas() {
      const selector = document.getElementById('match-selector');
      const prevScrollLeft = selector.scrollLeft;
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
      selector.scrollLeft = prevScrollLeft;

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
        document.getElementById('btn-admin-toggle-close').textContent = status === 'closed' ? '🔓 Abrir Jornada' : '🔒 Cerrar Jornada';
      } else {
        adminCtrl.classList.add('hidden');
      }

      document.getElementById('guest-banner').classList.toggle('hidden', state.session.role !== 'guest' || status !== 'open');

      const missingBar = document.getElementById('jornadas-missing-bar');
      if (status === 'finished') {
        missingBar.classList.add('hidden');
      } else {
        const missingNames = state.config.participants
          .filter(p => !getPrediction(match.id, p.id))
          .map(p => p.name);
        renderMissingBar('jornadas-missing-bar', missingNames, `${match.jornada} vs ${match.rival}`);
      }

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
              <div class="bg-amber-50 p-3 rounded-xl border border-amber-200 text-xs text-amber-900 font-semibold">
                Primero elige tu predicción (✓ / = / ✕) en la pestaña <strong>📋 Pretemporada</strong> para poder cargar marcador exacto.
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
                      <span class="block text-[10px] font-bold uppercase text-slate-500 truncate max-w-[80px]">${escapeHtml(match.rival)}</span>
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
          const gp = Number(pVal), gr = Number(rVal);
          if (!isValidScorePair(gp, gr)) {
            errEl.textContent = 'Marcador inválido. Ingresa números enteros entre 0 y 20.';
            errEl.classList.remove('hidden');
            return;
          }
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
          const qp = Number(btn.dataset.qp), qr = Number(btn.dataset.qr);
          const ok = await saveSinglePredictionToCloud(match.id, pid, qp, qr);
          if (ok) showToast(`Pronóstico guardado (${qp} - ${qr}).`);
        });
      });
    }

    function renderConcachampions() {
      const isAdmin = state.session.role === 'admin';
      document.getElementById('conca-admin-toolbar').classList.toggle('hidden', !isAdmin);

      if (!state.conca.matches || state.conca.matches.length === 0) {
        state.conca.matches = JSON.parse(JSON.stringify(DEFAULT_CONCA_MATCHES));
      }
      if (!state.conca.matches.some(m => m.id === state.selectedConcaMatchId)) {
        state.selectedConcaMatchId = state.conca.matches[0].id;
      }

      const selector = document.getElementById('conca-match-selector');
      const prevConcaScrollLeft = selector.scrollLeft;
      selector.innerHTML = state.conca.matches.map(m => {
        const status = getConcaMatchStatus(m.id);
        const real = state.conca.realScores[m.id];
        const isSelected = m.id === state.selectedConcaMatchId;
        const dotColor = status === 'finished' ? 'bg-emerald-400' : status === 'closed' ? 'bg-amber-400' : 'bg-blue-400';

        return `
          <button type="button" data-conca-id="${m.id}" class="conca-select-btn shrink-0 px-3.5 py-2 rounded-xl border text-left transition min-w-[140px] ${
            isSelected
              ? 'bg-pumas-navy text-white border-pumas-navy shadow-md'
              : 'bg-slate-50 hover:bg-slate-100 text-slate-700 border-slate-200'
          }">
            <div class="flex items-center justify-between gap-1.5">
              <span class="text-[11px] font-extrabold truncate">${escapeHtml(m.round)}</span>
              <span class="w-2 h-2 rounded-full shrink-0 ${dotColor}"></span>
            </div>
            <p class="text-[11px] font-medium truncate mt-0.5 ${isSelected ? 'text-pumas-goldLight' : 'text-slate-500'}">vs ${escapeHtml(m.rival)}</p>
            ${status === 'finished' ? `<p class="text-[11px] font-black mt-0.5 ${isSelected ? 'text-white' : 'text-pumas-navy'}">${real.pumas} - ${real.rival}</p>` : ''}
          </button>
        `;
      }).join('');
      selector.scrollLeft = prevConcaScrollLeft;

      selector.querySelectorAll('.conca-select-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.selectedConcaMatchId = btn.dataset.concaId;
          renderConcachampions();
        });
      });

      const match = state.conca.matches.find(m => m.id === state.selectedConcaMatchId) || state.conca.matches[0];
      const status = getConcaMatchStatus(match.id);
      const real = state.conca.realScores[match.id];

      document.getElementById('conca-badge-round').textContent = match.round;
      document.getElementById('conca-badge-cond').textContent = (match.condition || 'Local').toUpperCase();
      document.getElementById('conca-match-title').textContent = match.condition === 'Local'
        ? `Pumas UNAM vs ${match.rival}`
        : `${match.rival} vs Pumas UNAM`;
      document.getElementById('conca-match-meta').textContent = `${match.date} · ${match.time} · ${match.stadium}`;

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

      document.getElementById('conca-match-edit-btns').classList.toggle('hidden', !isAdmin);
      const adminCtrl = document.getElementById('conca-match-admin-controls');
      adminCtrl.classList.toggle('hidden', !isAdmin);
      if (isAdmin) {
        document.getElementById('conca-admin-real-pumas').value = status === 'finished' ? real.pumas : '';
        document.getElementById('conca-admin-real-rival').value = status === 'finished' ? real.rival : '';
        document.getElementById('btn-conca-toggle-close').textContent = status === 'closed' ? '🔓 Abrir' : '🔒 Cerrar';
      }

      document.getElementById('conca-guest-banner').classList.toggle('hidden', state.session.role !== 'guest' || status !== 'open');

      const concaMissingBar = document.getElementById('conca-missing-bar');
      if (status === 'finished') {
        concaMissingBar.classList.add('hidden');
      } else {
        const missingNames = state.config.participants
          .filter(p => !getConcaPrediction(match.id, p.id))
          .map(p => p.name);
        renderMissingBar('conca-missing-bar', missingNames, `${match.round} vs ${match.rival}`);
      }

      const orderedParticipants = [...state.config.participants];
      if (state.session.role === 'player') {
        orderedParticipants.sort((a, b) => (a.id === state.session.playerId ? -1 : b.id === state.session.playerId ? 1 : 0));
      }

      const grid = document.getElementById('conca-participants-grid');
      grid.innerHTML = orderedParticipants.map(p => {
        const saved = getConcaPrediction(match.id, p.id);
        const isMe = state.session.role === 'player' && state.session.playerId === p.id;
        const canEdit = (isMe && status === 'open') || (isAdmin && status !== 'finished');
        const shouldHide = status === 'open' && state.config.hideOpenPredictions && !isMe && !isAdmin;
        const res = computeConcaMatchPoints(match.id, p.id);

        let statusBadge = '';
        if (res.type === 'exact') statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-emerald-100 text-emerald-800">+3 🎯 Exacto</span>`;
        else if (res.type === 'outcome') statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-blue-100 text-blue-800">+1 ✅ Resultado</span>`;
        else if (res.type === 'miss') statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-red-50 text-red-600">0 ❌</span>`;
        else if (saved) statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">Guardado ✓</span>`;
        else statusBadge = `<span class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-500">Pendiente</span>`;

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
                <span class="text-xs font-semibold text-slate-500">Marcador pronosticado (90')</span>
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
                <div class="flex items-center gap-1.5">
                  <h4 class="font-extrabold text-slate-900 text-sm">${escapeHtml(p.name)}</h4>
                  ${isMe ? '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-pumas-navy text-white">TU PRONÓSTICO</span>' : ''}
                </div>
              </div>
              <div>${statusBadge}</div>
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
          if (pv === '' || rv === '') { showToast('Ingresa ambos marcadores.', 'error'); return; }
          const gp = Number(pv), gr = Number(rv);
          if (!isValidScorePair(gp, gr)) { showToast('Marcador inválido (enteros entre 0 y 20).', 'error'); return; }
          const ok = await saveSingleConcaPredictionToCloud(match.id, pid, gp, gr);
          if (ok) showToast(`Pronóstico Concachampions guardado (${gp} - ${gr}).`);
        });
      });

      grid.querySelectorAll('.conca-quick-btn').forEach(btn => {
        btn.addEventListener('click', async () => {
          const pid = btn.dataset.pid;
          const qp = Number(btn.dataset.qp), qr = Number(btn.dataset.qr);
          const ok = await saveSingleConcaPredictionToCloud(match.id, pid, qp, qr);
          if (ok) showToast(`Pronóstico Concachampions guardado (${qp} - ${qr}).`);
        });
      });
    }

    function renderMatrix() {
      const thead = document.getElementById('matrix-head');
      const tbody = document.getElementById('matrix-body');
      const tfoot = document.getElementById('matrix-foot');
      const hideOthersPreseason = !isPreseasonLockedEffective() && state.config.hideOpenPredictions;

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

      const ligaRows = MATCHES.map(m => {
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
              const hidePreseasonCell = hideOthersPreseason && !isMe && !isAdmin;
              const res = computeMatchParticipantPoints(m.id, p);

              let ptsTag = '';
              if (res.type === 'exact') ptsTag = `<span class="text-[10px] font-black text-emerald-700 bg-emerald-100 px-1 rounded">+3</span>`;
              else if (res.type === 'outcome') ptsTag = `<span class="text-[10px] font-bold text-blue-700 bg-blue-100 px-1 rounded">+1</span>`;
              else if (res.type === 'miss') ptsTag = `<span class="text-[10px] font-semibold text-red-500">0</span>`;

              const badgeHtml = hidePreseasonCell
                ? (pred ? '<span class="inline-flex items-center px-1.5 py-0.5 text-[10px] rounded-lg font-bold bg-slate-200 text-slate-600">🔒</span>' : getPredBadgeHtml(null, true))
                : getPredBadgeHtml(pred, true);
              const scoreTxt = saved ? (shouldHide ? '🔒' : `${saved.pumas}-${saved.rival}`) : '';
              return `
                <td class="py-2 px-1.5 text-center border-l border-slate-100">
                  <div class="flex flex-col items-center gap-0.5">
                    <div class="flex items-center gap-1">
                      ${badgeHtml}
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

      const concaSeparator = `
        <tr class="bg-[#0B4F6C]/10 border-t-2 border-pumas-navy/30">
          <td colspan="${state.config.participants.length + 2}" class="py-2.5 px-3 font-extrabold text-pumas-navy text-xs">
            🌎 Concachampions 2027 (Pronóstico directo · 3 pts Exacto / 1 pt Resultado)
          </td>
        </tr>
      `;

      const concaRows = (state.conca.matches || []).map(m => {
        const status = getConcaMatchStatus(m.id);
        const real = state.conca.realScores[m.id];

        return `
          <tr class="hover:bg-slate-50/70">
            <td class="py-2.5 px-3 sticky left-0 bg-white border-r border-slate-100">
              <div class="flex items-center gap-1.5">
                <span class="font-black text-[#0B4F6C] truncate">${escapeHtml(m.round)}</span>
              </div>
              <span class="text-[10px] text-slate-500 font-semibold block truncate">vs ${escapeHtml(m.rival)} · ${m.date}</span>
            </td>
            <td class="py-2.5 px-2 text-center font-black ${status === 'finished' ? 'text-pumas-navy bg-pumas-goldSoft/60' : 'text-slate-300'}">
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

              const derivedPred = saved && !shouldHide ? getOutcomeFromScore(Number(saved.pumas), Number(saved.rival)) : null;
              const scoreTxt = saved ? (shouldHide ? '🔒' : `${saved.pumas}-${saved.rival}`) : '—';

              return `
                <td class="py-2 px-1.5 text-center border-l border-slate-100">
                  <div class="flex flex-col items-center gap-0.5">
                    <div class="flex items-center gap-1">
                      ${derivedPred ? getPredBadgeHtml(derivedPred, true) : ''}
                      ${ptsTag}
                    </div>
                    <span class="text-[11px] font-bold ${saved ? 'text-slate-800' : 'text-slate-300'}">${scoreTxt}</span>
                  </div>
                </td>
              `;
            }).join('')}
          </tr>
        `;
      }).join('');

      tbody.innerHTML = ligaRows + concaSeparator + concaRows;

      tfoot.innerHTML = `
        <tr>
          <td class="py-3 px-3 sticky left-0 bg-pumas-navy z-10">Pts Predichos Liga MX</td>
          <td class="py-3 px-2 text-center text-pumas-goldLight">${computeLigaAnalytics().pumasRealPts} real</td>
          ${state.config.participants.map(p => {
            const isMe = state.session.role === 'player' && state.session.playerId === p.id;
            const isAdmin = state.session.role === 'admin';
            const hideFooter = hideOthersPreseason && !isMe && !isAdmin;
            return `<td class="py-3 px-2 text-center text-pumas-goldLight text-sm font-black">${hideFooter ? '🔒' : getPredictedTotalPoints(p.preds)}</td>`;
          }).join('')}
        </tr>
      `;
    }

    function renderAdminPanel() {
      const isAdmin = state.session.role === 'admin';
      document.getElementById('admin-locked-view').classList.toggle('hidden', isAdmin);
      document.getElementById('admin-unlocked-view').classList.toggle('hidden', !isAdmin);
      if (!isAdmin) return;

      document.getElementById('admin-toggle-preseason').checked = isPreseasonLockedEffective();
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
          const ok = await saveConfigToCloud(true);
          if (ok) showToast(`Actualizado (${target.name}).`);
        });
      });

      const mBody = document.getElementById('admin-matches-body');
      mBody.innerHTML = MATCHES.map(m => {
        const status = getMatchStatus(m.id);
        const real = state.matchesData.realScores[m.id];
        const isClosed = status === 'closed';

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
          const currentlyClosed = getMatchStatus(mid) === 'closed';
          state.matchesData.closedMatches[mid] = !currentlyClosed;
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
            const gp = Number(pv), gr = Number(rv);
            if (!isValidScorePair(gp, gr)) {
              showToast('Marcador oficial inválido (enteros entre 0 y 20).', 'error');
              return;
            }
            state.matchesData.realScores[mid] = { pumas: gp, rival: gr };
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
    // 7. MODALES Y EVENTOS GLOBALES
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

    function formatKickoffForInput(isoStr) {
      if (!isoStr) return '';
      const d = new Date(isoStr);
      if (Number.isNaN(d.getTime())) return '';
      const pad = n => String(n).padStart(2, '0');
      return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}T${pad(d.getHours())}:${pad(d.getMinutes())}`;
    }

    function openConcaMatchModal(editMatch = null) {
      const modal = document.getElementById('conca-match-modal');
      document.getElementById('conca-modal-title').textContent = editMatch ? 'Editar Partido Concachampions' : 'Agregar Partido Concachampions';
      document.getElementById('conca-edit-id').value = editMatch ? editMatch.id : '';
      document.getElementById('conca-inp-round').value = editMatch ? editMatch.round : '';
      document.getElementById('conca-inp-rival').value = editMatch ? editMatch.rival : '';
      document.getElementById('conca-inp-date').value = editMatch ? editMatch.date : '';
      document.getElementById('conca-inp-time').value = editMatch ? editMatch.time : '';
      document.getElementById('conca-inp-cond').value = editMatch ? (editMatch.condition || 'Local') : 'Local';
      document.getElementById('conca-inp-stadium').value = editMatch ? editMatch.stadium : 'E.O.U.';
      document.getElementById('conca-inp-kickoff').value = editMatch ? formatKickoffForInput(editMatch.kickoff) : '';
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConcaMatchModal() {
      const modal = document.getElementById('conca-match-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function initEvents() {
      // Refrescar pantalla diferida cuando el usuario sale de un input
      document.addEventListener('focusout', () => {
        if (pendingRender) {
          setTimeout(() => {
            if (pendingRender && !isUserTypingInMain()) {
              pendingRender = false;
              renderAll();
            }
          }, 120);
        }
      });

      document.getElementById('btn-close-cloud-error').addEventListener('click', hideCloudErrorBanner);

      // Pestañas principales
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.activeTab = btn.dataset.tab;
          renderAll();
        });
      });

      // Filtro Tabla General
      document.querySelectorAll('.dash-filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.dashboardFilter = btn.dataset.filter;
          renderDashboard();
        });
      });

      // Triggers de login
      document.getElementById('btn-open-auth').addEventListener('click', () => openAuthModal('player'));
      document.getElementById('btn-banner-login').addEventListener('click', () => openAuthModal('player'));
      document.getElementById('btn-preseason-login').addEventListener('click', () => openAuthModal('player'));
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
        saveSessionToStorage();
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
        saveSessionToStorage();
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
        saveSessionToStorage();
        closeAuthModal();
        renderAll();
        showToast('Sesión de Administrador iniciada.');
      });

      // Tecla Enter en campos de PIN
      document.getElementById('login-player-pin').addEventListener('keydown', (e) => {
        if (e.key === 'Enter') { e.preventDefault(); document.getElementById('btn-login-player').click(); }
      });
      document.getElementById('login-admin-pin').addEventListener('keydown', (e) => {
        if (e.key === 'Enter') { e.preventDefault(); document.getElementById('btn-login-admin').click(); }
      });

      // Copiar Tabla a WhatsApp
      document.getElementById('btn-copy-whatsapp').addEventListener('click', () => {
        let text = '';
        if (state.dashboardFilter === 'liga') {
          const a = computeLigaAnalytics();
          text = `🐾 *QUINIELA PUMAS CLAUSURA 2027* 🐾\n📊 Jornadas: ${a.playedCount}/17 | Pumas: ${a.pumasRealPts} pts\n\n`;
          a.rows.forEach((r, idx) => {
            const medal = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : `${idx + 1}.`;
            text += `${medal} *${r.participant.name}* — *${r.totalPts} pts* (🎯${r.exactCount} | ✅${r.outcomeCount}${r.bonusPts > 0 ? ' | +6 Bono' : ''})\n`;
          });
        } else if (state.dashboardFilter === 'conca') {
          const c = computeConcaAnalytics();
          text = `🌎 *QUINIELA PUMAS — CONCACHAMPIONS 2027* 🐾\n📊 Partidos: ${c.playedCount}/${c.totalMatches}\n\n`;
          c.rows.forEach((r, idx) => {
            const medal = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : `${idx + 1}.`;
            text += `${medal} *${r.participant.name}* — *${r.totalPts} pts* (🎯${r.exactCount} | ✅${r.outcomeCount})\n`;
          });
        } else {
          const comb = computeCombinedAnalytics();
          text = `🏆 *QUINIELA PUMAS 2027 — TABLA COMBINADA* 🐾\n🇲🇽 Liga MX + 🌎 Concachampions\n\n`;
          comb.rows.forEach((r, idx) => {
            const medal = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : `${idx + 1}.`;
            text += `${medal} *${r.participant.name}* — *${r.totalPts} pts* (Liga: ${r.ligaPts} | Conca: ${r.concaPts})\n`;
          });
        }
        copyTextToClipboard(text, 'Tabla copiada para WhatsApp.');
      });

      // Pretemporada: controles Admin
      document.getElementById('preseason-admin-player').addEventListener('change', (e) => {
        state.adminPreseasonPlayerId = e.target.value;
        renderPretemporada();
      });
      document.getElementById('btn-preseason-toggle-lock').addEventListener('click', async () => {
        const currentlyLocked = isPreseasonLockedEffective();
        if (currentlyLocked) {
          state.config.preseasonLocked = false;
          state.config.preseasonForceOpen = true;
        } else {
          state.config.preseasonLocked = true;
          state.config.preseasonForceOpen = false;
        }
        const ok = await saveConfigToCloud();
        if (ok) showToast(isPreseasonLockedEffective() ? 'Pretemporada bloqueada 🔒' : 'Pretemporada abierta 🔓');
      });

      // Jornadas Liga MX: controles Admin
      document.getElementById('btn-admin-save-real').addEventListener('click', async () => {
        const pv = document.getElementById('admin-real-pumas').value;
        const rv = document.getElementById('admin-real-rival').value;
        if (pv === '' || rv === '') { showToast('Ingresa ambos marcadores.', 'error'); return; }
        const gp = Number(pv), gr = Number(rv);
        if (!isValidScorePair(gp, gr)) { showToast('Marcador inválido (enteros entre 0 y 20).', 'error'); return; }
        state.matchesData.realScores[state.selectedMatchId] = { pumas: gp, rival: gr };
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
        const currentlyClosed = getMatchStatus(mid) === 'closed';
        state.matchesData.closedMatches[mid] = !currentlyClosed;
        const ok = await saveMatchesToCloud();
        if (ok) showToast(`Jornada ${mid} ${state.matchesData.closedMatches[mid] ? 'cerrada' : 'abierta'}.`);
      });

      // Concachampions: Agregar / Editar / Eliminar partidos
      document.getElementById('btn-conca-add-manual').addEventListener('click', () => openConcaMatchModal(null));
      document.getElementById('conca-modal-close').addEventListener('click', closeConcaMatchModal);
      document.getElementById('conca-modal-cancel').addEventListener('click', closeConcaMatchModal);

      document.getElementById('btn-conca-add-octavos').addEventListener('click', async () => {
        const exists = state.conca.matches.some(m => m.round.toLowerCase().includes('octavos'));
        if (exists) { showToast('Ya agregaste la serie de Octavos.', 'info'); return; }
        const id1 = `c_${Date.now()}_1`;
        const id2 = `c_${Date.now()}_2`;
        state.conca.matches.push(
          { id: id1, round: 'Octavos · Ida',    date: 'Mar 10 Mar', time: '20:00 H', kickoff: '2027-03-10T20:00:00-06:00', condition: 'Local',  stadium: 'E.O.U.',       rival: 'Toluca' },
          { id: id2, round: 'Octavos · Vuelta', date: 'Mar 17 Mar', time: '20:00 H', kickoff: '2027-03-17T20:00:00-06:00', condition: 'Visita', stadium: 'Nemesio Diez', rival: 'Toluca' }
        );
        state.selectedConcaMatchId = id1;
        const ok = await saveConcaPartialToCloud({ matches: state.conca.matches }, 'Octavos Concachampions');
        if (ok) showToast('Serie de Octavos vs Toluca agregada.');
      });

      document.getElementById('btn-conca-edit-match').addEventListener('click', () => {
        const m = state.conca.matches.find(x => x.id === state.selectedConcaMatchId);
        if (m) openConcaMatchModal(m);
      });

      document.getElementById('conca-modal-save').addEventListener('click', async () => {
        const editId = document.getElementById('conca-edit-id').value;
        const round = document.getElementById('conca-inp-round').value.trim();
        const rival = document.getElementById('conca-inp-rival').value.trim();
        const date = document.getElementById('conca-inp-date').value.trim() || 'Por definir';
        const time = document.getElementById('conca-inp-time').value.trim() || 'Por definir';
        const condition = document.getElementById('conca-inp-cond').value;
        const stadium = document.getElementById('conca-inp-stadium').value.trim() || 'Por definir';
        const kickoffRaw = document.getElementById('conca-inp-kickoff').value;
        const kickoff = kickoffRaw ? new Date(kickoffRaw).toISOString() : '';

        if (!round || !rival) { showToast('Completa la ronda y el rival.', 'error'); return; }

        if (editId) {
          const target = state.conca.matches.find(m => m.id === editId);
          if (target) {
            Object.assign(target, { round, rival, date, time, condition, stadium });
            if (kickoff) target.kickoff = kickoff;
            else delete target.kickoff;
          }
        } else {
          const newId = `c_${Date.now()}`;
          const newMatch = { id: newId, round, rival, date, time, condition, stadium };
          if (kickoff) newMatch.kickoff = kickoff;
          state.conca.matches.push(newMatch);
          state.selectedConcaMatchId = newId;
        }
        closeConcaMatchModal();
        const ok = await saveConcaPartialToCloud({ matches: state.conca.matches }, 'partido Concachampions');
        if (ok) showToast(editId ? 'Partido actualizado.' : 'Nuevo partido agregado.');
      });

      document.getElementById('btn-conca-delete-match').addEventListener('click', () => {
        if (state.conca.matches.length <= 1) { showToast('Debe quedar al menos 1 partido.', 'error'); return; }
        const m = state.conca.matches.find(x => x.id === state.selectedConcaMatchId);
        showConfirmModal(
          'Eliminar partido de Concachampions',
          `¿Seguro que quieres eliminar "${m.round} vs ${m.rival}"?`,
          async () => {
            state.conca.matches = state.conca.matches.filter(x => x.id !== m.id);
            state.selectedConcaMatchId = state.conca.matches[0].id;
            const ok = await saveConcaPartialToCloud({ matches: state.conca.matches }, 'eliminar partido');
            if (ok) showToast('Partido eliminado.', 'info');
          }
        );
      });

      // Marcador oficial y cierre de Concachampions
      document.getElementById('btn-conca-save-real').addEventListener('click', async () => {
        const pv = document.getElementById('conca-admin-real-pumas').value;
        const rv = document.getElementById('conca-admin-real-rival').value;
        if (pv === '' || rv === '') { showToast('Ingresa ambos marcadores.', 'error'); return; }
        const gp = Number(pv), gr = Number(rv);
        if (!isValidScorePair(gp, gr)) { showToast('Marcador inválido (enteros entre 0 y 20).', 'error'); return; }
        const mid = state.selectedConcaMatchId;
        state.conca.realScores[mid] = { pumas: gp, rival: gr };
        state.conca.closedMatches[mid] = true;
        const ok = await saveConcaPartialToCloud({
          realScores: { [mid]: { pumas: gp, rival: gr } },
          closedMatches: { [mid]: true }
        }, 'marcador Concachampions');
        if (ok) showToast('Marcador oficial de Concachampions guardado.');
      });

      document.getElementById('btn-conca-clear-real').addEventListener('click', async () => {
        const mid = state.selectedConcaMatchId;
        delete state.conca.realScores[mid];
        const ok = await saveConcaPartialToCloud({
          realScores: { [mid]: deleteField() }
        }, 'marcador Concachampions');
        if (ok) showToast('Marcador oficial borrado.', 'info');
      });

      document.getElementById('btn-conca-toggle-close').addEventListener('click', async () => {
        const mid = state.selectedConcaMatchId;
        const nextClosed = getConcaMatchStatus(mid) !== 'closed';
        state.conca.closedMatches[mid] = nextClosed;
        const ok = await saveConcaPartialToCloud({
          closedMatches: { [mid]: nextClosed }
        }, 'cierre Concachampions');
        if (ok) showToast(nextClosed ? 'Partido cerrado 🔒' : 'Partido abierto 🔓');
      });

      // Panel Admin toggles & acciones
      document.getElementById('admin-toggle-preseason').addEventListener('change', async (e) => {
        if (e.target.checked) {
          state.config.preseasonLocked = true;
          state.config.preseasonForceOpen = false;
        } else {
          state.config.preseasonLocked = false;
          state.config.preseasonForceOpen = true;
        }
        const ok = await saveConfigToCloud();
        if (ok) showToast(e.target.checked ? 'Pretemporada bloqueada 🔒' : 'Pretemporada abierta 🔓');
      });

      document.getElementById('admin-toggle-hide').addEventListener('change', async (e) => {
        state.config.hideOpenPredictions = e.target.checked;
        const ok = await saveConfigToCloud();
        if (ok) showToast('Configuración Anti-Copia actualizada.');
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
        let text = `🔐 *ACCESOS QUINIELA PUMAS CLAUSURA 2027*\n🌐 https://ebecerraqn.github.io/quiniela-pumas-2027/\n\n`;
        state.config.participants.forEach(p => { text += `• *${p.name}*: PIN \`${p.pin}\`\n`; });
        copyTextToClipboard(text, 'Accesos copiados para WhatsApp.');
      });

      document.getElementById('btn-admin-export').addEventListener('click', () => {
        const backup = {
          exportedAt: new Date().toISOString(),
          config: state.config,
          preseasonPicks: state.preseasonPicks,
          matchesData: state.matchesData,
          predictions: state.predictions,
          conca: state.conca
        };
        const blob = new Blob([JSON.stringify(backup, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `respaldo_quiniela_pumas_2027.json`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('Respaldo JSON descargado.');
      });

      document.getElementById('btn-admin-reset').addEventListener('click', () => {
        showConfirmModal(
          'Reiniciar resultados y pronósticos',
          'Se borrarán los marcadores oficiales y pronósticos exactos de Liga MX. Los nombres, PINs y tu Pretemporada se mantendrán intactos.',
          async () => {
            state.matchesData = { realScores: {}, closedMatches: {} };
            state.predictions = {};
            await saveMatchesToCloud();
            if (db && cloudReady) {
              await setDoc(getPredictionsDocRef(), {});
            }
            showToast('Resultados y pronósticos reiniciados.', 'info');
          }
        );
      });
    }

    // Bootstrap inmediato
    window.addEventListener('DOMContentLoaded', () => {
      restoreSessionFromStorage();
      initEvents();
      renderAll();
      initFirebase();
      // Revisión automática cada minuto para cierres por hora de inicio
      setInterval(() => scheduleRender(), 60000);
    });
  </script>
</body>
</html>
