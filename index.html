<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>✨ Intro Card Generator</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Nunito:wght@400;600;700;800&family=Orbitron:wght@700;900&display=swap" rel="stylesheet">
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  min-height: 100vh;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  font-family: 'Nunito', sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 36px 20px 60px;
  overflow-x: hidden;
}

.page-title {
  font-family: 'Orbitron', monospace;
  font-size: 1.75rem;
  font-weight: 900;
  color: #fff;
  text-align: center;
  margin-bottom: 6px;
  letter-spacing: 0.06em;
  text-shadow: 0 0 30px rgba(100,180,255,0.4);
}
.page-subtitle {
  color: rgba(255,255,255,0.4);
  font-size: 0.85rem;
  text-align: center;
  margin-bottom: 36px;
  letter-spacing: 0.05em;
}

.layout {
  display: flex;
  gap: 36px;
  align-items: flex-start;
  max-width: 1140px;
  width: 100%;
  flex-wrap: wrap;
  justify-content: center;
}

/* ======= FORM ======= */
.form-panel {
  background: rgba(255,255,255,0.055);
  backdrop-filter: blur(20px);
  border-radius: 24px;
  padding: 30px 26px;
  flex: 1 1 340px;
  max-width: 400px;
  border: 1px solid rgba(255,255,255,0.11);
  box-shadow: 0 8px 40px rgba(0,0,0,0.35);
}
.form-panel h2 {
  font-size: 0.95rem;
  color: rgba(255,255,255,0.8);
  font-weight: 800;
  margin-bottom: 20px;
  letter-spacing: 0.05em;
}
.field-group { margin-bottom: 15px; }
label {
  display: block;
  font-size: 0.7rem;
  font-weight: 700;
  color: rgba(255,255,255,0.45);
  margin-bottom: 6px;
  text-transform: uppercase;
  letter-spacing: 0.09em;
}
input[type="text"], input[type="number"] {
  width: 100%;
  padding: 9px 13px;
  border-radius: 10px;
  border: 1px solid rgba(255,255,255,0.13);
  background: rgba(255,255,255,0.07);
  font-family: 'Nunito', sans-serif;
  font-size: 0.9rem;
  color: #fff;
  font-weight: 600;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}
input::placeholder { color: rgba(255,255,255,0.25); }
input:focus { border-color: rgba(255,255,255,0.32); box-shadow: 0 0 0 3px rgba(255,255,255,0.05); }

/* Gender */
.gender-row {
  display: flex; gap: 0;
  background: rgba(0,0,0,0.2);
  border-radius: 12px; padding: 4px;
  border: 1px solid rgba(255,255,255,0.1);
  margin-bottom: 15px;
}
.gender-btn {
  flex: 1; padding: 9px;
  border-radius: 9px; border: none;
  cursor: pointer;
  font-family: 'Nunito', sans-serif;
  font-size: 0.85rem; font-weight: 800;
  transition: all 0.25s;
  background: transparent;
  color: rgba(255,255,255,0.4);
}
.gender-btn.active[data-gender="female"] { background: linear-gradient(135deg,#e06088,#c03060); color:#fff; box-shadow:0 4px 14px rgba(220,60,100,0.4); }
.gender-btn.active[data-gender="male"]   { background: linear-gradient(135deg,#3a90d4,#1a60a8); color:#fff; box-shadow:0 4px 14px rgba(50,130,220,0.4); }

/* Photo upload */
.photo-upload-label {
  display: flex; flex-direction: column; align-items: center;
  gap: 6px; cursor: pointer;
  border: 2px dashed rgba(255,255,255,0.18); border-radius: 12px;
  padding: 16px; background: rgba(255,255,255,0.04);
  transition: border-color 0.2s, background 0.2s;
  text-transform: none; letter-spacing: 0;
  font-size: 0.82rem; color: rgba(255,255,255,0.38); font-weight: 600;
}
.photo-upload-label:hover { border-color: rgba(255,255,255,0.36); background: rgba(255,255,255,0.08); }
.photo-upload-label .icon { font-size: 1.4rem; }
#photoInput { display: none; }
.photo-preview-thumb {
  width: 52px; height: 52px; border-radius: 50%; object-fit: cover;
  border: 2px solid rgba(255,255,255,0.35); display: none; margin: 0 auto 4px;
}

/* Section label */
.sec-label {
  font-size: 0.7rem; font-weight: 700;
  color: rgba(255,255,255,0.45);
  text-transform: uppercase; letter-spacing: 0.09em; margin-bottom: 8px;
}

/* Ratio grid */
.ratio-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 7px; margin-bottom: 14px; }
.ratio-btn {
  padding: 9px 5px; border-radius: 9px;
  border: 1.5px solid rgba(255,255,255,0.13);
  cursor: pointer; font-family: 'Nunito', sans-serif;
  font-size: 0.7rem; font-weight: 700;
  background: rgba(255,255,255,0.04); color: rgba(255,255,255,0.45);
  display: flex; flex-direction: column; align-items: center; gap: 5px;
  transition: all 0.2s; text-align: center;
}
.ratio-icon { border: 2px solid currentColor; border-radius: 3px; }
.ratio-btn[data-ratio="yt"]     .ratio-icon { width:34px; height:19px; }
.ratio-btn[data-ratio="square"] .ratio-icon { width:21px; height:21px; }
.ratio-btn[data-ratio="rect"]   .ratio-icon { width:22px; height:30px; }
.ratio-btn:hover { background:rgba(255,255,255,0.09); border-color:rgba(255,255,255,0.28); color:rgba(255,255,255,0.75); }
.ratio-btn.active { border-color:rgba(255,255,255,0.55); background:rgba(255,255,255,0.12); color:#fff; }

/* Theme grid */
.theme-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; margin-bottom: 16px; }
.theme-btn {
  padding: 8px 8px; border-radius: 9px;
  border: 1.5px solid rgba(255,255,255,0.13);
  cursor: pointer; font-family: 'Nunito', sans-serif;
  font-size: 0.75rem; font-weight: 700;
  background: rgba(255,255,255,0.04); color: rgba(255,255,255,0.5);
  transition: all 0.2s; text-align: center;
}
.theme-btn:hover { background:rgba(255,255,255,0.09); border-color:rgba(255,255,255,0.28); color:#fff; }
.theme-btn.active { border-color:rgba(255,255,255,0.5); background:rgba(255,255,255,0.13); color:#fff; }

/* Buttons */
.generate-btn {
  width:100%; padding:12px;
  background: linear-gradient(135deg,#e06088,#c03060);
  color:#fff; border:none; border-radius:12px;
  font-family:'Nunito',sans-serif; font-size:0.95rem; font-weight:800;
  cursor:pointer; letter-spacing:0.03em;
  box-shadow:0 4px 18px rgba(220,60,100,0.4);
  transition: transform 0.15s, box-shadow 0.15s;
}
.generate-btn.male { background:linear-gradient(135deg,#3a90d4,#1a60a8); box-shadow:0 4px 18px rgba(50,130,220,0.4); }
.generate-btn:hover { transform:translateY(-2px); }
.generate-btn:active { transform:scale(0.98); }

.download-btn {
  width:100%; margin-top:9px; padding:11px;
  background:linear-gradient(135deg,#d4a853,#b8893a);
  color:#fff; border:none; border-radius:12px;
  font-family:'Nunito',sans-serif; font-size:0.9rem; font-weight:800;
  cursor:pointer; box-shadow:0 4px 14px rgba(212,168,83,0.28);
  display:none; transition:transform 0.15s;
}
.download-btn:hover { transform:translateY(-2px); }

/* ======= PREVIEW ======= */
.preview-panel {
  flex:0 0 auto; display:flex; flex-direction:column;
  align-items:center; gap:12px;
}
.preview-label { font-size:0.7rem; font-weight:700; color:rgba(255,255,255,0.38); text-transform:uppercase; letter-spacing:0.1em; }
.size-hint { font-size:0.65rem; color:rgba(255,255,255,0.25); letter-spacing:0.04em; }

/* ======= CARD ======= */
#cardCanvas {
  border-radius:22px; position:relative; overflow:hidden;
  box-shadow:0 20px 60px rgba(0,0,0,0.55);
  font-family:'Nunito',sans-serif;
  transition: width 0.35s ease, height 0.35s ease;
}

/* Female themes */
.theme-blossom  { background:linear-gradient(150deg,#fff0f2 0%,#fde0e8 55%,#f8c8d4 100%); }
.theme-lavender { background:linear-gradient(150deg,#f4f0ff 0%,#ece0f8 55%,#d8c8f0 100%); }
.theme-mint     { background:linear-gradient(150deg,#f0fff8 0%,#d8f4e8 55%,#b8e8d0 100%); }
.theme-caramel  { background:linear-gradient(150deg,#fffaf0 0%,#fdecd0 55%,#f4d4a0 100%); }
/* Male themes */
.theme-ocean  { background:linear-gradient(150deg,#071422 0%,#0c2240 55%,#0e3868 100%); }
.theme-forest { background:linear-gradient(150deg,#0a1c0b 0%,#112614 55%,#173820 100%); }
.theme-steel  { background:linear-gradient(150deg,#181822 0%,#20202e 55%,#282840 100%); }
.theme-ember  { background:linear-gradient(150deg,#180a04 0%,#2c1006 55%,#481a08 100%); }

/* card blobs */
.cb { position:absolute; border-radius:50%; pointer-events:none; }
.theme-blossom  .cba { background:rgba(220,90,120,0.2); }
.theme-lavender .cba { background:rgba(160,90,230,0.2); }
.theme-mint     .cba { background:rgba(50,180,110,0.2); }
.theme-caramel  .cba { background:rgba(210,150,50,0.2); }
.theme-ocean  .cba { background:rgba(50,150,255,0.12); }
.theme-forest .cba { background:rgba(60,200,90,0.1); }
.theme-steel  .cba { background:rgba(100,120,200,0.12); }
.theme-ember  .cba { background:rgba(255,80,20,0.12); }

.theme-blossom  .cbb { background:rgba(220,90,120,0.14); }
.theme-lavender .cbb { background:rgba(160,90,230,0.14); }
.theme-mint     .cbb { background:rgba(50,180,110,0.14); }
.theme-caramel  .cbb { background:rgba(210,150,50,0.14); }
.theme-ocean  .cbb { background:rgba(50,150,255,0.07); }
.theme-forest .cbb { background:rgba(60,200,90,0.07); }
.theme-steel  .cbb { background:rgba(100,120,200,0.07); }
.theme-ember  .cbb { background:rgba(255,80,20,0.07); }

/* hello */
.hello-female { font-family:'Dancing Script',cursive; line-height:1; }
.hello-male   { font-family:'Orbitron',monospace; font-weight:900; line-height:1; letter-spacing:0.04em; }
.theme-blossom  .hello-female { color:#cc3c60; }
.theme-lavender .hello-female { color:#6e30b0; }
.theme-mint     .hello-female { color:#248050; }
.theme-caramel  .hello-female { color:#8e5818; }
.theme-ocean  .hello-male { color:#44aaff; text-shadow:0 0 20px rgba(68,170,255,0.5); }
.theme-forest .hello-male { color:#44dd68; text-shadow:0 0 20px rgba(68,221,104,0.5); }
.theme-steel  .hello-male { color:#7888ff; text-shadow:0 0 20px rgba(120,136,255,0.5); }
.theme-ember  .hello-male { color:#ff5820; text-shadow:0 0 20px rgba(255,88,32,0.5); }

/* photo frame */
.photo-frame { overflow:hidden; display:flex; align-items:center; justify-content:center; background:rgba(255,255,255,0.12); position:relative; flex-shrink:0; }
.photo-frame img { width:100%;height:100%;object-fit:cover; }
.photo-frame.female-frame { border-radius:50%; border:4px solid white; box-shadow:0 4px 16px rgba(0,0,0,0.15); }
.photo-frame.male-frame   { border-radius:14px; border:2.5px solid rgba(255,255,255,0.18); box-shadow:0 4px 20px rgba(0,0,0,0.4); }

/* tape */
.tape { position:absolute; top:-8px; left:50%; transform:translateX(-50%) rotate(-3deg); width:42px; height:15px; border-radius:3px; }
.theme-blossom  .tape { background:rgba(204,60,96,0.4); }
.theme-lavender .tape { background:rgba(110,48,176,0.4); }
.theme-mint     .tape { background:rgba(36,128,80,0.4); }
.theme-caramel  .tape { background:rgba(142,88,24,0.4); }

/* male corner */
.male-corner { position:absolute; top:0; right:0; width:0; height:0; }
.theme-ocean  .male-corner { border-top:70px solid rgba(68,170,255,0.12); border-left:70px solid transparent; }
.theme-forest .male-corner { border-top:70px solid rgba(68,221,104,0.1); border-left:70px solid transparent; }
.theme-steel  .male-corner { border-top:70px solid rgba(120,136,255,0.12); border-left:70px solid transparent; }
.theme-ember  .male-corner { border-top:70px solid rgba(255,88,32,0.12); border-left:70px solid transparent; }

/* scanlines */
.scanlines { position:absolute; inset:0; background:repeating-linear-gradient(0deg,transparent,transparent 3px,rgba(0,0,0,0.035) 4px); pointer-events:none; border-radius:inherit; }

/* card tag */
.ctag {
  display:inline-flex; align-items:center; gap:5px;
  font-size:0.65rem; font-weight:800; padding:5px 14px;
  letter-spacing:0.08em; text-transform:uppercase; color:#fff;
}
.ctag.female-tag { border-radius:20px; }
.ctag.male-tag   { border-radius:5px; letter-spacing:0.12em; clip-path:polygon(8px 0%,100% 0%,calc(100% - 8px) 100%,0% 100%); padding:5px 20px; }
.theme-blossom  .ctag { background:#cc3c60; }
.theme-lavender .ctag { background:#6e30b0; }
.theme-mint     .ctag { background:#248050; }
.theme-caramel  .ctag { background:#8e5818; }
.theme-ocean  .ctag { background:rgba(68,170,255,0.18); border:1px solid rgba(68,170,255,0.45); color:#44aaff; }
.theme-forest .ctag { background:rgba(68,221,104,0.15); border:1px solid rgba(68,221,104,0.45); color:#44dd68; }
.theme-steel  .ctag { background:rgba(120,136,255,0.18); border:1px solid rgba(120,136,255,0.45); color:#7888ff; }
.theme-ember  .ctag { background:rgba(255,88,32,0.18); border:1px solid rgba(255,88,32,0.45); color:#ff5820; }

/* info rows */
.irow { display:flex; align-items:center; gap:11px; border-radius:11px; padding:8px 13px; }
.irow.female-row { background:rgba(255,255,255,0.75); backdrop-filter:blur(6px); border:1px solid rgba(255,255,255,0.9); }
.irow.male-row   { background:rgba(255,255,255,0.055); backdrop-filter:blur(6px); border:1px solid rgba(255,255,255,0.1); }
.iico { width:28px;height:28px; display:flex;align-items:center;justify-content:center; font-size:0.78rem; flex-shrink:0; color:#fff; }
.female-row .iico { border-radius:50%; }
.male-row   .iico { border-radius:6px; }
.theme-blossom  .iico { background:#cc3c60; }
.theme-lavender .iico { background:#6e30b0; }
.theme-mint     .iico { background:#248050; }
.theme-caramel  .iico { background:#8e5818; }
.theme-ocean  .iico { background:rgba(68,170,255,0.18); border:1px solid rgba(68,170,255,0.4); color:#44aaff; }
.theme-forest .iico { background:rgba(68,221,104,0.15); border:1px solid rgba(68,221,104,0.4); color:#44dd68; }
.theme-steel  .iico { background:rgba(120,136,255,0.18); border:1px solid rgba(120,136,255,0.4); color:#7888ff; }
.theme-ember  .iico { background:rgba(255,88,32,0.18); border:1px solid rgba(255,88,32,0.4); color:#ff5820; }

.ikey { font-weight:800; font-size:0.78rem; flex-shrink:0; min-width:66px; }
.female-row .ikey { color:#401828; }
.male-row   .ikey { color:rgba(255,255,255,0.45); font-family:'Orbitron',monospace; font-size:0.58rem; letter-spacing:0.06em; }
.ival { font-size:0.82rem; font-weight:700; }
.theme-blossom  .ival { color:#cc3c60; }
.theme-lavender .ival { color:#6e30b0; }
.theme-mint     .ival { color:#248050; }
.theme-caramel  .ival { color:#8e5818; }
.theme-ocean  .ival { color:#44aaff; }
.theme-forest .ival { color:#44dd68; }
.theme-steel  .ival { color:#7888ff; }
.theme-ember  .ival { color:#ff5820; }

/* footer */
.cfoot { position:absolute; bottom:0; left:0; right:0; text-align:center; }
.cftext { opacity:0.82; }
.cfoot.female-footer .cftext { font-family:'Dancing Script',cursive; font-size:1rem; }
.cfoot.male-footer   .cftext { font-family:'Orbitron',monospace; font-size:0.6rem; font-weight:700; letter-spacing:0.1em; text-transform:uppercase; }
.theme-blossom  .cftext { color:#cc3c60; }
.theme-lavender .cftext { color:#6e30b0; }
.theme-mint     .cftext { color:#248050; }
.theme-caramel  .cftext { color:#8e5818; }
.theme-ocean  .cftext { color:#44aaff; }
.theme-forest .cftext { color:#44dd68; }
.theme-steel  .cftext { color:#7888ff; }
.theme-ember  .cftext { color:#ff5820; }

.fdiv { display:flex;align-items:center;justify-content:center;gap:8px;margin-top:4px; }
.fdiv::before, .fdiv::after { content:''; height:1.5px; border-radius:2px; }
.cfoot.female-footer .fdiv::before, .cfoot.female-footer .fdiv::after { width:24px; }
.cfoot.male-footer   .fdiv::before, .cfoot.male-footer   .fdiv::after { width:38px; }
.theme-blossom  .fdiv::before, .theme-blossom  .fdiv::after { background:rgba(204,60,96,0.35); }
.theme-lavender .fdiv::before, .theme-lavender .fdiv::after { background:rgba(110,48,176,0.35); }
.theme-mint     .fdiv::before, .theme-mint     .fdiv::after { background:rgba(36,128,80,0.35); }
.theme-caramel  .fdiv::before, .theme-caramel  .fdiv::after { background:rgba(142,88,24,0.35); }
.theme-ocean  .fdiv::before, .theme-ocean  .fdiv::after { background:rgba(68,170,255,0.35); }
.theme-forest .fdiv::before, .theme-forest .fdiv::after { background:rgba(68,221,104,0.35); }
.theme-steel  .fdiv::before, .theme-steel  .fdiv::after { background:rgba(120,136,255,0.35); }
.theme-ember  .fdiv::before, .theme-ember  .fdiv::after { background:rgba(255,88,32,0.35); }

/* sparkle */
.spk { position:absolute; pointer-events:none; }

@keyframes cardIn {
  from { opacity:0; transform:scale(0.93) translateY(14px); }
  to   { opacity:1; transform:scale(1) translateY(0); }
}
.card-animate { animation:cardIn 0.4s cubic-bezier(0.34,1.3,0.64,1) forwards; }

::-webkit-scrollbar { width:5px; }
::-webkit-scrollbar-thumb { background:rgba(255,255,255,0.12); border-radius:3px; }
</style>
</head>
<body>

<div class="page-title">INTRO CARD GENERATOR</div>
<p class="page-subtitle">Fill details · Pick theme · Download your card</p>

<div class="layout">

  <!-- FORM -->
  <div class="form-panel">
    <h2>⚡ Your Details</h2>

    <!-- Gender -->
    <div class="field-group">
      <label>🚻 I am a</label>
      <div class="gender-row">
        <button class="gender-btn active" data-gender="female" id="gBtnF">🌸 Female</button>
        <button class="gender-btn" data-gender="male" id="gBtnM">⚡ Male</button>
      </div>
    </div>

    <!-- Photo -->
    <div class="field-group">
      <label>📸 Photo (optional)</label>
      <label class="photo-upload-label" for="photoInput">
        <img id="thumbPreview" class="photo-preview-thumb" src="" alt="">
        <span class="icon" id="uploadIcon">🖼️</span>
        <span id="uploadText">Click to upload photo</span>
      </label>
      <input type="file" id="photoInput" accept="image/*">
    </div>

    <!-- Fields -->
    <div class="field-group">
      <label>👤 Name (Mandatory)</label>
      <input type="text" id="inputName" placeholder="e.g. Riya Singh">
    </div>
    <div class="field-group">
      <label>@ Username (optional)</label>
      <input type="text" id="inputUsername" placeholder="e.g. riyasinghfa">
    </div>
    <div class="field-group">
      <label>🎂 Age (optional)</label>
      <input type="number" id="inputAge" placeholder="e.g. 18" min="1" max="120">
    </div>
    <div class="field-group">
      <label>📍 Country / State / City (optional)</label>
      <input type="text" id="inputState" placeholder="e.g. India">
    </div>
    <div class="field-group">
      <label>💬 Footer Message </label>
      <input type="text" id="inputFooter" placeholder="Looking forward to connecting!">
    </div>

    <!-- Ratio -->
    <div class="field-group">
      <div class="sec-label">📐 Aspect Ratio</div>
      <div class="ratio-grid">
        <button class="ratio-btn" data-ratio="square">
          <div class="ratio-icon"></div>
          Square<br><span style="opacity:.45;font-size:.62rem">1 : 1</span>
        </button>
        <button class="ratio-btn active" data-ratio="rect">
          <div class="ratio-icon"></div>
          Portrait<br><span style="opacity:.45;font-size:.62rem">3 : 4</span>
        </button>
        <button class="ratio-btn" data-ratio="yt">
          <div class="ratio-icon"></div>
          YT Thumb<br><span style="opacity:.45;font-size:.62rem">16 : 9</span>
        </button>
      </div>
    </div>

    <!-- Theme -->
    <div class="field-group">
      <div class="sec-label">🎨 Card Theme</div>
      <div class="theme-grid" id="themeGrid"></div>
    </div>

    <button class="generate-btn" id="generateBtn">✨ Generate Card</button>
    <button class="download-btn" id="downloadBtn">⬇️ Download PNG</button>
  </div>

  <!-- PREVIEW -->
  <div class="preview-panel">
    <div class="preview-label">Live Preview</div>
    <div id="cardCanvas"></div>
    <div class="size-hint" id="sizeHint"></div>
  </div>

</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script>
let photoDataUrl = null;
let gender = 'female';
let theme  = 'blossom';
let ratio  = 'rect';

const femaleThemes = [
  {id:'blossom', label:'🌸 Blossom'},
  {id:'lavender',label:'💜 Lavender'},
  {id:'mint',    label:'🌿 Mint'},
  {id:'caramel', label:'🍮 Caramel'},
];
const maleThemes = [
  {id:'ocean',  label:'🌊 Ocean'},
  {id:'forest', label:'🌲 Forest'},
  {id:'steel',  label:'⚙️ Steel'},
  {id:'ember',  label:'🔥 Ember'},
];

const ratios = {
  square:{w:420,h:420,hint:'420 × 420 px (×3 on download)'},
  rect:  {w:360,h:520,hint:'360 × 520 px (×3 on download)'},
  yt:    {w:560,h:315,hint:'1280 × 720 px on download (YT Thumbnail)'},
};

function renderThemes(){
  const list = gender==='female'? femaleThemes : maleThemes;
  // ensure theme is valid
  if(!list.find(t=>t.id===theme)) theme=list[0].id;
  const g = document.getElementById('themeGrid');
  g.innerHTML='';
  list.forEach(t=>{
    const b=document.createElement('button');
    b.className='theme-btn'+(t.id===theme?' active':'');
    b.dataset.theme=t.id; b.textContent=t.label;
    b.onclick=()=>{ theme=t.id; document.querySelectorAll('.theme-btn').forEach(x=>x.classList.remove('active')); b.classList.add('active'); };
    g.appendChild(b);
  });
}

// Gender
document.querySelectorAll('.gender-btn').forEach(b=>{
  b.onclick=function(){
    gender=this.dataset.gender;
    document.querySelectorAll('.gender-btn').forEach(x=>x.classList.remove('active'));
    this.classList.add('active');
    renderThemes();
    const gb=document.getElementById('generateBtn');
    gb.className='generate-btn'+(gender==='male'?' male':'');
  };
});

// Ratio
document.querySelectorAll('.ratio-btn').forEach(b=>{
  b.onclick=function(){
    ratio=this.dataset.ratio;
    document.querySelectorAll('.ratio-btn').forEach(x=>x.classList.remove('active'));
    this.classList.add('active');
    document.getElementById('sizeHint').textContent=ratios[ratio].hint;
  };
});

// Photo
document.getElementById('photoInput').onchange=function(e){
  const f=e.target.files[0]; if(!f) return;
  const r=new FileReader();
  r.onload=ev=>{
    photoDataUrl=ev.target.result;
    const t=document.getElementById('thumbPreview');
    t.src=photoDataUrl; t.style.display='block';
    document.getElementById('uploadIcon').style.display='none';
    document.getElementById('uploadText').textContent='Photo selected ✓';
  };
  r.readAsDataURL(f);
};

function buildCard(){
  const name    =document.getElementById('inputName').value.trim();
  const uname   =document.getElementById('inputUsername').value.trim();
  const age     =document.getElementById('inputAge').value.trim();
  const state   =document.getElementById('inputState').value.trim();
  const footer  =document.getElementById('inputFooter').value.trim();

  const isMale=gender==='male';
  const {w,h}=ratios[ratio];
  const card=document.getElementById('cardCanvas');

  card.style.width=w+'px';
  card.style.height=h+'px';
  card.className=`theme-${theme} card-animate`;
  setTimeout(()=>card.classList.remove('card-animate'),600);

  // layout math
  const px=Math.round(w*0.065);
  const py=Math.round(h*0.048);
  const psz=Math.round(Math.min(w,h)*0.26);
  const headerH=psz+py*2;
  const tagTop=headerH+Math.round(h*0.022);
  const infoTop=tagTop+Math.round(h*0.072);
  const infoGap=Math.round(h*0.016);
  const footerBottom=Math.round(h*0.038);

  // fields to show — skip empty
  const fields=[
    {ico:'👤',key:'Name :-',    val:name},
    {ico:'@', key:'Username:-', val:uname},
    {ico:'🎂',key:'Age :-',     val:age},
    {ico:'📍',key:'State :-',   val:state},
  ].filter(f=>f.val!=='');

  let html='';

  // blobs
  const blobAW=Math.round(w*0.55), blobAH=Math.round(h*0.35);
  const blobBW=Math.round(w*0.38), blobBH=Math.round(h*0.28);
  html+=`<div class="cb cba" style="width:${blobAW}px;height:${blobAH}px;bottom:-${Math.round(blobAH*0.35)}px;left:-${Math.round(blobAW*0.25)}px;border-radius:60% 40% 50% 70%;transform:rotate(-20deg)"></div>`;
  html+=`<div class="cb cbb" style="width:${blobBW}px;height:${blobBH}px;top:-${Math.round(blobBH*0.3)}px;right:-${Math.round(blobBW*0.2)}px;border-radius:50% 60% 40% 70%;transform:rotate(15deg)"></div>`;

  if(isMale){
    html+='<div class="scanlines"></div>';
    html+='<div class="male-corner"></div>';
    html+=`<div class="spk" style="bottom:${Math.round(h*0.14)}px;left:${px+8}px;font-family:Orbitron,monospace;font-size:0.5rem;color:rgba(255,255,255,0.22);letter-spacing:0.1em">+ + + + + +</div>`;
    html+=`<div class="spk" style="top:${Math.round(h*0.52)}px;right:${px}px;font-family:Orbitron,monospace;font-size:0.5rem;color:rgba(255,255,255,0.18)">[ ]</div>`;
  } else {
    html+=`<div class="spk" style="top:${Math.round(h*0.15)}px;left:${px}px;font-size:1.2rem;color:#d4a853">✦</div>`;
    html+=`<div class="spk" style="bottom:${Math.round(h*0.12)}px;right:${px}px;font-size:0.85rem;color:#d4a853">✦</div>`;
    html+=`<div class="spk" style="top:${Math.round(h*0.42)}px;right:${px}px;font-size:0.95rem;color:#d04868;opacity:0.6">♡</div>`;
  }

  // header
  const hTxt=isMale?'HEY THERE,':`Hello,<span style="font-size:1.1rem;margin-left:3px">♡</span>`;
  const hCls=isMale?'hello-male':'hello-female';
  const hFs =isMale?Math.round(w*0.055):Math.round(w*0.1);
  const photo=photoDataUrl
    ?`<img src="${photoDataUrl}" style="width:100%;height:100%;object-fit:cover">`
    :`<span style="font-size:${Math.round(psz*0.4)}px">${isMale?'⚡':'🌸'}</span>`;

  html+=`<div style="position:absolute;top:${py}px;left:${px}px;right:${px}px;display:flex;align-items:flex-start;justify-content:space-between">
    <div><div class="${hCls}" style="font-size:${hFs}px;margin-top:6px">${hTxt}</div></div>
    <div style="position:relative">
      ${!isMale?'<div class="tape"></div>':''}
      <div class="photo-frame ${isMale?'male-frame':'female-frame'}" style="width:${psz}px;height:${psz}px">${photo}</div>
    </div>
  </div>`;

  // tag
  const tagTxt=isMale?'// NICE TO MEET YOU //':'✦ Nice to meet you ✦';
  const tagCls=isMale?'ctag male-tag':'ctag female-tag';
  html+=`<div style="position:absolute;top:${tagTop}px;left:${px}px"><div class="${tagCls}">${tagTxt}</div></div>`;

  // info list
  if(fields.length>0){
    html+=`<div style="position:absolute;top:${infoTop}px;left:${px}px;right:${px}px;display:flex;flex-direction:column;gap:${infoGap}px">`;
    fields.forEach(f=>{
      html+=`<div class="irow ${isMale?'male-row':'female-row'}">
        <div class="iico">${f.ico}</div>
        <div class="ikey">${f.key}</div>
        <div class="ival">${f.val}</div>
      </div>`;
    });
    html+='</div>';
  }

  // footer
  if(footer){
    const fCls=isMale?'cfoot male-footer':'cfoot female-footer';
    const fSym=isMale?'◆':'♡';
    html+=`<div class="${fCls}" style="bottom:${footerBottom}px">
      <div class="cftext">${footer}</div>
      <div class="fdiv">${fSym}</div>
    </div>`;
  }

  card.innerHTML=html;
}

document.getElementById('generateBtn').onclick=function(){
  buildCard();
  document.getElementById('downloadBtn').style.display='block';
};

document.getElementById('downloadBtn').onclick=async function(){
  const card=document.getElementById('cardCanvas');
  const scale=ratio==='yt'?2.286:3;
  try{
    const canvas=await html2canvas(card,{scale,useCORS:true,backgroundColor:null,logging:false});
    const a=document.createElement('a');
    a.download=`intro-card-${theme}.png`;
    a.href=canvas.toDataURL('image/png');
    a.click();
  }catch(e){
    alert('Download failed. Right-click the card preview to save manually.');
  }
};

// Init
renderThemes();
document.getElementById('sizeHint').textContent=ratios[ratio].hint;
buildCard();
</script>
</body>
</html>
