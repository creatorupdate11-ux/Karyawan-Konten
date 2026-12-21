<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Karyawan Konten v1.6.0</title>
  <style>
    :root{--bg:#0d1117;--card:#161b22;--line:#30363d;--txt:#e6edf3;--mut:#8b949e;--acc:#2f81f7;--ok:#2ea043;--warn:#d29922}
    *{box-sizing:border-box}
    body{margin:0;font-family:system-ui,-apple-system,sans-serif;background:var(--bg);color:var(--txt);padding:14px}
    .wrap{max-width:980px;margin:0 auto;display:grid;gap:12px}
    .card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px}
    h1,h2,h3{margin:0 0 8px}
    .mut{color:var(--mut);font-size:13px}
    .row{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}
    .grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    @media(max-width:760px){.grid2{grid-template-columns:1fr}}
    button,input,select,textarea{background:#0b0f14;color:var(--txt);border:1px solid var(--line);border-radius:8px;padding:9px 11px;font-size:13px;width:100%}
    textarea{min-height:110px;resize:vertical;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12px}
    button{width:auto;cursor:pointer;font-weight:600;background:#21262d}
    button.pri{background:var(--acc);border-color:var(--acc);color:#fff}
    button.ok{background:var(--ok);border-color:var(--ok);color:#fff}
    button.warn{border-color:var(--warn);color:#f2cc60}
    .pill{display:inline-block;padding:3px 9px;border-radius:999px;border:1px solid var(--line);font-size:12px;color:#7ee787}
    .step-btn.active{background:var(--acc);border-color:var(--acc);color:#fff}
    .acct{border:1px solid var(--line);border-radius:10px;padding:10px;background:#0f141b}
    .stage{display:flex;flex-direction:column;align-items:center;gap:8px}
    canvas{width:100%;max-width:300px;aspect-ratio:9/16;background:#000;border-radius:12px;border:1px solid var(--line)}
    .hidden{display:none}
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap">
        <div>
          <h1>Karyawan Konten v1.6.0</h1>
          <div class="mut">Cross-Post Hub · Slot 05:00 WIB · Rasio 9:16 · Render + TTS + Publish</div>
        </div>
        <span class="pill" id="statusBadge">Siap</span>
      </div>
      <div class="row" id="stepper">
        <button class="step-btn active" data-step="1">1. Ide</button>
        <button class="step-btn" data-step="2">2. Naskah</button>
        <button class="step-btn" data-step="3">3. Narasi (TTS)</button>
        <button class="step-btn" data-step="4">4. Adegan &amp; Render</button>
        <button class="step-btn" data-step="5">5. Automation &amp; Publish</button>
      </div>
    </div>

    <!-- Step 1 -->
    <div class="card panel" data-panel="1">
      <h2>1. Ide</h2>
      <div class="grid2">
        <div><label class="mut">Judul</label><input id="title" /></div>
        <div><label class="mut">Slot WIB</label><input id="slot_wib" /></div>
        <div><label class="mut">Rasio</label><input id="ratio" /></div>
        <div><label class="mut">Jumlah Adegan</label><input type="number" id="scenes" min="1" max="12" /></div>
      </div>
    </div>

    <!-- Step 2 -->
    <div class="card panel hidden" data-panel="2">
      <h2>2. Naskah</h2>
      <textarea id="script"></textarea>
      <div class="grid2" style="margin-top:8px">
        <div><label class="mut">YouTube Shorts Title</label><input id="yt_title" /></div>
        <div><label class="mut">YouTube Description</label><input id="yt_desc" /></div>
      </div>
      <div style="margin-top:8px"><label class="mut">Facebook Reels Caption</label><input id="fb_caption" /></div>
    </div>

    <!-- Step 3 -->
    <div class="card panel hidden" data-panel="3">
      <h2>3. Narasi &amp; Audio TTS</h2>
      <textarea id="narration"></textarea>
      <div class="grid2" style="margin-top:8px">
        <div><label class="mut">TTS API Endpoint (opsional)</label><input id="tts_endpoint" placeholder="https://.../v1/tts" /></div>
        <div><label class="mut">TTS Bearer Token (opsional)</label><input id="tts_token" type="password" placeholder="opsional" /></div>
      </div>
      <div class="row">
        <button class="pri" id="btnSpeak">Putar TTS Browser</button>
        <button id="btnStopSpeak">Stop TTS</button>
        <button class="ok" id="btnTtsApi">Generate MP3 via API</button>
        <button id="btnDlNarration">Unduh narration.txt</button>
      </div>
      <audio id="ttsAudio" controls style="width:100%;margin-top:8px;display:none"></audio>
      <div class="mut" id="ttsInfo" style="margin-top:6px">TTS browser memakai Web Speech API (id-ID).</div>
    </div>

    <!-- Step 4 -->
    <div class="card panel hidden" data-panel="4">
      <h2>4. Adegan &amp; Render JSON</h2>
      <div class="grid2">
        <div class="stage">
          <canvas id="cv" width="720" height="1280"></canvas>
          <div class="mut" id="renderStatus">Siap render 9:16</div>
          <a id="dlVideo" class="hidden" download="karyawan-konten-9x16.webm" style="color:#58a6ff;font-size:13px">Unduh video (.webm)</a>
        </div>
        <div>
          <label class="mut">Durasi per adegan (detik)</label>
          <input type="number" id="sec_per_scene" value="4" min="2" max="15" />
          <div class="row">
            <button class="pri" id="btnPreview">Preview</button>
            <button class="ok" id="btnRecord">Render &amp; Download .WEBM</button>
            <button id="btnStopRender">Stop</button>
            <button class="warn" id="btnCopyFfmpeg">Salin FFmpeg MP4</button>
          </div>
          <div class="mut" style="margin-top:10px">Catatan: Perekaman .webm di browser HP tidak selalu menyertakan audio TTS; untuk produksi final gabungkan audio di CapCut atau FFmpeg Termux.</div>
        </div>
      </div>
    </div>

    <!-- Step 5 -->
    <div class="card panel hidden" data-panel="5">
      <h2>5. Automation &amp; Publish</h2>
      <div class="mut">Cross-post Fakta Tersembunyi 77 + Fanpage 61596127928283 · 05:00 WIB · 9:16</div>
      <div class="grid2" style="margin-top:8px">
        <div class="acct"><strong>Fakta Tersembunyi 77</strong><div class="mut">@FaktaTersembunyi77 · shorts</div></div>
        <div class="acct"><strong>Fanpage 61596127928283</strong><div class="mut">61596127928283 · reels</div></div>
      </div>
      <div class="grid2" style="margin-top:10px">
        <div><label class="mut">Webhook / Automation URL (n8n/Make/API)</label><input id="webhook_url" placeholder="https://hook.eu1.make.com/..." /></div>
        <div><label class="mut">Webhook Auth Header (opsional)</label><input id="webhook_auth" type="password" placeholder="Bearer ..." /></div>
      </div>
      <div class="row">
        <button class="ok" id="btnPublish">Kirim Payload (Publish Hub)</button>
        <button id="btnCopyCaptions">Salin Caption YT + FB</button>
        <a href="https://studio.youtube.com" target="_blank" rel="noopener" style="padding:9px 11px;border:1px solid var(--line);border-radius:8px;color:#e6edf3;text-decoration:none;font-size:13px">YouTube Studio</a>
        <a href="https://business.facebook.com" target="_blank" rel="noopener" style="padding:9px 11px;border:1px solid var(--line);border-radius:8px;color:#e6edf3;text-decoration:none;font-size:13px">Meta Business</a>
      </div>
      <div class="mut" id="pubLog" style="margin-top:8px">Belum ada pengiriman webhook.</div>
    </div>

    <!-- Payload JSON selalu tersedia -->
    <div class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap">
        <h2>Payload JSON</h2>
        <div class="row" style="margin:0">
          <button class="pri" id="btnCopyJson">Salin</button>
          <button class="warn" id="btnResetSeed">Reset Seed</button>
        </div>
      </div>
      <textarea id="payloadBox" style="min-height:180px;margin-top:8px"></textarea>
    </div>
  </div>

<script>
const STORAGE_KEY = 'kk_v160_state';
const SEED = {
  slot_wib: '05:00',
  ratio: '9:16',
  title: 'Fakta tersembunyi di balik desain yang sering luput',
  script: 'Hook 0-3s -> Pola/Fakta -> Contoh nyata -> CTA komentar',
  narration: 'Mayoritas orang nggak sadar, garis kecil di tombol lift itu bukan hiasan. Desain fisik sering memprioritaskan sentuhan sebelum estetika. Tonjolan Braille dan warna kontras membantu saat gelap. Desain kecil mana yang paling sering bikin kamu sadar?',
  scenes: 4,
  yt_title: 'Fakta Desain Tersembunyi di Balik Tombol Lift',
  yt_desc: 'Detail kecil yang dibuat untuk keselamatan. #faktatersembunyi #shorts',
  fb_caption: 'Desain kecil mana yang paling sering luput? #reels #edukasi',
  targets: [
    { platform: 'youtube', handle: '@FaktaTersembunyi77', format: 'shorts' },
    { platform: 'facebook_fanpage', id: '61596127928283', url: 'https://www.facebook.com/profile.php?id=61596127928283&mibextid=ZbWKwL', format: 'reels' }
  ],
  tts_endpoint: '',
  tts_token: '',
  webhook_url: '',
  webhook_auth: ''
};

let state = loadState();
const badge = document.getElementById('statusBadge');
const payloadBox = document.getElementById('payloadBox');
const fields = ['title','slot_wib','ratio','scenes','script','yt_title','yt_desc','fb_caption','narration','tts_endpoint','tts_token','webhook_url','webhook_auth'];

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? { ...SEED, ...JSON.parse(raw) } : { ...SEED };
  } catch { return { ...SEED }; }
}
function saveState() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
}
function buildPayload() {
  const { tts_endpoint, tts_token, webhook_url, webhook_auth, ...clean } = state;
  return clean;
}
function syncUI() {
  for (const k of fields) {
    const el = document.getElementById(k);
    if (el) el.value = state[k] ?? '';
  }
  payloadBox.value = JSON.stringify(buildPayload(), null, 2);
}

fields.forEach(k => {
  const el = document.getElementById(k);
  el.addEventListener('input', () => {
    state[k] = k === 'scenes' ? Math.max(1, Number(el.value) || 1) : el.value;
    saveState();
    payloadBox.value = JSON.stringify(buildPayload(), null, 2);
  });
});

document.querySelectorAll('.step-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    const s = btn.dataset.step;
    document.querySelectorAll('.step-btn').forEach(b => b.classList.toggle('active', b.dataset.step === s));
    document.querySelectorAll('.panel').forEach(p => p.classList.toggle('hidden', p.dataset.panel !== s));
    if (s === '4') drawScene(0, 0.25);
  });
});

// JSON actions
document.getElementById('btnCopyJson').onclick = async () => {
  await navigator.clipboard?.writeText(payloadBox.value);
  badge.textContent = 'Tersalin';
};
document.getElementById('btnResetSeed').onclick = () => {
  state = { ...SEED };
  saveState();
  syncUI();
  badge.textContent = 'Reset Seed';
};

// TTS actions
document.getElementById('btnSpeak').onclick = () => {
  if (!('speechSynthesis' in window)) {
    document.getElementById('ttsInfo').textContent = 'Browser tidak mendukung Web Speech API.';
    return;
  }
  window.speechSynthesis.cancel();
  const u = new SpeechSynthesisUtterance(state.narration || state.title);
  u.lang = 'id-ID';
  window.speechSynthesis.speak(u);
  badge.textContent = 'TTS Aktif';
};
document.getElementById('btnStopSpeak').onclick = () => {
  window.speechSynthesis?.cancel();
  badge.textContent = 'Siap';
};
document.getElementById('btnTtsApi').onclick = async () => {
  const info = document.getElementById('ttsInfo');
  if (!state.tts_endpoint) {
    info.textContent = 'Isi TTS API Endpoint dulu (atau gunakan Putar TTS Browser / Unduh narration.txt).';
    return;
  }
  info.textContent = 'Mengirim narasi ke TTS API...';
  try {
    const headers = { 'Content-Type': 'application/json' };
    if (state.tts_token) headers['Authorization'] = `Bearer ${state.tts_token}`;
    const res = await fetch(state.tts_endpoint, {
      method: 'POST',
      headers,
      body: JSON.stringify({ text: state.narration, lang: 'id-ID', format: 'mp3' })
    });
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const blob = await res.blob();
    const url = URL.createObjectURL(blob);
    const audio = document.getElementById('ttsAudio');
    audio.src = url;
    audio.style.display = 'block';
    audio.play();
    info.textContent = 'Audio TTS API siap diputar.';
  } catch (e) {
    info.textContent = 'Gagal TTS API (cek CORS/token): ' + e.message;
  }
};
document.getElementById('btnDlNarration').onclick = () => {
  const blob = new Blob([state.narration || ''], { type: 'text/plain;charset=utf-8' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'narration.txt';
  a.click();
};

// Render JSON Canvas
const cv = document.getElementById('cv');
const ctx = cv.getContext('2d');
let animId = null, recorder = null, stopRender = false;

function getScenes() {
  const n = Math.max(1, Number(state.scenes) || 4);
  const parts = (state.narration || state.title).split(/(?<=[.!?])\s+/).filter(Boolean);
  return Array.from({ length: n }, (_, i) => parts[i % parts.length] || state.title);
}
function wrapText(text, x, y, maxW, lh) {
  const words = text.split(/\s+/);
  let line = '', curY = y;
  for (const w of words) {
    const test = line ? `${line} ${w}` : w;
    if (ctx.measureText(test).width > maxW && line) {
      ctx.fillText(line, x, curY);
      line = w;
      curY += lh;
    } else line = test;
  }
  if (line) ctx.fillText(line, x, curY);
}
function drawScene(idx, prog) {
  const scenes = getScenes();
  const palettes = [['#0d1117','#1f6feb'],['#111827','#059669'],['#18181b','#d97706'],['#0f172a','#7c3aed']];
  const [c1, c2] = palettes[idx % palettes.length];
  const g = ctx.createLinearGradient(0, 0, cv.width, cv.height);
  g.addColorStop(0, c1); g.addColorStop(1, c2);
  ctx.fillStyle = g; ctx.fillRect(0, 0, cv.width, cv.height);

  ctx.fillStyle = 'rgba(255,255,255,0.14)';
  ctx.fillRect(48, 120, cv.width - 96, 64);
  ctx.fillStyle = '#e6edf3'; ctx.font = '600 26px system-ui,sans-serif';
  ctx.fillText(`SCENE ${idx + 1}/${scenes.length} · ${state.slot_wib} WIB`, 72, 161);

  ctx.fillStyle = '#93c5fd'; ctx.font = '700 34px system-ui,sans-serif';
  wrapText(state.title, 64, 300, cv.width - 128, 46);

  ctx.fillStyle = '#fff'; ctx.font = '600 44px system-ui,sans-serif';
  wrapText(scenes[idx], 64, 540, cv.width - 128, 62);

  ctx.fillStyle = 'rgba(255,255,255,0.22)';
  ctx.fillRect(64, cv.height - 220, cv.width - 128, 14);
  ctx.fillStyle = '#38bdf8';
  ctx.fillRect(64, cv.height - 220, (cv.width - 128) * Math.min(1, prog), 14);
}
async function runRender(record) {
  stopRender = false;
  cancelAnimationFrame(animId);
  const scenes = getScenes();
  const sec = Math.max(2, Number(document.getElementById('sec_per_scene').value) || 4);
  const total = scenes.length * sec * 1000;
  const start = performance.now();
  const chunks = [];
  const dl = document.getElementById('dlVideo');

  if (record && cv.captureStream && typeof MediaRecorder !== 'undefined') {
    const mime = MediaRecorder.isTypeSupported('video/webm;codecs=vp9') ? 'video/webm;codecs=vp9' : 'video/webm';
    
