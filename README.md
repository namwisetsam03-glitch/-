# -<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ช่อดอกไม้ให้อิงโกะ</title>
<meta name="claude:search" content="หน้าเว็บอนิเมชันกล่องของขวัญสีชมพูฟ้า แตะกล่องเพื่อเปิด แล้วมีช่อดอกไม้ชมพูและฟ้าอ่อนถูกจัดให้ดูทีละดอก ห่อด้วยกระดาษ ผูกโบว์ มีการ์ดเล็กห้อยอยู่ แตะการ์ดเพื่อเปิดอ่านคำอวยพรถึงอิงโกะ คล้ายการ์ดอวยพรดิจิทัล">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Mali:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg1:#ffe9f2;--bg2:#dff1fc;--ink:#a2506f;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg1:#2c2040;--bg2:#1c2c45;--ink:#f4d9e6}}
:root[data-theme="dark"]{--bg1:#2c2040;--bg2:#1c2c45;--ink:#f4d9e6}
html{height:100%;scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;height:100%;background:linear-gradient(160deg,var(--bg1),var(--bg2));color:var(--ink);font-family:'Mali','Thonburi','Sarabun',sans-serif;overflow:hidden}
main{height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px}
#stage{width:min(94vw,430px);max-height:78%;height:auto;overflow:visible}
#hint{margin:0;font-size:17px;text-align:center;min-height:28px;padding:0 16px;transition:opacity .4s}
#again{background:none;border:0;color:var(--ink);font:inherit;font-size:14px;text-decoration:underline;opacity:0;pointer-events:none;transition:opacity .5s;cursor:pointer}
#again.on{opacity:.8;pointer-events:auto}
#box{cursor:pointer;outline:none}
#box:focus-visible .bw{filter:drop-shadow(0 0 6px #fff)}
.bw,.lid,.pp,.in,.fl,.lf,.tgw{transform-box:fill-box}
.bw{transform-origin:50% 100%}
#box:not(.open) .bw{animation:wig 2.6s ease-in-out infinite}
.away .bw{animation:away .6s ease-in forwards}
.lid{transform-origin:50% 100%}
.open .lid{animation:lid 1.1s cubic-bezier(.5,0,.8,.4) forwards}
.ht{font-size:20px;fill:#f48fb8;opacity:0;text-anchor:middle}
.open .ht{animation:rise 1.4s ease-out var(--h) forwards}
.stem{fill:none;stroke:#7fbf93;stroke-width:4;stroke-linecap:round;stroke-dasharray:1;stroke-dashoffset:1}
.stem.th{stroke-width:2;stroke:#9ad0a8}
.go .stem{animation:grow .55s ease-out var(--d) forwards}
.fl,.lf,.in,.pp{opacity:0;transform-origin:center}
.go .fl{animation:pop .7s cubic-bezier(.34,1.3,.5,1) calc(var(--d) + .25s) forwards}
.lf{transform-origin:50% 100%}
.go .lf{animation:pop2 .5s ease-out var(--d) forwards}
.pp{transform-origin:50% 100%}
.go .pp{animation:wrap .9s cubic-bezier(.3,1.2,.5,1) 4.2s forwards}
.go .in{animation:pop2 .6s cubic-bezier(.34,1.5,.5,1) var(--d) forwards}
.tgw{opacity:0;pointer-events:none;transform-origin:50% 0;outline:none}
.go .tgw{animation:drop .8s cubic-bezier(.3,1.4,.5,1) 5.8s forwards,sway 3s ease-in-out 6.7s infinite}
.ready .tgw{pointer-events:auto;cursor:pointer}
.tgw:focus-visible rect{stroke:#fff;stroke-width:3}
@keyframes wig{0%,100%{transform:rotate(-2deg)}50%{transform:rotate(2deg)}}
@keyframes lid{to{transform:translate(-50px,-130px) rotate(-28deg);opacity:0}}
@keyframes away{to{transform:translateY(50px) scale(.7);opacity:0}}
@keyframes rise{0%{opacity:0;transform:translate(0,0)}20%{opacity:1}100%{opacity:0;transform:translate(var(--tx),-170px)}}
@keyframes grow{to{stroke-dashoffset:0}}
@keyframes pop{from{transform:translateY(-130px) rotate(-50deg) scale(.4);opacity:0}50%{opacity:1}to{transform:none;opacity:1}}
@keyframes pop2{from{transform:scale(.3);opacity:0}to{transform:none;opacity:1}}
@keyframes wrap{from{transform:translateY(80px) scale(.5,.2);opacity:0}to{transform:none;opacity:1}}
@keyframes drop{from{transform:translateY(-70px);opacity:0}to{transform:none;opacity:1}}
@keyframes sway{0%,100%{transform:rotate(-7deg)}50%{transform:rotate(7deg)}}

#ov{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(255,236,244,.6);backdrop-filter:blur(6px);-webkit-backdrop-filter:blur(6px);animation:fade .4s}
#ov[hidden]{display:none}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) #ov{background:rgba(20,14,34,.65)}}
:root[data-theme="dark"] #ov{background:rgba(20,14,34,.65)}
@keyframes fade{from{opacity:0}}
.card{position:relative;width:min(80vw,310px);height:min(410px,68%);perspective:1400px;animation:cin .7s cubic-bezier(.3,1.4,.5,1)}
@keyframes cin{from{transform:scale(.3) rotate(-8deg);opacity:0}}
.msg{position:absolute;inset:0;box-sizing:border-box;padding:26px 20px;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:14px;text-align:center;background:#fffafc;border:2px solid #f6c1d6;border-radius:16px;box-shadow:0 14px 40px rgba(200,90,140,.3);color:#7a3a58;line-height:1.7;font-size:17px}
.msg p{margin:0;opacity:0}
.msg .big{font-size:26px;font-weight:600;color:#ee7fae}
.open .msg p{animation:lnup .8s ease-out calc(1.2s + var(--i) * .7s) forwards}
@keyframes lnup{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}
.cover{position:absolute;inset:0;transform-origin:left center;transform-style:preserve-3d;cursor:pointer;transition:transform 1.2s cubic-bezier(.6,0,.2,1),opacity .4s 1s;outline:none}
.cover>div{position:absolute;inset:0;backface-visibility:hidden;-webkit-backface-visibility:hidden;border-radius:16px}
.cf{background:linear-gradient(145deg,#f9b9d3,#a9d6f5);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;color:#fff;font-size:30px;font-weight:600;text-shadow:0 2px 8px rgba(160,60,110,.35);box-shadow:0 14px 40px rgba(200,90,140,.3)}
.cf small{font-size:15px;font-weight:400}
.cb{background:#d9eefb;transform:rotateY(180deg)}
.open .cover{transform:rotateY(-172deg);opacity:0;pointer-events:none}
#x{position:absolute;top:-14px;right:-14px;width:36px;height:36px;border-radius:50%;border:0;background:#fff;color:#ee7fae;font-size:20px;box-shadow:0 4px 12px rgba(0,0,0,.2);cursor:pointer;z-index:3}
@media (prefers-reduced-motion:reduce){*{animation-iteration-count:1!important}#box:not(.open) .bw{animation:none}}
</style>
</head>
<body>
<main>
<svg id="stage" viewBox="0 0 360 540" aria-label="กล่องของขวัญ">
  <g id="box" role="button" tabindex="0" aria-label="เปิดกล่องของขวัญ">
    <ellipse cx="180" cy="446" rx="110" ry="12" fill="#000" opacity=".08"/>
    <g class="bw">
      <rect x="100" y="310" width="160" height="130" rx="8" fill="#f9b5cf"/>
      <rect x="100" y="310" width="160" height="14" fill="#f39ec0" opacity=".6"/>
      <rect x="168" y="310" width="24" height="130" fill="#a9d6f5"/>
      <g class="lid">
        <rect x="88" y="272" width="184" height="44" rx="8" fill="#f48fb8"/>
        <rect x="168" y="272" width="24" height="44" fill="#8cc8ee"/>
        <ellipse cx="152" cy="260" rx="27" ry="15" fill="#8cc8ee" transform="rotate(-25 152 260)"/>
        <ellipse cx="208" cy="260" rx="27" ry="15" fill="#8cc8ee" transform="rotate(25 208 260)"/>
        <circle cx="180" cy="266" r="9" fill="#6fb7e6"/>
      </g>
    </g>
    <text class="ht" x="140" y="300" style="--h:.2s;--tx:-30px">♥</text>
    <text class="ht" x="165" y="300" style="--h:.4s;--tx:-10px">♥</text>
    <text class="ht" x="190" y="300" style="--h:.3s;--tx:15px">♥</text>
    <text class="ht" x="215" y="300" style="--h:.55s;--tx:35px">♥</text>
  </g>
  <g id="bq"></g>
</svg>
<p id="hint">แตะกล่องของขวัญเพื่อเปิด</p>
<button id="again" type="button">ดูอีกครั้ง</button>
</main>

<div id="ov" hidden>
  <div class="card" id="card">
    <button id="x" type="button" aria-label="ปิดการ์ด">×</button>
    <div class="msg">
      <p class="big" style="--i:0">เรารักอิงโกะ</p>
      <p style="--i:1">ขอให้อิงโกะสุขภาพแข็งแรง มีความสุขมากๆ</p>
      <p style="--i:2">รันดีใจที่ได้เป็นเพื่อนอิงโกะนะ รักมากๆ</p>
      <p style="--i:3">เราขอให้อิงโกะมีแต่ความสุข อะไรเจ๋งๆเราให้เธอหมดเลยยย</p>
      <p class="big" style="--i:4">รักอิงโกะนะ ♥</p>
    </div>
    <div class="cover" id="cover" role="button" tabindex="0" aria-label="เปิดการ์ด">
      <div class="cf">ถึงอิงโกะ<small>แตะเพื่อเปิดการ์ด</small></div>
      <div class="cb"></div>
    </div>
  </div>
</div>

<script>
var P=['#f7a6c7','#fbd0e1','#ffd966'],B=['#8fc9f0','#cde9fa','#fff1a8'];
var F=[[180,118,46,P],[108,172,40,B],[252,172,40,B],[180,182,34,B],[146,236,40,P],[214,240,38,B],[70,240,28,P],[290,240,28,P]];
var BB=[[50,176],[312,172],[126,96],[236,92]];
var LV=[[118,304,-48],[242,304,48],[92,292,-70],[268,292,70]];
function stem(x,y,d,thin){return '<path class="stem'+(thin?' th':'')+'" pathLength="1" style="--d:'+d+'s" d="M180 430 Q'+((180+x)/2)+' '+((430+y)/2+30)+' '+x+' '+y+'"/>'}
function flower(x,y,r,c,d){
  var s='',k;
  for(k=0;k<8;k++)s+='<ellipse cx="'+x+'" cy="'+(y-r*.58)+'" rx="'+r*.3+'" ry="'+r*.45+'" fill="'+c[0]+'" transform="rotate('+k*45+' '+x+' '+y+')"/>';
  for(k=0;k<8;k++)s+='<ellipse cx="'+x+'" cy="'+(y-r*.36)+'" rx="'+r*.18+'" ry="'+r*.28+'" fill="'+c[1]+'" transform="rotate('+(k*45+22.5)+' '+x+' '+y+')"/>';
  s+='<circle cx="'+x+'" cy="'+y+'" r="'+r*.22+'" fill="'+c[2]+'"/>';
  return '<g class="fl" style="--d:'+d+'s">'+s+'</g>';
}
function build(){
  var h='',i;
  F.forEach(function(f,i){h+=stem(f[0],f[1]+f[2]*.3,(.3+i*.38).toFixed(2))});
  BB.forEach(function(b,j){h+=stem(b[0],b[1],(3+j*.15).toFixed(2),1)});
  LV.forEach(function(l,j){h+='<ellipse class="lf" style="--d:'+(3.4+j*.1)+'s" cx="'+l[0]+'" cy="'+l[1]+'" rx="12" ry="32" fill="#86c79c" transform="rotate('+l[2]+' '+l[0]+' '+l[1]+')"/>'});
  F.forEach(function(f,i){h+=flower(f[0],f[1],f[2],f[3],(.3+i*.38).toFixed(2))});
  BB.forEach(function(b,j){
    var g='';[[0,0],[-8,6],[8,6],[0,-9],[-5,-3],[6,-4]].forEach(function(o){g+='<circle cx="'+(b[0]+o[0])+'" cy="'+(b[1]+o[1])+'" r="5" fill="#fff" stroke="#f3dbe6"/>'});
    h+='<g class="fl" style="--d:'+(3+j*.15).toFixed(2)+'s">'+g+'</g>';
  });
  h+='<g class="pp"><path d="M180 480 L90 318 Q180 294 270 318 Z" fill="#fdeef4" stroke="#f6bfd4" stroke-width="2"/>'
   +'<path d="M180 480 L135 336 L225 336 Z" fill="#fbd3e3" opacity=".6"/>'
   +'<path d="M90 318 Q180 294 270 318 L238 348 Q180 324 122 348 Z" fill="#bfe3f8"/></g>';
  h+='<path class="in" style="--d:5s" d="M139 388 Q180 400 221 388 L216 404 Q180 416 144 404 Z" fill="#8cc8ee"/>';
  h+='<g class="in" style="--d:5.2s"><ellipse cx="156" cy="394" rx="22" ry="12" fill="#8cc8ee" transform="rotate(-20 156 394)"/><ellipse cx="204" cy="394" rx="22" ry="12" fill="#8cc8ee" transform="rotate(20 204 394)"/><path d="M176 400 L162 436 L176 428Z M184 400 L198 436 L184 428Z" fill="#6fb7e6"/><circle cx="180" cy="397" r="8" fill="#6fb7e6"/></g>';
  h+='<g transform="translate(226 400) rotate(6)"><g class="tgw" id="tag" role="button" tabindex="0" aria-label="เปิดการ์ด">'
   +'<rect x="-42" y="0" width="84" height="76" fill="transparent"/>'
   +'<path d="M0 0 L0 16" stroke="#8cc8ee" stroke-width="2"/>'
   +'<rect x="-30" y="16" width="60" height="44" rx="5" fill="#fff" stroke="#f3a9c6" stroke-width="2"/>'
   +'<rect x="-30" y="16" width="60" height="9" rx="4" fill="#bfe3f8"/>'
   +'<text x="0" y="52" text-anchor="middle" font-size="20" fill="#f48fb8">♥</text></g></g>';
  document.getElementById('bq').innerHTML=h;
}
build();
var box=document.getElementById('box'),bq=document.getElementById('bq'),hint=document.getElementById('hint'),
    ov=document.getElementById('ov'),card=document.getElementById('card'),again=document.getElementById('again'),started=false;
function say(t){hint.style.opacity=0;setTimeout(function(){hint.textContent=t;hint.style.opacity=1},300)}
function start(){
  if(started)return;started=true;
  box.classList.add('open');say('');
  setTimeout(function(){box.classList.add('away')},1100);
  setTimeout(function(){bq.classList.add('go');say('กำลังจัดช่อดอกไม้ให้…')},1500);
  setTimeout(function(){bq.classList.add('ready');say('แตะการ์ดที่ห้อยอยู่เพื่อเปิดอ่าน');again.classList.add('on')},8200);
}
function act(el,fn){el.addEventListener('click',fn);el.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();fn()}})}
act(box,start);
act(document.getElementById('tag'),function(){card.classList.remove('open');ov.hidden=false;
  var c=card.cloneNode(true);card.replaceWith(c);card=c;wire()});
function wire(){
  act(card.querySelector('#cover'),function(){card.classList.add('open')});
  card.querySelector('#x').addEventListener('click',function(){ov.hidden=true});
}
wire();
again.addEventListener('click',function(){location.reload()});
</script>
</body>
</html>

