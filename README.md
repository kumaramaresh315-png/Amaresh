<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy 15th Birthday Navya Rai 🎂</title>

<style>
/* ------------------ GLOBAL ------------------ */
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
}

body{
  width:100vw;
  height:100vh;
  background:radial-gradient(circle at top,#1a237e,#000015);
  overflow:hidden;
  color:white;
}

/* ------------------ SCENE SYSTEM ------------------ */
.scene{
  position:absolute;
  inset:0;
  display:none;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  text-align:center;
  padding:40px;
}

.scene.active{
  display:flex;
}

/* ------------------ TEXT STYLE ------------------ */
.title{
  font-size:3.2rem;
  letter-spacing:2px;
  animation:fadeUp 2s ease forwards;
}

.subtitle{
  margin-top:20px;
  font-size:1.4rem;
  opacity:0.9;
  animation:fadeUp 3s ease forwards;
}

/* ------------------ BUTTON ------------------ */
.btn{
  margin-top:40px;
  padding:15px 35px;
  border:none;
  border-radius:40px;
  font-size:18px;
  cursor:pointer;
  background:linear-gradient(45deg,#ff4081,#ff80ab);
  color:white;
  box-shadow:0 0 25px rgba(255,64,129,0.7);
}

/* ------------------ HEART PARTICLES ------------------ */
.heart{
  position:absolute;
  font-size:22px;
  animation:heartFloat 4s ease forwards;
  pointer-events:none;
}

/* ------------------ BALLOONS ------------------ */
.balloon{
  position:absolute;
  bottom:-120px;
  width:50px;
  height:70px;
  border-radius:50%;
  animation:balloonRise linear infinite;
}
.balloon::after{
  content:"";
  position:absolute;
  bottom:-40px;
  left:50%;
  width:2px;
  height:40px;
  background:white;
}

/* ------------------ FIREWORKS ------------------ */
.firework{
  position:absolute;
  width:6px;
  height:6px;
  border-radius:50%;
  background:transparent;
  animation:fireworkExplode 2s infinite;
}

/* ------------------ CAKE ------------------ */
.cake{
  position:relative;
  width:220px;
  height:160px;
  background:linear-gradient(#ffccbc,#ffab91);
  border-radius:10px;
  margin-top:20px;
}

.layer{
  position:absolute;
  bottom:0;
  width:100%;
  height:50px;
  background:#ff8a65;
}

.candle{
  position:absolute;
  top:-45px;
  left:105px;
  width:10px;
  height:45px;
  background:#d50000;
}

.flame{
  position:absolute;
  top:-12px;
  left:-3px;
  width:16px;
  height:16px;
  background:gold;
  border-radius:50%;
  animation:flicker 0.3s infinite;
}

/* ------------------ KNIFE ------------------ */
.knife{
  position:absolute;
  width:140px;
  height:6px;
  background:silver;
  top:50%;
  left:-160px;
  animation:none;
}

/* ------------------ ANIMATIONS ------------------ */
@keyframes fadeUp{
  from{opacity:0; transform:translateY(40px);}
  to{opacity:1; transform:translateY(0);}
}

@keyframes heartFloat{
  from{transform:translateY(0) scale(1); opacity:1;}
  to{transform:translateY(-250px) scale(1.5); opacity:0;}
}

@keyframes balloonRise{
  from{transform:translateY(0);}
  to{transform:translateY(-130vh);}
}

@keyframes fireworkExplode{
  0%{box-shadow:0 0 5px white;}
  100%{box-shadow:0 0 35px gold;}
}

@keyframes flicker{
  0%{opacity:1;}
  50%{opacity:0.6;}
  100%{opacity:1;}
}

@keyframes knifeCut{
  to{left:50%;}
}

/* ------------------ COUNTDOWN ------------------ */
#countdown{
  font-size:2rem;
  margin-top:20px;
  letter-spacing:3px;
}
</style>
</head>

<body>

<!-- SCENE 1 -->
<div class="scene active">
  <div class="title">🎬 A Birthday Film</div>
  <div class="subtitle">Because some people deserve more than a wish</div>
  <button class="btn" onclick="nextScene()">Begin</button>
</div>

<!-- SCENE 2 -->
<div class="scene">
  <div class="title">Navya Rai</div>
  <div class="subtitle">
    A name that brings smiles,<br>
    warmth, and silent happiness.
  </div>
</div>

<!-- SCENE 3 -->
<div class="scene">
  <div class="title">⏳ Countdown</div>
  <div id="countdown"></div>
</div>

<!-- SCENE 4 -->
<div class="scene">
  <div class="title">🎈 Joy Is Rising</div>
  <div class="subtitle">Just like these balloons in the night sky</div>
</div>

<!-- SCENE 5 -->
<div class="scene">
  <div class="title">🎆 The Sky Celebrates You</div>
  <div class="subtitle">Every spark says your name</div>
</div>

<!-- SCENE 6 -->
<div class="scene">
  <div class="title">🎂 Cake Time</div>
  <div class="cake">
    <div class="layer"></div>
    <div class="candle">
      <div class="flame"></div>
    </div>
    <div class="knife" id="knife"></div>
  </div>
  <button class="btn" onclick="cutCake()">Cut the Cake</button>
</div>

<!-- SCENE 7 -->
<div class="scene">
  <div class="title">💖 Happy 15th Birthday</div>
  <div class="subtitle">
    14 January — the day the world became kinder.<br><br>
    Stay pure. Stay smiling.  
    You are deeply loved.
  </div>
</div>

<script>
/* ------------------ SCENE CONTROL ------------------ */
const scenes=document.querySelectorAll('.scene');
let current=0;

function nextScene(){
  scenes[current].classList.remove('active');
  current++;
  if(current<scenes.length){
    scenes[current].classList.add('active');
  }
}

/* ------------------ HEART TOUCH ------------------ */
document.addEventListener('click',e=>{
  let h=document.createElement('div');
  h.className='heart';
  h.innerHTML='❤️';
  h.style.left=e.clientX+'px';
  h.style.top=e.clientY+'px';
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),4000);
});

/* ------------------ BALLOONS ------------------ */
for(let i=0;i<14;i++){
  let b=document.createElement('div');
  b.className='balloon';
  b.style.left=Math.random()*100+'vw';
  b.style.background=`hsl(${Math.random()*360},80%,60%)`;
  b.style.animationDuration=8+Math.random()*6+'s';
  document.body.appendChild(b);
}

/* ------------------ FIREWORKS ------------------ */
for(let i=0;i<20;i++){
  let f=document.createElement('div');
  f.className='firework';
  f.style.left=Math.random()*100+'vw';
  f.style.top=Math.random()*50+'vh';
  document.body.appendChild(f);
}

/* ------------------ COUNTDOWN ------------------ */
const target=new Date("January 14, 2026 00:00:00").getTime();
setInterval(()=>{
  const now=new Date().getTime();
  const diff=target-now;
  const d=Math.floor(diff/(1000*60*60*24));
  const h=Math.floor((diff%(1000*60*60*24))/(1000*60*60));
  const m=Math.floor((diff%(1000*60*60))/(1000*60));
  document.getElementById("countdown").innerHTML=
    `${d} Days ${h} Hours ${m} Minutes`;
},1000);

/* ------------------ CAKE CUT ------------------ */
function cutCake(){
  const knife=document.getElementById('knife');
  knife.style.animation="knifeCut 2s forwards";
  setTimeout(()=>{
    alert("🎉 Cake Cut! Make a beautiful wish, Navya 💖");
  },2000);
}
</script>

</body>
</html>
