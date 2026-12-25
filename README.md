# evang
evangelical content
<!doctype html>
<html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Harvest Tracker</title>
<style>
:root{--bg:#f3f7f4;--card:#fff;--ink:#14291f;--brand:#1f6b47;--line:#c5d6cb;color-scheme:light}
@media(prefers-color-scheme:dark){:root{--bg:#0f1a15;--card:#17261f;--ink:#e6f0ea;--brand:#4fb486;--line:#2f463a;color-scheme:dark}}
body{margin:0 auto;max-width:640px;padding:16px;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,sans-serif}
section,form{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:14px;margin:12px 0}
label{display:block;margin:8px 0}input,textarea,button{font:inherit;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:8px;padding:10px;box-sizing:border-box;width:100%}
button{background:var(--brand);color:var(--bg);font-weight:600;margin-top:8px;cursor:pointer}
.row{border-top:1px solid var(--line);padding:8px 0}.row button{width:auto;padding:4px 12px}
.bar{height:10px;background:var(--brand);border-radius:4px}[hidden]{display:none}
</style></head><body>
<h1>Harvest Tracker</h1>
<p id="msg" role="status"></p>

<form id="login">
<label>Email<input id="email" type="email" required></label>
<label>Password<input id="password" type="password" minlength="6" required></label>
<button>Log in</button><button type="button" id="signup">Create account</button>
</form>

<main id="app" hidden>
<form id="report">
<input type="hidden" name="id">
<label>Date<input type="date" name="day" required></label>
<label>Location<input name="location" required></label>
<label>Team or evangelist<input name="team" required></label>
<label>Heard the gospel<input type="number" name="heard" min="0" step="1" required></label>
<label>Showed interest<input type="number" name="interested" min="0" step="1" required></label>
<label>Received Jesus as Lord and Savior<input type="number" name="received" min="0" step="1" required></label>
<label>Want follow-up<input type="number" name="followup" min="0" step="1" required></label>
<label>Notes (no names or contacts)<textarea name="notes"></textarea></label>
<button>Save report</button>
</form>

<section>
<h2>Results</h2>
<label>From<input type="date" id="from"></label><label>To<input type="date" id="to"></label>
<label>Location<input id="floc"></label><label>Team<input id="fteam"></label>
<div id="totals"></div>
<h3>Heard, by week</h3><div id="weekly"></div>
<h3>Heard, by month</h3><div id="monthly"></div>
<button id="csv">Export CSV</button>
</section>
<section><h2>Reports</h2><div id="list"></div></section>
<button id="logout">Log out</button>
</main>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<script>
// Paste your Supabase project values here (the anon key is safe to publish with the rules in schema.sql)
const URL_ = 'YOUR_SUPABASE_URL', KEY = 'YOUR_SUPABASE_ANON_KEY';
const db = supabase.createClient(URL_, KEY);
const $ = id => document.getElementById(id);
const F = $('report'), NUMS = ['heard','interested','received','followup'];
const load = (k, d) => { try { return JSON.parse(localStorage.getItem(k)) ?? d } catch { return d } };
const store = (k, v) => localStorage.setItem(k, JSON.stringify(v));
const say = t => $('msg').textContent = t;
const today = () => new Date().toLocaleDateString('en-CA');
let user = load('user', null), rows = [], syncing = false;

const queue = () => load('q:' + user, []);
function merged(server) {
  const m = new Map(server.map(r => [r.id, r]));
  queue().forEach(r => m.set(r.id, r));
  return [...m.values()].sort((a, b) => b.day.localeCompare(a.day));
}

async function sync() {
  if (!user || syncing) return;
  syncing = true;
  for (const r of queue()) {
    const { error } = await db.from('reports').upsert(r);
    if (error) { say('Saved on this device. Not synced yet: ' + error.message); break; }
    store('q:' + user, queue().filter(x => JSON.stringify(x) !== JSON.stringify(r)));
  }
  const all = [];
  for (let i = 0; ; i += 1000) {
    const { data, error } = await db.from('reports').select('*').order('id').range(i, i + 999);
    if (error) { rows = merged(load('c:' + user, [])); break; }
    all.push(...data);
    if (data.length < 1000) { store('c:' + user, all); rows = merged(all); break; }
  }
  syncing = false;
  render();
}

const filtered = () => rows.filter(r =>
  (!$('from').value || r.day >= $('from').value) &&
  (!$('to').value || r.day <= $('to').value) &&
  r.location.toLowerCase().includes($('floc').value.toLowerCase()) &&
  r.team.toLowerCase().includes($('fteam').value.toLowerCase()));

function el(tag, text, parent, cls) {
  const e = document.createElement(tag);
  e.textContent = text; if (cls) e.className = cls;
  parent.append(e); return e;
}

function chart(box, data, keyOf) {
  const g = {};
  data.forEach(r => g[keyOf(r.day)] = (g[keyOf(r.day)] || 0) + r.heard);
  const max = Math.max(1, ...Object.values(g));
  box.replaceChildren();
  Object.keys(g).sort().slice(-12).forEach(k => {
    el('div', k + ': ' + g[k], box);
    el('div', '', box, 'bar').style.width = (g[k] / max * 100) + '%';
  });
}
const weekOf = d => { const x = new Date(d + 'T00:00Z'); x.setUTCDate(x.getUTCDate() - (x.getUTCDay() + 6) % 7); return 'Week of ' + x.toISOString().slice(0, 10); };

function render() {
  const data = filtered(), t = {};
  NUMS.forEach(n => t[n] = data.reduce((s, r) => s + r[n], 0));
  const pct = n => t.heard ? Math.round(n / t.heard * 100) + '%' : '0%';
  $('totals').replaceChildren();
  [`Heard: ${t.heard}`, `Showed interest: ${t.interested} (${pct(t.interested)})`,
   `Received Jesus: ${t.received} (${pct(t.received)})`, `Want follow-up: ${t.followup}`]
    .forEach(s => el('p', s, $('totals')));
  chart($('weekly'), data, weekOf);
  chart($('monthly'), data, d => d.slice(0, 7));
  $('list').replaceChildren();
  if (!data.length) el('p', 'No reports yet. Save one above.', $('list'));
  data.slice(0, 50).forEach(r => {
    const d = el('div', '', $('list'), 'row');
    el('div', `${r.day}, ${r.location}, ${r.team}: heard ${r.heard}, received ${r.received}`, d);
    if (r.user_id === user) el('button', 'Edit', d).onclick = () => {
      ['id','day','location','team','notes',...NUMS].forEach(k => F.elements[k].value = r[k] ?? '');
      F.scrollIntoView();
    };
  });
}

function show() {
  $('login').hidden = !!user; $('app').hidden = !user;
  if (user) { F.elements.day.value = today(); rows = merged(load('c:' + user, [])); render(); sync(); }
}

F.onsubmit = e => {
  e.preventDefault();
  const r = Object.fromEntries(new FormData(F));
  NUMS.forEach(n => r[n] = Number(r[n]));
  if (NUMS.some(n => r[n] > r.heard)) return say('No number can be higher than "Heard".');
  r.id ||= crypto.randomUUID(); r.user_id = user;
  store('q:' + user, [...queue().filter(x => x.id !== r.id), r]);
  F.reset(); F.elements.id.value = ''; F.elements.day.value = today();
  say('Report saved.'); rows = merged(rows); render(); sync();
};

async function auth(method) {
  if (!$('login').reportValidity()) return;
  const { data, error } = await db.auth[method]({ email: $('email').value, password: $('password').value });
  if (error) return say(error.message);
  if (!data.session) return say('Check your email to confirm, then log in.');
  user = data.user.id; store('user', user); say(''); show();
}
$('login').onsubmit = e => { e.preventDefault(); auth('signInWithPassword'); };
$('signup').onclick = () => auth('signUp');
$('logout').onclick = async () => {
  await db.auth.signOut({ scope: 'local' });
  localStorage.removeItem('c:' + user); localStorage.removeItem('user'); location.reload();
};
['from','to','floc','fteam'].forEach(i => $(i).oninput = render);
$('csv').onclick = () => {
  const keys = ['day','location','team',...NUMS,'notes'];
  const cell = v => { let s = String(v ?? ''); if (/^[=+\-@]/.test(s)) s = "'" + s; return '"' + s.replace(/"/g, '""') + '"'; };
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([[keys, ...filtered().map(r => keys.map(k => r[k]))].map(x => x.map(cell).join(',')).join('\n')], { type: 'text/csv' }));
  a.download = 'reports.csv'; a.click();
};
addEventListener('online', sync);
if ('serviceWorker' in navigator) navigator.serviceWorker.register('sw.js');
show();
</script></body></html>
