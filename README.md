<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <title>📋 Fragebogen: Sportsponsoring im Stadion des FC St. Pauli</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root{
      --bg:#0f1115;
      --card:#171a21;
      --card2:#141822;
      --text:#f5f7fb;
      --muted:#b9c0d4;
      --accent:#f0c000;
      --accent2:#ffd84d;
      --border:rgba(255,255,255,.12);
      --ok:#4ade80;
      --bad:#fb7185;
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius:16px;
    }

    *{box-sizing:border-box}
    body{
      margin:0; padding:28px 16px 60px;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background: radial-gradient(1000px 600px at 10% -10%, rgba(240,192,0,.18), transparent 60%),
                  radial-gradient(900px 700px at 90% 0%, rgba(100,210,255,.10), transparent 55%),
                  var(--bg);
      color:var(--text);
      line-height:1.35;
    }
    .wrap{max-width:980px; margin:0 auto;}

    header{
      background: linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.02));
      border:1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px 18px 14px;
      box-shadow: var(--shadow);
      position: sticky;
      top: 10px;
      backdrop-filter: blur(8px);
      z-index: 5;
    }
    h1{margin:0 0 6px; font-size: 20px; letter-spacing:.2px;}
    .note{margin:0; color:var(--muted); font-size: 13px;}

    .topbar{
      display:flex; gap:12px; align-items:center; justify-content:space-between;
      margin-top: 10px;
    }

    .progress{
      flex:1;
      height:10px;
      background: rgba(255,255,255,.08);
      border-radius: 999px;
      overflow:hidden;
      border:1px solid rgba(255,255,255,.10);
    }
    .progress > div{
      height:100%;
      width:0%;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      transition: width .25s ease;
    }
    .pill{
      padding:6px 10px;
      border-radius:999px;
      border:1px solid rgba(255,255,255,.14);
      background: rgba(255,255,255,.05);
      color: var(--muted);
      font-size: 12px;
      white-space: nowrap;
    }

    form{margin-top: 18px;}

    .section{
      margin-top: 16px;
      border:1px solid var(--border);
      border-radius: var(--radius);
      background: linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.02));
      box-shadow: var(--shadow);
      overflow:hidden;
    }

    .sectionHead{
      display:flex; align-items:center; justify-content:space-between; gap:12px;
      padding: 14px 16px;
      border-bottom: 1px solid rgba(255,255,255,.10);
      background: rgba(0,0,0,.12);
    }
    .sectionHead h2{margin:0; font-size: 16px;}
    .sectionHead .meta{color:var(--muted); font-size: 12px;}

    .sectionBody{padding: 16px; display:flex; flex-direction:column; gap: 14px;}

    .q{
      padding: 14px;
      background: rgba(0,0,0,.18);
      border: 1px solid rgba(255,255,255,.10);
      border-radius: 14px;
    }

    .qTitle{font-weight: 650; margin:0 0 10px;}
    .hint{margin:0 0 10px; color: var(--muted); font-size: 12px;}

    .opts{display:flex; flex-direction:column; gap:8px;}

    .opt{
      display:flex; align-items:flex-start; gap:10px;
      padding: 10px 10px;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,.10);
      background: rgba(255,255,255,.03);
      cursor:pointer;
      transition: transform .05s ease, background .15s ease, border-color .15s ease;
    }
    .opt:hover{background: rgba(255,255,255,.06); border-color: rgba(255,255,255,.16);}
    .opt:active{transform: scale(.995);}
    .opt input{margin-top: 2px;}

    .row{
      display:flex; gap:10px; flex-wrap:wrap; align-items:center;
    }

    .scale{
      display:flex; gap:8px; flex-wrap:wrap;
    }
    .scale .sopt{
      min-width: 44px;
      display:flex; align-items:center; justify-content:center;
      padding: 10px 0;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.03);
      cursor:pointer;
      user-select:none;
    }
    .scale .sopt:hover{background: rgba(255,255,255,.06)}
    .scale input{display:none;}
    .scale input:checked + .sopt{
      border-color: rgba(240,192,0,.55);
      background: rgba(240,192,0,.14);
      box-shadow: 0 0 0 3px rgba(240,192,0,.10) inset;
    }

    .grid4{
      display:grid;
      grid-template-columns: 1fr;
      gap:10px;
    }
    @media(min-width: 860px){
      .grid4{grid-template-columns: 1fr 1fr;}
    }

    .matrix{
      width:100%;
      border-collapse: separate;
      border-spacing: 0;
      overflow:hidden;
      border-radius: 14px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(0,0,0,.10);
    }
    .matrix thead th{
      position: sticky;
      top: 0;
      background: rgba(20,24,34,.92);
      backdrop-filter: blur(6px);
      border-bottom: 1px solid rgba(255,255,255,.10);
      font-size: 12px;
      color: var(--muted);
      padding: 10px 8px;
      text-align:center;
    }
    .matrix thead th:first-child{text-align:left; padding-left:12px;}
    .matrix tbody td{
      border-bottom: 1px solid rgba(255,255,255,.08);
      padding: 10px 8px;
      text-align:center;
      font-size: 13px;
    }
    .matrix tbody tr:last-child td{border-bottom:none;}
    .matrix tbody td:first-child{
      text-align:left;
      color: var(--text);
      padding-left:12px;
      width: 36%;
    }
    .matrix .r{display:flex; justify-content:center;}
    .matrix input{width:18px; height:18px;}

    input[type="text"]{
      width:100%;
      padding: 10px 12px;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,.14);
      background: rgba(255,255,255,.04);
      color: var(--text);
      outline:none;
    }
    input[type="text"]:focus{border-color: rgba(240,192,0,.55); box-shadow: 0 0 0 4px rgba(240,192,0,.12);}

    .actions{
      margin-top: 18px;
      display:flex;
      flex-wrap:wrap;
      gap:10px;
      justify-content:space-between;
      align-items:center;
    }

    button{
      border: none;
      border-radius: 14px;
      padding: 12px 14px;
      font-weight: 700;
      cursor:pointer;
      transition: transform .05s ease, filter .15s ease;
    }
    .primary{
      background: linear-gradient(180deg, var(--accent2), var(--accent));
      color:#161616;
    }
    .ghost{
      background: rgba(255,255,255,.06);
      border:1px solid rgba(255,255,255,.14);
      color: var(--text);
    }
    button:hover{filter: brightness(1.05)}
    button:active{transform: translateY(1px)}

    .toast{
      position: fixed;
      left: 50%;
      transform: translateX(-50%);
      bottom: 18px;
      width: min(920px, calc(100% - 24px));
      background: rgba(20,24,34,.92);
      border:1px solid rgba(255,255,255,.14);
      border-radius: 14px;
      padding: 12px 14px;
      box-shadow: var(--shadow);
      display:none;
      gap: 10px;
      align-items:center;
      z-index: 10;
      backdrop-filter: blur(8px);
    }
    .toast.show{display:flex;}
    .toast .dot{width:10px;height:10px;border-radius:999px;background:var(--ok);}
    .toast .msg{color:var(--text); font-size: 13px;}

    .missing{
      outline: 2px solid rgba(251,113,133,.55);
      box-shadow: 0 0 0 4px rgba(251,113,133,.12);
      border-color: rgba(251,113,133,.35) !important;
    }

    .small{font-size:12px; color: var(--muted);}

    details{border:1px solid rgba(255,255,255,.12); border-radius: 14px; background: rgba(0,0,0,.14); padding: 10px 12px;}
    details summary{cursor:pointer; color: var(--accent2); font-weight: 700;}
    pre{
      white-space: pre-wrap;
      word-break: break-word;
      margin:10px 0 0;
      padding: 10px 12px;
      border-radius: 12px;
      background: rgba(255,255,255,.03);
      border:1px solid rgba(255,255,255,.10);
      max-height: 260px;
      overflow:auto;
      font-size: 12px;
      color: #eaeefc;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>📋 Fragebogen: Sportsponsoring im Stadion des FC St. Pauli</h1>
      <p class="note">Hinweis: Die Befragung erfolgt anonym. Es gibt keine richtigen oder falschen Antworten. Bitte beantworten Sie die Fragen möglichst spontan.</p>
      <div class="topbar">
        <div class="progress" aria-label="Fortschritt"><div id="pbar"></div></div>
        <div class="pill" id="ptext">0% beantwortet</div>
      </div>
    </header>

    <form id="survey" autocomplete="off">

      <!-- Teil A -->
      <section class="section" data-section="A">
        <div class="sectionHead">
          <h2>🟦 Teil A: Soziodemografische Angaben</h2>
          <div class="meta">Fragen 1–4</div>
        </div>
        <div class="sectionBody">

          <div class="q" data-q="1" data-required="true">
            <p class="qTitle">1. Sind Sie Mitarbeiter*in oder Gast/Besucher*in im Stadion?</p>
            <div class="opts">
              <label class="opt"><input type="radio" name="rolle" value="Mitarbeiter*in" /> Mitarbeiter*in</label>
              <label class="opt"><input type="radio" name="rolle" value="Gast/Besucher*in" /> Gast/Besucher*in</label>
            </div>
          </div>

          <div class="q" data-q="2" data-required="true">
            <p class="qTitle">2. Alter</p>
            <div class="opts">
              <label class="opt"><input type="radio" name="alter" value="unter 18" /> unter 18</label>
              <label class="opt"><input type="radio" name="alter" value="18–24" /> 18–24</label>
              <label class="opt"><input type="radio" name="alter" value="25–34" /> 25–34</label>
              <label class="opt"><input type="radio" name="alter" value="35–44" /> 35–44</label>
              <label class="opt"><input type="radio" name="alter" value="45–54" /> 45–54</label>
              <label class="opt"><input type="radio" name="alter" value="55–64" /> 55–64</label>
              <label class="opt"><input type="radio" name="alter" value="65+" /> 65+</label>
            </div>
          </div>

          <div class="q" data-q="3" data-required="true">
            <p class="qTitle">3. Geschlecht</p>
            <div class="opts">
              <label class="opt"><input type="radio" name="geschlecht" value="Weiblich" /> Weiblich</label>
              <label class="opt"><input type="radio" name="geschlecht" value="Männlich" /> Männlich</label>
              <label class="opt"><input type="radio" name="geschlecht" value="Divers" /> Divers</label>
              <label class="opt"><input type="radio" name="geschlecht" value="Keine Angabe" /> Keine Angabe</label>
            </div>
          </div>

          <div class="q" data-q="4" data-required="true">
            <p class="qTitle">4. Wie häufig besuchen Sie das Millerntor-Stadion?</p>
            <div class="opts">
              <label class="opt"><input type="radio" name="haeufigkeit" value="Zum ersten Mal" /> Zum ersten Mal</label>
              <label class="opt"><input type="radio" name="haeufigkeit" value="1–3 Mal pro Saison" /> 1–3 Mal pro Saison</label>
              <label class="opt"><input type="radio" name="haeufigkeit" value="Mehr als 3 Mal pro Saison" /> Mehr als 3 Mal pro Saison</label>
              <label class="opt"><input type="radio" name="haeufigkeit" value="Bei fast jedem Heimspiel" /> Bei fast jedem Heimspiel</label>
              <label class="opt"><input type="radio" name="haeufigkeit" value="Ich arbeite regelmäßig im Stadion" /> Ich arbeite regelmäßig im Stadion</label>
            </div>
          </div>

        </div>
      </section>

      <!-- Teil B -->
      <section class="section" data-section="B">
        <div class="sectionHead">
          <h2>🟧 Teil B: Wahrnehmung des Sponsorings im Stadion</h2>
          <div class="meta">Fragen 5–7</div>
        </div>
        <div class="sectionBody">

          <div class="q" data-q="5" data-required="true">
            <p class="qTitle">5. Wie präsent nehmen Sie Sponsorenmarken im Stadion wahr?</p>
            <p class="hint">(1 = gar nicht, 5 = sehr stark)</p>
            <div class="scale" role="radiogroup" aria-label="Präsenz">
              <label><input type="radio" name="praesenz" value="1" /><span class="sopt">1</span></label>
              <label><input type="radio" name="praesenz" value="2" /><span class="sopt">2</span></label>
              <label><input type="radio" name="praesenz" value="3" /><span class="sopt">3</span></label>
              <label><input type="radio" name="praesenz" value="4" /><span class="sopt">4</span></label>
              <label><input type="radio" name="praesenz" value="5" /><span class="sopt">5</span></label>
            </div>
          </div>

          <div class="q" data-q="6" data-required="true">
            <p class="qTitle">6. Welche der folgenden Sponsoren des FC St. Pauli kennen Sie aus dem Stadion?</p>
            <p class="hint">(Mehrfachauswahl möglich)</p>
            <div class="opts">
              <label class="opt"><input type="checkbox" name="sponsoren_bekannt" value="Edeka" /> Edeka</label>
              <label class="opt"><input type="checkbox" name="sponsoren_bekannt" value="Astra" /> Astra</label>
              <label class="opt"><input type="checkbox" name="sponsoren_bekannt" value="LichtBlick" /> LichtBlick</label>
              <label class="opt"><input type="checkbox" name="sponsoren_bekannt" value="Weitere lokale Sponsor*innen" /> Weitere lokale Sponsor*innen</label>
              <label class="opt"><input type="checkbox" name="sponsoren_bekannt" value="Keine Sponsoren bewusst wahrgenommen" /> Keine Sponsoren bewusst wahrgenommen</label>
            </div>
            <p class="small">Hinweis: Mindestens eine Auswahl erforderlich.</p>
          </div>

          <div class="q" data-q="7" data-required="true">
            <p class="qTitle">7. Wie positiv oder negativ empfinden Sie das Sponsoring allgemein?</p>
            <p class="hint">(1 = sehr negativ, 5 = sehr positiv)</p>
            <div class="scale" role="radiogroup" aria-label="Sponsoring allgemein">
              <label><input type="radio" name="sponsoring_allgemein" value="1" /><span class="sopt">1</span></label>
              <label><input type="radio" name="sponsoring_allgemein" value="2" /><span class="sopt">2</span></label>
              <label><input type="radio" name="sponsoring_allgemein" value="3" /><span class="sopt">3</span></label>
              <label><input type="radio" name="sponsoring_allgemein" value="4" /><span class="sopt">4</span></label>
              <label><input type="radio" name="sponsoring_allgemein" value="5" /><span class="sopt">5</span></label>
            </div>
          </div>

        </div>
      </section>

      <!-- Teil C -->
      <section class="section" data-section="C">
        <div class="sectionHead">
          <h2>🟩 Teil C: Wahrnehmung konkreter Sponsoren</h2>
          <div class="meta">Fragen 8–12</div>
        </div>
        <div class="sectionBody">

          <div class="q" data-q="8" data-required="true">
            <p class="qTitle">8. Markenfit – Passung zum Verein</p>
            <p class="hint">Skala jeweils: 1 = sehr niedrig / schlecht, 5 = sehr hoch / gut</p>
            <table class="matrix" aria-label="Markenfit">
              <thead>
                <tr>
                  <th>Marke</th>
                  <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Edeka</td>
                  <td><div class="r"><input type="radio" name="fit_edeka" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_edeka" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_edeka" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_edeka" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_edeka" value="5" /></div></td>
                </tr>
                <tr>
                  <td>Astra</td>
                  <td><div class="r"><input type="radio" name="fit_astra" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_astra" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_astra" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_astra" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_astra" value="5" /></div></td>
                </tr>
                <tr>
                  <td>LichtBlick</td>
                  <td><div class="r"><input type="radio" name="fit_lichtblick" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_lichtblick" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_lichtblick" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_lichtblick" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_lichtblick" value="5" /></div></td>
                </tr>
                <tr>
                  <td>
                    Sonstige*r Sponsor*in (Name):
                    <input type="text" name="fit_sonstig_name" placeholder="Name eingeben" />
                  </td>
                  <td><div class="r"><input type="radio" name="fit_sonstig" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_sonstig" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_sonstig" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_sonstig" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="fit_sonstig" value="5" /></div></td>
                </tr>
              </tbody>
            </table>
          </div>

          <div class="q" data-q="9" data-required="true">
            <p class="qTitle">9. Authentizität der Markenauftritte</p>
            <p class="hint">Skala jeweils: 1 = sehr niedrig / schlecht, 5 = sehr hoch / gut</p>
            <table class="matrix" aria-label="Authentizität">
              <thead>
                <tr>
                  <th>Marke</th>
                  <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Edeka</td>
                  <td><div class="r"><input type="radio" name="auth_edeka" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_edeka" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_edeka" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_edeka" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_edeka" value="5" /></div></td>
                </tr>
                <tr>
                  <td>Astra</td>
                  <td><div class="r"><input type="radio" name="auth_astra" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_astra" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_astra" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_astra" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_astra" value="5" /></div></td>
                </tr>
                <tr>
                  <td>LichtBlick</td>
                  <td><div class="r"><input type="radio" name="auth_lichtblick" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_lichtblick" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_lichtblick" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_lichtblick" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_lichtblick" value="5" /></div></td>
                </tr>
                <tr>
                  <td>
                    Sonstige*r Sponsor*in (Name):
                    <input type="text" name="auth_sonstig_name" placeholder="Name eingeben" />
                  </td>
                  <td><div class="r"><input type="radio" name="auth_sonstig" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_sonstig" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_sonstig" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_sonstig" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="auth_sonstig" value="5" /></div></td>
                </tr>
              </tbody>
            </table>
          </div>

          <div class="q" data-q="10" data-required="true">
            <p class="qTitle">10. Emotionale Wirkung der Marken</p>
            <p class="hint">Skala jeweils: 1 = sehr niedrig / schlecht, 5 = sehr hoch / gut</p>
            <table class="matrix" aria-label="Emotionale Wirkung">
              <thead>
                <tr>
                  <th>Marke</th>
                  <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Edeka</td>
                  <td><div class="r"><input type="radio" name="emo_edeka" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_edeka" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_edeka" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_edeka" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_edeka" value="5" /></div></td>
                </tr>
                <tr>
                  <td>Astra</td>
                  <td><div class="r"><input type="radio" name="emo_astra" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_astra" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_astra" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_astra" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_astra" value="5" /></div></td>
                </tr>
                <tr>
                  <td>LichtBlick</td>
                  <td><div class="r"><input type="radio" name="emo_lichtblick" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_lichtblick" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_lichtblick" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_lichtblick" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_lichtblick" value="5" /></div></td>
                </tr>
                <tr>
                  <td>
                    Sonstige*r Sponsor*in (Name):
                    <input type="text" name="emo_sonstig_name" placeholder="Name eingeben" />
                  </td>
                  <td><div class="r"><input type="radio" name="emo_sonstig" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_sonstig" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_sonstig" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_sonstig" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="emo_sonstig" value="5" /></div></td>
                </tr>
              </tbody>
            </table>
          </div>

          <div class="q" data-q="11" data-required="true">
            <p class="qTitle">11. Wahrgenommene Aktivierungsmaßnahmen (z. B. Aktionen, Kampagnen)</p>
            <p class="hint">Skala jeweils: 1 = sehr niedrig / schlecht, 5 = sehr hoch / gut</p>
            <table class="matrix" aria-label="Aktivierungen">
              <thead>
                <tr>
                  <th>Marke</th>
                  <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Edeka</td>
                  <td><div class="r"><input type="radio" name="akt_edeka" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_edeka" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_edeka" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_edeka" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_edeka" value="5" /></div></td>
                </tr>
                <tr>
                  <td>Astra</td>
                  <td><div class="r"><input type="radio" name="akt_astra" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_astra" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_astra" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_astra" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_astra" value="5" /></div></td>
                </tr>
                <tr>
                  <td>LichtBlick</td>
                  <td><div class="r"><input type="radio" name="akt_lichtblick" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_lichtblick" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_lichtblick" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_lichtblick" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_lichtblick" value="5" /></div></td>
                </tr>
                <tr>
                  <td>
                    Sonstige*r Sponsor*in (Name):
                    <input type="text" name="akt_sonstig_name" placeholder="Name eingeben" />
                  </td>
                  <td><div class="r"><input type="radio" name="akt_sonstig" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_sonstig" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_sonstig" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_sonstig" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="akt_sonstig" value="5" /></div></td>
                </tr>
              </tbody>
            </table>
          </div>

          <div class="q" data-q="12" data-required="true">
            <p class="qTitle">12. Nachhaltigkeit / Wertefit / Haltung</p>
            <p class="hint">Skala jeweils: 1 = sehr niedrig / schlecht, 5 = sehr hoch / gut</p>
            <table class="matrix" aria-label="Wertefit">
              <thead>
                <tr>
                  <th>Marke</th>
                  <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Edeka</td>
                  <td><div class="r"><input type="radio" name="werte_edeka" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_edeka" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_edeka" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_edeka" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_edeka" value="5" /></div></td>
                </tr>
                <tr>
                  <td>Astra</td>
                  <td><div class="r"><input type="radio" name="werte_astra" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_astra" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_astra" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_astra" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_astra" value="5" /></div></td>
                </tr>
                <tr>
                  <td>LichtBlick</td>
                  <td><div class="r"><input type="radio" name="werte_lichtblick" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_lichtblick" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_lichtblick" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_lichtblick" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_lichtblick" value="5" /></div></td>
                </tr>
                <tr>
                  <td>
                    Sonstige*r Sponsor*in (Name):
                    <input type="text" name="werte_sonstig_name" placeholder="Name eingeben" />
                  </td>
                  <td><div class="r"><input type="radio" name="werte_sonstig" value="1" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_sonstig" value="2" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_sonstig" value="3" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_sonstig" value="4" /></div></td>
                  <td><div class="r"><input type="radio" name="werte_sonstig" value="5" /></div></td>
                </tr>
              </tbody>
            </table>
          </div>

        </div>
      </section>

      <!-- Teil D -->
      <section class="section" data-section="D">
        <div class="sectionHead">
          <h2>🟥 Teil D: Stadionerlebnis & emotionales Markenerlebnis</h2>
          <div class="meta">Fragen 13–16</div>
        </div>
        <div class="sectionBody">

          <div class="q" data-q="13" data-required="true">
            <p class="qTitle">13. Inwiefern trägt das Stadionerlebnis dazu bei, dass Sie Marken emotional positiver wahrnehmen?</p>
            <p class="hint">(1 = gar nicht, 5 = sehr stark)</p>
            <div class="scale">
              <label><input type="radio" name="stadion_emotional" value="1" /><span class="sopt">1</span></label>
              <label><input type="radio" name="stadion_emotional" value="2" /><span class="sopt">2</span></label>
              <label><input type="radio" name="stadion_emotional" value="3" /><span class="sopt">3</span></label>
              <label><input type="radio" name="stadion_emotional" value="4" /><span class="sopt">4</span></label>
              <label><input type="radio" name="stadion_emotional" value="5" /><span class="sopt">5</span></label>
            </div>
          </div>

          <div class="q" data-q="14" data-required="true">
            <p class="qTitle">14. Welche Aspekte beeinflussen Ihre Wahrnehmung von Sponsoren im Stadion am stärksten?</p>
            <p class="hint">(Mehrfachauswahl möglich)</p>
            <div class="grid4">
              <label class="opt"><input type="checkbox" name="aspekte" value="Sichtbarkeit im Stadion" /> Sichtbarkeit im Stadion</label>
              <label class="opt"><input type="checkbox" name="aspekte" value="Aktionen & Giveaways" /> Aktionen &amp; Giveaways</label>
              <label class="opt"><input type="checkbox" name="aspekte" value="Humor / kreative Inszenierung" /> Humor / kreative Inszenierung</label>
              <label class="opt"><input type="checkbox" name="aspekte" value="Lokale Verbundenheit" /> Lokale Verbundenheit</label>
              <label class="opt"><input type="checkbox" name="aspekte" value="Nachhaltigkeitsorientierung" /> Nachhaltigkeitsorientierung</label>
              <label class="opt"><input type="checkbox" name="aspekte" value="Produktangebote im Stadion" /> Produktangebote im Stadion</label>
            </div>
            <p class="small">Hinweis: Mindestens eine Auswahl erforderlich.</p>
          </div>

          <div class="q" data-q="15" data-required="true">
            <p class="qTitle">15. Wie stark beeinflussen Sinneseindrücke (Atmosphäre, Geräusche, Gerüche) Ihre Markenwahrnehmung?</p>
            <p class="hint">(1 = gar nicht, 5 = sehr stark)</p>
            <div class="scale">
              <label><input type="radio" name="sinneseindruck" value="1" /><span class="sopt">1</span></label>
              <label><input type="radio" name="sinneseindruck" value="2" /><span class="sopt">2</span></label>
              <label><input type="radio" name="sinneseindruck" value="3" /><span class="sopt">3</span></label>
              <label><input type="radio" name="sinneseindruck" value="4" /><span class="sopt">4</span></label>
              <label><input type="radio" name="sinneseindruck" value="5" /><span class="sopt">5</span></label>
            </div>
          </div>

          <div class="q" data-q="16" data-required="true">
            <p class="qTitle">16. Inwiefern erleben Sie Sponsorenmarken im Stadion als Teil eines emotionalen Gesamterlebnisses?</p>
            <p class="hint">(1 = gar nicht, 5 = sehr stark)</p>
            <div class="scale">
              <label><input type="radio" name="gesamterlebnis" value="1" /><span class="sopt">1</span></label>
              <label><input type="radio" name="gesamterlebnis" value="2" /><span class="sopt">2</span></label>
              <label><input type="radio" name="gesamterlebnis" value="3" /><span class="sopt">3</span></label>
              <label><input type="radio" name="gesamterlebnis" value="4" /><span class="sopt">4</span></label>
              <label><input type="radio" name="gesamterlebnis" value="5" /><span class="sopt">5</span></label>
            </div>
          </div>

        </div>
      </section>

      <!-- Teil E -->
      <section class="section" data-section="E">
        <div class="sectionHead">
          <h2>🟨 Teil E: Wirkung auf das Markenimage</h2>
          <div class="meta">Fragen 17–19</div>
        </div>
        <div class="sectionBody">

          <div class="q" data-q="17" data-required="true">
            <p class="qTitle">17. Haben Sie durch das Sponsoring ein positiveres Bild von Edeka?</p>
            <div class="opts">
              <label class="opt"><input type="radio" name="image_edeka" value="Ja, deutlich" /> Ja, deutlich</label>
              <label class="opt"><input type="radio" name="image_edeka" value="Ja, etwas" /> Ja, etwas</label>
              <label class="opt"><input type="radio" name="image_edeka" value="Nein, unverändert" /> Nein, unverändert</label>
              <label class="opt"><input type="radio" name="image_edeka" value="Nein, eher negativer" /> Nein, eher negativer</label>
              <label class="opt"><input type="radio" name="image_edeka" value="Keine Meinung" /> Keine Meinung</label>
            </div>
          </div>

          <div class="q" data-q="18" data-required="true">
            <p class="qTitle">18. Haben Sie durch das Sponsoring ein positiveres Bild von Astra?</p>
            <div class="opts">
              <label class="opt"><input type="radio" name="image_astra" value="Ja, deutlich" /> Ja, deutlich</label>
              <label class="opt"><input type="radio" name="image_astra" value="Ja, etwas" /> Ja, etwas</label>
              <label class="opt"><input type="radio" name="image_astra" value="Nein, unverändert" /> Nein, unverändert</label>
              <label class="opt"><input type="radio" name="image_astra" value="Nein, eher negativer" /> Nein, eher negativer</label>
              <label class="opt"><input type="radio" name="image_astra" value="Keine Meinung" /> Keine Meinung</label>
            </div>
          </div>

          <div class="q" data-q="19" data-required="true">
            <p class="qTitle">19. Haben Sie durch das Sponsoring ein positiveres Bild von LichtBlick?</p>
            <div class="opts">
              <label class="opt"><input type="radio" name="image_lichtblick" value="Ja, deutlich" /> Ja, deutlich</label>
              <label class="opt"><input type="radio" name="image_lichtblick" value="Ja, etwas" /> Ja, etwas</label>
              <label class="opt"><input type="radio" name="image_lichtblick" value="Nein, unverändert" /> Nein, unverändert</label>
              <label class="opt"><input type="radio" name="image_lichtblick" value="Nein, eher negativer" /> Nein, eher negativer</label>
              <label class="opt"><input type="radio" name="image_lichtblick" value="Keine Meinung" /> Keine Meinung</label>
            </div>
          </div>

        </div>
      </section>

      <!-- Teil F -->
      <section class="section" data-section="F">
        <div class="sectionHead">
          <h2>🟫 Teil F: Bewertung & Abschluss</h2>
          <div class="meta">Fragen 20–24</div>
        </div>
        <div class="sectionBody">

          <div class="q" data-q="20" data-required="true">
            <p class="qTitle">20. Welche Sponsor*innen prägen für Sie das Stadionerlebnis am stärksten?</p>
            <p class="hint">(Mehrfachauswahl möglich)</p>
            <div class="opts">
              <label class="opt"><input type="checkbox" name="praegen" value="Edeka" /> Edeka</label>
              <label class="opt"><input type="checkbox" name="praegen" value="Astra" /> Astra</label>
              <label class="opt"><input type="checkbox" name="praegen" value="LichtBlick" /> LichtBlick</label>
              <label class="opt"><input type="checkbox" name="praegen" value="Sonstige*r Sponsor*in" /> Sonstige*r Sponsor*in (bitte angeben)</label>
              <div class="row" style="margin-top:6px;">
                <input type="text" name="praegen_sonstig_name" placeholder="Name (optional, falls Sonstige*r ausgewählt)" />
              </div>
              <label class="opt"><input type="checkbox" name="praegen" value="Keine Sponsor*innen prägen mein Stadionerlebnis" /> Keine Sponsor*innen prägen mein Stadionerlebnis</label>
            </div>
            <p class="small">Hinweis: Mindestens eine Auswahl erforderlich.</p>
          </div>

          <div class="q" data-q="21" data-required="true">
            <p class="qTitle">21. Wie bewerten Sie die Aktivierungen von Sponsoren im Stadion insgesamt?</p>
            <div class="opts">
              <label class="opt"><input type="radio" name="aktivierungen_gesamt" value="Sehr positiv" /> Sehr positiv</label>
              <label class="opt"><input type="radio" name="aktivierungen_gesamt" value="Eher positiv" /> Eher positiv</label>
              <label class="opt"><input type="radio" name="aktivierungen_gesamt" value="Neutral" /> Neutral</label>
              <label class="opt"><input type="radio" name="aktivierungen_gesamt" value="Eher negativ" /> Eher negativ</label>
              <label class="opt"><input type="radio" name="aktivierungen_gesamt" value="Sehr negativ" /> Sehr negativ</label>
              <label class="opt"><input type="radio" name="aktivierungen_gesamt" value="Mir sind keine Aktivierungen aufgefallen" /> Mir sind keine Aktivierungen aufgefallen</label>
            </div>
          </div>

          <div class="q" data-q="22" data-required="true">
            <p class="qTitle">22. Welche Eigenschaften sollte ein Sponsor haben, um als „typisch St. Pauli“ wahrgenommen zu werden?</p>
            <p class="hint">(Mehrfachauswahl möglich)</p>
            <div class="grid4">
              <label class="opt"><input type="checkbox" name="typisch" value="Klare gesellschaftliche Haltung" /> Klare gesellschaftliche Haltung</label>
              <label class="opt"><input type="checkbox" name="typisch" value="Nachhaltigkeitsorientierung" /> Nachhaltigkeitsorientierung</label>
              <label class="opt"><input type="checkbox" name="typisch" value="Lokale Verbundenheit" /> Lokale Verbundenheit</label>
              <label class="opt"><input type="checkbox" name="typisch" value="Authentisches Auftreten" /> Authentisches Auftreten</label>
              <label class="opt"><input type="checkbox" name="typisch" value="Humor / kreative Inszenierung" /> Humor / kreative Inszenierung</label>
              <label class="opt"><input type="checkbox" name="typisch" value="Zurückhaltende Markenpräsenz" /> Zurückhaltende Markenpräsenz</label>
            </div>
            <p class="small">Hinweis: Mindestens eine Auswahl erforderlich.</p>
          </div>

          <div class="q" data-q="23" data-required="true">
            <p class="qTitle">23. Welche Empfehlung würden Sie Sponsoren des FC St. Pauli geben?</p>
            <div class="grid4">
              <label class="opt"><input type="radio" name="empfehlung" value="Mehr Authentizität" /> Mehr Authentizität</label>
              <label class="opt"><input type="radio" name="empfehlung" value="Mehr kreative Aktionen" /> Mehr kreative Aktionen</label>
              <label class="opt"><input type="radio" name="empfehlung" value="Stärkere Einbindung der Fans" /> Stärkere Einbindung der Fans</label>
              <label class="opt"><input type="radio" name="empfehlung" value="Mehr Nachhaltigkeitskommunikation" /> Mehr Nachhaltigkeitskommunikation</label>
              <label class="opt"><input type="radio" name="empfehlung" value="Weniger kommerzielle Präsenz" /> Weniger kommerzielle Präsenz</label>
              <label class="opt"><input type="radio" name="empfehlung" value="Keine Empfehlung / passt so" /> Keine Empfehlung / passt so</label>
            </div>
          </div>

          <div class="q" data-q="24" data-required="true">
            <p class="qTitle">24. Wie wichtig ist Ihnen Sportsponsoring generell für das Stadionerlebnis?</p>
            <p class="hint">(1 = völlig unwichtig, 5 = sehr wichtig)</p>
            <div class="scale">
              <label><input type="radio" name="wichtigkeit" value="1" /><span class="sopt">1</span></label>
              <label><input type="radio" name="wichtigkeit" value="2" /><span class="sopt">2</span></label>
              <label><input type="radio" name="wichtigkeit" value="3" /><span class="sopt">3</span></label>
              <label><input type="radio" name="wichtigkeit" value="4" /><span class="sopt">4</span></label>
              <label><input type="radio" name="wichtigkeit" value="5" /><span class="sopt">5</span></label>
            </div>
          </div>

        </div>
      </section>

      <div class="actions">
        <button type="button" class="ghost" id="btnReset">Antworten zurücksetzen</button>
        <div class="row" style="gap:10px; justify-content:flex-end; flex:1;">
          <button type="button" class="ghost" id="btnExport">Antworten als JSON anzeigen</button>
          <button type="submit" class="primary" id="btnSubmit">Fragebogen absenden</button>
        </div>
      </div>

      <details style="margin-top:12px;">
        <summary>🔎 Debug / Export-Vorschau (lokal)</summary>
        <pre id="out">Noch keine Daten.</pre>
      </details>

    </form>

    <div class="toast" id="toast" role="status" aria-live="polite">
      <div class="dot" id="toastDot"></div>
      <div class="msg" id="toastMsg">OK</div>
    </div>
  </div>

  <script>
    const form = document.getElementById('survey');
    const out = document.getElementById('out');
    const pbar = document.getElementById('pbar');
    const ptext = document.getElementById('ptext');

    const toast = document.getElementById('toast');
    const toastDot = document.getElementById('toastDot');
    const toastMsg = document.getElementById('toastMsg');

    function showToast(msg, ok=true){
      toastDot.style.background = ok ? getComputedStyle(document.documentElement).getPropertyValue('--ok') : getComputedStyle(document.documentElement).getPropertyValue('--bad');
      toastMsg.textContent = msg;
      toast.classList.add('show');
      clearTimeout(showToast._t);
      showToast._t = setTimeout(()=>toast.classList.remove('show'), 2200);
    }

    // Helpers
    function uniq(arr){ return [...new Set(arr)]; }

    function getFormData(){
      const fd = new FormData(form);
      const obj = {};

      // collect single values
      for (const [k,v] of fd.entries()){
        if (obj[k] === undefined) obj[k] = v;
        else {
          if (!Array.isArray(obj[k])) obj[k] = [obj[k]];
          obj[k].push(v);
        }
      }

      // collect unchecked checkboxes? not needed. but ensure checkbox arrays are arrays.
      const checkboxNames = ['sponsoren_bekannt','aspekte','praegen','typisch'];
      checkboxNames.forEach(n=>{
        if (obj[n] === undefined) obj[n] = [];
        if (!Array.isArray(obj[n])) obj[n] = [obj[n]];
        obj[n] = uniq(obj[n]);
      });

      return obj;
    }

    function isAnswered(qEl){
      const inputs = qEl.querySelectorAll('input');
      const hasRadio = qEl.querySelector('input[type="radio"]');
      const hasCheck = qEl.querySelector('input[type="checkbox"]');

      if (hasRadio){
        // for radio groups inside matrices there can be multiple groups: check that every group has selection
        const names = uniq([...qEl.querySelectorAll('input[type="radio"]')].map(i=>i.name));
        return names.every(n => qEl.querySelector(`input[type="radio"][name="${CSS.escape(n)}"]:checked`));
      }
      if (hasCheck){
        return !!qEl.querySelector('input[type="checkbox"]:checked');
      }
      // text-only question (not used as required here)
      if (inputs.length === 0) return true;
      return [...inputs].some(i => (i.type==='text' && i.value.trim().length>0));
    }

    function updateProgress(){
      const qs = [...document.querySelectorAll('.q[data-required="true"]')];
      const answered = qs.filter(isAnswered).length;
      const pct = Math.round((answered / qs.length) * 100);
      pbar.style.width = pct + '%';
      ptext.textContent = `${pct}% beantwortet`;
    }

    function clearMissing(){
      document.querySelectorAll('.q.missing').forEach(el=>el.classList.remove('missing'));
    }

    function validate(){
      clearMissing();
      const requiredQs = [...document.querySelectorAll('.q[data-required="true"]')];
      const missing = requiredQs.filter(q => !isAnswered(q));

      if (missing.length){
        missing.forEach(m => m.classList.add('missing'));
        missing[0].scrollIntoView({behavior:'smooth', block:'center'});
        showToast('Bitte alle markierten Pflichtfragen beantworten.', false);
        return false;
      }

      // soft checks: if "Sonstige*r Sponsor*in" selected then name is recommended
      const data = getFormData();
      if (data.praegen.includes('Sonstige*r Sponsor*in') && !String(data.praegen_sonstig_name||'').trim()){
        showToast('Hinweis: „Sonstige*r Sponsor*in“ gewählt – Name wäre hilfreich (optional).', true);
      }

      return true;
    }

    // Events
    form.addEventListener('change', () => {
      updateProgress();
      out.textContent = JSON.stringify(getFormData(), null, 2);
    });

    document.getElementById('btnExport').addEventListener('click', () => {
      out.textContent = JSON.stringify(getFormData(), null, 2);
      out.scrollIntoView({behavior:'smooth', block:'center'});
      showToast('Antworten als JSON aktualisiert.', true);
    });

    document.getElementById('btnReset').addEventListener('click', () => {
      form.reset();
      clearMissing();
      updateProgress();
      out.textContent = 'Noch keine Daten.';
      showToast('Zurückgesetzt.', true);
      window.scrollTo({top:0, behavior:'smooth'});
    });

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      if (!validate()) return;

      const payload = getFormData();
      out.textContent = JSON.stringify(payload, null, 2);

      // In einem echten Setup würdest du hier z.B. fetch() zu einem Endpoint machen.
      showToast('Danke! Fragebogen lokal „abgesendet“.', true);
      alert('Vielen Dank für Ihre Teilnahme!');
    });

    // Initial
    updateProgress();
    out.textContent = 'Noch keine Daten.';
  </script>
</body>
</html>
