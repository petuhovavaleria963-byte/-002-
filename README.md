
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Дело №001 — Детектив</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#0a120e;color:#edf5ed;
 font:16px/1.5 system-ui,sans-serif;
 background-image:radial-gradient(ellipse at top,#294633,#0a120e 65%);
}
main{max-width:900px;margin:auto;padding:16px}
header{display:flex;justify-content:space-between;align-items:center;color:#a8d7ad;font-size:12px;letter-spacing:2px;margin-bottom:15px}
button{cursor:pointer;font:inherit}
button:disabled{opacity:.35;cursor:not-allowed}
.music,.secondary{
 background:#21392a;color:#d9f3dc;border:1px solid #496a50;
 padding:10px 14px;border-radius:12px
}
.panel,.hero{
 background:#17271d;border:1px solid #41604a;
 border-radius:18px;padding:22px;margin-bottom:14px;
 box-shadow:0 12px 30px #0005
}
.hero{text-align:center;padding:35px 20px}
h1{font-size:clamp(35px,8vw,60px);line-height:1.05;color:#d8f1dc}
h2{color:#c6ebcd}
h3{color:#a7d7ad}
p{color:#d5e2d7}
small,.muted{color:#a9b9ae}
.btn{
 background:linear-gradient(#b8e4bc,#72b783);
 color:#102016;border:0;border-radius:11px;
 padding:13px 18px;font-weight:850;margin:4px;
 box-shadow:0 4px 0 #315b40
}
.row{display:flex;justify-content:center;flex-wrap:wrap;gap:8px;margin-top:16px}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.card{
 background:#101c14;border:1px solid #49634e;
 border-radius:13px;padding:15px;color:white;text-align:left;
}
.room{min-height:110px}
.emoji{font-size:30px;display:block}
.fact{background:#101b14;border-left:3px solid #dfc17d;padding:14px;margin:14px 0;border-radius:8px}
.options{display:grid;gap:9px;margin:15px 0}
.option{
 background:#102017;border:1px solid #45614b;color:white;
 border-radius:12px;padding:13px;text-align:left
}
.option.good{background:#1b3d28;border-color:#85d49a}
.option.bad{background:#452522;border-color:#df8279}
.feedback{background:#1c3b28;border:1px solid #79ae81;padding:14px;border-radius:12px;margin:12px 0}
.feedback.bad{background:#402622;border-color:#d17b70}
.diagram{display:flex;justify-content:center;align-items:center;gap:7px;flex-wrap:wrap;background:#0c1710;padding:16px;border-radius:12px;margin:15px 0}
.node{background:#284b32;border:1px solid #84ad88;padding:9px 12px;border-radius:8px;color:#e0f3e1}
.progress{height:6px;background:#29392e;border-radius:20px;margin-bottom:15px}
.fill{height:100%;background:#a5d9a8;width:0%;border-radius:20px}
.matchgrid,.pieces,.puzzle{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin:15px 0}
.match{
 min-height:105px;background:#14251a;border:1px solid #56705a;
 border-radius:12px;color:white;padding:10px;text-align:center
}
.match .emoji{font-size:28px}
.selected{border:2px solid #e8ca80!important}
.done{background:#1d4029!important;border-color:#91d59b!important}
.piece,.tile{
 background:#294831;border:1px solid #78987c;
 color:white;border-radius:10px;min-height:75px;
 font-size:22px
}
.slot{
 border:1px dashed #829c85;border-radius:10px;
 min-height:60px;padding:7px;text-align:center;
 display:grid;place-items:center;color:#b8c9bc
}
.slot.full{background:#25442d;border-style:solid}
.slots{display:grid;grid-template-columns:repeat(5,1fr);gap:5px;margin:15px 0}
.tile{aspect-ratio:1;font-size:26px}
.tile.blank{background:#0b130e;border-style:dashed}
.inventory{display:flex;flex-wrap:wrap;gap:6px}
.tag{background:#294731;border:1px solid #587b60;padding:6px 10px;border-radius:20px;font-size:12px}
footer{display:flex;justify-content:space-between;color:#91a698;font-size:12px;margin:15px 0}
@media(max-width:550px){
 main{padding:10px}.panel{padding:15px}
 .grid{grid-template-columns:1fr}
 .slots{gap:3px}
 .slot{font-size:10px;min-height:55px}
}
</style>
</head>
<body>
<main>
<header>
 <b>NIGHT ARCHIVE · CASE 001</b>
 <button class="music" onclick="music()">♫ МУЗЫКА</button>
</header>
<div class="progress"><div class="fill" id="bar"></div></div>
<div id="app"></div>
<footer><span>ДЕТЕКТИВНОЕ УПРАВЛЕНИЕ</span><span id="stats">0 очков</span></footer>
</main>

<script>
const app=document.getElementById('app');
let score=0,clues=[],selected=null,matched=[],list=[],tiles=[],sound=false,ctx,timer;

function update(){
 document.getElementById('stats').textContent=score+' очков · '+clues.length+' улик';
 document.getElementById('bar').style.width=Math.min(100,clues.length/15*100)+'%';
}
function clue(s){if(!clues.includes(s))clues.push(s);update()}
function reward(n=10){score+=n;update()}
function page(k,t,b){
 app.innerHTML=`<section class="panel"><small>${k}</small><h2>${t}</h2>${b}</section>`;
}
function music(){
 if(!ctx)ctx=new(window.AudioContext||window.webkitAudioContext)();
 if(ctx.state==='suspended')ctx.resume();
 sound=!sound;
 if(sound){
  let i=0,notes=[110,130,165,146,98,146,175,130];
  function step(){
   if(!sound)return;
   let o=ctx.createOscillator(),g=ctx.createGain();
   o.type='triangle';o.frequency.value=notes[i++%notes.length];
   g.gain.setValueAtTime(.0001,ctx.currentTime);
   g.gain.exponentialRampToValueAtTime(.025,ctx.currentTime+.1);
   g.gain.exponentialRampToValueAtTime(.0001,ctx.currentTime+1);
   o.connect(g);g.connect(ctx.destination);o.start();o.stop(ctx.currentTime+1.1);
  }
  step();timer=setInterval(step,1200);
 }else clearInterval(timer);
 document.querySelector('.music').textContent=sound?'♫ ВЫКЛЮЧИТЬ':'♫ МУЗЫКА';
}
function intro(){
 app.innerHTML=`
 <section class="hero">
 <div>🏛️ 🔎 🗝️</div>
 <small>ЗАСЕКРЕЧЕННОЕ РАССЛЕДОВАНИЕ</small>
 <h1>ДЕЛО №001<br>ИСЧЕЗНОВЕНИЕ ДАННЫХ</h1>
 <p>Из цифрового архива миллионера исчезли секретные данные и коды от редких спортивных автомобилей.</p>
 <p>Тебе предстоит исследовать особняк, восстановить архив и вычислить преступника.</p>
 <div class="grid">
  <div class="card"><span class="emoji">🗝️</span><b>АРТУР</b><small>Дворецкий</small></div>
  <div class="card"><span class="emoji">💻</span><b>МАРК</b><small>Программист</small></div>
  <div class="card"><span class="emoji">🚘</span><b>ЛЕО</b><small>Водитель</small></div>
 </div>
 <div class="row">
 <button class="btn" onclick="hub()">НАЧАТЬ РАССЛЕДОВАНИЕ →</button>
 <button class="secondary" onclick="guide()">ПРАВИЛА И ПРОХОЖДЕНИЕ</button>
 </div></section>`;
 update();
}
function hub(){
 page('КАРТА ОСОБНЯКА','Выбери, куда отправиться',`
 <p>Исследуй комнаты в любом порядке. В каждой находятся задания и секретные улики.</p>
 <div class="grid">
 ${[
 ['🗄️','Кабинет','lesson(0)'],['💻','Комната программиста','lesson(1)'],
 ['📦','Динамическая память','lesson(2)'],['🧩','Комната карточек','matchGame()'],
 ['🔗','Серверная','listGame()'],['🧠','Комната указателей','lesson(3)'],
 ['🚘','Диспетчерская','stackGame()'],['🔐','Секретный сейф','puzzleGame()'],
 ['📜','Архив структур','lesson(4)'],['🕵️','Комната допросов','finalGame()']
 ].map(x=>`<button class="card room" onclick="${x[2]}"><span class="emoji">${x[0]}</span><b>${x[1]}</b><small>Открыть локацию →</small></button>`).join('')}
 </div>
 <div class="fact"><b>ИНВЕНТАРЬ</b><div class="inventory">${clues.length?clues.map(x=>`<span class="tag">${x}</span>`).join(''):'Пока пусто. Найди первые улики!'}</div></div>
 <div class="row"><button class="secondary" onclick="guide()">ЖУРНАЛ ПРОХОЖДЕНИЯ</button></div>
 `);
}
const lessons=[
['Управление памятью','Память необходима программе для хранения данных и обеспечения её работы. Управление памятью включает выделение, использование и освобождение памяти.','Зачем программе нужна память?',['Чтобы экран был ярче','Чтобы хранить данные и обеспечивать работу программы','Чтобы машина ехала быстрее'],1,'Память программы — это рабочее пространство, в котором находятся необходимые данные.'],
['Модель памяти','Кодовая память содержит исполняемые инструкции. Глобальные и статические данные хранят соответствующие переменные. Стек используется для вызовов функций и автоматических локальных данных. Динамическая память используется для объектов, выделяемых во время выполнения.','Где размещается исполняемый код?',['Кодовая память','Стековая память','Динамическая память'],0,'Кодовая память содержит инструкции программы.'],
['Динамическая память','Динамическая память выделяется во время выполнения программы. После успешного выделения программа получает указатель на область памяти. Ненужную память необходимо освобождать.','Что получает программа после успешного выделения памяти?',['Указатель на область памяти','Готовый список','Новый процессор'],0,'Указатель хранит адрес выделенной области памяти.'],
['Указатели и NULL','Указатель хранит адрес области памяти или объекта. HEAD указывает на начало списка, TAIL — на конец. NULL обозначает отсутствие действительного адреса.','Что означает NULL в поле next последнего узла?',['Начало списка','Отсутствие следующего узла','Количество узлов'],1,'NULL означает, что следующего узла нет.'],
['Динамические структуры','Динамические структуры данных позволяют изменять количество элементов во время выполнения программы.','Какое свойство характерно для динамической структуры?',['Размер всегда фиксирован','Количество элементов может изменяться','Она хранит только картинки'],1,'Количество элементов можно менять во время работы программы.'],
['Узлы списков','Связный список состоит из узлов. Узел хранит данные и ссылку или указатель на другой узел.','Как называется отдельный элемент связного списка?',['Узел','Функция','Процессор'],0,'Узел — отдельный элемент списка.'],
['Односвязный список','В односвязном списке каждый узел содержит ссылку на следующий узел.','Сколько ссылок на соседние узлы обычно содержит узел односвязного списка?',['Одну — на следующий','Две — на предыдущий и следующий','Ни одной'],0,'Односвязный список позволяет двигаться по цепочке вперёд.'],
['Двусвязный список','В двусвязном списке узел содержит ссылки на предыдущий и следующий узлы.','Какой список позволяет двигаться в обе стороны?',['Односвязный','Двусвязный','Стек'],1,'Двусвязный список содержит две ссылки на соседей.'],
['Стек и LIFO','Стек работает по принципу Last In, First Out. Push добавляет элемент, pop извлекает верхний элемент, peek или top показывает верхний элемент.','Какой принцип использует стек?',['FIFO','LIFO','Случайный'],1,'Последний добавленный элемент извлекается первым.'],
['Очередь и FIFO','Очередь работает по принципу First In, First Out. Enqueue добавляет элемент в конец, dequeue извлекает из начала.','Какой принцип использует очередь?',['LIFO','FIFO','Случайный'],1,'Первый добавленный элемент извлекается первым.'],
['Сравнение структур','Стек — LIFO. Очередь — FIFO.','Как правильно сопоставить структуры?',['Стек FIFO, очередь LIFO','Стек LIFO, очередь FIFO','Обе FIFO'],1,'Стек: последний вошёл — первый вышел. Очередь: первый вошёл — первый вышел.']
];
function lesson(i){
 let x=lessons[i];
 page('УЧЕБНАЯ УЛИКА '+(i+1)+' / 11',x[0],`
 <div class="fact">${x[1]}</div>
 <h3>Проверь, как ты понял материал</h3><b>${x[2]}</b>
 <div class="options">${x[3].map((v,n)=>`<button class="option" onclick="answer(${i},${n})">${'ABC'[n]}. ${v}</button>`).join('')}</div>
 <div id="fb"></div><div class="row"><button class="secondary" onclick="hub()">← Карта особняка</button></div>`);
}
function answer(i,n){
 let x=lessons[i],buttons=[...document.querySelectorAll('.option')];
 buttons.forEach((b,j)=>{b.disabled=true;if(j===x[4])b.classList.add('good');if(j===n&&n!==x[4])b.classList.add('bad')});
 if(n===x[4]){
  reward(10);clue('Улика: '+x[0]);
  document.getElementById('fb').innerHTML=`<div class="feedback"><b>✓ Верно! +10 очков</b><p>${x[5]}</p><button class="btn" onclick="hub()">Забрать улику</button></div>`;
 }else{
  document.getElementById('fb').innerHTML=`<div class="feedback bad"><b>Пока неверно.</b><p>${x[5]}</p><button class="btn" onclick="lesson(${i})">Изучить и попробовать снова</button></div>`;
 }
}
const pairs=[
 ['🧠','ПАМЯТЬ','Хранит данные программы'],
 ['📍','УКАЗАТЕЛЬ','Хранит адрес области памяти'],
 ['🔗','УЗЕЛ','Элемент связного списка'],
 ['🚫','NULL','Отсутствие следующего узла'],
 ['📚','СТЕК','Работает по принципу LIFO'],
 ['🚘','ОЧЕРЕДЬ','Работает по принципу FIFO']
];
function matchGame(){
 selected=null;matched=[];
 let cards=[...pairs.map((p,i)=>({id:i,side:0,icon:p[0],text:p[1]})),...pairs.map((p,i)=>({id:i,side:1,icon:'❔',text:p[2]}))].sort(()=>Math.random()-.5);
 window.mc=cards;
 page('ГОЛОВОЛОМКА 01','Секретные карточки',`
 <p>Найди соответствие между понятием и определением. Сначала нажми на карточку с картинкой, затем на её пару.</p>
 <div class="matchgrid">${cards.map((c,i)=>`<button class="match" id="m${i}" onclick="pick(${i})"><span class="emoji">${c.icon}</span><b>${c.text}</b></button>`).join('')}</div>
 <div id="mfb" class="muted">Найдено пар: 0 / 6</div>
 <div class="row"><button class="secondary" onclick="hub()">Карта особняка</button></div>`);
}
function pick(i){
 let c=mc[i];if(matched.includes(c.id))return;
 if(selected===null){
  if(c.side!==0){document.getElementById('mfb').textContent='Сначала выбери карточку с понятием.';return}
  selected=i;document.getElementById('m'+i).classList.add('selected');return;
 }
 if(c.side===0){
  document.getElementById('m'+selected).classList.remove('selected');selected=i;document.getElementById('m'+i).classList.add('selected');return;
 }
 if(mc[selected].id===c.id){
  matched.push(c.id);[selected,i].forEach(k=>{document.getElementById('m'+k).classList.remove('selected');document.getElementById('m'+k).classList.add('done');document.getElementById('m'+k).disabled=true});
  reward(5);document.getElementById('mfb').textContent='✓ Правильно! Найдено пар: '+matched.length+' / 6';
 }else{
  document.getElementById('mfb').textContent='Не совпадает. Вспомни назначение понятия.';
  document.getElementById('m'+selected).classList.remove('selected');
 }
 selected=null;
 if(matched.length===6){clue('Словарь цифрового архива');document.getElementById('mfb').innerHTML='✓ Все карточки найдены! <button class="btn" onclick="hub()">Забрать улику</button>'}
}
function listGame(){
 list=[];
 let data=[['HEAD','🚩'],['Узел 1','📦'],['Узел 2','📦'],['Узел 3','📦'],['NULL','🏁']];
 let parts=data.map((v,i)=>({v,i})).sort(()=>Math.random()-.5);
 window.lp=parts;
 page('ГОЛОВОЛОМКА 02','Конструктор связного списка',`
 <p>Собери цепочку из пяти деталей. Нажимай на блоки в правильном порядке.</p>
 <div class="fact">Подсказка: HEAD → первый узел → второй узел → третий узел → NULL.</div>
 <div class="pieces">${parts.map((p,i)=>`<button class="piece" id="p${i}" onclick="addPart(${i})">${p.v[1]}<br><small>${p.v[0]}</small></button>`).join('')}</div>
 <h3>Твоя цепочка</h3>
 <div class="slots">${data.map((v,i)=>`<div class="slot" id="s${i}">Позиция ${i+1}</div>`).join('')}</div>
 <div id="lfb"></div>
 <div class="row"><button class="secondary" onclick="listGame()">Начать заново</button><button class="secondary" onclick="hub()">К карте</button></div>`);
}
function addPart(i){
 let p=lp[i];if(list.some(v=>v.i===p.i))return;
 let n=list.length;list.push(p);
 document.getElementById('p'+i).disabled=true;
 let s=document.getElementById('s'+n);s.textContent=p.v[1]+' '+p.v[0];s.classList.add('full');
 if(list.length===5){
  if(list.every((v,j)=>v.i===j)){
   reward(25);clue('Восстановленная цепочка');
   document.getElementById('lfb').innerHTML='<div class="feedback">✓ Отлично! Ты восстановил связный список. +25 очков. <button class="btn" onclick="hub()">Забрать улику</button></div>';
  }else{
   document.getElementById('lfb').innerHTML='<div class="feedback bad">Цепочка неправильная. Проверь положение HEAD и NULL.<button class="btn" onclick="listGame()">Попробовать ещё раз</button></div>';
  }
 }
}
function puzzleGame(){
 tiles=[1,2,3,4,5,6,7,8,0];
 shuffle();
 page('ГОЛОВОЛОМКА 03','Секретный пазл',`
 <p>Восстанови последовательность чисел от 1 до 8. Перемещай соседние детали в пустую клетку.</p>
 <div class="fact">Финальная схема должна выглядеть так: 1 2 3 / 4 5 6 / 7 8 [пусто].</div>
 <div class="puzzle" id="pz"></div><p id="pfb">Перемещай соседние плитки.</p>
 <div class="row"><button class="secondary" onclick="shuffle();drawPuzzle()">Перемешать</button><button class="secondary" onclick="hub()">К карте</button></div>`);
 drawPuzzle();
}
function shuffle(){
 tiles=[1,2,3,4,5,6,7,8,0];
 for(let k=0;k<60;k++){
  let z=tiles.indexOf(0),opts=[z-3,z+3,...(z%3?[z-1]:[]),...(z%3<2?[z+1]:[])].filter(v=>v>=0&&v<9&&Math.abs(v%3-z%3)+Math.abs(Math.floor(v/3)-Math.floor(z/3))===1);
  let t=opts[Math.floor(Math.random()*opts.length)];[tiles[z],tiles[t]]=[tiles[t],tiles[z]];
 }
}
function drawPuzzle(){
 document.getElementById('pz').innerHTML=tiles.map((v,i)=>`<button class="tile ${v===0?'blank':''}" onclick="moveTile(${i})">${v||''}</button>`).join('');
}
function moveTile(i){
 let z=tiles.indexOf(0);
 if(Math.abs(i%3-z%3)+Math.abs(Math.floor(i/3)-Math.floor(z/3))!==1)return;
 [tiles[i],tiles[z]]=[tiles[z],tiles[i]];drawPuzzle();
 if(tiles.join(',')==='1,2,3,4,5,6,7,8,0'){
  reward(25);clue('Код сейфа восстановлен');
  document.getElementById('pfb').innerHTML='✓ Пазл собран! +25 очков. <button class="btn" onclick="hub()">Открыть сейф</button>';
 }
}
function stackGame(){
 window.orders={a:false,b:false};
 page('ГОЛОВОЛОМКА 04','Диспетчерская гаража',`
 <p>В обе системы добавили элементы A, затем B, затем C. Определи порядок извлечения.</p>
 <div class="fact"><b>СТЕК — LIFO:</b> последним добавили — первым извлекли.<br><br><b>ОЧЕРЕДЬ — FIFO:</b> первым добавили — первым извлекли.</div>
 <div class="grid">
 <div class="card"><h3>📚 Система А — стек</h3><p>Какой порядок извлечения?</p>
 <div class="options">${['A → B → C','C → B → A','B → A → C'].map((v,i)=>`<button class="option" onclick="order('a',${i})">${v}</button>`).join('')}</div><div id="af"></div></div>
 <div class="card"><h3>🚘 Система Б — очередь</h3><p>Какой порядок извлечения?</p>
 <div class="options">${['C → B → A','B → C → A','A → B → C'].map((v,i)=>`<button class="option" onclick="order('b',${i})">${v}</button>`).join('')}</div><div id="bf"></div></div>
 </div><div id="of"></div>
 <div class="row"><button class="secondary" onclick="hub()">К карте</button></div>`);
}
function order(t,n){
 if(orders[t])return;
 let good=t==='a'?n===1:n===2,el=t==='a'?'af':'bf';
 if(good){
  orders[t]=true;reward(10);
  document.getElementById(el).innerHTML='<div class="feedback">✓ Верно!</div>';
 }else{
  document.getElementById(el).innerHTML='<div class="feedback bad">Неверно. Вспомни принцип FIFO или LIFO.</div>';
 }
 if(orders.a&&orders.b){
  clue('Журнал команд сервера');
  document.getElementById('of').innerHTML='<div class="feedback">✓ Обе системы расшифрованы! <button class="btn" onclick="hub()">Забрать улику</button></div>';
 }
}
function guide(){
 page('ЖУРНАЛ ДЕТЕКТИВА','Прохождение игры',`
 <h3>Маршрут расследования</h3>
 <ol>
 <li>Кабинет: ответь на вопросы об управлении памятью и модели памяти.</li>
 <li>Комната программиста: изучи динамическую память.</li>
 <li>Комната указателей: разберись с HEAD, TAIL и NULL.</li>
 <li>Архив: изучи динамические структуры и узлы.</li>
 <li>Комната карточек: найди шесть пар понятий и определений.</li>
 <li>Серверная: собери цепочку HEAD → узлы → NULL.</li>
 <li>Диспетчерская: для стека выбери C → B → A, для очереди A → B → C.</li>
 <li>Сейф: собери числа по порядку, передвигая соседние плитки.</li>
 <li>Комната допросов: выбери виновника.</li>
 </ol>
 <div class="fact"><b>Важно:</b> если ошибся, игра объяснит материал. Можно вернуться в комнату и повторить испытание.</div>
 <button class="btn" onclick="hub()">Вернуться к игре</button>`);
}
function finalGame(){
 page('ФИНАЛЬНОЕ РАССЛЕДОВАНИЕ','Кто украл архив?',`
 <p>Все улики собраны. Теперь необходимо определить виновника.</p>
 <div class="fact">
 Улика 1: преступник имел доступ к серверной.<br>
 Улика 2: он работал с программным кодом.<br>
 Улика 3: в журнале обнаружены операции со стеком команд.
 </div>
 <div class="grid">
 <button class="card" onclick="accuse('Артур')"><span class="emoji">🗝️</span><b>АРТУР</b><small>Дворецкий</small></button>
 <button class="card" onclick="accuse('Марк')"><span class="emoji">💻</span><b>МАРК</b><small>Программист</small></button>
 <button class="card" onclick="accuse('Лео')"><span class="emoji">🚘</span><b>ЛЕО</b><small>Водитель</small></button>
 </div><div id="finalfb"></div>
 <button class="secondary" onclick="hub()">Вернуться к уликам</button>`);
}
function accuse(n){
 if(n==='Марк'){
  reward(50);
  document.getElementById('finalfb').innerHTML=`<div class="feedback"><h2>✓ ДЕЛО РАСКРЫТО!</h2><p>Виновник — Марк. Он имел доступ к серверной и работал с программным кодом. Журнал команд и восстановленные структуры помогли раскрыть преступление.</p><h2>АРХИВ ВОССТАНОВЛЕН</h2><p>Ты не просто раскрыл преступление — ты разобрался в устройстве памяти и динамических структур данных.</p><b>Результат: ${score} очков.</b><div class="row"><button class="btn" onclick="certificate()">Получить отчёт</button></div></div>`;
 }else{
  document.getElementById('finalfb').innerHTML=`<div class="feedback bad">Подозрение не подтвердилось. Проверь, кто работал с программным кодом и серверной.</div>`;
 }
}
function certificate(){
 page('ДЕЛО ЗАКРЫТО','Отчёт детектива',`
 <div style="font-size:65px;text-align:center">🏆</div>
 <h2 style="text-align:center">ПОЗДРАВЛЯЕМ!</h2>
 <p>Цифровой архив восстановлен. Виновник найден.</p>
 <div class="fact">Очки: ${score}<br>Улик найдено: ${clues.length}<br>Виновник: Марк</div>
 <p>«Отличная работа, детектив!»</p>
 <button class="btn" onclick="intro()">Начать заново</button>`);
}
intro();update();
</script>
</body>
</html>
