# Lacak-org
Lacak
// purpose : consent-based location share. Owner shares THEIR OWN device location via phone-number key.
//           NOT for tracking others without consent — see notice rendered in page.
// run     : node server.js        (open http://localhost:3000)
// deps    : none (Node built-ins + browser Geolocation API)
// note    : in-memory store, TTL 10 min. For production add auth per sharer + TLS + persistent DB.

const http = require('http');

// ─── ② constants / config ─────────────────────────────────────────────
const PORT   = process.env.PORT || 3000;
const TTL_MS = 10 * 60 * 1000;
const store  = new Map(); // phone -> { lat, lng, ts }

// ─── ③ core functions ─────────────────────────────────────────────────
function normPhone(s) {
  return String(s || '').replace(/[^\d+]/g, '');
}

function cleanup() {
  const now = Date.now();
  for (const [k, v] of store) if (now - v.ts > TTL_MS) store.delete(k);
}
setInterval(cleanup, 60_000).unref?.();

const HTML = `<!doctype html>
<html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Consent Location Share</title>
<style>
body{font:16px/1.4 system-ui,sans-serif;max-width:520px;margin:24px auto;padding:0 16px;background:#0f1216;color:#e6e9ef}
h1{font-size:20px}
.note{font-size:12px;color:#8b949e;margin:8px 0 16px}
.tabs{display:flex;gap:8px;margin:0 0 16px}
.tabs button{flex:1;padding:10px;border:0;border-radius:8px;background:#1c2128;color:#e6e9ef;cursor:pointer}
.tabs button.on{background:#2d6cdf;color:#fff}
section{display:none}
section.on{display:block}
input{width:100%;box-sizing:border-box;padding:10px;margin:6px 0;border-radius:8px;border:1px solid #30363d;background:#0d1117;color:#e6e9ef}
button.act{width:100%;padding:12px;border:0;border-radius:8px;background:#2d6cdf;color:#fff;cursor:pointer;font-weight:600}
.out{margin-top:12px;padding:12px;border-radius:8px;background:#1c2128;white-space:pre-wrap;word-break:break-word;min-height:20px}
a{color:#58a6ff}
</style></head>
<body>
<h1>Consent-Based Location Share</h1>
<p class="note">Share only YOUR OWN device location. The sharer must be the device owner and act voluntarily. Tracking another person without their consent is illegal in most jurisdictions.</p>
<div class="tabs">
  <button id="t1" class="on">Share (me)</button>
  <button id="t2">View (someone who shared)</button>
</div>
<section id="s1" class="on">
  <label>Your phone number (used as share code)</label>
  <input id="phone" placeholder="+628123456789" autocomplete="off" inputmode="tel">
  <button class="act" id="shareBtn">Share My Current Location</button>
  <div class="out" id="out1">—</div>
</section>
<section id="s2">
  <label>Phone number of the sharer</label>
  <input id="viewPhone" placeholder="+628123456789" autocomplete="off" inputmode="tel">
  <button class="act" id="viewBtn">Refresh</button>
  <div class="out" id="out2">—</div>
</section>
<script>
const t1=document.getElementById('t1'),t2=document.getElementById('t2');
const s1=document.getElementById('s1'),s2=document.getElementById('s2');
t1.onclick=()=>{t1.classList.add('on');t2.classList.remove('on');s1.classList.add('on');s2.classList.remove('on')};
t2.onclick=()=>{t2.classList.add('on');t1.classList.remove('on');s2.classList.add('on');s1.classList.remove('on')};

document.getElementById('shareBtn').onclick = () => {
  const out = document.getElementById('out1');
  const phone = document.getElementById('phone').value.trim();
  if (!phone) { out.textContent = 'phone required'; return; }
  if (!navigator.geolocation) { out.textContent = 'geolocation unavailable in this browser'; return; }
  out.textContent = 'requesting permission...';
  navigator.geolocation.getCurrentPosition(async (pos) => {
    const { latitude, longitude } = pos.coords;
    try {
      const r = await fetch('/share', {
        method: 'POST',
        headers: {'content-type':'application/json'},
        body: JSON.stringify({ phone, lat: latitude, lng: longitude })
      });
      const j = await r.json();
      out.textContent = j.error ? ('error: ' + j.error) : ('shared ' + j.phone + ' -> ' + j.lat.toFixed(6) + ',' + j.lng.toFixed(6));
    } catch (e) { out.textContent = 'net err: ' + e.message; }
  }, (err) => { out.textContent = 'permission denied: ' + err.message; }, { enableHighAccuracy:true, timeout:10000 });
};

async function loadView() {
  const out = document.getElementById('out2');
  const phone = document.getElementById('viewPhone').value.trim();
  if (!phone) { out.textContent = 'phone required'; return; }
  try {
    const r = await fetch('/view?phone=' + encodeURIComponent(phone));
    const j = await r.json();
    if (j.error) { out.textContent = j.error; return; }
    const map = 'https://www.google.com/maps?q=' + j.lat + ',' + j.lng;
    out.innerHTML = 'lat: ' + j.lat.toFixed(6) + '<br>lng: ' + j.lng.toFixed(6) +
      '<br>updated: ' + Math.round(j.ageMs/1000) + 's ago' +
      '<br><a target="_blank" rel="noopener" href="' + map + '">open in map</a>';
  } catch (e) { out.textContent = 'net err: ' + e.message; }
}
document.getElementById('viewBtn').onclick = loadView;
</script>
</body></html>`;

function sendJSON(res, code, obj) {
  res.writeHead(code, { 'content-type': 'application/json' });
  res.end(JSON.stringify(obj));
}

// ─── ④ entry point ────────────────────────────────────────────────────
const server = http.createServer((req, res) => {
  const u = new URL(req.url, 'http://x');

  if (req.method === 'GET' && u.pathname === '/') {
    res.writeHead(200, { 'content-type': 'text/html; charset=utf-8' });
    return res.end(HTML);
  }

  if (req.method === 'POST' && u.pathname === '/share') {
    let body = '';
    req.on('data', c => { body += c; if (body.length > 10_000) req.destroy(); });
    req.on('end', () => {
      try {
        const j = JSON.parse(body || '{}');
        const phone = normPhone(j.phone);
        const lat = Number(j.lat), lng = Number(j.lng);
        if (!phone || !isFinite(lat) || !isFinite(lng)) throw new Error('bad input');
        if (lat < -90 || lat > 90 || lng < -180 || lng > 180) throw new Error('coords out of range');
        store.set(phone, { lat, lng, ts: Date.now() });
        sendJSON(res, 200, { ok: true, phone, lat, lng });
      } catch (e) {
        sendJSON(res, 400, { error: e.message });
      }
    });
    return;
  }

  if (req.method === 'GET' && u.pathname === '/view') {
    const phone = normPhone(u.searchParams.get('phone'));
    if (!phone) return sendJSON(res, 400, { error: 'phone required' });
    const v = store.get(phone);
    if (!v) return sendJSON(res, 404, { error: 'not found or expired' });
    return sendJSON(res, 200, { lat: v.lat, lng: v.lng, ageMs: Date.now() - v.ts });
  }

  sendJSON(res, 404, { error: 'not found' });
});

server.listen(PORT, () => console.log('listening on http://localhost:' + PORT));
