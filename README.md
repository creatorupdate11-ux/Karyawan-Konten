<!doctype html>
<html lang="id">
<head> karyawan-konten
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Karyawan Konten v1.5.0</title>
  <style>
    :root{--bg:#0d1117;--card:#161b22;--line:#30363d;--txt:#e6edf3;--mut:#8b949e;--acc:#2f81f7;--ok:#2ea043;--warn:#d29922}
    *{box-sizing:border-box} body{margin:0;font-family:system-ui,-apple-system,sans-serif;background:var(--bg);color:var(--txt);padding:14px}
    .wrap{max-width:960px;margin:0 auto;display:grid;gap:12px}
    .card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px}
    h1,h2{margin:0 0 8px} .mut{color:var(--mut);font-size:13px}
    .row{display:flex;flex-wrap:wrap;gap:8px;align-items:center} .between{justify-content:space-between}
    button,input,select,textarea{background:#0d1117;color:var(--txt);border:1px solid var(--line);border-radius:8px;padding:9px 11px;font:inherit}
    button{cursor:pointer;background:#21262d} button.pri{background:var(--acc);border-color:var(--acc);color:#fff;font-weight:600}
    button.warn{border-color:rgba(210,153,34,.6);color:#e3b341}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:10px}
    .pill{display:inline-block;padding:3px 9px;border-radius:999px;font-size:12px;border:1px solid var(--line);background:#0d1117}
    .ok{color:#7ee787;border-color:rgba(46,160,67,.55)} .pending{color:#e3b341;border-color:rgba(210,153,34,.55)}
    textarea{width:100%;min-height:110px;font-family:ui-monospace,monospace;font-size:12px}
    .step.active{border-color:var(--acc);background:#1b283b;color:#fff}
    .box{border:1px solid var(--line);border-radius:10px;padding:10px;background:#0d1117}
  </style>
</head>
<body>
<div class="wrap">
  <div class="card">
    <div class="row between">
      <div><h1>Karyawan Konten v1.5.0</h1><div class="mut">Cross-Post Hub · Slot 05:00 WIB · Rasio 9:16</div></div>
      <span id="badge" class="pill ok">Siap</span>
    </div>
    <div class="row" style="margin-top:10px">
      <button class="step active" data-step="1">1. Ide</button>
      <button class="step" data-step="2">2. Naskah</button>
      <button class="step" data-step="3">3. Narasi</button>
      <button class="step" data-step="4">4. Adegan</button>
      <button class="step" data-step="5">5. Automation</button>
    </div>
  </div>
  <div id="panel" class="card"></div>
  <div class="card"><h2>Akun Terhubung</h2><div id="accounts" class="grid"></div></div>
  <div class="card">
    <div class="row between"><h2>Payload JSON</h2><div class="row"><button id="btnCopy" class="pri">Salin</button><button id="btnReset" class="warn">Reset Seed</button></div></div>
    <textarea id="payloadBox" readonly style="margin-top:8px"></textarea>
  </div>
</div>
<script>
const KEY='kk_v150_final';
const SEED={step:1,slot:'05:00',ratio:'9:16',title:'Fakta tersembunyi di balik desain yang sering luput',script:'Hook 3s -> Pola -> Contoh -> CTA',narration:'Kamu baru sadar hal ini setelah nonton 3 detik pertama.',scenes:3,
accounts:[
  {platform:'youtube',name:'Fakta Tersembunyi 77',slug:'@FaktaTersembunyi77',url:'https://www.youtube.com/@FaktaTersembunyi77',format:'shorts'},
  {platform:'facebook_fanpage',name:'Fanpage 61596127928283',slug:'61596127928283',url:'https://www.facebook.com/profile.php?id=61596127928283&mibextid=ZbWKwL',format:'reels'}
]};
let s=JSON.parse(localStorage.getItem(KEY)||'null')||structuredClone(SEED);
const save=()=>{localStorage.setItem(KEY,JSON.stringify(s));render();};
const esc=v=>String(v??'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/"/g,'&quot;');
function render(){
  document.querySelectorAll('.step').forEach(b=>b.classList.toggle('active',Number(b.dataset.step)===s.step));
  const p=document.getElementById('panel');
  if(s.step===1) p.innerHTML=`<h2>1. Ide</h2><div class="grid"><input id="fT" value="${esc(s.title)}"><input id="fS" value="${esc(s.slot)}"><select id="fR"><option ${s.ratio==='9:16'?'selected':''}>9:16</option><option ${s.ratio==='16:9'?'selected':''}>16:9</option></select></div>`;
  if(s.step===2) p.innerHTML=`<h2>2. Naskah</h2><textarea id="fSc">${esc(s.script)}</textarea>`;
  if(s.step===3) p.innerHTML=`<h2>3. Narasi</h2><textarea id="fN">${esc(s.narration)}</textarea>`;
  if(s.step===4) p.innerHTML=`<h2>4. Adegan</h2><input id="fC" type="number" min="1" max="120" value="${s.scenes}">`;
  if(s.step===5) p.innerHTML=`<h2>5. Automation</h2><div class="mut">Cross-post ${s.accounts.map(a=>esc(a.name)).join(' + ')} · ${esc(s.slot)} WIB · ${esc(s.ratio)}</div>`;
  if(document.getElementById('fT')) fT.oninput=e=>{s.title=e.target.value;localStorage.setItem(KEY,JSON.stringify(s));sync();};
  if(document.getElementById('fS')) fS.oninput=e=>{s.slot=e.target.value;localStorage.setItem(KEY,JSON.stringify(s));sync();};
  if(document.getElementById('fR')) fR.onchange=e=>{s.ratio=e.target.value;save();};
  if(document.getElementById('fSc')) fSc.oninput=e=>{s.script=e.target.value;localStorage.setItem(KEY,JSON.stringify(s));sync();};
  if(document.getElementById('fN')) fN.oninput=e=>{s.narration=e.target.value;localStorage.setItem(KEY,JSON.stringify(s));sync();};
  if(document.getElementById('fC')) fC.oninput=e=>{s.scenes=Number(e.target.value)||1;localStorage.setItem(KEY,JSON.stringify(s));sync();};
  document.getElementById('accounts').innerHTML=s.accounts.map(a=>`<div class="box"><b>${esc(a.name)}</b> <span class="pill ok">${a.platform}</span><div class="mut">${esc(a.slug)} · ${a.format}</div></div>`).join('');
  sync();
}
function sync(){payloadBox.value=JSON.stringify({slot_wib:s.slot,ratio:s.ratio,title:s.title,script:s.script,narration:s.narration,scenes:s.scenes,targets:s.accounts},null,2);}
document.querySelectorAll('.step').forEach(b=>b.onclick=()=>{s.step=Number(b.dataset.step);save();});
btnCopy.onclick=()=>{navigator.clipboard?.writeText(payloadBox.value);badge.textContent='Tersalin';};
btnReset.onclick=()=>{s=structuredClone(SEED);save();};
render();
</script>
</body>
</html>
