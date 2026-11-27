# BeachMatch
BeachMatch – Beachvolleyball-Spieler finden, Spiele organisieren und gemeinsam spielen.
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>BeachMatch</title>
<style>
  :root{--sand:#f6e7c1;--sand2:#fff8e6;--sea:#0f7fa8;--sea-d:#0a5878;--sun:#ff9f1c;--ink:#1d2b33}
  *{box-sizing:border-box}
  body{margin:0;font-family:system-ui,sans-serif;color:var(--ink);background:var(--sand2)}
  header{background:linear-gradient(135deg,var(--sea),#35b6d8);color:#fff;padding:2rem 1rem;text-align:center}
  header h1{margin:0;font-size:2.2rem}
  header p{margin:.4rem 0 0;opacity:.95}
  main{max-width:900px;margin:0 auto;padding:1rem;display:grid;gap:1rem}
  section{background:#fff;border-radius:14px;padding:1.2rem;box-shadow:0 2px 8px #0001}
  h2{margin-top:0;color:var(--sea-d)}
  form{display:grid;gap:.7rem}
  label{font-size:.85rem;font-weight:600;display:grid;gap:.25rem}
  input,select{padding:.6rem;border:1px solid #ccd;border-radius:8px;font-size:1rem}
  button{background:var(--sun);border:0;color:#fff;font-weight:700;padding:.7rem 1rem;border-radius:8px;font-size:1rem;cursor:pointer}
  button:hover{filter:brightness(.95)}
  button.sec{background:var(--sea)}
  .row{display:grid;grid-template-columns:1fr 1fr;gap:.7rem}
  .game{border:1px solid #e5dcc0;background:var(--sand2);border-radius:10px;padding:.8rem;margin-bottom:.7rem}
  .game h3{margin:0 0 .3rem}
  .tag{display:inline-block;background:var(--sand);padding:.1rem .5rem;border-radius:99px;font-size:.8rem;margin-right:.3rem}
  .hi{background:#e6f6fb;border-left:4px solid var(--sea);padding:.6rem .8rem;border-radius:6px;margin-bottom:1rem}
  .muted{color:#667;font-size:.85rem}
  @media(max-width:520px){.row{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
  <h1>🏐 BeachMatch</h1>
  <p>Finde Mitspieler für Beachvolleyball im Sommer</p>
</header>
<main>
  <section id="reg">
    <h2>1. Registrieren</h2>
    <form id="regForm">
      <label>Name <input id="name" required></label>
      <div class="row">
        <label>E-Mail <input id="email" type="email" required></label>
        <label>Spielstärke
          <select id="level"><option>Anfänger</option><option>Mittelmässig</option><option>Pro</option></select>
        </label>
      </div>
      <button>Registrieren</button>
    </form>
  </section>

  <section id="create" hidden>
    <h2>2. Spiel erstellen</h2>
    <div class="hi" id="hello"></div>
    <form id="gameForm">
      <div class="row">
        <label>Datum <input id="date" type="date" required></label>
        <label>Uhrzeit <input id="time" type="time" required></label>
      </div>
      <label>Ort
        <select id="place"></select>
      </label>
      <div class="row">
        <label>Gewünschte Spielstärke
          <select id="glevel"><option>Anfänger</option><option>Mittelmässig</option><option>Pro</option><option>Egal</option></select>
        </label>
        <label>Gesuchte Spieler <input id="slots" type="number" min="1" max="12" value="4"></label>
      </div>
      <button class="sec">Spiel eintragen</button>
    </form>
  </section>

  <section>
    <h2>Geplante Spiele</h2>
    <label>Filter Spielstärke
      <select id="filter"><option>Alle</option><option>Anfänger</option><option>Mittelmässig</option><option>Pro</option></select>
    </label>
    <div id="games" style="margin-top:1rem"></div>
    <p class="muted">Probeseite: Daten werden nur lokal in deinem Browser gespeichert.</p>
  </section>
</main>

<script>
// Echte Orte mit Adresse (bitte vor dem Livegang prüfen und ergänzen)
const PLACES = [
  {name:"Strandbad Mythenquai", addr:"Mythenquai 95, 8002 Zürich"},
  {name:"Strandbad Tiefenbrunnen", addr:"Bellerivestrasse 200, 8008 Zürich"}
];
const $ = id => document.getElementById(id);
const load = (k,d) => { try { return JSON.parse(localStorage.getItem(k)) ?? d } catch { return d } };
const save = (k,v) => { try { localStorage.setItem(k, JSON.stringify(v)) } catch {} };

let user = load("bm_user", null);
let games = load("bm_games", [
  {id:1, date:"2027-06-12", time:"18:00", place:0, level:"Mittelmässig", slots:4, players:["Lea"]}
]);

$("place").innerHTML =
