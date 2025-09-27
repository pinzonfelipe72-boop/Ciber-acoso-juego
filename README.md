<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Juego de Conciencia sobre el Ciberacoso</title>
  <!-- SEO y accesibilidad -->
  <meta name="description" content="Juego educativo interactivo para aprender a identificar y prevenir el ciberacoso. Gratis y accesible desde la web." />
  <meta property="og:title" content="Juego de Conciencia sobre el Ciberacoso" />
  <meta property="og:description" content="Aprende a identificar, actuar y prevenir el ciberacoso jugando. Accesible gratis para todos en la web." />
  <meta property="og:type" content="website" />
  <meta property="og:locale" content="es_ES" />
  <meta name="robots" content="index,follow" />
  <link rel="icon" href="data:," />
  <style>
    :root{
      --bg:#0f172a;--card:#111827;--muted:#94a3b8;--text:#e5e7eb;--accent:#22c55e;--bad:#ef4444;--ok:#f59e0b;--link:#38bdf8
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,"Helvetica Neue",Arial,sans-serif;background:radial-gradient(1200px 700px at 100% -10%,#1f2937,#0b1020 60%,#050914);color:var(--text)}
    .container{max-width:980px;margin:0 auto;padding:24px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,.02));border:1px solid rgba(255,255,255,.08);backdrop-filter:blur(6px);border-radius:18px;padding:20px;box-shadow:0 10px 28px rgba(0,0,0,.35)}
    h1{font-weight:800;letter-spacing:.3px;margin:0 0 10px;font-size:clamp(28px,3.8vw,44px)}
    h2{font-weight:700;margin:18px 0 8px;font-size:clamp(20px,2.4vw,28px)}
    p{color:var(--muted);line-height:1.55}
    .row{display:flex;gap:16px;flex-wrap:wrap;align-items:center}
    .pill{display:inline-flex;gap:8px;align-items:center;background:#0b1222;border:1px solid rgba(255,255,255,.08);padding:8px 12px;border-radius:999px;color:var(--muted);font-size:14px}
    .hud{display:flex;gap:10px;flex-wrap:wrap;margin:10px 0 0}
    .hud .item{background:#0b1222;border:1px solid rgba(255,255,255,.08);padding:8px 12px;border-radius:10px;font-weight:600}
    button{appearance:none;border:none;background:linear-gradient(180deg,#2563eb,#1d4ed8);color:#fff;border-radius:12px;padding:12px 18px;font-weight:700;cursor:pointer;box-shadow:0 8px 20px rgba(37,99,235,.35);transition:transform .06s ease,filter .2s ease}
    button:hover{filter:brightness(1.05)}
    button:active{transform:translateY(1px)}
    .btn-secondary{background:linear-gradient(180deg,#16a34a,#15803d)}
    .btn-warning{background:linear-gradient(180deg,#f59e0b,#d97706)}
    .btn-danger{background:linear-gradient(180deg,#ef4444,#dc2626)}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
    .msg{background:#0b1222;border:1px solid rgba(255,255,255,.08);padding:12px;border-radius:12px;min-height:84px;display:flex;flex-direction:column;gap:8px}
    .msg .meta{font-size:12px;color:#9ca3af}
    .msg .text{flex:1}
    .msg button{align-self:flex-end}
    .tip{border-left:4px solid var(--accent);padding:10px 12px;background:#0b1222;border-radius:10px}
    .center{display:flex;align-items:center;justify-content:center}
    canvas{background:#020617;border:1px solid rgba(255,255,255,.08);border-radius:14px;display:block;margin:0 auto;width:100%;max-width:780px}
    .hidden{display:none !important}
    .footer{margin-top:16px;color:#94a3b8;font-size:12px;opacity:.9}
    .kbd{font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;background:#0b1222;padding:4px 8px;border-radius:6px;border:1px solid rgba(255,255,255,.08)}
  </style>
</head>
<body>
  <main class="container" role="main">
    <section class="card" id="screen-start" aria-labelledby="main-title">
      <h1 id="main-title">Juego de Conciencia sobre el Ciberacoso</h1>
      <p>
        Aprende a identificar, actuar y prevenir el <strong>ciberacoso</strong> jugando. Este prototipo incluye
        <strong>niveles</strong>, <strong>puntaje</strong>, <strong>ciclos repetitivos</strong>, <strong>condicionales</strong> y <strong>variables</strong> para tu rúbrica.
      </p>
      <div class="row" aria-label="Características del juego">
        <span class="pill" aria-label="3 niveles">🎮 3 niveles</span>
        <span class="pill" aria-label="Puntaje y récord">🏅 Puntaje y récord</span>
        <span class="pill" aria-label="Decisiones éticas">🧠 Decisiones éticas</span>
        <span class="pill" aria-label="Programación básica">🧩 Programación básica</span>
      </div>
      <div class="hud" aria-label="Estado del juego">
        <div class="item">Nivel: <span id="hud-level">1</span></div>
        <div class="item">Puntaje: <span id="hud-score">0</span></div>
        <div class="item">Vidas: <span id="hud-lives">3</span></div>
        <div class="item">Récord: <span id="hud-best">0</span></div>
      </div>
      <div style="margin-top:16px" class="row">
        <button id="btn-start" aria-label="Comenzar el juego">Comenzar</button>
        <button id="btn-how" class="btn-secondary" aria-label="¿Cómo se juega?">¿Cómo se juega?</button>
      </div>
      <div id="howto" class="hidden" style="margin-top:14px" aria-live="polite">
        <div class="tip">
          <strong>Objetivo:</strong> sumar 150+ puntos completando los 3 niveles.
          <ul>
            <li><b>Nivel 1:</b> Detecta mensajes de ciberacoso (haz clic en los dañinos).</li>
            <li><b>Nivel 2:</b> Toma decisiones correctas (bloquear, reportar, conservar evidencias).</li>
            <li><b>Nivel 3:</b> Mini‑juego de reflejos: recoge apoyo 💬 y evita acoso 🚫 con las flechas.</li>
          </ul>
          <p>Controles: <span class="kbd">←</span> <span class="kbd">→</span> <span class="kbd">↑</span> <span class="kbd">↓</span> / <span class="kbd">WASD</span></p>
        </div>
      </div>
      <p class="footer">Consejo: si usas este juego en clase, toma <em>pantallazos</em> de cada nivel superado y anexa las evidencias en tu informe.</p>
    </section>

    <!-- El resto del juego continúa igual... -->

  </main>
</body>
</html>
