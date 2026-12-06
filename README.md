
index.html48501c322dcc9460f1950ff68961d65ae720cd5capprove 2087db087e064952a5af5bd3e4c53df2686068a0
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0a0a0c">
  <title>MADSKILL 4.2 // SEYMOUR SHADOWS OMNI</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #0a0a0c;
      --panel: #121216;
      --border: #2a2a35;
      --gold: #ffb000;
      --bright: #ffcf40;
      --text: #f4f4f6;
      --muted: #9898a6;
      --ok: #38d996;
    }
    * { box-sizing: border-box; font-family:
index.html "Courier New", monospace; }
    body { margin: 0; padding: 12px; background: var(--bg); color: var(--text); }
    header { display: flex; align-items: center; gap: 12px; padding: 14px; margin-bottom: 12px;
      background: var(--panel); border: 1px solid var(--border); border-left: 4px solid var(--gold); }
    .sigil { width: 54px; height: 54px; border: 0; border-radius: 12px; background: var(--gold);
      color: #000; font-size: 1.4rem; font-weight: bold; cursor: pointer; }
    h1 { margin: 0; font-size: 1rem; color: var(--bright); }
    .status { margin-top: 4px; color: var(--muted); font-size: .78rem; }
    .hl { color: var(--gold); font-weight: bold; }
    .ok { color: var(--ok); font-weight: bold; }
    nav { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin-bottom: 12px; }
    .tab { padding: 10px 6px; background: var(--bg); color: var(--muted); border: 1px solid var(--border);
      cursor: pointer; font-weight: bold; }
    .tab.active { color: var(--bright); border-color: var(--gold); background: rgba(255,176,0,.14); }
    .view { display: none; }
    .view.active { display: block; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 12px; }
    .panel { margin-bottom: 12px; padding: 12px; background: var(--panel); border: 1px solid var(--border); }
    .panel h2 { margin: 0 0 10px; padding-bottom: 6px; color: var(--gold); font-size: .88rem;
      text-transform: uppercase; border-bottom: 1px solid var(--border); }
    .actions { display: grid; grid-template-columns: repeat(auto-fit, minmax(135px, 1fr)); gap: 8px; }
    button, select, input, textarea { padding: 9px 10px; background: var(--bg); color: var(--text);
      border: 1px solid var(--border); font-size: .82rem; }
    button.cmd { color: var(--bright); border-color: var(--gold); font-weight: bold; cursor: pointer; }
    button.cmd:active { background: var(--gold); color: #000; }
    .row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 10px; }
    .row > * { flex: 1 1 auto; }
    #terminal { height: 220px; overflow-y: auto; padding: 10px; background: #060608;
      border: 1px solid var(--border); font-size: .8rem; }
    .log { margin-bottom: 4px; }
    .time { color: var(--muted); }
    .card { margin-bottom: 8px; padding: 9px; background: #18181f; border: 1px solid var(--border);
      border-left: 3px solid var(--gold); font-size: .82rem; }
    .agent-grid { display: grid; grid-template-columns: repeat(11, 1fr); gap: 4px; margin: 10px 0; }
    .agent { aspect-ratio: 1; display: grid; place-items: center; border: 1px solid var(--border);
      color: var(--muted); font-size: .68rem; }
    .agent.yes { background: rgba(255,176,0,.14); border-color: var(--gold); color: var(--bright); }
    textarea { width: 100%; min-height: 150px; resize: vertical; }
    body.flash { box-shadow: inset 0 0 90px var(--gold), inset 0 0 160px rgba(138,28,72,.28); }
    @media (max-width: 520px) {
      nav { grid-template-columns: repeat(2, 1fr); }
      .agent-grid { gap: 2px; }
    }
  </style>
</head>
<body>
  <header>
    <button class="sigil" onclick="runProtocol('OMEGA OMNI ACTIVATE')">88</button>
    <div>
      <h1>MADSKILL 4.2 // SEYMOUR SHADOWS OMNI</h1>
      <div class="status">
        OPERATOR: <span class="hl">KBKO</span> |
        LAYER: <span id="hdrLayer" class="hl">Layer_00</span> |
        MODE: <span id="hdrMode" class="hl">OMNI-EMERGENT</span> |
        DB: <span id="dbStatus" class="ok">LOCAL</span>
      </div>
    </div>
  </header>

  <nav>
    <button class="tab active" data-view="core">1. Command</button>
    <button class="tab" data-view="pillars">2. Pillars &amp; Lore</button>
    <button class="tab" data-view="consensus">3. 33 Agents</button>
    <button class="tab" data-view="sync">4. Master Sync</button>
  </nav>

  <section id="view-core" class="view active">
    <div class="grid">
      <div class="panel">
        <h2>Protocol Execution</h2>
        <div class="actions">
          <button class="cmd" data-protocol="OMEGA OMNI ACTIVATE">OMEGA OMNI</button>
          <button class="cmd" data-protocol="369 PULSE">369 PULSE</button>
          <button class="cmd" data-protocol="0 TO 1000 PROTOCOL">0 TO 1000</button>
          <button class="cmd" data-protocol="SILENT SCROLL">SILENT SCROLL</button>
          <button class="cmd" data-protocol="ARCHIVE-LOCK">ARCHIVE-LOCK</button>
          <button class="cmd" id="lokiButton">LOKI-BRIDGE :3000</button>
        </div>
      </div>

      <div class="panel">
        <h2>Architecture Layer &amp; Mode</h2>
        <div class="row">
          <select id="layerSelect">
            <option>Layer_00</option>
            <option>Layer_01</option>
            <option>Layer_02</option>
            <option>Layer_03</option>
            <option>Layer_Ω</option>
          </select>
          <select id="modeSelect">
            <option>OMNI-EMERGENT</option>
            <option>CONSENSUS-STAGE</option>
            <option>LOKI-BRIDGE</option>
            <option>DIAGNOSTIC / AUDIT</option>
          </select>
        </div>
        <div class="status">COORDINATES: <span class="hl">603-GIZA | SXJJ7 | BALTIMORE GRID</span></div>
      </div>
    </div>

    <div class="panel">
      <h2>Append Unified Entry</h2>
      <div class="row">
        <select id="pillarInput">
          <option>Pillar I</option>
          <option>Pillar II</option>
          <option selected>Pillar III</option>
          <option>Pillar IV</option>
        </select>
        <select id="nodeInput">
          <option>Penn North</option>
          <option>North Ave</option>
          <option>Gwynn Falls</option>
          <option>Reisterstown</option>
          <option>Mondawmin</option>
          <option>Lafayette &amp; Washington</option>
        </select>
      </div>
      <div class="row">
        <input id="entryText" type="text" maxlength="2000" placeholder="Type an archive note...">
        <button class="cmd" id="commitButton">COMMIT</button>
      </div>
    </div>

    <div class="panel">
      <h2>Live System Telemetry Console</h2>
      <div id="terminal" aria-live="polite"></div>
    </div>
  </section>

  <section id="view-pillars" class="view">
    <div class="panel">
      <h2>Master Knowledge Core — Four Pillars</h2>
      <div class="card"><span class="hl">PILLAR I // ARCHIVE &amp; HISTORY:</span> Keith Dione Dewitt Seymour and Mariam Kamiyah Abbasi Seymour.</div>
      <div class="card"><span class="hl">PILLAR II // CORE LORE &amp; SYSTEMS:</span> Seymour Shadows, entities, numerical matrices, and codices.</div>
      <div class="card"><span class="hl">PILLAR III // TECHNICAL &amp; AUTOMATION:</span> Browser persistence, local workflows, and the 33-agent interface.</div>
      <div class="card"><span class="hl">PILLAR IV // ACTIVE EXPANSION:</span> Expansion plans and Baltimore spatial grid telemetry.</div>
    </div>
    <div class="panel">
      <h2>Committed Archive Records (<span id="recordCount">0</span>)</h2>
      <div id="recordsList"></div>
    </div>
  </section>

  <section id="view-consensus" class="view">
    <div class="panel">
      <h2>Layer_00 Supermajority Stage</h2>
      <div class="row">
        <input id="proposalInput" maxlength="500" value="LOCK MADSKILL 4.2 MASTER BRANCH &amp; SYNC ALL PILLARS">
        <button class="cmd" id="consensusButton">RUN DEMO POLL</button>
      </div>
      <div id="consensusStatus" class="status">STATUS: READY FOR 33-NODE POLL</div>
      <div class="agent-grid" id="agentGrid"></div>
    </div>
  </section>

  <section id="view-sync" class="view">
    <div class="panel">
      <h2>Single-Source Export / Import Bundle</h2>
      <div class="row">
        <button class="cmd" id="copyButton">COPY JSON</button>
        <button class="cmd" id="importButton">IMPORT / MERGE JSON</button>
        <button class="cmd" id="downloadButton">DOWNLOAD JSON</button>
      </div>
      <textarea id="jsonBox" spellcheck="false"></textarea>
    </div>
  </section>

<script>
"use strict";

const STORAGE_KEY = "MADSKILL_4_2_OMNI_MASTER_V1";

const DEFAULT_STATE = {
  version: "4.2.0",
  codename: "SEYMOUR SHADOWS OMNI",
  layer: "Layer_00",
  mode: "OMNI-EMERGENT",
  records: [{
    id: 1,
    ts: "2026-12-04T00:00:00.000Z",
    pillar: "Pillar I",
    node: "Mondawmin",
    layer: "Layer_00",
    text: "Madskill 4.2 archive initialized."
  }],
  logs: []
};

let state = loadState();

function loadState() {
  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
    return saved && typeof saved === "object"
      ? { ...structuredClone(DEFAULT_STATE), ...saved }
      : structuredClone(DEFAULT_STATE);
  } catch {
    return structuredClone(DEFAULT_STATE);
  }
}

function esc(value) {
  return String(value ?? "").replace(/[&<>\"']/g, char =>
    ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" })[char]
  );
}

function save() {
  try {
    localStorage.setItem(STORAGE_KEY# MADSKILLZ-
KBKO 

