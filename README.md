
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101a16">
<title>Дело №001 — Исчезновение данных</title>

<style>
:root{
 --bg:#0b1410;
 --panel:#15251d;
 --panel2:#1d3327;
 --green:#9bd6a7;
 --mint:#d2f3d6;
 --gold:#e5c27b;
 --red:#dc837b;
 --text:#f1f5ef;
 --muted:#a9bcb0;
 --line:#365443;
}
*{box-sizing:border-box}
body{
 margin:0;
 background:radial-gradient(ellipse at top,#294b37,#101a15 48%,#080e0b);
 color:var(--text);
 font:16px/1.5 system-ui,-apple-system,sans-serif;
 min-height:100vh;
}
button{font:inherit;cursor:pointer}
.wrap{max-width:900px;margin:auto;padding:16px 14px 40px}
header{
 display:flex;justify-content:space-between;
 align-items:center;gap:10px;
 color:var(--green);font-size:12px;
 letter-spacing:2px;font-weight:bold;
 margin-bottom:15px;
}
.music{
 background:#1b3024;color:var(--mint);
 border:1px solid var(--line);
 border-radius:30px;padding:8px 13px;
 font-size:13px;
}
.progress{
 height:6px;background:#25382c;
 border-radius:20px;overflow:hidden;margin-bottom:20px;
}
.bar{
 height:100%;width:0%;
 background:linear-gradient(90deg,#76bb88,#e1d59a);
 transition:.4s;
}
.panel,.hero{
 background:linear-gradient(145deg,#1b3025,#111e17);
 border:1px solid var(--line);
 border-radius:20px;padding:23px;
 box-shadow:0 15px 40px #0005;
}
.hero{text-align:center;padding:35px 22px}
h1{
 color:var(--mint);font-size:clamp(34px,8vw,57px);
 line-height:1.05;margin:15px 0;
}
h2{color:var(--mint);font-size:27px;line-height:1.2}
h3{color:var(--green)}
p{color:#dbe7de}
small,.muted{color:var(--muted)}
.stamp{
 display:inline-block;border:1px solid var(--green);
 color:var(--green);padding:5px 13px;
 border-radius:6px;letter-spacing:2px;font-size:12px;
}
.btn{
 background:linear-gradient(#a7ddb0,#65a77a);
 color:#102016;border:0;border-radius:12px;
 padding:13px 20px;font-weight:850;
 min-height:48px;
 box-shadow:0 4px 0 #315b40;
}
.btn:active{transform:translateY(2px)}
.btn.dark{
 background:#20392b;color:var(--mint);
 border:1px solid var(--line);box-shadow:none;
}
.btn.gold{background:var(--gold);color:#201b0e;box-shadow:none}
.row{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-top:18px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:20px 0}
.person,.evidence{
 background:#0d1912;border:1px solid var(--line);
 padding:15px;border-radius:14px;
}
.person .emoji{font-size:35px}
.person strong{display:block;color:var(--mint)}
.kicker{
 color:var(--gold);font-size:12px;
 text-transform:uppercase;letter-spacing:2px;font-weight:bold;
}
.fact{
 background:#101e16;border-left:3px solid var(--gold);
 border-radius:0 12px 12px 0;padding:14px;margin:15px 0;
}
.visual{
 background:#0b1710;border:1px solid #34513e;
 border-radius:15px;padding:17px;text-align:center;margin:15px 0;
}
.nodes{display:flex;justify-content:center;align-items:center;gap:7px;flex-wrap:wrap}
.node{
 background:#1c3a28;border:1px solid #78a984;
 padding:10px 12px;border-radius:9px;color:var(--mint);font-weight:bold;
}
.arrow{color:var(--gold);font-size:22px}
.question{font-size:21px;font-weight:bold;margin:20px 0}
.options{display:grid;gap:10px;margin:15px 0}
.option{
 display:flex;gap:12px;align-items:center;
 background:#102017;border:1px solid #385542;
 color:white;padding:13px;border-radius:12px;
 text-align:left;width:100%;
}
.option:disabled{opacity:1}
.option.correct{border-color:#86d99a;background:#1c3c28}
.option.wrong{border-color:var(--red);background:#3a2421}
.letter{
 background:#31513a;color:var(--mint);
 min-width:29px;height:29px;border-radius:8px;
 display:grid;place-items:center;font-weight:bold;
}
.feedback{
 padding:15px;background:#1d3b29;
 border:1px solid #669a70;border-radius:12px;margin:15px 0;
}
.feedback.bad{background:#382421;border-color:#a66a60}
.cards{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:10px;margin:15px 0;
}
.match-card{
 background:#13251a;border:1px solid #47634b;
 color:white;border-radius:13px;padding:15px 10px;
 min-height:105px;display:flex;flex-direction:column;
 align-items:center;justify-content:center;gap:5px;
 text-align:center;
}
.match-card .pic{font-size:30px}
.match-card.selected{border:2px solid var(--gold);background:#3a3420}
.match-card.matched{border:2px solid #7bc58a;background:#1d3a28}
.match-card:disabled{opacity:1}
.tilegrid{
 display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin:18px 0;
}
.tile{
 min-height:100px;border-radius:12px;
 background:#20372a;border:1px solid #63816b;
 color:var(--mint);font-size:26px;
}
.tile span{display:block;font-size:12px}
.tile.selected{border:2px solid var(--gold);background:#494025}
.slot{
 border:1px dashed #7b9b80;border-radius:10px;
 min-height:54px;padding:10px;margin:6px;
 color:var(--muted);text-align:center;
}
.slot.filled{background:#25432d;color:var(--mint);border-style:solid}
.meter{display:flex;justify-content:space-between;color:var(--muted);font-size:13px}
footer{display:flex;justify-content:space-between;color:var(--muted);font-size:12px;margin:15px 2px}
.hide{display:none!important}
@media(max-width:550px){
 .wrap{padding:12px 10px 30px}
 .panel,.hero{padding:18px 14px}
 .grid{grid-template-columns:1fr}
 .person{display:flex;align-items:center;gap:12px}
 .cards{gap:7px}
 .match-card{padding:10px 6px;font-size:13px}
 .tile{min-height:82px}
}
</style>
</head>

<body>
<div class="wrap">

<header>
 <span>◈ NIGHT ARCHIVE</span>
 <button class="music" id="musicBtn" onclick="toggleMusic()">♫ ВКЛЮЧИТЬ МУЗЫКУ</button>
</header>

<div class="progress"><div class="bar" id="bar"></div></div>
<main id="app"></main>

<footer>
 <span>ДЕТЕКТИВНОЕ УПРАВЛЕНИЕ</span>
 <span id="counter">0 / 11 улик</span>
</footer>

</div>

<script>
/* ==========================
   МУЗЫКА — ОРИГИНАЛЬНЫЙ САУНД
========================== */

let audioCtx=null;
let musicTimer=null;
let musicOn=false;
let noteIndex=0;

const melody=[110,130.81,164.81,146.83,110,164.81,196,146.83];
const bass=[55,65.41,49,58.27];

function playNote(freq,duration,volume,type="sine"){
 if(!audioCtx)return;
 const osc=audioCtx.createOscillator();
 const gain=audioCtx.createGain();
 osc.type=type;
 osc.frequency.value=freq;
 gain.gain.setValueAtTime(0.0001,audioCtx.currentTime);
 gain.gain.exponentialRampToValueAtTime(volume,audioCtx.currentTime+.1);
 gain.gain.exponentialRampToValueAtTime(0.0001,audioCtx.currentTime+duration);
 osc.connect(gain);
 gain.connect(audioCtx.destination);
 osc.start();
 osc.stop(audioCtx.currentTime+duration+.1);
}

function musicStep(){
 const i=noteIndex%melody.length;
 playNote(melody[i],2,.035,"triangle");
 if(i%2===0)playNote(bass[(i/2)%4],2.7,.045,"sine");
 if(i===4)playNote(440,1.3,.012,"sine");
 noteIndex++;
}

async function toggleMusic(){
 if(!audioCtx)audioCtx=new (window.AudioContext||window.webkitAudioContext)();
 if(audioCtx.state==="suspended")await audioCtx.resume();
 musicOn=!musicOn;
 if(musicOn){
  musicStep();
  musicTimer=setInterval(musicStep,1400);
 }else{
  clearInterval(musicTimer);
 }
 document.getElementById("musicBtn").textContent=
 musicOn?"♫ ВЫКЛЮЧИТЬ МУЗЫКУ":"♫ ВКЛЮЧИТЬ МУЗЫКУ";
}

/* ==========================
   УЧЕБНЫЕ ТЕМЫ
========================== */

const chapters=[
{
title:"Зачем программе память?",
room:"Кабинет владельца",
story:"Серверная особняка мигает красным. На экране написано: «Недостаточно ресурсов». Нужно выяснить, зачем программе нужна память.",
learn:"Память нужна программе для хранения данных и обеспечения её работы. В ней находятся данные, промежуточные результаты и информация, необходимая функциям.",
visual:"<div class='nodes'><span class='node'>ПРОГРАММА</span><span class='arrow'>⇄</span><span class='node'>ПАМЯТЬ</span><span class='arrow'>⇄</span><span class='node'>ДАННЫЕ</span></div>",
q:"Для чего программе нужна память?",
opts:["Чтобы экран был ярче","Чтобы хранить данные и обеспечивать работу программы","Чтобы машина быстрее ехала"],
a:1,
why:"Память — рабочее пространство программы. Без неё программа не сможет хранить необходимые данные."
},
{
title:"Четыре области памяти",
room:"Кабинет владельца",
story:"На столе лежит схема устройства программы. Четыре сектора подписаны разными названиями.",
learn:"Кодовая память содержит исполняемые инструкции. Глобальные и статические данные хранят переменные соответствующего типа. Стек используется для вызовов функций и автоматических локальных данных. Динамическая память — для объектов, выделяемых во время выполнения.",
visual:"<div class='nodes'><span class='node'>КОД</span><span class='node'>GLOBAL</span><span class='node'>STACK</span><span class='node'>HEAP</span></div>",
q:"Где хранится исполняемый код?",
opts:["В кодовой памяти","В стеке","В динамической памяти"],
a:0,
why:"Кодовая область содержит инструкции, которые выполняет процессор."
},
{
title:"Переменные и время жизни",
room:"Комната программиста",
story:"Переменная появилась при запуске функции и исчезла после её завершения.",
learn:"Глобальные и статические переменные существуют на протяжении работы программы. Автоматические локальные переменные обычно создаются при входе в блок или функцию и прекращают существование при выходе.",
visual:"<div class='nodes'><span class='node'>ВХОД</span><span class='arrow'>→</span><span class='node'>ПЕРЕМЕННАЯ</span><span class='arrow'>→</span><span class='node'>ВЫХОД</span></div>",
q:"Как называются такие локальные переменные?",
opts:["Статические","Автоматические","Кодовые"],
a:1,
why:"Автоматическая локальная переменная существует в пределах выполнения блока или функции."
},
{
title:"Динамическая память",
room:"Комната программиста",
story:"Архив получил объект неизвестного заранее размера. Программа запрашивает дополнительную память.",
learn:"Динамическая память выделяется во время выполнения программы. После успешного выделения программа получает указатель на область памяти. Когда область больше не нужна, её следует освободить.",
visual:"<div class='nodes'><span class='node'>ЗАПРОС</span><span class='arrow'>→</span><span class='node'>ВЫДЕЛЕНИЕ</span><span class='arrow'>→</span><span class='node'>УКАЗАТЕЛЬ</span></div>",
q:"Что получает программа после успешного выделения памяти?",
opts:["Указатель на область памяти","Готовый архив","Новый процессор"],
a:0,
why:"Указатель хранит адрес выделенной области памяти."
},
{
title:"Динамические структуры",
room:"Архив",
story:"Количество записей постоянно меняется: одни добавляются, другие удаляются.",
learn:"Динамические структуры данных позволяют изменять количество элементов во время выполнения программы. Их размер не обязательно задаётся заранее.",
visual:"<div class='nodes'><span class='node'>ЗАПИСЬ 1</span><span class='arrow'>→</span><span class='node'>ЗАПИСЬ 2</span><span class='arrow'>→</span><span class='node'>+ НОВАЯ</span></div>",
q:"Какое свойство характерно для динамической структуры?",
opts:["Размер всегда фиксирован","Количество элементов может изменяться","Она хранит только картинки"],
a:1,
why:"Главное свойство — возможность добавлять и удалять элементы во время работы программы."
},
{
title:"Узлы и связные списки",
room:"Архив",
story:"В архиве обнаружена цепочка цифровых записей. Каждая содержит данные и адрес следующей записи.",
learn:"Связный список состоит из узлов. Узел хранит данные и ссылку или указатель на другой узел. В односвязном списке есть ссылка на следующий элемент.",
visual:"<div class='nodes'><span class='node'>УЗЕЛ A</span><span class='arrow'>→</span><span class='node'>УЗЕЛ B</span><span class='arrow'>→</span><span class='node'>УЗЕЛ C</span></div>",
q:"Как называется отдельный элемент связного списка?",
opts:["Узел","Функция","Процессор"],
a:0,
why:"Узел — отдельный элемент списка, содержащий данные и ссылку на другой элемент."
},
{
title:"HEAD, TAIL и NULL",
room:"Серверная",
story:"Последняя запись в цепочке никуда не ведёт. В её поле следующего элемента указано NULL.",
learn:"HEAD указывает на начало списка. TAIL — на его конец, если такая ссылка предусмотрена. NULL означает отсутствие действительного адреса объекта.",
visual:"<div class='nodes'><span class='node'>HEAD</span><span class='arrow'>→</span><span class='node'>УЗЕЛ 1</span><span class='arrow'>→</span><span class='node'>УЗЕЛ 2</span><span class='arrow'>→</span><span class='node'>NULL</span></div>",
q:"Что означает NULL в поле next?",
opts:["Начало списка","Отсутствие следующего узла","Номер последнего узла"],
a:1,
why:"NULL означает, что ссылка не указывает на следующий объект."
},
{
title:"Односвязный и двусвязный списки",
room:"Серверная",
story:"Эксперт обнаружил структуру, в которой можно переходить как к предыдущей, так и к следующей записи.",
learn:"Односвязный список содержит ссылки на следующие узлы. Двусвязный список содержит ссылки на предыдущий и следующий узлы.",
visual:"<div class='nodes'><span class='node'>УЗЕЛ A</span><span class='arrow'>⇄</span><span class='node'>УЗЕЛ B</span><span class='arrow'>⇄</span><span class='node'>УЗЕЛ C</span></div>",
q:"Какой это список?",
opts:["Односвязный","Двусвязный","Стек"],
a:1,
why:"Двусвязный список позволяет двигаться в обе стороны."
},
{
title:"Стек и LIFO",
room:"Диспетчерская гаража",
story:"В журнале команд последняя добавленная операция оказалась первой при извлечении.",
learn:"Стек работает по принципу LIFO — Last In, First Out. Push добавляет элемент, pop извлекает верхний элемент, peek или top показывает верхний элемент.",
visual:"<div class='nodes'><span class='node'>A</span><span class='arrow'>↓</span><span class='node'>B</span><span class='arrow'>↓</span><span class='node'>C</span></div><p>Первым извлекается C.</p>",
q:"Какой принцип использует стек?",
opts:["FIFO","LIFO","Случайный порядок"],
a:1,
why:"Последний добавленный элемент извлекается первым."
},
{
title:"Очередь и FIFO",
room:"Диспетчерская гаража",
story:"Автомобили в гараже обслуживаются в порядке прибытия.",
learn:"Очередь работает по принципу FIFO — First In, First Out. Enqueue добавляет элемент в конец, dequeue извлекает из начала.",
visual:"<div class='nodes'><span class='node'>A</span><span class='arrow'>→</span><span class='node'>B</span><span class='arrow'>→</span><span class='node'>C</span></div><p>Первым извлекается A.</p>",
q:"Какой принцип использует очередь?",
opts:["LIFO","FIFO","Случайный порядок"],
a:1,
why:"Первым извлекается тот элемент, который был добавлен раньше остальных."
},
{
title:"Стек против очереди",
room:"Диспетчерская гаража",
story:"Ты обнаружил две системы обработки данных. Одна снимает самый новый элемент, другая — самый старый.",
learn:"Стек использует LIFO. Очередь использует FIFO. Важно понимать порядок добавления и извлечения элементов.",
visual:"<div class='nodes'><span class='node'>СТЕК / LIFO</span><span class='node'>ОЧЕРЕДЬ / FIFO</span></div>",
q:"Как правильно сопоставить структуры?",
opts:["Стек — FIFO, очередь — LIFO","Стек — LIFO, очередь — FIFO","Обе — FIFO"],
a:1,
why:"Стек — последний вошёл, первый вышел. Очередь — первый вошёл, первый вышел."
}
];

let index=0,score=0,solved=0,answered=false;
const app=document.getElementById("app");

function update(){
 document.getElementById("bar").style.width=(solved/chapters.length*100)+"%";
 document.getElementById("counter").textContent=solved+" / 11 улик";
}

function home(){
 app.innerHTML=`
 <section class="hero">
 <div class="stamp">СЕКРЕТНЫЙ АРХИВ</div>
 <p class="kicker">ДЕТЕКТИВНОЕ РАССЛЕДОВАНИЕ</p>
 <h1>ДЕЛО №001<br>ИСЧЕЗНОВЕНИЕ ДАННЫХ</h1>
 <p>Из цифрового архива миллионера исчезли секретные данные и коды от редких спортивных автомобилей.</p>
 <p>Тебе предстоит восстановить архив, изучить улики и найти виновника.</p>
 <div class="grid">
  <div class="person"><div class="emoji">🗝️</div><strong>АРТУР</strong><small>Дворецкий · FIFO</small></div>
  <div class="person"><div class="emoji">💻</div><strong>МАРК</strong><small>Программист · LIFO</small></div>
  <div class="person"><div class="emoji">🚘</div><strong>ЛЕО</strong><small>Водитель · списки</small></div>
 </div>
 <p class="muted">11 учебных улик · 3 головоломки · финальное дело</p>
 <div class="row"><button class="btn" onclick="start()">НАЧАТЬ РАССЛЕДОВАНИЕ →</button></div>
 </section>
 <section class="panel" style="margin-top:13px">
 <h3>Твои инструменты</h3>
 <p>🔍 Изучай улики</p>
 <p>🧩 Собирай схемы</p>
 <p>🃏 Сопоставляй карточки</p>
 <p>🔐 Открывай секретные данные</p>
 <p>🎵 Включай атмосферную музыку</p>
 </section>`;
 update();
}

function start(){
 index=0;score=0;solved=0;
 renderChapter();
}

function renderChapter(){
 answered=false;
 const c=chapters[index];
 app.innerHTML=`
 <section class="panel">
 <div class="kicker">УЛИКА ${index+1} / 11 · ${c.room}</div>
 <h2>${c.title}</h2>
 <p>${c.story}</p>
 <div class="fact"><strong>ДОСЬЕ ДЕТЕКТИВА</strong><br>${c.learn}</div>
 <div class="visual">${c.visual}</div>
 <div class="question">${c.q}</div>
 <div class="options">
 ${c.opts.map((o,i)=>`
 <button class="option" onclick="answer(${i})">
 <span class="letter">${String.fromCharCode(65+i)}</span>${o}
 </button>`).join("")}
 </div>
 <div id="feedback"></div>
 <div class="meter"><span>Счёт: ${score}</span><span>${index+1} / 11</span></div>
 </section>`;
 update();
}

function answer(n){
 if(answered)return;
 const c=chapters[index];
 const buttons=[...document.querySelectorAll(".option")];
 buttons.forEach((b,i)=>{
  b.disabled=true;
  if(i===c.a)b.classList.add("correct");
  if(i===n&&n!==c.a)b.classList.add("wrong");
 });
 const f=document.getElementById("feedback");
 if(n===c.a){
  answered=true;score+=10;solved++;
  f.innerHTML=`
  <div class="feedback">
  <strong>✓ УЛИКА НАЙДЕНА!</strong>
  ${c.why}
  <div class="row"><button class="btn" onclick="next()">ДАЛЬШЕ →</button></div>
  </div>`;
 }else{
  f.innerHTML=`
  <div class="feedback bad">
  <strong>✕ Не совсем верно.</strong>
  ${c.why}
  <div class="row"><button class="btn dark" onclick="retry()">ПОПРОБОВАТЬ ЕЩЁ</button></div>
  </div>`;
 }
 update();
}

function retry(){
 document.getElementById("feedback").innerHTML="";
 document.querySelectorAll(".option").forEach(b=>{
  b.disabled=false;b.classList.remove("correct","wrong");
 });
}

function next(){
 if(index<chapters.length-1){
  index++;renderChapter();
 }else{
  matchingGame();
 }
}

/* ==========================
   ИГРА 1. СОПОСТАВЛЕНИЕ
========================== */

const pairs=[
 {pic:"🧠",name:"ПАМЯТЬ",desc:"Место хранения данных программы"},
 {pic:"📍",name:"УКАЗАТЕЛЬ",desc:"Хранит адрес области памяти"},
 {pic:"🔗",name:"УЗЕЛ",desc:"Элемент связного списка"},
 {pic:"🏁",name:"NULL",desc:"Отсутствие следующего адреса"},
 {pic:"📚",name:"СТЕК",desc:"Структура с принципом LIFO"},
 {pic:"🚘",name:"ОЧЕРЕДЬ",desc:"Структура с принципом FIFO"}
];

let selectedCard=null,matchedPairs=[];

function matchingGame(){
 selectedCard=null;matchedPairs=[];
 const shuffled=[...pairs].sort(()=>Math.random()-.5);
 const left=shuffled.map((p,i)=>({id:i,pic:p.pic,name:p.name}));
 const right=shuffled.map((p,i)=>({id:i,desc:p.desc}));
 right.sort(()=>Math.random()-.5);
 const cards=[
  ...left.map(p=>({side:"left",id:p.id,text:p.name,pic:p.pic})),
  ...right.map(p=>({side:"right",id:p.id,text:p.desc,pic:"❔"}))
 ].sort(()=>Math.random()-.5);
 window.matchCards=cards;
 app.innerHTML=`
 <section class="panel">
 <div class="kicker">ГОЛОВОЛОМКА №1 · АРХИВ</div>
 <h2>Секретные карточки</h2>
 <p>Архив повреждён. Сопоставь каждое изображение с правильным определением.</p>
 <div class="fact">Нажми сначала на карточку с картинкой, а затем на соответствующее описание.</div>
 <div class="cards">
 ${cards.map((c,i)=>`
 <button class="match-card" id="card${i}" onclick="selectMatch(${i})">
 <span class="pic">${c.pic}</span>${c.text}
 </button>`).join("")}
 </div>
 <div id="matchFeedback"></div>
 <p class="muted">Совпадений: <span id="matchCount">0</span> / 6</p>
 </section>`;
}

function selectMatch(i){
 const c=window.matchCards[i];
 if(matchedPairs.includes(c.id))return;
 if(selectedCard===null){
  if(c.side!=="left"){
   document.getElementById("matchFeedback").innerHTML="<p class='muted'>Сначала выбери карточку с изображением.</p>";
   return;
  }
  selectedCard=i;
  document.getElementById("card"+i).classList.add("selected");
  return;
 }
 const first=window.matchCards[selectedCard];
 if(c.side==="left"){
  document.getElementById("card"+selectedCard).classList.remove("selected");
  selectedCard=i;
  document.getElementById("card"+i).classList.add("selected");
  return;
 }
 if(first.id===c.id){
  matchedPairs.push(c.id);
  document.getElementById("card"+selectedCard).classList.remove("selected");
  document.getElementById("card"+selectedCard).classList.add("matched");
  document.getElementById("card"+i).classList.add("matched");
  document.getElementById("card"+selectedCard).disabled=true;
  document.getElementById("card"+i).disabled=true;
  document.getElementById("matchFeedback").innerHTML="<div class='feedback'>✓ Правильное совпадение!</div>";
  document.getElementById("matchCount").textContent=matchedPairs.length;
 }else{
  document.getElementById("matchFeedback").innerHTML="<div class='feedback bad'>Не совпадает. Вспомни назначение понятия.</div>";
  document.getElementById("card"+selectedCard).classList.remove("selected");
 }
 selectedCard=null;
 if(matchedPairs.length===6){
  document.getElementById("matchFeedback").innerHTML=
  "<div class='feedback'><strong>✓ ВСЕ КАРТОЧКИ СОБРАНЫ!</strong>Ты восстановил словарь цифрового архива.<div class='row'><button class='btn' onclick='listGame()'>СЛЕДУЮЩАЯ ГОЛОВОЛОМКА →</button></div></div>";
 }
}

/* ==========================
   ИГРА 2. КОНСТРУКТОР СПИСКА
========================== */

let listOrder=[],listSelected=null;
const listParts=[
 {id:"head",pic:"🚩",name:"HEAD",desc:"Начало списка"},
 {id:"one",pic:"📦",name:"Узел 1",desc:"Первый элемент"},
 {id:"two",pic:"📦",name:"Узел 2",desc:"Второй элемент"},
 {id:"three",pic:"📦",name:"Узел 3",desc:"Последний элемент"},
 {id:"null",pic:"🏁",name:"NULL",desc:"Следующего узла нет"}
];

function listGame(){
 listOrder=[];listSelected=null;
 const shuffled=[...listParts].sort(()=>Math.random()-.5);
 window.listShuffled=shuffled;
 app.innerHTML=`
 <section class="panel">
 <div class="kicker">ГОЛОВОЛОМКА №2 · СЕРВЕРНАЯ</div>
 <h2>Собери односвязный список</h2>
 <p>Система потеряла порядок элементов. Собери цепочку от начала до конца.</p>
 <div class="fact">Подсказка: HEAD указывает на первый узел, а NULL обозначает отсутствие следующего узла.</div>
 <p><strong>Детали конструктора:</strong></p>
 <div class="cards">
 ${shuffled.map((p,i)=>`
 <button class="match-card" id="part${i}" onclick="choosePart(${i})">
 <span class="pic">${p.pic}</span><b>${p.name}</b><small>${p.desc}</small>
 </button>`).join("")}
 </div>
 <h3>Твоя цепочка:</h3>
 <div id="slots">
 ${listParts.map((p,i)=>`<div class="slot" id="slot${i}">Позиция ${i+1}</div>`).join("")}
 </div>
 <div id="listFeedback"></div>
 <div class="row"><button class="btn dark" onclick="resetList()">СБРОСИТЬ</button></div>
 </section>`;
}

function choosePart(i){
 const p=window.listShuffled[i];
 if(listOrder.includes(p.id))return;
 if(listOrder.length>=5)return;
 listOrder.push(p.id);
 document.getElementById("part"+i).disabled=true;
 document.getElementById("part"+i).classList.add("matched");
 const slot=document.getElementById("slot"+(listOrder.length-1));
 slot.textContent=p.pic+" "+p.name;
 slot.classList.add("filled");
 if(listOrder.length===5){
  const correct=["head","one","two","three","null"];
  const good=listOrder.every((v,i)=>v===correct[i]);
  document.getElementById("listFeedback").innerHTML=good?
  `<div class="feedback"><strong>✓ ЦЕПОЧКА ВОССТАНОВЛЕНА!</strong>Ты правильно собрал структуру связного списка.<div class="row"><button class="btn" onclick="puzzleGame()">К СЛЕДУЮЩЕЙ УЛИКЕ →</button></div></div>`:
  `<div class="feedback bad"><strong>Цепочка нарушена!</strong>Проверь, что HEAD стоит первым, а NULL — последним.<div class="row"><button class="btn dark" onclick="resetList()">СОБРАТЬ ЕЩЁ РАЗ</button></div></div>`;
 }
}

function resetList(){listGame()}

/* ==========================
   ИГРА 3. ПАЗЛ
========================== */

const puzzleCorrect=["🗝️","💻","📦","🔗","🚘","🔐"];
let puzzleTiles=[],puzzleSelected=null;

function puzzleGame(){
 puzzleTiles=[...puzzleCorrect].sort(()=>Math.random()-.5);
 puzzleSelected=null;
 drawPuzzle();
}

function drawPuzzle(){
 app.innerHTML=`
 <section class="panel">
 <div class="kicker">ГОЛОВОЛОМКА №3 · СЕКРЕТНЫЙ СЕЙФ</div>
 <h2>Восстанови картину расследования</h2>
 <p>Фрагменты секретной схемы перемешались. Расставь их в правильной последовательности.</p>
 <div class="fact">Правильный порядок: ключ от особняка → программист → данные → связь узлов → автомобиль → сейф.</div>
 <div class="tilegrid">
 ${puzzleTiles.map((t,i)=>`
 <button class="tile ${puzzleSelected===i?'selected':''}" onclick="tileClick(${i})">
 ${t}<span>ФРАГМЕНТ ${i+1}</span>
 </button>`).join("")}
 </div>
 <p class="muted">Чтобы поменять два фрагмента местами, нажми на них по очереди.</p>
 <div id="puzzleFeedback"></div>
 <div class="row">
 <button class="btn dark" onclick="puzzleGame()">ПЕРЕМЕШАТЬ</button>
 <button class="btn" onclick="checkPuzzle()">ПРОВЕРИТЬ ПАЗЛ</button>
 </div>
 </section>`;
}

function tileClick(i){
 if(puzzleSelected===null){puzzleSelected=i;}
 else{
  [puzzleTiles[puzzleSelected],puzzleTiles[i]]=
  [puzzleTiles[i],puzzleTiles[puzzleSelected]];
  puzzleSelected=null;
 }
 drawPuzzle();
}

function checkPuzzle(){
 const good=puzzleTiles.every((v,i)=>v===puzzleCorrect[i]);
 document.getElementById("puzzleFeedback").innerHTML=good?
 `<div class="feedback"><strong>✓ ПАЗЛ СОБРАН!</strong>Секретная схема восстановлена. Последняя часть расследования открыта.<div class="row"><button class="btn" onclick="stackGame()">ПРОВЕРИТЬ СТЕК И ОЧЕРЕДЬ →</button></div></div>`:
 `<div class="feedback bad">Пока не получилось. Сверь порядок фрагментов с подсказкой и попробуй снова.</div>`;
}

/* ==========================
   ИГРА 4. СТЕК И ОЧЕРЕДЬ
========================== */

function stackGame(){
 app.innerHTML=`
 <section class="panel">
 <div class="kicker">ГОЛОВОЛОМКА №4 · ДИСПЕТЧЕРСКАЯ</div>
 <h2>Две системы — два порядка</h2>
 <p>В серверной обнаружены две системы. Разложи элементы в правильной последовательности извлечения.</p>
 <div class="fact"><b>СТЕК LIFO</b><br>Последний добавленный извлекается первым.<br><br><b>ОЧЕРЕДЬ FIFO</b><br>Первый добавленный извлекается первым.</div>
 <h3>Система А — стек</h3>
 <p>Элементы добавляли в порядке A, затем B, затем C. В каком порядке они выйдут?</p>
 <div class="options" id="stackOptions">
 ${["A → B → C","C → B → A","B → A → C"].map((x,i)=>`<button class="option" onclick="checkOrder('stack',${i})">${x}</button>`).join("")}
 </div>
 <div id="stackFeedback"></div>
 <h3>Система Б — очередь</h3>
 <p>Элементы добавляли в порядке A, затем B, затем C. В каком порядке они выйдут?</p>
 <div class="options" id="queueOptions">
 ${["C → B → A","B → C → A","A → B → C"].map((x,i)=>`<button class="option" onclick="checkOrder('queue',${i})">${x}</button>`).join("")}
 </div>
 <div id="queueFeedback"></div>
 </section>`;
}

let stackSolved=false,queueSolved=false;

function checkOrder(type,n){
 const isStack=type==="stack";
 const good=isStack?n===1:n===2;
 const id=isStack?"stackFeedback":"queueFeedback";
 const box=document.getElementById(id);
 if(good){
  if(isStack)stackSolved=true;else queueSolved=true;
  box.innerHTML="<div class='feedback'>✓ Верно! Ты правильно определил порядок.</div>";
  const opts=document.getElementById(isStack?"stackOptions":"queueOptions");
  opts.querySelectorAll("button").forEach(b=>b.disabled=true);
 }else{
  box.innerHTML="<div class='feedback bad'>Неверно. Вспомни различие LIFO и FIFO.</div>";
 }
 if(stackSolved&&queueSolved){
  box.innerHTML+="<div class='feedback'><strong>✓ ОБЕ СИСТЕМЫ РАСШИФРОВАНЫ!</strong><div class='row'><button class='btn' onclick='finalCase()'>ОТКРЫТЬ ФИНАЛЬНОЕ ДЕЛО →</button></div></div>";
 }
}

/* ==========================
   ФИНАЛЬНОЕ РАССЛЕДОВАНИЕ
========================== */

function finalCase(){
 app.innerHTML=`
 <section class="panel">
 <div class="stamp">ФИНАЛЬНОЕ РАССЛЕДОВАНИЕ</div>
 <h2>Кто похитил цифровой архив?</h2>
 <p>Все улики собраны. Осталось установить виновника.</p>
 <div class="fact">
 <b>УЛИКА №1</b><br>Преступник имел доступ к серверной.<br><br>
 <b>УЛИКА №2</b><br>Он работал с программным кодом.<br><br>
 <b>УЛИКА №3</b><br>В журнале обнаружены операции со стеком LIFO.
 </div>
 <div class="grid">
 <button class="person" onclick="accuse('Артур')"><div class="emoji">🗝️</div><strong>АРТУР</strong><small>Дворецкий</small></button>
 <button class="person" onclick="accuse('Марк')"><div class="emoji">💻</div><strong>МАРК</strong><small>Программист</small></button>
 <button class="person" onclick="accuse('Лео')"><div class="emoji">🚘</div><strong>ЛЕО</strong><small>Водитель</small></button>
 </div>
 <div id="finalFeedback"></div>
 </section>`;
 stackSolved=false;queueSolved=false;
}

function accuse(name){
 const f=document.getElementById("finalFeedback");
 if(name==="Марк"){
  score+=20;
  f.innerHTML=`
  <div class="feedback">
  <h2>✓ ДЕЛО РАСКРЫТО!</h2>
  Виновник — Марк. Он имел доступ к серверной и работал с программой. Улики указывают на него.
  <h2>ДЕЛО ЗАКРЫТО.</h2>
  Архив восстановлен. Ты разобрался в устройстве памяти и динамических структур данных.
  <p><b>Итоговый счёт: ${score} очков</b></p>
  <div class="row"><button class="btn" onclick="certificate()">ПОЛУЧИТЬ ОТЧЁТ</button></div>
  </div>`;
 }else{
  f.innerHTML=`
  <div class="feedback bad">
  Подозрение не подтвердилось. Вспомни, кто работал с кодом и серверной, а в деле фигурировал стек LIFO.
  </div>`;
 }
}

function certificate(){
 app.innerHTML=`
 <section class="hero">
 <div class="stamp">АРХИВ ВОССТАНОВЛЕН</div>
 <h1>ДЕЛО<br>ЗАКРЫТО</h1>
 <p>Ты успешно завершил расследование!</p>
 <div class="fact" style="text-align:left">
 <b>ОТЧЁТ ДЕТЕКТИВА</b><br>
 Изучено 11 тем по информатике.<br>
 Собрано карточек: 6.<br>
 Восстановлен связный список.<br>
 Собран секретный пазл.<br>
 Разобраны стек и очередь.<br>
 Виновник: Марк.<br><br>
 <b>Итоговый счёт: ${score}</b>
 </div>
 <h3>«Отличная работа, детектив!»</h3>
 <div class="row">
 <button class="btn" onclick="home()">НАЧАТЬ ЗАНОВО</button>
 </div>
 </section>`;
}

home();
</script>
</body>
</html>
