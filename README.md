# fc-champions

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FC CHAMPIONS</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090b18;color:white;font-family:Arial,sans-serif;padding:18px}
header{text-align:center;padding:18px;background:#17172d;border-radius:18px}
h1{color:#ffd54a;margin:5px}
h2{color:#ffd54a;font-size:20px}
p{color:#bfc3d9}
.card{background:#171a30;padding:16px;border-radius:15px;margin:14px 0}
input,select{width:100%;padding:13px;margin:7px 0;background:#252944;color:white;border:1px solid #555;border-radius:9px}
button{background:#ffd54a;color:#111;border:0;border-radius:9px;padding:12px;font-weight:bold;width:100%;margin-top:8px}
.award{display:flex;align-items:center;gap:12px;background:#252944;padding:12px;border-radius:12px;margin:9px 0}
.emoji{font-size:30px}
.small{font-size:12px;color:#aaa}
.winner{color:#ffd54a;font-weight:bold}
nav{display:flex;gap:7px;flex-wrap:wrap;margin:15px 0}
nav button{width:auto;flex:1}
.hidden{display:none}
</style>
</head>
<body>

<header>
<h1>🏆 FC CHAMPIONS</h1>
<p>Play • Compete • Become a Champion</p>
</header>

<nav>
<button onclick="show('home')">Home</button>
<button onclick="show('awards')">Awards Hall</button>
<button onclick="show('admin')">Admin</button>
</nav>

<section id="home">
<div class="card">
<h2>Welcome to FC CHAMPIONS</h2>
<p>Free FC Mobile Tournament</p>
<p>Compete with the best players and win digital awards!</p>
</div>
<div class="card">
<h2>🏆 Tournament Highlights</h2>
<p>🥇 Tournament Champion</p>
<p>⚽ Golden Boot</p>
<p>⭐ Player of the Tournament</p>
</div>
</section>

<section id="awards" class="hidden">
<div class="card">
<h2>🏆 Awards Hall</h2>
<p>Official tournament award winners</p>
<div id="awardList"></div>
</div>
</section>

<section id="admin" class="hidden">
<div class="card">
<h2>🔐 Admin Awards Panel</h2>
<p class="small">Demo panel only. Secure admin verification will be added with the backend.</p>

<label>Select Award</label>
<select id="awardSelect"></select>

<label>Winner Player Name</label>
<input id="winnerName" placeholder="Enter player name">

<label>Winner Team</label>
<input id="winnerTeam" placeholder="Enter team name">

<button onclick="saveAward()">Save Award Winner</button>
<p id="message"></p>
</div>
</section>

<script>
const tg = window.Telegram?.WebApp;
if(tg){tg.ready();tg.expand();}

const awards = [
["🥇","Tournament Champion"],
["🥈","Runner-up"],
["⚽","Golden Boot – Top Scorer"],
["⭐","Player of the Tournament"],
["🧤","Golden Glove"],
["🔥","Best Attacker"],
["🛡️","Best Defender"],
["👑","Comeback King"],
["💎","Unbeaten King"],
["🤝","Fair Play Award"],
["⚡","Clutch Player"],
["🌟","Rising Star"],
["🎯","Hat-Trick Hero"]
];

let winners = JSON.parse(localStorage.getItem("fcAwards") || "{}");

function show(id){
["home","awards","admin"].forEach(x=>{
document.getElementById(x).classList.add("hidden");
});
document.getElementById(id).classList.remove("hidden");
if(id==="awards") renderAwards();
}

function setupAwards(){
const select=document.getElementById("awardSelect");
select.innerHTML=awards.map((a,i)=>
`<option value="${i}">${a[0]} ${a[1]}</option>`
).join("");
}

function renderAwards(){
const list=document.getElementById("awardList");
list.innerHTML=awards.map((a,i)=>{
const w=winners[i];
return `<div class="award">
<span class="emoji">${a[0]}</span>
<div><b>${a[1]}</b><br>
<span class="winner">${w ? escapeText(w.name) : "Winner not announced yet"}</span>
${w ? `<div class="small">Team: ${escapeText(w.team)}</div>` : ""}
</div></div>`;
}).join("");
}

function escapeText(value){
const div=document.createElement("div");
div.textContent=value;
return div.innerHTML;
}

function saveAward(){
const id=document.getElementById("awardSelect").value;
const name=document.getElementById("winnerName").value.trim();
const team=document.getElementById("winnerTeam").value.trim();
const message=document.getElementById("message");

if(!name || !team){
message.textContent="Please enter player name and team.";
return;
}

winners[id]={name,team};
localStorage.setItem("fcAwards",JSON.stringify(winners));
message.textContent="Award saved in this browser!";
document.getElementById("winnerName").value="";
document.getElementById("winnerTeam").value="";
renderAwards();
}

setupAwards();
renderAwards();
</script>
</body>
</html>
