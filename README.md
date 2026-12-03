<!DOCTYPE html>
<html lang="no">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🎅 Nisseappen</title>

<meta name="theme-color" content="#B71C1C">

<style>
:root{
  --red:#B71C1C;
  --green:#21543B;
  --gold:#D4AF37;
  --cream:#F7F4EE;
}

*{
  box-sizing:border-box;
}

body{
  margin:0;
  font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display",sans-serif;
  background:linear-gradient(#f4efe8,#e9e3da);
  min-height:100vh;
  padding:20px;
  color:#222;
}

.app{
  max-width:430px;
  margin:auto;
  background:white;
  border-radius:36px;
  padding:20px;
  box-shadow:0 20px 60px rgba(0,0,0,.2);
  position:relative;
}

header{
  text-align:center;
}

.logo{
  font-size:60px;
  animation:bounce 2s infinite;
}

@keyframes bounce{
  50%{transform:translateY(-6px)}
}

.token-bar{
  background:var(--green);
  color:white;
  padding:14px;
  border-radius:18px;
  text-align:center;
  font-weight:700;
  margin-bottom:15px;
}

.hero{
  background:linear-gradient(135deg,var(--red),#d32f2f);
  color:white;
  padding:20px;
  border-radius:24px;
}

.hero button,
.answer-btn{
  width:100%;
  border:none;
  padding:14px;
  border-radius:14px;
  margin-top:10px;
  font-weight:700;
  cursor:pointer;
}

.hero button{
  background:white;
  color:var(--red);
}

.answer-btn{
  background:white;
  color:var(--red);
}

.calendar{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:8px;
  margin-top:10px;
}

.door{
  border:none;
  background:var(--green);
  color:white;
  border-radius:12px;
  padding:14px;
  cursor:pointer;
  font-weight:bold;
}

.door.open{
  background:var(--gold);
  color:black;
}

.shop{
  margin-top:20px;
}

.shop-item{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:12px 0;
  border-bottom:1px solid #eee;
}

.shop-item button{
  background:var(--red);
  color:white;
  border:none;
  border-radius:10px;
  padding:10px;
}

.profile{
  margin-top:20px;
  background:var(--cream);
  border-radius:24px;
  padding:20px;
}

.avatar{
  font-size:70px;
  text-align:center;
}

.inventory li{
  background:white;
  list-style:none;
  padding:10px;
  margin:8px 0;
  border-radius:12px;
}

.message{
  margin-top:10px;
  font-weight:bold;
}

.snow,
.snow:before,
.snow:after{
  content:"";
  position:fixed;
  top:-100%;
  left:0;
  width:100%;
  height:300%;
  pointer-events:none;
  background-image:
    radial-gradient(white 2px,transparent 2px);
  background-size:50px 50px;
  animation:snow 18s linear infinite;
}

.snow:before{
  opacity:.7;
}

.snow:after{
  opacity:.4;
}

@keyframes snow{
  to{transform:translateY(40%)}
}
</style>
</head>
<body>

<div class="snow"></div>

<div class="app">

<header>
  <div class="logo">🎅</div>
  <h1>Nisseappen</h1>
  <p>Litt julemagi hver dag</p>
</header>

<div class="token-bar">
🪙 <span id="tokens">0</span> NisseTokens
</div>

<div class="hero">
<h2>🎅 Er du på Snillelista?</h2>

<button onclick="startQuiz()">
Start dagens test
</button>

<div id="quiz"></div>

</div>

<h2>🎄 Adventskalender</h2>

<div id="calendar" class="calendar"></div>

<p id="calendarMessage"></p>

<div class="shop">

<h2>🎁 Nissebutikken</h2>

<div class="shop-item">
<span>🎅 Nisselue</span>
<button onclick="buy('🎅 Nisselue',50)">50</button>
</div>

<div class="shop-item">
<span>🎄 Julebakgrunn</span>
<button onclick="buy('🎄 Julebakgrunn',100)">100</button>
</div>

<div class="shop-item">
<span>✨ Gullstjerner</span>
<button onclick="buy('✨ Gullstjerner',150)">150</button>
</div>

<div class="shop-item">
<span>🦌 Rudolf-avatar</span>
<button onclick="buy('🦌 Rudolf-avatar',250)">250</button>
</div>

<div class="shop-item">
<span>👑 Nissekonge-merke</span>
<button onclick="buy('👑 Nissekonge-merke',500)">500</button>
</div>

<div id="shopMessage" class="message"></div>

</div>

<div class="profile">

<h2>👤 Min Profil</h2>

<div id="avatar" class="avatar">🎅</div>

<p><strong>Rang:</strong> <span id="rank">Nisselærling</span></p>

<p><strong>Mine belønninger:</strong></p>

<ul id="inventory"></ul>

</div>

</div>

<script>

let tokens =
parseInt(localStorage.getItem("tokens")) || 0;

let inventory =
JSON.parse(localStorage.getItem("inventory")) || [];

let score = 0;
let questionIndex = 0;
let activeQuestions = [];

const questions = [

{
q:"Hjalp du noen i dag uten å bli spurt?",
a:[["✅ Ja",10],["😐 Litt",5],["❌ Nei",0]]
},

{
q:"Var du høflig mot andre i dag?",
a:[["✅ Ja",10],["😐 Litt",5],["❌ Nei",0]]
},

{
q:"Har du gjort leksene dine?",
a:[["✅ Ja",10],["😐 Delvis",5],["❌ Nei",0]]
},

{
q:"Har du delt noe med andre?",
a:[["✅ Ja",10],["😐 Litt",5],["❌ Nei",0]]
},

{
q:"Var du ærlig i dag?",
a:[["✅ Ja",10],["😐 For det meste",5],["❌ Nei",0]]
},

{
q:"Har du hjulpet familien din?",
a:[["✅ Ja",10],["😐 Litt",5],["❌ Nei",0]]
},

{
q:"Sa du takk når noen hjalp deg?",
a:[["✅ Ja",10],["😐 Noen ganger",5],["❌ Nei",0]]
},

{
q:"Har du inkludert andre i lek eller aktiviteter?",
a:[["✅ Ja",15],["😐 Litt",8],["❌ Nei",0]]
},

{
q:"Har du vært snill mot dyr?",
a:[["✅ Ja",10],["😐 Litt",5],["❌ Nei",0]]
},

{
q:"Hvis nissen hadde sett deg hele dagen, ville han vært stolt?",
a:[["🎅 Ja",20],["🤔 Kanskje",10],["😈 Neppe",0]]
}

];

function save(){

localStorage.setItem("tokens",tokens);

localStorage.setItem(
"inventory",
JSON.stringify(inventory)
);

}

function shuffle(array){

const copy=[...array];

for(let i=copy.length-1;i>0;i--){

const j=Math.floor(
Math.random()*(i+1)
);

[copy[i],copy[j]] =
[copy[j],copy[i]];

}

return copy;

}

function updateProfile(){

document.getElementById("tokens")
.textContent=tokens;

const list =
document.getElementById("inventory");

list.innerHTML="";

inventory.forEach(item=>{

const li =
document.createElement("li");

li.textContent=item;

list.appendChild(li);

});

let rank="Nisselærling";

if(inventory.length>=3)
rank="Julenisse";

if(inventory.length>=5)
rank="Nissemester";

if(inventory.length>=8)
rank="Nissekonge 👑";

document.getElementById("rank")
.textContent=rank;

save();

}

function startQuiz(){

score=0;
questionIndex=0;

activeQuestions =
shuffle(questions).slice(0,5);

showQuestion();

}

function showQuestion(){

if(questionIndex>=activeQuestions.length){

showResult();

return;

}

const q =
activeQuestions[questionIndex];

let html =
`<h3>${q.q}</h3>`;

q.a.forEach(answer=>{

html += `
<button
class="answer-btn"
onclick="answer(${answer[1]})">
${answer[0]}
</button>
`;

});

document.getElementById("quiz")
.innerHTML=html;

}

function answer(points){

score += points;
questionIndex++;

showQuestion();

}

function showResult(){

let text;

if(score >= 55){

tokens += 100;

text =
"🎅 Du er på Snillelista! +100 tokens";

}
else if(score >= 30){

tokens += 50;

text =
"🎄 Nesten på Snillelista! +50 tokens";

}
else{

tokens += 10;

text =
"😈 Du er på Slemmelista! +10 tokens";

}

document.getElementById("quiz")
.innerHTML =
`<h3>${text}</h3>`;

updateProfile();

}

function buy(item,cost){

if(tokens < cost){

document.getElementById(
"shopMessage"
).textContent =
"❌ Ikke nok NisseTokens";

return;

}

tokens -= cost;

inventory.push(item);

document.getElementById(
"shopMessage"
).textContent =
"✅ Kjøpt: " + item;

updateProfile();

}

function createCalendar(){

const cal =
document.getElementById(
"calendar"
);

for(let day=1;day<=24;day++){

const door =
document.createElement("button");

door.className="door";

door.textContent=day;

door.onclick=()=>{

if(
door.classList.contains(
"open"
)
) return;

door.classList.add("open");

tokens += 10;

document.getElementById(
"calendarMessage"
).textContent =
`🎁 Luke ${day} åpnet! +10 tokens`;

updateProfile();

};

cal.appendChild(door);

}

}

createCalendar();
updateProfile();

</script>

</body>
</html>
