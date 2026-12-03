<!DOCTYPE html>
<html lang="no">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TestMester</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:linear-gradient(135deg,#0f172a,#1e3a8a);
color:white;
display:flex;
justify-content:center;
align-items:center;
min-height:100vh;
padding:20px;
}

.container{
background:#1e293b;
max-width:800px;
width:100%;
padding:30px;
border-radius:20px;
box-shadow:0 0 30px rgba(0,0,0,.5);
}

h1{
text-align:center;
margin-bottom:20px;
}

.stats{
display:flex;
justify-content:space-between;
margin-bottom:20px;
font-size:18px;
}

button{
width:100%;
padding:15px;
margin-top:10px;
border:none;
border-radius:10px;
background:#2563eb;
color:white;
cursor:pointer;
font-size:16px;
transition:.3s;
}

button:hover{
background:#1d4ed8;
transform:scale(1.02);
}

.question{
font-size:24px;
margin-bottom:20px;
}

.subjects button{
margin-bottom:10px;
}

.result{
text-align:center;
font-size:22px;
margin-top:20px;
}

.correct{
background:#16a34a !important;
}

.wrong{
background:#dc2626 !important;
}
</style>
</head>

<body>

<div class="container">

<h1>📚 TestMester</h1>

<div class="stats">
<div>⭐ XP: <span id="xp">0</span></div>
<div>🏆 Nivå: <span id="level">1</span></div>
</div>

<div id="start">

<h2>Velg fag</h2>

<div class="subjects">

<button onclick="startQuiz('matte')">🧮 Matematikk</button>

<button onclick="startQuiz('norsk')">📖 Norsk</button>

<button onclick="startQuiz('engelsk')">🇬🇧 Engelsk</button>

<button onclick="startQuiz('naturfag')">🔬 Naturfag</button>

<button onclick="startQuiz('samfunnsfag')">🌍 Samfunnsfag</button>

</div>

</div>

<div id="quiz" style="display:none">

<div id="question" class="question"></div>

<div id="answers"></div>

</div>

<div id="result" class="result"></div>

</div>

<script>

let xp = 0;
let level = 1;

const quizzes = {

matte:[
{
q:"Løs ligningen: 4x - 12 = 20",
a:["6","7","8","9"],
c:2
},
{
q:"Et produkt koster 960 kr etter 20 % rabatt. Hva var originalprisen?",
a:["1000","1100","1152","1200"],
c:3
},
{
q:"Hva er gjennomsnittet av 8, 11, 14, 17 og 20?",
a:["14","13","15","16"],
c:0
},
{
q:"Hva er 3² + 4²?",
a:["25","49","16","24"],
c:0
},
{
q:"Hvis y = 2x + 5, hva er y når x = 8?",
a:["18","19","20","21"],
c:3
}
],

naturfag:[
{
q:"Hvorfor er karbondioksid viktig for planter?",
a:[
"Det brukes i fotosyntesen",
"Det brukes til å lage røtter",
"Det erstatter vann",
"Det lager oksygen direkte"
],
c:0
},
{
q:"Hvilket grunnstoff har atomnummer 8?",
a:["Hydrogen","Karbon","Oksygen","Nitrogen"],
c:2
},
{
q:"Hva er hovedoppgaven til mitokondriene?",
a:[
"Lage proteiner",
"Lagre vann",
"Produsere energi",
"Styre arv"
],
c:2
},
{
q:"Hvorfor flyter is på vann?",
a:[
"Is er lettere enn luft",
"Is har lavere tetthet enn vann",
"Is inneholder oksygen",
"Is er varmere enn vann"
],
c:1
},
{
q:"Hva er forskjellen på fysisk og kjemisk reaksjon?",
a:[
"Fysisk reaksjon danner nye stoffer",
"Kjemisk reaksjon danner nye stoffer",
"Ingen forskjell",
"Begge er like"
],
c:1
}
],

norsk:[
{
q:"Hvilket virkemiddel brukes i 'vinden hvisket gjennom trærne'?",
a:["Kontrast","Metafor","Personifikasjon","Gjentakelse"],
c:2
},
{
q:"Hva er et tema i en tekst?",
a:[
"Første setning",
"Dypere budskap",
"Antall sider",
"Forfatterens navn"
],
c:1
},
{
q:"Hvilken ordklasse tilhører 'selv om'?",
a:["Substantiv","Verb","Konjunksjon","Adjektiv"],
c:2
},
{
q:"Hva er en metafor?",
a:[
"Direkte sammenligning",
"Språklig bilde uten 'som'",
"Gjentakelse",
"Overdrivelse"
],
c:1
},
{
q:"Hva betyr ordet 'ambisjon'?",
a:[
"Mål man ønsker å oppnå",
"Et eventyr",
"En konflikt",
"En forklaring"
],
c:0
}
],

engelsk:[
{
q:"Hva betyr 'sustainable'?",
a:[
"Bærekraftig",
"Vanskelig",
"Lønnsom",
"Tradisjonell"
],
c:0
},
{
q:"Velg riktig setning:",
a:[
"He don't like football",
"He doesn't likes football",
"He doesn't like football",
"He not like football"
],
c:2
},
{
q:"Hva betyr uttrykket 'once in a blue moon'?",
a:[
"Hver dag",
"Svært sjelden",
"Om natten",
"Veldig fort"
],
c:1
},
{
q:"Hva er synonym til 'significant'?",
a:[
"Important",
"Tiny",
"Funny",
"Empty"
],
c:0
},
{
q:"Hva betyr 'despite'?",
a:[
"Fordi",
"Til tross for",
"Etter",
"Derfor"
],
c:1
}
],

samfunnsfag:[
{
q:"Hvorfor har vi maktfordelingsprinsippet?",
a:[
"For å gi kongen mer makt",
"For å forhindre maktmisbruk",
"For å gi kommunene mer makt",
"For å fjerne domstoler"
],
c:1
},
{
q:"Hvem leder regjeringen i Norge?",
a:[
"Stortingspresidenten",
"Kongen",
"Statsministeren",
"Høyesterett"
],
c:2
},
{
q:"Hva betyr bærekraftig utvikling?",
a:[
"Bruke opp ressurser",
"Utvikling som bevarer framtiden",
"Kun økonomisk vekst",
"Kun miljøvern"
],
c:1
},
{
q:"Hva er inflasjon?",
a:[
"Prisnivået stiger over tid",
"Prisene synker",
"Arbeidsledighet",
"Høy skatt"
],
c:0
},
{
q:"Hvilket organ vedtar lover i Norge?",
a:[
"Regjeringen",
"Høyesterett",
"Stortinget",
"Kongen"
],
c:2
}
]

};

let currentQuiz = [];
let currentQuestion = 0;
let score = 0;

function shuffle(array){
return array.sort(()=>Math.random()-0.5);
}

function startQuiz(subject){

currentQuiz = shuffle([...quizzes[subject]]);
currentQuestion = 0;
score = 0;

document.getElementById('start').style.display='none';
document.getElementById('quiz').style.display='block';
document.getElementById('result').innerHTML='';

showQuestion();
}

function showQuestion(){

const q = currentQuiz[currentQuestion];

document.getElementById('question').innerHTML =
`${currentQuestion+1}/${currentQuiz.length}<br><br>${q.q}`;

const answers = document.getElementById('answers');
answers.innerHTML="";

q.a.forEach((answer,index)=>{

const btn = document.createElement('button');
btn.textContent=answer;

btn.onclick=()=>checkAnswer(index);

answers.appendChild(btn);

});

}

function checkAnswer(index){

if(index===currentQuiz[currentQuestion].c){

score++;
xp+=10;

}else{

xp+=2;

}

level = Math.floor(xp/100)+1;

document.getElementById('xp').textContent=xp;
document.getElementById('level').textContent=level;

currentQuestion++;

if(currentQuestion===currentQuiz.length){

finishQuiz();

}else{

showQuestion();

}

}

function finishQuiz(){

document.getElementById('quiz').style.display='none';

let grade;

let percent = (score/currentQuiz.length)*100;

if(percent>=90){
grade="🥇 Ekspert";
}
else if(percent>=70){
grade="🏆 Veldig bra";
}
else if(percent>=50){
grade="👍 Bra";
}
else{
grade="📚 Øv litt mer";
}

document.getElementById('result').innerHTML=
`
<h2>Ferdig!</h2>
<br>
<p>Riktige svar: ${score}/${currentQuiz.length}</p>
<br>
<p>${grade}</p>
<br>
<button onclick="location.reload()">Spill igjen</button>
`;

}

</script>

</body>
</html>
