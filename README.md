# WorkOutApp
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Theo Training">
<title>Theo Training</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
:root{
  --blue:#185FA5;--blue-light:#E6F1FB;--green:#0F6E56;--green-light:#E1F5EE;
  --red:#993C1D;--amber:#854F0B;--gray:#5F5E5A;
  --bg:#fff;--bg2:#f5f5f3;--bg3:#ebebea;
  --text:#1a1a18;--text2:#5f5e5a;--text3:#9a9994;
  --border:rgba(0,0,0,0.1);--border2:rgba(0,0,0,0.18);
  --radius:12px;--radius-sm:8px;
  --safe-top:env(safe-area-inset-top);
  --safe-bot:env(safe-area-inset-bottom);
}
@media(prefers-color-scheme:dark){
  :root{
    --bg:#1c1c1e;--bg2:#2c2c2e;--bg3:#3a3a3c;
    --text:#f2f2f7;--text2:#aeaeb2;--text3:#636366;
    --border:rgba(255,255,255,0.1);--border2:rgba(255,255,255,0.18);
    --blue-light:#0a2540;--green-light:#042d22;
  }
}
body{font-family:-apple-system,BlinkMacSystemFont,'SF Pro Text',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;padding-bottom:calc(80px + var(--safe-bot))}
/* NAV */
.nav{position:fixed;bottom:0;left:0;right:0;background:var(--bg);border-top:0.5px solid var(--border);display:flex;padding-bottom:var(--safe-bot);z-index:50}
.nav-btn{flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;padding:10px 0;background:none;border:none;cursor:pointer;color:var(--text3);font-size:10px;font-weight:500}
.nav-btn.active{color:var(--blue)}
.nav-btn svg{width:24px;height:24px;stroke:currentColor;fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
/* HEADER */
.header{padding:calc(var(--safe-top) + 16px) 16px 12px;display:flex;align-items:center;gap:12px;border-bottom:0.5px solid var(--border)}
.avatar{width:40px;height:40px;border-radius:50%;background:var(--blue);display:flex;align-items:center;justify-content:center;color:var(--blue-light);font-size:15px;font-weight:600;flex-shrink:0}
.header-info{flex:1}
.header-name{font-size:16px;font-weight:600}
.header-sub{font-size:12px;color:var(--text2);margin-top:1px}
.header-right{text-align:right}
.header-right .big{font-size:18px;font-weight:600}
.header-right .small{font-size:11px;color:var(--text2)}
/* PAGES */
.page{display:none;padding:12px 16px}
.page.active{display:block}
/* DAY SELECTOR */
.day-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:12px}
.day-card{background:var(--bg);border:0.5px solid var(--border);border-radius:var(--radius);padding:10px;cursor:pointer;text-align:left;transition:border-color 0.15s}
.day-card.selected{border-width:2px}
.day-card .day-name{font-size:11px;color:var(--text2);margin-bottom:2px}
.day-card .day-focus{font-size:11px;font-weight:600;color:var(--text);margin-bottom:5px;line-height:1.3}
.day-card .day-time{font-size:10px;color:var(--text3);margin-bottom:5px}
.progress-bar{background:var(--bg3);border-radius:3px;height:3px;overflow:hidden}
.progress-fill{height:100%;border-radius:3px;transition:width 0.3s}
.day-card .day-prog{font-size:10px;color:var(--text3);margin-top:3px}
/* WORKOUT CARD */
.workout-card{background:var(--bg);border:0.5px solid var(--border);border-radius:var(--radius);padding:14px}
.workout-header{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:14px}
.workout-title{font-size:15px;font-weight:600}
.workout-sub{font-size:12px;color:var(--text2);margin-top:2px}
.pct-big{font-size:22px;font-weight:700}
.pct-sub{font-size:11px;color:var(--text2);text-align:right}
/* BLOCKS */
.block{margin-bottom:16px}
.block-header{display:flex;align-items:center;gap:6px;margin-bottom:7px}
.block-dot{width:7px;height:7px;border-radius:50%;flex-shrink:0}
.block-label{font-size:11px;font-weight:600;letter-spacing:0.04em;text-transform:uppercase}
.block-dur{font-size:10px;color:var(--text3);margin-left:auto}
/* EXERCISE ROW */
.ex-row{display:flex;align-items:center;gap:10px;padding:9px 10px;background:var(--bg2);border-radius:var(--radius-sm);border:0.5px solid var(--border);margin-bottom:5px;transition:opacity 0.2s}
.ex-row.done{opacity:0.6;background:var(--green-light)}
.check-btn{width:22px;height:22px;border-radius:50%;border:2px solid var(--border2);background:none;cursor:pointer;flex-shrink:0;display:flex;align-items:center;justify-content:center;transition:all 0.15s}
.check-btn.done{background:var(--green);border-color:var(--green)}
.check-btn svg{width:12px;height:12px;stroke:#fff;fill:none;stroke-width:2.5;stroke-linecap:round;stroke-linejoin:round;display:none}
.check-btn.done svg{display:block}
.ex-info{flex:1;min-width:0}
.ex-name{font-size:13px;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ex-row.done .ex-name{text-decoration:line-through;color:var(--text2)}
.ex-meta{font-size:11px;color:var(--text2);margin-top:1px}
.ex-note{font-size:10px;color:var(--text3);margin-top:1px}
.weight-btn{flex-shrink:0;padding:4px 9px;border-radius:var(--radius-sm);border:0.5px solid var(--border2);background:none;color:var(--text2);font-size:11px;cursor:pointer;display:flex;align-items:center;gap:3px;white-space:nowrap}
.weight-btn.has-data{background:var(--blue-light);color:var(--blue);border-color:var(--blue);font-weight:600}
.reset-btn{margin-top:10px;font-size:12px;color:var(--text3);background:none;border:none;cursor:pointer;padding:0;display:flex;align-items:center;gap:4px}
/* MODAL */
.modal-bg{position:fixed;inset:0;background:rgba(0,0,0,0.5);z-index:100;display:none;align-items:flex-end;justify-content:center}
.modal-bg.open{display:flex}
.modal{background:var(--bg);border-radius:20px 20px 0 0;padding:20px 20px calc(20px + var(--safe-bot));width:100%;max-width:480px}
.modal-handle{width:36px;height:4px;background:var(--border2);border-radius:2px;margin:0 auto 16px}
.modal-title{font-size:16px;font-weight:600;margin-bottom:4px}
.modal-sub{font-size:12px;color:var(--text2);margin-bottom:14px}
.weight-history{margin-bottom:14px}
.history-label{font-size:12px;color:var(--text2);margin-bottom:6px;font-weight:500}
.history-row{display:flex;justify-content:space-between;align-items:center;padding:6px 10px;background:var(--bg2);border-radius:var(--radius-sm);margin-bottom:4px;font-size:13px}
.history-date{color:var(--text2)}
.history-kg{font-weight:600}
.history-diff{font-size:11px;margin-left:8px}
.diff-up{color:var(--green)}
.diff-down{color:var(--red)}
.weight-input-row{display:flex;gap:8px}
.weight-input{flex:1;padding:12px;border-radius:var(--radius-sm);border:0.5px solid var(--border2);background:var(--bg2);color:var(--text);font-size:16px;-webkit-appearance:none}
.save-btn{padding:12px 20px;border-radius:var(--radius-sm);border:none;background:var(--blue);color:#fff;font-size:15px;font-weight:600;cursor:pointer}
/* TIMER PAGE */
.timer-wrap{display:flex;flex-direction:column;align-items:center;padding-top:20px}
.timer-display{font-size:72px;font-weight:200;letter-spacing:-2px;color:var(--text);margin:20px 0}
.timer-label{font-size:14px;color:var(--text2);margin-bottom:4px;text-align:center}
.timer-phase{font-size:18px;font-weight:600;color:var(--blue);margin-bottom:20px;text-align:center}
.timer-presets{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;width:100%;margin-bottom:20px}
.preset-btn{padding:12px;background:var(--bg2);border:0.5px solid var(--border);border-radius:var(--radius-sm);font-size:13px;font-weight:600;color:var(--text);cursor:pointer;text-align:center}
.preset-btn.active{background:var(--blue-light);color:var(--blue);border-color:var(--blue)}
.timer-controls{display:flex;gap:12px;width:100%;margin-bottom:16px}
.ctrl-btn{flex:1;padding:16px;border-radius:var(--radius);border:none;font-size:16px;font-weight:600;cursor:pointer}
.ctrl-start{background:var(--blue);color:#fff}
.ctrl-reset{background:var(--bg2);color:var(--text);border:0.5px solid var(--border)}
.sets-track{width:100%;background:var(--bg2);border:0.5px solid var(--border);border-radius:var(--radius);padding:14px}
.sets-label{font-size:12px;color:var(--text2);margin-bottom:10px;font-weight:500}
.sets-row{display:flex;align-items:center;gap:12px}
.sets-num{font-size:32px;font-weight:700;flex:1;text-align:center}
.sets-btn{width:44px;height:44px;border-radius:50%;border:none;background:var(--bg3);color:var(--text);font-size:22px;cursor:pointer;display:flex;align-items:center;justify-content:center;font-weight:300}
.sets-dots{display:flex;gap:6px;justify-content:center;margin-top:10px;flex-wrap:wrap}
.set-dot{width:10px;height:10px;border-radius:50%;background:var(--bg3);border:1.5px solid var(--border2)}
.set-dot.done{background:var(--blue);border-color:var(--blue)}
/* PROGRESS PAGE */
.prog-section{margin-bottom:20px}
.prog-section-title{font-size:13px;font-weight:600;color:var(--text2);text-transform:uppercase;letter-spacing:0.04em;margin-bottom:10px}
.prog-card{background:var(--bg2);border-radius:var(--radius-sm);border:0.5px solid var(--border);padding:12px;margin-bottom:8px}
.prog-ex-name{font-size:14px;font-weight:600;margin-bottom:6px}
.prog-entries{display:flex;flex-direction:column;gap:3px}
.prog-entry{display:flex;justify-content:space-between;font-size:12px}
.prog-entry-date{color:var(--text2)}
.prog-entry-kg{font-weight:600}
.prog-empty{font-size:14px;color:var(--text3);text-align:center;padding:30px 0}
.prog-chart{display:flex;align-items:flex-end;gap:4px;height:60px;margin-top:8px}
.chart-bar{flex:1;background:var(--blue);border-radius:3px 3px 0 0;min-height:4px;position:relative}
.chart-bar-label{position:absolute;bottom:-16px;left:50%;transform:translateX(-50%);font-size:9px;color:var(--text3);white-space:nowrap}
</style>
</head>
<body>

<div class="header">
  <div class="avatar">T</div>
  <div class="header-info">
    <div class="header-name">Theo's Training Hub</div>
    <div class="header-sub">Edge Rusher · Braunschweig Lions</div>
  </div>
  <div class="header-right">
    <div class="big" id="hdr-done">0/0</div>
    <div class="small">diese Woche</div>
  </div>
</div>

<!-- PLAN PAGE -->
<div class="page active" id="page-plan">
  <div class="day-grid" id="day-grid"></div>
  <div class="workout-card" id="workout-card"></div>
</div>

<!-- TIMER PAGE -->
<div class="page" id="page-timer">
  <div class="timer-wrap">
    <div class="timer-label">Pausentimer</div>
    <div class="timer-display" id="timer-display">02:00</div>
    <div class="timer-phase" id="timer-phase">Bereit</div>
    <div class="timer-presets">
      <button class="preset-btn" onclick="setPreset(60)">1 min</button>
      <button class="preset-btn active" onclick="setPreset(120)">2 min</button>
      <button class="preset-btn" onclick="setPreset(180)">3 min</button>
      <button class="preset-btn" onclick="setPreset(90)">90 sek</button>
      <button class="preset-btn" onclick="setPreset(150)">2:30</button>
      <button class="preset-btn" onclick="setPreset(30)">30 sek</button>
    </div>
    <div class="timer-controls">
      <button class="ctrl-btn ctrl-start" id="timer-start-btn" onclick="toggleTimer()">Start</button>
      <button class="ctrl-btn ctrl-reset" onclick="resetTimer()">Reset</button>
    </div>
    <div class="sets-track">
      <div class="sets-label">Sätze tracken</div>
      <div class="sets-row">
        <button class="sets-btn" onclick="changeSets(-1)">−</button>
        <div class="sets-num"><span id="sets-done">0</span><span style="font-size:18px;color:var(--text3);font-weight:400"> / </span><span id="sets-total">4</span></div>
        <button class="sets-btn" onclick="changeSets(1)">+</button>
      </div>
      <div class="sets-dots" id="sets-dots"></div>
      <div style="display:flex;gap:8px;margin-top:10px">
        <button style="flex:1;padding:8px;border-radius:var(--radius-sm);border:0.5px solid var(--border);background:var(--bg3);color:var(--text2);font-size:12px;cursor:pointer" onclick="changeSetsTotal(-1)">− Satz gesamt</button>
        <button style="flex:1;padding:8px;border-radius:var(--radius-sm);border:0.5px solid var(--border);background:var(--bg3);color:var(--text2);font-size:12px;cursor:pointer" onclick="changeSetsTotal(1)">+ Satz gesamt</button>
      </div>
    </div>
  </div>
</div>

<!-- PROGRESS PAGE -->
<div class="page" id="page-progress">
  <div id="progress-content"></div>
</div>

<!-- BOTTOM NAV -->
<nav class="nav">
  <button class="nav-btn active" onclick="showPage('plan',this)">
    <svg viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
    Plan
  </button>
  <button class="nav-btn" onclick="showPage('timer',this)">
    <svg viewBox="0 0 24 24"><circle cx="12" cy="13" r="8"/><path d="M12 9v4l2 2"/><path d="M9 3h6"/></svg>
    Timer
  </button>
  <button class="nav-btn" onclick="showPage('progress',this);renderProgress()">
    <svg viewBox="0 0 24 24"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
    Fortschritt
  </button>
</nav>

<!-- WEIGHT MODAL -->
<div class="modal-bg" id="weight-modal">
  <div class="modal">
    <div class="modal-handle"></div>
    <div class="modal-title" id="modal-ex-name"></div>
    <div class="modal-sub" id="modal-ex-meta"></div>
    <div class="weight-history" id="modal-history"></div>
    <div class="weight-input-row">
      <input class="weight-input" type="number" inputmode="decimal" placeholder="Gewicht in kg" id="modal-kg-input" step="0.5">
      <button class="save-btn" onclick="saveWeight()">OK</button>
    </div>
  </div>
</div>

<script>
const PLAN = {
  Monday:{label:"Tag 1 – Power & Oberkörper",focus:"Power / Cleans / Push",color:"#185FA5",duration:"~85 min",
    blocks:[
      {title:"Full Body Activation",type:"activation",duration:"15 min",color:"#888780",
        ex:[
          {n:"Shoulder CARs",s:3,r:"8/Seite",rest:"–",note:"Gelenkraum",bw:true},
          {n:"Hip 90/90 Rotations",s:3,r:"8/Seite",rest:"–",note:"Hüftöffnung",bw:true},
          {n:"Bear Walk",s:3,r:"15 m",rest:"–",note:"Schulter + Core",bw:true},
          {n:"Glute Bridges",s:3,r:"12",rest:"–",note:"Posterior Chain",bw:true},
        ]},
      {title:"Plyometrics – CNS Prime",type:"plyo",duration:"10 min",color:"#185FA5",
        ex:[
          {n:"Broad Jump",s:4,r:"6",rest:"60 s",note:"Max Weite, explosiv",bw:true},
          {n:"Medball Chest Throw",s:3,r:"5",rest:"60 s",note:"Oberkörper-Power",bw:true},
        ]},
      {title:"Olympic Lifting",type:"olympic",duration:"15 min",color:"#854F0B",
        ex:[
          {n:"Hanging High Pulls",s:2,r:"8 @ 50%",rest:"90 s",note:"Aufwärmen Bewegung"},
          {n:"Hang Cleans",s:2,r:"5 @ 65%",rest:"2 min",note:"Technik sauber"},
          {n:"Cleans",s:3,r:"6 @ 70%",rest:"2 min",note:"Vollständiger Zug"},
        ]},
      {title:"Strength – Push & Pull",type:"strength",duration:"30 min",color:"#993C1D",
        ex:[
          {n:"Bankdrücken",s:3,r:"6 @ 70%",rest:"2 min",note:"Explosiv hoch"},
          {n:"Incline Bench",s:4,r:"6 @ 65%",rest:"2 min",note:"Kontrolliert runter"},
          {n:"Lawnmowers (1-Arm Row)",s:3,r:"10/Seite",rest:"90 s",note:"Retraktionsfokus"},
          {n:"Lat Pulldown",s:3,r:"10",rest:"90 s",note:"Full ROM"},
          {n:"Bent Over Rows",s:4,r:"10",rest:"90 s",note:"Explosiv hoch"},
        ]},
      {title:"Core Complex",type:"core",duration:"10 min",color:"#0F6E56",
        ex:[
          {n:"Dead Bug",s:3,r:"8/Seite",rest:"–",note:"Lumbalwirbel am Boden",bw:true},
          {n:"Pallof Press",s:3,r:"10/Seite",rest:"–",note:"Anti-Rotation",bw:true},
          {n:"Ab Wheel Rollout",s:3,r:"8",rest:"–",note:"Rücken gerade",bw:true},
        ]},
    ]},
  Wednesday:{label:"Tag 2 – Oberkörper Hypertrophie",focus:"Schultern / Arme",color:"#3B6D11",duration:"~80 min",
    blocks:[
      {title:"Full Body Activation",type:"activation",duration:"15 min",color:"#888780",
        ex:[
          {n:"Shoulder CARs",s:3,r:"8/Seite",rest:"–",note:"Gelenkraum",bw:true},
          {n:"Sit Throughs",s:3,r:"8/Seite",rest:"–",note:"T-Spine Mobilität",bw:true},
          {n:"Crab Bridges",s:3,r:"10",rest:"–",note:"Schulter + Hüfte",bw:true},
          {n:"DB External Rotations",s:3,r:"12",rest:"–",note:"Rotatorenmanschette"},
        ]},
      {title:"Strength – Schultern & Rücken",type:"strength",duration:"30 min",color:"#993C1D",
        ex:[
          {n:"DB Shoulder Press",s:4,r:"8",rest:"2 min",note:"Kontrolliert & stabil"},
          {n:"DB Raises Side & Forward",s:3,r:"10",rest:"90 s",note:"Schulter-Gesundheit"},
          {n:"Dumbbell Flys",s:4,r:"10",rest:"90 s",note:"Volle Dehnung"},
          {n:"Trap Raises / DB Shrugs",s:4,r:"bis Erschöpfung",rest:"90 s",note:"Nacken & Traps"},
          {n:"Pull-Ups",s:3,r:"max",rest:"2 min",note:"Skill → Bigs mit Band",bw:true},
          {n:"Reverse Flys",s:4,r:"10",rest:"90 s",note:"Posteriore Schulter"},
        ]},
      {title:"Arme",type:"strength",duration:"15 min",color:"#993C1D",
        ex:[
          {n:"Overhead Tricep Extension",s:4,r:"10",rest:"90 s",note:"Langer Kopf"},
          {n:"Tricep Pulldowns (Rope)",s:4,r:"bis Erschöpfung",rest:"60 s",note:"Squeeze unten"},
          {n:"Hammer Curls mit Pause",s:3,r:"10",rest:"90 s",note:"Isometrisch oben"},
          {n:"Bicep Curls",s:4,r:"bis Erschöpfung",rest:"60 s",note:"Volle ROM"},
        ]},
      {title:"Injury Prevention",type:"core",duration:"10 min",color:"#0F6E56",
        ex:[
          {n:"Neck Yes or No's",s:3,r:"50/Richtung",rest:"–",note:"Langsam & kontrolliert",bw:true},
          {n:"Band Pull-Apart",s:3,r:"15",rest:"–",note:"Hintere Schulter",bw:true},
        ]},
    ]},
  Friday:{label:"Tag 3 – Lower Body & Athletik",focus:"Beine / Speed / Reaktion",color:"#993C1D",duration:"~90 min",
    blocks:[
      {title:"Full Body Activation",type:"activation",duration:"15 min",color:"#888780",
        ex:[
          {n:"Hip CARs",s:3,r:"8/Seite",rest:"–",note:"Hüftgelenk vorbereiten",bw:true},
          {n:"Knee CARs (TKE)",s:3,r:"15",rest:"–",note:"Kniestabilität",bw:true},
          {n:"Downward Dog → Spiderman",s:3,r:"6/Seite",rest:"–",note:"Hip Flexor + T-Spine",bw:true},
          {n:"Copenhagen Plank",s:3,r:"20 s/Seite",rest:"–",note:"Adduktoren Prävention",bw:true},
        ]},
      {title:"Plyometrics – Lower Body",type:"plyo",duration:"12 min",color:"#185FA5",
        ex:[
          {n:"Hurdle Hops",s:4,r:"6",rest:"90 s",note:"Minimale Bodenzeit",bw:true},
          {n:"Single-Leg Box Jump",s:3,r:"4/Seite",rest:"90 s",note:"Weich & stabil",bw:true},
          {n:"Banded Hip Drive",s:4,r:"10",rest:"60 s",note:"Acceleration-Mechanik",bw:true},
        ]},
      {title:"Strength – Lower Body",type:"strength",duration:"35 min",color:"#993C1D",
        ex:[
          {n:"Kniebeuge",s:3,r:"6 @ 70%",rest:"2 min",note:"Tief, explosiv hoch"},
          {n:"Split Squats",s:4,r:"6/Seite",rest:"2 min",note:"Hinten Bein passiv"},
          {n:"Deadlift",s:3,r:"5 @ 70%",rest:"2:30 min",note:"Hüfte führt"},
          {n:"DB Step-Ups",s:3,r:"8/Seite",rest:"90 s",note:"Knie über Zeh"},
          {n:"Romanian Deadlift",s:3,r:"8",rest:"90 s",note:"Hamstring-Dehnung max"},
          {n:"Nordic Hamstring Curl",s:3,r:"6",rest:"2 min",note:"Verletzungsprävention"},
        ]},
      {title:"Finisher",type:"core",duration:"10 min",color:"#0F6E56",
        ex:[
          {n:"Leg Press",s:4,r:"10",rest:"90 s",note:"Hohe Fußstellung"},
          {n:"Hamstring Curls",s:3,r:"12",rest:"60 s",note:"Langsam runter"},
          {n:"Calf Raises",s:4,r:"bis Erschöpfung",rest:"60 s",note:"Explosion hoch",bw:true},
        ]},
    ]},
};

const DAYS = ["Monday","Wednesday","Friday"];
const DAY_DE = {Monday:"Montag",Wednesday:"Mittwoch",Friday:"Freitag"};

let state = JSON.parse(localStorage.getItem("theo_state")||"{}");
let weights = JSON.parse(localStorage.getItem("theo_weights")||"{}");
let selDay = state.selDay||"Monday";
let modalKey = null;

function save(){localStorage.setItem("theo_state",JSON.stringify(state));localStorage.setItem("theo_weights",JSON.stringify(weights));}

function getKey(day,bi,ei){return `${day}_${bi}_${ei}`;}
function getWKey(day,bi,exName){return `${day}_${bi}_${exName}`;}

function getDayProg(day){
  let total=0,done=0;
  PLAN[day].blocks.forEach((b,bi)=>b.ex.forEach((_,ei)=>{total++;if(state[getKey(day,bi,ei)])done++;}));
  return{done,total};
}
function getTotalProg(){
  let t=0,d=0;DAYS.forEach(day=>{const p=getDayProg(day);t+=p.total;d+=p.done;});return{done:d,total:t};
}

function renderHeader(){
  const p=getTotalProg();
  document.getElementById("hdr-done").textContent=`${p.done}/${p.total}`;
}

function renderDayGrid(){
  const g=document.getElementById("day-grid");
  g.innerHTML=DAYS.map(day=>{
    const w=PLAN[day],p=getDayProg(day),pct=p.total?Math.round(p.done/p.total*100):0;
    const sel=day===selDay;
    return`<button class="day-card${sel?" selected":""}" style="${sel?`border-color:${w.color}`:""}" onclick="selectDay('${day}')">
      <div class="day-name">${DAY_DE[day]}</div>
      <div class="day-focus">${w.focus}</div>
      <div class="day-time">⏱ ${w.duration}</div>
      <div class="progress-bar"><div class="progress-fill" style="width:${pct}%;background:${w.color}"></div></div>
      <div class="day-prog">${p.done}/${p.total}</div>
    </button>`;
  }).join("");
}

function renderWorkout(){
  const w=PLAN[selDay];
  const p=getDayProg(selDay);
  const pct=p.total?Math.round(p.done/p.total*100):0;
  let html=`<div class="workout-header">
    <div><div class="workout-title">${w.label}</div><div class="workout-sub">⏱ ${w.duration}</div></div>
    <div><div class="pct-big">${pct}%</div><div class="pct-sub">${p.done}/${p.total}</div></div>
  </div>`;
  w.blocks.forEach((block,bi)=>{
    html+=`<div class="block">
      <div class="block-header">
        <div class="block-dot" style="background:${block.color}"></div>
        <span class="block-label" style="color:${block.color}">${block.title}</span>
        <span class="block-dur">${block.duration||""}</span>
      </div>`;
    block.ex.forEach((ex,ei)=>{
      const k=getKey(selDay,bi,ei);
      const wk=getWKey(selDay,bi,ex.n);
      const done=!!state[k];
      const wdata=weights[wk]||[];
      const lastW=wdata.length?`${wdata[wdata.length-1].kg} kg`:null;
      const hasBw=ex.bw;
      html+=`<div class="ex-row${done?" done":""}">
        <button class="check-btn${done?" done":""}" onclick="toggleEx('${selDay}',${bi},${ei})">
          <svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg>
        </button>
        <div class="ex-info">
          <div class="ex-name">${ex.n}</div>
          <div class="ex-meta">${ex.s} × ${ex.r}${ex.rest!=="–"?` · Pause: ${ex.rest}`:""}</div>
          ${ex.note?`<div class="ex-note">${ex.note}</div>`:""}
        </div>
        ${!hasBw?`<button class="weight-btn${lastW?" has-data":""}" onclick="openModal('${selDay}',${bi},'${ex.n.replace(/'/g,"\\'")}',${ex.s},'${ex.r}')">
          ⚖ ${lastW||"kg"}
        </button>`:""}
      </div>`;
    });
    html+=`</div>`;
  });
  html+=`<button class="reset-btn" onclick="resetDay()">↺ Tag zurücksetzen</button>`;
  document.getElementById("workout-card").innerHTML=html;
}

function render(){renderHeader();renderDayGrid();renderWorkout();}

function selectDay(day){selDay=day;state.selDay=day;save();render();}

function toggleEx(day,bi,ei){
  const k=getKey(day,bi,ei);
  state[k]=!state[k];
  save();render();
}

function resetDay(){
  PLAN[selDay].blocks.forEach((b,bi)=>b.ex.forEach((_,ei)=>{delete state[getKey(selDay,bi,ei)];}));
  save();render();
}

// MODAL
function openModal(day,bi,exName,sets,reps){
  modalKey=getWKey(day,bi,exName);
  document.getElementById("modal-ex-name").textContent=exName;
  document.getElementById("modal-ex-meta").textContent=`${sets} × ${reps}`;
  renderModalHistory();
  document.getElementById("modal-kg-input").value="";
  document.getElementById("weight-modal").classList.add("open");
  setTimeout(()=>document.getElementById("modal-kg-input").focus(),300);
}

function renderModalHistory(){
  const h=weights[modalKey]||[];
  let html="";
  if(h.length){
    html=`<div class="history-label">Verlauf</div>`;
    h.slice().reverse().forEach((entry,i)=>{
      const origIdx=h.length-1-i;
      const prev=origIdx>0?h[origIdx-1]:null;
      const diff=prev?+(entry.kg-prev.kg).toFixed(1):null;
      html+=`<div class="history-row">
        <span class="history-date">${entry.date}</span>
        <span class="history-kg">${entry.kg} kg${diff!==null?`<span class="history-diff ${diff>0?"diff-up":"diff-down"}">${diff>0?"+":""}${diff} kg</span>`:""}
        </span>
      </div>`;
    });
  }
  document.getElementById("modal-history").innerHTML=html;
}

function saveWeight(){
  const v=parseFloat(document.getElementById("modal-kg-input").value);
  if(isNaN(v)||v<=0)return;
  if(!weights[modalKey])weights[modalKey]=[];
  weights[modalKey].push({date:new Date().toLocaleDateString("de-DE"),kg:v});
  if(weights[modalKey].length>10)weights[modalKey]=weights[modalKey].slice(-10);
  save();
  renderModalHistory();
  document.getElementById("modal-kg-input").value="";
  render();
}

document.getElementById("weight-modal").addEventListener("click",function(e){
  if(e.target===this)this.classList.remove("open");
});
document.getElementById("modal-kg-input").addEventListener("keydown",e=>{if(e.key==="Enter")saveWeight();});

// TIMER
let timerSec=120,timerMax=120,timerRunning=false,timerInterval=null;

function setPreset(s){
  if(timerRunning)return;
  timerSec=s;timerMax=s;
  document.querySelectorAll(".preset-btn").forEach(b=>b.classList.remove("active"));
  event.target.classList.add("active");
  updateTimerDisplay();
  document.getElementById("timer-phase").textContent="Bereit";
}

function updateTimerDisplay(){
  const m=Math.floor(timerSec/60),s=timerSec%60;
  document.getElementById("timer-display").textContent=`${String(m).padStart(2,"0")}:${String(s).padStart(2,"0")}`;
}

function toggleTimer(){
  if(timerRunning){
    clearInterval(timerInterval);timerRunning=false;
    document.getElementById("timer-start-btn").textContent="Weiter";
    document.getElementById("timer-phase").textContent="Pausiert";
  }else{
    timerRunning=true;
    document.getElementById("timer-start-btn").textContent="Pause";
    document.getElementById("timer-phase").textContent="Pause läuft...";
    timerInterval=setInterval(()=>{
      timerSec--;
      updateTimerDisplay();
      if(timerSec<=0){
        clearInterval(timerInterval);timerRunning=false;
        document.getElementById("timer-start-btn").textContent="Start";
        document.getElementById("timer-phase").textContent="🔥 Los geht's!";
        timerSec=timerMax;
        updateTimerDisplay();
        try{navigator.vibrate&&navigator.vibrate([200,100,200]);}catch(e){}
      }
    },1000);
  }
}

function resetTimer(){
  clearInterval(timerInterval);timerRunning=false;timerSec=timerMax;
  updateTimerDisplay();
  document.getElementById("timer-start-btn").textContent="Start";
  document.getElementById("timer-phase").textContent="Bereit";
}

// SETS
let setsDone=0,setsTotal=4;
function renderSets(){
  document.getElementById("sets-done").textContent=setsDone;
  document.getElementById("sets-total").textContent=setsTotal;
  let dots="";
  for(let i=0;i<setsTotal;i++)dots+=`<div class="set-dot${i<setsDone?" done":""}"></div>`;
  document.getElementById("sets-dots").innerHTML=dots;
}
function changeSets(d){setsDone=Math.max(0,Math.min(setsTotal,setsDone+d));renderSets();}
function changeSetsTotal(d){setsTotal=Math.max(1,Math.min(8,setsTotal+d));setsDone=Math.min(setsDone,setsTotal);renderSets();}
renderSets();

// PROGRESS
function renderProgress(){
  const allKeys=Object.keys(weights).filter(k=>weights[k].length>0);
  if(!allKeys.length){
    document.getElementById("progress-content").innerHTML=`<div class="prog-empty">Noch keine Gewichte eingetragen.<br>Starte ein Workout und tracke deine Lifts!</div>`;
    return;
  }
  const byDay={};
  allKeys.forEach(k=>{
    const parts=k.split("_");
    const day=parts[0];
    if(!byDay[day])byDay[day]=[];
    byDay[day].push(k);
  });
  let html="";
  DAYS.forEach(day=>{
    if(!byDay[day])return;
    html+=`<div class="prog-section"><div class="prog-section-title">${DAY_DE[day]}</div>`;
    byDay[day].forEach(k=>{
      const h=weights[k];
      const exName=k.split("_").slice(2).join("_");
      const max=Math.max(...h.map(e=>e.kg));
      html+=`<div class="prog-card">
        <div class="prog-ex-name">${exName}</div>
        <div class="prog-chart">
          ${h.map(e=>{const pct=Math.round(e.kg/max*100);return`<div class="chart-bar" style="height:${pct}%"><span class="chart-bar-label">${e.kg}</span></div>`;}).join("")}
        </div>
        <div class="prog-entries" style="margin-top:20px">
          ${h.slice().reverse().slice(0,4).map((e,i)=>{
            const prev=h[h.length-2-i];
            const diff=prev?+(e.kg-prev.kg).toFixed(1):null;
            return`<div class="prog-entry"><span class="prog-entry-date">${e.date}</span><span class="prog-entry-kg">${e.kg} kg${diff!==null?`<span style="font-size:11px;margin-left:6px;color:${diff>0?"var(--green)":"var(--red)"}">${diff>0?"+":""}${diff}</span>`:""}</span></div>`;
          }).join("")}
        </div>
      </div>`;
    });
    html+=`</div>`;
  });
  document.getElementById("progress-content").innerHTML=html;
}

// NAV
function showPage(id,btn){
  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  document.querySelectorAll(".nav-btn").forEach(b=>b.classList.remove("active"));
  document.getElementById("page-"+id).classList.add("active");
  btn.classList.add("active");
}

// INIT
render();
updateTimerDisplay();
</script>
</body>
</html>
