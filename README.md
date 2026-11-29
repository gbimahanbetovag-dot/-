<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Планер">
<meta name="theme-color" content="#44688f">
<title>Планер Даулета</title>
<!-- Иконка для главного экрана -->
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%2344688f'/><path d='M28 52l15 15 30-32' stroke='%23f5e9d8' stroke-width='10' fill='none' stroke-linecap='round' stroke-linejoin='round'/></svg>">
<link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%2344688f'/><path d='M28 52l15 15 30-32' stroke='%23f5e9d8' stroke-width='10' fill='none' stroke-linecap='round' stroke-linejoin='round'/></svg>">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;700&family=Nunito:wght@500;700;800&display=swap">
<style>
:root{--bg:#e9eef5;--card:#ffffff;--ink:#26334a;--mute:#66728a;--line:#cfd8e4;--accent:#44688f;--accent-ink:#f5e9d8;--paper:#f2e2d2;--today:#e6a23c;--good:#4f9a7a}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#141a26;--card:#1d2535;--ink:#e6e9ef;--mute:#9aa5b8;--line:#33405a;--accent:#7ea3d0;--accent-ink:#14202f;--paper:#2a2e3a;--today:#e6a23c;--good:#6fc0a0}}
:root[data-theme="dark"]{--bg:#141a26;--card:#1d2535;--ink:#e6e9ef;--mute:#9aa5b8;--line:#33405a;--accent:#7ea3d0;--accent-ink:#14202f;--paper:#2a2e3a;--today:#e6a23c;--good:#6fc0a0}
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background-color:var(--bg);background-image:radial-gradient(circle at 15% -5%,color-mix(in srgb,var(--today) 22%,transparent),transparent 38%);color:var(--ink);font:500 15px/1.4 Nunito,system-ui,-apple-system,"Segoe UI",sans-serif}
button,input{font:inherit;color:inherit}
button{cursor:pointer}
.wrap{max-width:1200px;margin:0 auto;padding:0 16px}
header{text-align:center;padding:22px 0 10px}
h1{margin:0;display:flex;justify-content:center;align-items:flex-start;gap:6px;font:700 68px/1 Caveat,"Segoe Script",cursive;color:var(--accent)}
.nw{position:relative;min-width:80px;max-width:calc(100vw - 90px)}
.nw::after{content:attr(data-v) " ";display:block;overflow:hidden;padding:0 6px;border-bottom:2px solid transparent;white-space:pre;visibility:hidden}
.nw input{position:absolute;inset:0;width:100%;height:100%;padding:0 6px;border:0;border-bottom:2px dashed transparent;border-radius:0;background:transparent;color:inherit;font:inherit;text-align:center;outline:0}
.nw input:hover,.nw input:focus{border-bottom-color:var(--accent)}
.pen{padding-top:10px;font:700 22px/1 Nunito,system-ui,sans-serif;color:var(--mute);cursor:pointer}
.sub{margin:4px 0 12px;color:var(--mute)}
.st{display:inline-block;margin:0;background:var(--card);border:1px solid var(--line);border-radius:20px;padding:6px 14px;font-size:13px;color:var(--mute)}
.sy{margin:8px 0 0;font-size:12px;color:var(--mute)}
#chips{display:flex;gap:6px;overflow-x:auto;padding:4px 0 12px}
#chips button{flex:none;border:1px solid var(--line);background:var(--card);border-radius:20px;padding:6px 12px;font-weight:700;font-size:13px}
#cal{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:14px;padding-bottom:32px}
.mc{background:var(--card);border:1.5px solid var(--line);border-radius:20px;padding:12px}
.mc h2{margin:0 0 8px;text-align:center;font:700 32px/1.1 Caveat,"Segoe Script",cursive;color:var(--accent)}
.g{display:grid;grid-template-columns:repeat(7,1fr);gap:3px}
.wh{text-align:center;font-weight:800;font-size:12px;color:var(--mute);padding:2px 0}
.dc{display:flex;flex-direction:column;align-items:flex-start;gap:4px;min-height:54px;padding:5px 4px;border:1px solid var(--line);border-radius:10px;background:var(--bg);text-align:left}
.dc b{font-size:13px}
.we b{color:var(--accent)}
.top{display:flex;align-items:center;gap:4px}
.ring{position:relative;display:grid;place-items:center;width:15px;height:15px;border:1.5px solid var(--mute);border-radius:50%;font:800 10px/1 Nunito,system-ui,sans-serif}
.ring::before{content:"";position:absolute;inset:-7px}
.dots u{display:inline-block;width:5px;height:5px;margin-right:2px;border-radius:50%;background:var(--line)}
.dots u.on{background:var(--accent)}
.dc.ok .ring,.dc.ck .ring{background:var(--good);border-color:var(--good)}
.dc.ck .ring::after{content:"✓";color:var(--card)}
.dc.ck{background:color-mix(in srgb,var(--good) 16%,var(--bg))}
.dk{display:block;width:100%;margin:0 0 12px;padding:9px;border:1.5px dashed var(--accent);border-radius:12px;background:transparent;color:var(--accent);font-weight:800;font-size:14px}
.dk.on{border-style:solid;background:var(--accent);color:var(--accent-ink)}
.dc.now{outline:2.5px solid var(--today);outline-offset:1px}
.db{width:100%;margin-top:10px;padding:10px;border:1.5px dashed var(--accent);border-radius:12px;background:transparent;color:var(--accent);font-weight:800;font-size:14px}
.ov{position:fixed;inset:0;z-index:20;display:flex;align-items:center;justify-content:center;overflow:auto;background:rgba(10,14,22,.62);padding:calc(12px + env(safe-area-inset-top,0px)) 12px calc(12px + env(safe-area-inset-bottom,0px))}
.ov[hidden]{display:none}
.nav{display:flex;align-items:center;gap:8px;margin-bottom:8px}
.nav span{flex:1;text-align:center;font-weight:800}
.nav button{width:38px;height:38px;border:0;border-radius:50%;background:var(--card);font-size:20px;line-height:1}
.paper{width:min(440px,100%);max-height:100%;overflow:auto;padding:14px 18px 24px;border-radius:24px;background:var(--paper)}
.blob{width:fit-content;margin:6px auto 14px;padding:10px 34px 12px;border-radius:48% 52% 45% 55% / 62% 40% 60% 38%;background:var(--accent);color:var(--accent-ink);font:700 44px/1 Caveat,"Segoe Script",cursive}
.prog{height:8px;margin-bottom:6px;border-radius:8px;background:var(--line);overflow:hidden}
#pb{width:0;height:100%;background:var(--good);transition:width .3s}
#pt{margin:0 0 12px;text-align:center;font-size:13px;color:var(--mute)}
ol{margin:0;padding:0;list-style:none}
li{display:flex;align-items:flex-end;gap:12px;margin-bottom:10px}
.c{flex:none;width:30px;height:30px;border:2.5px solid var(--accent);border-radius:50%;background:transparent;display:grid;place-items:center}
li.ok .c{background:var(--accent)}
li.ok .c::after{content:"✓";color:var(--accent-ink);font-weight:800}
li input{flex:1;min-width:0;padding:4px 2px;border:0;border-bottom:2px solid var(--mute);background:transparent;font:500 22px/1.2 Caveat,"Segoe Script",cursive;outline:0}
li input:focus{border-bottom-color:var(--accent)}
li.ok input{text-decoration:line-through;opacity:.55}
.sheet{display:flex;flex-direction:column;width:min(1100px,100%);height:100%;padding:12px;border-radius:20px;background:var(--card)}
.tw{flex:1;overflow:auto;border:1px solid var(--line);border-radius:10px}
table{border-collapse:separate;border-spacing:0;font-size:12px}
th,td{border-right:1px solid var(--line);border-bottom:1px solid var(--line);padding:0}
th{position:sticky;z-index:1;padding:4px;background:var(--card);font-weight:800;min-width:54px}
thead tr:first-child th{top:0;height:28px}
thead tr:nth-child(2) th{top:28px}
.g0{background:color-mix(in srgb,#5b8fd0 22%,var(--card))}
.g1{background:color-mix(in srgb,#e6a23c 24%,var(--card))}
.g2{background:color-mix(in srgb,#4f9a7a 24%,var(--card))}
.g3{background:color-mix(in srgb,var(--mute) 20%,var(--card))}
th.d{left:0;z-index:3;min-width:62px;text-align:left;white-space:nowrap}
thead th.d{z-index:4;top:0}
td{height:1px}
.cl{position:relative;height:100%;min-width:54px}
.cl::after{content:attr(data-v) " ";display:block;padding:8px 3px;font:500 14px/18px Nunito,system-ui,sans-serif;text-align:center;white-space:pre-wrap;overflow-wrap:break-word;visibility:hidden}
.cl textarea{position:absolute;inset:0;width:100%;height:100%;margin:0;padding:8px 3px;border:0;border-radius:0;resize:none;overflow:hidden;background:transparent;color:inherit;font:500 14px/18px Nunito,system-ui,sans-serif;text-align:center;white-space:pre-wrap;overflow-wrap:break-word;outline:0}
.cl textarea:focus{background:color-mix(in srgb,var(--accent) 18%,transparent)}
td.nt .cl{min-width:160px}
td.nt .cl::after,td.nt .cl textarea{padding:8px 6px;text-align:left}
tr.we th.d,tr.we td{background:color-mix(in srgb,var(--accent) 9%,var(--card))}
tr.now th.d{box-shadow:inset 4px 0 var(--today)}
@media (max-width:420px){h1{font-size:58px}}
</style>
</head>
<body>
<div class="wrap">
<header><h1><span class="nw" id="nw" data-v="Даулет"><input id="nm" value="Даулет" maxlength="20" autocomplete="off" aria-label="Имя"></span><label class="pen" for="nm" title="Изменить имя">✎</label></h1><p class="sub">Планер: декабрь 2026 – декабрь 2030</p><p class="st" id="st"></p><p class="sy" id="sy">Записи сохраняются в браузере ✓</p></header>
<nav id="chips"></nav>
<main id="cal"></main>
</div>

<div class="ov" id="mt" hidden><div class="paper">
<div class="nav"><button id="tp" aria-label="Предыдущий день">‹</button><span id="td"></span><button id="tn" aria-label="Следующий день">›</button><button class="x" aria-label="Закрыть">✕</button></div>
<div class="blob">To Do list</div>
<button class="dk" id="dk"></button>
<div class="prog"><div id="pb"></div></div><p id="pt"></p>
<ol id="tl"></ol>
</div></div>

<div class="ov" id="md" hidden><div class="sheet">
<div class="nav"><button id="dp" aria-label="Предыдущий месяц">‹</button><span><span id="dh">Дневник Даулета</span><br><em id="dt"></em></span><button id="dnx" aria-label="Следующий месяц">›</button><button class="x" aria-label="Закрыть">✕</button></div>
<div class="tw"><table id="dtab"></table></div>
</div></div>

<script>
const MN=['Январь','Февраль','Март','Апрель','Май','Июнь','Июль','Август','Сентябрь','Октябрь','Ноябрь','Декабрь'];
const MG=['января','февраля','марта','апреля','мая','июня','июля','августа','сентября','октября','ноября','декабря'];
const WD=['Пн','Вт','Ср','Чт','Пт','Сб','Вс'];
const WF=['понедельник','вторник','среда','четверг','пятница','суббота','воскресенье'];
const $=s=>document.querySelector(s);
const pad=n=>String(n).padStart(2,'0');
const K=(y,m,d)=>y+'-'+pad(m+1)+'-'+pad(d);
const wd=(y,m,d)=>(new Date(y,m,d).getDay()+6)%7;
const mo=i=>[2026+Math.floor((11+i)/12),(11+i)%12];
const now=new Date(),TK=K(now.getFullYear(),now.getMonth(),now.getDate());
const LO=K(2026,11,1),HI=K(2030,11,31);
let S={t:{},d:{}};
try{const r=JSON.parse(localStorage.getItem('daulet-planner-v1'));if(r&&r.t&&r.d)S=r}catch(e){}
S.c=S.c||{};
const DEF_T=['Тренинг оқу','Инвестиция оқу','Үй жұмысын жасау','10 бет кітап оқу','Үй жинау','Тренировка','Душқа түсу','Не драчит','8 сағат ұйқы','2 сағаттан артық тел көрмеу','Ағылшын оқу'];
const DEFL=()=>DEF_T.map(t=>({t,d:false}));
const L=k=>S.t[k]||DEFL();
const mig=l=>{const o=DEF_T.length-1;if(l.length>o&&!l[o].t.trim()&&!l[o].d&&DEF_T.slice(0,o).every((t,i)=>l[i].t===t))l[o].t=DEF_T[o]};
Object.values(S.t).forEach(mig);
const save=()=>{try{localStorage.setItem('daulet-planner-v1',JSON.stringify(S))}catch(e){}};

let h='',c='';
for(let i=0;i<49;i++){
  const [y,m]=mo(i),n=new Date(y,m+1,0).getDate(),o=wd(y,m,1);
  let g=WD.map(w=>'<div class="wh">'+w+'</div>').join('')+'<span></span>'.repeat(o);
  for(let d=1;d<=n;d++){
    const k=K(y,m,d),w=(o+d-1)%7;
    g+='<button class="dc'+(w>4?' we':'')+(k===TK?' now':'')+'" data-k="'+k+'"><span class="top"><b>'+d+'</b><i class="ring"></i></span><span class="dots"><u></u><u></u><u></u></span></button>';
  }
  h+='<section class="mc" id="m'+i+'"><h2>'+MN[m]+' '+y+'</h2><div class="g">'+g+'</div><button class="db" data-m="'+i+'">Дневник за '+MN[m].toLowerCase()+'</button></section>';
  c+='<button data-go="'+i+'">'+MN[m].slice(0,3)+' '+String(y).slice(2)+'</button>';
}
$('#cal').innerHTML=h;$('#chips').innerHTML=c;

function paint(k){
  const e=$('.dc[data-k="'+k+'"]');if(!e)return;
  const l=L(k).filter(x=>x.t.trim()),dn=l.filter(x=>x.d).length;
  e.querySelectorAll('u').forEach((u,i)=>u.classList.toggle('on',l.length>0&&i<Math.ceil(dn/l.length*3)));
  e.classList.toggle('ok',l.length>0&&dn===l.length);
  e.classList.toggle('ck',!!S.c[k]);
}
function stats(){
  let b=0;
  for(const k in S.t)for(const x of S.t[k])if(x.t.trim()&&x.d)b++;
  const td=TK>=LO&&TK<=HI?L(TK).filter(x=>x.t.trim()):[],tn=td.filter(x=>x.d).length;
  $('#st').textContent=b||td.length?'Выполнено дел: '+b+(td.length?' · сегодня '+tn+' из '+td.length:''):'Нажми на день, чтобы открыть список дел';
}
document.querySelectorAll('.dc').forEach(e=>paint(e.dataset.k));stats();

const DEF='Даулет';
function gen(n){
  const l=n.slice(-1).toLowerCase(),p=n.slice(-2,-1).toLowerCase();
  if(!/[а-яёәіңғүұқөһ]/.test(l))return n;
  if(l==='а')return n.slice(0,-1)+(p&&'гкхжчшщ'.includes(p)?'и':'ы');
  if(l==='я')return n.slice(0,-1)+'и';
  if(l==='й'||l==='ь')return n.slice(0,-1)+'я';
  if('еёиоуыэюәіөүұ'.includes(l))return n;
  return n+'а';
}
const ttl=(w,n)=>/\s/.test(n)?w+' — '+n:w+' '+gen(n);
function titles(n){document.title=ttl('Планер',n);$('#dh').textContent=ttl('Дневник',n)}
function showName(){const n=S.n||DEF;$('#nm').value=n;$('#nw').dataset.v=n;titles(n)}
$('#nm').addEventListener('input',e=>{
  $('#nw').dataset.v=e.target.value;
  const n=e.target.value.trim();if(!n)return;
  S.n=n;save();titles(n);
});
$('#nm').addEventListener('change',()=>showName());
$('#nm').addEventListener('keydown',e=>{if(e.key==='Enter')e.target.blur()});
showName();

let tk='';
function prog(){
  const l=(S.t[tk]||[]).filter(x=>x.t.trim()),dn=l.filter(x=>x.d).length;
  $('#pb').style.width=l.length?dn/l.length*100+'%':'0';
  $('#pt').textContent=!l.length?'Впиши первое дело':dn===l.length?'Всё выполнено! 🎉':'Выполнено '+dn+' из '+l.length;
  paint(tk);stats();
}
function openT(k){
  tk=k;const [y,m,d]=k.split('-').map(Number);
  const l=S.t[k]=S.t[k]||DEFL();while(l.length<12)l.push({t:'',d:false});
  $('#td').textContent=d+' '+MG[m-1]+' '+y+', '+WF[wd(y,m-1,d)];
  $('#tl').innerHTML=l.map((x,i)=>'<li class="'+(x.d?'ok':'')+'"><button class="c" data-i="'+i+'" aria-label="Готово"></button><input data-i="'+i+'" maxlength="90"></li>').join('');
  $('#tl').querySelectorAll('input').forEach((e,i)=>e.value=l[i].t);
  dkSet();prog();$('#mt').hidden=false;
}
$('#tl').addEventListener('input',e=>{const i=e.target.dataset.i;if(i==null)return;S.t[tk][i].t=e.target.value;save();prog()});
$('#tl').addEventListener('click',e=>{
  const b=e.target.closest('.c');if(!b)return;
  const x=S.t[tk][b.dataset.i];x.d=!x.d;b.parentNode.classList.toggle('ok',x.d);save();prog();
});
function stepT(n){
  const [y,m,d]=tk.split('-').map(Number),t=new Date(y,m-1,d+n),k=K(t.getFullYear(),t.getMonth(),t.getDate());
  if(k>=LO&&k<=HI)openT(k);
}
$('#tp').onclick=()=>stepT(-1);$('#tn').onclick=()=>stepT(1);
function dkSet(){const on=!!S.c[tk],b=$('#dk');b.classList.toggle('on',on);b.textContent=on?'День отмечен ✓':'Отметить день галочкой'}
function tickDay(k){if(S.c[k])delete S.c[k];else S.c[k]=1;save();paint(k);dkSet()}
$('#dk').onclick=()=>tickDay(tk);

const G=[
 ['Инсулин',['Завтрак кор.','Завтрак продл.','Обед кор.','Ужин кор.','На ночь продл.']],
 ['Хлебные единицы',['Завтрак','2-й завтрак','Обед','Полдник','Ужин','2-й ужин']],
 ['Глюкоза крови',['Завтрак до','Завтрак 2 ч после','Обед до','Обед 2 ч после','Ужин до','Ужин 2 ч после','На ночь','3 ч','6 ч']],
 ['Примечания',['✎']]
];
let dm=0;
function openD(i){
  dm=i;const [y,m]=mo(i),n=new Date(y,m+1,0).getDate();
  $('#dt').textContent=MN[m]+' '+y;
  let t='<thead><tr><th class="d" rowspan="2">Дата</th>'+G.map((g,j)=>'<th class="g'+j+'" colspan="'+g[1].length+'">'+g[0]+'</th>').join('')+'</tr><tr>'+G.map((g,j)=>g[1].map(x=>'<th class="g'+j+'">'+x+'</th>').join('')).join('')+'</tr></thead><tbody>';
  for(let d=1;d<=n;d++){
    const k=K(y,m,d),w=wd(y,m,d);let r='',q=0;
    G.forEach((g,j)=>g[1].forEach(()=>{r+='<td'+(j===3?' class="nt"':'')+'><div class="cl"><textarea rows="1" data-dk="'+k+'" data-c="'+(q++)+'"></textarea></div></td>'}));
    t+='<tr class="'+(w>4?'we ':'')+(k===TK?'now':'')+'"><th class="d">'+d+' <small>'+WD[w]+'</small></th>'+r+'</tr>';
  }
  $('#dtab').innerHTML=t+'</tbody>';
  $('#dtab').querySelectorAll('textarea').forEach(e=>{const v=S.d[e.dataset.dk];if(v&&v[e.dataset.c])e.value=e.parentNode.dataset.v=v[e.dataset.c]});
  $('.tw').scrollTo(0,0);$('#md').hidden=false;
}
$('#dtab').addEventListener('input',e=>{
  const k=e.target.dataset.dk;if(!k)return;
  let v=e.target.value;if(v.includes('\n'))e.target.value=v=v.replace(/\s*\n\s*/g,' ');
  e.target.parentNode.dataset.v=v;
  (S.d[k]=S.d[k]||[])[e.target.dataset.c]=v;save();
});
$('#dtab').addEventListener('keydown',e=>{
  if(e.key!=='Enter'||e.isComposing||!e.target.dataset.dk)return;
  e.preventDefault();
  const r=e.target.closest('tr').nextElementSibling,c=e.target.closest('td').cellIndex;
  if(r&&r.cells[c]){const t=r.cells[c].querySelector('textarea');t.focus();t.setSelectionRange(t.value.length,t.value.length)}
});
$('#dp').onclick=()=>dm>0&&openD(dm-1);
$('#dnx').onclick=()=>dm<48&&openD(dm+1);

const closeAll=()=>document.querySelectorAll('.ov').forEach(o=>o.hidden=true);
document.addEventListener('click',e=>{
  const t=e.target;let b;
  if(t.closest('.ring')&&(b=t.closest('.dc')))tickDay(b.dataset.k);
  else if(b=t.closest('.dc'))openT(b.dataset.k);
  else if(b=t.closest('.db'))openD(+b.dataset.m);
  else if(b=t.closest('[data-go]'))$('#m'+b.dataset.go).scrollIntoView({behavior:'smooth'});
  else if(t.classList.contains('ov')||t.closest('.x'))closeAll();
});
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeAll()});
const ti=(now.getFullYear()-2026)*12+now.getMonth()-11;
if(ti>0&&ti<49)setTimeout(()=>$('#m'+ti).scrollIntoView(),0);
</script>
</body>
</html>
