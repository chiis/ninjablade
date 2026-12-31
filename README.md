<!DOCTYPE html><html lang="pt-BR"><head><meta charset="utf-8"><title>Ninja Blade: A Espada Faminta</title>
<meta name="claude:search" content="Jogo de ação e plataforma pixelado estilo NES, inspirado em Ninja Gaiden. Um ninja tem uma espada faminta que precisa de energia dos inimigos para não drenar a vida dele. Combos, pulo duplo, escalada de parede e chefe final. Jogado no teclado.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>:root{--bg:#e9e9ee;--fg:#16161c;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0d0d12;--fg:#e8e8ee}}
:root[data-theme=dark]{--bg:#0d0d12;--fg:#e8e8ee}
body{margin:0;padding:12px;background:var(--bg);color:var(--fg);font:13px/1.6 monospace;display:flex;flex-direction:column;align-items:center}
canvas{width:min(100%,768px);image-rendering:pixelated;background:#000}p{text-align:center;max-width:760px}</style></head><body>
<canvas id="c" width="256" height="224"></canvas>
<p>← → mover · <b>A</b> atacar (A A A = combo) · <b>S</b> pular (segure = mais alto, de novo no ar = pulo duplo) · contra a parede: <b>S</b> repetido para escalar · <b>Enter</b> start</p>
<script>
const W=3000,G=192,C=document.getElementById('c'),X=C.getContext('2d'),K={},P={};
onkeydown=e=>{if(!K[e.code])P[e.code]=1;K[e.code]=1;if(/Arrow|Space/.test(e.code))e.preventDefault()};onkeyup=e=>K[e.code]=0;
const R=(c,x,y,w,h)=>{X.fillStyle=c;X.fillRect(x|0,y|0,w,h)};
const S=[[0,G,W,32],[250,156,50,8],[340,122,50,8],[560,120,16,72],[620,84,60,8],[800,132,16,60],[880,100,60,8],[1100,76,16,116],[1190,76,16,116],[1300,120,70,8],[1520,128,16,64],[1600,92,16,100],[1700,92,60,8],[1900,110,16,82],[1990,70,70,8],[2200,100,16,92],[2300,130,60,8],[2450,96,16,96]].map(a=>({x:a[0],y:a[1],w:a[2],h:a[3]}));
const ov=(a,b)=>a.x<b.x+b.w&&a.x+a.w>b.x&&a.y<b.y+b.h&&a.y+a.h>b.y;
function mv(o){o.wd=0;o.x+=o.vx;for(const s of S)if(ov(o,s)){if(o.vx>0)o.x=s.x-o.w;else if(o.vx<0)o.x=s.x+s.w;if(s.h>30)o.wd=Math.sign(o.vx)}
o.y+=o.vy;o.g=0;for(const s of S)if(ov(o,s)){if(o.vy>0){o.y=s.y-o.h;o.g=1}else o.y=s.y+s.h;o.vy=0}}
let pl,E,B,bl,wt,cam=0,st=0,t=0;const DU=[12,12,18];
function init(){pl={x:20,y:150,w:12,h:24,vx:0,vy:0,f:1,g:0,j:0,hp:16,en:16,at:0,cb:0,win:0,inv:0,lock:0,kd:0,cl:0,cw:0,hs:new Set(),t:0,rot:0,sc:0};
E=[[200,0],[420,1],[620,0],[740,0],[950,1],[1150,0],[1350,0],[1480,1],[1650,0],[1800,1],[1950,0],[2150,0],[2350,1],[2520,0]].map(([x,k])=>({x,y:20,w:12,h:24,vx:0,vy:0,f:-1,hp:k?2:3,k,hx:x,t:Math.random()*100|0,hu:0,kb:0,dead:0}));
B={x:2930,y:100,w:24,h:40,vx:0,vy:0,f:-1,hp:24,act:0,t:0,hu:0,kb:0,dead:0,boss:1};bl=[];wt=0;cam=0}
function hurt(d,dir){const p=pl;if(p.inv>0)return;p.hp-=d;p.inv=70;p.vy=-2.6;p.kd=dir;p.lock=12;p.at=0;p.cl=0}
function upd(){const p=pl;p.t++;if(p.g)p.j=0;
let d=(K.ArrowRight?1:0)-(K.ArrowLeft?1:0);
if(p.lock>0){p.lock--;p.vx=p.kd*1.6;d=0}else{p.vx=d*(p.g&&p.at>0?.4:1.3);if(d)p.f=d}
if(P.KeyS){if(p.cl){p.vy=-4.6;p.kd=-p.cw;p.f=p.kd;p.lock=9;p.j=1}else if(p.g){p.vy=-4.7;p.j=1}else if(p.j<2){p.vy=-4.3;p.j=2}}
if(!K.KeyS&&p.vy<-1.6)p.vy=-1.6;
if(p.at>0){p.at--;if(!p.at)p.win=16}else if(p.win>0)p.win--;
if(P.KeyA&&p.at<=0){p.cb=(p.win>0&&p.cb<2)?p.cb+1:0;p.at=DU[p.cb];p.win=0;p.hs=new Set();p.en=Math.max(0,p.en-.3)}
if(p.at>0){const k=DU[p.cb]-p.at;if(k>=3&&p.at>=3){const L=[22,22,32][p.cb],hb={x:p.f>0?p.x+p.w-2:p.x+2-L,y:p.y+3,w:L,h:p.cb==2?20:16};
for(const e of [...E,B]){if(e.dead||(e.boss&&!e.act)||p.hs.has(e)||!ov(hb,e))continue;p.hs.add(e);const dm=[1,1,2][p.cb];e.hp-=dm;e.hu=10;e.kb=p.f;p.en=Math.min(16,p.en+1.6*dm);p.sc+=10;
if(e.hp<=0){e.dead=1;p.en=Math.min(16,p.en+(e.boss?16:3));p.sc+=e.boss?2000:100}}
for(const b of bl)if(ov(hb,b)){b.x=-999;p.en=Math.min(16,p.en+.5)}}}
if(p.en>0)p.en=Math.max(0,p.en-1/130);else p.hp-=1/110;
p.vy=Math.min(p.cl?.7:5,p.vy+.25);if(p.inv>0)p.inv--;
mv(p);p.x=Math.max(0,Math.min(W-p.w,p.x));
if(p.x>=W-260)B.act=1;if(B.act)p.x=Math.max(p.x,W-256);
p.cl=!p.g&&p.wd&&p.wd===d&&p.lock<=0;if(p.cl)p.cw=p.wd;
if(p.g)p.rot=0;else if(!p.cl)p.rot+=p.f*.3;
for(const e of E){if(e.dead)continue;e.t++;const dx=p.x-e.x,near=Math.abs(dx)<140&&Math.abs(p.y-e.y)<40;
if(e.hu>0){e.hu--;e.vx=e.hu>5?e.kb*1.4:0}
else if(e.k){e.f=dx>0?1:-1;e.vx=0;if(near&&e.t%100==0)bl.push({x:e.x+6,y:e.y+8,w:6,h:4,vx:e.f*1.7})}
else if(near){e.f=dx>0?1:-1;e.vx=e.f*.7}
else{e.vx=e.f*.4;if(e.wd||Math.abs(e.x-e.hx)>70)e.f=e.x>e.hx?-1:1}
e.vy=Math.min(5,e.vy+.25);mv(e);if(ov(e,p))hurt(2,e.x<p.x?1:-1)}
if(B.act&&!B.dead){B.t++;if(B.hu>0)B.hu--;B.f=p.x>B.x?1:-1;if(B.g)B.vx=B.hu>0?0:B.f*.5;
if(B.g&&B.t%110==0){B.vy=-5.4;B.vx=B.f*1.8}
if(B.t%130==0){bl.push({x:B.x+12,y:B.y+10,w:6,h:4,vx:B.f*1.6},{x:B.x+12,y:B.y+30,w:6,h:4,vx:B.f*1.6})}
B.vy=Math.min(5,B.vy+.25);mv(B);B.x=Math.max(W-248,Math.min(W-B.w,B.x));if(ov(B,p))hurt(3,B.x<p.x?1:-1)}
else if(!B.act){B.vy=Math.min(5,B.vy+.25);mv(B)}
for(const b of bl){b.x+=b.vx;if(ov(b,p)){hurt(2,Math.sign(b.vx));b.x=-999}}
cam=Math.max(0,Math.min(W-256,p.x-110));bl=bl.filter(b=>b.x>cam-20&&b.x<cam+280);
if(p.hp<=0){p.hp=0;st=4}if(B.dead&&++wt>100)st=3}
function ni(x,y,f,o,t,rot,c1,c2,fl){X.save();X.translate(x+6,y+12);X.scale(f,1);if(rot)X.rotate(rot*f);
const b=fl?'#fff':c1,h=fl?'#fff':c2,r=o==1?(t>>3)&1:0;
if(o==2)R(h,-4,4,8,5);else{R(h,-5-r,4,4,8);R(h,1+r,4,4,8)}
R(b,-5,-4,10,9);R(h,-4,-12,9,8);R('#f4b87c',0,-9,5,3);R('#e02020',-4,-11,9,2);R('#e02020',-9,-10+((t>>3)&1),5,1);R(b,3,-2,5,3);X.restore()}
function blade(p){const k=(DU[p.cb]-p.at)/DU[p.cb],L=[20,20,28][p.cb],a=[-1+1.6*k,.9-1.6*k,-2.2+4.4*k][p.cb];
X.save();X.translate(p.x+6+p.f*4,p.y+9);X.scale(p.f,1);X.rotate(a);R(p.en<=0?'#f66':'#bff',0,-1,L,3);R('#fff',0,-1,L,1);R('#d9a520',-2,-3,3,7);X.restore()}
function swordMon(x,y,t){R('#bff',x,y-2,34,4);R('#fff',x,y-2,34,1);R('#bff',x+34,y-1,3,2);R('#400',x+22,y-2,9,2);R('#d9a520',x-3,y-7,4,14);R('#f22',x+4,y-1,2,2);R('#f22',x+9,y-1,2,2);const l=(t>>2)&1;R('#d9a520',x-2+l*3,y+7,2,6);R('#d9a520',x+2-l*3,y+7,2,6)}
function sky(sc){R('#0b1030',0,0,256,224);X.fillStyle='#f0e6b0';X.beginPath();X.arc(200,48,18,0,7);X.fill();const o=(sc*.4)|0,i0=Math.floor(o/40);
for(let i=i0;i<i0+8;i++)R('#161c4a',i*40-o,G-30-((i*37)%5)*10,30,200)}
function hud(){R('#000',0,0,256,30);X.fillStyle='#fff';X.font='bold 8px monospace';X.textAlign='left';X.fillText('NINJA',4,11);X.fillText('ESPADA',4,23);
const hg=pl.en<=0&&(t>>3&1);for(let i=0;i<16;i++){R('#333',44+i*5,5,4,6);R('#333',44+i*5,17,4,6);if(i<Math.ceil(pl.hp))R('#f5a623',44+i*5,5,4,6);if(i<Math.ceil(pl.en))R('#4cf',44+i*5,17,4,6);else if(hg)R('#f22',44+i*5,17,4,6)}
X.fillText('SCORE '+String(pl.sc).padStart(6,'0'),140,11);
if(B.act){X.fillText('BOSS',140,23);for(let i=0;i<24;i++){R('#333',166+i*3,17,2,6);if(i<B.hp)R('#e33',166+i*3,17,2,6)}}}
function play(){t++;sky(cam);X.save();X.translate(-(cam|0),0);
for(const s of S){R('#5b4631',s.x,s.y,s.w,s.h);R('#8b6b45',s.x,s.y,s.w,2);for(let y=s.y+8;y<s.y+s.h;y+=8)R('#3a2a1a',s.x,y,s.w,1)}
for(const e of E)if(!e.dead)ni(e.x,e.y,e.f,e.k?0:1,e.t,0,e.k?'#555':'#a02020',e.k?'#333':'#601010',e.hu>0);
for(const b of bl)R('#ffe',b.x,b.y,b.w,b.h);
if(!B.dead){X.save();X.translate(B.x+12,B.y+20);X.scale(B.f,1);const c=B.hu>0?'#fff':'#7a1020';R(c,-10,-6,20,20);R(c,-8,-20,16,14);R('#ddd',-9,-24,3,5);R('#ddd',6,-24,3,5);R('#ff0',2,-14,4,3);R('#400',-8,14,6,6);R('#400',2,14,6,6);X.restore()}
const p=pl;if(!(p.inv>0&&(p.inv>>2)&1)){ni(p.x,p.y,p.f,p.cl?3:!p.g?2:Math.abs(p.vx)>0?1:0,p.t,!p.g&&!p.cl?p.rot:0,'#1d3dbf','#17237a',0);R(p.en<=0?'#f55':'#bff',p.x+(p.f>0?-2:12),p.y-2,2,14);if(p.at>0)blade(p)}
X.restore();hud()}
function titleScene(){sky(0);R('#3a2a1a',0,G,256,32);R('#8b6b45',0,G,256,2);const c=t%360;let x,y=168,o=1,rot=0,f={x:0,y:168,f:1,cb:0,at:0,en:16};
if(c<90)x=-20+c*1.5;else if(c<160){x=115;o=0;const u=c-90,cb=Math.min(2,(u/24)|0);f.cb=cb;f.at=Math.max(1,DU[cb]-(u-cb*24))}
else if(c<250){const u=c-160;x=115+u*.8;y=168-Math.sin(u/90*Math.PI)*70;rot=u*.35;o=2}else if(c<300){x=187;o=0}else x=187+(c-300)*2;
ni(x,y,1,o,t,rot,'#1d3dbf','#17237a',0);if(f.at>0){f.x=x;f.y=y;blade(f)}
X.textAlign='center';X.fillStyle='#fff';X.font='bold 20px monospace';X.fillText('NINJA BLADE',128,80);X.fillStyle='#4cf';X.font='bold 9px monospace';X.fillText('A ESPADA FAMINTA',128,96);
if((t>>4)&1){X.fillStyle='#fff';X.fillText('PRESS START',128,130)}}
function loading(){sky(t*3);for(let i=0;i<20;i++)R('#3a2a1a',((i*20-t*6)%260+260)%260-4,G,3,32);R('#8b6b45',0,G,256,2);
ni(150,168,1,1,t,0,'#1d3dbf','#17237a',0);swordMon(78+Math.sin(t/5)*6,178,t);for(let i=0;i<4;i++)R('#789',40+((t*5+i*50)%100),150+i*10,14,1);
X.textAlign='center';X.fillStyle='#fff';X.font='bold 10px monospace';X.fillText('LOADING...',128,90);X.fillStyle='#4cf';X.font='8px monospace';X.fillText('a espada quer energia!',128,104);
for(let i=0;i<16;i++){R('#333',48+i*10,114,8,8);if(i<(t/170*16|0))R('#4cf',48+i*10,114,8,8)}}
function step(){t++;if(st==0){if(P.Enter||P.Space||P.KeyA||P.KeyS){st=1;t=0}}else if(st==1){if(t>170){init();st=2}}else if(st==2)upd();else if(P.Enter){init();st=2}}
function draw(){if(st==0)titleScene();else if(st==1)loading();else{sky(cam);const t0=t;t--;play();t=t0;
if(st>2){R('rgba(0,0,0,.6)',0,60,256,90);X.textAlign='center';X.fillStyle='#fff';X.font='bold 14px monospace';X.fillText(st==3?'VITÓRIA!':'GAME OVER',128,95);X.font='8px monospace';X.fillText(st==3?'A espada está saciada.':'A espada devorou você.',128,112);X.fillText('ENTER para recomeçar',128,130)}}}
init();let last=performance.now(),acc=0;
function loop(n){acc+=Math.min(100,n-last);last=n;while(acc>=16.67){step();acc-=16.67;for(const k in P)delete P[k]}draw();requestAnimationFrame(loop)}
requestAnimationFrame(loop);
</script></body></html>
