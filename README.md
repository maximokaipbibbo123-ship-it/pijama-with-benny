<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>Pijama with Benny</title>
  <style>
    body { margin:0; background:#000; overflow:hidden; touch-action:none; }
    canvas { display:block; margin:0 auto; background:#222; image-rendering:pixelated; }
    #controls { position:fixed; bottom:10px; left:0; right:0; display:flex; justify-content:space-between; padding:10px; }
    .btn { width:60px; height:60px; border-radius:50%; background:#fff4; color:#fff; display:flex; align-items:center; justify-content:center; font-size:20px; }
    #joystick { width:100px; height:100px; border-radius:50%; background:#fff2; position:relative; }
    #stick { width:40px; height:40px; border-radius:50%; background:#fff7; position:absolute; top:30px; left:30px; }
  </style>
</head>
<body>
<canvas id="game" width="480" height="320"></canvas>

<div id="controls">
  <div id="joystick"><div id="stick"></div></div>
  <div style="display:flex;gap:10px;">
    <div class="btn" id="btnA">A</div>
    <div class="btn" id="btnZz">Zz</div>
  </div>
</div>

<script>
const canvas=document.getElementById('game');
const ctx=canvas.getContext('2d');
let px=200,py=150;
let dream=false;
let logs=[];

function log(t){logs.push(t);if(logs.length>4)logs.shift();}

function draw(){
  ctx.fillStyle=dream?'#113':'#030';
  ctx.fillRect(0,0,canvas.width,canvas.height);
  ctx.fillStyle='#ff0';
  ctx.fillRect(px,py,20,20);
  ctx.fillStyle='#fff';
  ctx.font='14px monospace';
  logs.forEach((l,i)=>ctx.fillText(l,10,15+i*15));
}

let keys={};
function loop(){
  if(keys['ArrowLeft'])px-=2;
  if(keys['ArrowRight'])px+=2;
  if(keys['ArrowUp'])py-=2;
  if(keys['ArrowDown'])py+=2;
  draw();
  requestAnimationFrame(loop);
}
loop();

document.getElementById('btnA').addEventListener('touchstart',()=>{ log(dream?"Usaste un material":"Revisaste el entorno"); });
document.getElementById('btnZz').addEventListener('touchstart',()=>{ dream=!dream; log(dream?"Entraste al sueño":"Volviste a la realidad"); });

// Joystick
const joystick=document.getElementById('joystick');
const stick=document.getElementById('stick');
let jx=0,jy=0;
function setStick(dx,dy){
  stick.style.left=(30+dx*30)+'px';
  stick.style.top=(30+dy*30)+'px';
}
joystick.addEventListener('touchmove',e=>{
  const rect=joystick.getBoundingClientRect();
  const t=e.touches[0];
  let dx=(t.clientX-rect.left-50)/50;
  let dy=(t.clientY-rect.top-50)/50;
  dx=Math.max(-1,Math.min(1,dx));
  dy=Math.max(-1,Math.min(1,dy));
  jx=dx;jy=dy;
  setStick(dx,dy);
  keys['ArrowLeft']=dx<-0.3;
  keys['ArrowRight']=dx>0.3;
  keys['ArrowUp']=dy<-0.3;
  keys['ArrowDown']=dy>0.3;
});
joystick.addEventListener('touchend',()=>{ jx=jy=0;setStick(0,0);keys={}; });
</script>
</body>
</html>
