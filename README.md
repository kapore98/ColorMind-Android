
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>LEGENDS FIGHT</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#080d19;color:white;
 font-family:Arial;text-align:center;
}
header{
 padding:18px;background:#111b30;
 color:#ffbd39;font-size:25px;font-weight:bold;
 letter-spacing:2px;
}
.arena{
 position:relative;height:390px;
 max-width:750px;margin:auto;overflow:hidden;
 background:linear-gradient(#172c50,#542d50 65%,#161525);
 border-bottom:8px solid #d48a39;
}
.arena:before{
 content:"";position:absolute;inset:0;
 background:radial-gradient(ellipse at 50% 100%,#ff9b3740,transparent 65%);
}
.sun{
 position:absolute;top:45px;left:43%;
 width:90px;height:90px;border-radius:50%;
 background:#ffb64d;box-shadow:0 0 60px #ff7020;
}
.fighter{
 position:absolute;bottom:10px;
 font-size:85px;transition:left .12s,transform .12s;
 filter:drop-shadow(0 8px 5px #000);
}
#hero{left:12%}
#enemy{right:12%}
.hud{display:flex;justify-content:space-around;
 padding:15px 8px;gap:12px}
.health{width:42%;background:#333;height:18px;
 border:2px solid white;border-radius:20px;overflow:hidden}
.fill{height:100%;background:#20e879;width:100%;
 transition:width .2s}
.name{margin-bottom:5px;font-weight:bold}
#message{color:#ffc04a;font-size:20px;
 height:35px;margin:8px}
.controls{
 max-width:650px;margin:12px auto;
 display:flex;justify-content:space-around;
 flex-wrap:wrap;gap:10px;padding:10px
}
button{
 border:0;border-radius:15px;padding:16px 19px;
 color:white;font-size:19px;font-weight:bold;
 background:#263b62;box-shadow:0 4px #101b30;
 touch-action:none;user-select:none;
}
button:active{transform:translateY(4px);box-shadow:none}
.attack{background:#bd303c}
.special{background:#9a38ce}
.jump{background:#187bba}
#restart{background:#bd8430;margin-bottom:20px}
footer{color:#8794aa;padding:15px}
</style>
</head>
<body>

<header>⚔ LEGENDS FIGHT ⚔</header>

<div class="hud">
 <div>
  <div class="name">🥷 أنت</div>
  <div class="health"><div id="hp1" class="fill"></div></div>
 </div>
 <div>
  <div class="name">👹 الخصم</div>
  <div class="health"><div id="hp2" class="fill"></div></div>
 </div>
</div>

<div class="arena" id="arena">
 <div class="sun"></div>
 <div class="fighter" id="hero">🥷</div>
 <div class="fighter" id="enemy">👹</div>
</div>

<div id="message">استعد للقتال!</div>

<div class="controls">
 <button id="left">◀</button>
 <button id="right">▶</button>
 <button class="jump" id="jump">⬆ قفز</button>
 <button class="attack" id="hit">👊 لكمة</button>
 <button class="special" id="special">🔥 ضربة خاصة</button>
</div>

<button id="restart">🔄 إعادة القتال</button>

<footer>LEGENDS FIGHT - تحدى خصمك!</footer>

<script>
const hero=document.getElementById("hero");
const enemy=document.getElementById("enemy");
const hp1=document.getElementById("hp1");
const hp2=document.getElementById("hp2");
const message=document.getElementById("message");
const arena=document.getElementById("arena");

let x=12, playerHP=100, enemyHP=100;
let jumping=false, over=false, lastEnemy=0;

function update(){
 hero.style.left=x+"%";
 hp1.style.width=playerHP+"%";
 hp2.style.width=enemyHP+"%";
}

function finish(){
 if(enemyHP<=0){
  message.textContent="🏆 انتصرت! بطل القتال!";
  over=true;
 }
 if(playerHP<=0){
  message.textContent="💀 خسرت! حاول مرة أخرى";
  over=true;
 }
}

function move(n){
 if(over)return;
 x=Math.max(2,Math.min(75,x+n));
 update();
}

function attack(power){
 if(over)return;
 const distance=Math.abs(x- (100-parseFloat(enemy.style.right || 12)));
 if(distance<30){
  enemyHP=Math.max(0,enemyHP-power);
  enemy.style.transform="rotate(20deg) scale(1.15)";
  setTimeout(()=>enemy.style.transform="",180);
  message.textContent=power>20?"🔥 ضربة قوية!":"👊 أصبت الخصم!";
 }else{
  message.textContent="اقترب من خصمك أولاً!";
 }
 update();finish();
}

function jump(){
 if(over||jumping)return;
 jumping=true;
 hero.style.transform="translateY(-95px)";
 setTimeout(()=>{
  hero.style.transform="";
  jumping=false;
 },450);
}

function reset(){
 x=12;playerHP=100;enemyHP=100;
 over=false;jumping=false;
 hero.style.transform="";
 enemy.style.transform="";
 message.textContent="استعد للقتال!";
 update();
}

document.getElementById("left").onpointerdown=()=>move(-4);
document.getElementById("right").onpointerdown=()=>move(4);
document.getElementById("hit").onpointerdown=()=>attack(12);
document.getElementById("special").onpointerdown=()=>attack(28);
document.getElementById("jump").onpointerdown=jump;
document.getElementById("restart").onclick=reset;

document.onkeydown=e=>{
 if(e.repeat)return;
 if(e.key==="ArrowLeft"||e.key==="a")move(-4);
 if(e.key==="ArrowRight"||e.key==="d")move(4);
 if(e.key==="ArrowUp"||e.key==="w")jump();
 if(e.key===" ")attack(12);
 if(e.key==="Enter")attack(28);
};

// هجوم الخصم التلقائي
setInterval(()=>{
 if(over)return;
 const distance=Math.abs(x-(100-12));
 if(distance<27 && Date.now()-lastEnemy>1800){
  lastEnemy=Date.now();
  if(!jumping){
   playerHP=Math.max(0,playerHP-7);
   message.textContent="👹 الخصم هاجمك!";
   update();finish();
  }
 }
},300);

update();
</script>
</body>
</html>
