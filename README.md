<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="utf-8">
<title>Grade 12 Quiz</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f6f7fb;--card:#fff;--text:#1b1f2a;--muted:#667085;--accent:#2a7de1;--ok:#1f9d55;--bad:#d64545;--line:#e2e5ee;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#12141a;--card:#1c1f28;--text:#eef0f6;--muted:#9aa3b5;--accent:#5b9dff;--ok:#43c079;--bad:#ff6b6b;--line:#2b303c;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:"Noto Sans Myanmar","Myanmar Text",Padauk,system-ui,sans-serif;line-height:1.7}
main{max-width:520px;margin:0 auto;padding:16px}
h1{font-size:1.25rem;margin:4px 0 2px}
.sub{color:var(--muted);font-size:.9rem;margin:0 0 10px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px}
.btn{background:var(--card);border:1px solid var(--line);color:var(--text);border-radius:14px;padding:14px 10px;font:inherit;font-size:1rem;cursor:pointer}
.btn small{display:block;color:var(--muted);font-size:.78rem}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:14px;margin-bottom:12px}
input,textarea{width:100%;font:inherit;color:var(--text);background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px;margin:6px 0 8px}
label{font-size:.85rem;color:var(--muted)}
.orow{display:flex;align-items:center;gap:8px}.orow input[type=radio]{width:22px;height:22px;margin:0}
.row{display:flex;flex-wrap:wrap;gap:8px}
.sm{border:1px solid var(--line);background:var(--bg);color:var(--text);border-radius:10px;padding:7px 12px;font:inherit;font-size:.9rem;cursor:pointer}
.sm.pri{background:var(--accent);color:#fff;border-color:var(--accent)}
.sm.warn{background:var(--bad);color:#fff;border-color:var(--bad)}
.bar{height:6px;background:var(--line);border-radius:3px;overflow:hidden;margin:8px 0 14px}
.bar i{display:block;height:100%;background:var(--accent)}
.top{display:flex;justify-content:space-between;color:var(--muted);font-size:.85rem}
.q{font-size:1.1rem;margin:0 0 12px}
.opt{display:block;width:100%;text-align:left;margin-bottom:8px;padding:12px 14px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--text);font:inherit;cursor:pointer}
.opt.ok{border-color:var(--ok);background:color-mix(in srgb,var(--ok) 18%,var(--card))}
.opt.bad{border-color:var(--bad);background:color-mix(in srgb,var(--bad) 18%,var(--card))}
.why{color:var(--muted);font-size:.9rem;margin:8px 0 0}
.err{color:var(--bad);font-size:.9rem;margin:4px 0}
.next{width:100%;background:var(--accent);color:#fff;border:0;border-radius:12px;padding:12px;font:inherit;font-size:1rem;cursor:pointer;margin:6px 0 12px}
.link{background:none;border:0;color:var(--accent);font:inherit;cursor:pointer;padding:6px 0}
.score{font-size:2.4rem;text-align:center;margin:8px 0}
</style>
</head>
<body>
<main id="app"></main>
<script>
const DATA={
"မြန်မာစာ":[
{q:"မြန်မာအက္ခရာ ဗျည်း ဘယ်နှလုံးရှိသလဲ။",o:["၂၉ လုံး","၃၃ လုံး","၃၅ လုံး","၄၀ လုံး"],a:1,w:"ဗျည်း ၃၃ လုံးရှိပါတယ်။"},
{q:"မြန်မာ သရ ဘယ်နှလုံးရှိသလဲ။",o:["၆ လုံး","၇ လုံး","၈ လုံး","၉ လုံး"],a:2,w:"သရ ၈ လုံးရှိပါတယ်။"},
{q:"ဗျည်းများကို ဝဂ် ဘယ်နှဝဂ် ခွဲထားသလဲ။",o:["၃ ဝဂ်","၄ ဝဂ်","၅ ဝဂ်","၆ ဝဂ်"],a:2,w:"က၊ စ၊ ဋ၊ တ၊ ပ ဝဂ်ဟု ၅ ဝဂ်ရှိပါတယ်။"},
{q:"က ဝဂ်ထဲက ဗျည်း ဘယ်နှလုံးပါသလဲ။",o:["၃ လုံး","၄ လုံး","၅ လုံး","၆ လုံး"],a:2,w:"က ခ ဂ ဃ င ဆိုပြီး ၅ လုံးပါပါတယ်။"},
{q:"ဝဂ်မဲ့ ဗျည်းများ (ယပက်လက်) ဘယ်နှလုံးရှိသလဲ။",o:["၆ လုံး","၇ လုံး","၈ လုံး","၉ လုံး"],a:2,w:"ယ ရ လ ဝ သ ဟ ဠ အ ဆိုပြီး ၈ လုံးရှိပါတယ်။"}],
"English":[
{q:"She ___ to school every day.",o:["go","goes","going","gone"],a:1,w:"Third person singular takes -es: she goes."},
{q:"What is the past tense of 'go'?",o:["goed","gone","went","going"],a:2,w:"'Go' is irregular: go, went, gone."},
{q:"Which word is closest in meaning to 'big'?",o:["tiny","large","thin","slow"],a:1,w:"'Large' is a synonym of 'big'."},
{q:"If I ___ rich, I would travel the world.",o:["am","was being","were","be"],a:2,w:"Second conditional uses 'were' for all subjects."},
{q:"What is the plural of 'child'?",o:["childs","childes","children","childrens"],a:2,w:"'Child' has an irregular plural: children."}],
"သင်္ချာ":[
{q:"d/dx (x²) = ?",o:["x","2x","x²","2"],a:1,w:"Power rule: d/dx xⁿ = n·xⁿ⁻¹ ဖြစ်လို့ 2x ရပါတယ်။"},
{q:"∫ 2x dx = ?",o:["x² + C","2x² + C","x + C","2 + C"],a:0,w:"2x ကို ပေါင်းကိန်းချုပ်ရင် x² + C ရပါတယ်။"},
{q:"log₁₀ 100 = ?",o:["1","2","10","100"],a:1,w:"10² = 100 ဖြစ်လို့ 2 ပါ။"},
{q:"sin 30° = ?",o:["1","√3/2","1/2","0"],a:2,w:"sin 30° = 1/2 ပါ။"},
{q:"i² = ? (i = √−1)",o:["1","−1","i","0"],a:1,w:"i ကို အဓိပ္ပာယ်ဖွင့်ထားတာအရ i² = −1 ပါ။"}],
"ဓာတုဗေဒ":[
{q:"ကာဘွန်ရဲ့ အက်တမ်နံပါတ်က ဘယ်လောက်လဲ။",o:["4","6","8","12"],a:1,w:"ကာဘွန်မှာ ပရိုတွန် ၆ လုံးရှိလို့ အက်တမ်နံပါတ် ၆ ပါ။"},
{q:"ရေသန့်ရဲ့ pH (၂၅°C) က ဘယ်လောက်လဲ။",o:["0","5","7","14"],a:2,w:"ကြားနေဖြစ်လို့ pH = 7 ပါ။"},
{q:"အိုင်ယွန်းနှင့် ဓာတ်ပေါင်း (ဆားဓာတ်ပေါင်း) ဘယ်ဟာလဲ။",o:["H₂O","CO₂","NaCl","CH₄"],a:2,w:"NaCl က Na⁺ နဲ့ Cl⁻ အိုင်ယွန်းချည်နှောင်မှုပါ။"},
{q:"အဗိုဂျဒ်ရိုနံပါတ် ခန့်မှန်းတန်ဖိုးက ဘာလဲ။",o:["6.022 × 10²³","3 × 10⁸","9.8","1.6 × 10⁻¹⁹"],a:0,w:"1 mol မှာ အမှုန် 6.022 × 10²³ ရှိပါတယ်။"},
{q:"အောက်ပါတို့အနက် မြင့်မြတ်သောဓာတ်ငွေ့ (noble gas) က ဘာလဲ။",o:["အောက်ဆီဂျင်","နိုက်ထရိုဂျင်","ဟီလီယမ်","ဟိုက်ဒရိုဂျင်"],a:2,w:"ဟီလီယမ်က အုပ်စု ၁၈ မှာ ပါပါတယ်။"}],
"ရူပဗေဒ":[
{q:"နယူတန်ရဲ့ ဒုတိယနိယာမ ပုံသေနည်းက ဘာလဲ။",o:["F = mv","F = ma","F = m/a","F = a/m"],a:1,w:"အားသည် ဒြပ်ထုနှင့် အရှိန်မြှောက်လဒ်ဖြစ်သည်။"},
{q:"အား၏ SI ယူနစ်က ဘာလဲ။",o:["ဂျူး","ဝပ်","နယူတန်","ပါစကယ်"],a:2,w:"အား၏ ယူနစ်က နယူတန် (N) ပါ။"},
{q:"အလင်းအလျင်ကို ခန့်မှန်းရင် ဘယ်လောက်လဲ။",o:["3 × 10⁶ m/s","3 × 10⁸ m/s","3 × 10¹⁰ m/s","340 m/s"],a:1,w:"လေဟာနယ်ထဲမှာ ခန့်မှန်း 3 × 10⁸ m/s ပါ။"},
{q:"လျှပ်စစ်ခုခံမှု၏ ယူနစ်က ဘာလဲ။",o:["အမ်ပီယာ","ဗို့","အုမ်","ဝပ်"],a:2,w:"ခုခံမှုယူနစ်က အုမ် (Ω) ပါ။"},
{q:"အုမ်ရဲ့ နိယာမက ဘာလဲ။",o:["V = IR","V = I/R","V = R/I","V = I + R"],a:0,w:"ဗို့အား = လျှပ်စီးကြောင်း × ခုခံမှု ဖြစ်ပါတယ်။"}],
"ဇီဝဗေဒ":[
{q:"ဆဲလ်ရဲ့ စွမ်းအင်ထုတ်စက်ရုံ ဘယ်ဟာလဲ။",o:["နျူကလိယပ်စ်","မိုက်တိုကွန်ဒရီယာ","ရိုင်ဘိုဆုမ်","ဂေါ်လဂျီ"],a:1,w:"မိုက်တိုကွန်ဒရီယာမှာ ATP စွမ်းအင် အများဆုံး ထုတ်ပါတယ်။"},
{q:"အပင်တွေမှာ ဓာတ်ပေါင်းဖော်မှု (photosynthesis) ဘယ်နေရာမှာ ဖြစ်သလဲ။",o:["ရိုင်ဘိုဆုမ်","ကလိုရိုပလတ်စ်","မိုက်တိုကွန်ဒရီယာ","နျူကလိယပ်စ်"],a:1,w:"ကလိုရိုဖီးလ် ပါတဲ့ ကလိုရိုပလတ်စ်ထဲမှာ ဖြစ်ပါတယ်။"},
{q:"အောက်ဆီဂျင်ကို သယ်ဆောင်တဲ့ သွေးဆဲလ်က ဘာလဲ။",o:["သွေးနီဘောလုံး","သွေးဖြူဘောလုံး","သွေးပြား","ပလာစမာ"],a:0,w:"သွေးနီဘောလုံးထဲက ဟီမိုဂလိုဘင်က အောက်ဆီဂျင် သယ်ပါတယ်။"},
{q:"မျိုးဗီဇဗေဒရဲ့ ဖခင်လို့ ခေါ်တာ ဘယ်သူလဲ။",o:["ဒါဝင်","မန်ဒယ်","ပါစတာ","လင်နီးယပ်စ်"],a:1,w:"ဂရီဂိုရီ မန်ဒယ်က ပဲပင်စမ်းသပ်ချက်တွေနဲ့ မျိုးရိုးလက်ခံမှု နိယာမတွေ တွေ့ခဲ့ပါတယ်။"},
{q:"DNA ကို ဆဲလ်ရဲ့ ဘယ်အစိတ်အပိုင်းမှာ အဓိကတွေ့ရသလဲ။",o:["နျူကလိယပ်စ်","ဆဲလ်ရေမ်ဘရိန်း","ဗက်ကျူအိုး","လိုက်ဆိုဆုမ်"],a:0,w:"ယူကာရီအိုတ်ဆဲလ်မှာ DNA အများစုကို နျူကလိယပ်စ်ထဲ တွေ့ရပါတယ်။"}]
};
const esc=s=>String(s==null?'':s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const KEY='g12quiz';
function seed(){return{subjects:Object.keys(DATA).map(n=>({name:n,chapters:[{name:"နမူနာမေးခွန်းများ",qs:DATA[n].map(d=>({q:d.q,o:d.o.slice(),a:d.a,w:d.w||""}))}]}))}}
function load(){try{const s=localStorage.getItem(KEY);if(s){const d=JSON.parse(s);if(d&&Array.isArray(d.subjects))return d}}catch(e){}return seed()}
function save(){try{localStorage.setItem(KEY,JSON.stringify(DB))}catch(e){}}
let DB=load(),V={t:'home'},Z={};
const HKEY='g12quiz-hist',WKEY='g12quiz-wrong';
function loadList(k){try{const s=localStorage.getItem(k);if(s){const d=JSON.parse(s);if(Array.isArray(d))return d}}catch(e){}return[]}
function saveList(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}
let HIST=loadList(HKEY),WRONG=loadList(WKEY);
function logAttempt(){if(Z.logged)return;Z.logged=true;HIST.unshift({d:new Date().toLocaleString(),t:Z.title,s:Z.score,n:Z.qs.length});if(HIST.length>100)HIST.length=100;saveList(HKEY,HIST)}
function subjProgress(s){let best=0,plays=0;HIST.forEach(h=>{if(h.t===s.name||h.t.indexOf(s.name+' · ')===0){plays++;if(h.s/h.n>best)best=h.s/h.n}});const chs=s.chapters.filter(c=>HIST.some(h=>h.t===s.name+' · '+c.name)).length;return{chs,of:s.chapters.length,best:Math.round(best*100),plays}}
const app=document.getElementById('app');
const val=id=>{const e=document.getElementById(id);return e?e.value.trim():''};
const nq=s=>s.chapters.reduce((n,c)=>n+c.qs.length,0);
function go(v){V=v;render();window.scrollTo(0,0)}
function armBtn(key,label,act,extra){const on=V.arm===key;return `<button class="sm ${on?'warn':''}" data-act="${act}" data-key="${key}" ${extra||''}>${on?'သေချာလား? ထပ်နှိပ်ပါ':label}</button>`}
function shuffle(a){return a.slice().sort(()=>Math.random()-.5)}
function play(list,title,mode){Z={src:list,qs:shuffle(list),i:0,score:0,done:false,pick:-1,title,mode:mode||'',logged:false};V={t:'quiz',s:V.s};render();window.scrollTo(0,0)}
function render(){
const s=DB.subjects[V.s],c=s&&s.chapters[V.c];let h='';
if(V.t==='home'){
h=`<h1>Grade 12 လေ့ကျင့်ခန်း</h1><p class="sub">ဘာသာရပ်ရွေးပါ</p><div class="grid">${DB.subjects.map((x,i)=>`<button class="btn" data-act="subj" data-i="${i}">${esc(x.name)}<small>${nq(x)} ပုစ္ဆာ</small></button>`).join('')}</div>
${DB.subjects.map((x,i)=>{const p=subjProgress(x);return p.plays?`<div class="card"><b>${esc(x.name)} တိုးတက်မှု</b><div class="sub">လေ့ကျင့်ပြီး အခန်း ${p.chs}/${p.of} · အကောင်းဆုံးရမှတ် ${p.best}% · ${p.plays} ကြိမ် ဖြေထား</div><div class="bar"><i style="width:${p.best}%"></i></div></div>`:''}).join('')}
${WRONG.length?`<button class="next" data-act="wrong">မှားခဲ့တာတွေ ပြန်လေ့ကျင့်မည် (${WRONG.length})</button>`:''}
${HIST.length?`<button class="link" data-act="hist">📊 ရမှတ်မှတ်တမ်း (${HIST.length})</button>`:''}
<div class="card"><b>ဘာသာရပ်အသစ်</b><input id="ns" placeholder="ဘာသာရပ်အမည်"><button class="next" data-act="addsubj">ထည့်မည်</button></div>
<button class="link" data-act="backup">💾 Backup / ပြန်သွင်း</button>`;
}else if(V.t==='subj'){
h=`<button class="link" data-act="home">← ဘာသာရပ်များ</button><h1>${esc(s.name)}</h1>
${nq(s)?`<button class="next" data-act="playall">အားလုံးရောလေ့ကျင့်မည် (${nq(s)})</button>`:''}
${s.chapters.map((x,i)=>`<div class="card"><b>${esc(x.name)}</b><div class="sub">${x.qs.length} ပုစ္ဆာ</div><div class="row">${x.qs.length?`<button class="sm pri" data-act="playch" data-c="${i}">လေ့ကျင့်မည်</button>`:''}<button class="sm" data-act="mgch" data-c="${i}">ပြင်/ထည့်</button></div></div>`).join('')}
<div class="card"><b>အခန်းအသစ်</b><input id="nc" placeholder="အခန်းအမည်"><button class="next" data-act="addch">ထည့်မည်</button></div>
<div class="card"><b>ဘာသာရပ်အမည်ပြင်ရန်</b><input id="rs" value="${esc(s.name)}"><div class="row"><button class="sm" data-act="rensubj">သိမ်းမည်</button>${armBtn('ds','ဘာသာရပ်ဖျက်မည်','delsubj')}</div></div>`;
}else if(V.t==='ch'){
h=`<button class="link" data-act="subj" data-i="${V.s}">← ${esc(s.name)}</button><h1>${esc(c.name)}</h1>
<button class="next" data-act="addq">＋ မေးခွန်းထည့်မည်</button>
${c.qs.map((x,i)=>`<div class="card"><div>${i+1}. ${esc(x.q)}</div><div class="sub">✔ ${esc(x.o[x.a])}</div><div class="row"><button class="sm" data-act="editq" data-q="${i}">ပြင်မည်</button>${armBtn('q'+i,'ဖျက်မည်','delq','data-q="'+i+'"')}</div></div>`).join('')}
<div class="card"><b>အခန်းအမည်ပြင်ရန်</b><input id="rc" value="${esc(c.name)}"><div class="row"><button class="sm" data-act="renech">သိမ်းမည်</button>${armBtn('dc','အခန်းဖျက်မည်','delch')}</div></div>`;
}else if(V.t==='form'){
const x=V.q>=0?c.qs[V.q]:{q:'',o:['','','',''],a:0,w:''};
h=`<button class="link" data-act="mgch" data-c="${V.c}">← နောက်သို့</button><h1>${V.q>=0?'မေးခွန်းပြင်ရန်':'မေးခွန်းအသစ်'}</h1><div class="card"><label>မေးခွန်း</label><textarea id="fq" rows="3">${esc(x.q)}</textarea>
${[0,1,2,3].map(k=>`<label>ရွေးချယ်စရာ ${k+1}</label><div class="orow"><input type="radio" name="ans" value="${k}" ${x.a===k?'checked':''}><input id="fo${k}" value="${esc(x.o[k]||'')}"></div>`).join('')}
<p class="sub">အဖြေမှန်ရဲ့ ဘေးက စက်ဝိုင်းကို နှိပ်ပါ (အနည်းဆုံး ရွေးချယ်စရာ ၂ ခုလို)</p><label>ရှင်းလင်းချက် (မထည့်လည်းရ)</label><textarea id="fw" rows="2">${esc(x.w)}</textarea>
<p class="err" id="fe"></p><button class="next" data-act="saveq">သိမ်းမည်</button></div>`;
}else if(V.t==='backup'){
h=`<button class="link" data-act="home">← နောက်သို့</button><h1>Backup / ပြန်သွင်း</h1>
<div class="card"><b>လက်ရှိအချက်အလက်</b><p class="sub">ဖုန်းပြောင်းမယ်၊ cache ရှင်းမယ်ဆိုရင် ကူးသိမ်းထားပါ။ တခြားဖုန်းမှာ ပြန်သွင်းလို့ရပါတယ်။</p><textarea id="bk" rows="5" readonly>${esc(JSON.stringify(DB))}</textarea><button class="next" data-act="copy">ကူးယူမည်</button></div>
<div class="card"><b>ပြန်သွင်းရန်</b><textarea id="imp" rows="4" placeholder="ကူးထားတာကို ဒီမှာ paste လုပ်ပါ"></textarea><button class="next" data-act="import">ပြန်သွင်းမည်</button></div>
<div class="card">${armBtn('rs','နမူနာအတိုင်း ပြန်စမည် (ထည့်ထားသမျှ ပျက်မည်)','reset')}</div>
${V.msg?`<p class="sub">${esc(V.msg)}</p>`:''}`;
}else if(V.t==='hist'){
h=`<button class="link" data-act="home">← နောက်သို့</button><h1>ရမှတ်မှတ်တမ်း</h1>
${HIST.length?HIST.map(x=>`<div class="card"><b>${esc(x.t)}</b><div class="sub">${esc(x.d)} · ${x.s} / ${x.n} (${Math.round(x.s/x.n*100)}%)</div></div>`).join(''):'<p class="sub">မှတ်တမ်း မရှိသေးပါ</p>'}
${HIST.length?`<div class="card">${armBtn('ch','မှတ်တမ်း အကုန်ဖျက်မည်','clearhist')}</div>`:''}`;
}else if(V.t==='quiz'){
const d=Z.qs[Z.i];
h=`<button class="link" data-act="back">← ပြန်ထွက်မည်</button><div class="top"><span>${esc(Z.title)}</span><span>${Z.i+1} / ${Z.qs.length}</span></div><div class="bar"><i style="width:${Z.i/Z.qs.length*100}%"></i></div>
<div class="card"><p class="q">${esc(d.q)}</p>${d.o.map((t,k)=>`<button class="opt ${Z.done?(k===d.a?'ok':k===Z.pick?'bad':''):''}" data-act="pick" data-k="${k}">${esc(t)}</button>`).join('')}${Z.done&&d.w?`<p class="why">${esc(d.w)}</p>`:''}</div>
${Z.done?`<button class="next" data-act="nextq">${Z.i===Z.qs.length-1?'ရလဒ်ကြည့်ရန်':'ရှေ့ဆက်ရန်'}</button>`:''}`;
}else{
logAttempt();
const p=Z.score/Z.qs.length;
h=`<div class="card"><p class="sub" style="text-align:center">${esc(Z.title)}</p><div class="score">${Z.score} / ${Z.qs.length}</div><p class="sub" style="text-align:center">${p===1?'အရမ်းတော်ပါတယ်!':p>=.6?'ကောင်းပါတယ်၊ နည်းနည်းထပ်လေ့ကျင့်ပါ။':'ပြန်လေ့ကျင့်ကြည့်ရအောင်။'}</p></div><button class="next" data-act="again">ပြန်လုပ်မည်</button><button class="link" data-act="back" style="width:100%">နောက်သို့</button>`;
}
app.innerHTML=h;
}
function okDB(d){return d&&Array.isArray(d.subjects)&&d.subjects.every(x=>typeof x.name==='string'&&Array.isArray(x.chapters)&&x.chapters.every(ch=>typeof ch.name==='string'&&Array.isArray(ch.qs)&&ch.qs.every(q=>q&&typeof q.q==='string'&&Array.isArray(q.o)&&Number.isInteger(q.a)&&q.o[q.a]!==undefined)))}
function act(a,d){
const s=DB.subjects[V.s],c=s&&s.chapters[V.c];
if(['delsubj','delch','delq','reset','clearhist'].includes(a)&&V.arm!==d.key){V.arm=d.key;return render()}
V.arm=null;
if(a==='home')go({t:'home'});
else if(a==='subj')go({t:'subj',s:+d.i});
else if(a==='addsubj'){const n=val('ns');if(n){DB.subjects.push({name:n,chapters:[]});save();go({t:'subj',s:DB.subjects.length-1})}}
else if(a==='rensubj'){const n=val('rs');if(n){s.name=n;save()}render()}
else if(a==='delsubj'){DB.subjects.splice(V.s,1);save();go({t:'home'})}
else if(a==='addch'){const n=val('nc');if(n){s.chapters.push({name:n,qs:[]});save();go({t:'ch',s:V.s,c:s.chapters.length-1})}}
else if(a==='mgch')go({t:'ch',s:V.s,c:+d.c});
else if(a==='renech'){const n=val('rc');if(n){c.name=n;save()}render()}
else if(a==='delch'){s.chapters.splice(V.c,1);save();go({t:'subj',s:V.s})}
else if(a==='addq')go({t:'form',s:V.s,c:V.c,q:-1});
else if(a==='editq')go({t:'form',s:V.s,c:V.c,q:+d.q});
else if(a==='delq'){c.qs.splice(+d.q,1);save();render()}
else if(a==='saveq'){
const q=val('fq'),r=document.querySelector('input[name=ans]:checked'),ans=r?+r.value:0;
const os=[0,1,2,3].map(k=>({t:val('fo'+k),k})).filter(o=>o.t);
const err=m=>{document.getElementById('fe').textContent=m};
if(!q)return err('မေးခွန်း ရိုက်ထည့်ပါ');
if(os.length<2)return err('ရွေးချယ်စရာ အနည်းဆုံး ၂ ခု ထည့်ပါ');
const ni=os.findIndex(o=>o.k===ans);
if(ni<0)return err('အဖြေမှန်ရွေးထားတဲ့ အကွက်မှာ စာထည့်ပါ');
const obj={q,o:os.map(o=>o.t),a:ni,w:val('fw')};
if(V.q>=0)c.qs[V.q]=obj;else c.qs.push(obj);
save();go({t:'ch',s:V.s,c:V.c});
}
else if(a==='playch'){const ch=s.chapters[+d.c];play(ch.qs,s.name+' · '+ch.name)}
else if(a==='playall')play([].concat(...s.chapters.map(x=>x.qs)),s.name);
else if(a==='pick'){if(Z.done)return;Z.done=true;Z.pick=+d.k;const cur=Z.qs[Z.i];
if(Z.pick===cur.a){Z.score++;if(Z.mode==='wrong'){WRONG=WRONG.filter(x=>x.q!==cur.q);saveList(WKEY,WRONG)}}
else{if(!WRONG.some(x=>x.q===cur.q)){WRONG.push({q:cur.q,o:cur.o.slice(),a:cur.a,w:cur.w||''});saveList(WKEY,WRONG)}}
render()}
else if(a==='nextq'){if(Z.i<Z.qs.length-1){Z.i++;Z.done=false;Z.pick=-1;render()}else{V={t:'result',s:V.s};render()}}
else if(a==='again')play(Z.src,Z.title);
else if(a==='back')go(V.s==null?{t:'home'}:{t:'subj',s:V.s});
else if(a==='backup')go({t:'backup'});
else if(a==='hist')go({t:'hist'});
else if(a==='wrong'){if(WRONG.length)play(WRONG.slice(),'မှားခဲ့တာတွေ ပြန်လေ့ကျင့်ရန်','wrong')}
else if(a==='clearhist'){HIST=[];saveList(HKEY,HIST);render()}
else if(a==='copy'){
const ta=document.getElementById('bk');
const fail=()=>{ta.removeAttribute('readonly');ta.select();V.msg='စာကို ဖိကိုင်ပြီး Copy နှိပ်ပါ';render()};
try{navigator.clipboard.writeText(ta.value).then(()=>{V.msg='ကူးပြီးပါပြီ';render()}).catch(fail)}catch(e){fail()}
}
else if(a==='import'){
try{const n=JSON.parse(val('imp'));if(!okDB(n))throw 0;if(n.pack){n.subjects.forEach(ns=>{const s0=DB.subjects.find(x=>x.name===ns.name);if(!s0)DB.subjects.push(ns);else ns.chapters.forEach(nc=>{const i=s0.chapters.findIndex(x=>x.name===nc.name);if(i>=0)s0.chapters[i]=nc;else s0.chapters.push(nc)})});V.msg='ထပ်ပေါင်းထည့်ပြီးပါပြီ'}else{DB=n;V.msg='ပြန်သွင်းပြီးပါပြီ'}save()}catch(e){V.msg='ပုံစံမမှန်ပါ၊ ကူးထားတာ အပြည့်အစုံ paste လုပ်ပါ'}
render();
}
else if(a==='reset'){DB=seed();save();V.msg='နမူနာအတိုင်း ပြန်စပြီးပါပြီ';render()}
}
app.addEventListener('click',e=>{const b=e.target.closest('[data-act]');if(b)act(b.dataset.act,b.dataset)});
try{const t=window.Telegram&&window.Telegram.WebApp;if(t){t.ready();t.expand()}}catch(e){}
render();
</script>
</body>
</html>
<div class="card">
  <h3>📘 Grade 12 English Textbook</h3>
  <p>English စာအုပ် PDF အပြည့်အစုံ ဖတ်ရန်</p>
  <a href="Grade%2012%20English%20Textbook.pdf"
     target="_blank"
     class="next"
     style="display:block;text-align:center;text-decoration:none">
    📖 English PDF ဖတ်ရန်
  </a>
</div>

 class="sm" data-act="editq" data-q="${i}">ပြင်မည်</button>${armBtn('q'+i,'ဖျက်မည်','delq','data-q="'+i+'"')}</div></div>`).join('')}
<div class="card"><b>အခန်းအမည်ပြင်ရန်</b><input id="rc" value="${esc(c.name)}"><div class="row"><button class="sm" data-act="renech">သိမ်းမည်</button>${armBtn('dc','အခန်းဖျက်မည်','delch')}</div></div>`;
}else if(V.t==='form'){
const x=V.q>=0?c.qs[V.q]:{q:'',o:['','','',''],a:0,w:''};
h=`<button class="link" data-act="mgch" data-c="${V.c}">← နောက်သို့</button><h1>${V.q>=0?'မေးခွန်းပြင်ရန်':'မေးခွန်းအသစ်'}</h1><div class="card"><label>မေးခွန်း</label><textarea id="fq" rows="3">${esc(x.q)}</textarea>
${[0,1,2,3].map(k=>`<label>ရွေးချယ်စရာ ${k+1}</label><div class="orow"><input type="radio" name="ans" value="${k}" ${x.a===k?'checked':''}><input id="fo${k}" value="${esc(x.o[k]||'')}"></div>`).join('')}
<p class="sub">အဖြေမှန်ရဲ့ ဘေးက စက်ဝိုင်းကို နှိပ်ပါ (အနည်းဆုံး ရွေးချယ်စရာ ၂ ခုလို)</p><label>ရှင်းလင်းချက် (မထည့်လည်းရ)</label><textarea id="fw" rows="2">${esc(x.w)}</textarea>
<p class="err" id="fe"></p><button class="next" data-act="saveq">သိမ်းမည်</button></div>`;
}else if(V.t==='backup'){
h=`<button class="link" data-act="home">← နောက်သို့</button><h1>Backup / ပြန်သွင်း</h1>
<div class="card"><b>လက်ရှိအချက်အလက်</b><p class="sub">ဖုန်းပြောင်းမယ်၊ cache ရှင်းမယ်ဆိုရင် ကူးသိမ်းထားပါ။ တခြားဖုန်းမှာ ပြန်သွင်းလို့ရပါတယ်။</p><textarea id="bk" rows="5" readonly>${esc(JSON.stringify(DB))}</textarea><button class="next" data-act="copy">ကူးယူမည်</button></div>
<div class="card"><b>ပြန်သွင်းရန်</b><textarea id="imp" rows="4" placeholder="ကူးထားတာကို ဒီမှာ paste လုပ်ပါ"></textarea><button class="next" data-act="import">ပြန်သွင်းမည်</button></div>
<div class="card">${armBtn('rs','နမူနာအတိုင်း ပြန်စမည် (ထည့်ထားသမျှ ပျက်မည်)','reset')}</div>
${V.msg?`<p class="sub">${esc(V.msg)}</p>`:''}`;
}else if(V.t==='quiz'){
const d=Z.qs[Z.i];
h=`<button class="link" data-act="back">← ပြန်ထွက်မည်</button><div class="top"><span>${esc(Z.title)}</span><span>${Z.i+1} / ${Z.qs.length}</span></div><div class="bar"><i style="width:${Z.i/Z.qs.length*100}%"></i></div>
<div class="card"><p class="q">${esc(d.q)}</p>${d.o.map((t,k)=>`<button class="opt ${Z.done?(k===d.a?'ok':k===Z.pick?'bad':''):''}" data-act="pick" data-k="${k}">${esc(t)}</button>`).join('')}${Z.done&&d.w?`<p class="why">${esc(d.w)}</p>`:''}</div>
${Z.done?`<button class="next" data-act="nextq">${Z.i===Z.qs.length-1?'ရလဒ်ကြည့်ရန်':'ရှေ့ဆက်ရန်'}</button>`:''}`;
}else{
const p=Z.score/Z.qs.length;
h=`<div class="card"><p class="sub" style="text-align:center">${esc(Z.title)}</p><div class="score">${Z.score} / ${Z.qs.length}</div><p class="sub" style="text-align:center">${p===1?'အရမ်းတော်ပါတယ်!':p>=.6?'ကောင်းပါတယ်၊ နည်းနည်းထပ်လေ့ကျင့်ပါ။':'ပြန်လေ့ကျင့်ကြည့်ရအောင်။'}</p></div><button class="next" data-act="again">ပြန်လုပ်မည်</button><button class="link" data-act="back" style="width:100%">နောက်သို့</button>`;
}
app.innerHTML=h;
}
function okDB(d){return d&&Array.isArray(d.subjects)&&d.subjects.every(x=>typeof x.name==='string'&&Array.isArray(x.chapters)&&x.chapters.every(ch=>typeof ch.name==='string'&&Array.isArray(ch.qs)&&ch.qs.every(q=>q&&typeof q.q==='string'&&Array.isArray(q.o)&&Number.isInteger(q.a)&&q.o[q.a]!==undefined)))}
function act(a,d){
const s=DB.subjects[V.s],c=s&&s.chapters[V.c];
if(['delsubj','delch','delq','reset'].includes(a)&&V.arm!==d.key){V.arm=d.key;return render()}
V.arm=null;
if(a==='home')go({t:'home'});
else if(a==='subj')go({t:'subj',s:+d.i});
else if(a==='addsubj'){const n=val('ns');if(n){DB.subjects.push({name:n,chapters:[]});save();go({t:'subj',s:DB.subjects.length-1})}}
else if(a==='rensubj'){const n=val('rs');if(n){s.name=n;save()}render()}
else if(a==='delsubj'){DB.subjects.splice(V.s,1);save();go({t:'home'})}
else if(a==='addch'){const n=val('nc');if(n){s.chapters.push({name:n,qs:[]});save();go({t:'ch',s:V.s,c:s.chapters.length-1})}}
else if(a==='mgch')go({t:'ch',s:V.s,c:+d.c});
else if(a==='renech'){const n=val('rc');if(n){c.name=n;save()}render()}
else if(a==='delch'){s.chapters.splice(V.c,1);save();go({t:'subj',s:V.s})}
else if(a==='addq')go({t:'form',s:V.s,c:V.c,q:-1});
else if(a==='editq')go({t:'form',s:V.s,c:V.c,q:+d.q});
else if(a==='delq'){c.qs.splice(+d.q,1);save();render()}
else if(a==='saveq'){
const q=val('fq'),r=document.querySelector('input[name=ans]:checked'),ans=r?+r.value:0;
const os=[0,1,2,3].map(k=>({t:val('fo'+k),k})).filter(o=>o.t);
const err=m=>{document.getElementById('fe').textContent=m};
if(!q)return err('မေးခွန်း ရိုက်ထည့်ပါ');
if(os.length<2)return err('ရွေးချယ်စရာ အနည်းဆုံး ၂ ခု ထည့်ပါ');
const ni=os.findIndex(o=>o.k===ans);
if(ni<0)return err('အဖြေမှန်ရွေးထားတဲ့ အကွက်မှာ စာထည့်ပါ');
const obj={q,o:os.map(o=>o.t),a:ni,w:val('fw')};
if(V.q>=0)c.qs[V.q]=obj;else c.qs.push(obj);
save();go({t:'ch',s:V.s,c:V.c});
}
else if(a==='playch'){const ch=s.chapters[+d.c];play(ch.qs,s.name+' · '+ch.name)}
else if(a==='playall')play([].concat(...s.chapters.map(x=>x.qs)),s.name);
else if(a==='pick'){if(Z.done)return;Z.done=true;Z.pick=+d.k;if(Z.pick===Z.qs[Z.i].a)Z.score++;render()}
else if(a==='nextq'){if(Z.i<Z.qs.length-1){Z.i++;Z.done=false;Z.pick=-1;render()}else{V={t:'result',s:V.s};render()}}
else if(a==='again')play(Z.src,Z.title);
else if(a==='back')go({t:'subj',s:V.s});
else if(a==='backup')go({t:'backup'});
else if(a==='copy'){
const ta=document.getElementById('bk');
const fail=()=>{ta.removeAttribute('readonly');ta.select();V.msg='စာကို ဖိကိုင်ပြီး Copy နှိပ်ပါ';render()};
try{navigator.clipboard.writeText(ta.value).then(()=>{V.msg='ကူးပြီးပါပြီ';render()}).catch(fail)}catch(e){fail()}
}
else if(a==='import'){
try{const n=JSON.parse(val('imp'));if(!okDB(n))throw 0;if(n.pack){n.subjects.forEach(ns=>{const s0=DB.subjects.find(x=>x.name===ns.name);if(!s0)DB.subjects.push(ns);else ns.chapters.forEach(nc=>{const i=s0.chapters.findIndex(x=>x.name===nc.name);if(i>=0)s0.chapters[i]=nc;else s0.chapters.push(nc)})});V.msg='ထပ်ပေါင်းထည့်ပြီးပါပြီ'}else{DB=n;V.msg='ပြန်သွင်းပြီးပါပြီ'}save()}catch(e){V.msg='ပုံစံမမှန်ပါ၊ ကူးထားတာ အပြည့်အစုံ paste လုပ်ပါ'}
render();
}
else if(a==='reset'){DB=seed();save();V.msg='နမူနာအတိုင်း ပြန်စပြီးပါပြီ';render()}
}
app.addEventListener('click',e=>{const b=e.target.closest('[data-act]');if(b)act(b.dataset.act,b.dataset)});
try{const t=window.Telegram&&window.Telegram.WebApp;if(t){t.ready();t.expand()}}catch(e){}
render();
</script>
</body>
</html>
<div class="card">
  <h3>📘 Grade 12 English Textbook</h3>
  <p>English စာအုပ် PDF အပြည့်အစုံ ဖတ်ရန်</p>
  <a href="Grade%2012%20English%20Textbook.pdf"
     target="_blank"
     class="next"
     style="display:block;text-align:center;text-decoration:none">
    📖 English PDF ဖတ်ရန်
  </a>
</div>

