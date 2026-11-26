/* Espacio Digital - Tema Oscuro Moderno */

:root {
  --bg: #090d16;
  --bg-glow: radial-gradient(circle at 15% 0%, rgba(56, 189, 248, 0.08), transparent 40%),
             radial-gradient(circle at 85% 10%, rgba(129, 140, 248, 0.08), transparent 40%);
  --surface: #111827;
  --surface-2: #1e293b;
  --surface-glass: rgba(17, 24, 39, 0.78);
  --ink: #f8fafc;
  --muted: #94a3b8;
  --line: rgba(255, 255, 255, 0.08);
  --line-strong: rgba(255, 255, 255, 0.16);

  --primary: #38bdf8;
  --primary-hover: #7dd3fc;
  --primary-gradient: linear-gradient(135deg, #0284c7 0%, #38bdf8 100%);
  --on-primary: #061320;

  --ok: #34d399;
  --ok-hover: #6ee7b7;
  --ok-tint: rgba(16, 185, 129, 0.12);
  --ok-border: rgba(52, 211, 153, 0.28);
  --on-ok: #052e1e;

  --warn: #fb923c;
  --warn-hover: #fdba74;
  --warn-tint: rgba(249, 115, 22, 0.12);
  --warn-border: rgba(251, 146, 60, 0.3);
  --on-warn: #2c1103;

  --focus: #38bdf8;
  --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.45), 0 4px 10px -6px rgba(0, 0, 0, 0.3);
  --radius: 16px;
  --radius-sm: 10px;
}

*, *::before, *::after { box-sizing: border-box; }
* { margin: 0; padding: 0; }
html { -webkit-text-size-adjust: 100%; color-scheme: dark; }

body {
  font-family: 'Plus Jakarta Sans', 'Atkinson Hyperlegible', system-ui, -apple-system, sans-serif;
  font-size: 0.98rem;
  line-height: 1.5;
  background-color: var(--bg);
  background-image: var(--bg-glow);
  background-attachment: fixed;
  color: var(--ink);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  -webkit-font-smoothing: antialiased;
}

button, input, textarea { font: inherit; color: inherit; }
button { cursor: pointer; }

:focus-visible {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}

.hidden { display: none !important; }
.text-center { text-align: center; }

/* ---------- Encabezado Glassmorphism ---------- */
.header {
  background: var(--surface-glass);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  border-bottom: 1px solid var(--line);
  position: sticky;
  top: 0;
  z-index: 30;
}

.header-content {
  max-width: 1160px;
  margin: 0 auto;
  padding: 0.9rem 1.25rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.75rem 1.5rem;
}

.brand { display: flex; align-items: center; gap: 0.9rem; }

.brand-icon {
  width: 2.85rem;
  height: 2.85rem;
  display: grid;
  place-items: center;
  background: var(--primary-gradient);
  color: var(--on-primary);
  border-radius: 12px;
  font-size: 1.25rem;
  box-shadow: 0 0 20px rgba(56, 189, 248, 0.35);
}

.brand h1 {
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.2;
}

.brand p { font-size: 0.85rem; color: var(--muted); }

.metrics { display: flex; gap: 0.75rem; }

.metric {
  display: flex;
  align-items: baseline;
  gap: 0.55rem;
  padding: 0.5rem 1rem;
  border-radius: var(--radius-sm);
  font-size: 0.9rem;
  font-weight: 600;
  border: 1px solid transparent;
}

.metric strong {
  font-size: 1.55rem;
  line-height: 1;
  font-variant-numeric: tabular-nums;
}

.metric-ok {
  background: var(--ok-tint);
  color: var(--ok);
  border-color: var(--ok-border);
}

.metric-out {
  background: var(--warn-tint);
  color: var(--warn);
  border-color: var(--warn-border);
}

/* ---------- Estructura ---------- */
.main-container {
  width: 100%;
  max-width: 1160px;
  margin: 0 auto;
  padding: 1.75rem 1.25rem 3.5rem;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  flex-wrap: wrap;
  gap: 0.75rem 1rem;
  margin-bottom: 1.15rem;
}

.section-header h2,
.section-header h3 {
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: -0.015em;
  line-height: 1.3;
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.section-header h2 i,
.section-header h3 i { color: var(--primary); font-size: 1.05rem; }

.section-header p { font-size: 0.92rem; color: var(--muted); margin-top: 0.2rem; }

/* ---------- Botones ---------- */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  min-height: 2.75rem;
  padding: 0.55rem 1.15rem;
  border: 1px solid transparent;
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 0.92rem;
  line-height: 1.2;
  transition: transform 0.15s ease, background-color 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
}

.btn:hover:not(:disabled) { transform: translateY(-1px); }
.btn:active:not(:disabled) { transform: translateY(0); }
.btn:disabled { opacity: 0.35; cursor: not-allowed; }

.btn.primary {
  background: var(--primary-gradient);
  color: var(--on-primary);
  font-weight: 700;
  box-shadow: 0 4px 14px rgba(56, 189, 248, 0.28);
}
.btn.primary:hover:not(:disabled) {
  box-shadow: 0 6px 20px rgba(56, 189, 248, 0.42);
}

.btn.success {
  background: var(--ok);
  color: var(--on-ok);
  font-weight: 700;
}
.btn.success:hover:not(:disabled) {
  background: var(--ok-hover);
  box-shadow: 0 4px 14px rgba(52, 211, 153, 0.25);
}

.btn.warn {
  background: var(--warn);
  color: var(--on-warn);
  font-weight: 700;
}
.btn.warn:hover:not(:disabled) {
  background: var(--warn-hover);
  box-shadow: 0 4px 14px rgba(251, 146, 60, 0.25);
}

.btn.ghost {
  background: var(--surface);
  border-color: var(--line-strong);
  color: var(--ink);
}
.btn.ghost:hover:not(:disabled) {
  background: var(--surface-2);
  border-color: var(--muted);
}

/* ---------- Búsqueda y filtros ---------- */
.search-box { position: relative; width: min(100%, 320px); }

.search-box i {
  position: absolute;
  left: 0.95rem;
  top: 50%;
  transform: translateY(-50%);
  color: var(--muted);
  pointer-events: none;
}

.search-box input {
  width: 100%;
  min-height: 2.75rem;
  padding: 0.5rem 0.95rem 0.5rem 2.6rem;
  background: var(--surface);
  border: 1px solid var(--line-strong);
  border-radius: var(--radius-sm);
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

.search-box input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.15);
}

.search-box input::placeholder { color: var(--muted); }

.chips { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 1.15rem; }

.chip {
  min-height: 2.4rem;
  padding: 0.35rem 1.05rem;
  background: var(--surface);
  border: 1px solid var(--line-strong);
  border-radius: 999px;
  font-weight: 600;
  font-size: 0.88rem;
  color: var(--muted);
  transition: all 0.15s ease;
}

.chip:hover { border-color: var(--primary); color: var(--ink); }

.chip.is-active {
  background: rgba(56, 189, 248, 0.15);
  border-color: var(--primary);
  color: var(--primary);
}

/* ---------- Carrito (vista inicial) ---------- */
.grid-carrito {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(182px, 1fr));
  gap: 1rem;
}

.grid-carrito.is-home { grid-template-columns: 1fr; }

.cart-card {
  background: linear-gradient(180deg, rgba(30, 41, 59, 0.55) 0%, var(--surface) 100%);
  border: 1px solid var(--line-strong);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 1.75rem;
  display: grid;
  gap: 1.4rem;
  max-width: 780px;
}

.cart-head { display: flex; align-items: center; gap: 1.1rem; }

.cart-icon {
  width: 3.75rem;
  height: 3.75rem;
  display: grid;
  place-items: center;
  border-radius: 14px;
  background: rgba(56, 189, 248, 0.12);
  border: 1px solid rgba(56, 189, 248, 0.25);
  color: var(--primary);
  font-size: 1.65rem;
}

.cart-head h3 { font-size: 1.35rem; font-weight: 700; letter-spacing: -0.015em; }
.cart-head p { color: var(--muted); font-size: 0.95rem; }

.cart-meter-bar {
  height: 0.65rem;
  border-radius: 999px;
  background: var(--surface-2);
  border: 1px solid var(--line);
  overflow: hidden;
}

.cart-meter-bar span {
  display: block;
  height: 100%;
  width: var(--p, 0%);
  background: linear-gradient(90deg, #10b981, #34d399);
  border-radius: 999px;
  box-shadow: 0 0 12px rgba(52, 211, 153, 0.45);
  transition: width 0.35s ease;
}

.cart-meter p { margin-top: 0.6rem; font-size: 0.95rem; color: var(--muted); }
.cart-meter strong { color: var(--ink); font-variant-numeric: tabular-nums; }

.cart-actions { display: flex; flex-wrap: wrap; gap: 0.75rem; }
.cart-actions .btn.primary { flex: 1 1 100%; min-height: 3.3rem; font-size: 1.02rem; }
.cart-actions .btn.success,
.cart-actions .btn.warn { flex: 1 1 200px; }

/* ---------- Tarjetas de computadoras ---------- */
.card-compu {
  background: var(--surface);
  border: 1px solid var(--line-strong);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
  position: relative;
  overflow: hidden;
  transition: transform 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
}

.card-compu::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
}

.card-compu:hover {
  transform: translateY(-2px);
  border-color: rgba(255, 255, 255, 0.26);
}

.card-disponible::before {
  background: linear-gradient(90deg, #10b981, #34d399);
}

.card-prestada {
  background: linear-gradient(180deg, rgba(249, 115, 22, 0.08) 0%, var(--surface) 75%);
  border-color: var(--warn-border);
}

.card-prestada::before {
  background: linear-gradient(90deg, #f97316, #fb923c);
}

.card-top { display: flex; justify-content: space-between; align-items: flex-start; }

.card-num {
  font-size: 2rem;
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1;
  font-variant-numeric: tabular-nums;
}

.card-num small {
  display: block;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--muted);
  margin-bottom: 0.25rem;
}

.qr-btn {
  width: 2.35rem;
  height: 2.35rem;
  display: grid;
  place-items: center;
  margin: -0.25rem -0.25rem 0 0;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--line);
  border-radius: 8px;
  color: var(--muted);
  font-size: 1rem;
  transition: all 0.15s ease;
}

.qr-btn:hover {
  background: var(--surface-2);
  border-color: var(--primary);
  color: var(--primary);
}

.estado {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.82rem;
  font-weight: 700;
  padding: 0.22rem 0.6rem;
  border-radius: 999px;
  width: fit-content;
}

.estado.ok {
  background: var(--ok-tint);
  color: var(--ok);
  border: 1px solid var(--ok-border);
}

.estado.out {
  background: var(--warn-tint);
  color: var(--warn);
  border: 1px solid var(--warn-border);
}

.card-body-prestada { display: grid; gap: 0.28rem; }

.card-body-prestada p {
  font-size: 0.86rem;
  color: #cbd5e1;
  display: flex;
  gap: 0.5rem;
  align-items: baseline;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.card-body-prestada i { color: var(--muted); width: 0.95rem; text-align: center; flex: none; }

.timer {
  margin-top: 0.35rem;
  padding: 0.35rem 0.6rem;
  border-radius: 8px;
  background: rgba(9, 13, 22, 0.65);
  border: 1px solid var(--warn-border);
  font-weight: 700;
  font-size: 0.95rem;
  font-variant-numeric: tabular-nums;
  color: var(--warn);
  text-align: center;
}

.btn-card { width: 100%; min-height: 2.55rem; margin-top: auto; border-radius: 5px;}

.empty {
  grid-column: 1 / -1;
  padding: 2.5rem 1rem;
  text-align: center;
  color: var(--muted);
  background: var(--surface);
  border: 1px dashed var(--line-strong);
  border-radius: var(--radius);
}

/* ---------- Historial ---------- */
.history-section {
  background: var(--surface);
  border: 1px solid var(--line-strong);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 1.4rem;
}

.count-tag {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--primary);
  background: rgba(56, 189, 248, 0.1);
  border: 1px solid rgba(56, 189, 248, 0.22);
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
}

.table-responsive { overflow-x: auto; }

table { width: 100%; border-collapse: collapse; text-align: left; font-size: 0.92rem; }

th {
  padding: 0.75rem 0.9rem;
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--muted);
  background: rgba(255, 255, 255, 0.02);
  border-bottom: 1px solid var(--line-strong);
  white-space: nowrap;
}

td { padding: 0.85rem 0.9rem; border-bottom: 1px solid var(--line); vertical-align: middle; }
tbody tr:last-child td { border-bottom: none; }
tbody tr { transition: background-color 0.12s ease; }
tbody tr:hover td { background: rgba(255, 255, 255, 0.025); }

td.muted { color: var(--muted); }
td.tiempo { font-variant-numeric: tabular-nums; white-space: nowrap; font-weight: 600; color: var(--primary); }
td.vacio { text-align: center; color: var(--muted); padding: 2rem 1rem; }

.falla-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.25rem 0.65rem;
  border-radius: 999px;
  background: var(--warn-tint);
  border: 1px solid var(--warn-border);
  color: var(--warn);
  font-weight: 600;
  font-size: 0.84rem;
}

.sin-fallas { color: var(--muted); font-size: 0.88rem; }

/* ---------- Ventanas (modales) ---------- */
.modal {
  position: fixed;
  inset: 0;
  z-index: 50;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  background: rgba(4, 7, 13, 0.75);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  overflow-y: auto;
}

.modal-content {
  position: relative;
  width: 100%;
  max-width: 450px;
  padding: 1.65rem;
  background: var(--surface);
  border: 1px solid var(--line-strong);
  border-radius: var(--radius);
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.75);
}

.close-btn {
  position: absolute;
  top: 0.85rem;
  right: 0.85rem;
  width: 2.35rem;
  height: 2.35rem;
  display: grid;
  place-items: center;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--line);
  border-radius: 8px;
  color: var(--muted);
  font-size: 1rem;
  transition: all 0.15s ease;
}

.close-btn:hover { background: var(--surface-2); color: var(--ink); border-color: var(--line-strong); }

.modal-header { display: flex; align-items: center; gap: 0.9rem; margin: 0 2.5rem 1.35rem 0; }

.modal-icon {
  width: 2.85rem;
  height: 2.85rem;
  display: grid;
  place-items: center;
  flex: none;
  border-radius: 12px;
  font-size: 1.15rem;
}

.ok-bg { background: var(--ok-tint); color: var(--ok); border: 1px solid var(--ok-border); }
.warn-bg { background: var(--warn-tint); color: var(--warn); border: 1px solid var(--warn-border); }

.modal-header h3 { font-size: 1.18rem; font-weight: 700; line-height: 1.25; }
.modal-header p { font-size: 0.9rem; color: var(--muted); }

.modal-info-box {
  display: grid;
  gap: 0.45rem;
  padding: 0.95rem 1.05rem;
  margin-bottom: 1.25rem;
  background: var(--bg);
  border: 1px solid var(--line-strong);
  border-radius: var(--radius-sm);
}

.modal-info-box div { display: flex; justify-content: space-between; gap: 1rem; font-size: 0.92rem; }
.modal-info-box dt { color: var(--muted); }
.modal-info-box dd { font-weight: 700; text-align: right; }
.highlight-time { color: var(--warn); font-variant-numeric: tabular-nums; }

.form-group { margin-bottom: 1.05rem; }

.form-group label { display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.4rem; color: #e2e8f0; }
.form-group .optional { font-weight: 400; color: var(--muted); }

.form-group input,
.form-group textarea {
  width: 100%;
  min-height: 2.8rem;
  padding: 0.6rem 0.85rem;
  background: var(--bg);
  border: 1px solid var(--line-strong);
  border-radius: var(--radius-sm);
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.15);
}

.form-group textarea { resize: vertical; min-height: 5.5rem; }
.form-group input::placeholder,
.form-group textarea::placeholder { color: var(--muted); opacity: 0.7; }

.modal-actions { display: flex; gap: 0.65rem; justify-content: flex-end; margin-top: 1.5rem; flex-wrap: wrap; }

.modal-title-sm { font-size: 1.2rem; font-weight: 700; margin: 0 2rem 0.25rem; }
.modal-subtitle { font-size: 0.92rem; color: var(--muted); margin-bottom: 1.15rem; }
.qr-box {
  background: #ffffff;
  padding: 1rem;
  border-radius: 12px;
  box-shadow: 0 0 25px rgba(56, 189, 248, 0.2);
  display: inline-block;
  margin-bottom: 1rem;
}
.modal-footer-text { font-size: 0.88rem; color: var(--muted); }

/* ---------- Celulares ---------- */
@media (max-width: 640px) {
  .header-content { padding: 0.8rem 1rem; }
  .metrics { width: 100%; }
  .metric { flex: 1; justify-content: center; }
  .main-container { padding: 1.2rem 1rem 2.5rem; }
  .grid-carrito { grid-template-columns: repeat(2, 1fr); gap: 0.75rem; }
  .search-box { width: 100%; }
  .cart-card { padding: 1.2rem; }
  .history-section { padding: 1.1rem; }

  table, thead, tbody, tr, td { display: block; }
  thead { position: absolute; left: -9999px; }
  tbody tr { padding: 0.85rem 0; border-bottom: 1px solid var(--line-strong); }
  tbody tr:last-child { border-bottom: none; }
  td { display: flex; justify-content: space-between; gap: 1rem; padding: 0.25rem 0; border: none; text-align: right; }
  td::before { content: attr(data-label); color: var(--muted); text-align: left; flex: none; }
  tbody tr:hover td { background: none; }
  td.vacio { display: block; text-align: center; }
  td.vacio::before { content: none; }

  .modal { align-items: flex-end; padding: 0; }
  .modal-content { max-width: none; border-radius: var(--radius) var(--radius) 0 0; }
  .modal-actions .btn { flex: 1; }
}

@media (prefers-reduced-motion: reduce) {
  * { transition: none !important; }
}

/* ========== Mejoras v1.1 ========== */

/* Skip link accesibilidad */
.skip-link {
  position: absolute;
  top: -100px;
  left: 1rem;
  z-index: 100;
  background: var(--primary);
  color: var(--on-primary);
  padding: 0.6rem 1rem;
  border-radius: var(--radius-sm);
  font-weight: 700;
  text-decoration: none;
  transition: top 0.2s ease;
}
.skip-link:focus {
  top: 0.75rem;
  outline: 2px solid #fff;
  outline-offset: 2px;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* Empty state */
.empty-state {
  grid-column: 1 / -1;
  text-align: center;
  padding: 2.5rem 1.5rem;
  color: var(--muted);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.85rem;
}
.empty-state i {
  font-size: 2rem;
  opacity: 0.5;
}
.empty-state p { max-width: 28ch; }

/* History actions */
.history-actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-sm {
  min-height: 2.2rem;
  padding: 0.35rem 0.75rem;
  font-size: 0.85rem;
}

/* Footer */
.app-footer {
  margin-top: 0.5rem;
  padding-top: 1.25rem;
  border-top: 1px solid var(--line);
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
}
.footer-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
.footer-note {
  font-size: 0.8rem;
  color: var(--muted);
}

/* Toasts */
.toast-container {
  position: fixed;
  bottom: 1.25rem;
  right: 1.25rem;
  z-index: 80;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  max-width: min(360px, calc(100vw - 2rem));
  pointer-events: none;
}
.toast {
  pointer-events: auto;
  display: flex;
  align-items: flex-start;
  gap: 0.65rem;
  padding: 0.85rem 1rem;
  background: var(--surface-2);
  border: 1px solid var(--line-strong);
  border-radius: var(--radius-sm);
  box-shadow: var(--shadow);
  animation: toast-in 0.25s ease;
}
.toast-out {
  animation: toast-out 0.2s ease forwards;
}
.toast-icon { flex-shrink: 0; margin-top: 0.1rem; }
.toast-ok .toast-icon { color: var(--ok); }
.toast-warn .toast-icon { color: var(--warn); }
.toast-info .toast-icon { color: var(--primary); }
.toast-msg { flex: 1; font-size: 0.92rem; font-weight: 600; line-height: 1.35; }
.toast-close {
  background: transparent;
  border: none;
  color: var(--muted);
  padding: 0.15rem;
  min-height: auto;
  border-radius: 6px;
}
.toast-close:hover { color: var(--ink); background: var(--line); }

@keyframes toast-in {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes toast-out {
  to { opacity: 0; transform: translateY(8px); }
}

/* Chips: mejor feedback de foco y pressed */
.chip {
  min-height: 2.2rem;
}
.chip:focus-visible {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}

/* Mejor contraste en métricas en móvil */
@media (max-width: 640px) {
  .toast-container {
    left: 1rem;
    right: 1rem;
    bottom: 1rem;
    max-width: none;
  }
  .app-footer {
    flex-direction: column;
    align-items: flex-start;
  }
}

@media (prefers-reduced-motion: reduce) {
  .toast, .toast-out { animation: none; }
}
