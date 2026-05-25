[Turma_do_Brix_pronto.html](https://github.com/user-attachments/files/28236679/Turma_do_Brix_pronto.html)
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#003819" />
    <title>Turma do Brix - Painel de Calculos</title>
    <style>
:root {
  --dark: #003819;
  --dark-2: #004c24;
  --green: #1f7a22;
  --green-2: #4d982b;
  --soft: #f4f6f0;
  --surface: rgba(255, 255, 255, 0.88);
  --line: #d4d9ce;
  --text: #17311c;
  --muted: #647164;
  --yellow: #fff5cf;
  --red: #ffd9d3;
  --shadow: 0 10px 28px rgba(20, 47, 19, 0.12);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background:
    radial-gradient(circle at 35% -8%, rgba(101, 160, 48, 0.28), transparent 28%),
    linear-gradient(110deg, rgba(0, 69, 29, 0.08), transparent 24%),
    var(--soft);
  color: var(--text);
  font-family: Arial, Helvetica, sans-serif;
}

button,
input {
  font: inherit;
}

.sidebar {
  position: fixed;
  inset: 0 auto 0 0;
  z-index: 30;
  display: flex;
  flex-direction: column;
  width: 250px;
  padding: 34px 18px 22px;
  background: linear-gradient(180deg, #003819, #002b14);
  color: #fff;
}

.brand-word {
  margin: 0 0 34px 20px;
  font-size: 1.2rem;
  font-weight: 900;
}

.brand-word strong {
  color: #a6d64a;
  font-style: italic;
}

.side-nav {
  display: grid;
  gap: 10px;
}

.side-nav a {
  display: flex;
  align-items: center;
  gap: 14px;
  min-height: 54px;
  padding: 12px 16px;
  border-radius: 8px;
  color: #f4fff4;
  text-decoration: none;
  font-size: 1.02rem;
  font-weight: 700;
}

.side-nav a.active,
.side-nav a:hover {
  background: linear-gradient(90deg, #6bae2f, #4a9826);
}

.side-nav span {
  width: 26px;
  text-align: center;
  font-size: 1.35rem;
}

.sidebar-footer {
  display: grid;
  gap: 12px;
  margin-top: auto;
  text-align: center;
}

.mini-logo,
.logo-mark {
  display: grid;
  place-items: center;
  margin: 0 auto;
  border-radius: 50%;
  background:
    radial-gradient(circle at 42% 38%, #eef8d2 0 18%, transparent 19%),
    radial-gradient(circle at 35% 45%, #87bc34 0 42%, #165d22 43% 70%, #f6fbef 71%);
  border: 5px solid #114a20;
  color: #113b18;
  font-weight: 950;
  box-shadow: var(--shadow);
}

.mini-logo {
  width: 104px;
  height: 104px;
  font-size: 1.4rem;
}

.sidebar-footer p {
  margin: 0;
  line-height: 1.45;
}

.mobile-bar,
.scrim {
  display: none;
}

.app-shell {
  margin-left: 250px;
  padding: 18px clamp(16px, 2vw, 26px) 24px;
}

.hero {
  display: grid;
  grid-template-columns: 210px 1fr auto;
  align-items: center;
  gap: 24px;
  min-height: 164px;
}

.logo-mark {
  width: 172px;
  height: 172px;
  transform: translateY(8px);
}

.logo-mark span {
  margin-top: 16px;
  font-size: 0.95rem;
  text-transform: uppercase;
}

.logo-mark strong {
  margin-top: -22px;
  font-size: 2.35rem;
  font-style: italic;
}

.hero h1 {
  margin: 0 0 10px;
  color: var(--dark);
  font-size: clamp(2rem, 4vw, 2.8rem);
  line-height: 1;
}

.hero p {
  margin: 0;
  color: var(--muted);
  font-size: 1.12rem;
}

.header-actions {
  display: flex;
  gap: 22px;
}

.header-actions button {
  display: grid;
  place-items: center;
  gap: 8px;
  min-width: 84px;
  min-height: 86px;
  border: 2px solid #79a36d;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.7);
  color: var(--dark);
  font-size: 2rem;
  font-weight: 900;
}

.header-actions span {
  font-size: 0.86rem;
}

.cards-row,
.bottom-grid {
  display: grid;
  gap: 12px;
}

.cards-row {
  grid-template-columns: 1.08fr 1fr 1fr;
}

.bottom-grid {
  grid-template-columns: 1.1fr 1.2fr;
  margin-top: 12px;
}

.card {
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: var(--surface);
  box-shadow: var(--shadow);
  backdrop-filter: blur(4px);
}

.card h2 {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 0;
  padding: 18px 20px;
  border-bottom: 1px solid var(--line);
  color: var(--dark);
  font-size: 1.15rem;
}

.card h2 span {
  color: var(--dark-2);
  font-size: 1.45rem;
}

.card-body,
.samples-card,
.productivity-card {
  padding: 18px;
}

.samples-card,
.productivity-card {
  padding-top: 0;
}

label {
  display: grid;
  gap: 7px;
  color: #233727;
  font-size: 0.8rem;
  font-weight: 800;
}

.unit-input {
  position: relative;
  margin-bottom: 18px;
}

input {
  width: 100%;
  min-height: 52px;
  padding: 10px 52px 10px 14px;
  border: 1px solid #ccd2c8;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.8);
  color: #18251a;
  font-size: 1.4rem;
  outline: none;
}

.compact-input {
  margin-bottom: 8px;
}

.compact-input input {
  min-height: 38px;
  font-size: 1rem;
}

.unit-input span {
  position: absolute;
  right: 13px;
  top: 50%;
  transform: translateY(-50%);
  color: #444;
  font-size: 0.8rem;
  font-weight: 700;
}

input:focus {
  border-color: var(--green);
  box-shadow: 0 0 0 3px rgba(31, 122, 34, 0.14);
}

.formula-title {
  margin: 8px 0 6px;
  color: var(--green);
  font-size: 0.78rem;
  font-weight: 900;
}

.formula {
  margin: 0 0 22px;
  font-size: 1.12rem;
  font-style: italic;
  font-weight: 700;
}

.fraction {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin: 0 0 10px;
  font-weight: 900;
}

.fraction span {
  display: grid;
  min-width: 170px;
  text-align: center;
}

.fraction span:first-of-type {
  border-bottom: 2px solid #111;
}

.big-result,
.inline-result,
.small-result {
  border: 1px solid var(--line);
  border-radius: 7px;
  background: rgba(255, 255, 255, 0.72);
}

.big-result {
  display: grid;
  place-items: center;
  min-height: 100px;
  margin-bottom: 14px;
}

.big-result small {
  font-weight: 800;
}

.big-result strong,
.inline-result strong,
.small-result strong,
.tah-calc strong {
  color: var(--green);
  font-size: 2.05rem;
}

.source {
  margin: 0;
  padding: 12px;
  border-radius: 6px;
  background: #eef0e8;
  color: #354337;
  line-height: 1.55;
}

.inline-result {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 28px;
  min-height: 48px;
  margin-bottom: 8px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

.scale-table td {
  padding: 8px 12px;
  border: 1px solid rgba(255, 255, 255, 0.58);
  font-size: 0.8rem;
  font-weight: 700;
}

.scale-table tr:nth-child(1) {
  background: #e8f5dc;
}

.scale-table tr:nth-child(2) {
  background: var(--yellow);
}

.scale-table tr:nth-child(3) {
  background: #e8f5dc;
}

.scale-table tr:nth-child(4) {
  background: var(--red);
}

.table-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding: 14px 0;
}

button.ghost {
  min-height: 34px;
  padding: 7px 14px;
  border: 1px solid var(--line);
  border-radius: 6px;
  background: #fff;
  color: var(--green);
  font-weight: 900;
}

.table-wrap {
  overflow-x: auto;
}

.samples-table th,
.samples-table td {
  padding: 14px 10px;
  border: 1px solid var(--line);
  text-align: center;
  white-space: nowrap;
  font-size: 0.85rem;
}

.samples-table thead,
.samples-table tfoot {
  background: #eef5e9;
  color: var(--dark);
  font-weight: 900;
}

.hint,
footer {
  color: var(--muted);
  font-size: 0.86rem;
}

.productivity-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
  padding: 14px 6px 12px;
}

.tabs {
  display: grid;
  grid-template-columns: 1fr 1fr;
  margin: 0 -18px;
  border-bottom: 1px solid var(--line);
}

.tabs strong,
.tabs span {
  padding: 9px 14px;
  text-align: center;
  font-size: 0.82rem;
}

.tabs strong {
  background: linear-gradient(#25852a, #167320);
  color: #fff;
}

.tabs span {
  background: #f5f6f2;
  color: var(--muted);
}

.productivity-grid h3 {
  margin: 0 0 10px;
}

.productivity-grid label {
  display: grid;
  grid-template-columns: 1fr 82px;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}

.productivity-grid input {
  min-height: 32px;
  padding: 6px 8px;
  text-align: center;
  font-size: 0.94rem;
}

.green-formula {
  margin: 0 0 10px;
  color: var(--green);
  font-size: 0.82rem;
  font-weight: 900;
}

.small-result {
  display: grid;
  place-items: center;
  min-height: 58px;
}

.small-result span {
  font-size: 0.78rem;
  font-weight: 900;
}

.tah-strip {
  margin-top: 4px;
  padding: 8px;
  border: 2px solid var(--green);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.7);
}

.tah-strip h3 {
  display: flex;
  gap: 36px;
  margin: 0 0 8px;
  color: var(--dark);
  font-size: 0.95rem;
}

.tah-calc {
  display: grid;
  grid-template-columns: 1fr 1fr 50px 1.55fr;
  gap: 10px;
  align-items: center;
}

.tah-calc div {
  display: grid;
  place-items: center;
  min-height: 62px;
  border: 1px solid var(--line);
  border-radius: 6px;
  background: #fff;
}

.tah-calc small {
  font-weight: 900;
}

.tah-calc b {
  color: var(--green);
  text-align: center;
  font-size: 2.2rem;
}

footer {
  padding: 20px;
  text-align: center;
}

@media (max-width: 1180px) {
  .cards-row,
  .bottom-grid,
  .hero {
    grid-template-columns: 1fr;
  }

  .logo-mark {
    width: 132px;
    height: 132px;
  }

  .header-actions {
    justify-content: flex-start;
  }
}

@media (max-width: 820px) {
  .sidebar {
    transform: translateX(-104%);
    transition: transform 180ms ease;
  }

  .sidebar.open {
    transform: translateX(0);
  }

  .mobile-bar {
    position: sticky;
    top: 0;
    z-index: 20;
    display: flex;
    align-items: center;
    gap: 12px;
    min-height: 58px;
    padding: 10px 14px;
    background: var(--dark);
    color: #fff;
  }

  .mobile-bar button {
    width: 38px;
    height: 38px;
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 7px;
    background: transparent;
    color: #fff;
    font-size: 1.3rem;
  }

  .scrim.open {
    position: fixed;
    inset: 0;
    z-index: 25;
    display: block;
    background: rgba(0, 0, 0, 0.34);
  }

  .app-shell {
    margin-left: 0;
  }

  .productivity-grid,
  .tabs,
  .tah-calc {
    grid-template-columns: 1fr;
  }
}

</style>
  </head>
  <body>
    <aside class="sidebar" id="sidebar">
      <div class="brand-word">TURMA DO <strong>BRIX</strong></div>
      <nav class="side-nav">
        <a class="active" href="#painel"><span>âŒ‚</span>Painel</a>
        <a href="#brix"><span>â—–</span>Brix e ATR</a>
        <a href="#im"><span>â–¥</span>Indice de Maturacao</a>
        <a href="#amostras"><span>â–¤</span>Amostras</a>
        <a href="#tch"><span>â–¦</span>Calculo TCH</a>
        <a href="#tah"><span>â–°</span>Calculo TAH</a>
        <a href="#relatorios"><span>â–¥</span>Relatorios</a>
        <a href="#historico"><span>â—·</span>Historico</a>
        <a href="#sobre"><span>â—</span>Sobre</a>
      </nav>
      <div class="sidebar-footer">
        <div class="mini-logo">BRIX</div>
        <p>Conteudo tecnico sobre cana-de-acucar e setor sucroenergetico.</p>
        <small>Barbosa AM, 2026</small>
      </div>
    </aside>

    <div class="mobile-bar">
      <button id="menuButton" type="button" aria-label="Abrir menu">â˜°</button>
      <strong>Turma do Brix</strong>
    </div>
    <div class="scrim" id="scrim"></div>

    <main class="app-shell" id="painel">
      <header class="hero">
        <div class="logo-mark">
          <span>Turma do</span>
          <strong>BRIX</strong>
        </div>
        <div>
          <h1>Painel de Calculos</h1>
          <p>Avaliacao e interpretacao de cana-de-acucar</p>
        </div>
        <div class="header-actions">
          <button type="button">â–¤<span>Referencias</span></button>
          <button type="button">âš™<span>Configuracoes</span></button>
        </div>
      </header>

      <section class="cards-row">
        <article class="card" id="brix">
          <h2><span>â—–</span>Brix e ATR</h2>
          <div class="card-body">
            <label for="brixInput">Brix (Â°BRIX)</label>
            <div class="unit-input">
              <input id="brixInput" inputmode="decimal" value="20,00" />
              <span>Â°Brix</span>
            </div>
            <p class="formula-title">Formula (Unoeste)</p>
            <p class="formula">ATR (kg/t) = 7,6427 Ã— Brix - 10,109</p>
            <div class="big-result">
              <small>ATR estimado (kg/t)</small>
              <strong id="atrResult">142,85</strong>
            </div>
            <p class="source">Base: Barbosa, AM; Tiritan, CS. Boletim de Pesquisa - Unoeste, Vol. 05, 2023</p>
          </div>
        </article>

        <article class="card" id="im">
          <h2><span>â–¥</span>Indice de Maturacao (IM)</h2>
          <div class="card-body">
            <label for="pontaInput">Brix da ponta do colmo (Â°BRIX)</label>
            <div class="unit-input compact-input">
              <input id="pontaInput" inputmode="decimal" value="22,00" />
              <span>Â°Brix</span>
            </div>
            <label for="baseInput">Brix da base do colmo (Â°BRIX)</label>
            <div class="unit-input compact-input">
              <input id="baseInput" inputmode="decimal" value="18,00" />
              <span>Â°Brix</span>
            </div>
            <p class="formula-title">Formula (Stupiello & Germek, 1975)</p>
            <p class="fraction"><em>IM</em> = <span>Brix da ponta do colmo</span><span>Brix da base do colmo</span></p>
            <div class="inline-result">
              <span>IM calculado</span>
              <strong id="imResult">1,22</strong>
            </div>
            <table class="scale-table">
              <tr><td>Menor que 0,60</td><td>Cana Verde (em crescimento)</td></tr>
              <tr><td>Entre 0,61 e 0,85</td><td>Em processo de Maturacao</td></tr>
              <tr><td>Entre 0,86 e 1,0</td><td>Cana Madura</td></tr>
              <tr><td>&gt; 1,0</td><td>Cana em deterioracao</td></tr>
            </table>
          </div>
        </article>

        <article class="card" id="pol">
          <h2><span>â–£</span>Pol (%)</h2>
          <div class="card-body">
            <label for="polBrixInput">Brix (Â°BRIX)</label>
            <div class="unit-input">
              <input id="polBrixInput" inputmode="decimal" value="20,00" />
              <span>Â°Brix</span>
            </div>
            <p class="formula-title">Formula (Unoeste)</p>
            <p class="formula">Pol (%) = 1,0179 Ã— Brix - 3,0614</p>
            <div class="big-result">
              <small>Pol estimado (%)</small>
              <strong id="polResult">17,30</strong>
            </div>
          </div>
        </article>
      </section>

      <section class="bottom-grid">
        <article class="card samples-card" id="amostras">
          <h2><span>â–¤</span>Amostras de Colmos</h2>
          <div class="table-actions">
            <button class="ghost" id="addSampleButton" type="button">+ Nova Amostra</button>
            <button class="ghost" type="button">â†¥ Importar</button>
            <button class="ghost" id="clearSamplesButton" type="button">âŒ« Limpar tudo</button>
          </div>
          <div class="table-wrap">
            <table class="samples-table">
              <thead>
                <tr>
                  <th>#</th>
                  <th>Brix (Â°BRIX)</th>
                  <th>ATR (kg/t)</th>
                  <th>Pol (%)</th>
                  <th>Brix Ponta</th>
                  <th>Brix Base</th>
                  <th>IM</th>
                </tr>
              </thead>
              <tbody id="samplesBody"></tbody>
              <tfoot>
                <tr>
                  <th>MEDIA</th>
                  <th id="avgBrix">0,00</th>
                  <th id="avgAtr">0,00</th>
                  <th id="avgPol">0,00</th>
                  <th id="avgPonta">0,00</th>
                  <th id="avgBase">0,00</th>
                  <th id="avgIm">0,00</th>
                </tr>
              </tfoot>
            </table>
          </div>
          <p class="hint">Medias calculadas com base nas amostras listadas.</p>
        </article>

        <article class="card productivity-card" id="tch">
          <h2><span>â–¥</span>Calculo de Produtividade</h2>
          <div class="tabs">
            <strong>TCH - Toneladas de Colmos por Hectare</strong>
            <span>TAH - Toneladas de Acucar por Hectare</span>
          </div>
          <div class="productivity-grid">
            <div>
              <h3>TCH Direto</h3>
              <label>Colmos por metro linear (CM)<input id="cmInput" inputmode="decimal" value="10,00" /></label>
              <label>Peso medio de 1 colmo (kg) (PC)<input id="pcInput" inputmode="decimal" value="1,20" /></label>
              <label>Metros lineares (ML)<input id="mlInput" inputmode="decimal" value="6.666" /></label>
              <p class="formula-title">Formula</p>
              <p class="green-formula">TCH = (CM Ã— PC Ã— ML) Ã· 1.000</p>
              <div class="small-result"><span>TCH (t/ha)</span><strong id="tchDirectResult">79,99</strong></div>
            </div>
            <div>
              <h3>TCH Indireto</h3>
              <label>Diametro do colmo (mm) (d)<input id="diameterInput" inputmode="decimal" value="28,0" /></label>
              <label>Colmos por metro linear (CM)<input id="cmIndirectInput" inputmode="decimal" value="10,00" /></label>
              <label>Comprimento do colmo (m) (CC)<input id="lengthInput" inputmode="decimal" value="2,40" /></label>
              <label>Espacamento (m) (E)<input id="spacingInput" inputmode="decimal" value="1,50" /></label>
              <p class="formula-title">Formula</p>
              <p class="green-formula">TCH = (0,007854 Ã— dÂ² Ã— CM Ã— CC) Ã· E</p>
              <div class="small-result"><span>TCH (t/ha)</span><strong id="tchIndirectResult">78,21</strong></div>
            </div>
          </div>
          <div class="tah-strip" id="tah">
            <h3>Calculo do TAH <span>TAH = (TCH Ã— ATR) Ã· 1.000</span></h3>
            <div class="tah-calc">
              <div><small>TCH (t/ha)</small><strong id="tahTch">79,99</strong></div>
              <div><small>ATR (kg/t)</small><strong id="tahAtr">142,85</strong></div>
              <b>â†’</b>
              <div><small>TAH (t acucar/ha)</small><strong id="tahResult">11,42</strong></div>
            </div>
          </div>
        </article>
      </section>

      <footer id="relatorios">Formulas e referencias baseadas no Boletim de Pesquisa - Unoeste, Vol. 05, 2023 e Landell & Silva (2004).</footer>
    </main>

    <script>
const storageKey = "turma-do-brix-dashboard";

const fields = {
  brix: document.querySelector("#brixInput"),
  polBrix: document.querySelector("#polBrixInput"),
  ponta: document.querySelector("#pontaInput"),
  base: document.querySelector("#baseInput"),
  cm: document.querySelector("#cmInput"),
  pc: document.querySelector("#pcInput"),
  ml: document.querySelector("#mlInput"),
  diameter: document.querySelector("#diameterInput"),
  cmIndirect: document.querySelector("#cmIndirectInput"),
  length: document.querySelector("#lengthInput"),
  spacing: document.querySelector("#spacingInput"),
};

const output = {
  atr: document.querySelector("#atrResult"),
  pol: document.querySelector("#polResult"),
  im: document.querySelector("#imResult"),
  tchDirect: document.querySelector("#tchDirectResult"),
  tchIndirect: document.querySelector("#tchIndirectResult"),
  tahTch: document.querySelector("#tahTch"),
  tahAtr: document.querySelector("#tahAtr"),
  tah: document.querySelector("#tahResult"),
  samplesBody: document.querySelector("#samplesBody"),
  avgBrix: document.querySelector("#avgBrix"),
  avgAtr: document.querySelector("#avgAtr"),
  avgPol: document.querySelector("#avgPol"),
  avgPonta: document.querySelector("#avgPonta"),
  avgBase: document.querySelector("#avgBase"),
  avgIm: document.querySelector("#avgIm"),
};

const defaultSamples = [
  { brix: 18.5, ponta: 20, base: 17 },
  { brix: 21, ponta: 22, base: 18 },
  { brix: 19, ponta: 20, base: 16.5 },
  { brix: 20.5, ponta: 21.5, base: 17.5 },
];

let samples = JSON.parse(localStorage.getItem(storageKey) || "null") || defaultSamples;

function parseValue(value, fallback = 0) {
  const normalized = String(value).replace(/\./g, "").replace(",", ".");
  const parsed = Number.parseFloat(normalized);
  return Number.isFinite(parsed) ? parsed : fallback;
}

function format(value) {
  return value.toLocaleString("pt-BR", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  });
}

function atrFromBrix(brix) {
  return 7.6427 * brix - 10.109;
}

function polFromBrix(brix) {
  return 1.0179 * brix - 3.0614;
}

function imFromReadings(ponta, base) {
  return base === 0 ? 0 : ponta / base;
}

function calculate() {
  const brix = parseValue(fields.brix.value);
  const polBrix = parseValue(fields.polBrix.value);
  const ponta = parseValue(fields.ponta.value);
  const base = parseValue(fields.base.value, 1);
  const cm = parseValue(fields.cm.value);
  const pc = parseValue(fields.pc.value);
  const ml = parseValue(fields.ml.value);
  const diameter = parseValue(fields.diameter.value);
  const cmIndirect = parseValue(fields.cmIndirect.value);
  const length = parseValue(fields.length.value);
  const spacing = parseValue(fields.spacing.value, 1);

  const atr = atrFromBrix(brix);
  const pol = polFromBrix(polBrix);
  const im = imFromReadings(ponta, base);
  const tchDirect = (cm * pc * ml) / 1000;
  const tchIndirect = (0.007854 * diameter * diameter * cmIndirect * length) / spacing;
  const tah = (tchDirect * atr) / 1000;

  output.atr.textContent = format(atr);
  output.pol.textContent = format(pol);
  output.im.textContent = format(im);
  output.tchDirect.textContent = format(tchDirect);
  output.tchIndirect.textContent = format(tchIndirect);
  output.tahTch.textContent = format(tchDirect);
  output.tahAtr.textContent = format(atr);
  output.tah.textContent = format(tah);
}

function renderSamples() {
  output.samplesBody.innerHTML = "";
  samples.forEach((sample, index) => {
    const atr = atrFromBrix(sample.brix);
    const pol = polFromBrix(sample.brix);
    const im = imFromReadings(sample.ponta, sample.base);
    const row = document.createElement("tr");
    row.innerHTML = `
      <td>${index + 1}</td>
      <td>${format(sample.brix)}</td>
      <td>${format(atr)}</td>
      <td>${format(pol)}</td>
      <td>${format(sample.ponta)}</td>
      <td>${format(sample.base)}</td>
      <td>${format(im)}</td>
    `;
    output.samplesBody.appendChild(row);
  });

  const count = samples.length || 1;
  const totals = samples.reduce(
    (sum, sample) => {
      sum.brix += sample.brix;
      sum.atr += atrFromBrix(sample.brix);
      sum.pol += polFromBrix(sample.brix);
      sum.ponta += sample.ponta;
      sum.base += sample.base;
      sum.im += imFromReadings(sample.ponta, sample.base);
      return sum;
    },
    { brix: 0, atr: 0, pol: 0, ponta: 0, base: 0, im: 0 },
  );

  output.avgBrix.textContent = format(totals.brix / count);
  output.avgAtr.textContent = format(totals.atr / count);
  output.avgPol.textContent = format(totals.pol / count);
  output.avgPonta.textContent = format(totals.ponta / count);
  output.avgBase.textContent = format(totals.base / count);
  output.avgIm.textContent = format(totals.im / count);
}

function saveSamples() {
  localStorage.setItem(storageKey, JSON.stringify(samples));
}

Object.values(fields).forEach((field) => field.addEventListener("input", calculate));

document.querySelector("#addSampleButton").addEventListener("click", () => {
  samples.push({
    brix: parseValue(fields.brix.value),
    ponta: parseValue(fields.ponta.value),
    base: parseValue(fields.base.value),
  });
  saveSamples();
  renderSamples();
});

document.querySelector("#clearSamplesButton").addEventListener("click", () => {
  samples = [];
  saveSamples();
  renderSamples();
});

document.querySelector("#menuButton").addEventListener("click", () => {
  document.querySelector("#sidebar").classList.add("open");
  document.querySelector("#scrim").classList.add("open");
});

document.querySelector("#scrim").addEventListener("click", () => {
  document.querySelector("#sidebar").classList.remove("open");
  document.querySelector("#scrim").classList.remove("open");
});

if ("serviceWorker" in navigator && location.protocol !== "file:") {
  navigator.serviceWorker.register("service-worker.js");
}

calculate();
renderSamples();

</script>
  </body>
</html>

