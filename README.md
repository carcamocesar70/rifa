<!DOCTYPE html>
<html lang="es" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>Gran Rifa Navideña • iPhone 18 Pro Max (256 GB)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            obsidian: '#070A12',
            card: '#101624',
            gold: { 300: '#FDE047', 400: '#FACC15', 500: '#EAB308', 600: '#CA8A04' }
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #070A12;
      color: #F9FAFB;
      -webkit-tap-highlight-color: transparent;
      padding-bottom: env(safe-area-inset-bottom);
    }
    .gold-gradient {
      background: linear-gradient(135deg, #FEF08A 0%, #FACC15 45%, #CA8A04 100%);
    }
    .gold-text {
      background: linear-gradient(135deg, #FEF08A 0%, #FACC15 50%, #D97706 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="min-h-screen flex flex-col font-sans antialiased selection:bg-yellow-500/30">

  <!-- Toast flotante -->
  <div id="toast-box" class="fixed top-3 left-1/2 -translate-x-1/2 z-50 w-[92%] max-w-sm flex flex-col gap-2 pointer-events-none"></div>

  <!-- Header Sticky -->
  <header class="sticky top-0 z-30 bg-[#070A12]/90 backdrop-blur-lg border-b border-yellow-500/20 px-3.5 py-2.5">
    <div class="max-w-3xl mx-auto flex items-center justify-between gap-2">
      <div class="min-w-0">
        <div class="flex items-center gap-1.5">
          <span class="text-base">🎄</span>
          <h1 class="text-xs sm:text-sm font-black tracking-tight gold-text truncate">
            GRAN RIFA NAVIDEÑA • iPhone 18 Pro Max (256 GB)
          </h1>
        </div>
        <p class="text-[11px] text-gray-400 truncate mt-0.5">
          Jueves 24 de Dic • Triple Gana 4:00 PM (2 últimos dígitos sin signo)
        </p>
      </div>

      <div class="flex items-center gap-1.5 shrink-0">
        <!-- Estado Google Sheets -->
        <div id="sync-badge" class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-full bg-gray-900 border border-gray-800 text-[11px] font-semibold text-gray-300">
          <span id="sync-dot" class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
          <span id="sync-label" class="hidden sm:inline">Conectando...</span>
        </div>

        <!-- Botón Candado Edición / PIN -->
        <button id="lock-btn" onclick="toggleEditLock()" class="p-2 rounded-xl bg-gray-900 hover:bg-gray-800 border border-gray-700 text-xs font-bold transition flex items-center gap-1" title="Bloquear/Desbloquear edición">
          <span id="lock-icon">🔓</span>
        </button>

        <!-- Botón Refrescar Manual -->
        <button onclick="fetchTicketsFromSheets(true)" class="p-2 rounded-xl bg-gray-900 hover:bg-gray-800 border border-gray-700 text-xs font-bold text-yellow-400 active:scale-90 transition" title="Sincronizar con Google Sheets">
          <span id="refresh-icon" class="inline-block">🔄</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Contenido Principal -->
  <main class="flex-1 max-w-3xl w-full mx-auto px-3.5 pt-3.5 pb-24 space-y-4">

    <!-- Banner de Aviso de Permisos Google Apps Script (solo si falla la conexión externa) -->
    <div id="gas-help-banner" class="hidden bg-amber-500/10 border border-amber-500/40 rounded-2xl p-3 text-xs text-amber-200 flex items-start justify-between gap-2.5">
      <div class="space-y-1">
        <p class="font-bold text-amber-300">⚠️ No se pudo leer Google Sheets directamente</p>
        <p class="text-[11px] text-amber-100/80">
          Si estás en <strong>Vercel</strong>, verifica en tu Google Sheets (<em>Extensiones → Apps Script → Implementar → Administrar implementaciones</em>) que <strong>"Quién tiene acceso"</strong> esté en <strong>"Cualquier usuario"</strong>.
        </p>
      </div>
      <button onclick="document.getElementById('gas-help-banner').classList.add('hidden')" class="text-amber-300 font-bold px-1.5 py-0.5 rounded hover:bg-amber-500/20">✕</button>
    </div>

    <!-- ==================== VISTA 1: TABLERO (00–99) ==================== -->
    <section id="view-tablero" class="space-y-3.5">

      <!-- KPIs Compactos en Vivo -->
      <div class="grid grid-cols-3 gap-2">
        <div class="bg-[#101624] border border-emerald-500/30 rounded-2xl p-2.5">
          <span class="text-[10px] uppercase tracking-wider text-gray-400 block">Pagados</span>
          <div class="flex items-baseline justify-between mt-0.5">
            <span id="kpi-paid" class="text-xl sm:text-2xl font-black text-emerald-400">0<span class="text-xs text-gray-500 font-semibold">/100</span></span>
            <span id="kpi-paid-usd" class="text-xs font-extrabold text-emerald-300">$0</span>
          </div>
        </div>

        <div class="bg-[#101624] border border-amber-500/30 rounded-2xl p-2.5">
          <span class="text-[10px] uppercase tracking-wider text-gray-400 block">Apartados</span>
          <div class="flex items-baseline justify-between mt-0.5">
            <span id="kpi-reserved" class="text-xl sm:text-2xl font-black text-amber-400">0</span>
            <span id="kpi-avail" class="text-[11px] font-semibold text-gray-400">100 libres</span>
          </div>
        </div>

        <div class="bg-gradient-to-br from-yellow-500/15 to-amber-600/10 border border-yellow-500/40 rounded-2xl p-2.5">
          <span class="text-[10px] uppercase tracking-wider text-yellow-200/80 block">Ganancia Proy.</span>
          <div class="flex items-baseline justify-between mt-0.5">
            <span id="kpi-net" class="text-lg sm:text-xl font-black text-yellow-400">-$1,500</span>
          </div>
        </div>
      </div>

      <!-- Barra de Progreso hacia Mínimo 80 y Total 100 -->
      <div class="bg-[#101624] border border-gray-800/90 rounded-2xl p-3 space-y-2">
        <div class="flex items-center justify-between text-[11px]">
          <span id="kpi-min-status" class="font-bold text-yellow-400">Faltan 80 para mínimo</span>
          <span id="kpi-pct-label" class="font-bold text-emerald-400">0% completado</span>
        </div>
        <div class="relative w-full h-2.5 bg-gray-800 rounded-full overflow-hidden">
          <div id="progress-fill" class="h-full bg-gradient-to-r from-yellow-500 via-emerald-500 to-emerald-400 transition-all duration-500 rounded-full" style="width: 0%"></div>
          <div class="absolute top-0 bottom-0 w-0.5 bg-white/80" style="left: 80%" title="Mínimo 80 boletos"></div>
        </div>
      </div>

      <!-- Barra de Herramientas del Tablero -->
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2 text-[11px] text-gray-400">
          <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-emerald-500/30 border border-emerald-400 inline-block"></span> Pagado</span>
          <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-amber-500/30 border border-amber-400 inline-block"></span> Apartado</span>
          <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded bg-gray-800 border border-gray-700 inline-block"></span> Libre</span>
        </div>

        <button id="multi-btn" onclick="toggleMultiSelect()" class="px-3 py-1.5 rounded-xl bg-yellow-500/15 hover:bg-yellow-500/25 border border-yellow-500/40 text-yellow-300 text-xs font-extrabold transition flex items-center gap-1.5">
          <span>☑️</span> <span id="multi-btn-text">Selección Múltiple</span>
        </button>
      </div>

      <!-- Barra Flotante de Selección Múltiple -->
      <div id="multi-bar" class="hidden sticky top-[58px] z-20 bg-gray-900/95 backdrop-blur-md border border-yellow-400/60 rounded-2xl p-3 shadow-xl flex items-center justify-between gap-2">
        <div class="min-w-0">
          <div class="text-xs font-extrabold text-yellow-300" id="multi-count">0 seleccionados</div>
          <div class="text-[11px] text-gray-300 font-mono truncate" id="multi-list"></div>
        </div>
        <div class="flex items-center gap-1.5 shrink-0">
          <button onclick="clearMultiSelect()" class="px-2.5 py-2 rounded-xl bg-gray-800 text-gray-300 text-xs font-bold">Limpiar</button>
          <button onclick="openBulkModal()" class="px-3.5 py-2 rounded-xl gold-gradient text-gray-950 text-xs font-black shadow">Registrar →</button>
        </div>
      </div>

      <!-- Cuadrícula 10x10 (00 al 99) -->
      <div id="board-grid" class="grid grid-cols-5 sm:grid-cols-10 gap-1.5 sm:gap-2">
        <!-- Renderizado dinámico -->
      </div>
    </section>

    <!-- ==================== VISTA 2: PARTICIPANTES & WHATSAPP ==================== -->
    <section id="view-participantes" class="hidden space-y-3.5">
      <!-- Buscador y Filtros -->
      <div class="bg-[#101624] border border-gray-800 rounded-2xl p-3 space-y-2.5">
        <div class="relative">
          <input type="text" id="search-box" oninput="renderParticipantsList()" placeholder="Buscar por número (ej. 24), nombre o teléfono..." class="w-full bg-gray-900 border border-gray-700 rounded-xl pl-9 pr-3 py-2.5 text-xs text-white placeholder-gray-500 focus:outline-none focus:border-yellow-500" />
          <span class="absolute left-3 top-2.5 text-gray-400 text-xs">🔍</span>
        </div>

        <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar">
          <button onclick="setListFilter('all')" id="lf-all" class="lf-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-yellow-500 text-gray-950 whitespace-nowrap">Todos (100)</button>
          <button onclick="setListFilter('Pagado')" id="lf-Pagado" class="lf-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-gray-900 text-gray-300 whitespace-nowrap">✅ Pagados</button>
          <button onclick="setListFilter('Apartado')" id="lf-Apartado" class="lf-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-gray-900 text-gray-300 whitespace-nowrap">🟡 Apartados</button>
          <button onclick="setListFilter('Disponible')" id="lf-Disponible" class="lf-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-gray-900 text-gray-300 whitespace-nowrap">🟢 Disponibles</button>
        </div>
      </div>

      <!-- Lista de Tarjetas -->
      <div id="participants-cards" class="space-y-2">
        <!-- Renderizado dinámico -->
      </div>
    </section>

    <!-- ==================== VISTA 3: FLYER PNG (ESTADOS WHATSAPP) ==================== -->
    <section id="view-flyer" class="hidden space-y-4">
      <div class="bg-[#101624] border border-gray-800 rounded-2xl p-4 space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h2 class="text-sm font-black text-white">Flyer Actualizado (1080×1920 PNG)</h2>
            <p class="text-xs text-gray-400">Listo para subir a tus Estados de WhatsApp con los números vendidos tachados en vivo.</p>
          </div>
          <label class="flex items-center gap-2 text-xs font-semibold text-gray-300 cursor-pointer bg-gray-900 px-3 py-2 rounded-xl border border-gray-800">
            <input type="checkbox" id="flyer-show-reserved" checked onchange="drawFlyerCanvas()" class="w-4 h-4 accent-yellow-500 rounded" />
            <span>Marcar también Apartados</span>
          </label>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <button onclick="downloadFlyerPNG()" class="w-full py-3 px-4 rounded-xl gold-gradient text-gray-950 font-black text-xs sm:text-sm shadow-lg shadow-yellow-500/20 active:scale-95 transition flex items-center justify-center gap-2">
            <span>⬇️</span> Descargar Flyer Actualizado (PNG)
          </button>
          <button onclick="copyWhatsAppTextList()" class="w-full py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs sm:text-sm active:scale-95 transition flex items-center justify-center gap-2">
            <span>📋</span> Copiar Lista de Disponibles para WhatsApp
          </button>
        </div>

        <div class="flex justify-center bg-black/60 border border-gray-800/80 rounded-2xl p-3">
          <canvas id="flyer-canvas" width="1080" height="1920" class="w-full max-w-[320px] h-auto rounded-xl shadow-2xl border border-yellow-500/30"></canvas>
        </div>
      </div>
    </section>

  </main>

  <!-- Navegación Inferior Fija (Estilo App iPhone) -->
  <nav class="fixed bottom-0 inset-x-0 z-30 bg-[#0A0F1C]/95 backdrop-blur-xl border-t border-gray-800/90 px-2 pt-1.5 pb-2">
    <div class="max-w-3xl mx-auto grid grid-cols-3 gap-1.5">
      <button onclick="switchTab('tablero')" id="nav-tablero" class="nav-tab py-2 px-2 rounded-xl flex flex-col items-center justify-center gap-0.5 bg-yellow-500/15 text-yellow-400 font-extrabold text-[11px] transition">
        <span class="text-base leading-none">🎟️</span>
        <span>Tablero (00–99)</span>
      </button>
      <button onclick="switchTab('participantes')" id="nav-participantes" class="nav-tab py-2 px-2 rounded-xl flex flex-col items-center justify-center gap-0.5 text-gray-400 hover:text-white font-semibold text-[11px] transition">
        <span class="text-base leading-none">📲</span>
        <span>Participantes & WA</span>
      </button>
      <button onclick="switchTab('flyer')" id="nav-flyer" class="nav-tab py-2 px-2 rounded-xl flex flex-col items-center justify-center gap-0.5 text-gray-400 hover:text-white font-semibold text-[11px] transition">
        <span class="text-base leading-none">🖼️</span>
        <span>Flyer PNG</span>
      </button>
    </div>
  </nav>

  <!-- ==================== MODAL / BOTTOM-SHEET DE EDICIÓN ==================== -->
  <div id="edit-modal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-sm flex items-end sm:items-center justify-center">
    <div class="bg-[#101624] border-t sm:border border-gray-700 w-full max-w-lg rounded-t-3xl sm:rounded-3xl p-5 space-y-3.5 max-h-[92vh] overflow-y-auto shadow-2xl">
      <div class="flex items-center justify-between border-b border-gray-800 pb-3">
        <div>
          <span class="text-[10px] uppercase tracking-wider font-bold text-yellow-400">Sincronización Directa • Google Sheets</span>
          <h3 id="modal-title" class="text-lg font-black text-white">Boleto #00</h3>
        </div>
        <button onclick="closeEditModal()" class="w-8 h-8 rounded-full bg-gray-800 text-gray-300 flex items-center justify-center font-bold">✕</button>
      </div>

      <form id="ticket-form" onsubmit="handleSaveTickets(event)" class="space-y-3 text-xs">
        <!-- Estado -->
        <div>
          <label class="block text-[11px] font-bold text-gray-400 mb-1">Estado del Boleto</label>
          <div class="grid grid-cols-3 gap-2">
            <label class="cursor-pointer">
              <input type="radio" name="f-estado" value="Pagado" onchange="recalcModalTotals()" class="peer sr-only" checked />
              <div class="py-2.5 rounded-xl border border-gray-700 bg-gray-900 text-center font-bold text-gray-400 peer-checked:border-emerald-400 peer-checked:bg-emerald-500/20 peer-checked:text-emerald-300 transition">
                ✅ Pagado
              </div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="f-estado" value="Apartado" onchange="recalcModalTotals()" class="peer sr-only" />
              <div class="py-2.5 rounded-xl border border-gray-700 bg-gray-900 text-center font-bold text-gray-400 peer-checked:border-amber-400 peer-checked:bg-amber-500/20 peer-checked:text-amber-300 transition">
                🟡 Apartado
              </div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="f-estado" value="Disponible" onchange="recalcModalTotals()" class="peer sr-only" />
              <div class="py-2.5 rounded-xl border border-gray-700 bg-gray-900 text-center font-bold text-gray-400 peer-checked:border-gray-400 peer-checked:bg-gray-800 peer-checked:text-white transition">
                🟢 Disponible
              </div>
            </label>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <div>
            <label class="block text-[11px] font-semibold text-gray-400 mb-1">Nombre y Apellido *</label>
            <input type="text" id="f-nombre" placeholder="Ej: Carlos Pérez" class="w-full bg-gray-900 border border-gray-700 rounded-xl px-3 py-2.5 text-white focus:outline-none focus:border-yellow-500" />
          </div>
          <div>
            <label class="block text-[11px] font-semibold text-gray-400 mb-1">Teléfono / WhatsApp</label>
            <input type="tel" id="f-telefono" placeholder="Ej: 04141234567" class="w-full bg-gray-900 border border-gray-700 rounded-xl px-3 py-2.5 text-white focus:outline-none focus:border-yellow-500" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <div>
            <label class="block text-[11px] font-semibold text-gray-400 mb-1">Tarifa Aplicada</label>
            <select id="f-tarifa" onchange="recalcModalTotals()" class="w-full bg-gray-900 border border-gray-700 rounded-xl px-3 py-2.5 text-white font-semibold focus:outline-none focus:border-yellow-500">
              <option value="Individual ($25)">Individual ($25)</option>
              <option value="Promo 2x $40 ($20 c/u)">Promo 2x $40 ($20 c/u)</option>
            </select>
          </div>
          <div>
            <label class="block text-[11px] font-semibold text-gray-400 mb-1">Método de Pago</label>
            <select id="f-metodo" class="w-full bg-gray-900 border border-gray-700 rounded-xl px-3 py-2.5 text-white font-semibold focus:outline-none focus:border-yellow-500">
              <option value="Pago Móvil BCV">Pago Móvil BCV</option>
              <option value="Efectivo">Efectivo ($ USD)</option>
              <option value="Zelle">Zelle</option>
              <option value="Binance USDT">Binance USDT</option>
            </select>
          </div>
        </div>

        <!-- Cálculo BCV y Bolívares -->
        <div class="bg-gray-950 border border-gray-800 rounded-xl p-3 space-y-2">
          <div class="flex items-center justify-between">
            <div>
              <span class="text-[10px] text-gray-400 block">Total USD:</span>
              <span id="f-total-usd" class="text-base font-black text-emerald-400">$25.00</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="text-[10px] text-gray-400">Tasa BCV:</span>
              <input type="number" id="f-tasa-bcv" step="0.01" min="0" placeholder="0.00" oninput="onBcvRateChange(this.value)" class="w-20 bg-gray-900 border border-gray-700 rounded-lg px-2 py-1 text-right text-xs font-bold text-gray-200 focus:outline-none focus:border-yellow-500" />
            </div>
          </div>
          <div class="flex items-center justify-between pt-1.5 border-t border-gray-800/80">
            <label for="f-monto-bs" class="text-[11px] font-semibold text-yellow-400">Monto Total en Bs (Editable):</label>
            <input type="number" id="f-monto-bs" step="0.01" min="0" placeholder="0.00" class="w-32 bg-gray-900 border border-yellow-500/40 rounded-lg px-2.5 py-1 text-right text-xs font-bold text-yellow-300 focus:outline-none focus:border-yellow-400" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <div>
            <label class="block text-[11px] font-semibold text-gray-400 mb-1">Fecha / Hora</label>
            <input type="text" id="f-fecha" class="w-full bg-gray-900 border border-gray-700 rounded-xl px-3 py-2 text-white" />
          </div>
          <div>
            <label class="block text-[11px] font-semibold text-gray-400 mb-1">Referencia / Notas</label>
            <input type="text" id="f-referencia" placeholder="Ref. o nota rápida" class="w-full bg-gray-900 border border-gray-700 rounded-xl px-3 py-2 text-white" />
          </div>
        </div>

        <div class="pt-2 flex items-center justify-between gap-2">
          <button type="button" onclick="sendReceiptFromModal()" class="px-3 py-2.5 rounded-xl bg-emerald-600/20 border border-emerald-500/40 text-emerald-300 font-bold text-xs flex items-center gap-1">
            <span>📲</span> WhatsApp
          </button>
          <div class="flex items-center gap-2">
            <button type="button" onclick="closeEditModal()" class="px-3.5 py-2.5 rounded-xl bg-gray-800 text-gray-300 font-bold">Cancelar</button>
            <button type="submit" id="save-submit-btn" class="px-4 py-2.5 rounded-xl gold-gradient text-gray-950 font-black shadow-lg">
              Guardar en Google Sheets
            </button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL PIN DE SEGURIDAD ==================== -->
  <div id="pin-modal" class="fixed inset-0 z-50 hidden bg-black/85 backdrop-blur-md flex items-center justify-center p-4">
    <div class="bg-[#101624] border border-yellow-500/40 w-full max-w-xs rounded-3xl p-5 space-y-4 text-center shadow-2xl">
      <div class="w-12 h-12 rounded-2xl bg-yellow-500/15 border border-yellow-500/40 flex items-center justify-center text-2xl mx-auto">🔐</div>
      <div>
        <h3 id="pin-modal-title" class="text-base font-black text-white">Desbloquear Edición</h3>
        <p id="pin-modal-desc" class="text-xs text-gray-400 mt-1">Ingresa tu PIN de 4 dígitos para editar boletos.</p>
      </div>
      <input type="password" id="pin-input" inputmode="numeric" maxlength="4" pattern="[0-9]*" placeholder="••••" class="w-36 mx-auto block bg-gray-950 border-2 border-yellow-500/50 rounded-2xl py-2.5 text-center text-2xl font-black tracking-[0.4em] text-yellow-400 focus:outline-none focus:border-yellow-400" />
      <div class="flex gap-2">
        <button onclick="closePinModal()" class="flex-1 py-2.5 rounded-xl bg-gray-800 text-gray-300 text-xs font-bold">Cancelar</button>
        <button onclick="submitPinModal()" class="flex-1 py-2.5 rounded-xl gold-gradient text-gray-950 text-xs font-black">Confirmar</button>
      </div>
      <button id="pin-reset-link" onclick="clearSavedPin()" class="hidden text-[11px] text-gray-500 underline">Restablecer PIN</button>
    </div>
  </div>

  <script>
    // ==================== CONSTANTES Y ESTADO EN VIVO ====================
    const APPS_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbxreGvZZN1KYdBX2ndkUPBySXcdzfxl41etaYnvc5H0Q3XJwTk5JopWzJTYEEEUlmXB/exec';
    const PRIZE_ESTIMATED_COST = 1500;
    const MIN_TICKETS_TARGET = 80;
    const PIN_STORAGE_KEY = 'rifa_admin_pin_v1';
    const BCV_STORAGE_KEY = 'rifa_last_bcv_rate_v1';
    const CACHE_STORAGE_KEY = 'rifa_tickets_cache_v1';

    let tickets = loadCachedTickets() || Array.from({ length: 100 }, (_, i) => ({
      numero: String(i).padStart(2, '0'),
      nombre: '',
      telefono: '',
      estado: 'Disponible',
      metodo: '',
      tarifa: 'Individual ($25)',
      montoUsd: 0,
      montoBs: 0,
      fecha: '',
      referencia: ''
    }));

    let isLocked = Boolean(localStorage.getItem(PIN_STORAGE_KEY));
    let multiSelectMode = false;
    let selectedNumbers = new Set();
    let editingNumbers = [];
    let currentListFilter = 'all';

    function loadCachedTickets() {
      try {
        const raw = localStorage.getItem(CACHE_STORAGE_KEY);
        if (!raw) return null;
        const parsed = JSON.parse(raw);
        return Array.isArray(parsed) && parsed.length === 100 ? parsed : null;
      } catch (_) {
        return null;
      }
    }

    function saveCachedTickets() {
      try {
        localStorage.setItem(CACHE_STORAGE_KEY, JSON.stringify(tickets));
      } catch (_) {}
    }

    function showToast(msg, type = 'success') {
      const box = document.getElementById('toast-box');
      if (!box) return;
      const el = document.createElement('div');
      const colors = type === 'error'
        ? 'bg-red-950/95 border-red-500/60 text-red-200'
        : 'bg-gray-900/95 border-yellow-500/50 text-yellow-200';
      el.className = `px-3.5 py-2.5 rounded-2xl border text-xs font-bold shadow-xl backdrop-blur-md transition-all ${colors}`;
      el.textContent = msg;
      box.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 300);
      }, 3200);
    }

    function setSyncState(state, text) {
      const dot = document.getElementById('sync-dot');
      const label = document.getElementById('sync-label');
      const refreshIcon = document.getElementById('refresh-icon');
      if (!dot || !label) return;
      dot.className = 'w-2 h-2 rounded-full';
      if (state === 'syncing') {
        dot.classList.add('bg-amber-400', 'animate-pulse');
        if (refreshIcon) refreshIcon.classList.add('animate-spin');
      } else if (state === 'connected') {
        dot.classList.add('bg-emerald-400');
        if (refreshIcon) refreshIcon.classList.remove('animate-spin');
      } else {
        dot.classList.add('bg-amber-500');
        if (refreshIcon) refreshIcon.classList.remove('animate-spin');
      }
      label.textContent = text;
    }

    // ==================== RENDERIZADO PRINCIPAL DEL TABLERO Y KPIS ====================
    function refreshUI() {
      updateKPIs();
      renderBoardGrid();
      renderParticipantsList();
      drawFlyerCanvas();
      updateLockUI();
    }

    function updateKPIs() {
      let paidCount = 0;
      let paidUsd = 0;
      let reservedCount = 0;
      let availCount = 0;

      tickets.forEach(t => {
        if (t.estado === 'Pagado') {
          paidCount++;
          const unit = Number(t.montoUsd) > 0
            ? Number(t.montoUsd)
            : (String(t.tarifa).includes('Promo') ? 20 : 25);
          paidUsd += unit;
        } else if (t.estado === 'Apartado') {
          reservedCount++;
        } else {
          availCount++;
        }
      });

      const netProy = paidUsd - PRIZE_ESTIMATED_COST;
      const faltanMin = Math.max(0, MIN_TICKETS_TARGET - paidCount);
      const pct = Math.round((paidCount / 100) * 100);

      const elPaid = document.getElementById('kpi-paid');
      const elPaidUsd = document.getElementById('kpi-paid-usd');
      const elRes = document.getElementById('kpi-reserved');
      const elAvail = document.getElementById('kpi-avail');
      const elNet = document.getElementById('kpi-net');
      const elMin = document.getElementById('kpi-min-status');
      const elPct = document.getElementById('kpi-pct-label');
      const elBar = document.getElementById('progress-fill');

      if (elPaid) elPaid.innerHTML = `${paidCount}<span class="text-xs text-gray-500 font-semibold">/100</span>`;
      if (elPaidUsd) elPaidUsd.textContent = `$${paidUsd.toLocaleString('en-US')}`;
      if (elRes) elRes.textContent = reservedCount;
      if (elAvail) elAvail.textContent = `${availCount} libres`;
      if (elNet) {
        elNet.textContent = netProy >= 0
          ? `+$${netProy.toLocaleString('en-US')}`
          : `-$${Math.abs(netProy).toLocaleString('en-US')}`;
        elNet.className = `text-lg sm:text-xl font-black ${netProy >= 0 ? 'text-emerald-400' : 'text-yellow-400'}`;
      }
      if (elMin) {
        elMin.textContent = faltanMin === 0
          ? '✅ ¡Meta mínima de 80 alcanzada!'
          : `Faltan ${faltanMin} para mínimo (80)`;
      }
      if (elPct) elPct.textContent = `${pct}% completado`;
      if (elBar) elBar.style.width = `${pct}%`;
    }

    function renderBoardGrid() {
      const grid = document.getElementById('board-grid');
      if (!grid) return;
      grid.innerHTML = tickets.map(t => {
        const isSelected = selectedNumbers.has(t.numero);
        let cardCls = 'bg-[#101624] border-gray-800 hover:border-yellow-500/60 text-white';
        let badgeHtml = '<span class="text-[9px] text-gray-500 truncate w-full text-center">Libre</span>';

        if (t.estado === 'Pagado') {
          cardCls = 'bg-emerald-950/50 border-emerald-500/60 text-emerald-200';
          badgeHtml = `<span class="text-[9px] font-semibold text-emerald-300 truncate w-full text-center">${escapeHtml(t.nombre || 'Pagado')}</span>`;
        } else if (t.estado === 'Apartado') {
          cardCls = 'bg-amber-950/50 border-amber-500/60 text-amber-200';
          badgeHtml = `<span class="text-[9px] font-semibold text-amber-300 truncate w-full text-center">${escapeHtml(t.nombre || 'Apartado')}</span>`;
        }

        if (isSelected) {
          cardCls += ' ring-2 ring-yellow-400 border-yellow-400 scale-[1.03]';
        }

        return `
          <button type="button" onclick="onTicketClick('${t.numero}')"
            class="aspect-square rounded-2xl border p-1.5 flex flex-col items-center justify-center gap-0.5 transition active:scale-95 select-none ${cardCls}">
            <span class="text-base sm:text-lg font-black leading-none tracking-tight">${t.numero}</span>
            ${badgeHtml}
          </button>
        `;
      }).join('');
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // ==================== INTERACCIÓN CON BOLETOS Y MODAL ====================
    function onTicketClick(num) {
      if (multiSelectMode) {
        if (selectedNumbers.has(num)) selectedNumbers.delete(num);
        else selectedNumbers.add(num);
        updateMultiBar();
        renderBoardGrid();
        return;
      }
      if (isLocked) {
        openPinModal('unlock');
        return;
      }
      openEditModal([num]);
    }

    function toggleMultiSelect() {
      if (!multiSelectMode && isLocked) {
        openPinModal('unlock');
        return;
      }
      multiSelectMode = !multiSelectMode;
      selectedNumbers.clear();
      const btn = document.getElementById('multi-btn');
      const txt = document.getElementById('multi-btn-text');
      if (multiSelectMode) {
        btn.classList.add('bg-yellow-500', 'text-gray-950');
        btn.classList.remove('bg-yellow-500/15', 'text-yellow-300');
        txt.textContent = 'Cancelar Selección';
      } else {
        btn.classList.remove('bg-yellow-500', 'text-gray-950');
        btn.classList.add('bg-yellow-500/15', 'text-yellow-300');
        txt.textContent = 'Selección Múltiple';
      }
      updateMultiBar();
      renderBoardGrid();
    }

    function clearMultiSelect() {
      selectedNumbers.clear();
      updateMultiBar();
      renderBoardGrid();
    }

    function updateMultiBar() {
      const bar = document.getElementById('multi-bar');
      const countEl = document.getElementById('multi-count');
      const listEl = document.getElementById('multi-list');
      if (!bar) return;
      if (!multiSelectMode || selectedNumbers.size === 0) {
        bar.classList.add('hidden');
        return;
      }
      bar.classList.remove('hidden');
      const sorted = Array.from(selectedNumbers).sort();
      const isPromo = sorted.length >= 2 && sorted.length % 2 === 0;
      const total = isPromo ? sorted.length * 20 : sorted.length * 25;
      countEl.textContent = `${sorted.length} seleccionado(s) • Total: $${total}${isPromo ? ' (Promo 2x $40)' : ''}`;
      listEl.textContent = sorted.map(n => `#${n}`).join(', ');
    }

    function openBulkModal() {
      if (selectedNumbers.size === 0) return;
      openEditModal(Array.from(selectedNumbers).sort());
    }

    function openEditModal(nums) {
      editingNumbers = nums;
      const first = tickets[parseInt(nums[0], 10)];
      document.getElementById('modal-title').textContent = nums.length === 1
        ? `Boleto #${nums[0]}`
        : `Boletos: ${nums.map(n => '#' + n).join(', ')} (${nums.length})`;

      const defaultEstado = first.estado === 'Disponible' ? 'Pagado' : first.estado;
      document.querySelectorAll('input[name="f-estado"]').forEach(r => {
        r.checked = r.value === defaultEstado;
      });

      document.getElementById('f-nombre').value = first.nombre || '';
      document.getElementById('f-telefono').value = first.telefono || '';
      const autoTarifa = nums.length >= 2 && nums.length % 2 === 0
        ? 'Promo 2x $40 ($20 c/u)'
        : (first.tarifa || 'Individual ($25)');
      document.getElementById('f-tarifa').value = autoTarifa;
      document.getElementById('f-metodo').value = first.metodo || 'Pago Móvil BCV';

      const savedBcv = localStorage.getItem(BCV_STORAGE_KEY) || '';
      document.getElementById('f-tasa-bcv').value = savedBcv;
      document.getElementById('f-monto-bs').value = first.montoBs ? (first.montoBs * nums.length).toFixed(2) : '';

      const nowStr = new Date().toLocaleString('es-VE', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' });
      document.getElementById('f-fecha').value = first.fecha || nowStr;
      document.getElementById('f-referencia').value = first.referencia || '';

      recalcModalTotals(Boolean(first.montoBs));
      document.getElementById('edit-modal').classList.remove('hidden');
    }

    function closeEditModal() {
      document.getElementById('edit-modal').classList.add('hidden');
    }

    function recalcModalTotals(preserveBs = false) {
      const estado = document.querySelector('input[name="f-estado"]:checked')?.value || 'Pagado';
      const tarifa = document.getElementById('f-tarifa').value;
      const unitUsd = estado === 'Disponible' ? 0 : (tarifa.includes('Promo') ? 20 : 25);
      const totalUsd = unitUsd * editingNumbers.length;
      document.getElementById('f-total-usd').textContent = `$${totalUsd.toFixed(2)}`;

      const bcv = parseFloat(document.getElementById('f-tasa-bcv').value);
      if (!preserveBs && bcv > 0) {
        document.getElementById('f-monto-bs').value = totalUsd > 0 ? (totalUsd * bcv).toFixed(2) : '';
      }
    }

    function onBcvRateChange(val) {
      try { localStorage.setItem(BCV_STORAGE_KEY, val); } catch (_) {}
      recalcModalTotals(false);
    }

    async function handleSaveTickets(e) {
      e.preventDefault();
      const estado = document.querySelector('input[name="f-estado"]:checked')?.value || 'Pagado';
      const nombre = document.getElementById('f-nombre').value.trim();
      const telefono = document.getElementById('f-telefono').value.trim();
      const tarifa = document.getElementById('f-tarifa').value;
      const metodo = document.getElementById('f-metodo').value;
      const totalBs = parseFloat(document.getElementById('f-monto-bs').value) || 0;
      const unitBs = editingNumbers.length > 0 ? Number((totalBs / editingNumbers.length).toFixed(2)) : 0;
      const fecha = document.getElementById('f-fecha').value.trim();
      const referencia = document.getElementById('f-referencia').value.trim();

      const updates = editingNumbers.map(num => {
        const idx = parseInt(num, 10);
        const unitUsd = estado === 'Pagado' ? (tarifa.includes('Promo') ? 20 : 25) : 0;
        const updated = estado === 'Disponible'
          ? {
              numero: num,
              nombre: '',
              telefono: '',
              estado: 'Disponible',
              metodo: '',
              tarifa: 'Individual ($25)',
              montoUsd: 0,
              montoBs: 0,
              fecha: '',
              referencia: ''
            }
          : {
              numero: num,
              nombre,
              telefono,
              estado,
              metodo,
              tarifa,
              montoUsd: unitUsd,
              montoBs: unitBs,
              fecha,
              referencia
            };
        tickets[idx] = updated;
        return updated;
      });

      saveCachedTickets();
      refreshUI();
      closeEditModal();
      if (multiSelectMode) toggleMultiSelect();

      setSyncState('syncing', 'Guardando en Sheets...');
      try {
        await fetch(APPS_SCRIPT_URL, {
          method: 'POST',
          mode: 'no-cors',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: JSON.stringify({ updates })
        });
        setSyncState('connected', 'Sincronizado');
        showToast(`✅ ${updates.length} boleto(s) guardado(s)`);
      } catch (_) {
        setSyncState('error', 'Guardado local');
        showToast('Guardado localmente (revisa conexión)', 'error');
      }
    }

    // ==================== NAVEGACIÓN, PARTICIPANTES Y WHATSAPP ====================
    function switchTab(tab) {
      ['tablero', 'participantes', 'flyer'].forEach(t => {
        document.getElementById(`view-${t}`).classList.toggle('hidden', t !== tab);
        const navBtn = document.getElementById(`nav-${t}`);
        if (t === tab) {
          navBtn.className = 'nav-tab py-2 px-2 rounded-xl flex flex-col items-center justify-center gap-0.5 bg-yellow-500/15 text-yellow-400 font-extrabold text-[11px] transition';
        } else {
          navBtn.className = 'nav-tab py-2 px-2 rounded-xl flex flex-col items-center justify-center gap-0.5 text-gray-400 hover:text-white font-semibold text-[11px] transition';
        }
      });
      if (tab === 'flyer') drawFlyerCanvas();
      if (tab === 'participantes') renderParticipantsList();
    }

    function setListFilter(filter) {
      currentListFilter = filter;
      document.querySelectorAll('.lf-btn').forEach(btn => {
        btn.className = 'lf-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-gray-900 text-gray-300 whitespace-nowrap';
      });
      const active = document.getElementById(`lf-${filter}`);
      if (active) active.className = 'lf-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-yellow-500 text-gray-950 whitespace-nowrap';
      renderParticipantsList();
    }

    function renderParticipantsList() {
      const container = document.getElementById('participants-cards');
      if (!container) return;
      const q = (document.getElementById('search-box')?.value || '').toLowerCase().trim();

      const filtered = tickets.filter(t => {
        if (currentListFilter !== 'all' && t.estado !== currentListFilter) return false;
        if (!q) return true;
        return t.numero.includes(q)
          || t.nombre.toLowerCase().includes(q)
          || t.telefono.toLowerCase().includes(q);
      });

      container.innerHTML = filtered.map(t => {
        const badge = t.estado === 'Pagado'
          ? '<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">✅ Pagado</span>'
          : t.estado === 'Apartado'
          ? '<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-500/20 text-amber-300 border border-amber-500/40">🟡 Apartado</span>'
          : '<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-gray-800 text-gray-400">🟢 Disponible</span>';

        return `
          <div class="bg-[#101624] border border-gray-800 rounded-2xl p-3 flex items-center justify-between gap-2.5">
            <div class="flex items-center gap-3 min-w-0">
              <div class="w-10 h-10 rounded-xl bg-gray-900 border border-yellow-500/30 flex items-center justify-center font-black text-sm text-yellow-400 shrink-0">
                ${t.numero}
              </div>
              <div class="min-w-0">
                <div class="flex items-center gap-1.5">
                  <span class="text-xs font-bold text-white truncate">${escapeHtml(t.nombre || 'Sin asignar')}</span>
                  ${badge}
                </div>
                <p class="text-[11px] text-gray-400 truncate mt-0.5">
                  ${t.telefono ? escapeHtml(t.telefono) + ' • ' : ''}${t.metodo || 'Sin pago'} ${t.montoUsd ? `($${t.montoUsd})` : ''}
                </p>
              </div>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              ${t.estado !== 'Disponible' ? `<button onclick="sendWhatsAppReceipt('${t.numero}')" class="p-2 rounded-xl bg-emerald-600/20 border border-emerald-500/40 text-emerald-300 text-xs font-bold" title="Enviar comprobante WhatsApp">📲</button>` : ''}
              <button onclick="onTicketClick('${t.numero}')" class="px-2.5 py-2 rounded-xl bg-gray-800 hover:bg-gray-700 text-xs font-bold text-yellow-300">Editar</button>
            </div>
          </div>
        `;
      }).join('');
    }

    function sendWhatsAppReceipt(num) {
      const t = tickets[parseInt(num, 10)];
      const sameOwner = t.nombre
        ? tickets.filter(x => x.nombre.toLowerCase() === t.nombre.toLowerCase() && x.estado !== 'Disponible')
        : [t];
      const numsList = sameOwner.map(x => `*#${x.numero}*`).join(', ');
      const totalUsd = sameOwner.reduce((acc, x) => acc + (x.estado === 'Pagado' ? (String(x.tarifa).includes('Promo') ? 20 : 25) : 0), 0);

      const text = `🎄✨ *COMPROBANTE OFICIAL – GRAN RIFA NAVIDEÑA* ✨🎄\n`
        + `📱 *Premio:* iPhone 18 Pro Max (256 GB) Nuevo y Sellado\n`
        + `👤 *Participante:* ${t.nombre || 'Participante'}\n`
        + `🎟️ *Número(s):* ${numsList}\n`
        + `📌 *Estado:* ${t.estado.toUpperCase()}\n`
        + (totalUsd > 0 ? `💵 *Monto Pagado:* $${totalUsd} USD (${t.metodo})\n` : '')
        + `🎰 *Sorteo:* Jueves 24 de diciembre • Triple Gana (4:00 PM – 2 últimos dígitos sin signo)\n\n`
        + `¡Mucha suerte! 🍀🎅`;

      const cleanPhone = (t.telefono || '').replace(/\D/g, '');
      const waPhone = cleanPhone.startsWith('0') ? '58' + cleanPhone.slice(1) : cleanPhone;
      const url = waPhone
        ? `https://wa.me/${waPhone}?text=${encodeURIComponent(text)}`
        : `https://wa.me/?text=${encodeURIComponent(text)}`;
      window.open(url, '_blank');
    }

    function sendReceiptFromModal() {
      if (editingNumbers.length > 0) sendWhatsAppReceipt(editingNumbers[0]);
    }

    // ==================== FLYER PNG Y LISTA WHATSAPP ====================
    function drawFlyerCanvas() {
      const canvas = document.getElementById('flyer-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      const W = 1080, H = 1920;

      const bg = ctx.createLinearGradient(0, 0, 0, H);
      bg.addColorStop(0, '#450A0A');
      bg.addColorStop(0.35, '#070A12');
      bg.addColorStop(1, '#052E16');
      ctx.fillStyle = bg;
      ctx.fillRect(0, 0, W, H);

      ctx.strokeStyle = '#FACC15';
      ctx.lineWidth = 10;
      ctx.strokeRect(28, 28, W - 56, H - 56);

      ctx.textAlign = 'center';
      ctx.fillStyle = '#FACC15';
      ctx.font = '900 74px Inter, sans-serif';
      ctx.fillText('GRAN RIFA DE NAVIDAD', W / 2, 145);

      ctx.fillStyle = '#FFFFFF';
      ctx.font = '800 40px Inter, sans-serif';
      ctx.fillText('EL REGALO DEL NIÑO JESÚS', W / 2, 205);

      ctx.fillStyle = '#FDE047';
      ctx.font = '900 54px Inter, sans-serif';
      ctx.fillText('iPhone 18 Pro Max (256 GB)', W / 2, 295);

      ctx.fillStyle = '#D1D5DB';
      ctx.font = '700 32px Inter, sans-serif';
      ctx.fillText('1 Ticket: $25  •  PROMO: 2 Tickets x $40', W / 2, 350);

      const showReserved = document.getElementById('flyer-show-reserved')?.checked ?? true;
      const startX = 65, startY = 415, cellW = 88, cellH = 112, gap = 7;

      tickets.forEach((t, idx) => {
        const col = idx % 10;
        const row = Math.floor(idx / 10);
        const x = startX + col * (cellW + gap);
        const y = startY + row * (cellH + gap);

        const isSold = t.estado === 'Pagado' || (showReserved && t.estado === 'Apartado');
        ctx.fillStyle = isSold ? '#7F1D1D' : '#FEF3C7';
        ctx.beginPath();
        ctx.roundRect(x, y, cellW, cellH, 14);
        ctx.fill();

        ctx.fillStyle = isSold ? '#FCA5A5' : '#111827';
        ctx.font = '900 38px Inter, sans-serif';
        ctx.fillText(t.numero, x + cellW / 2, y + cellH / 2 + 13);

        if (isSold) {
          ctx.strokeStyle = '#EF4444';
          ctx.lineWidth = 7;
          ctx.beginPath();
          ctx.moveTo(x + 14, y + 18);
          ctx.lineTo(x + cellW - 14, y + cellH - 18);
          ctx.moveTo(x + cellW - 14, y + 18);
          ctx.lineTo(x + 14, y + cellH - 18);
          ctx.stroke();
        }
      });

      ctx.fillStyle = '#FACC15';
      ctx.font = '900 44px Inter, sans-serif';
      ctx.fillText('Sorteo: Jueves 24 de Diciembre', W / 2, 1690);

      ctx.fillStyle = '#FFFFFF';
      ctx.font = '700 32px Inter, sans-serif';
      ctx.fillText('Lotería: TRIPLE GANA (4:00 PM) - 2 Últimos dígitos (sin signo)', W / 2, 1750);

      ctx.fillStyle = '#34D399';
      ctx.font = '800 34px Inter, sans-serif';
      ctx.fillText('¡PIDE TU NÚMERO DE LA SUERTE YA!', W / 2, 1825);
    }

    function downloadFlyerPNG() {
      drawFlyerCanvas();
      const canvas = document.getElementById('flyer-canvas');
      const link = document.createElement('a');
      link.download = `Rifa-iPhone18ProMax-${new Date().toISOString().slice(0, 10)}.png`;
      link.href = canvas.toDataURL('image/png');
      link.click();
      showToast('🖼️ Flyer PNG descargado');
    }

    function copyWhatsAppTextList() {
      const lines = tickets.map(t => {
        const icon = t.estado === 'Pagado' ? '❌' : t.estado === 'Apartado' ? '🟡' : '🟢';
        return `${t.numero} - ${icon}`;
      });
      const text = `🎄📱 *RIFA NAVIDEÑA: IPHONE 18 PRO MAX (256 GB)* 📱🎄\n`
        + `📅 Jueves 24 de dic | 🕓 Triple Gana 4:00 PM (2 últimos dígitos)\n`
        + `🎟️ 1 Ticket: $25 | 🔥 Promo: 2x $40\n\n`
        + lines.join('\n')
        + `\n\n🟢 Disponible | 🟡 Apartado | ❌ Vendido`;

      const ta = document.createElement('textarea');
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      ta.remove();
      showToast('📋 Lista copiada para WhatsApp');
    }

    // ==================== PIN DE BLOQUEO ====================
    let pinAction = 'unlock';

    function updateLockUI() {
      const icon = document.getElementById('lock-icon');
      if (icon) icon.textContent = isLocked ? '🔒' : '🔓';
    }

    function toggleEditLock() {
      const savedPin = localStorage.getItem(PIN_STORAGE_KEY);
      if (!savedPin) {
        openPinModal('setup');
      } else if (isLocked) {
        openPinModal('unlock');
      } else {
        isLocked = true;
        updateLockUI();
        showToast('🔒 Edición bloqueada');
      }
    }

    function openPinModal(mode) {
      pinAction = mode;
      document.getElementById('pin-input').value = '';
      document.getElementById('pin-modal-title').textContent = mode === 'setup' ? 'Crear PIN de 4 Dígitos' : 'Desbloquear Edición';
      document.getElementById('pin-modal-desc').textContent = mode === 'setup'
        ? 'Define un PIN de 4 dígitos para proteger el tablero.'
        : 'Ingresa tu PIN para editar boletos.';
      document.getElementById('pin-reset-link').classList.toggle('hidden', mode === 'setup');
      document.getElementById('pin-modal').classList.remove('hidden');
      setTimeout(() => document.getElementById('pin-input').focus(), 100);
    }

    function closePinModal() {
      document.getElementById('pin-modal').classList.add('hidden');
    }

    function submitPinModal() {
      const val = document.getElementById('pin-input').value.trim();
      if (val.length !== 4) {
        showToast('El PIN debe tener 4 dígitos', 'error');
        return;
      }
      if (pinAction === 'setup') {
        localStorage.setItem(PIN_STORAGE_KEY, val);
        isLocked = false;
        updateLockUI();
        closePinModal();
        showToast('🔓 PIN configurado y desbloqueado');
      } else {
        const saved = localStorage.getItem(PIN_STORAGE_KEY);
        if (val === saved) {
          isLocked = false;
          updateLockUI();
          closePinModal();
          showToast('🔓 Edición desbloqueada');
        } else {
          showToast('PIN incorrecto', 'error');
        }
      }
    }

    function clearSavedPin() {
      localStorage.removeItem(PIN_STORAGE_KEY);
      isLocked = false;
      updateLockUI();
      closePinModal();
      showToast('PIN eliminado');
    }

    // ==================== CONEXIÓN DIRECTA CON GOOGLE SHEETS ====================
    async function fetchTicketsFromSheets(manual = false) {
      setSyncState('syncing', 'Sincronizando...');
      try {
        const res = await fetch(`${APPS_SCRIPT_URL}?t=${Date.now()}`, {
          method: 'GET',
          redirect: 'follow'
        });
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const data = await res.json();
        if (data && data.ok && Array.isArray(data.tickets) && data.tickets.length === 100) {
          tickets = data.tickets.map((t, i) => ({
            numero: String(t.numero ?? i).padStart(2, '0'),
            nombre: t.nombre || '',
            telefono: t.telefono || '',
            estado: t.estado || 'Disponible',
            metodo: t.metodo || '',
            tarifa: t.tarifa || 'Individual ($25)',
            montoUsd: Number(t.montoUsd) || 0,
            montoBs: Number(t.montoBs) || 0,
            fecha: t.fecha || '',
            referencia: t.referencia || ''
          }));
          saveCachedTickets();
          refreshUI();
          document.getElementById('gas-help-banner')?.classList.add('hidden');
          setSyncState('connected', 'Conectado');
          if (manual) showToast('✅ Datos sincronizados con Google Sheets');
          return;
        }
        throw new Error('Formato inesperado');
      } catch (err) {
        setSyncState('offline', 'Modo Local');
        document.getElementById('gas-help-banner')?.classList.remove('hidden');
        if (manual) {
          showToast('Sin acceso a Google Sheets. Verifica permisos "Cualquier usuario" en Apps Script.', 'error');
        }
      }
    }

    // Renderizar de inmediato al cargar y luego sincronizar en segundo plano
    window.addEventListener('DOMContentLoaded', () => {
      refreshUI();
      fetchTicketsFromSheets(false);
    });
  </script>
</body>
</html>
