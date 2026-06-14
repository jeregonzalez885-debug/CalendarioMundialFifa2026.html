<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mundial 2026 — Llave Completa</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;900&family=Barlow:wght@400;500;600&display=swap');

  :root {
    --pitch: #1a3a2a;
    --grass: #22543d;
    --gold: #e8a830;
    --gold-dim: #a07020;
    --white: #f5f0e8;
    --grey: #8a8a8a;
    --card: #0f2a1e;
    --border: #2a5a3a;
    --red: #c0392b;
    --blue: #2980b9;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: #0a1a10;
    color: var(--white);
    font-family: 'Barlow', sans-serif;
    font-size: 14px;
    min-height: 100vh;
  }

  /* HEADER */
  header {
    background: linear-gradient(135deg, #0a1a10 0%, #1a3a2a 50%, #0a1a10 100%);
    border-bottom: 2px solid var(--gold);
    padding: 24px 20px 18px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  header::before {
    content: '';
    position: absolute;
    top: -40px; left: 50%;
    transform: translateX(-50%);
    width: 300px; height: 300px;
    background: radial-gradient(circle, rgba(232,168,48,0.08) 0%, transparent 70%);
    pointer-events: none;
  }
  .trophy { font-size: 32px; display: block; margin-bottom: 6px; }
  h1 {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 900;
    font-size: clamp(28px, 6vw, 52px);
    letter-spacing: 0.05em;
    text-transform: uppercase;
    color: var(--gold);
    line-height: 1;
  }
  .subtitle {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 14px;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--grey);
    margin-top: 6px;
  }
  .dates {
    display: inline-flex;
    gap: 8px;
    margin-top: 12px;
    background: rgba(232,168,48,0.1);
    border: 1px solid rgba(232,168,48,0.3);
    border-radius: 20px;
    padding: 5px 14px;
    font-size: 12px;
    color: var(--gold);
    letter-spacing: 0.1em;
  }

  /* TABS */
  .tabs {
    display: flex;
    gap: 0;
    border-bottom: 2px solid var(--border);
    background: #0a1a10;
    position: sticky;
    top: 0;
    z-index: 100;
    overflow-x: auto;
  }
  .tab {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700;
    font-size: 13px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 12px 18px;
    cursor: pointer;
    border: none;
    background: transparent;
    color: var(--grey);
    white-space: nowrap;
    border-bottom: 3px solid transparent;
    margin-bottom: -2px;
    transition: all 0.2s;
  }
  .tab:hover { color: var(--white); }
  .tab.active { color: var(--gold); border-bottom-color: var(--gold); }

  /* SECTIONS */
  .section { display: none; padding: 20px 16px; }
  .section.active { display: block; }

  /* GRUPOS */
  .grupos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 14px;
    max-width: 1200px;
    margin: 0 auto;
  }
  .grupo-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    overflow: hidden;
  }
  .grupo-header {
    background: var(--grass);
    padding: 8px 14px;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .grupo-letra {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 900;
    font-size: 22px;
    color: var(--gold);
    line-height: 1;
  }
  .grupo-titulo {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 12px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: rgba(245,240,232,0.6);
  }
  .grupo-teams { padding: 10px 0; }
  .team-row {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 7px 14px;
    transition: background 0.15s;
  }
  .team-row:hover { background: rgba(255,255,255,0.04); }
  .team-flag { font-size: 20px; width: 26px; text-align: center; }
  .team-name { font-weight: 500; font-size: 13px; flex: 1; }
  .team-seed {
    font-size: 10px;
    background: rgba(232,168,48,0.15);
    color: var(--gold-dim);
    border-radius: 3px;
    padding: 1px 5px;
    font-family: 'Barlow Condensed', sans-serif;
    letter-spacing: 0.05em;
  }

  /* FIXTURE */
  .fixture-container { max-width: 900px; margin: 0 auto; }
  .jornada-block { margin-bottom: 28px; }
  .jornada-label {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700;
    font-size: 13px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    padding: 6px 0;
    border-bottom: 1px solid var(--border);
    margin-bottom: 10px;
  }
  .partido-row {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 9px 12px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 6px;
    margin-bottom: 6px;
    transition: border-color 0.2s;
  }
  .partido-row:hover { border-color: rgba(232,168,48,0.4); }
  .partido-grupo-badge {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700;
    font-size: 11px;
    background: var(--grass);
    color: var(--gold);
    border-radius: 4px;
    padding: 2px 7px;
    min-width: 28px;
    text-align: center;
  }
  .partido-teams {
    flex: 1;
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 13px;
    font-weight: 500;
  }
  .vs-badge {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700;
    font-size: 11px;
    color: var(--grey);
    padding: 0 3px;
  }
  .partido-hora {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 12px;
    color: var(--grey);
    white-space: nowrap;
  }
  .partido-sede {
    font-size: 11px;
    color: rgba(138,138,138,0.7);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    max-width: 120px;
  }
  @media(max-width: 600px) {
    .partido-sede { display: none; }
    .partido-hora { display: none; }
  }

  /* LLAVE ELIMINATORIA */
  .bracket-container {
    max-width: 1100px;
    margin: 0 auto;
    overflow-x: auto;
    padding-bottom: 20px;
  }
  .bracket-intro {
    background: rgba(232,168,48,0.08);
    border: 1px solid rgba(232,168,48,0.2);
    border-radius: 8px;
    padding: 14px 16px;
    margin-bottom: 20px;
    font-size: 13px;
    color: rgba(245,240,232,0.8);
    line-height: 1.6;
  }
  .bracket-intro strong { color: var(--gold); }

  .ronda-section { margin-bottom: 30px; }
  .ronda-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 900;
    font-size: 18px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--white);
    padding: 8px 0;
    border-bottom: 2px solid var(--border);
    margin-bottom: 14px;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .ronda-dates {
    font-size: 12px;
    color: var(--gold);
    font-weight: 400;
    letter-spacing: 0.05em;
  }
  .partidos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 10px;
  }
  .bracket-match {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    overflow: hidden;
    transition: border-color 0.2s, transform 0.15s;
  }
  .bracket-match:hover { border-color: rgba(232,168,48,0.5); transform: translateY(-1px); }
  .match-header {
    background: rgba(255,255,255,0.04);
    padding: 6px 12px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid var(--border);
  }
  .match-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 11px;
    color: var(--gold-dim);
    letter-spacing: 0.1em;
  }
  .match-info {
    font-size: 10px;
    color: var(--grey);
    text-align: right;
  }
  .match-teams {
    padding: 10px 12px;
    display: flex;
    flex-direction: column;
    gap: 0;
  }
  .match-team {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 6px 0;
    font-size: 13px;
    font-weight: 500;
  }
  .match-team + .match-team {
    border-top: 1px solid rgba(42,90,58,0.5);
  }
  .match-flag { font-size: 18px; width: 24px; text-align: center; }
  .match-label { flex: 1; }
  .match-label .team-known { color: var(--white); }
  .match-label .team-tbd { color: var(--grey); font-style: italic; font-size: 12px; }

  /* FINAL ESPECIAL */
  .final-card {
    max-width: 480px;
    margin: 0 auto;
    background: linear-gradient(135deg, #1a3a2a, #0f2a1e);
    border: 2px solid var(--gold);
    border-radius: 12px;
    overflow: hidden;
  }
  .final-header {
    background: var(--gold);
    padding: 14px 20px;
    text-align: center;
  }
  .final-header .final-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 900;
    font-size: 22px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: #0a1a10;
  }
  .final-header .final-subtitle {
    font-size: 11px;
    color: rgba(10,26,16,0.7);
    margin-top: 2px;
    letter-spacing: 0.1em;
  }
  .final-body { padding: 20px; }
  .final-team {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 16px;
    background: rgba(255,255,255,0.04);
    border-radius: 6px;
    font-size: 16px;
    font-weight: 600;
    color: var(--grey);
    font-style: italic;
  }
  .final-vs {
    text-align: center;
    padding: 10px;
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 900;
    font-size: 24px;
    color: var(--gold);
  }
  .final-stadium {
    text-align: center;
    margin-top: 14px;
    font-size: 12px;
    color: rgba(138,138,138,0.8);
  }

  /* SEARCH */
  .search-bar {
    position: relative;
    margin-bottom: 16px;
    max-width: 400px;
  }
  .search-bar input {
    width: 100%;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 9px 12px 9px 36px;
    color: var(--white);
    font-size: 13px;
    outline: none;
    font-family: 'Barlow', sans-serif;
    transition: border-color 0.2s;
  }
  .search-bar input:focus { border-color: var(--gold); }
  .search-icon {
    position: absolute;
    left: 10px;
    top: 50%;
    transform: translateY(-50%);
    color: var(--grey);
    font-size: 14px;
  }

  /* STATS ROW */
  .stats-row {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    margin-bottom: 20px;
  }
  .stat-pill {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 6px 14px;
    font-size: 12px;
    display: flex;
    gap: 6px;
    align-items: center;
  }
  .stat-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700;
    font-size: 16px;
    color: var(--gold);
  }
  .stat-label { color: var(--grey); }

  .filter-row {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 14px;
  }
  .filter-btn {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 5px 10px;
    font-size: 11px;
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--grey);
    cursor: pointer;
    transition: all 0.15s;
  }
  .filter-btn:hover, .filter-btn.active { background: var(--grass); color: var(--gold); border-color: var(--gold-dim); }
</style>
</head>
<body>

<header>
  <span class="trophy">🏆</span>
  <h1>FIFA World Cup 2026</h1>
  <div class="subtitle">Estados Unidos · México · Canadá</div>
  <div class="dates">📅 11 de junio — 19 de julio de 2026</div>
</header>

<div class="tabs">
  <button class="tab active" onclick="showTab('grupos')">⚽ Grupos</button>
  <button class="tab" onclick="showTab('fixture')">📅 Fixture</button>
  <button class="tab" onclick="showTab('llave')">🎯 Llave</button>
</div>

<!-- ===== GRUPOS ===== -->
<div id="tab-grupos" class="section active">
  <div style="max-width:1200px;margin:0 auto">
    <div class="stats-row">
      <div class="stat-pill"><span class="stat-num">48</span><span class="stat-label">selecciones</span></div>
      <div class="stat-pill"><span class="stat-num">12</span><span class="stat-label">grupos</span></div>
      <div class="stat-pill"><span class="stat-num">104</span><span class="stat-label">partidos</span></div>
      <div class="stat-pill"><span class="stat-num">3</span><span class="stat-label">países sede</span></div>
    </div>
    <div class="grupos-grid" id="grupos-grid"></div>
  </div>
</div>

<!-- ===== FIXTURE ===== -->
<div id="tab-fixture" class="section">
  <div class="fixture-container">
    <div class="search-bar">
      <span class="search-icon">🔍</span>
      <input type="text" id="search-fixture" placeholder="Buscar selección..." oninput="filterFixture(this.value)">
    </div>
    <div class="filter-row" id="filter-grupos"></div>
    <div id="fixture-list"></div>
  </div>
</div>

<!-- ===== LLAVE ===== -->
<div id="tab-llave" class="section">
  <div class="bracket-container">
    <div class="bracket-intro">
      <strong>Nuevo formato 2026:</strong> 32 equipos avanzan a la fase eliminatoria — los 2 primeros de cada grupo (24) más los <strong>8 mejores terceros</strong>. Hay una nueva <strong>Ronda de 32</strong> (16avos) antes de los octavos. El campeón jugará <strong>7 partidos</strong> en total.
    </div>
    <div id="bracket-content"></div>
  </div>
</div>

<script>
// ============ DATOS ============

const grupos = {
  A: { equipos: [['🇲🇽','México','Anfitrión'],['🇿🇦','Sudáfrica',''],['🇰🇷','Corea del Sur',''],['🇨🇿','República Checa','']] },
  B: { equipos: [['🇨🇦','Canadá','Anfitrión'],['🇧🇦','Bosnia y Herzegovina',''],['🇶🇦','Qatar',''],['🇨🇭','Suiza','']] },
  C: { equipos: [['🇧🇷','Brasil',''],['🇲🇦','Marruecos',''],['🇭🇹','Haití',''],['🏴󠁧󠁢󠁳󠁣󠁴󠁿','Escocia','']] },
  D: { equipos: [['🇺🇸','Estados Unidos','Anfitrión'],['🇵🇾','Paraguay',''],['🇦🇺','Australia',''],['🇹🇷','Turquía','']] },
  E: { equipos: [['🇩🇪','Alemania',''],['🇨🇼','Curazao',''],['🇨🇮','Costa de Marfil',''],['🇪🇨','Ecuador','']] },
  F: { equipos: [['🇳🇱','Países Bajos',''],['🇯🇵','Japón',''],['🇸🇪','Suecia',''],['🇹🇳','Túnez','']] },
  G: { equipos: [['🇧🇪','Bélgica',''],['🇪🇬','Egipto',''],['🇮🇷','Irán',''],['🇳🇿','Nueva Zelanda','']] },
  H: { equipos: [['🇪🇸','España',''],['🇨🇻','Cabo Verde',''],['🇸🇦','Arabia Saudita',''],['🇺🇾','Uruguay','']] },
  I: { equipos: [['🇫🇷','Francia',''],['🇸🇳','Senegal',''],['🇮🇶','Irak',''],['🇳🇴','Noruega','']] },
  J: { equipos: [['🇦🇷','Argentina','Campeón'],['🇩🇿','Argelia',''],['🇦🇹','Austria',''],['🇯🇴','Jordania','']] },
  K: { equipos: [['🇵🇹','Portugal',''],['🇨🇩','RD Congo',''],['🇺🇿','Uzbekistán',''],['🇨🇴','Colombia','']] },
  L: { equipos: [['🏴󠁧󠁢󠁥󠁮󠁧󠁿','Inglaterra',''],['🇭🇷','Croacia',''],['🇬🇭','Ghana',''],['🇵🇦','Panamá','']] },
};

const fixture = [
  { fecha:'Jue 11 Jun', partidos:[
    {g:'A', local:'🇲🇽 México', visita:'Sudáfrica 🇿🇦', hora:'16:00 ARG', sede:'Azteca, Cdad. de México'},
    {g:'A', local:'🇰🇷 Corea del Sur', visita:'R. Checa 🇨🇿', hora:'23:00 ARG', sede:'Guadalajara'},
  ]},
  { fecha:'Vie 12 Jun', partidos:[
    {g:'B', local:'🇨🇦 Canadá', visita:'Bosnia y Herz. 🇧🇦', hora:'16:00 ARG', sede:'Toronto'},
    {g:'D', local:'🇺🇸 Estados Unidos', visita:'Paraguay 🇵🇾', hora:'22:00 ARG', sede:'Los Ángeles'},
  ]},
  { fecha:'Sáb 13 Jun', partidos:[
    {g:'B', local:'🇶🇦 Qatar', visita:'Suiza 🇨🇭', hora:'16:00 ARG', sede:'San Francisco'},
    {g:'C', local:'🇧🇷 Brasil', visita:'Marruecos 🇲🇦', hora:'19:00 ARG', sede:'Nueva Jersey'},
    {g:'C', local:'🇭🇹 Haití', visita:'Escocia 🏴󠁧󠁢󠁳󠁣󠁴󠁿', hora:'22:00 ARG', sede:'Boston'},
    {g:'D', local:'🇦🇺 Australia', visita:'Turquía 🇹🇷', hora:'01:00 ARG', sede:'Vancouver'},
  ]},
  { fecha:'Dom 14 Jun', partidos:[
    {g:'E', local:'🇩🇪 Alemania', visita:'Curazao 🇨🇼', hora:'14:00 ARG', sede:'Houston'},
    {g:'F', local:'🇳🇱 Países Bajos', visita:'Japón 🇯🇵', hora:'17:00 ARG', sede:'Dallas'},
    {g:'E', local:'🇨🇮 Costa de Marfil', visita:'Ecuador 🇪🇨', hora:'20:00 ARG', sede:'Philadelphia'},
    {g:'F', local:'🇸🇪 Suecia', visita:'Túnez 🇹🇳', hora:'23:00 ARG', sede:'Monterrey'},
  ]},
  { fecha:'Lun 15 Jun', partidos:[
    {g:'H', local:'🇪🇸 España', visita:'Cabo Verde 🇨🇻', hora:'13:00 ARG', sede:'Atlanta'},
    {g:'G', local:'🇧🇪 Bélgica', visita:'Egipto 🇪🇬', hora:'16:00 ARG', sede:'Seattle'},
    {g:'H', local:'🇸🇦 Arabia Saudita', visita:'Uruguay 🇺🇾', hora:'19:00 ARG', sede:'Miami'},
    {g:'G', local:'🇮🇷 Irán', visita:'Nueva Zelanda 🇳🇿', hora:'22:00 ARG', sede:'Los Ángeles'},
  ]},
  { fecha:'Mar 16 Jun', partidos:[
    {g:'I', local:'🇫🇷 Francia', visita:'Senegal 🇸🇳', hora:'16:00 ARG', sede:'Nueva Jersey'},
    {g:'I', local:'🇮🇶 Irak', visita:'Noruega 🇳🇴', hora:'19:00 ARG', sede:'Boston'},
    {g:'J', local:'🇦🇷 Argentina', visita:'Argelia 🇩🇿', hora:'22:00 ARG', sede:'Kansas City'},
    {g:'J', local:'🇦🇹 Austria', visita:'Jordania 🇯🇴', hora:'01:00 ARG', sede:'San Francisco'},
  ]},
  { fecha:'Mié 17 Jun', partidos:[
    {g:'K', local:'🇵🇹 Portugal', visita:'RD Congo 🇨🇩', hora:'14:00 ARG', sede:'Houston'},
    {g:'L', local:'🏴󠁧󠁢󠁥󠁮󠁧󠁿 Inglaterra', visita:'Croacia 🇭🇷', hora:'17:00 ARG', sede:'Dallas'},
    {g:'L', local:'🇬🇭 Ghana', visita:'Panamá 🇵🇦', hora:'20:00 ARG', sede:'Toronto'},
    {g:'K', local:'🇺🇿 Uzbekistán', visita:'Colombia 🇨🇴', hora:'23:00 ARG', sede:'Cdad. de México'},
  ]},
  { fecha:'Jue 18 Jun', partidos:[
    {g:'A', local:'🇨🇿 R. Checa', visita:'Sudáfrica 🇿🇦', hora:'13:00 ARG', sede:'Atlanta'},
    {g:'B', local:'🇨🇭 Suiza', visita:'Bosnia y Herz. 🇧🇦', hora:'16:00 ARG', sede:'Los Ángeles'},
    {g:'B', local:'🇨🇦 Canadá', visita:'Qatar 🇶🇦', hora:'19:00 ARG', sede:'Vancouver'},
    {g:'A', local:'🇲🇽 México', visita:'Corea del Sur 🇰🇷', hora:'22:00 ARG', sede:'Guadalajara'},
  ]},
  { fecha:'Vie 19 Jun', partidos:[
    {g:'D', local:'🇺🇸 Estados Unidos', visita:'Australia 🇦🇺', hora:'16:00 ARG', sede:'Seattle'},
    {g:'C', local:'🏴󠁧󠁢󠁳󠁣󠁴󠁿 Escocia', visita:'Marruecos 🇲🇦', hora:'19:00 ARG', sede:'Boston'},
    {g:'C', local:'🇧🇷 Brasil', visita:'Haití 🇭🇹', hora:'21:30 ARG', sede:'Philadelphia'},
    {g:'D', local:'🇹🇷 Turquía', visita:'Paraguay 🇵🇾', hora:'00:00 ARG', sede:'San Francisco'},
  ]},
  { fecha:'Sáb 20 Jun', partidos:[
    {g:'F', local:'🇳🇱 Países Bajos', visita:'Suecia 🇸🇪', hora:'14:00 ARG', sede:'Houston'},
    {g:'E', local:'🇩🇪 Alemania', visita:'Costa de Marfil 🇨🇮', hora:'17:00 ARG', sede:'Toronto'},
    {g:'E', local:'🇪🇨 Ecuador', visita:'Curazao 🇨🇼', hora:'23:00 ARG', sede:'Kansas City'},
    {g:'F', local:'🇹🇳 Túnez', visita:'Japón 🇯🇵', hora:'01:00 ARG', sede:'Monterrey'},
  ]},
  { fecha:'Dom 21 Jun', partidos:[
    {g:'H', local:'🇪🇸 España', visita:'Arabia Saudita 🇸🇦', hora:'13:00 ARG', sede:'Atlanta'},
    {g:'G', local:'🇧🇪 Bélgica', visita:'Irán 🇮🇷', hora:'16:00 ARG', sede:'Los Ángeles'},
    {g:'H', local:'🇺🇾 Uruguay', visita:'Cabo Verde 🇨🇻', hora:'19:00 ARG', sede:'Miami'},
    {g:'G', local:'🇳🇿 Nueva Zelanda', visita:'Egipto 🇪🇬', hora:'22:00 ARG', sede:'Vancouver'},
  ]},
  { fecha:'Lun 22 Jun', partidos:[
    {g:'J', local:'🇦🇷 Argentina', visita:'Austria 🇦🇹', hora:'14:00 ARG', sede:'Dallas'},
    {g:'I', local:'🇫🇷 Francia', visita:'Irak 🇮🇶', hora:'18:00 ARG', sede:'Philadelphia'},
    {g:'I', local:'🇳🇴 Noruega', visita:'Senegal 🇸🇳', hora:'21:00 ARG', sede:'Nueva Jersey'},
    {g:'J', local:'🇯🇴 Jordania', visita:'Argelia 🇩🇿', hora:'00:00 ARG', sede:'San Francisco'},
  ]},
  { fecha:'Mar 23 Jun', partidos:[
    {g:'K', local:'🇵🇹 Portugal', visita:'Uzbekistán 🇺🇿', hora:'14:00 ARG', sede:'Houston'},
    {g:'L', local:'🏴󠁧󠁢󠁥󠁮󠁧󠁿 Inglaterra', visita:'Ghana 🇬🇭', hora:'17:00 ARG', sede:'Boston'},
    {g:'L', local:'🇵🇦 Panamá', visita:'Croacia 🇭🇷', hora:'20:00 ARG', sede:'Toronto'},
    {g:'K', local:'🇨🇴 Colombia', visita:'RD Congo 🇨🇩', hora:'23:00 ARG', sede:'Guadalajara'},
  ]},
  { fecha:'Mié 24 Jun', partidos:[
    {g:'B', local:'🇨🇭 Suiza', visita:'Canadá 🇨🇦', hora:'16:00 ARG', sede:'Vancouver'},
    {g:'B', local:'🇧🇦 Bosnia y Herz.', visita:'Qatar 🇶🇦', hora:'16:00 ARG', sede:'Toronto'},
    {g:'A', local:'🇲🇽 México', visita:'Sudáfrica 🇿🇦', hora:'22:00 ARG', sede:'Azteca'},
    {g:'A', local:'🇰🇷 Corea del Sur', visita:'R. Checa 🇨🇿', hora:'22:00 ARG', sede:'Atlanta'},
  ]},
  { fecha:'Jue 25 Jun', partidos:[
    {g:'C', local:'🇧🇷 Brasil', visita:'Escocia 🏴󠁧󠁢󠁳󠁣󠁴󠁿', hora:'16:00 ARG', sede:'Nueva Jersey'},
    {g:'C', local:'🇲🇦 Marruecos', visita:'Haití 🇭🇹', hora:'16:00 ARG', sede:'Boston'},
    {g:'D', local:'🇺🇸 Estados Unidos', visita:'Turquía 🇹🇷', hora:'22:00 ARG', sede:'Seattle'},
    {g:'D', local:'🇵🇾 Paraguay', visita:'Australia 🇦🇺', hora:'22:00 ARG', sede:'San Francisco'},
  ]},
  { fecha:'Vie 26 Jun', partidos:[
    {g:'E', local:'🇩🇪 Alemania', visita:'Ecuador 🇪🇨', hora:'16:00 ARG', sede:'Dallas'},
    {g:'E', local:'🇨🇮 Costa de Marfil', visita:'Curazao 🇨🇼', hora:'16:00 ARG', sede:'Houston'},
    {g:'F', local:'🇳🇱 Países Bajos', visita:'Túnez 🇹🇳', hora:'22:00 ARG', sede:'Kansas City'},
    {g:'F', local:'🇯🇵 Japón', visita:'Suecia 🇸🇪', hora:'22:00 ARG', sede:'Monterrey'},
  ]},
  { fecha:'Sáb 27 Jun', partidos:[
    {g:'G', local:'🇧🇪 Bélgica', visita:'Nueva Zelanda 🇳🇿', hora:'16:00 ARG', sede:'Los Ángeles'},
    {g:'G', local:'🇮🇷 Irán', visita:'Egipto 🇪🇬', hora:'16:00 ARG', sede:'Vancouver'},
    {g:'H', local:'🇪🇸 España', visita:'Uruguay 🇺🇾', hora:'22:00 ARG', sede:'Miami'},
    {g:'H', local:'🇸🇦 Arabia Saudita', visita:'Cabo Verde 🇨🇻', hora:'22:00 ARG', sede:'Atlanta'},
  ]},
  { fecha:'Dom 28 Jun', partidos:[
    {g:'I', local:'🇫🇷 Francia', visita:'Noruega 🇳🇴', hora:'16:00 ARG', sede:'Philadelphia'},
    {g:'I', local:'🇸🇳 Senegal', visita:'Irak 🇮🇶', hora:'16:00 ARG', sede:'Nueva Jersey'},
    {g:'J', local:'🇦🇷 Argentina', visita:'Jordania 🇯🇴', hora:'23:00 ARG', sede:'Dallas'},
    {g:'J', local:'🇩🇿 Argelia', visita:'Austria 🇦🇹', hora:'23:00 ARG', sede:'Kansas City'},
  ]},
  { fecha:'Lun 29 Jun', partidos:[
    {g:'K', local:'🇵🇹 Portugal', visita:'Colombia 🇨🇴', hora:'16:00 ARG', sede:'Guadalajara'},
    {g:'K', local:'🇨🇩 RD Congo', visita:'Uzbekistán 🇺🇿', hora:'16:00 ARG', sede:'Houston'},
    {g:'L', local:'🏴󠁧󠁢󠁥󠁮󠁧󠁿 Inglaterra', visita:'Panamá 🇵🇦', hora:'22:00 ARG', sede:'Boston'},
    {g:'L', local:'🇭🇷 Croacia', visita:'Ghana 🇬🇭', hora:'22:00 ARG', sede:'Los Ángeles'},
  ]},
];

const bracket = {
  r32: {
    title: 'Ronda de 32 — Dieciseisavos',
    dates: '28 Jun – 3 Jul',
    partidos: [
      {num:'M73', fecha:'28 Jun', hora:'15:00 ET', t1:'2° Grupo A', t2:'2° Grupo B', sede:'SoFi, Los Ángeles'},
      {num:'M74', fecha:'29 Jun', hora:'16:30 ET', t1:'1° Grupo E', t2:'3° mejor A/B/C/D/F', sede:'Gillette, Boston'},
      {num:'M75', fecha:'29 Jun', hora:'21:00 ET', t1:'1° Grupo F', t2:'2° Grupo C', sede:'BBVA, Monterrey'},
      {num:'M76', fecha:'29 Jun', hora:'13:00 ET', t1:'1° Grupo C', t2:'2° Grupo F', sede:'NRG, Houston'},
      {num:'M77', fecha:'30 Jun', hora:'17:00 ET', t1:'1° Grupo I', t2:'3° mejor C/D/F/G/H', sede:'MetLife, Nueva Jersey'},
      {num:'M78', fecha:'30 Jun', hora:'13:00 ET', t1:'2° Grupo E', t2:'2° Grupo I', sede:'AT&T, Dallas'},
      {num:'M79', fecha:'30 Jun', hora:'21:00 ET', t1:'1° Grupo A', t2:'3° mejor C/E/F/H/I', sede:'Azteca, Cdad. México'},
      {num:'M80', fecha:'1 Jul', hora:'12:00 ET', t1:'1° Grupo L', t2:'3° mejor E/H/I/J/K', sede:'Mercedes-Benz, Atlanta'},
      {num:'M81', fecha:'1 Jul', hora:'20:00 ET', t1:'1° Grupo D', t2:'3° mejor B/E/F/I/J', sede:'Levi\'s, San Francisco'},
      {num:'M82', fecha:'1 Jul', hora:'16:00 ET', t1:'1° Grupo G', t2:'3° mejor A/E/H/I/J', sede:'Lumen Field, Seattle'},
      {num:'M83', fecha:'2 Jul', hora:'19:00 ET', t1:'2° Grupo K', t2:'2° Grupo L', sede:'BMO Field, Toronto'},
      {num:'M84', fecha:'2 Jul', hora:'15:00 ET', t1:'1° Grupo H', t2:'2° Grupo J', sede:'SoFi, Los Ángeles'},
      {num:'M85', fecha:'2 Jul', hora:'23:00 ET', t1:'1° Grupo B', t2:'3° mejor E/F/G/I/J', sede:'BC Place, Vancouver'},
      {num:'M86', fecha:'3 Jul', hora:'18:00 ET', t1:'1° Grupo J', t2:'2° Grupo H', sede:'Hard Rock, Miami'},
      {num:'M87', fecha:'3 Jul', hora:'21:30 ET', t1:'1° Grupo K', t2:'3° mejor D/E/I/J/L', sede:'Arrowhead, Kansas City'},
      {num:'M88', fecha:'3 Jul', hora:'14:00 ET', t1:'2° Grupo D', t2:'2° Grupo G', sede:'AT&T, Dallas'},
    ]
  },
  r16: {
    title: 'Octavos de Final',
    dates: '4–7 Jul',
    partidos: [
      {num:'M89', fecha:'4 Jul', hora:'17:00 ET', t1:'Gan. M74', t2:'Gan. M77', sede:'Lincoln, Filadelfia'},
      {num:'M90', fecha:'4 Jul', hora:'13:00 ET', t1:'Gan. M73', t2:'Gan. M75', sede:'NRG, Houston'},
      {num:'M91', fecha:'5 Jul', hora:'16:00 ET', t1:'Gan. M76', t2:'Gan. M78', sede:'MetLife, Nueva Jersey'},
      {num:'M92', fecha:'5 Jul', hora:'20:00 ET', t1:'Gan. M79', t2:'Gan. M80', sede:'Azteca, Cdad. México'},
      {num:'M93', fecha:'6 Jul', hora:'15:00 ET', t1:'Gan. M83', t2:'Gan. M84', sede:'AT&T, Dallas'},
      {num:'M94', fecha:'6 Jul', hora:'20:00 ET', t1:'Gan. M81', t2:'Gan. M82', sede:'Lumen, Seattle'},
      {num:'M95', fecha:'7 Jul', hora:'12:00 ET', t1:'Gan. M86', t2:'Gan. M88', sede:'Mercedes-Benz, Atlanta'},
      {num:'M96', fecha:'7 Jul', hora:'16:00 ET', t1:'Gan. M85', t2:'Gan. M87', sede:'BC Place, Vancouver'},
    ]
  },
  qf: {
    title: 'Cuartos de Final',
    dates: '9–11 Jul',
    partidos: [
      {num:'M97', fecha:'9 Jul', hora:'16:00 ET', t1:'Gan. M89', t2:'Gan. M90', sede:'Gillette, Boston'},
      {num:'M98', fecha:'10 Jul', hora:'15:00 ET', t1:'Gan. M93', t2:'Gan. M94', sede:'SoFi, Los Ángeles'},
      {num:'M99', fecha:'11 Jul', hora:'17:00 ET', t1:'Gan. M91', t2:'Gan. M92', sede:'Hard Rock, Miami'},
      {num:'M100', fecha:'11 Jul', hora:'21:00 ET', t1:'Gan. M95', t2:'Gan. M96', sede:'Arrowhead, Kansas City'},
    ]
  },
  sf: {
    title: 'Semifinales',
    dates: '14–15 Jul',
    partidos: [
      {num:'M101', fecha:'14 Jul', hora:'15:00 ET', t1:'Gan. M97', t2:'Gan. M98', sede:'AT&T Stadium, Dallas'},
      {num:'M102', fecha:'15 Jul', hora:'15:00 ET', t1:'Gan. M99', t2:'Gan. M100', sede:'Mercedes-Benz, Atlanta'},
    ]
  },
  tp: {
    title: 'Tercer Puesto',
    dates: '18 Jul',
    partidos: [
      {num:'M103', fecha:'18 Jul', hora:'17:00 ET', t1:'Perdedor M101', t2:'Perdedor M102', sede:'Hard Rock, Miami'},
    ]
  }
};

// ============ RENDER GRUPOS ============
function renderGrupos() {
  const container = document.getElementById('grupos-grid');
  container.innerHTML = Object.entries(grupos).map(([letra, data]) => `
    <div class="grupo-card">
      <div class="grupo-header">
        <div class="grupo-letra">${letra}</div>
        <div>
          <div class="grupo-titulo">Grupo ${letra}</div>
        </div>
      </div>
      <div class="grupo-teams">
        ${data.equipos.map(([flag, nombre, seed]) => `
          <div class="team-row">
            <span class="team-flag">${flag}</span>
            <span class="team-name">${nombre}</span>
            ${seed ? `<span class="team-seed">${seed}</span>` : ''}
          </div>
        `).join('')}
      </div>
    </div>
  `).join('');
}

// ============ RENDER FIXTURE ============
let activeFilter = 'TODOS';

function buildFilterBtns() {
  const row = document.getElementById('filter-grupos');
  const grupos_list = ['TODOS','A','B','C','D','E','F','G','H','I','J','K','L'];
  row.innerHTML = grupos_list.map(g => `
    <button class="filter-btn ${g==='TODOS'?'active':''}" onclick="setFilter('${g}')">${g === 'TODOS' ? 'Todos' : 'Grupo '+g}</button>
  `).join('');
}

function setFilter(g) {
  activeFilter = g;
  document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
  event.target.classList.add('active');
  filterFixture(document.getElementById('search-fixture').value);
}

function renderFixture(jornadas) {
  const container = document.getElementById('fixture-list');
  container.innerHTML = jornadas.map(j => {
    const pFiltered = j.partidos.filter(p => activeFilter === 'TODOS' || p.g === activeFilter);
    if (!pFiltered.length) return '';
    return `
      <div class="jornada-block">
        <div class="jornada-label">📅 ${j.fecha}</div>
        ${pFiltered.map(p => `
          <div class="partido-row">
            <span class="partido-grupo-badge">${p.g}</span>
            <div class="partido-teams">
              <span>${p.local}</span>
              <span class="vs-badge">vs</span>
              <span>${p.visita}</span>
            </div>
            <span class="partido-hora">${p.hora}</span>
            <span class="partido-sede">${p.sede}</span>
          </div>
        `).join('')}
      </div>
    `;
  }).join('');
}

function filterFixture(query) {
  const q = query.toLowerCase();
  const filtered = fixture.map(j => ({
    ...j,
    partidos: j.partidos.filter(p =>
      (activeFilter === 'TODOS' || p.g === activeFilter) &&
      (p.local.toLowerCase().includes(q) || p.visita.toLowerCase().includes(q))
    )
  }));
  renderFixture(filtered);
}

// ============ RENDER BRACKET ============
function renderBracket() {
  const container = document.getElementById('bracket-content');

  const roundsHtml = Object.entries(bracket).filter(([k]) => k !== 'final').map(([key, round]) => {
    const isSingle = round.partidos.length <= 2;
    return `
      <div class="ronda-section">
        <div class="ronda-title">
          ${round.title}
          <span class="ronda-dates">${round.dates}</span>
        </div>
        <div class="partidos-grid" style="${isSingle ? 'grid-template-columns: repeat(auto-fill,minmax(300px,1fr));' : ''}">
          ${round.partidos.map(p => `
            <div class="bracket-match">
              <div class="match-header">
                <span class="match-num">${p.num}</span>
                <span class="match-info">${p.fecha} · ${p.hora}<br>${p.sede}</span>
              </div>
              <div class="match-teams">
                <div class="match-team">
                  <div class="match-label"><span class="team-tbd">${p.t1}</span></div>
                </div>
                <div class="match-team">
                  <div class="match-label"><span class="team-tbd">${p.t2}</span></div>
                </div>
              </div>
            </div>
          `).join('')}
        </div>
      </div>
    `;
  }).join('');

  const finalHtml = `
    <div class="ronda-section">
      <div class="ronda-title">🏆 Gran Final <span class="ronda-dates">19 Jul</span></div>
      <div class="final-card">
        <div class="final-header">
          <div class="final-title">⚽ FINAL — MUNDIAL 2026</div>
          <div class="final-subtitle">19 de julio · MetLife Stadium, Nueva Jersey · 15:00 ET</div>
        </div>
        <div class="final-body">
          <div class="final-team">Por definir…</div>
          <div class="final-vs">VS</div>
          <div class="final-team">Por definir…</div>
          <div class="final-stadium">🏟️ MetLife Stadium, East Rutherford, New Jersey<br>Capacidad FIFA: 78.576 espectadores</div>
        </div>
      </div>
    </div>
  `;

  container.innerHTML = roundsHtml + finalHtml;
}

// ============ TAB NAVIGATION ============
function showTab(tab) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('tab-'+tab).classList.add('active');
  event.target.classList.add('active');
}

// ============ INIT ============
renderGrupos();
buildFilterBtns();
renderFixture(fixture);
renderBracket();
</script>
</body>
</html>
