<!doctype html>
<html lang="my">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#f8d9f2">
<title>Our Little Universe — Koko & Khlay</title>
<style>
*{box-sizing:border-box} :root{--pink:#f26caf;--purple:#7b3b9c;--blue:#78baf1;--text:#5f466b}
body{margin:0;min-height:100vh;font-family:system-ui,"Noto Sans Myanmar",sans-serif;color:var(--text);background:linear-gradient(165deg,#fbe2f5 0%,#f8e9f6 46%,#d9efff 100%);overflow-x:hidden;perspective:1100px}
body:before,body:after{animation:aurora 9s ease-in-out infinite alternate}
@keyframes aurora{from{transform:translate3d(-12px,-8px,0) scale(.92)}to{transform:translate3d(24px,18px,0) scale(1.18)}}

body:before,body:after{content:"";position:fixed;width:220px;height:220px;border-radius:50%;filter:blur(60px);opacity:.35;z-index:-1}body:before{background:#f8a9d7;top:-80px;left:-70px}body:after{background:#8ecbff;right:-90px;bottom:-80px}
.app{width:min(100%,520px);min-height:100vh;margin:auto;padding:22px 20px 34px;display:flex;flex-direction:column;align-items:center;position:relative;transform-style:preserve-3d}
.floaties{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:-1}
.floaties i{position:absolute;display:block;font-style:normal;opacity:.55;filter:drop-shadow(0 7px 7px #d56bb566);animation:float3d 7s ease-in-out infinite}
.floaties i:nth-child(1){left:7%;top:16%;font-size:29px;animation-delay:-1s}
.floaties i:nth-child(2){right:8%;top:27%;font-size:34px;animation-delay:-3s}
.floaties i:nth-child(3){left:11%;bottom:18%;font-size:23px;animation-delay:-4s}
.floaties i:nth-child(4){right:12%;bottom:12%;font-size:27px;animation-delay:-2s}
.floaties i:nth-child(5){left:48%;top:7%;font-size:17px;animation-delay:-5s}
@keyframes float3d{0%,100%{transform:translate3d(0,0,0) rotateY(-18deg) rotateZ(-8deg)}50%{transform:translate3d(8px,-24px,35px) rotateY(22deg) rotateZ(12deg)}}

.top{width:100%;display:flex;justify-content:space-between;align-items:center;font-weight:800;color:#c34c9b;font-size:14px}.logo{background:linear-gradient(145deg,#fffefee8,#fce4f6c9);border:1px solid #fff;border-radius:30px;padding:9px 15px;box-shadow:0 8px 0 #e8b7dc,0 15px 28px #d9a8d855,inset 0 2px 5px #fff;transform:translateZ(24px)}

.progress{width:100%;height:6px;background:#ffffff9c;border-radius:9px;margin:20px 0 8px;overflow:hidden}.bar{height:100%;width:14%;border-radius:9px;background:linear-gradient(90deg,#ef75b6,#8b77df);transition:width .3s}
.stage{width:100%;flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:8px 0 22px;animation:appear .35s ease}
@keyframes appear{from{opacity:0;transform:translateY(10px) rotateX(4deg)}to{opacity:1;transform:none}}
@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
.art{width:min(220px,65vw);height:190px;background:linear-gradient(145deg,#ffffffdf,#f4dafaad);border:1px solid #fff;border-radius:30px;display:grid;place-items:center;box-shadow:0 10px 0 #e6c5ec,0 22px 35px #9c6db344,inset 0 3px 10px #fff;margin:8px auto 18px;overflow:hidden;transform:perspective(700px) rotateX(5deg) rotateY(-5deg);animation:cardHover 5s ease-in-out infinite}
.art svg{filter:drop-shadow(0 12px 7px #885a9a33);transform:translateZ(30px)}
@keyframes cardHover{0%,100%{transform:perspective(700px) rotateX(5deg) rotateY(-5deg) translateY(0)}50%{transform:perspective(700px) rotateX(-2deg) rotateY(5deg) translateY(-7px)}}

.art svg{width:100%;height:100%}
h1{font-size:clamp(25px,7vw,34px);line-height:1.55;margin:6px 0 8px;color:#a33f91}p{font-size:15px;line-height:1.9;margin:4px 0 16px;color:#876d91}
.btn{border:0;border-radius:28px;padding:13px 30px;background:linear-gradient(100deg,#f48ac5,#e95ba9);color:#fff;font:800 16px inherit;font-size:16px;font-weight:800;box-shadow:0 8px 18px #e97bb64f;cursor:pointer;min-width:150px}.btn:active,.choice:active{transform:scale(.98)}
.choices{width:100%;display:grid;gap:11px;margin:10px 0 18px}.choice{width:100%;border:1px solid #fff;border-radius:19px;background:linear-gradient(145deg,#ffffffdf,#f9e8f8c9);box-shadow:0 6px 0 #ead4ee,0 12px 20px #a68db52b,inset 0 2px 4px #fff;padding:13px 15px;display:flex;transition:transform .22s,box-shadow .22s;transform:translateZ(0);align-items:center;gap:13px;text-align:left;color:#67506f;font:inherit;cursor:pointer}.choice img{width:48px;height:48px;object-fit:cover;border-radius:13px}.choice .emoji{width:48px;height:48px;display:grid;place-items:center;border-radius:14px;background:#f8e4f5;font-size:25px}.choice strong{display:block;font-size:15px}.choice small{display:block;color:#a38ca8;font-size:12px;margin-top:3px}.choice:hover{transform:translateY(-4px) rotateX(3deg);box-shadow:0 9px 0 #e8c8eb,0 17px 24px #a68db544}
.choice.selected{outline:2px solid #e96eb4;background:#fff2fa;transform:translateY(-3px) scale(1.015)}
.btn{background-size:180% 180%;animation:buttonGlow 4s ease infinite;box-shadow:0 7px 0 #d95a9e,0 14px 24px #e97bb65c,inset 0 2px 5px #ffffff88;transition:transform .2s,filter .2s}
.btn:hover{filter:saturate(1.15) brightness(1.04);transform:translateY(-3px)}
@keyframes buttonGlow{0%,100%{background-position:0% 50%}50%{background-position:100% 50%}}

.elementrow{display:flex;gap:12px;justify-content:center;margin:16px 0}.element{width:118px;height:130px;border-radius:17px;background:linear-gradient(145deg,#8b389e,#5e267e);color:white;text-align:left;padding:10px;box-shadow:0 10px 20px #723d8740}.element b{display:block;font-size:31px;line-height:1.1}.element strong{display:block;font-size:16px}.element small{font-size:11px;opacity:.85}.finalheart{font-size:42px;letter-spacing:14px;margin:20px 0 4px}.footer{font-size:11px;color:#a78eae;margin-top:auto;padding-top:12px}
.hidden{display:none!important}.back{background:none;border:0;color:#9b77a6;font:inherit;margin-top:13px;cursor:pointer}
</style>
</head>
<body><div class="floaties" aria-hidden="true"><i>💗</i><i>💖</i><i>✨</i><i>💕</i><i>✦</i></div><main class="app">
<div class="top"><span class="logo">💗 Our Little Universe</span><span id="stepLabel">01 / 07</span></div>
<div class="progress"><div class="bar" id="bar"></div></div>
<section class="stage" id="stage"></section>
<div class="footer">Made with love · Koko & Khlay 💞</div>
</main>
<script>
const stage=document.getElementById('stage'),bar=document.getElementById('bar'),stepLabel=document.getElementById('stepLabel');
let step=0,answers=[];
const character=`<svg viewBox="0 0 220 190" xmlns="http://www.w3.org/2000/svg"><ellipse cx="110" cy="169" rx="65" ry="10" fill="#d8b8e7" opacity=".5"/><path d="M61 125Q70 85 110 88Q150 85 159 125L164 159H56Z" fill="#fff"/><path d="M75 115Q110 98 145 115L151 157H69Z" fill="#6daee9"/><circle cx="110" cy="72" r="43" fill="#f5c9bc"/><path d="M67 69Q62 22 109 23Q158 23 153 73L140 54Q113 65 81 53Z" fill="#34334b"/><path d="M82 76q7 10 14 0M124 76q7 10 14 0" fill="none" stroke="#4c3b56" stroke-width="4" stroke-linecap="round"/><path d="M101 91q9 8 18 0" fill="none" stroke="#d66b8c" stroke-width="3" stroke-linecap="round"/><circle cx="85" cy="88" r="7" fill="#ef8ca9" opacity=".6"/><circle cx="135" cy="88" r="7" fill="#ef8ca9" opacity=".6"/><path d="M89 129q21 22 42 0" fill="none" stroke="#f2c9bc" stroke-width="13" stroke-linecap="round"/><path d="M89 130q21 22 42 0" fill="none" stroke="#ef6aa9" stroke-width="8" stroke-linecap="round"/><path d="M72 40q38-27 76 0" fill="none" stroke="#fff" stroke-width="5" opacity=".8"/></svg>`;
const cool=`<svg viewBox="0 0 220 190" xmlns="http://www.w3.org/2000/svg"><ellipse cx="110" cy="169" rx="65" ry="10" fill="#d8b8e7" opacity=".5"/><path d="M55 145Q65 100 110 100Q155 100 165 145L160 166H60Z" fill="#25283e"/><circle cx="110" cy="77" r="44" fill="#e9bda9"/><path d="M67 69Q64 25 109 25Q155 25 153 69L140 56Q108 65 78 54Z" fill="#27283a"/><rect x="71" y="66" width="37" height="22" rx="9" fill="#26263a"/><rect x="112" y="66" width="37" height="22" rx="9" fill="#26263a"/><path d="M108 76h5" stroke="#26263a" stroke-width="5"/><path d="M99 100q12 8 24-1" fill="none" stroke="#a94f6c" stroke-width="3" stroke-linecap="round"/><path d="M68 47Q105 2 153 46" fill="none" stroke="#56b5ee" stroke-width="17" stroke-linecap="round"/><path d="M54 50Q110 28 166 50" fill="none" stroke="#328bc9" stroke-width="8" stroke-linecap="round"/></svg>`;
function button(label,fn){return `<button class="btn" onclick="${fn}">${label}</button>`}
function next(){step=Math.min(step+1,6);render()}
function back(){step=Math.max(0,step-1);render()}
function choose(v){answers[step]=v;document.querySelectorAll('.choice').forEach(x=>x.classList.toggle('selected',x.dataset.v===v));}
function render(){
 stepLabel.textContent=String(step+1).padStart(2,'0')+' / 07';bar.style.width=((step+1)/7*100)+'%';
 let content='';
 if(step===0) content=`<div class="art">${character}</div><h1>ဟေး… ကိုကိုရေ 💗</h1><p>ကိုကိုနဲ့ ခလေးတို့ရဲ့ အမှတ်တရကမ္ဘာလေးထဲ<br>အတူတူ စတင်လျှောက်ကြမယ်နော်။</p>${button('Next →','next()')}`;
 if(step===1) content=`<h1>ကိုကို့အတွက် ဘယ်ဟာလေးလဲ? 🌷</h1><p>စိတ်ကြိုက်တစ်ခု ရွေးပေးပါနော်</p><div class="choices">${[['📘','Advantame','ချိုမြိန်တဲ့ အမှတ်တရလေး','adv'],['🍯','Honey','နူးညံ့ချိုမြတဲ့ ခံစားချက်','honey'],['🌾','Sugar Cane','သဘာဝဆန်တဲ့ ချစ်ခြင်း','sugar']].map(x=>`<button class="choice" data-v="${x[3]}" onclick="choose('${x[3]}')"><span class="emoji">${x[0]}</span><span><strong>${x[1]}</strong><small>${x[2]}</small></span></button>`).join('')}</div>${button('Next →','next()')}<button class="back" onclick="back()">← Back</button>`;
 if(step===2) content=`<div class="art">${cool}</div><h1>အထာကျတဲ့ ကိုကို 😎</h1><p>အပြင်ပန်းက အေးဆေးနေပေမဲ့<br>စိတ်ထဲမှာတော့ ခလေးကို ချစ်နေတယ်မလား။</p>${button('Next →','next()')}<button class="back" onclick="back()">← Back</button>`;
 if(step===3) content=`<h1>Why? 🤔</h1><p>ကိုကို့ရဲ့ အဖြေက ဘာကြောင့်လဲဆိုတာ<br>ခလေးကို ပြောပြပါဦး။</p><div class="choices"><button class="choice" onclick="answers[3]='Because you are special';next()"><span class="emoji">💖</span><span><strong>Because you are special</strong><small>ကိုယ့်အတွက် ထူးခြားလို့</small></span></button><button class="choice" onclick="answers[3]='Because I care';next()"><span class="emoji">🫶</span><span><strong>Because I care</strong><small>ဂရုစိုက်လို့</small></span></button></div><button class="back" onclick="back()">← Back</button>`;
 if(step===4) content=`<div class="elementrow"><div class="element"><small>29</small><b>Cu</b><strong>Copper</strong><small>63.546</small></div><div class="element"><small>52</small><b>Te</b><strong>Tellurium</strong><small>127.60</small></div></div><h1>Cu + Te = Cute 💕</h1><p>တစ်ခါတလေ သိပ္ပံနည်းကျ မဟုတ်ပေမဲ့<br>ကိုကိုနဲ့ ခလေးက အတူရှိရင် ချစ်စရာလေးပဲ။</p>${button('Next →','next()')}<button class="back" onclick="back()">← Back</button>`;
 if(step===5) content=`<div class="art">${character}</div><h1>RIZZ MODE ON ✨</h1><p>စကားလုံးလှလှလေးတွေထက်<br>စိတ်ရင်းနဲ့ ပြောတဲ့စကားက ပိုတန်ဖိုးရှိတယ်။</p>${button('Next →','next()')}<button class="back" onclick="back()">← Back</button>`;
 if(step===6) content=`<div class="finalheart">💗 🤍 💙</div><h1>အမြဲတမ်း ချစ်နေမယ်</h1><p>ကိုကိုနဲ့ ခလေးတို့ရဲ့ little universe လေးမှာ<br>အမှတ်တရအသစ်တွေ အများကြီး ဖန်တီးကြမယ်နော်။</p>${button('↻ Start Again','restart()')}`;
 stage.innerHTML=content;
}
function restart(){step=0;answers=[];render()}
render();
</script></body></html>
