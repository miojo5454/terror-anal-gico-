<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>A floresta</title>
<link href="https://fonts.googleapis.com/css2?family=IM+Fell+English:ital@0;1&family=VT323&display=swap" rel="stylesheet">
<style>
:root{--bg:#050706;--ink:#d9dcd6;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#050706;--ink:#d9dcd6}}
:root[data-theme="dark"]{--bg:#050706;--ink:#d9dcd6}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
html,body{height:100%;margin:0;background:var(--bg);overflow:hidden}
#c{position:fixed;inset:0;width:100%;height:100%;z-index:1}
#voz{position:fixed;left:0;right:0;bottom:13%;box-sizing:border-box;padding:0 6vw;text-align:center;font:italic clamp(22px,5vw,42px)/1.3 "IM Fell English",Georgia,serif;letter-spacing:.05em;color:#e6e8e1;text-shadow:0 0 18px #000,0 0 3px #000;opacity:0;transition:opacity 1s;pointer-events:none;z-index:5;min-height:1.3em}
#voz.on{opacity:1;animation:tremor 3s infinite}
@keyframes tremor{0%,92%,100%{transform:none}94%{transform:translate(2px,-1px)}96%{transform:translate(-3px,1px)}}
#start{position:fixed;inset:0;z-index:20;display:grid;place-content:center;gap:1.1rem;text-align:center;background:var(--bg);color:var(--ink);font-family:"IM Fell English",Georgia,serif}
#start h1{margin:0;font-weight:400;font-size:clamp(34px,8vw,64px);letter-spacing:.08em}
#start p{margin:0;opacity:.6;font-size:1.05rem}
.btn{font:inherit;font-size:1.1rem;color:var(--ink);background:none;border:1px solid #d9dcd655;padding:.7em 1.8em;cursor:pointer;letter-spacing:.08em;justify-self:center}
.btn:hover{background:#d9dcd614}
.btn:focus-visible,#again:focus-visible{outline:2px solid #fff;outline-offset:3px}
#flash{position:fixed;inset:0;background:#fff;opacity:0;pointer-events:none;z-index:15}
.shake #c{animation:shk .12s steps(2) infinite}
@keyframes shk{0%{transform:translate(-9px,3px);filter:invert(1)}100%{transform:translate(8px,-4px);filter:none}}

#room{position:fixed;inset:0;z-index:10;display:none;overflow:hidden;background:#ffe3ef}
#room.on{display:block}
#scene{position:absolute;inset:0;filter:saturate(1.15) contrast(.95) blur(.4px)}
.wall{position:absolute;left:0;right:0;top:0;height:60%;background:radial-gradient(circle,#fff9 0 3px,transparent 4px) 0 0/34px 34px,repeating-linear-gradient(90deg,#ffd0e5 0 28px,#fdeaf3 28px 56px);box-shadow:inset 0 -14px 0 #fff}
.floor{position:absolute;left:-60%;right:-60%;top:60%;height:140%;background:conic-gradient(#9fd0ff 25%,#fff0f7 0 50%,#9fd0ff 0 75%,#fff0f7 0) 0 0/90px 90px;transform-origin:50% 0;transform:perspective(380px) rotateX(62deg);animation:flr 60s linear infinite}
@keyframes flr{to{background-position:0 900px}}
.win{position:absolute;left:11%;top:11%;width:clamp(110px,26vw,300px);aspect-ratio:3/4;box-sizing:border-box;border:10px solid #fff;border-radius:50% 50% 6px 6px/28% 28% 6px 6px;background:linear-gradient(#7ec8ff,#d9f0ff 60%,#ffe6f2);overflow:hidden;box-shadow:0 0 40px #fff9,0 0 0 4px #ffc6df}
.win::before{content:"";position:absolute;inset:0;background:radial-gradient(ellipse 40% 12% at 30% 30%,#fff 60%,transparent 62%),radial-gradient(ellipse 45% 14% at 75% 55%,#fff 60%,transparent 62%),radial-gradient(ellipse 35% 10% at 40% 78%,#fff 60%,transparent 62%);background-size:400px 100%;animation:cld 30s linear infinite}
@keyframes cld{to{background-position:-400px 0}}
.win::after{content:"";position:absolute;inset:0;background:linear-gradient(#fff,#fff) center/6px 100% no-repeat,linear-gradient(#fff,#fff) center/100% 6px no-repeat}
.door{position:absolute;right:10%;top:15%;width:clamp(90px,18vw,200px);height:45%;box-sizing:border-box;background:linear-gradient(90deg,#fff,#fff6bf);border:8px solid #fff;border-bottom:0;border-radius:40% 40% 0 0/14% 14% 0 0;box-shadow:0 0 60px 20px #fff8c9aa}
.door i{position:absolute;left:50%;bottom:0;width:30%;height:58%;transform:translateX(-50%);background:radial-gradient(circle at 50% 13%,#000 0 15%,transparent 16%),linear-gradient(#000,#000) 50% 100%/44% 76% no-repeat;opacity:0;animation:app 2s 7s forwards}
@keyframes app{to{opacity:.92}}
.eye{position:absolute;left:50%;top:7%;width:clamp(70px,14vw,150px);aspect-ratio:2/1;border-radius:50%;background:radial-gradient(circle,#0b0b12 0 14%,#6d9dff 16% 30%,#fff 32%);box-shadow:0 0 30px #ffb7d5,inset 0 0 12px #ffc6e3;animation:fl 6s ease-in-out infinite,blk 7s infinite}
@keyframes fl{0%,100%{transform:translate(-50%,0)}50%{transform:translate(-50%,-14px)}}
@keyframes blk{0%,93%,100%{scale:1}96%{scale:1 .06}}
.orb{position:absolute;left:var(--x);bottom:-10%;width:var(--s);height:var(--s);border-radius:50%;background:radial-gradient(circle at 30% 30%,#fff,#ffc6e3aa 60%,#bfe3ff55);animation:rise var(--d) linear infinite;animation-delay:var(--dl)}
@keyframes rise{to{transform:translateY(-120vh)}}
.vhs{position:absolute;inset:0;pointer-events:none;background:repeating-linear-gradient(0deg,rgba(0,0,0,.06) 0 1px,transparent 1px 3px),radial-gradient(ellipse at center,transparent 55%,rgba(255,150,200,.4))}
.vhs::after{content:"";position:absolute;inset:-50%;opacity:.16;mix-blend-mode:soft-light;background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence baseFrequency='.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='160' height='160' filter='url(%23n)'/%3E%3C/svg%3E");animation:grn .4s steps(3) infinite}
@keyframes grn{0%{transform:translate(0,0)}33%{transform:translate(-30px,20px)}66%{transform:translate(25px,-35px)}}
#cap{position:absolute;left:0;right:0;bottom:19%;text-align:center;font:clamp(28px,7vw,60px)/1 "VT323",monospace;color:#fff;text-shadow:0 0 12px #ff8cc6,2px 0 #ff7ab8aa,-2px 0 #7ab8ffaa;pointer-events:none}
#again{position:absolute;left:50%;bottom:5%;transform:translateX(-50%);display:none;font:24px "VT323",monospace;color:#7a3d62;background:#fff;border:0;border-radius:99px;padding:.3em 1.4em;cursor:pointer;box-shadow:0 0 20px #fff}
#again.on{display:block}
@media (prefers-reduced-motion:reduce){.shake #c,.eye,.orb,.win::before,.floor,.vhs::after,#voz.on{animation:none}.eye{transform:translate(-50%,0)}}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="voz" aria-live="polite"></div>
<div id="flash"></div>

<div id="room">
  <div id="scene">
    <div class="wall"></div><div class="floor"></div>
    <div class="win"></div>
    <div class="door"><i></i></div>
    <div class="eye"></div>
    <b class="orb" style="--x:18%;--s:34px;--d:13s;--dl:-2s"></b>
    <b class="orb" style="--x:42%;--s:22px;--d:10s;--dl:-6s"></b>
    <b class="orb" style="--x:63%;--s:46px;--d:16s;--dl:-9s"></b>
    <b class="orb" style="--x:80%;--s:26px;--d:12s;--dl:-4s"></b>
    <b class="orb" style="--x:30%;--s:18px;--d:9s;--dl:-1s"></b>
  </div>
  <div class="vhs"></div>
  <div id="cap" aria-live="polite"></div>
  <button id="again">assistir de novo</button>
</div>

<div id="start">
  <h1>A floresta</h1>
  <p>Use fones de ouvido. O som faz parte.</p>
  <button id="go" class="btn">Entrar</button>
</div>

<script>
const $=s=>document.querySelector(s);
const cv=$('#c'),ctx=cv.getContext('2d'),RM=matchMedia('(prefers-reduced-motion:reduce)').matches;
let W,H;
function resize(){const d=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;cv.width=W*d;cv.height=H*d;ctx.setTransform(d,0,0,d,0,0)}
addEventListener('resize',resize);resize();

/* ---------- floresta ---------- */
function mk(d){const side=Math.random()<.5?-1:1;return{x:side*(.55+Math.random()*3.2),d,w:.1+Math.random()*.1,h:3+Math.random()*2,br:Math.random()}}
const trees=[];for(let i=0;i<70;i++)trees.push(mk(.4+i*.17));
const sh={a:0,d:3,on:false};
let speed=0,target=0,running=false,t0=0,last=0,lid=0;

function drawShadow(t){
  if(sh.a<=0)return;
  const s=1/sh.d,U=H*.5*s,gx=W/2,gy=H*.5+U*.6,fl=(!RM&&Math.random()<.07)?.25:1;
  let g=ctx.createRadialGradient(gx,gy-U,0,gx,gy-U,U*2.2);
  g.addColorStop(0,`rgba(150,175,165,${.14*sh.a})`);g.addColorStop(1,'rgba(150,175,165,0)');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
  ctx.save();ctx.globalAlpha=sh.a*fl;ctx.fillStyle='#000';ctx.strokeStyle='#000';ctx.shadowColor='#000';ctx.shadowBlur=U*.2;
  ctx.beginPath();ctx.moveTo(gx-.26*U,gy-1.45*U);ctx.quadraticCurveTo(gx-.42*U,gy-.4*U,gx-.3*U,gy);ctx.lineTo(gx+.3*U,gy);ctx.quadraticCurveTo(gx+.42*U,gy-.4*U,gx+.26*U,gy-1.45*U);ctx.fill();
  ctx.beginPath();ctx.ellipse(gx,gy-1.72*U,.2*U,.27*U,0,0,7);ctx.fill();
  ctx.lineWidth=.06*U;ctx.lineCap='round';
  for(const k of[-1,1]){ctx.beginPath();ctx.moveTo(gx+k*.25*U,gy-1.4*U);ctx.quadraticCurveTo(gx+k*.55*U,gy-.7*U,gx+k*.44*U,gy+.05*U);ctx.stroke()}
  const ea=Math.max(0,Math.min(1,(sh.a-.5)*2)),bl=(t%5)<.14?.1:1;
  ctx.globalAlpha=ea*fl;ctx.fillStyle='#f6f6ee';ctx.shadowColor='#fff';ctx.shadowBlur=U*.25;
  for(const k of[-1,1]){ctx.beginPath();ctx.ellipse(gx+k*.085*U,gy-1.74*U,.04*U,.022*U*bl,0,0,7);ctx.fill()}
  ctx.restore();
}

function draw(t){
  const hz=H*.5,bob=Math.sin(t*5.5)*speed*H*.0035,sway=Math.sin(t*1.7)*.04*speed,top=hz+bob;
  let g=ctx.createLinearGradient(0,0,0,top);g.addColorStop(0,'#020304');g.addColorStop(1,'#1b2825');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,top+1);
  const mx=W*.78,my=H*.16,mr=Math.min(W,H)*.05;
  g=ctx.createRadialGradient(mx,my,mr*.6,mx,my,mr*5);g.addColorStop(0,'rgba(190,210,200,.28)');g.addColorStop(1,'rgba(190,210,200,0)');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,top);
  ctx.fillStyle='#cfd8cf';ctx.beginPath();ctx.arc(mx,my,mr,0,7);ctx.fill();
  g=ctx.createLinearGradient(0,top,0,H);g.addColorStop(0,'#1d2a27');g.addColorStop(1,'#040605');
  ctx.fillStyle=g;ctx.fillRect(0,top,W,H-top);
  ctx.fillStyle='rgba(150,160,148,.09)';ctx.beginPath();ctx.moveTo(W/2-3,top);ctx.lineTo(W/2+3,top);ctx.lineTo(W*.8,H);ctx.lineTo(W*.2,H);ctx.fill();
  trees.sort((a,b)=>b.d-a.d);
  for(const tr of trees){
    const s=1/tr.d,U=H*.5*s,gx=W/2+(tr.x-sway)*U,gy=top+U*.6,w=tr.w*U,h=tr.h*U,f=Math.min(1,tr.d/10);
  if(gx<-w*3||gx>W+w*3)continue;
    const c=`rgb(${(5+f*28)|0},${(8+f*40)|0},${(7+f*37)|0})`;
    ctx.fillStyle=c;ctx.strokeStyle=c;
  ctx.beginPath();ctx.moveTo(gx-w/2,gy);ctx.lineTo(gx-w*.3,gy-h);ctx.lineTo(gx+w*.3,gy-h);ctx.lineTo(gx+w/2,gy);ctx.fill();
    ctx.lineWidth=Math.max(1,w*.22);
    for(let k=0;k<3;k++){const y=gy-h*(.45+k*.17),dir=((k+tr.br*5)|0)%2?1:-1,L=U*(.7+tr.br*.6);ctx.beginPath();ctx.moveTo(gx,y);ctx.lineTo(gx+dir*L,y-L*.5);ctx.stroke()}
  }
  g=ctx.createLinearGradient(0,top-H*.18,0,top+H*.22);g.addColorStop(0,'rgba(60,85,78,0)');g.addColorStop(.5,'rgba(60,85,78,.26)');g.addColorStop(1,'rgba(60,85,78,0)');
  ctx.fillStyle=g;ctx.fillRect(0,top-H*.18,W,H*.4);
drawShadow(t);
  g=ctx.createRadialGradient(W/2,H/2,Math.min(W,H)*.25,W/2,H/2,Math.max(W,H)*.75);g.addColorStop(0,'rgba(0,0,0,0)');g.addColorStop(1,'rgba(0,0,0,.88)');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
  if(t<2){ctx.fillStyle=`rgba(0,0,0,${1-t/2})`;ctx.fillRect(0,0,W,H)}
}
function go(){
  const id=++lid;
  const f=now=>{
    if(!running||id!==lid)return;
const t=(now-t0)/1000,dt=Math.min(.05,(now-last)/1000);last=now;
    speed+=(target-speed)*Math.min(1,dt*1.5);
   for(const tr of trees){tr.d-=speed*dt;if(tr.d<.3)Object.assign(tr,mk(12+Math.random()*2))}
    if(sh.on){sh.a=Math.min(1,sh.a+dt*.4);sh.d=Math.max(2.2,sh.d-dt*.05)}
    draw(t);requestAnimationFrame(f);
  };
  requestAnimationFrame(f);
}
/* ---------- som ---------- */
let ac,master,pad,hbI,mI;
function audioInit(){
  try{
    ac=new(window.AudioContext||window.webkitAudioContext)();ac.resume();
    master=ac.createGain();master.gain.value=.5;master.connect(ac.destination);
    pad=[55,55.7,82.4].map(f=>{
      const o=ac.createOscillator(),g=ac.createGain(),lp=ac.createBiquadFilter();
      o.type='sawtooth';o.frequency.value=f;lp.type='lowpass';lp.frequency.value=160;
      g.gain.value=0;g.gain.linearRampToValueAtTime(.06,ac.currentTime+4);
      o.connect(lp);lp.connect(g);g.connect(master);o.start();return{o,g};
    });
  }catch(e){ac=null}
}
function thump(f,v,when){
  if(!ac)return;const n=ac.currentTime+when,o=ac.createOscillator(),g=ac.createGain();
  o.frequency.setValueAtTime(f,n);o.frequency.exponentialRampToValueAtTime(34,n+.18);
  g.gain.setValueAtTime(v,n);g.gain.exponentialRampToValueAtTime(.001,n+.25);
  o.connect(g);g.connect(master);o.start(n);o.stop(n+.3);
}
function beat(){clearInterval(hbI);const b=()=>{thump(62,.7,0);thump(55,.5,.22)};b();hbI=setInterval(b,1100)}
function stinger(){
  if(!ac)return;const n=ac.currentTime,len=Math.floor(ac.sampleRate*.4),buf=ac.createBuffer(1,len,ac.sampleRate),d=buf.getChannelData(0);
  for(let i=0;i<len;i++)d[i]=(Math.random()*2-1)*(1-i/len);
  const s=ac.createBufferSource(),g=ac.createGain();s.buffer=buf;g.gain.value=.8;s.connect(g);g.connect(master);s.start(n);
  const o=ac.createOscillator(),g2=ac.createGain();o.type='square';o.frequency.setValueAtTime(1800,n);o.frequency.exponentialRampToValueAtTime(300,n+.3);
  g2.gain.setValueAtTime(.15,n);g2.gain.exponentialRampToValueAtTime(.001,n+.35);o.connect(g2);g2.connect(master);o.start(n);o.stop(n+.4);
  if(pad)pad.forEach(p=>p.g.gain.setTargetAtTime(0,n,.05));
}
const N=[659.25,783.99,987.77,783.99,880,1046.5,880,783.99,587.33,659.25,739.99,659.25];
function music(){
  let i=0;
  const play=()=>{
  if(!ac)return;const n=ac.currentTime,f=N[i%N.length]*(i%7===6?.97:1);i++;
  [f,f*2].forEach((fr,k)=>{
    const o=ac.createOscillator(),g=ac.createGain();o.type='sine';o.frequency.value=fr;
  g.gain.setValueAtTime(k?.03:.12,n);g.gain.exponentialRampToValueAtTime(.001,n+1.6);
  o.connect(g);g.connect(master);o.start(n);o.stop(n+1.7);
    });
  };
  play();mI=setInterval(play,620);
}
/* --------- roteiro ---------- */
const T=[],at=(ms,f)=>T.push(setTimeout(f,ms));
let ty;
function say(s){
  const v=$('#voz');clearInterval(ty);v.textContent='';v.classList.add('on');let i=0;
  ty=setInterval(()=>{v.textContent=s.slice(0,++i);if(i>=s.length)clearInterval(ty)},95);
}
function reset(){
  T.forEach(clearTimeout);T.length=0;clearInterval(hbI);clearInterval(mI);clearInterval(ty);
  try{ac&&ac.close()}catch(e){}
  ac=null;pad=null;running=false;sh.a=0;sh.on=false;sh.d=3;speed=0;
  trees.forEach((t,i)=>Object.assign(t,mk(.4+i*.17)));
  $('#room').classList.remove('on');$('#voz').classList.remove('on');$('#voz').textContent='';
  $('#cap').textContent='';$('#again').classList.remove('on');
}
function cut(){
  sh.on=false;sh.a=0;clearInterval(hbI);clearInterval(ty);$('#voz').classList.remove('on');
  stinger();
  const f=$('#flash');f.style.transition='none';f.style.opacity=1;
  if(!RM)document.body.classList.add('shake');
  at(220,()=>{
    running=false;document.body.classList.remove('shake');
    $('#room').classList.add('on');
    f.style.transition='opacity 2.4s ease-out';f.style.opacity=0;
    music();
  });
  at(3200,()=>$('#cap').textContent='aqui é seguro');
  at(9500,()=>$('#cap').textContent='…não é?');
  at(13000,()=>$('#again').classList.add('on'));
}
function start(){
  reset();$('#start').style.display='none';audioInit();
  running=true;t0=last=performance.now();target=1.6;go();
  at(7000,()=>target=0);
  at(9500,()=>{sh.on=true;beat()});
 at(11500,()=>say('Eu estou te observando.'));
  at(15000,()=>say('Desde que você chegou.'));
  at(18500,cut);
}
$('#go').onclick=start;
$('#again').onclick=start;
</script>
</body>
</html>
