# Ihm
A set for the kids that make theme learn and play at the same time 
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>TriFun - Jeu de tri pour enfants</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header" role="banner">
    <h1>TriFun</h1>
    <p class="tagline">Apprends à trier en t'amusant !</p>
  </header>

  <main class="container" role="main">
    <section class="game-area" aria-label="Zone de jeu de tri">
      <div class="scoreboard" aria-live="polite">
        <div>Score : <span id="score">0</span></div>
        <div id="message" class="message" aria-atomic="true"></div>
      </div>

      <div class="bins" aria-hidden="false">
        <div class="bin" data-accept="organic" id="bin-organic" tabindex="0" aria-label="Bac compost - Matières organiques">
          <svg class="bin-icon" viewBox="0 0 64 64" aria-hidden="true"><rect x="12" y="16" width="40" height="36" rx="4" fill="#6bbf59"/></svg>
          <div class="bin-label">Compost</div>
        </div>

        <div class="bin" data-accept="plastic" id="bin-plastic" tabindex="0" aria-label="Bac plastique">
          <svg class="bin-icon" viewBox="0 0 64 64" aria-hidden="true"><rect x="12" y="16" width="40" height="36" rx="4" fill="#ffcc00"/></svg>
          <div class="bin-label">Plastique</div>
        </div>

        <div class="bin" data-accept="paper" id="bin-paper" tabindex="0" aria-label="Bac papier">
          <svg class="bin-icon" viewBox="0 0 64 64" aria-hidden="true"><rect x="12" y="16" width="40" height="36" rx="4" fill="#4da6ff"/></svg>
          <div class="bin-label">Papier</div>
        </div>

        <div class="bin" data-accept="glass" id="bin-glass" tabindex="0" aria-label="Bac verre">
          <svg class="bin-icon" viewBox="0 0 64 64" aria-hidden="true"><rect x="12" y="16" width="40" height="36" rx="4" fill="#9be2ff"/></svg>
          <div class="bin-label">Verre</div>
        </div>

        <div class="bin" data-accept="hazard" id="bin-hazard" tabindex="0" aria-label="Bac déchets dangereux">
          <svg class="bin-icon" viewBox="0 0 64 64" aria-hidden="true"><rect x="12" y="16" width="40" height="36" rx="4" fill="#ff6666"/></svg>
          <div class="bin-label">Déchets dangereux</div>
        </div>
      </div>

      <div class="items-area" aria-label="Objets à trier">
        <!-- Les éléments sont générés par JavaScript mais on fournit une structure de fallback -->
        <div class="item" draggable="false" data-type="plastic" tabindex="0" aria-grabbed="false">
          <svg viewBox="0 0 64 64" class="item-icon" aria-hidden="true"><circle cx="32" cy="32" r="18" fill="#ffd966"/></svg>
          <div class="item-label">Bouteille</div>
        </div>
      </div>

      <div class="controls">
        <button id="startBtn">Démarrer</button>
        <button id="resetBtn">Réinitialiser</button>
      </div>
    </section>

    <aside class="info" aria-label="Informations et consignes">
      <h2>Comment jouer</h2>
      <ol>
        <li>Glisse (ou clique et déplace) un objet vers le bac correspondant.</li>
        <li>Tu gagnes des points quand tu fais bien, tu perds quand c'est incorrect.</li>
        <li>Essayez d'obtenir un maximum de points !</li>
      </ol>

      <h3>But pédagogique</h3>
      <p>Apprendre à reconnaître rapidement où jeter les déchets et comprendre l'importance du tri.</p>
    </aside>
  </main>

  <footer class="site-footer" role="contentinfo">
    <small>TriFun — Projet pédagogique — Interface ludique pour le tri des déchets</small>
  </footer>

  <script src="script.js"></script>
</body>
</html>
:root{
  --bg:#f7fbff;
  --card:#ffffff;
  --text:#1a2b3c;
  --accent:#ff8a00;
  --radius:12px;
  --box-shadow: 0 6px 18px rgba(18,38,63,0.08);
  --font-sans: "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
}

*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0;
  font-family:var(--font-sans);
  background:linear-gradient(180deg,var(--bg),#e8f6ff 60%);
  color:var(--text);
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  padding:16px;
}

.site-header{
  margin-bottom:12px;
}
.header-inner{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:12px;
}
.title-wrap{
  display:flex;
  flex-direction:column;
}
.site-header h1{
  margin:0;
  font-size:2rem;
  color:#0b74d1;
  letter-spacing:0.4px;
}
.tagline{margin:4px 0 12px; color:#2b6f9e}

.mascot{
  width:110px;
  height:110px;
  flex: 0 0 110px;
}
.mascot svg{width:100%; height:100%}
.m-face{ transition: transform .28s ease, filter .28s ease; transform-origin: center; }
.m-mouth .mouth-happy, .m-mouth .mouth-sad { transition: opacity .18s ease; }
.hidden{ display:none !important; }

/* Mascot states */
.mascot.happy .m-face{ transform: scale(1.05) translateY(-4px); filter: drop-shadow(0 6px 10px rgba(255,160,80,0.12)); }
.mascot.happy .mouth-neutral{ display:none }
.mascot.happy .mouth-happy{ display:block; opacity:1; }
.mascot.sad .mouth-neutral{ display:none }
.mascot.sad .mouth-sad{ display:block; opacity:1; filter:grayscale(20%); }

/* Sound button */
.controls-header{
  display:flex;
  align-items:center;
}
#soundToggle{
  background:transparent;
  border:2px solid rgba(11,116,209,0.12);
  padding:8px 10px;
  border-radius:10px;
  cursor:pointer;
  font-weight:700;
}

/* Layout */
.container{
  display:grid;
  grid-template-columns: 1fr 320px;
  gap:16px;
  align-items:start;
}

/* Responsive */
@media (max-width:900px){
  .container{grid-template-columns:1fr}
  .info{order:3}
}

.game-area{
  background:var(--card);
  border-radius:var(--radius);
  padding:16px;
  box-shadow:var(--box-shadow);
  min-height:380px;
}

/* Scoreboard */
.scoreboard{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:12px;
  margin-bottom:12px;
  font-weight:600;
}
.message{
  min-width:160px;
  text-align:right;
  font-size:0.95rem;
  color:#3a8f45;
}

/* Bins layout */
.bins{
  display:flex;
  gap:10px;
  justify-content:space-between;
  flex-wrap:wrap;
  margin-bottom:12px;
}
.bin{
  flex:1 1 18%;
  min-width:90px;
  background:linear-gradient(180deg, rgba(255,255,255,0.7), rgba(255,255,255,0.3));
  border-radius:10px;
  padding:8px;
  text-align:center;
  cursor:pointer;
  transition:transform .14s ease, box-shadow .14s ease;
  user-select:none;
  border:2px solid rgba(0,0,0,0.04);
}
.bin:focus{outline:3px solid rgba(11,116,209,0.18)}
.bin:hover{transform:translateY(-4px); box-shadow:0 8px 18px rgba(0,0,0,0.08)}
.bin-label{font-weight:700; font-size:0.9rem; margin-top:6px}

/* Items area */
.items-area{
  margin-top:8px;
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  padding:10px;
  background:linear-gradient(180deg, rgba(11,116,209,0.02), rgba(11,116,209,0.01));
  border-radius:8px;
  min-height:120px;
  align-items:flex-start;
}
.item{
  width:110px;
  padding:8px;
  background:linear-gradient(180deg,#ffffff,#fff8f1);
  border-radius:10px;
  text-align:center;
  cursor:grab;
  user-select:none;
  box-shadow:0 6px 14px rgba(15,30,40,0.06);
  transition:transform .12s ease;
  touch-action:none; /* for pointer events */
}
.item:active{cursor:grabbing}
.item-label{font-weight:600; font-size:0.9rem; margin-top:8px}

/* Controls */
.controls{
  display:flex;
  gap:8px;
  margin-top:12px;
}
button{
  background:var(--accent);
  border:none;
  color:white;
  padding:10px 14px;
  border-radius:10px;
  font-weight:700;
  cursor:pointer;
  box-shadow:0 6px 12px rgba(255,138,0,0.18);
}
button#resetBtn{background:#5f9ea0}

/* Aside instructions */
.info{
  background:var(--card);
  padding:16px;
  border-radius:var(--radius);
  box-shadow:var(--box-shadow);
}
.info h2{margin-top:0}
.

