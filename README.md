<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<title>Своё — доска объявлений</title>
<meta name="claude:search" content="Прототип доски объявлений на русском языке без автомобильных разделов. Можно искать по категориям, фильтровать, добавлять в избранное и подавать объявления в четыре шага. Похоже на Avito или Куфар.">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Golos+Text:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#f2f5f4;--card:#fff;--ink:#14241f;--mute:#5d6f69;--line:#d5dfdb;--acc:#0d6e5c;--on:#fff;--mark:#ffd43b;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#101b18;--card:#182823;--ink:#e8f1ee;--mute:#9bb0a9;--line:#2c423b;--acc:#4cc7aa;--on:#06211b;color-scheme:dark}}
:root[data-theme=dark]{--bg:#101b18;--card:#182823;--ink:#e8f1ee;--mute:#9bb0a9;--line:#2c423b;--acc:#4cc7aa;--on:#06211b;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 "Golos Text",system-ui,sans-serif}
.w{max-width:1100px;margin:auto;padding:14px}
header{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.logo{font-size:30px;font-weight:800;color:inherit;text-decoration:none;margin-right:auto}
input,select,textarea,button,.btn{font:inherit;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:8px;padding:9px 12px;max-width:100%}
button,.btn{cursor:pointer;text-decoration:none;font-weight:600}
.p{background:var(--acc);border-color:var(--acc);color:var(--on)}
:focus-visible{outline:3px solid var(--mark);outline-offset:2px}
#q{width:100%;border:2px solid var(--acc);padding:12px}
.row{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
.row input[type=number]{width:120px}
.cats{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:6px;margin:14px 0}
.cats button{text-align:left;font-weight:400}
.cats .on{background:var(--mark);color:#14241f;border-color:var(--mark)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(155px,1fr));gap:14px}
.ad{color:inherit;text-decoration:none;min-width:0}
.ph{aspect-ratio:4/3;border-radius:10px;background:var(--card);border:1px solid var(--line);display:grid;place-items:center;font-size:48px;overflow:hidden}
.ph img{width:100%;height:100%;object-fit:cover}
.price{font-weight:800;font-size:19px}
small,.m{color:var(--mute)}
.box{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:16px;max-width:640px}
.box .ph{font-size:90px}
.box label{display:block;margin:10px 0}
.box label>*{display:block;width:100%}
.tear{display:flex;border-top:2px dashed var(--mute);margin-top:16px}
.tear button{flex:1;border:0;border-right:1px dashed var(--mute);border-radius:0;background:none;writing-mode:vertical-rl;height:150px;padding:8px 0;font-size:13px}
footer{margin-top:36px;border-top:1px solid var(--line);padding-top:12px}
h1,h2{line-height:1.2}
</style>
</head>
<body>
<div class="w">
<header>
<a class="logo" href="#home">Своё</a>
<select id="city" aria-label="Город"></select>
<a class="btn" href="#fav">Избранное</a>
<a class="btn p" href="#new">Разместить объявление</a>
</header>
<main id="m"></main>
<footer>
<h2>Как это работает</h2>
<ol><li>Найдите вещь или разместите свою.</li><li>Свяжитесь с продавцом.</li><li>Встретьтесь и проверьте товар до оплаты.</li></ol>
<p><b>Безопасность.</b> Не переводите предоплату незнакомцам и никому не сообщайте коды из SMS и данные карты.</p>
<small>Демонстрационный прототип: объявления с пометкой «пример» вымышлены.</small>
</footer>
</div>
<script>
const C=[["📱","Электроника"],["🛋️","Дом и сад"],["👕","Одежда и обувь"],["🧸","Детям"],["🏠","Недвижимость"],["💼","Работа"],["🔧","Услуги"],["🎸","Хобби и отдых"],["🐾","Животные"],["🏭","Бизнес"],["🎁","Отдам даром"],["📦","Разное"]];
const CITY=["Минск","Брест","Витебск","Гомель","Гродно","Могилёв","Мстиславль"];
const demo=[["Смартфон, 128 ГБ",350,0,0,"Б/у"],["Раскладной диван",420,1,6,"Б/у"],["Зимняя куртка, размер M",90,2,5,"Новое"],["Коляска 2 в 1",280,3,3,"Б/у"],["Аренда 1-комнатной квартиры, за месяц",700,4,0,"—"],["Вакансия: бариста",1500,5,4,"—"],["Репетитор по математике, за час",25,6,2,"—"],["Акустическая гитара",160,7,1,"Б/у"],["Котята в добрые руки",0,10,6,"—"]]
.map((a,i)=>({id:i+1,t:a[0],price:a[1],c:a[2],city:CITY[a[3]],st:a[4],d:"Пример объявления для демонстрации сайта.",who:i%3?"Частник":"Магазин",del:i%2==0,demo:1}));
const load=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))||d}catch(e){return d}};
const save=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v));return true}catch(e){return false}};
let mine=load("ads",[]),fav=load("fav",[]),f={q:"",c:-1,min:"",max:"",st:"",who:"",del:false,sort:"new"},step=1,draft={},photo="";
const $=s=>document.querySelector(s),m=$("#m"),city=$("#city");
const esc=s=>String(s??"").replace(/[&<>"]/g,x=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[x]));
const all=()=>[...mine,...demo];
const money=p=>+p?(+p).toLocaleString("ru")+" BYN":"Бесплатно";
const pic=a=>`<div class="ph">${a.img?`<img src="${esc(a.img)}" alt="${esc(a.t)}">`:C[a.c][0]}</div>`;
const opts=(l,v)=>l.map(x=>`<option ${x==v?"selected":""}>${x}</option>`).join("");
city.innerHTML="<option value=''>Вся Беларусь</option>"+opts(CITY);
city.onchange=()=>route();
const cards=l=>l.length?`<div class="grid">${l.map(a=>`<a class="ad" href="#ad-${a.id}">${pic(a)}<div class="price">${money(a.price)}</div><div>${esc(a.t)}</div><small>${esc(a.city)}${a.demo?", пример":""}</small></a>`).join("")}</div>`:"<p>Здесь пока пусто. Измените фильтры или разместите объявление.</p>";
function list(){
let l=all().filter(a=>(!city.value||a.city==city.value)&&(f.c<0||a.c==f.c)&&(a.t+" "+a.d).toLowerCase().includes(f.q.toLowerCase())&&(f.min===""||a.price>=+f.min)&&(f.max===""||a.price<=+f.max)&&(!f.st||a.st==f.st)&&(!f.who||a.who==f.who)&&(!f.del||a.del));
if(f.sort!="new")l.sort((a,b)=>f.sort=="up"?a.price-b.price:b.price-a.price);
$("#res").innerHTML=cards(l)}
function home(){
m.innerHTML=`<p><input id="q" type="search" placeholder="Что ищете?" aria-label="Поиск" value="${esc(f.q)}"></p>
<div class="cats">${C.map((c,i)=>`<button data-c="${i}" class="${f.c==i?"on":""}">${c[0]} ${c[1]}</button>`).join("")}</div>
<div class="row"><input id="min" type="number" placeholder="Цена от" value="${esc(f.min)}"><input id="max" type="number" placeholder="Цена до" value="${esc(f.max)}">
<select id="st" aria-label="Состояние"><option value="">Любое состояние</option>${opts(["Новое","Б/у"],f.st)}</select>
<select id="who" aria-label="Продавец"><option value="">Все продавцы</option>${opts(["Частник","Магазин"],f.who)}</select>
<select id="sort" aria-label="Сортировка"><option value="new">Сначала новые</option><option value="up">Дешевле</option><option value="down">Дороже</option></select>
<label><input id="del" type="checkbox" ${f.del?"checked":""}> С доставкой</label></div><div id="res"></div>`;
$("#sort").value=f.sort;
["q","min","max","st","who","sort","del"].forEach(k=>$("#"+k).oninput=e=>{f[k]=k=="del"?e.target.checked:e.target.value;list()});
m.querySelectorAll("[data-c]").forEach(b=>b.onclick=()=>{f.c=f.c==b.dataset.c?-1:+b.dataset.c;home()});
list()}
function view(id){
const a=all().find(x=>x.id==id);
if(!a){m.innerHTML="<p>Объявление не найдено. <a href='#home'>На главную</a></p>";return}
m.innerHTML=`<p><a class="btn" href="#home">Назад</a></p><article class="box">${pic(a)}<h1>${esc(a.t)}</h1><div class="price">${money(a.price)}</div>
<p class="m">${C[a.c][1]}, ${esc(a.city)}. Состояние: ${a.st}. ${a.who}${a.del?", есть доставка":""}</p><p>${esc(a.d)}</p>
<button id="fv">${fav.includes(a.id)?"Убрать из избранного":"В избранное"}</button> ${a.demo?"":'<button id="rm">Удалить объявление</button>'}
<div class="tear">${[1,2,3,4,5].map(()=>`<button>Показать телефон</button>`).join("")}</div><p id="tel" aria-live="polite"></p></article>`;
$("#fv").onclick=()=>{fav=fav.includes(a.id)?fav.filter(x=>x!=a.id):[...fav,a.id];save("fav",fav);view(id)};
if($("#rm"))$("#rm").onclick=()=>{mine=mine.filter(x=>x.id!=a.id);save("ads",mine);location.hash="home"};
m.querySelectorAll(".tear button").forEach(b=>b.onclick=()=>{b.style.visibility="hidden";$("#tel").textContent=a.demo?"Это пример, телефона нет.":a.tel})}
function add(){
const F=[`<label>Категория<select name="c">${C.map((c,i)=>`<option value="${i}" ${draft.c==i?"selected":""}>${c[1]}</option>`).join("")}</select></label>`,
`<label>Заголовок<input name="t" required maxlength="70" value="${esc(draft.t)}"></label><label>Описание<textarea name="d" rows="4" required>${esc(draft.d)}</textarea></label><label>Цена, BYN<input name="price" type="number" min="0" required value="${esc(draft.price)}"></label><label>Состояние<select name="st">${opts(["Новое","Б/у","—"],draft.st)}</select></label><label>Фото<input id="file" type="file" accept="image/*"></label>`,
`<label>Город<select name="city">${opts(CITY,draft.city)}</select></label><label>Телефон<input name="tel" type="tel" required value="${esc(draft.tel)}"></label>`,
`<p><b>${esc(draft.t)}</b>, ${money(draft.price)}, ${esc(draft.city)}</p><p class="m">Платное продвижение появится в полной версии.</p>`];
m.innerHTML=`<form class="box" id="fm"><h1>Новое объявление</h1><p class="m">Шаг ${step} из 4</p>${F[step-1]}<p>${step>1?'<button type="button" id="back">Назад</button> ':""}<button class="p">${step<4?"Далее":"Опубликовать"}</button></p><p id="err" role="alert"></p></form>`;
if($("#file"))$("#file").onchange=e=>{const file=e.target.files[0];if(!file)return;const i=new Image;i.onload=()=>{const c=document.createElement("canvas"),k=Math.min(1,640/i.width);c.width=i.width*k;c.height=i.height*k;c.getContext("2d").drawImage(i,0,0,c.width,c.height);photo=c.toDataURL("image/jpeg",.7)};i.src=URL.createObjectURL(file)};
if($("#back"))$("#back").onclick=()=>{step--;add()};
$("#fm").onsubmit=e=>{e.preventDefault();Object.assign(draft,Object.fromEntries([...new FormData(e.target)]));
if(step<4){step++;add();return}
const a={...draft,id:Date.now(),c:+draft.c,price:+draft.price,who:"Частник",img:photo};
mine.unshift(a);
if(!save("ads",mine)){mine.shift();$("#err").textContent="Не удалось сохранить: браузер не даёт места. Вернитесь назад и выберите другое фото.";return}
draft={};photo="";step=1;location.hash="ad-"+a.id}}
function route(){
const h=location.hash.slice(1);
if(h=="new")add();else if(h=="fav"){m.innerHTML="<h1>Избранное</h1>"+cards(all().filter(a=>fav.includes(a.id)))}else if(h.startsWith("ad-"))view(h.slice(3));else home()}
onhashchange=()=>{route();scrollTo(0,0)};route();
</script>
</body>
</html>
