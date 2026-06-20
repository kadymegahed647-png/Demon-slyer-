<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>قاتل الشياطين</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@700;900&display=swap');
*{margin:0;padding:0;box-sizing:border-box}
body{background:#000;overflow:hidden;width:100vw;height:100vh;font-family:'Cinzel',serif}
canvas{display:block;position:fixed;top:0;left:0}
#hud{position:fixed;top:0;left:0;right:0;z-index:20;pointer-events:none;padding:18px 24px;display:flex;align-items:flex-start;justify-content:space-between}
.bar-wrap{display:flex;flex-direction:column;gap:6px}
.bar-label{font-size:.6rem;letter-spacing:.2em;color:rgba(255,255,255,.45);text-transform:uppercase}
.bar-bg{width:200px;height:10px;background:rgba(255,255,255,.08);border-radius:5px;overflow:hidden;border:1px solid rgba(255,255,255,.1)}
.bar-fill{height:100%;border-radius:5px;transition:width .2s}
#hp-fill{background:linear-gradient(90deg,#c0392b,#e74c3c);box-shadow:0 0 8px #e74c3c99}
#xp-fill{background:linear-gradient(90deg,#8e44ad,#a855f7);box-shadow:0 0 8px #a855f799}
#rage-fill{background:linear-gradient(90deg,#e67e22,#f39c12);box-shadow:0 0 8px #f39c1299}
.hud-right{text-align:left;display:flex;flex-direction:column;gap:8px;align-items:flex-end}
#score-display{font-size:1.4rem;color:#fff;letter-spacing:.1em;text-shadow:0 0 20px #a855f7}
#wave-display{font-size:.7rem;letter-spacing:.3em;color:rgba(255,255,255,.4)}
#kills-display{font-size:.7rem;letter-spacing:.2em;color:#e74c3c;text-shadow:0 0 8px #e74c3c}
#combo-display{position:fixed;top:50%;left:50%;transform:translate(-50%,-60px);font-size:2rem;color:#f39c12;text-shadow:0 0 20px #f39c12,0 0 40px #e67e22;letter-spacing:.2em;pointer-events:none;z-index:25;opacity:0;transition:opacity .3s}
#skill-bar{position:fixed;bottom:22px;left:50%;transform:translateX(-50%);display:flex;gap:10px;z-index:20;pointer-events:none}
.skill-slot{width:50px;height:50px;border:2px solid rgba(255,255,255,.15);border-radius:8px;background:rgba(0,0,0,.5);display:flex;flex-direction:column;align-items:center;justify-content:center;position:relative;overflow:hidden}
.skill-slot .key{font-size:.55rem;color:rgba(255,255,255,.4);letter-spacing:.1em;position:absolute;top:4px;left:4px}
.skill-slot .icon{font-size:1.3rem;line-height:1}
.skill-cd{position:absolute;inset:0;background:rgba(0,0,0,.7);display:flex;align-items:center;justify-content:center;font-size:.7rem;color:#fff}
.skill-slot.ready{border-color:rgba(255,200,100,.5);box-shadow:0 0 12px rgba(255,200,100,.3)}
#screen{position:fixed;inset:0;z-index:50;display:flex;flex-direction:column;align-items:center;justify-content:center;background:rgba(0,0,0,.85);backdrop-filter:blur(8px)}
#screen h1{font-size:clamp(3rem,8vw,5.5rem);color:#fff;letter-spacing:.15em;text-shadow:0 0 40px #c0392b,0 0 100px #8e0000;margin-bottom:.3em;animation:titlePulse 3s ease-in-out infinite}
#screen .sub{font-size:clamp(.7rem,1.5vw,.95rem);letter-spacing:.5em;color:rgba(255,255,255,.3);margin-bottom:3rem;text-transform:uppercase}
.big-btn{background:none;border:1px solid rgba(255,80,80,.4);color:#fff;font-family:'Cinzel',serif;font-size:.9rem;letter-spacing:.4em;padding:14px 40px;border-radius:4px;cursor:pointer;transition:all .4s;text-transform:uppercase;box-shadow:0 0 20px rgba(200,0,0,.2) inset}
.big-btn:hover{background:rgba(200,0,0,.15);border-color:rgba(255,80,80,.8);box-shadow:0 0 40px rgba(200,0,0,.4) inset,0 0 20px rgba(200,0,0,.3)}
@keyframes titlePulse{0%,100%{text-shadow:0 0 40px #c0392b,0 0 100px #8e0000}50%{text-shadow:0 0 60px #e74c3c,0 0 140px #c0392b,0 0 200px #8e0000}}
#controls-hint{position:fixed;bottom:80px;left:50%;transform:translateX(-50%);color:rgba(255,255,255,.2);font-size:.6rem;letter-spacing:.3em;z-index:20;pointer-events:none;white-space:nowrap}
.dmg-num{position:fixed;pointer-events:none;z-index:30;font-family:'Cinzel',serif;font-weight:700;text-shadow:0 0 8px currentColor;animation:floatUp .8s ease forwards}
@keyframes floatUp{0%{opacity:1;transform:translateY(0) scale(1)}100%{opacity:0;transform:translateY(-60px) scale(.7)}}
</style>
</head>
<body>
<canvas id="c"></canvas>

<!-- HUD -->
<div id="hud">
  <div class="bar-wrap">
    <div class="bar-label">الصحة</div>
    <div class="bar-bg"><div class="bar-fill" id="hp-fill" style="width:100%"></div></div>
    <div class="bar-label">الخبرة</div>
    <div class="bar-bg"><div class="bar-fill" id="xp-fill" style="width:0%"></div></div>
    <div class="bar-label">نار الغضب</div>
    <div class="bar-bg"><div class="bar-fill" id="rage-fill" style="width:0%"></div></div>
  </div>
  <div class="hud-right">
    <div id="score-display">0</div>
    <div id="wave-display">الموجة ١</div>
    <div id="kills-display">0 شيطان</div>
  </div>
</div>

<div id="combo-display">COMBO x3</div>

<!-- Skills -->
<div id="skill-bar">
  <div class="skill-slot ready" id="s1"><span class="key">Z</span><span class="icon">⚔️</span></div>
  <div class="skill-slot" id="s2"><span class="key">X</span><span class="icon">🔥</span></div>
  <div class="skill-slot" id="s3"><span class="key">C</span><span class="icon">⚡</span></div>
  <div class="skill-slot" id="s4"><span class="key">V</span><span class="icon">💀</span></div>
</div>

<div id="controls-hint">WASD حركة · انقر للضرب · Z X C V مهارات</div>

<!-- Start/Game Over screen -->
<div id="screen">
  <h1>قاتل الشياطين</h1>
  <p class="sub">أنت المحارب الأخير</p>
  <button class="big-btn" id="start-btn">ابدأ المعركة</button>
</div>

<script>
'use strict';
const C=document.getElementById('c');
const ctx=C.getContext('2d');
let W,H;
function resize(){W=C.width=window.innerWidth;H=C.height=window.innerHeight}
resize();
window.addEventListener('resize',resize);

/* ── State ── */
let state='menu'; // menu | playing | dead
let frame=0,score=0,kills=0,wave=1,combo=0,comboTimer=0;
let xp=0,xpNext=100,level=1;
let rage=0;

/* ── Input ── */
const keys={};
const mouse={x:W/2,y:H/2,down:false};
document.addEventListener('keydown',e=>{keys[e.code]=true;if(state==='playing') handleSkill(e.code);});
document.addEventListener('keyup',e=>{keys[e.code]=false});
C.addEventListener('mousemove',e=>{mouse.x=e.clientX;mouse.y=e.clientY});
C.addEventListener('mousedown',e=>{mouse.down=true;if(state==='playing') playerAttack(e.clientX,e.clientY)});
C.addEventListener('mouseup',()=>mouse.down=false);
C.addEventListener('touchmove',e=>{e.preventDefault();mouse.x=e.touches[0].clientX;mouse.y=e.touches[0].clientY},{passive:false});
C.addEventListener('touchstart',e=>{e.preventDefault();playerAttack(e.touches[0].clientX,e.touches[0].clientY)},{passive:false});

/* ── Player ── */
const player={
  x:0,y:0,hp:100,maxHp:100,
  speed:3.5,r:18,
  attackCd:0,invincible:0,
  angle:0,
  trail:[],
  dashCd:0,dashing:false,dashDir:{x:0,y:0},dashFrames:0,
};

/* ── Particles ── */
let particles=[];
function spawnParticle(x,y,vx,vy,life,col,size=3){
  particles.push({x,y,vx,vy,life,maxLife:life,col,size,r:Math.random()*Math.PI*2});
}
function spawnBurst(x,y,col,n=14,speed=5){
  for(let i=0;i<n;i++){
    const a=Math.random()*Math.PI*2;
    const sp=(1+Math.random())*speed;
    spawnParticle(x,y,Math.cos(a)*sp,Math.sin(a)*sp,20+Math.random()*20,col,2+Math.random()*4);
  }
}
function spawnBlood(x,y,n=8){
  for(let i=0;i<n;i++){
    const a=Math.random()*Math.PI*2;
    spawnParticle(x,y,Math.cos(a)*(2+Math.random()*6),Math.sin(a)*(2+Math.random()*6),25+Math.random()*20,'#c0392b',2+Math.random()*3);
  }
}

/* ── Projectiles ── */
let projectiles=[];
function spawnProjectile(x,y,tx,ty,spd,dmg,col,r=7,piercing=false){
  const a=Math.atan2(ty-y,tx-x);
  projectiles.push({x,y,vx:Math.cos(a)*spd,vy:Math.sin(a)*spd,dmg,col,r,piercing,life:120,trail:[]});
}

/* ── Enemies ── */
let enemies=[];
const ETYPES=[
  {name:'شبح صغير', col:'#7d3c98', r:14, hp:30, spd:1.5, dmg:8, xp:15, score:10},
  {name:'وحش النار', col:'#e74c3c', r:20, hp:80, spd:1.0, dmg:18, xp:35, score:30},
  {name:'سيد الظلام', col:'#1a1a2e', r:28, hp:200, spd:0.7, dmg:30, xp:80, score:100},
  {name:'شيطان الريح', col:'#27ae60', r:12, hp:20, spd:3.5, dmg:6, xp:12, score:15},
  {name:'ملك الجحيم', col:'#c0392b', r:36, hp:600, spd:0.5, dmg:50, xp:200, score:500},
];

function spawnEnemy(type){
  const t=ETYPES[type]??ETYPES[0];
  const side=Math.floor(Math.random()*4);
  let x,y;
  if(side===0){x=Math.random()*W;y=-50}
  else if(side===1){x=W+50;y=Math.random()*H}
  else if(side===2){x=Math.random()*W;y=H+50}
  else{x=-50;y=Math.random()*H}
  enemies.push({
    x,y,hp:t.hp*(1+wave*0.15),maxHp:t.hp*(1+wave*0.15),
    spd:t.spd*(1+wave*.05),dmg:t.dmg,xp:t.xp,score:t.score,
    col:t.col,r:t.r,name:t.name,
    angle:0,hitFlash:0,
    projectileCd: type===2?120:type===4?60:0,
    isBoss: type===4,
    phase:0, // boss phases
  });
}

/* ── Wave system ── */
let waveTimer=0,waveEnemies=0,waveKilled=0,waveTarget=0;
const waveDef=[
  // [type, count]
  [[0,8]],
  [[0,6],[3,4]],
  [[0,8],[1,3]],
  [[0,5],[1,3],[3,6]],
  [[2,1],[0,6],[3,4]],
  [[1,6],[3,8],[0,8]],
  [[4,1]],  // BOSS
];
function startWave(n){
  wave=n;
  waveKilled=0;
  waveEnemies=0;
  const def=waveDef[(n-1)%waveDef.length];
  def.forEach(([type,cnt])=>{
    waveTarget+=cnt;
    for(let i=0;i<cnt;i++) setTimeout(()=>spawnEnemy(type),waveEnemies++*600+Math.random()*400);
  });
  document.getElementById('wave-display').textContent=`الموجة ${toArabicNum(n)}`;
}
function toArabicNum(n){const a=['٠','١','٢','٣','٤','٥','٦','٧','٨','٩'];return String(n).split('').map(d=>a[+d]??d).join('')}

/* ── Skills ── */
const skills=[
  {name:'شعلة السيف', cd:0, maxCd:0, ready:true},  // basic always ready
  {name:'بركان', cd:0, maxCd:300, ready:true},
  {name:'صاعقة', cd:0, maxCd:180, ready:true},
  {name:'موت شامل', cd:0, maxCd:600, ready:true},
];
function handleSkill(code){
  if(code==='KeyZ') playerAttack(mouse.x,mouse.y);
  if(code==='KeyX') skillVolcano();
  if(code==='KeyC') skillLightning();
  if(code==='KeyV') skillDeath();
  if(code==='Space'||code==='ShiftLeft') playerDash();
}
function skillVolcano(){
  if(skills[1].cd>0)return;
  skills[1].cd=skills[1].maxCd;
  for(let i=0;i<16;i++){
    const a=(Math.PI*2/16)*i;
    spawnProjectile(player.x,player.y,player.x+Math.cos(a)*200,player.y+Math.sin(a)*200,6,35,'#e67e22',12,true);
  }
  spawnBurst(player.x,player.y,'#e67e22',25,8);
  screenShake(6,15);
}
function skillLightning(){
  if(skills[2].cd>0)return;
  skills[2].cd=skills[2].maxCd;
  // zap 3 nearest enemies
  const sorted=[...enemies].sort((a,b)=>dist(a,player)-dist(b,player));
  sorted.slice(0,3).forEach(e=>{
    spawnBurst(e.x,e.y,'#00d4ff',12,6);
    damageEnemy(e,60+level*5);
    for(let i=0;i<8;i++) spawnParticle(e.x,e.y,(Math.random()-.5)*10,(Math.random()-.5)*10,15,'#00d4ff',3);
  });
  screenShake(4,10);
}
function skillDeath(){
  if(skills[3].cd>0||rage<80)return;
  skills[3].cd=skills[3].maxCd;
  rage=0;
  enemies.forEach(e=>{
    damageEnemy(e,e.maxHp*.6);
    spawnBurst(e.x,e.y,'#a855f7',20,7);
  });
  screenShake(12,25);
  for(let i=0;i<3;i++){
    setTimeout(()=>{
      const a=Math.random()*Math.PI*2,r=100+Math.random()*200;
      spawnBurst(player.x+Math.cos(a)*r,player.y+Math.sin(a)*r,'#a855f7',30,9);
    },i*120);
  }
}
function playerDash(){
  if(player.dashCd>0||player.dashing)return;
  player.dashCd=90;player.dashing=true;player.dashFrames=14;player.invincible=20;
  const dx=mouse.x-player.x,dy=mouse.y-player.y,d=Math.hypot(dx,dy)||1;
  player.dashDir={x:dx/d,y:dy/d};
  spawnBurst(player.x,player.y,'#a855f7',10,4);
}
function playerAttack(tx,ty){
  if(player.attackCd>0)return;
  player.attackCd=18;
  const dmg=15+level*3;
  spawnProjectile(player.x,player.y,tx,ty,11,dmg,'#f0c040',8);
  spawnBurst(player.x,player.y,'#f0c040',5,3);
  // melee check
  enemies.forEach(e=>{
    if(dist(e,player)<60){damageEnemy(e,dmg*1.5);spawnBlood(e.x,e.y);}
  });
}

/* ── Camera shake ── */
let shakeAmt=0,shakeDur=0;
function screenShake(amt,dur){shakeAmt=Math.max(shakeAmt,amt);shakeDur=Math.max(shakeDur,dur);}

/* ── Utils ── */
function dist(a,b){return Math.hypot(a.x-b.x,a.y-b.y)}
function damageEnemy(e,dmg){
  e.hp-=dmg;e.hitFlash=8;
  spawnDmgNum(e.x,e.y-e.r,dmg,'#f0c040');
  rage=Math.min(100,rage+3);
}
function spawnDmgNum(x,y,val,col){
  const el=document.createElement('div');
  el.className='dmg-num';
  el.style.cssText=`left:${x}px;top:${y}px;color:${col};font-size:${.8+val/100}rem;transform:translate(-50%,-50%)`;
  el.textContent=Math.round(val);
  document.body.appendChild(el);
  setTimeout(()=>el.remove(),800);
}

/* ── Floor tiles ── */
function drawFloor(){
  const tileSize=80;
  ctx.save();
  for(let tx=0;tx<Math.ceil(W/tileSize)+1;tx++){
    for(let ty=0;ty<Math.ceil(H/tileSize)+1;ty++){
      const xx=tx*tileSize,yy=ty*tileSize;
      const dark=(tx+ty)%2;
      ctx.fillStyle=dark?'#0d0d18':'#0a0a14';
      ctx.fillRect(xx,yy,tileSize,tileSize);
      // crack lines
      if(Math.random()<.003){
        ctx.strokeStyle='rgba(255,0,0,.06)';
        ctx.lineWidth=1;
        ctx.beginPath();
        ctx.moveTo(xx+Math.random()*tileSize,yy+Math.random()*tileSize);
        ctx.lineTo(xx+Math.random()*tileSize,yy+Math.random()*tileSize);
        ctx.stroke();
      }
    }
  }
  // edge vignette
  const vg=ctx.createRadialGradient(W/2,H/2,H*.2,W/2,H/2,H*.8);
  vg.addColorStop(0,'transparent');
  vg.addColorStop(1,'rgba(0,0,0,.7)');
  ctx.fillStyle=vg;
  ctx.fillRect(0,0,W,H);
  ctx.restore();
}

/* ── Draw Player ── */
function drawPlayer(){
  const p=player;
  // trail
  p.trail.forEach((t,i)=>{
    const a=(1-i/p.trail.length)*0.35;
    ctx.save();
    ctx.globalAlpha=a;
    ctx.fillStyle='#a855f7';
    ctx.beginPath();ctx.arc(t.x,t.y,p.r*(1-i/p.trail.length)*.8,0,Math.PI*2);ctx.fill();
    ctx.restore();
  });

  ctx.save();
  ctx.translate(p.x,p.y);
  ctx.rotate(p.angle);

  // glow aura
  if(rage>70){
    const g=ctx.createRadialGradient(0,0,p.r,0,0,p.r*3);
    g.addColorStop(0,'rgba(168,85,247,.25)');g.addColorStop(1,'transparent');
    ctx.fillStyle=g;ctx.beginPath();ctx.arc(0,0,p.r*3,0,Math.PI*2);ctx.fill();
  }

  // body - warrior silhouette
  ctx.fillStyle=p.invincible>0&&Math.floor(frame/3)%2?'rgba(255,255,255,.5)':'#1a1a1a';
  ctx.beginPath();ctx.arc(0,0,p.r,0,Math.PI*2);ctx.fill();
  // armor plate
  ctx.fillStyle='#2c3e50';
  ctx.beginPath();ctx.ellipse(0,0,p.r*.85,p.r*.85,0,0,Math.PI*2);ctx.fill();
  // chest symbol
  ctx.fillStyle='#c0392b';
  ctx.beginPath();ctx.moveTo(0,-10);ctx.lineTo(-7,5);ctx.lineTo(0,2);ctx.lineTo(7,5);ctx.closePath();ctx.fill();
  // sword
  ctx.strokeStyle='#c0c0c0';ctx.lineWidth=3;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(p.r*.3,0);ctx.lineTo(p.r*2.2,0);ctx.stroke();
  ctx.fillStyle='#8b7355';ctx.fillRect(p.r*.1,-5,8,10);

  ctx.restore();
}

/* ── Draw Enemy ── */
function drawEnemy(e){
  ctx.save();
  ctx.translate(e.x,e.y);

  const flash=e.hitFlash>0;
  // glow
  const g=ctx.createRadialGradient(0,0,e.r*.3,0,0,e.r*2.2);
  g.addColorStop(0,e.col+'88');g.addColorStop(1,'transparent');
  ctx.fillStyle=g;ctx.beginPath();ctx.arc(0,0,e.r*2.2,0,Math.PI*2);ctx.fill();

  // body
  ctx.fillStyle=flash?'#fff':e.col;
  ctx.beginPath();ctx.arc(0,0,e.r,0,Math.PI*2);ctx.fill();

  // glowing eyes
  ctx.fillStyle=flash?e.col:'#ff3333';
  const eyeX=e.r*.3,eyeY=-e.r*.2;
  ctx.beginPath();ctx.arc(-eyeX,eyeY,e.r*.2,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(eyeX,eyeY,e.r*.2,0,Math.PI*2);ctx.fill();
  // pupils
  ctx.fillStyle='#000';
  ctx.beginPath();ctx.arc(-eyeX+1,eyeY+1,e.r*.08,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(eyeX+1,eyeY+1,e.r*.08,0,Math.PI*2);ctx.fill();

  // horns (big enemies)
  if(e.r>18){
    ctx.strokeStyle=flash?'#fff':'#8b0000';ctx.lineWidth=3;ctx.lineCap='round';
    ctx.beginPath();ctx.moveTo(-e.r*.5,-e.r*.8);ctx.lineTo(-e.r*.3,-e.r*1.5);ctx.stroke();
    ctx.beginPath();ctx.moveTo(e.r*.5,-e.r*.8);ctx.lineTo(e.r*.3,-e.r*1.5);ctx.stroke();
  }

  // HP bar
  const bw=e.r*2.5,bh=4,bx=-bw/2,by=-e.r-12;
  ctx.fillStyle='rgba(0,0,0,.5)';ctx.fillRect(bx,by,bw,bh);
  ctx.fillStyle=e.hp/e.maxHp>.5?'#27ae60':'#e74c3c';
  ctx.fillRect(bx,by,bw*(e.hp/e.maxHp),bh);

  if(e.isBoss){
    ctx.fillStyle='rgba(200,0,0,.8)';
    ctx.font=`bold 9px Cinzel`;ctx.textAlign='center';
    ctx.fillText(e.name,0,-e.r-20);
  }

  ctx.restore();
  if(e.hitFlash>0)e.hitFlash--;
}

/* ── Draw Projectile ── */
function drawProjectile(p){
  ctx.save();
  const g=ctx.createRadialGradient(p.x,p.y,0,p.x,p.y,p.r*2.5);
  g.addColorStop(0,p.col+'ff');g.addColorStop(.5,p.col+'88');g.addColorStop(1,'transparent');
  ctx.fillStyle=g;ctx.beginPath();ctx.arc(p.x,p.y,p.r*2.5,0,Math.PI*2);ctx.fill();
  ctx.fillStyle=p.col;ctx.beginPath();ctx.arc(p.x,p.y,p.r,0,Math.PI*2);ctx.fill();
  // trail
  p.trail.slice(0,6).forEach((t,i)=>{
    ctx.globalAlpha=(1-i/6)*.4;
    ctx.beginPath();ctx.arc(t.x,t.y,p.r*(1-i/6)*.7,0,Math.PI*2);ctx.fill();
  });
  ctx.restore();
}

/* ── Draw Particles ── */
function drawParticle(p){
  const a=p.life/p.maxLife;
  ctx.save();ctx.globalAlpha=a;
  const g=ctx.createRadialGradient(p.x,p.y,0,p.x,p.y,p.size*2);
  g.addColorStop(0,p.col+'ff');g.addColorStop(1,p.col+'00');
  ctx.fillStyle=g;ctx.beginPath();ctx.arc(p.x,p.y,p.size*2,0,Math.PI*2);ctx.fill();
  ctx.restore();
}

/* ── Atmospheric effects ── */
function drawAtmosphere(){
  // Edge red fog
  const fog=ctx.createRadialGradient(W/2,H/2,Math.min(W,H)*.3,W/2,H/2,Math.min(W,H)*.8);
  fog.addColorStop(0,'transparent');
  fog.addColorStop(1,`rgba(120,0,0,${.08+Math.sin(frame*.02)*.03})`);
  ctx.fillStyle=fog;ctx.fillRect(0,0,W,H);

  // floating embers
  if(frame%8===0&&state==='playing'){
    const x=Math.random()*W,y=H+10;
    spawnParticle(x,y,(Math.random()-.5)*1,(-(Math.random()*.5+.5))*2,80+Math.random()*80,'#e67e22',1+Math.random()*2);
  }
}

/* ── HUD update ── */
function updateHUD(){
  document.getElementById('hp-fill').style.width=(player.hp/player.maxHp*100)+'%';
  document.getElementById('xp-fill').style.width=(xp/xpNext*100)+'%';
  document.getElementById('rage-fill').style.width=rage+'%';
  document.getElementById('score-display').textContent=score.toLocaleString('ar-EG');
  document.getElementById('kills-display').textContent=toArabicNum(kills)+' شيطان';
  // skill cooldowns
  [1,2,3].forEach(i=>{
    const s=skills[i],el=document.getElementById('s'+(i+1));
    let cd=el.querySelector('.skill-cd');
    if(s.cd>0){
      el.classList.remove('ready');
      if(!cd){cd=document.createElement('div');cd.className='skill-cd';el.appendChild(cd);}
      cd.textContent=Math.ceil(s.cd/60)+'s';
    } else {
      el.classList.add('ready');
      if(cd)cd.remove();
    }
  });
  // rage skill glow
  const vs=document.getElementById('s4');
  if(rage>=80)vs.classList.add('ready');else vs.classList.remove('ready');
}

/* ── Combo display ── */
let comboEl=document.getElementById('combo-display');
function showCombo(){
  if(combo<2)return;
  comboEl.textContent=`COMBO ×${combo}`;
  comboEl.style.opacity='1';
  comboEl.style.fontSize=(1.8+combo*.1)+'rem';
  clearTimeout(comboEl._t);
  comboEl._t=setTimeout(()=>{comboEl.style.opacity='0';},800);
}

/* ── Main game loop ── */
function update(){
  frame++;

  // Player movement
  const p=player;
  if(p.dashing){
    p.x+=p.dashDir.x*14;p.y+=p.dashDir.y*14;
    p.dashFrames--;
    if(p.dashFrames<=0)p.dashing=false;
  } else {
    let dx=0,dy=0;
    if(keys['KeyW']||keys['ArrowUp'])dy=-1;
    if(keys['KeyS']||keys['ArrowDown'])dy=1;
    if(keys['KeyA']||keys['ArrowLeft'])dx=-1;
    if(keys['KeyD']||keys['ArrowRight'])dx=1;
    if(dx&&dy){dx*=.707;dy*=.707;}
    p.x=Math.max(p.r,Math.min(W-p.r,p.x+dx*p.speed));
    p.y=Math.max(p.r,Math.min(H-p.r,p.y+dy*p.speed));
  }

  // Player angle toward mouse
  p.angle=Math.atan2(mouse.y-p.y,mouse.x-p.x);

  // Trail
  p.trail.unshift({x:p.x,y:p.y});
  if(p.trail.length>12)p.trail.pop();

  // Cooldowns
  if(p.attackCd>0)p.attackCd--;
  if(p.dashCd>0)p.dashCd--;
  if(p.invincible>0)p.invincible--;
  skills.forEach(s=>{if(s.cd>0)s.cd--;});

  // Auto-attack if mouse held
  if(mouse.down&&p.attackCd===0)playerAttack(mouse.x,mouse.y);

  // Combo decay
  if(comboTimer>0){comboTimer--;if(comboTimer===0)combo=0;}

  // Projectiles
  projectiles=projectiles.filter(pr=>{
    pr.trail.unshift({x:pr.x,y:pr.y});
    if(pr.trail.length>8)pr.trail.pop();
    pr.x+=pr.vx;pr.y+=pr.vy;pr.life--;
    if(pr.life<=0||pr.x<0||pr.x>W||pr.y<0||pr.y>H)return false;
    // hit enemies
    let hit=false;
    enemies.forEach(e=>{
      if(dist(pr,e)<e.r+pr.r){
        damageEnemy(e,pr.dmg);
        spawnBurst(e.x,e.y,pr.col,8,4);
        if(!pr.piercing)hit=true;
      }
    });
    return pr.piercing?true:!hit;
  });

  // Enemies
  enemies=enemies.filter(e=>{
    if(e.hp<=0){
      score+=e.score;kills++;xp+=e.xp;waveKilled++;
      combo++;comboTimer=120;showCombo();
      spawnBurst(e.x,e.y,e.col,20,8);
      spawnBlood(e.x,e.y,12);
      screenShake(4,8);
      if(e.isBoss)screenShake(15,30);
      // level up?
      if(xp>=xpNext){xp-=xpNext;level++;xpNext=Math.round(xpNext*1.4);player.maxHp+=10;player.hp=Math.min(player.maxHp,player.hp+30);}
      return false;
    }
    // move toward player
    const dx=p.x-e.x,dy=p.y-e.y,d=Math.hypot(dx,dy)||1;
    if(d>e.r+p.r){e.x+=dx/d*e.spd;e.y+=dy/d*e.spd;}
    e.angle=Math.atan2(dy,dx);

    // Boss projectile
    if(e.projectileCd>0){e.projectileCd--;}
    else if(e.projectileCd===0){
      const btype=e.isBoss?2:1;
      if(btype===2){for(let i=0;i<8;i++){const a=(Math.PI*2/8)*i;spawnProjectile(e.x,e.y,e.x+Math.cos(a)*100,e.y+Math.sin(a)*100,4,e.dmg*.4,'#c0392b',8);}}
      else{spawnProjectile(e.x,e.y,p.x,p.y,3.5,e.dmg*.5,'#8e44ad',7);}
      e.projectileCd=e.isBoss?80:150;
    }

    // Damage player on touch
    if(dist(e,p)<e.r+p.r&&p.invincible===0){
      p.hp-=e.dmg*.12;p.invincible=25;
      screenShake(5,10);
      spawnBurst(p.x,p.y,'#c0392b',6,3);
      if(p.hp<=0){endGame();return false;}
    }
    return true;
  });

  // Enemy projectiles hit player
  // (already handled above for player; enemy projectiles are blue/purple)

  // Particles
  particles=particles.filter(p=>{
    p.x+=p.vx;p.y+=p.vy;p.vx*=.94;p.vy*=.94;p.life--;
    return p.life>0;
  });

  // Wave advance
  if(waveKilled>=waveTarget&&enemies.length===0&&state==='playing'){
    waveTarget=0;waveKilled=0;
    setTimeout(()=>{if(state==='playing')startWave(wave+1);},2500);
  }

  // Shake decay
  if(shakeDur>0)shakeDur--;else shakeAmt*=.8;

  updateHUD();
}

/* ── Draw ── */
function draw(){
  let sx=0,sy=0;
  if(shakeAmt>.2){sx=(Math.random()-.5)*shakeAmt;sy=(Math.random()-.5)*shakeAmt;}
  ctx.save();
  ctx.translate(sx,sy);

  drawFloor();
  drawAtmosphere();
  particles.forEach(drawParticle);
  projectiles.forEach(drawProjectile);
  enemies.forEach(drawEnemy);
  if(state==='playing')drawPlayer();

  ctx.restore();
}

/* ── Game flow ── */
function startGame(){
  player.x=W/2;player.y=H/2;
  player.hp=player.maxHp=100;
  score=0;kills=0;wave=0;combo=0;xp=0;xpNext=100;level=1;rage=0;frame=0;
  enemies=[];projectiles=[];particles=[];
  player.trail=[];
  skills.forEach(s=>s.cd=0);
  waveTarget=0;waveKilled=0;
  document.getElementById('screen').style.display='none';
  state='playing';
  startWave(1);
}

function endGame(){
  state='dead';
  const scr=document.getElementById('screen');
  scr.style.display='flex';
  scr.innerHTML=`
    <h1 style="font-size:clamp(2rem,6vw,4rem);animation:none;text-shadow:0 0 30px #e74c3c">لقد سقطت</h1>
    <p class="sub" style="margin-bottom:1rem">النتيجة</p>
    <div style="font-size:3rem;color:#f0c040;text-shadow:0 0 20px #f0c040;margin-bottom:.5rem">${score.toLocaleString('ar-EG')}</div>
    <div style="font-size:.75rem;letter-spacing:.4em;color:rgba(255,255,255,.3);margin-bottom:2.5rem">
      ${toArabicNum(kills)} شيطان · الموجة ${toArabicNum(wave)} · المستوى ${toArabicNum(level)}
    </div>
    <button class="big-btn" id="start-btn">العب مجدداً</button>
  `;
  document.getElementById('start-btn').addEventListener('click',startGame);
}

document.getElementById('start-btn').addEventListener('click',startGame);

/* ── Main loop ── */
function loop(){
  if(state==='playing')update();
  draw();
  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
