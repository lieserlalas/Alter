# Alter
Personal productivity notebook with daily logs, mood tracking, projects and an AI voice assistant
# Altér

[index (2).html](https://github.com/user-attachments/files/36305167/index.2.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Altér</title>
<style>
/* VOICE everyday: a personal study notebook, calm and tidy
   IDEA a ruled school notebook kept in blue pen, entries marked with highlighters
   PICTURE month calendars of the days logged, with a mood dot, beside a chess Elo line
   COLOUR coffee: espresso ground, latte ink, caramel accent, muted roast tags
   TYPE Times New Roman throughout
   LAYOUT title across the top, calendars + Elo side by side, then mood, filters and the log; stacked on phones */
:root{color-scheme:dark;--bg:#000;--ink:#f1e4d3;--soft:#c2a88f;--rule:#2e231b;--margin:#d4914f;--panel:#14100d;--p:#4f6b3a;--l:#3e5a73;--n:#7a6224;--pl:#8a4f2a;--f:#7a3f52;--c:#4d4038;--m0:#8e2c35;--m1:#c9473c;--m2:#e08a3c;--m3:#d9b44a;--m4:#86b45e;--m5:#3f9a60}
*{box-sizing:border-box;min-width:0}
html,body{margin:0}
body{background:var(--bg);color:var(--ink);font:17px/1.5 "Times New Roman",Times,serif;overflow-x:clip}
.band{padding:clamp(24px,4vw,56px) max(5vw,16px)}
.wrap{max-width:1240px;margin:0 auto}
h1,h2,h3{font-family:"Times New Roman",Times,serif;font-weight:700;line-height:1.05;margin:0}
button,input,select,textarea{font:inherit;color:inherit}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<style>
.top{background-image:repeating-linear-gradient(to bottom,transparent 0 31px,var(--rule) 31px 32px);border-bottom:2px solid var(--margin)}
.head{display:flex;flex-wrap:wrap;align-items:end;justify-content:space-between;gap:12px 32px;margin-bottom:20px}
h1{font-size:clamp(36px,5vw,52px);letter-spacing:-.01em}
.stats{display:flex;flex-wrap:wrap;gap:8px 28px}
.stat b{display:block;font-size:30px;line-height:1}
.stat span{font-size:14px;color:var(--soft)}
.pics{display:grid;grid-template-columns:minmax(0,1.2fr) minmax(0,1fr);gap:20px;align-items:start}
.card{background:var(--panel);border:1px solid var(--rule);border-radius:12px;padding:16px}
.card h2{font-size:24px;margin-bottom:10px}
.months{display:flex;gap:18px;overflow-x:auto;scroll-snap-type:x mandatory;scroll-behavior:smooth;padding-bottom:8px;overscroll-behavior-x:contain}
.mon{flex:0 0 min(250px,100%);scroll-snap-align:start}
.ch{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:10px}
.ch h2{margin:0}
.nav{display:flex;gap:6px}
.nav button{min-width:44px;min-height:44px;border-radius:10px;border:1px solid var(--rule);background:var(--bg);cursor:pointer;font-size:20px;line-height:1}
.nav button:disabled{opacity:.35;cursor:default}
.mon h4{margin:0 0 6px;font-size:18px}
.grid7{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:3px}
.wd{font-size:13px;color:var(--soft);text-align:center}
.dc{position:relative;aspect-ratio:1;border-radius:5px;background:var(--rule);font-size:13px;display:flex;align-items:flex-start;justify-content:flex-start;padding:2px 4px;line-height:1;color:var(--ink)}
.dc.e{background:transparent}
.dc.l1{background:color-mix(in srgb,var(--ink) 22%,var(--panel))}
.dc.l2{background:color-mix(in srgb,var(--ink) 50%,var(--panel));color:var(--bg)}
.dc.l3{background:var(--ink);color:var(--bg)}
.dc.t{outline:2px solid var(--margin);outline-offset:1px}
.dc i{position:absolute;right:3px;bottom:3px;width:7px;height:7px;border-radius:50%;box-shadow:0 0 0 1.5px var(--panel)}
.key{display:flex;flex-wrap:wrap;gap:6px 14px;align-items:center;font-size:14px;color:var(--soft);margin-top:12px}
.key span{display:inline-flex;gap:5px;align-items:center}
.key b{width:13px;height:13px;border-radius:3px;display:inline-block}
.fig{position:relative;min-height:230px}
.fig>svg{position:absolute;inset:0;width:100%;height:100%}
svg text{font:14px "Times New Roman",Times,serif;fill:var(--soft);paint-order:stroke;stroke:var(--panel);stroke-width:4px}
@media(max-width:780px){.pics{grid-template-columns:minmax(0,1fr)}}
</style>
<section class="band top">
  <div class="wrap">
    <div class="head">
      <h1>Altér</h1>
      <div class="stats" id="stats"></div>
    </div>
    <div class="pics">
      <div class="card"><div class="ch"><h2>Days I logged</h2><div class="nav"><button type="button" id="prevM" aria-label="Previous month">&lsaquo;</button><button type="button" id="nextM" aria-label="Next month">&rsaquo;</button></div></div><div class="months" id="cal" tabindex="0" aria-label="Monthly calendars of logged days, scroll sideways"></div>
        <div class="key"><span><b style="background:var(--rule)"></b>None</span><span><b style="background:color-mix(in srgb,var(--ink) 22%,var(--panel))"></b>1-2</span><span><b style="background:color-mix(in srgb,var(--ink) 50%,var(--panel))"></b>3-5</span><span><b style="background:var(--ink)"></b>6+ entries</span><span>Dot = how I felt</span></div>
      </div>
      <div class="card"><h2 id="eloT">Chess Elo</h2><div class="fig"><svg id="elo" role="img" aria-label="Chess Elo over time"></svg></div></div>
    </div>
  </div>
</section>

<style>
.jv{display:grid;grid-template-columns:minmax(0,1.5fr) minmax(0,1fr);gap:20px;align-items:start}
.jvbox{background:var(--panel);border:1px solid var(--rule);border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:12px}
.jvhead{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
.jvhead h2{font-size:28px}
.jvhead small{display:block;font-size:14px;color:var(--soft);font-weight:400;margin-top:4px}
.talk{height:300px;overflow-y:auto;display:flex;flex-direction:column;gap:10px;padding:4px 2px}
.bub{max-width:85%;padding:9px 13px;border-radius:14px;line-height:1.4;white-space:pre-wrap;overflow-wrap:anywhere}
.bub.me{align-self:flex-end;background:#6f4a2f;color:#fff;border-bottom-right-radius:4px}
.bub.jv{align-self:flex-start;background:var(--bg);border:1px solid var(--rule);border-bottom-left-radius:4px}
.bub.act{align-self:flex-start;font-size:14px;color:var(--soft);background:none;padding:0 4px}
.ask{display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:8px;align-items:center}
.ask input{min-height:48px;padding:8px 14px;border:1px solid var(--rule);border-radius:12px;background:var(--bg);font-size:17px}
.mic{width:56px;height:56px;border-radius:50%;border:0;background:var(--margin);color:#1e140e;cursor:pointer;display:grid;place-items:center}
.mic[aria-pressed=true]{background:#e8574d;color:#fff;box-shadow:0 0 0 6px color-mix(in srgb,#e8574d 30%,transparent)}
.mic svg{width:24px;height:24px}
.qs{display:flex;flex-wrap:wrap;gap:8px}
.spk{min-height:40px;padding:6px 12px;border-radius:999px;border:1px solid var(--rule);background:var(--bg);cursor:pointer;font-size:15px}
.up h3{font-size:22px;margin-bottom:8px}
#evs{max-height:300px;overflow-y:auto;overscroll-behavior:contain;padding-right:6px;scrollbar-width:thin;scrollbar-color:var(--margin) transparent}
.ev{display:grid;grid-template-columns:auto minmax(0,1fr);gap:4px 12px;padding:7px 0;border-top:1px solid var(--rule)}
.ev b{white-space:nowrap;color:var(--margin)}
.ev span small{display:block;color:var(--soft);font-size:14px}
.rv{grid-column:1/-1}
.rvtext{white-space:pre-wrap;line-height:1.55;margin:0;max-width:75ch}
.rvbar{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.rvbar select{min-height:44px;padding:6px 10px;border:1px solid var(--rule);border-radius:10px;background:var(--bg);font-size:16px}
.rvbar .btn:disabled{opacity:.5;cursor:default}
@media(max-width:780px){.jv{grid-template-columns:minmax(0,1fr)}.talk{height:260px}}
</style>
<section class="band" id="jarvisBand" hidden style="border-bottom:1px solid var(--rule)">
  <div class="wrap jv">
    <div class="jvbox">
      <div class="jvhead"><h2>Talk to Altér<small>Press the space bar or the mic to talk, or type. I can log things, set your mood, check what's coming up and quiz you.</small></h2>
        <span style="display:flex;gap:8px;flex-wrap:wrap"><button type="button" class="spk" id="spk" aria-pressed="true">Voice on</button></span></div>
      <div class="talk" id="talk" aria-live="polite"></div>
      <div class="qs" id="qs"></div>
      <form class="ask" id="askF">
        <button type="button" class="mic" id="mic" aria-pressed="false" aria-label="Talk to Altér"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 15a3 3 0 0 0 3-3V6a3 3 0 0 0-6 0v6a3 3 0 0 0 3 3zm5-3a5 5 0 0 1-10 0H5a7 7 0 0 0 6 6.9V21h2v-2.1A7 7 0 0 0 19 12h-2z"/></svg></button>
        <input id="askI" autocomplete="off" placeholder="Ask Altér something..." aria-label="Message to Altér">
        <button class="btn" type="submit">Send</button>
      </form>
    </div>
    <div class="jvbox up"><h3>Coming up</h3><div id="evs"><p class="msg">Nothing scheduled yet.</p></div></div>
    <div class="jvbox up rv" id="rvBox"><div class="jvhead"><h3 style="margin:0">Weekly review</h3><span class="rvbar"><select id="rvSel" aria-label="Pick a week" hidden></select><button class="btn" type="button" id="rvGo">Write this week's review</button></span></div><p id="rvText" class="rvtext msg">Loading reviews...</p></div>
  </div>
</section>

<style>
.pj{display:flex;flex-direction:column;gap:14px}
.pjhead{display:flex;align-items:baseline;justify-content:space-between;gap:10px;flex-wrap:wrap}
.pjhead h2{font-size:28px}
.pjtabs{display:flex;gap:8px;flex-wrap:wrap}
.pjtab{min-height:44px;padding:6px 16px;border-radius:999px;border:1px solid var(--rule);background:var(--panel);cursor:pointer;font-size:17px}
.pjtab[aria-selected=true]{background:var(--margin);color:#000;border-color:var(--margin);font-weight:700}
.pjnew{display:flex;gap:8px;flex-wrap:wrap}
.pjnew input,.pjbox input,.pjbox textarea{min-height:44px;padding:8px 12px;border:1px solid var(--rule);border-radius:10px;background:var(--bg);font-size:17px}
.pjbody{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:18px}
.pjbox{background:var(--panel);border:1px solid var(--rule);border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:10px}
.pjbox h3{font-size:21px;display:flex;justify-content:space-between;align-items:baseline;gap:8px}
.pjbox h3 small{font-size:14px;color:var(--soft);font-weight:400}
.pjdesc{width:100%;resize:vertical;min-height:70px}
.pjitems{list-style:none;display:flex;flex-direction:column;gap:2px;max-height:340px;overflow-y:auto}
.pjitems li{display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:10px;align-items:start;padding:7px 0;border-top:1px solid var(--rule)}
.pjitems li b{color:var(--margin);font-weight:400;white-space:nowrap;font-size:15px;padding-top:2px}
.pjitems li span{white-space:pre-wrap;overflow-wrap:anywhere}
.pjadd{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:8px}
.pjfull{grid-column:1/-1}
.pjx{background:none;border:0;color:var(--soft);cursor:pointer;font-size:20px;min-width:32px;min-height:32px}
.pjdel{align-self:flex-start;background:none;border:1px solid var(--rule);color:var(--soft);border-radius:8px;padding:6px 12px;cursor:pointer}
@media(max-width:780px){.pjbody{grid-template-columns:minmax(0,1fr)}}
</style>
<section class="band" id="pjBand" style="border-bottom:1px solid var(--rule)">
  <div class="wrap pj">
    <div class="pjhead"><h2>Projects</h2>
      <form class="pjnew" id="pjNewF" hidden><input id="pjNewI" placeholder="New project name" aria-label="New project name" maxlength="60"><button class="btn" type="submit">Add project</button></form></div>
    <div class="pjtabs" id="pjTabs" role="tablist"></div>
    <div id="pjView"><p class="msg">Loading projects...</p></div>
  </div>
</section>

<style>
.mood{display:flex;flex-wrap:wrap;align-items:center;gap:10px 16px;margin-bottom:18px;padding:14px 16px;border:1px solid var(--rule);border-radius:12px;background:var(--panel)}
.mood h2{font-size:22px}
.scale{display:flex;flex-wrap:wrap;gap:6px}
.mb{min-height:44px;min-width:44px;padding:4px 10px;border-radius:10px;border:1px solid var(--rule);background:var(--bg);cursor:pointer;display:flex;flex-direction:column;align-items:center;line-height:1.1}
.mb b{font-size:19px}.mb small{font-size:13px;color:var(--soft)}
.mb[aria-pressed=true]{border-color:transparent;color:#fff}.mb[aria-pressed=true] small{color:#fff}
.tools{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-bottom:18px}
.tools input[type=search]{flex:1 1 220px;min-height:44px;padding:8px 14px;border:1px solid var(--rule);border-radius:10px;background:var(--bg);font-size:17px}
.chip{min-height:40px;padding:6px 12px;border-radius:999px;border:1px solid var(--rule);background:var(--bg);cursor:pointer;font-size:15px}
.chip[aria-pressed=true]{border-color:var(--ink);box-shadow:inset 0 0 0 1px var(--ink)}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:2px solid var(--margin);outline-offset:2px}
.add{display:grid;grid-template-columns:auto auto minmax(0,1fr) auto;gap:10px;align-items:start;margin-bottom:18px;padding:14px;border:1px dashed var(--rule);border-radius:12px}
.add input,.add select,.add textarea{min-height:44px;padding:8px 12px;border:1px solid var(--rule);border-radius:10px;background:var(--bg);font-size:17px}
.add textarea{resize:vertical}
.btn{min-height:44px;padding:8px 18px;border-radius:10px;border:0;background:var(--ink);color:var(--bg);font-weight:700;cursor:pointer}
.msg{font-size:15px;color:var(--soft);margin:0 0 12px}
.day{display:grid;grid-template-columns:130px minmax(0,1fr);gap:4px 20px;padding:14px 0;border-top:1px solid var(--rule)}
.day h3{font-size:23px;color:var(--soft);align-self:start}
.day h3 .dl{display:inline-block;background:#6f4a2f;color:#fff;padding:4px 10px 5px;border-radius:6px}
.day h3 small{display:block;font-size:14px;font-weight:400;color:var(--soft);margin-top:5px}
.felt{display:inline-flex;align-items:center;gap:6px;font-size:14px;font-weight:400;color:var(--soft);margin-top:6px}
.felt i{width:10px;height:10px;border-radius:50%;display:inline-block}
.grp{display:grid;grid-template-columns:100px minmax(0,1fr);gap:10px;align-items:start;padding:6px 0}
.grp+.grp{border-top:1px dashed var(--rule)}
.grp ul{margin:0;padding:0;list-style:none}
.grp li{display:grid;grid-template-columns:12px minmax(0,1fr) auto;gap:6px;align-items:start;padding:2px 0}
.grp li::before{content:"•";color:var(--soft)}
.tag{font-size:14px;font-weight:700;padding:2px 8px;border-radius:4px;text-align:center;white-space:nowrap;color:var(--ink)}
.t-Productive{background:var(--p)}.t-Learned{background:var(--l)}.t-Note{background:var(--n)}.t-Plan{background:var(--pl)}.t-Fun{background:var(--f)}.t-Chess{background:var(--c)}
.del{border:0;background:none;color:var(--soft);cursor:pointer;min-width:32px;min-height:32px;border-radius:6px;font-size:18px}
.del:hover{color:var(--margin)}
mark{background:var(--n);color:inherit}
.more{display:block;margin:20px auto 0}
@media(max-width:640px){.add{grid-template-columns:1fr 1fr}.add textarea,.add .btn{grid-column:1/-1}.day{grid-template-columns:minmax(0,1fr)}.grp{grid-template-columns:minmax(0,1fr)}.grp .tag{justify-self:start}}
</style>
<section class="band">
  <div class="wrap">
    <form class="add" id="add" hidden>
      <input type="date" id="fDate" aria-label="Date">
      <select id="fType" aria-label="Type"><option>Productive</option><option>Learned</option><option>Note</option><option>Plan</option><option>Fun</option><option>Chess</option></select>
      <textarea id="fText" rows="1" placeholder="What did you do or learn?" aria-label="Entry"></textarea>
      <button class="btn" type="submit">Add</button>
    </form>
    <div class="mood" id="moodBox" hidden>
      <h2 id="moodT">How did today feel?</h2>
      <div class="scale" id="scale"></div>
    </div>
    <div class="tools">
      <input type="search" id="q" placeholder="Search the log, e.g. Elo, essay" aria-label="Search">
      <div id="chips" style="display:flex;flex-wrap:wrap;gap:8px"></div>
    </div>
    <p class="msg" id="msg">Opening your notebook...</p>
    <div id="list"></div>
    <button class="chip more" id="more" hidden>Show older days</button>
  </div>
</section>

<script>
{
const TYPES=['Productive','Learned','Note','Plan','Fun','Chess'];
const MOODS=['Worst ever','Bad','Kinda bad','Okay','Good','Amazing'];
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let days=[],filter=new Set(),query='',shown=14,canWrite=false,dbRef=null;
const pd=s=>{const[y,m,d]=s.split('-').map(Number);return new Date(y,m-1,d)};
const iso=d=>`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
const fmt=s=>pd(s).toLocaleDateString(undefined,{month:'short',day:'numeric'});
const wk=s=>pd(s).toLocaleDateString(undefined,{weekday:'long'});
const okDate=s=>/^\d{4}-\d{2}-\d{2}$/.test(String(s||''));
const validMood=v=>Number.isInteger(v)&&v>=0&&v<=5;

$('chips').innerHTML=TYPES.map(t=>`<button class="chip" type="button" data-t="${t}" aria-pressed="false"><span class="tag t-${t}" style="padding:0 6px">${t}</span></button>`).join('');
$('chips').addEventListener('click',e=>{const b=e.target.closest('[data-t]');if(!b)return;const t=b.dataset.t;filter.has(t)?filter.delete(t):filter.add(t);b.setAttribute('aria-pressed',filter.has(t));shown=14;renderList()});
$('q').addEventListener('input',e=>{query=e.target.value.trim().toLowerCase();shown=14;renderList()});
$('more').addEventListener('click',()=>{shown+=14;renderList()});
$('fDate').value=iso(new Date());
$('fDate').addEventListener('change',renderMood);

function elo(){
  const pts=[];
  for(const d of days){let best=null;for(const e of d.entries){const re=/(?:elo[^0-9]{0,25}(\d{3})|(\d{3})\s*elo)/gi;let m;while(m=re.exec(e.text)){const v=+(m[1]||m[2]);if(v>=250&&v<=1500)best=v}}if(best)pts.push({d:d.date,v:best})}
  return pts.sort((a,b)=>a.d<b.d?-1:1);
}
function drawElo(){
  const s=$('elo'),W=s.clientWidth,H=s.clientHeight,pts=elo();
  if(!W||!H)return;
  if(pts.length<2){s.innerHTML=`<text x="0" y="20">Elo entries will draw here.</text>`;return}
  const L=40,R=W<520?40:56,T=18,B=28,x0=pd(pts[0].d),x1=pd(pts[pts.length-1].d),span=Math.max(1,x1-x0);
  const vs=pts.map(p=>p.v),lo=Math.floor((Math.min(...vs)-20)/50)*50,hi=Math.ceil((Math.max(...vs)+20)/50)*50;
  const X=d=>L+(pd(d)-x0)/span*(W-L-R),Y=v=>T+(hi-v)/(hi-lo)*(H-T-B);
  let g='';for(let v=lo;v<=hi;v+=50){g+=`<line x1="${L}" x2="${W-R}" y1="${Y(v)}" y2="${Y(v)}" stroke="var(--rule)"/><text x="${L-6}" y="${Y(v)+4}" text-anchor="end">${v}</text>`}
  const line=pts.map((p,i)=>`${i?'L':'M'}${X(p.d).toFixed(1)},${Y(p.v).toFixed(1)}`).join('');
  const area=line+`L${X(pts[pts.length-1].d)},${H-B}L${L},${H-B}Z`;
  const top=pts.reduce((a,b)=>b.v>a.v?b:a),last=pts[pts.length-1];
  s.innerHTML=g+`<path d="${area}" fill="color-mix(in srgb,var(--margin) 30%,transparent)"/><path d="${line}" fill="none" stroke="var(--ink)" stroke-width="2.5" stroke-linejoin="round"/>`+
    `<circle cx="${X(top.d)}" cy="${Y(top.v)}" r="5" fill="var(--margin)"/><text x="${X(top.d)}" y="${Y(top.v)-10}" text-anchor="middle">best ${top.v}</text>`+
    `<circle cx="${X(last.d)}" cy="${Y(last.v)}" r="4" fill="var(--ink)"/><text x="${Math.min(X(last.d)+6,W-4)}" y="${Y(last.v)+18}" text-anchor="end">now ${last.v}</text>`+
    `<text x="${L}" y="${H-8}">${esc(fmt(pts[0].d))}</text><text x="${W-R}" y="${H-8}" text-anchor="end">${esc(fmt(last.d))}</text>`;
  $('eloT').textContent=`Chess Elo: best ${top.v}, now ${last.v}`;
}
const eloObs=new ResizeObserver(drawElo);eloObs.observe($('elo'));

function renderTop(){
  const n=days.reduce((a,d)=>a+d.entries.length,0),learned=days.reduce((a,d)=>a+d.entries.filter(e=>e.type==='Learned').length,0);
  const set=new Set(days.filter(d=>d.entries.length).map(d=>d.date));let streak=0,c=new Date();if(!set.has(iso(c)))c.setDate(c.getDate()-1);while(set.has(iso(c))){streak++;c.setDate(c.getDate()-1)}
  const wkAgo=new Date();wkAgo.setDate(wkAgo.getDate()-6);const recent=days.filter(d=>validMood(d.mood)&&pd(d.date)>=new Date(wkAgo.getFullYear(),wkAgo.getMonth(),wkAgo.getDate()));
  const avg=recent.length?(recent.reduce((a,d)=>a+d.mood,0)/recent.length).toFixed(1):'–';
  $('stats').innerHTML=[[set.size,'days logged'],[n,'entries'],[learned,'things learned'],[streak,'day streak'],[avg,'mood this week (0-5)']].map(([v,l])=>`<div class="stat"><b>${v}</b><span>${l}</span></div>`).join('');
  if(!days.length){$('cal').innerHTML='';drawElo();return}
  const by=Object.fromEntries(days.map(d=>[d.date,d])),first=pd(days[days.length-1].date),now=new Date(),today=iso(now);
  let html='';
  for(let m=new Date(first.getFullYear(),first.getMonth(),1);m<=now;m=new Date(m.getFullYear(),m.getMonth()+1,1)){
    const name=m.toLocaleDateString(undefined,{month:'long',year:'numeric'}),dim=new Date(m.getFullYear(),m.getMonth()+1,0).getDate();
    let cells='SMTWTFS'.split('').map(x=>`<span class="wd">${x}</span>`).join('')+'<span class="dc e"></span>'.repeat(m.getDay());
    for(let d=1;d<=dim;d++){const k=iso(new Date(m.getFullYear(),m.getMonth(),d)),day=by[k],v=day?day.entries.length:0,lv=v===0?'':v<3?'l1':v<6?'l2':'l3';
      const mood=day&&validMood(day.mood)?`<i style="background:var(--m${day.mood})"></i>`:'';
      cells+=`<span class="dc ${lv} ${k===today?'t':''}" title="${esc(fmt(k))}: ${v} entries${day&&validMood(day.mood)?', felt '+esc(MOODS[day.mood]):''}">${d}${mood}</span>`}
    html+=`<div class="mon"><h4>${esc(name)}</h4><div class="grid7">${cells}</div></div>`;
  }
  const cal=$('cal'),keep=cal.scrollLeft;
  cal.innerHTML=html;
  if(!calReady){calReady=true;cal.style.scrollBehavior='auto';cal.scrollLeft=cal.scrollWidth;cal.style.scrollBehavior=''}else cal.scrollLeft=keep;
  navState();
  drawElo();
}
let calReady=false;
function monthStep(){const m=$('cal').querySelector('.mon');return m?m.getBoundingClientRect().width+18:260}
function navState(){const c=$('cal');$('prevM').disabled=c.scrollLeft<=2;$('nextM').disabled=c.scrollLeft+c.clientWidth>=c.scrollWidth-2}
$('prevM').addEventListener('click',()=>$('cal').scrollBy({left:-monthStep()}));
$('nextM').addEventListener('click',()=>$('cal').scrollBy({left:monthStep()}));
$('cal').addEventListener('scroll',navState,{passive:true});
$('cal').addEventListener('keydown',e=>{if(e.key==='ArrowLeft'){e.preventDefault();$('cal').scrollBy({left:-monthStep()})}if(e.key==='ArrowRight'){e.preventDefault();$('cal').scrollBy({left:monthStep()})}});
function renderMood(){
  const date=$('fDate').value||iso(new Date()),day=days.find(d=>d.date===date),cur=day&&validMood(day.mood)?day.mood:null;
  $('moodT').textContent=date===iso(new Date())?'How did today feel?':`How did ${fmt(date)} feel?`;
  $('scale').innerHTML=[5,4,3,2,1,0].map(v=>`<button type="button" class="mb" data-m="${v}" aria-pressed="${cur===v}" style="${cur===v?`background:var(--m${v})`:''}"><b>${v}</b><small>${MOODS[v]}</small></button>`).join('');
}
$('scale').addEventListener('click',async e=>{const b=e.target.closest('[data-m]');if(!b||!dbRef)return;const date=$('fDate').value||iso(new Date()),v=+b.dataset.m;
  b.disabled=true;
  try{const ref=dbRef.doc(date),snap=await ref.get();if(snap.exists)await ref.update({mood:v});else await ref.set({date,entries:[],mood:v})}
  catch(err){$('msg').textContent='Could not save your mood.'}
  b.disabled=false});
function hl(t){const s=esc(t);if(!query)return s;const q=esc(query).replace(/[.*+?^${}()|[\]\\]/g,'\\$&');return s.replace(new RegExp(q,'gi'),m=>`<mark>${m}</mark>`)}
function groups(es){const m=new Map();for(const e of es){const t=TYPES.includes(e.type)?e.type:'Note';if(!m.has(t))m.set(t,[]);m.get(t).push(e)}return TYPES.filter(t=>m.has(t)).map(t=>[t,m.get(t)])}
function renderList(){
  const out=[];let total=0;
  for(const d of days){const es=d.entries.map((e,i)=>({...e,i})).filter(e=>(!filter.size||filter.has(e.type))&&(!query||e.text.toLowerCase().includes(query)));
    const keep=es.length||(!filter.size&&!query&&validMood(d.mood));if(keep){total++;if(out.length<shown)out.push({d,es})}}
  $('list').innerHTML=out.map(({d,es})=>`<article class="day"><h3><span class="dl">${esc(fmt(d.date))}</span><small>${esc(wk(d.date))}</small>${validMood(d.mood)?`<span class="felt"><i style="background:var(--m${d.mood})"></i>Felt ${d.mood}: ${esc(MOODS[d.mood])}</span>`:''}</h3><div>${groups(es).map(([t,list])=>`<div class="grp"><span class="tag t-${t}">${esc(t)}</span><ul>${list.map(e=>`<li><span>${hl(e.text)}</span>${canWrite?`<button class="del" type="button" aria-label="Delete entry" data-d="${esc(d.date)}" data-i="${e.i}">&times;</button>`:''}</li>`).join('')}</ul></div>`).join('')}</div></article>`).join('');
  $('more').hidden=total<=shown;
  $('msg').textContent=days.length?(total?'':'Nothing matches that search.'):$('msg').textContent;
}
$('list').addEventListener('click',async e=>{const b=e.target.closest('.del');if(!b||!dbRef)return;const day=days.find(x=>x.date===b.dataset.d);if(!day)return;
  const entries=day.entries.filter((_,i)=>i!==+b.dataset.i);b.disabled=true;
  try{(entries.length||validMood(day.mood))?await dbRef.doc(day.date).update({entries}):await dbRef.doc(day.date).delete()}catch(err){$('msg').textContent='Could not delete that entry.';b.disabled=false}});
$('add').addEventListener('submit',async e=>{e.preventDefault();if(!dbRef)return;const date=$('fDate').value,text=$('fText').value.trim(),type=$('fType').value;if(!date||!text)return;
  const btn=e.target.querySelector('.btn');btn.disabled=true;
  try{const ref=dbRef.doc(date),snap=await ref.get();if(snap.exists){const entries=[...(snap.data().entries||[])];entries.push({type,text});await ref.update({entries})}else await ref.set({date,entries:[{type,text}]});$('fText').value=''}
  catch(err){$('msg').textContent=err&&err.code==='quota_exceeded'?'The log is full.':'Could not save that entry.'}
  btn.disabled=false});

/* ---------- Projects ---------- */
let projects=[],pjSel=null,pjCol=null;
const slugify=s=>String(s).toLowerCase().normalize('NFD').replace(/[̀-ͯ]/g,'').replace(/[^a-z0-9]+/g,'-').replace(/^-|-$/g,'').slice(0,40)||'project';
const findProject=n=>{const k=slugify(n);return projects.find(p=>p.id===k)||projects.find(p=>slugify(p.name).includes(k)||k.includes(slugify(p.name)))};
async function pjPush(p,field,text){const arr=[...(p[field]||[]),{date:iso(new Date()),text:String(text).slice(0,1500)}];await pjCol.doc(p.id).update({[field]:arr,updated:Date.now()})}
async function pjCreate(name,desc=''){const id=slugify(name);if(projects.some(p=>p.id===id))return projects.find(p=>p.id===id);await pjCol.doc(id).set({name:String(name).slice(0,60),desc,done:[],ideas:[],updated:Date.now()});return{id,name,done:[],ideas:[]}}
function renderProjects(){
  if(!projects.length){$('pjTabs').innerHTML='';$('pjView').innerHTML='<p class="msg">No projects yet.</p>';return}
  if(!pjSel||!projects.some(p=>p.id===pjSel))pjSel=projects[0].id;
  $('pjTabs').innerHTML=projects.map(p=>`<button type="button" role="tab" class="pjtab" data-p="${esc(p.id)}" aria-selected="${p.id===pjSel}">${esc(p.name)}</button>`).join('');
  const p=projects.find(x=>x.id===pjSel);
  const list=(arr,field)=>arr.length?`<ul class="pjitems">${arr.map((e,i)=>({e,i})).reverse().map(({e,i})=>`<li><b>${esc(fmt(e.date))}</b><span>${esc(e.text)}</span>${canWrite?`<button class="pjx" type="button" aria-label="Delete" data-f="${field}" data-i="${i}">&times;</button>`:'<i></i>'}</li>`).join('')}</ul>`:`<p class="msg">${field==='done'?'Nothing logged yet.':'No ideas yet.'}</p>`;
  $('pjView').innerHTML=`<div class="pjbody">
    <div class="pjbox pjfull"><h3>About ${esc(p.name)}</h3>${canWrite?`<textarea class="pjdesc" id="pjDesc" aria-label="Project description" placeholder="What is this project?">${esc(p.desc||'')}</textarea>`:`<p>${esc(p.desc||'')}</p>`}</div>
    <div class="pjbox"><h3>What's been done<small>${p.done.length}</small></h3>${canWrite?`<form class="pjadd" data-f="done"><input placeholder="Add progress" aria-label="Add progress"><button class="btn" type="submit">Add</button></form>`:''}${list(p.done,'done')}</div>
    <div class="pjbox"><h3>Ideas and plans<small>${p.ideas.length}</small></h3>${canWrite?`<form class="pjadd" data-f="ideas"><textarea rows="1" placeholder="Add an idea or plan" aria-label="Add idea"></textarea><button class="btn" type="submit">Add</button></form>`:''}${list(p.ideas,'ideas')}</div>
  </div>${canWrite?`<p style="margin-top:12px"><button type="button" class="pjdel" id="pjDel">Delete ${esc(p.name)}</button></p>`:''}`;
}
$('pjTabs').addEventListener('click',e=>{const b=e.target.closest('[data-p]');if(b){pjSel=b.dataset.p;renderProjects()}});
$('pjView').addEventListener('submit',async e=>{e.preventDefault();const f=e.target.closest('.pjadd');if(!f)return;const el=f.querySelector('input,textarea'),v=el.value.trim();if(!v)return;const p=projects.find(x=>x.id===pjSel);el.value='';try{await pjPush(p,f.dataset.f,v)}catch(_){el.value=v}});
$('pjView').addEventListener('keydown',e=>{if(e.key==='Enter'&&!e.shiftKey&&e.target.matches('.pjadd textarea')){e.preventDefault();e.target.form.requestSubmit()}});
$('pjView').addEventListener('click',async e=>{
  const x=e.target.closest('.pjx');const p=projects.find(q=>q.id===pjSel);
  if(x){const arr=[...p[x.dataset.f]];arr.splice(+x.dataset.i,1);await pjCol.doc(p.id).update({[x.dataset.f]:arr,updated:Date.now()}).catch(()=>{});return}
  if(e.target.id==='pjDel'){if(e.target.dataset.sure){await pjCol.doc(p.id).delete().catch(()=>{});pjSel=null}else{e.target.dataset.sure='1';e.target.textContent='Click again to delete '+p.name}}
});
$('pjView').addEventListener('focusout',async e=>{if(e.target.id!=='pjDesc')return;const p=projects.find(q=>q.id===pjSel);const v=e.target.value.trim();if(v!==(p.desc||''))await pjCol.doc(p.id).update({desc:v.slice(0,1500),updated:Date.now()}).catch(()=>{})});
$('pjNewF').addEventListener('submit',async e=>{e.preventDefault();const v=$('pjNewI').value.trim();if(!v)return;$('pjNewI').value='';const p=await pjCreate(v).catch(()=>null);if(p){pjSel=p.id;renderProjects()}});
function initProjects(db){
  pjCol=db.collection('projects');$('pjNewF').hidden=!canWrite;
  pjCol.onSnapshot(snap=>{projects=snap.docs.map(d=>{const v=d.data()||{};return{id:d.id,name:String(v.name||d.id),desc:String(v.desc||''),done:Array.isArray(v.done)?v.done.filter(x=>x&&x.text).map(x=>({date:okDate(x.date)?x.date:iso(new Date()),text:String(x.text)})):[],ideas:Array.isArray(v.ideas)?v.ideas.filter(x=>x&&x.text).map(x=>({date:okDate(x.date)?x.date:iso(new Date()),text:String(x.text)})):[],order:+v.order||99,updated:+v.updated||0}}).sort((a,b)=>a.order-b.order||a.name.localeCompare(b.name));renderProjects()},()=>{$('pjView').innerHTML='<p class="msg">Could not load projects.</p>'});
}
/* ---------- Assistant ---------- */
let events=[],schedRef=null,sampleFn=null,ttsNS=null,dict=null,voiceOn=true,hist=[],busy=false,heard='';
const talk=$('talk');
function bubble(cls,text){const b=document.createElement('div');b.className='bub '+cls;b.textContent=text;talk.appendChild(b);talk.scrollTop=talk.scrollHeight;return b}
function renderEvents(){
  const t=iso(new Date()),up=events.filter(e=>e.date>=t||e.date==='TBD').sort((a,b)=>a.date===b.date?0:a.date==='TBD'?1:b.date==='TBD'?-1:a.date<b.date?-1:1);
  $('evs').innerHTML=up.length?up.map(e=>{const dd=e.date==='TBD'?'TBD':fmt(e.date);const n=e.date==='TBD'?'':Math.round((pd(e.date)-pd(t))/864e5);const when=n===''?'Date to be announced':n===0?'Today':n===1?'Tomorrow':`In ${n} days`;return `<div class="ev"><b>${esc(dd)}</b><span>${esc(e.title)}<small>${when}</small></span></div>`}).join(''):'<p class="msg">Nothing scheduled yet.</p>';
  renderQs();
}
function renderQs(){
  const t=iso(new Date()),next=events.filter(e=>okDate(e.date)&&e.date>=t).sort((a,b)=>a.date<b.date?-1:1)[0],qs=[];
  if(next){const n=Math.round((pd(next.date)-pd(t))/864e5),when=n===0?'today':n===1?'tomorrow':`in ${n} days`;
    qs.push(/exam|test|final|quiz|midterm|\bap\b|\bsat\b/i.test(next.title)?`Quiz me for ${next.title} (${when})`:`Help me plan for ${next.title} (${when})`)}
  qs.push("What's coming up this week?","Undo the last thing I logged");
  $('qs').innerHTML=qs.map(q=>`<button type="button" class="spk" data-q="${esc(q)}">${esc(q)}</button>`).join('')+'<button type="button" class="spk" data-act="review">Weekly review</button>';
}
renderQs();
$('qs').addEventListener('click',e=>{if(e.target.closest('[data-act=review]')){rvPick=iso(monday(new Date()));writeReview(true,rvPick);$('rvBox').scrollIntoView({behavior:'smooth',block:'nearest'});return}const b=e.target.closest('[data-q]');if(b)send(b.dataset.q)});
$('spk').addEventListener('click',()=>{voiceOn=!voiceOn;$('spk').setAttribute('aria-pressed',voiceOn);$('spk').textContent=voiceOn?'Voice on':'Voice off';if(!voiceOn&&ttsNS)try{ttsNS.stop()}catch(_){}});
function vopt(txt){return{voice:'rounded',language:(/[áéíóúñ¿¡]/i.test(txt)&&/\b(que|el|la|es|para|con)\b/i.test(txt)?'es':'en')}}
$('askF').addEventListener('submit',e=>{e.preventDefault();const v=$('askI').value.trim();if(v){$('askI').value='';send(v)}});
document.addEventListener('keydown',e=>{
  if(e.code!=='Space'||e.repeat||e.ctrlKey||e.metaKey||e.altKey)return;
  if(e.target.closest('input,textarea,select,button,[contenteditable],a'))return;
  if($('jarvisBand').hidden||$('mic').hidden)return;
  e.preventDefault();toggleMic();
});
$('mic').addEventListener('click',()=>toggleMic());
function toggleMic(){
  if(!dict)return;
  if($('mic').getAttribute('aria-pressed')==='true'){dict.stop().catch(()=>{});return}
  heard='';if(ttsNS)try{ttsNS.stop()}catch(_){}
  dict.start().catch(err=>{$('mic').setAttribute('aria-pressed','false');if(err&&err.code==='not_granted')$('mic').hidden=true});
}
async function rawDay(date){if(!okDate(date))throw new Error('bad date');const ref=dbRef.doc(date),s=await ref.get();if(!s.exists)throw new Error('nothing logged that day');const v=s.data()||{};return{ref,mood:v.mood,entries:(Array.isArray(v.entries)?v.entries:[]).filter(x=>x&&x.text).map(x=>({type:String(x.type||'Note'),text:String(x.text)}))}}
async function saveEntry(date,type,text){const ref=dbRef.doc(date),snap=await ref.get();if(snap.exists){const entries=[...(snap.data().entries||[])];entries.push({type,text});await ref.update({entries})}else await ref.set({date,entries:[{type,text}]})}
const TOOLS=[
 {name:'list_projects',description:'List the user\'s projects with their description, what has been done and their ideas.',async execute(){const ix=a=>a.map((e,i)=>({index:i,date:e.date,text:e.text.slice(0,300)})).slice(-12);return projects.map(p=>({name:p.name,desc:p.desc,done:ix(p.done),ideas:ix(p.ideas)}))}},
 {name:'add_project_progress',description:'Record something the user did on one of their projects (goes in What\'s been done). Creates the project if it does not exist.',inputSchema:{type:'object',properties:{project:{type:'string'},text:{type:'string'}},required:['project','text']},
  async execute(i){let p=findProject(i.project);if(!p)p=await pjCreate(i.project);await pjPush(projects.find(x=>x.id===p.id)||p,'done',i.text);bubble('act',`Project ${p.name}: done, ${i.text}`);return{ok:true}}},
 {name:'add_project_idea',description:'Save an idea or plan for one of the user\'s projects (goes in Ideas and plans). Creates the project if it does not exist.',inputSchema:{type:'object',properties:{project:{type:'string'},text:{type:'string'}},required:['project','text']},
  async execute(i){let p=findProject(i.project);if(!p)p=await pjCreate(i.project);await pjPush(projects.find(x=>x.id===p.id)||p,'ideas',i.text);bubble('act',`Project ${p.name}: idea, ${i.text}`);return{ok:true}}},
 {name:'add_log_entry',description:'Add one entry to the user\'s daily log.',inputSchema:{type:'object',properties:{date:{type:'string',description:'YYYY-MM-DD. Leave it out for today.'},type:{type:'string',enum:TYPES},text:{type:'string',description:'Short entry in third person, like the existing log'}},required:['type','text']},
  async execute(i){i.date=i.date||iso(new Date());if(!okDate(i.date)||!TYPES.includes(i.type)||!i.text)throw new Error('bad input');await saveEntry(i.date,i.type,String(i.text).slice(0,1500));bubble('act',`Logged (${i.type}, ${fmt(i.date)}): ${i.text}`);return{ok:true}}},
 {name:'set_mood',description:'Set how the user felt on a day, 0 to 5 (5 amazing, 4 good, 3 okay, 2 kinda bad, 1 bad, 0 worst ever).',inputSchema:{type:'object',properties:{date:{type:'string',description:'YYYY-MM-DD. Leave it out for today.'},value:{type:'integer',minimum:0,maximum:5}},required:['value']},
  async execute(i){i.date=i.date||iso(new Date());const v=+i.value;if(!okDate(i.date)||!validMood(v))throw new Error('bad input');const ref=dbRef.doc(i.date),s=await ref.get();s.exists?await ref.update({mood:v}):await ref.set({date:i.date,entries:[],mood:v});bubble('act',`Mood for ${fmt(i.date)} set to ${v} (${MOODS[v]})`);return{ok:true}}},
 {name:'read_log',description:'Read log entries between two dates (inclusive). Each entry starts with #index, which edit_log_entry and delete_log_entry need.',inputSchema:{type:'object',properties:{from:{type:'string'},to:{type:'string'}},required:['from','to']},
  async execute(i){return days.filter(d=>d.date>=i.from&&d.date<=i.to).slice(0,30).map(d=>({date:d.date,mood:d.mood,entries:d.entries.map((e,x)=>`#${x} ${e.type}: ${e.text.slice(0,220)}`)}))}},
 {name:'search_log',description:'Find log entries that mention a word or phrase.',inputSchema:{type:'object',properties:{query:{type:'string'}},required:['query']},
  async execute(i){const q=String(i.query||'').toLowerCase();const out=[];for(const d of days)d.entries.forEach((e,x)=>{if(e.text.toLowerCase().includes(q)&&out.length<25)out.push(`${d.date} #${x} ${e.type}: ${e.text.slice(0,220)}`)});return out}},
 {name:'get_schedule',description:'List the user\'s upcoming exams, deadlines and events.',async execute(){return events}},
 {name:'add_event',description:'Add an exam, deadline or event to the user\'s schedule. Use date "TBD" if unknown.',inputSchema:{type:'object',properties:{date:{type:'string'},title:{type:'string'}},required:['date','title']},
  async execute(i){if(!(okDate(i.date)||i.date==='TBD')||!i.title)throw new Error('bad input');const next=[...events,{date:i.date,title:String(i.title).slice(0,200)}];await schedRef.set({events:next});bubble('act',`Added to Coming up: ${i.title} (${i.date==='TBD'?'TBD':fmt(i.date)})`);return{ok:true}}},
 {name:'remove_event',description:'Remove an event from the schedule by its exact title.',inputSchema:{type:'object',properties:{title:{type:'string'}},required:['title']},
  async execute(i){const next=events.filter(e=>e.title!==i.title);if(next.length===events.length)throw new Error('no such event');await schedRef.set({events:next});bubble('act',`Removed: ${i.title}`);return{ok:true}}},
 {name:'edit_log_entry',description:'Change the text or type of one log entry. Find it first with read_log or search_log (date and #index).',inputSchema:{type:'object',properties:{date:{type:'string'},index:{type:'integer'},text:{type:'string'},type:{type:'string',enum:TYPES}},required:['date','index']},
  async execute(i){const{ref,entries}=await rawDay(i.date),e=entries[+i.index];if(!e)throw new Error('no such entry');if(i.text)e.text=String(i.text).slice(0,1500);if(TYPES.includes(i.type))e.type=i.type;await ref.update({entries});bubble('act',`Changed (${e.type}, ${fmt(i.date)}): ${e.text}`);return{ok:true}}},
 {name:'delete_log_entry',description:'Delete one log entry. Find it first with read_log or search_log (date and #index).',inputSchema:{type:'object',properties:{date:{type:'string'},index:{type:'integer'}},required:['date','index']},
  async execute(i){const{ref,entries,mood}=await rawDay(i.date),e=entries[+i.index];if(!e)throw new Error('no such entry');entries.splice(+i.index,1);(entries.length||validMood(mood))?await ref.update({entries}):await ref.delete();bubble('act',`Deleted (${fmt(i.date)}): ${e.text}`);return{ok:true}}},
 {name:'edit_project_item',description:'Change or delete one item in a project\'s done or ideas list. Get the index from list_projects. Leave text out to delete the item.',inputSchema:{type:'object',properties:{project:{type:'string'},field:{type:'string',enum:['done','ideas']},index:{type:'integer'},text:{type:'string'}},required:['project','field','index']},
  async execute(i){const p=findProject(i.project);if(!p)throw new Error('no such project');const f=i.field==='ideas'?'ideas':'done',arr=[...p[f]],it=arr[+i.index];if(!it)throw new Error('no such item');if(i.text)arr[+i.index]={...it,text:String(i.text).slice(0,1500)};else arr.splice(+i.index,1);await pjCol.doc(p.id).update({[f]:arr,updated:Date.now()});bubble('act',i.text?`Project ${p.name}: changed to ${i.text}`:`Project ${p.name}: removed ${it.text}`);return{ok:true}}},
 {name:'update_project',description:'Rename a project or change its description.',inputSchema:{type:'object',properties:{project:{type:'string'},new_name:{type:'string'},description:{type:'string'}},required:['project']},
  async execute(i){const p=findProject(i.project);if(!p)throw new Error('no such project');const u={updated:Date.now()};if(i.new_name)u.name=String(i.new_name).slice(0,60);if(typeof i.description==='string')u.desc=i.description.slice(0,1500);await pjCol.doc(p.id).update(u);bubble('act',`Project ${u.name||p.name} updated`);return{ok:true}}},
 {name:'delete_project',description:'Delete a whole project and everything in it. Only when the user clearly asks to delete that project.',inputSchema:{type:'object',properties:{project:{type:'string'}},required:['project']},
  async execute(i){const p=findProject(i.project);if(!p)throw new Error('no such project');await pjCol.doc(p.id).delete();bubble('act',`Deleted project ${p.name}`);return{ok:true}}},
 {name:'edit_event',description:'Change the date or title of a scheduled event, found by its current title.',inputSchema:{type:'object',properties:{title:{type:'string'},new_title:{type:'string'},new_date:{type:'string',description:'YYYY-MM-DD or TBD'}},required:['title']},
  async execute(i){const q=String(i.title||'').toLowerCase(),ev=events.find(e=>e.title===i.title)||events.find(e=>e.title.toLowerCase().includes(q));if(!ev)throw new Error('no such event');if(i.new_date&&!(okDate(i.new_date)||i.new_date==='TBD'))throw new Error('bad date');const nw={date:i.new_date||ev.date,title:i.new_title?String(i.new_title).slice(0,200):ev.title};await schedRef.set({events:events.map(e=>e===ev?nw:e)});bubble('act',`Updated: ${nw.title} (${nw.date==='TBD'?'TBD':fmt(nw.date)})`);return{ok:true}}}
];
function sys(){const now=new Date(),yd=new Date(now);yd.setDate(yd.getDate()-1);return `You are Altér, a personal assistant built into the user's log app (also called Altér). If asked your name, you are Altér, a woman's voice. The user is a student who logs what they do and learn every day.
Today is ${now.toLocaleDateString('en-US',{weekday:'long',year:'numeric',month:'long',day:'numeric'})} (${iso(now)}). Yesterday was ${iso(yd)}.
Rules: Answers are read aloud, so keep them short and natural: usually 1 to 3 sentences, no lists, no markdown, no emojis. Use the tools to act: add_log_entry when they say they did or learned something (write it in third person, like "Did 2 bio assignments"), set_mood when they say how their day felt, get_schedule for what's coming up, add_event for new exams or deadlines, read_log or search_log to answer questions about past days. For their projects use list_projects, add_project_progress for things they finished, and add_project_idea for future ideas and plans. After acting, confirm only what you just did for their latest message, in one short sentence like "Logged it." Never list or recap earlier changes, the rest of today's log, or everything you have done in this chat unless they ask for a summary. You always know today's date from above, so never ask for the date: use today unless they name another day ("yesterday" means the date above). You can also fix things: when they say something is wrong or ask to change, undo or remove something, find it with read_log, search_log, list_projects or get_schedule, then use edit_log_entry, delete_log_entry, edit_project_item, update_project, edit_event or remove_event. "Undo the last thing I logged" means delete the most recent entry you added in this chat, or if there is none, the last entry of today. Use delete_project only when they clearly ask to delete a whole project. If they ask you to quiz them, ask one question at a time, wait for their answer, say if it's right with a one-line explanation, then ask the next. You cannot browse the internet, so for live news tell them to ask Claude in chat. Be warm, honest and direct.`}
async function send(text){
  if(busy||!sampleFn)return;busy=true;bubble('me',text);hist.push({role:'user',content:text});
  const out=bubble('jv','Thinking...');
  const msgs=hist.slice(-12);if(msgs[0].role!=='user')msgs.shift();
  const nowS=new Date().toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric',year:'numeric'});
  const input=msgs.map((m,i)=>i===0?{role:'user',content:sys()+'\n\nThe user says: '+m.content}:(i===msgs.length-1&&m.role==='user')?{role:'user',content:'(Today is '+nowS+', '+iso(new Date())+'.) '+m.content}:m);
  try{const r=await sampleFn(input,{tools:TOOLS,cache:false,onText:({text})=>{out.textContent=text||'Thinking...';talk.scrollTop=talk.scrollHeight}});
    const ans=(r&&r.text||'').trim()||'Done.';out.textContent=ans;hist.push({role:'assistant',content:ans});
    if(voiceOn&&ttsNS)ttsNS.speak(ans.slice(0,2000),vopt(ans)).catch(()=>{});
  }catch(err){out.textContent=err&&err.code==='rate_limited'?'I need a short break. Try again in a minute.':'Sorry, I could not answer that right now.';hist.pop()}
  busy=false;
}
/* ---------- Weekly review ---------- */
let reviews=[],rvRef=null,rvBusy=false,rvPick=null,daysReady=false,rvReady=false,autoDone=false;
function monday(d){const x=new Date(d.getFullYear(),d.getMonth(),d.getDate());x.setDate(x.getDate()-((x.getDay()+6)%7));return x}
function addD(s,n){const d=pd(s);d.setDate(d.getDate()+n);return iso(d)}
function weekLabel(id){return `Week of ${fmt(id)} to ${fmt(addD(id,6))}`}
function renderReview(){
  const sel=$('rvSel'),want=rvPick||sel.value;
  sel.innerHTML=reviews.map(r=>`<option value="${esc(r.id)}">${esc(weekLabel(r.id))}</option>`).join('');
  sel.hidden=!reviews.length;if(want&&reviews.some(r=>r.id===want))sel.value=want;
  if(rvBusy)return;
  const r=reviews.find(x=>x.id===sel.value)||reviews[0];
  $('rvText').className='rvtext'+(r?'':' msg');
  $('rvText').textContent=r?r.text:'No reviews yet. Every Sunday Altér writes one from your log, mood and projects, or press the button to write this week\'s now.';
}
$('rvSel').addEventListener('change',e=>{rvPick=e.target.value;renderReview()});
$('rvGo').addEventListener('click',()=>{rvPick=iso(monday(new Date()));writeReview(true,rvPick)});
async function writeReview(force,weekId){
  if(rvBusy||!sampleFn||!rvRef||!canWrite)return;
  const id=weekId||iso(monday(new Date())),end=addD(id,6);
  const wkDays=days.filter(d=>d.date>=id&&d.date<=end).sort((a,b)=>a.date<b.date?-1:1);
  if(!wkDays.length){if(force){$('rvText').className='rvtext msg';$('rvText').textContent='Nothing logged that week yet, so there is nothing to review.'}return}
  rvBusy=true;$('rvGo').disabled=true;$('rvText').className='rvtext msg';$('rvText').textContent=`Writing the review for the ${weekLabel(id).toLowerCase()}...`;
  const log=wkDays.map(d=>`${d.date} (${wk(d.date)})${validMood(d.mood)?`, mood ${d.mood}/5 ${MOODS[d.mood]}`:''}\n`+d.entries.map(e=>`- ${e.type}: ${e.text.slice(0,300)}`).join('\n')).join('\n\n');
  const pj=projects.map(p=>{const dn=p.done.filter(x=>x.date>=id&&x.date<=end),idz=p.ideas.filter(x=>x.date>=id&&x.date<=end);return dn.length||idz.length?`${p.name}: done: ${dn.map(x=>x.text).join('; ')||'nothing'}; new ideas: ${idz.map(x=>x.text).join('; ')||'none'}`:''}).filter(Boolean).join('\n')||'No project updates.';
  const up=events.filter(e=>okDate(e.date)&&e.date>end&&e.date<=addD(id,13)).map(e=>`${e.date} ${e.title}`).join('\n')||'Nothing scheduled.';
  const prompt=`Write the user's weekly review for the ${weekLabel(id).toLowerCase()}. They are a student who logs what they do every day. Use only what is below and do not invent anything.\n\nTheir log:\n${log}\n\nProject updates:\n${pj}\n\nComing up the week after:\n${up}\n\nWrite plain text: no markdown, no emojis, no bullet symbols. Use exactly these four parts, each starting on its own line with its label: "Highlights:" (2 to 3 sentences on what they got done and learned), "Mood:" (1 to 2 sentences on how the week felt, using the mood numbers if there are any), "Projects:" (1 to 2 sentences), "Next week:" (2 to 3 concrete, honest suggestions based on what is coming up and what slipped). Leave a blank line between parts. Be warm, honest and direct. Under 220 words.`;
  try{const r=await sampleFn([{role:'user',content:prompt}],{cache:false});const text=(r&&r.text||'').trim();if(!text)throw new Error('empty');rvPick=id;await rvRef.doc(id).set({week:id,text:text.slice(0,4000),created:Date.now()});rvBusy=false;renderReview()}
  catch(err){$('rvText').className='rvtext msg';$('rvText').textContent=err&&err.code==='rate_limited'?'Altér needs a short break. Try again in a minute.':'Could not write the review right now.'}
  rvBusy=false;$('rvGo').disabled=false;
}
function autoReview(){
  if(autoDone||!sampleFn||!daysReady||!rvReady||!canWrite)return;autoDone=true;
  const now=new Date(),thisMon=iso(monday(now)),target=now.getDay()===0?thisMon:addD(thisMon,-7),ex=reviews.find(r=>r.id===target);
  if(!ex||ex.created<pd(addD(target,6)).getTime())writeReview(false,target);
}
function initReviews(db){
  rvRef=db.collection('reviews');$('rvGo').hidden=!canWrite;
  rvRef.onSnapshot(snap=>{reviews=snap.docs.map(d=>{const v=d.data()||{};return{id:okDate(v.week)?v.week:d.id,text:String(v.text||''),created:+v.created||0}}).filter(r=>r.text&&okDate(r.id)).sort((a,b)=>a.id<b.id?1:-1);rvReady=true;renderReview();autoReview()},()=>{$('rvText').textContent='Could not load your reviews.'});
}
async function initJarvis(db){
  schedRef=db.doc('meta/schedule');
  schedRef.onSnapshot(s=>{const v=s.exists?s.data():null;events=v&&Array.isArray(v.events)?v.events.filter(e=>e&&e.title).map(e=>({date:String(e.date),title:String(e.title)})):[];renderEvents()},()=>{});
  sampleFn=await window.claude.use('sample');
  if(!sampleFn){return}
  $('jarvisBand').hidden=false;
  ttsNS=await window.claude.use('tts');if(!ttsNS)$('spk').hidden=true;
  dict=await window.claude.use('dictation');
  if(!dict){$('mic').hidden=true}else{
    dict.onPartial(({text})=>{$('askI').value=(heard+' '+text).trim()});
    dict.onFinal(({text})=>{heard=(heard+' '+text).trim();$('askI').value=heard});
    dict.onState(({state})=>{const on=state==='listening';$('mic').setAttribute('aria-pressed',on);if(!on&&heard){const t=heard;heard='';$('askI').value='';send(t)}});
  }
  bubble('jv','Hi! What do you need?');
  autoReview();
}
(async()=>{
  const db=await window.claude?.use?.('db');
  if(!db){$('msg').textContent='Altér runs inside Claude (claude.ai), which provides its database, AI, voice and dictation. Open it as a Claude artifact to use it.';return}
  dbRef=db.collection('days');
  initJarvis(db).catch(()=>{});
  try{const user=await window.claude.use('user');const w=user&&await user.can?.('data.write');canWrite=w!==false}catch(_){canWrite=true}
  $('add').hidden=!canWrite;$('moodBox').hidden=!canWrite;
  initProjects(db);initReviews(db);
  const timer=setTimeout(()=>{$('msg').textContent='Your log is taking a while to load...'},10000);
  dbRef.orderBy('date','desc').onSnapshot(snap=>{
    if(!snap.metadata.fromCache){clearTimeout(timer);daysReady=true}
    days=snap.docs.map(d=>{const v=d.data()||{};return{date:String(v.date||d.id),mood:typeof v.mood==='number'?v.mood:null,entries:Array.isArray(v.entries)?v.entries.filter(x=>x&&x.text).map(x=>({type:String(x.type||'Note'),text:String(x.text)})):[]}}).filter(d=>d.entries.length||validMood(d.mood));
    if(!days.length)$('msg').textContent='No entries yet. Add your first one above.';
    renderTop();renderMood();renderList();autoReview();
  },err=>{clearTimeout(timer);$('msg').textContent='Your log could not be loaded right now.'});
})();
}
</script>
</body>
</html>
