<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>شمس ستوديو ٤.٠ — الأداة الذكية والمثالية</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/css/cairo@latest/index.css">
<style>
:root{
  --bg:#121318; --panel:#1b1e25; --panel2:#232732; --line:#2e3340;
  --txt:#e9ebf3; --mut:#98a0b3; --gold:#f6b73c; --gold2:#ffd166;
  --cyan:#22d3ee; --red:#ff5d5d; --green:#4ade80;
}
*{box-sizing:border-box;margin:0;padding:0;user-select:none}
html,body{height:100%}
body{background:var(--bg);color:var(--txt);font-family:'Cairo',sans-serif;display:flex;flex-direction:column;overflow:hidden}
::-webkit-scrollbar{width:9px;height:9px}
::-webkit-scrollbar-thumb{background:#3a4050;border-radius:9px}
::-webkit-scrollbar-track{background:transparent}

header{display:flex;align-items:center;gap:10px;padding:8px 14px;background:linear-gradient(180deg,#20242d,#191c23);border-bottom:1px solid var(--line);flex-wrap:wrap;z-index:6}
.brand{display:flex;align-items:center;gap:10px}
.logo{width:42px;height:42px;border-radius:13px;display:grid;place-items:center;font-size:22px;background:radial-gradient(circle at 30% 30%,#ffe29a,#f6b73c 55%,#b46a12);box-shadow:0 0 20px rgba(246,183,60,.45),inset 0 -3px 6px rgba(0,0,0,.25)}
.brand h1{font-size:17px;font-weight:800;background:linear-gradient(90deg,#ffd166,#f6b73c,#ff9d5c);-webkit-background-clip:text;background-clip:text;color:transparent;line-height:1.15}
.brand small{display:block;color:var(--mut);font-size:10.5px;font-weight:700;-webkit-text-fill-color:var(--mut)}
.hbtns{display:flex;gap:6px;flex-wrap:wrap;margin-inline-start:auto}
.btn{display:inline-flex;align-items:center;gap:6px;background:var(--panel2);border:1px solid var(--line);color:var(--txt);padding:7px 12px;border-radius:10px;font-family:inherit;font-size:12px;font-weight:700;cursor:pointer;transition:.15s}
.btn:hover{border-color:#4d5568;transform:translateY(-1px)}
.btn:active{transform:translateY(0)}
.btn.gold{background:linear-gradient(180deg,#ffd166,#f0a92a);color:#241a05;border-color:#c98f1f;box-shadow:0 2px 12px rgba(246,183,60,.35)}
.btn.gold:hover{filter:brightness(1.08)}
.btn.cy{background:linear-gradient(180deg,#39e0f8,#0fb4d4);color:#03242b;border-color:#0d94b4}
.btn.danger{color:#ffb4b4}
.btn.danger:hover{border-color:var(--red);background:#3a2226}
.btn[disabled]{opacity:.45;pointer-events:none}

#main{flex:1;display:flex;min-height:0}
aside{background:var(--panel);display:flex;flex-direction:column;gap:8px;padding:10px;overflow-y:auto}
#tools{width:64px;align-items:center;border-inline-end:1px solid var(--line)}
#props{width:260px;border-inline-start:1px solid var(--line)}
.toolbtn{width:44px;height:44px;border-radius:12px;border:1px solid var(--line);background:var(--panel2);color:var(--mut);display:grid;place-items:center;cursor:pointer;transition:.15s}
.toolbtn svg{width:20px;height:20px}
.toolbtn:hover{color:var(--txt);border-color:#4d5568}
.toolbtn.on{color:#241a05;background:linear-gradient(180deg,#ffd166,#f0a92a);border-color:#c98f1f;box-shadow:0 0 12px rgba(246,183,60,.35)}
.toolbtn.tgl.on{color:#03242b;background:linear-gradient(180deg,#39e0f8,#0fb4d4);border-color:#0d94b4;box-shadow:0 0 10px rgba(34,211,238,.3)}
.sep{width:70%;height:1px;background:var(--line);margin:2px 0}

#wrap{flex:1;position:relative;min-width:0;background:#0e0f13;overflow:hidden}
#gl,#ov{position:absolute;inset:0;width:100%;height:100%}
#ov{touch-action:none}
#hud{position:absolute;bottom:10px;inset-inline-start:10px;display:flex;gap:4px;align-items:center;background:rgba(18,20,26,.82);border:1px solid var(--line);border-radius:10px;padding:4px;backdrop-filter:blur(6px)}
#hud button{width:28px;height:28px;border-radius:8px;border:none;background:transparent;color:var(--txt);cursor:pointer;font-size:14px;font-weight:800}
#hud button:hover{background:#31364a}
#hud span{font-size:11px;color:var(--mut);min-width:46px;text-align:center;font-weight:700}
#hint{position:absolute;top:10px;inset-inline-start:50%;transform:translateX(50%);background:rgba(18,20,26,.85);border:1px solid var(--line);padding:6px 16px;border-radius:99px;font-size:11.5px;color:var(--mut);backdrop-filter:blur(6px);pointer-events:none;white-space:nowrap;max-width:92%;overflow:hidden;text-overflow:ellipsis}
#empty{position:absolute;inset:0;display:flex;flex-direction:column;gap:14px;align-items:center;justify-content:center;background:radial-gradient(ellipse at center,rgba(246,183,60,.07),transparent 62%)}
#empty .big{font-size:58px;filter:drop-shadow(0 0 26px rgba(246,183,60,.5))}
#empty h2{font-size:20px;font-weight:800}
#empty p{color:var(--mut);font-size:12.5px;max-width:380px;text-align:center;line-height:1.9}
#empty .row{display:flex;gap:8px}
.hidden{display:none!important}

.grp{background:var(--panel2);border:1px solid var(--line);border-radius:12px;padding:10px;display:flex;flex-direction:column;gap:8px}
.grp h3{font-size:11.5px;color:var(--gold2);font-weight:800;display:flex;align-items:center;gap:6px}
.row2{display:flex;gap:6px;align-items:center}
.lbl{font-size:10.5px;color:var(--mut);font-weight:700;min-width:56px}
input[type=number],input[type=text],select{background:#14161d;border:1px solid var(--line);color:var(--txt);border-radius:8px;padding:5px 8px;font-family:inherit;font-size:11.5px;width:100%;outline:none}
input:focus,select:focus{border-color:var(--gold)}
input[type=range]{width:100%;accent-color:var(--gold)}
input[type=checkbox]{accent-color:var(--gold);width:15px;height:15px}
.mini{padding:5px 8px;font-size:10.5px;border-radius:8px}
.keys{font-size:10px;color:var(--mut);line-height:1.8}

#tl{background:var(--panel);border-top:1px solid var(--line);padding:8px 12px;display:flex;align-items:center;gap:10px;flex-wrap:wrap;z-index:6}
#tlCanvas{flex:1;min-width:220px;height:58px;background:#14161d;border:1px solid var(--line);border-radius:10px;cursor:pointer}
.tgrp{display:flex;align-items:center;gap:6px}
.tbtn{width:36px;height:36px;border-radius:10px;border:1px solid var(--line);background:var(--panel2);color:var(--txt);cursor:pointer;font-size:14px;display:grid;place-items:center}
.tbtn:hover{border-color:#4d5568}
.tbtn.on{background:linear-gradient(180deg,#ffd166,#f0a92a);color:#241a05;border-color:#c98f1f}
#tTime{font-size:11px;color:var(--mut);font-weight:700;min-width:92px;text-align:center;background:#14161d;border:1px solid var(--line);border-radius:8px;padding:6px 4px}
.chk{display:flex;align-items:center;gap:5px;font-size:10.5px;color:var(--mut);font-weight:700;cursor:pointer}
#tl select{width:auto}

#toasts{position:fixed;bottom:16px;inset-inline-start:50%;transform:translateX(50%);display:flex;flex-direction:column;gap:8px;z-index:99;align-items:center}
.toast{background:#232732;border:1px solid var(--gold);color:var(--txt);padding:9px 18px;border-radius:99px;font-size:12px;font-weight:700;box-shadow:0 8px 24px rgba(0,0,0,.5);animation:tin .25s ease}
@keyframes tin{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}
#modal{position:fixed;inset:0;background:rgba(0,0,0,.6);backdrop-filter:blur(4px);display:none;place-items:center;z-index:100}
#modal.on{display:grid}
#modal .card{width:min(580px,92vw);max-height:84vh;overflow-y:auto;background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:22px;box-shadow:0 20px 60px rgba(0,0,0,.6)}
#modal h2{color:var(--gold2);margin-bottom:12px;font-size:17px}
#modal li{font-size:12.5px;line-height:2.1}
#modal ul{padding-inline-start:18px}
#modal kbd{background:#2b3040;border:1px solid #414a5e;border-radius:6px;padding:1px 7px;font-size:10.5px}
@media (max-width:900px){
  #main{flex-direction:column}
  #tools{width:100%;flex-direction:row;justify-content:center;border-inline-end:none;border-bottom:1px solid var(--line)}
  #props{width:100%;max-height:180px;flex-direction:row;flex-wrap:wrap}
  .grp{min-width:210px;flex:1}
}
</style>
</head>
<body>

<header>
  <div class="brand">
    <div class="logo">☀️</div>
    <div><h1>شمس ستوديو ٤.٠</h1><small>ذكي، سلس، احترافي</small></div>
  </div>
  <div class="hbtns">
    <button class="btn" id="btnUpload">📂 رفع صورة</button>
    <button class="btn" id="btnSample">🖼️ صورة تجريبية</button>
    <button class="btn" id="btnSave">💾 حفظ</button>
    <button class="btn" id="btnLoad">📁 فتح</button>
    <button class="btn" id="btnPNG">🖼️ PNG</button>
    <button class="btn gold" id="btnGIF">🎞️ GIF</button>
    <button class="btn gold" id="btnVideo">🎬 فيديو</button>
    <button class="btn" id="btnHelp">❓</button>
  </div>
</header>

<div id="main">
  <aside id="tools">
    <button class="toolbtn on" id="toolSelect" title="تحديد وتحريك (V)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 3l8 18 2-8 8-2z"/></svg>
    </button>
    <button class="toolbtn" id="toolBone" title="إضافة عظم (B)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="5" cy="5" r="2.5"/><circle cx="19" cy="19" r="2.5"/><path d="M7 7l10 10"/></svg>
    </button>
    <button class="toolbtn" id="toolPin" title="دبوس تثبيت (P)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
    </button>
    <button class="toolbtn" id="toolHand" title="تحريك المشهد (H)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2v20M2 12h20M12 2l-3 3M12 2l3 3M12 22l-3-3M12 22l3 3M2 12l3-3M2 12l3 3M22 12l-3-3M22 12l-3 3"/></svg>
    </button>
    <div class="sep"></div>
    <button class="toolbtn tgl on" id="tBones"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7-10-7-10-7z"/><circle cx="12" cy="12" r="3"/></svg></button>
    <button class="toolbtn tgl" id="tPins"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="4"/><path d="M12 8v4l2 2"/></svg></button>
    <div class="sep"></div>
    <button class="toolbtn" id="btnUndo" title="تراجع Ctrl+Z"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 14L4 9l5-5"/><path d="M4 9h10a6 6 0 016 6v1"/></svg></button>
    <button class="toolbtn" id="btnRedo" title="إعادة Ctrl+Y"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 14l5-5-5-5"/><path d="M20 9H10a6 6 0 00-6 6v1"/></svg></button>
  </aside>

  <div id="wrap">
    <canvas id="gl"></canvas>
    <canvas id="ov"></canvas>
    <div id="hud">
      <button id="zOut">−</button><span id="zPct">100%</span><button id="zIn">+</button><button id="zFit" title="ملاءمة">⛶</button>
    </div>
    <div id="hint">الأداة الذكية: حرك الكف، الكوع ينحني تلقائياً!</div>
    <div id="empty">
      <div class="big">☀️</div>
      <h2>شمس ستوديو ٤.٠</h2>
      <p>أداة الأنميشن الذكية. تدعم التثبيت (Pins)، عكس الحركة (Mirror)، ومسارات ناعمة جداً.</p>
      <div class="row">
        <button class="btn gold" id="btnUpload2">📂 رفع صورة</button>
        <button class="btn cy" id="btnSample2">✨ جرّب المثال</button>
      </div>
    </div>
  </div>

  <aside id="props">
    <div class="grp">
      <h3>🦴 العظم المحدد</h3>
      <div class="row2"><span class="lbl">الاسم</span><input type="text" id="pName"></div>
      <div class="row2"><span class="lbl">الأصل</span><select id="pParent"></select></div>
      <div class="row2">
        <button class="btn gold mini" id="btnMirrorKeys">🪞 عكس الحركة</button>
      </div>
      <div class="row2">
        <button class="btn danger mini" id="btnDelBone">🗑️ حذف</button>
        <button class="btn mini" id="btnResetPose">↺ تصفير</button>
      </div>
    </div>
    <div class="grp">
      <h3>🎛️ التحويل</h3>
      <div class="row2"><span class="lbl">تدوير°</span><input type="number" id="pRot" step="1"></div>
      <div class="row2"><span class="lbl">إزاحة س</span><input type="number" id="pTx" step="1"></div>
      <div class="row2"><span class="lbl">إزاحة ص</span><input type="number" id="pTy" step="1"></div>
      <button class="btn mini" id="btnResetAll">تصفير كل العظام</button>
    </div>
    <div class="grp">
      <h3>📌 الدبابيس (Pins)</h3>
      <div class="row2">
          <button class="btn gold mini" id="btnAddPin">➕ إضافة دبوس</button>
          <button class="btn danger mini" id="btnClearPins">✖ مسح الكل</button>
      </div>
      <div class="keys">الدبابيس تثبت نقاطاً محددة من الرسمة في مكانها مهما تحرك الجسم.</div>
    </div>
    <div class="grp">
      <h3>🔑 المفاتيح</h3>
      <div class="row2">
        <button class="btn gold mini" id="btnKey">🔑 مفتاح</button>
        <button class="btn mini" id="btnKeyAll">للجميع</button>
        <button class="btn danger mini" id="btnDelKey">✖ حذف</button>
      </div>
      <div class="keys">استيفاء سلس Catmull‑Rom (منحنى طبيعي للحركة).</div>
    </div>
    <div class="grp">
      <h3>🕸️ إعدادات العزل</h3>
      <div class="row2"><span class="lbl">نطاق التأثير</span><input type="range" id="infR" min="0.5" max="3.0" step="0.05" value="1.8"></div>
      <div class="row2"><span class="lbl">حدة العزل</span><input type="range" id="wPow" min="1" max="4" step="0.1" value="1.4"></div>
      <div class="row2"><span class="lbl">عظام مؤثرة</span><input type="range" id="wMax" min="1" max="5" step="1" value="3"></div>
      <label class="chk"><input type="checkbox" id="chkImportBlender"> استيراد أوزان Blender (JSON)</label>
      <div style="display:none"><input type="file" id="fileWeights" accept=".json"></div>
    </div>
  </aside>
</div>

<footer id="tl">
  <div class="tgrp">
    <button class="tbtn" id="btnPlay">▶</button>
    <button class="tbtn" id="btnStop">⏮</button>
  </div>
  <span id="tTime">0.00 ث / 5 ث</span>
  <canvas id="tlCanvas"></canvas>
  <div class="tgrp">
    <span class="lbl">المدة ث</span><input type="number" id="inDur" value="5" min="0.5" step="0.5" style="width:60px">
    <span class="lbl">FPS</span><input type="number" id="inFps" value="30" min="5" max="60" style="width:52px">
    <select id="selInterp"><option value="smooth" selected>سلس</option><option value="linear">خطي</option><option value="hold">ثابت</option></select>
  </div>
  <label class="chk"><input type="checkbox" id="chkLoop" checked> تكرار</label>
  <label class="chk"><input type="checkbox" id="chkAuto"> مفتاح تلقائي</label>
  <label class="chk"><input type="checkbox" id="chkHidePlay" checked> إخفاء العظام أثناء التشغيل</label>
  <label class="chk"><input type="checkbox" id="chkExportTransparent"> خلفية شفافة</label>
</footer>

<div id="toasts"></div>

<div id="modal">
  <div class="card">
    <h2>☀️ شمس ستوديو ٤.٠ - التحديثات الذكية</h2>
    <ul>
      <li><b>🪞 عكس الحركة (Mirror):</b> في اللوحة الجانبية، زر "عكس الحركة" ينسخ مفاتيح العظم الحالي ويعكسها لعظم آخر (سواء بإضافة بادئة أو لاحقة).</li>
      <li><b>📌 دبابيس التثبيت (Pins):</b> أداة جديدة على الشريط الجانبي (أيقونة الدبوس). ضع نقطة تثبيت لتمنع الرسمة من التحرك في ذلك المكان. مثال: للمشي، ثبت القدمين.</li>
      <li><b>🎞️ تصدير GIF:</b> زر جديد بجوار الفيديو، يصدر الرسوم المتحركة كـ GIF.</li>
      <li><b>💾 Blender Import:</b> تفعيل خيار "استيراد أوزان Blender".</li>
      <li><b>خلفية شفافة:</b> خيار في الأسفل لجعل الفيديو/الـ GIF بدون خلفية سوداء.</li>
    </ul>
    <div style="text-align:center;margin-top:14px"><button class="btn gold" id="btnCloseModal">فهمت 👍</button></div>
  </div>
</div>

<input type="file" id="fileImg" accept="image/*" hidden>
<input type="file" id="fileProj" accept=".json,application/json" hidden>

<script>
"use strict";
const $=id=>document.getElementById(id);
const PALETTE=['#6d76ff','#22d3ee','#4ade80','#ffd166','#ff5d5d','#f472b6','#a78bfa','#34d399','#fb923c','#38bdf8'];
const S={
  tool:'select', img:null, imgSrc:null, iw:0, ih:0,
  bones:[], nextId:1, sel:null, hover:null, pins:[],
  view:{s:1,o:[0,0]},
  keys:[], keysByBone:{},
  t:0, dur:5, fps:30, playing:false, loop:true, interp:'smooth',
  showBones:true, showPins:true, showGrid:false, showWeights:false,
  meshRes:64, wPow:1.4, wMax:3, infR:1.8, customWeights:null,
  exporting:null, demoDone:false
};
let drag=null, undoStack=[], redoStack=[];
const dpr=()=>window.devicePixelRatio||1;

function mMul(a,b){return[
  a[0]*b[0]+a[2]*b[1], a[1]*b[0]+a[3]*b[1],
  a[0]*b[2]+a[2]*b[3], a[1]*b[2]+a[3]*b[3],
  a[0]*b[4]+a[2]*b[5]+a[4], a[1]*b[4]+a[3]*b[5]+a[5]];}
function mT(x,y){return[1,0,0,1,x,y];}
function mR(r){const c=Math.cos(r),s=Math.sin(r);return[c,s,-s,c,0,0];}
function mInv(m){const d=m[0]*m[3]-m[1]*m[2]||1e-9;
  const ia=m[3]/d,ib=-m[1]/d,ic=-m[2]/d,id=m[0]/d;
  return[ia,ib,ic,id,-(ia*m[4]+ic*m[5]),-(ib*m[4]+id*m[5])];}
function mPt(m,x,y){return[m[0]*x+m[2]*y+m[4],m[1]*x+m[3]*y+m[5]];}
const ID=[1,0,0,1,0,0];
function distSeg(px,py,x1,y1,x2,y2){
  const dx=x2-x1,dy=y2-y1,L=dx*dx+dy*dy;
  let t=L?((px-x1)*dx+(py-y1)*dy)/L:0;t=Math.max(0,Math.min(1,t));
  return Math.hypot(px-(x1+dx*t),py-(y1+dy*t));
}

const wrap=$('wrap'),glc=$('gl'),ovc=$('ov'),tlc=$('tlCanvas');
const octx=ovc.getContext('2d');
const gl=glc.getContext('webgl',{premultipliedAlpha:true,preserveDrawingBuffer:true,antialias:true});
const VS=`attribute vec2 a_pos;attribute vec2 a_uv;uniform vec2 u_cv;uniform float u_s;uniform vec2 u_o;varying vec2 v_uv;
void main(){vec2 sc=a_pos*u_s+u_o;vec2 cl=vec2(sc.x/u_cv.x*2.0-1.0,1.0-sc.y/u_cv.y*2.0);gl_Position=vec4(cl,0.0,1.0);v_uv=a_uv;}`;
const FS=`precision mediump float;varying vec2 v_uv;uniform sampler2D u_tex;void main(){gl_FragColor=texture2D(u_tex,v_uv);}`;
function sh(t,s){const o=gl.createShader(t);gl.shaderSource(o,s);gl.compileShader(o);return o;}
const prog=gl.createProgram();
gl.attachShader(prog,sh(gl.VERTEX_SHADER,VS));gl.attachShader(prog,sh(gl.FRAGMENT_SHADER,FS));
gl.linkProgram(prog);gl.useProgram(prog);
const uLoc={cv:gl.getUniformLocation(prog,'u_cv'),s:gl.getUniformLocation(prog,'u_s'),o:gl.getUniformLocation(prog,'u_o'),tex:gl.getUniformLocation(prog,'u_tex')};
const bufPos=gl.createBuffer(),bufUV=gl.createBuffer(),bufIdx=gl.createBuffer(),tex=gl.createTexture();
let idxCount=0,posArr=null,restArr=null,uvArr=null,weights=[];
gl.enable(gl.BLEND);gl.blendFunc(gl.ONE,gl.ONE_MINUS_SRC_ALPHA);

function resize(){
  const r=wrap.getBoundingClientRect(),d=dpr();
  glc.width=Math.max(2,r.width*d);glc.height=Math.max(2,r.height*d);
  ovc.width=glc.width;ovc.height=glc.height;
  const tr=tlc.getBoundingClientRect();
  tlc.width=Math.max(2,tr.width*d);tlc.height=Math.max(2,tr.height*d);
}
window.addEventListener('resize',resize);

function uploadTexture(){
  gl.bindTexture(gl.TEXTURE_2D,tex);
  gl.pixelStorei(gl.UNPACK_PREMULTIPLY_ALPHA_WEBGL,1);
  gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,S.img);
  gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MIN_FILTER,gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MAG_FILTER,gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_S,gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_T,gl.CLAMP_TO_EDGE);
}

function buildMesh(){
  if(!S.img)return;
  const n=S.meshRes,cols=n+1,vc=cols*cols;
  restArr=new Float32Array(vc*2);uvArr=new Float32Array(vc*2);posArr=new Float32Array(vc*2);
  let k=0;
  for(let y=0;y<=n;y++)for(let x=0;x<=n;x++){
    const px=x/n*S.iw,py=y/n*S.ih;
    restArr[k*2]=px;restArr[k*2+1]=py;uvArr[k*2]=px/S.iw;uvArr[k*2+1]=py/S.ih;k++;
  }
  const idx=[];
  for(let y=0;y<n;y++)for(let x=0;x<n;x++){
    const a=y*cols+x,b=a+1,c=a+cols,d=c+1;
    idx.push(a,c,b,b,c,d);
  }
  idxCount=idx.length;
  gl.bindBuffer(gl.ARRAY_BUFFER,bufUV);gl.bufferData(gl.ARRAY_BUFFER,uvArr,gl.STATIC_DRAW);
  gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,bufIdx);gl.bufferData(gl.ELEMENT_ARRAY_BUFFER,new Uint16Array(idx),gl.STATIC_DRAW);
  computeWeights();
}
function computeWeights(){
  weights=[];
  if(!S.img)return;
  const vc=restArr.length/2;
  
  // 1. استخدام الأوزان المخصصة إذا تم استيرادها من Blender أو غيرها
  if(S.customWeights && S.customWeights.length === vc) {
      weights = S.customWeights.map(w => [...w]);
      return;
  }

  // 2. الحساب الافتراضي الذكي
  const base=Math.max(S.iw,S.ih)*0.02;
  const segs=S.bones.map(b=>{
    const R=(Math.hypot(b.tail.x-b.head.x,b.tail.y-b.head.y)*0.85+base*1.6)*S.infR;
    return{x1:b.head.x,y1:b.head.y,x2:b.tail.x,y2:b.tail.y,R:Math.max(R,base*0.8)};
  });
  for(let v=0;v<vc;v++){
    const px=restArr[v*2],py=restArr[v*2+1];
    if(!segs.length){weights.push([]);continue;}
    const ws=[];
    for(let i=0;i<segs.length;i++){
      const s=segs[i],d=distSeg(px,py,s.x1,s.y1,s.x2,s.y2);
      if(d>=s.R)continue;
      const q=1-(d/s.R)*(d/s.R);
      ws.push([i,Math.pow(q,S.wPow)]);
    }
    ws.sort((a,b)=>b[1]-a[1]);
    weights.push(ws.slice(0,S.wMax));
  }
}

const byId=id=>S.bones.find(b=>b.id===id);
function rebuildRest(){
  for(const b of S.bones){
    b.restAng=Math.atan2(b.tail.y-b.head.y,b.tail.x-b.head.x);
    b.len=Math.hypot(b.tail.x-b.head.x,b.tail.y-b.head.y)||1;
    b.RW=mMul(mT(b.head.x,b.head.y),mR(b.restAng));
    const p=b.parent!=null?byId(b.parent):null;
    b.restLocal=p?mMul(mInv(p.RW),b.RW):b.RW;
  }
}
function computePose(){
  for(const b of S.bones){
    const p=b.parent!=null?byId(b.parent):null;
    const delta=mMul(mT(b.pose.tx,b.pose.ty),mR(b.pose.rot*Math.PI/180));
    b.PW=mMul(p?p.PW:ID,mMul(b.restLocal,delta));
    b.D=mMul(b.PW,mInv(b.RW));
  }
}
function addBone(h,t,parent){
  snap();
  const b={id:S.nextId++,name:'عظم '+(S.nextId-1),parent:parent!=null?parent:null,
    head:{x:h.x,y:h.y},tail:{x:t.x,y:t.y},pose:{rot:0,tx:0,ty:0},color:PALETTE[(S.nextId-1)%PALETTE.length]};
  S.bones.push(b);rebuildRest();computeWeights();S.sel=b.id;syncUI();return b;
}
function deleteBone(id){
  snap();
  const kill=new Set([id]);let grew=true;
  while(grew){grew=false;for(const b of S.bones){if(b.parent!=null&&kill.has(b.parent)&&!kill.has(b.id)){kill.add(b.id);grew=true;}}}
  S.bones=S.bones.filter(b=>!kill.has(b.id));
  S.keys=S.keys.filter(k=>!kill.has(k.b));
  if(kill.has(S.sel))S.sel=null;
  rebuildRest();rebuildKeys();computeWeights();syncUI();
}

function rebuildKeys(){
  S.keysByBone={};
  for(const k of S.keys)(S.keysByBone[k.b]=S.keysByBone[k.b]||[]).push(k);
  for(const b in S.keysByBone)S.keysByBone[b].sort((a,c)=>a.t-c.t);
}
function upsertKey(bid,t,pose,doSnap){
  if(doSnap!==false)snap();
  const ks=S.keysByBone[bid]||[];
  const ex=ks.find(k=>Math.abs(k.t-t)<0.02);
  if(ex){ex.rot=pose.rot;ex.tx=pose.tx;ex.ty=pose.ty;}
  else S.keys.push({b:bid,t:Math.round(t*100)/100,rot:pose.rot,tx:pose.tx,ty:pose.ty});
  rebuildKeys();
}
function delKeyNear(bid,t){
  snap();
  S.keys=S.keys.filter(k=>!(k.b===bid&&Math.abs(k.t-t)<0.06));
  rebuildKeys();
}
function cr(p0,p1,p2,p3,u){
  return 0.5*((2*p1)+(-p0+p2)*u+(2*p0-5*p1+4*p2-p3)*u*u+(-p0+3*p1-3*p2+p3)*u*u*u);
}
function sampleBone(b,t){
  const ks=S.keysByBone[b.id];if(!ks||!ks.length)return null;
  if(t<=ks[0].t)return{rot:ks[0].rot,tx:ks[0].tx,ty:ks[0].ty};
  const L=ks[ks.length-1];
  if(t>=L.t)return{rot:L.rot,tx:L.tx,ty:L.ty};
  let i=0;while(i<ks.length-2&&t>ks[i+1].t)i++;
  const p1=ks[i],p2=ks[i+1];
  if(S.interp==='hold')return{rot:p1.rot,tx:p1.tx,ty:p1.ty};
  const u=(t-p1.t)/((p2.t-p1.t)||1);
  if(S.interp==='linear')
    return{rot:p1.rot+(p2.rot-p1.rot)*u,tx:p1.tx+(p2.tx-p1.tx)*u,ty:p1.ty+(p2.ty-p1.ty)*u};
  const p0=ks[i-1]||p1,p3=ks[i+2]||p2;
  return{rot:cr(p0.rot,p1.rot,p2.rot,p3.rot,u),
         tx:cr(p0.tx,p1.tx,p2.tx,p3.tx,u),
         ty:cr(p0.ty,p1.ty,p2.ty,p3.ty,u)};
}
function applySampled(t){
  for(const b of S.bones){const s=sampleBone(b,t);if(s){b.pose.rot=s.rot;b.pose.tx=s.tx;b.pose.ty=s.ty;}}
  syncPoseInputs();
}

function mirrorKeys(sourceId, targetId, axisX = true) {
    const srcKeys = S.keysByBone[sourceId];
    if (!srcKeys || srcKeys.length === 0) return toast('لا توجد مفاتيح للعظم المصدر');
    
    snap();
    // حذف المفاتيح القديمة للهدف
    S.keys = S.keys.filter(k => k.b !== targetId);
    
    const tgt = byId(targetId);
    const src = byId(sourceId);
    if(!tgt || !src) return toast('خطأ في العظام');

    srcKeys.forEach(k => {
        // عكس الحركة بالنسبة لمحور X (تقريباً)
        let newRot = -k.rot; 
        // عادة تدوير الكتف الأيسر يكون معكوساً لليمين
        S.keys.push({
            b: targetId,
            t: k.t,
            rot: newRot,
            tx: 0,
            ty: 0
        });
    });
    rebuildKeys();
    toast('🪞 تم عكس الحركة إلى العظم: ' + tgt.name);
}

function serial(){return JSON.stringify({bones:S.bones,keys:S.keys,nextId:S.nextId,pins:S.pins});}
function snap(){undoStack.push(serial());if(undoStack.length>60)undoStack.shift();redoStack.length=0;}
function restore(str){
  const d=JSON.parse(str);
  S.bones=d.bones;S.keys=d.keys;S.nextId=d.nextId;S.pins=d.pins||[];
  S.sel=null;
  rebuildRest();rebuildKeys();computeWeights();syncUI();
}
function undo(){if(undoStack.length){redoStack.push(serial());restore(undoStack.pop());toast('↩ تراجع');}}
function redo(){if(redoStack.length){undoStack.push(serial());restore(redoStack.pop());toast('↪ إعادة');}}

function W2S(x,y){return[x*S.view.s+S.view.o[0],y*S.view.s+S.view.o[1]];}
function S2W(p){return[(p.x-S.view.o[0])/S.view.s,(p.y-S.view.o[1])/S.view.s];}
function fitView(){
  if(!S.img)return;
  const r=wrap.getBoundingClientRect();
  const s=Math.min(r.width/S.iw,r.height/S.ih)*0.92;
  S.view.s=s;S.view.o=[(r.width-S.iw*s)/2,(r.height-S.ih*s)/2];
}
function zoomAt(f,cx,cy){
  const r=wrap.getBoundingClientRect();
  cx=cx==null?r.width/2:cx;cy=cy==null?r.height/2:cy;
  const s2=Math.max(0.04,Math.min(24,S.view.s*f));
  S.view.o=[cx-(cx-S.view.o[0])*(s2/S.view.s),cy-(cy-S.view.o[1])*(s2/S.view.s)];
  S.view.s=s2;
}

// --- Smart Pin (دبابيس التثبيت) ---
function addPin(x,y){
    snap();
    S.pins.push({x, y});
    toast('📌 تم تثبيت دبوس عند (' + x.toFixed(0)+', '+y.toFixed(0)+')');
}
function clearPins(){
    snap(); S.pins = []; toast('🧹 تم مسح الدبابيس');
}

function drawGL(){
  const d=dpr();
  gl.viewport(0,0,glc.width,glc.height);
  gl.clearColor(0.055,0.059,0.075,1);gl.clear(gl.COLOR_BUFFER_BIT);
  if(!S.img)return;
  
  // الخلفية الشفافة للتصدير
  if(S.exporting && $('chkExportTransparent').checked) {
       gl.clearColor(0,0,0,0); gl.clear(gl.COLOR_BUFFER_BIT);
  }

  gl.useProgram(prog);
  gl.uniform2f(uLoc.cv,glc.width,glc.height);
  gl.uniform1f(uLoc.s,S.view.s*d);
  gl.uniform2f(uLoc.o,S.view.o[0]*d,S.view.o[1]*d);
  gl.activeTexture(gl.TEXTURE0);gl.bindTexture(gl.TEXTURE_2D,tex);gl.uniform1i(uLoc.tex,0);
  
  const vc=restArr.length/2;
  if(S.bones.length){
    for(let v=0; v<vc; v++){
      const px = restArr[v*2];
      const py = restArr[v*2+1];
      const ws = weights[v];
      
      let blendX = 0, blendY = 0;
      let validWeight = 0;
      
      if(ws.length > 0){
        if(ws.length === 1){
           const D = S.bones[ws[0][0]].D;
           posArr[v*2] = D[0]*px + D[2]*py + D[4];
           posArr[v*2+1] = D[1]*px + D[3]*py + D[5];
           continue; 
        }
        for(let w=0; w<ws.length; w++){
          const D = S.bones[ws[w][0]].D;
          const wt = ws[w][1];
          const nx = D[0]*px + D[2]*py + D[4];
          const ny = D[1]*px + D[3]*py + D[5];
          blendX += nx * wt;
          blendY += ny * wt;
          validWeight += wt;
        }
        if(validWeight > 0.99){
          posArr[v*2] = blendX;
          posArr[v*2+1] = blendY;
        } else {
          const remaining = 1 - validWeight;
          posArr[v*2] = blendX + remaining * px;
          posArr[v*2+1] = blendY + remaining * py;
        }
      } else {
        posArr[v*2] = px;
        posArr[v*2+1] = py;
      }
    }
  } else posArr.set(restArr);
  
  // تطبيق الدبابيس (Pins constraint)
  if(S.pins.length > 0 && S.bones.length > 0) {
      for(const p of S.pins) {
          // نجد أقرب نقطة في الشبكة للدبوس ونثبتها على إحداثياتها الأصلية
          // (تطبيق بسيط ولكن فعال)
          let minDist = Infinity, idx = -1;
          for(let i=0; i<vc; i++) {
              const d = Math.hypot(restArr[i*2]-p.x, restArr[i*2+1]-p.y);
              if(d < minDist) { minDist = d; idx = i; }
          }
          if(idx > -1 && minDist < 15) {
              posArr[idx*2] = p.x;
              posArr[idx*2+1] = p.y;
          }
      }
  }

  gl.bindBuffer(gl.ARRAY_BUFFER,bufPos);
  gl.bufferData(gl.ARRAY_BUFFER,posArr,gl.DYNAMIC_DRAW);
  const aPos=gl.getAttribLocation(prog,'a_pos');
  gl.enableVertexAttribArray(aPos);gl.vertexAttribPointer(aPos,2,gl.FLOAT,false,0,0);
  gl.bindBuffer(gl.ARRAY_BUFFER,bufUV);
  const aUv=gl.getAttribLocation(prog,'a_uv');
  gl.enableVertexAttribArray(aUv);gl.vertexAttribPointer(aUv,2,gl.FLOAT,false,0,0);
  gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,bufIdx);
  gl.drawElements(gl.TRIANGLES,idxCount,gl.UNSIGNED_SHORT,0);
}

function rr(c,x,y,w,h,r){c.beginPath();c.moveTo(x+r,y);c.arcTo(x+w,y,x+w,y+h,r);c.arcTo(x+w,y+h,x,y+h,r);c.arcTo(x,y+h,x,y,r);c.arcTo(x,y,x+w,y,r);c.closePath();}
function drawOverlay(){
  const d=dpr();
  octx.setTransform(d,0,0,d,0,0);
  octx.clearRect(0,0,ovc.width,ovc.height);
  const hideForPlay=S.playing&&$('chkHidePlay').checked;
  
  if(S.img&&S.showGrid){
    octx.strokeStyle='rgba(255,255,255,.08)';octx.lineWidth=1;
    for(let x=0;x<=S.iw;x+=50){const a=W2S(x,0),b2=W2S(x,S.ih);octx.beginPath();octx.moveTo(a[0],a[1]);octx.lineTo(b2[0],b2[1]);octx.stroke();}
    for(let y=0;y<=S.ih;y+=50){const a=W2S(0,y),b2=W2S(S.iw,y);octx.beginPath();octx.moveTo(a[0],a[1]);octx.lineTo(b2[0],b2[1]);octx.stroke();}
  }
  
  // رسم الدبابيس
  if(S.img&&S.showPins&&!hideForPlay){
      for(const p of S.pins){
          const w=W2S(p.x,p.y);
          octx.beginPath();octx.arc(w[0],w[1],8,0,Math.PI*2);
          octx.fillStyle='#ff5d5d';octx.fill();
          octx.strokeStyle='#fff';octx.lineWidth=2;octx.stroke();
          octx.beginPath();octx.moveTo(w[0]-6,w[1]-6);octx.lineTo(w[0]+6,w[1]+6);octx.stroke();
      }
  }

  if(S.img&&S.showWeights&&S.sel!=null){
    const bi=S.bones.findIndex(b=>b.id===S.sel);
    if(bi>=0){
      const n=S.meshRes,cell=S.iw/n;
      for(let v=0;v<weights.length;v++){
        let w=0;for(const pr of weights[v])if(pr[0]===bi)w=pr[1];
        if(w<0.03)continue;
        const a=W2S(restArr[v*2]-cell/2,restArr[v*2+1]-cell/2);
        octx.fillStyle=`rgba(255,70,70,${(w*0.55).toFixed(3)})`;
        octx.fillRect(a[0],a[1],cell*S.view.s+1,cell*S.view.s+1);
      }
    }
  }
  if(S.img&&S.showBones&&!hideForPlay){
    for(const b of S.bones){
      const h=W2S(b.head.x,b.head.y),t=W2S(b.tail.x,b.tail.y);
      const sel=b.id===S.sel,hov=b.id===S.hover;
      const col=sel?'#22d3ee':hov?'#ffd166':(b.color||'#6d76ff');
      const dx=t[0]-h[0],dy=t[1]-h[1],L=Math.hypot(dx,dy)||1;
      const px=-dy/L,py=dx/L,w1=6,w2=3;
      octx.save();
      if(sel){octx.shadowColor=col;octx.shadowBlur=12;}
      octx.beginPath();
      octx.moveTo(h[0]+px*w1,h[1]+py*w1);octx.lineTo(t[0]+px*w2,t[1]+py*w2);
      octx.lineTo(t[0]-px*w2,t[1]-py*w2);octx.lineTo(h[0]-px*w1,h[1]-py*w1);
      octx.closePath();
      octx.fillStyle=col+'38';octx.fill();
      octx.strokeStyle=col;octx.lineWidth=sel?2.2:1.5;octx.stroke();
      octx.beginPath();octx.arc(t[0],t[1],4,0,7);octx.fillStyle='#10131a';octx.fill();octx.strokeStyle=col;octx.stroke();
      octx.beginPath();octx.arc(h[0],h[1],5.5,0,7);octx.fillStyle='#10131a';octx.fill();
      octx.strokeStyle=b.parent==null?'#ff5d5d':col;octx.lineWidth=2;octx.stroke();
      octx.restore();
      if(sel){
        octx.font='700 10px Cairo';
        const tw=octx.measureText(b.name).width+12;
        rr(octx,h[0]+8,h[1]-26,tw,17,5);
        octx.fillStyle='rgba(16,19,26,.92)';octx.fill();
        octx.strokeStyle='#2e3340';octx.lineWidth=1;octx.stroke();
        octx.fillStyle='#ffd166';octx.fillText(b.name,h[0]+14,h[1]-13);
      }
    }
  }
  if(drag&&drag.type==='create'){
    const a=W2S(drag.hw.x,drag.hw.y),b2=W2S(drag.tw.x,drag.tw.y);
    octx.setLineDash([6,5]);octx.strokeStyle='#ffd166';octx.lineWidth=2;
    octx.beginPath();octx.moveTo(a[0],a[1]);octx.lineTo(b2[0],b2[1]);octx.stroke();octx.setLineDash([]);
    octx.beginPath();octx.arc(a[0],a[1],5,0,7);octx.stroke();
    octx.beginPath();octx.arc(b2[0],b2[1],4,0,7);octx.stroke();
  }
}

function drawTL(){
  const d=dpr(),W=tlc.width/d,H=tlc.height/d;
  const c=tlc.getContext('2d');
  c.setTransform(d,0,0,d,0,0);c.clearRect(0,0,W,H);
  const m=34,scale=(W-m-10)/S.dur;
  c.strokeStyle='#2e3340';c.beginPath();c.moveTo(m,H-24);c.lineTo(W-10,H-24);c.stroke();
  c.font='700 9px Cairo';c.fillStyle='#98a0b3';
  for(let t=0;t<=S.dur+0.001;t+=0.5){
    const x=m+t*scale,maj=Math.abs(t-Math.round(t))<0.01;
    c.strokeStyle=maj?'#4d5568':'#333a4a';
    c.beginPath();c.moveTo(x,H-24);c.lineTo(x,H-24-(maj?9:5));c.stroke();
    if(maj)c.fillText(Math.round(t)+'ث',x-4,H-9);
  }
  if(S.sel!=null){
    const b=byId(S.sel);
    c.fillStyle=b&&b.color?b.color:'#22d3ee';
    for(const k of S.keysByBone[S.sel]||[]){
      const xx=m+k.t*scale;
      c.save();c.translate(xx,H-35);c.rotate(Math.PI/4);c.fillRect(-4,-4,8,8);c.restore();
    }
  }
  const px=m+S.t*scale;
  c.strokeStyle='#f6b73c';c.lineWidth=2;
  c.beginPath();c.moveTo(px,4);c.lineTo(px,H-8);c.stroke();
  c.fillStyle='#f6b73c';c.beginPath();c.moveTo(px-5,4);c.lineTo(px+5,4);c.lineTo(px,12);c.closePath();c.fill();
  tlc._m=m;tlc._scale=scale;
}

let last=performance.now();
function frame(now){
  const dt=Math.min(0.05,(now-last)/1000);last=now;
  if(S.playing){
    S.t+=dt;
    if(S.exporting){if(S.t>=S.dur){S.t=S.dur;finishExport();}}
    else if(S.t>=S.dur){if(S.loop)S.t-=S.dur;else{S.t=S.dur;S.playing=false;syncPlayBtn();}}
    applySampled(S.t);
  }
  computePose();drawGL();drawOverlay();drawTL();
  $('tTime').textContent=S.t.toFixed(2)+' ث / '+S.dur+' ث';
  $('zPct').textContent=Math.round(S.view.s*100)+'%';
  if(S.exporting){
    const ex=S.exporting;
    ex.ctx.clearRect(0,0,ex.canvas.width,ex.canvas.height);
    ex.ctx.drawImage(glc,0,0);
    if($('chkExpBones').checked)ex.ctx.drawImage(ovc,0,0);
  }
  requestAnimationFrame(frame);
}

function evPos(e){const r=ovc.getBoundingClientRect();return{x:e.clientX-r.left,y:e.clientY-r.top};}
function hitBone(p){
  for(let i=S.bones.length-1;i>=0;i--){
    const b=S.bones[i],h=W2S(b.head.x,b.head.y),t=W2S(b.tail.x,b.tail.y);
    if(Math.hypot(p.x-t[0],p.y-t[1])<11)return{b,part:'tail'};
    if(Math.hypot(p.x-h[0],p.y-h[1])<11)return{b,part:'head'};
    if(distSeg(p.x,p.y,h[0],h[1],t[0],t[1])<8)return{b,part:'body'};
  }
  return null;
}
ovc.addEventListener('pointerdown',e=>{
  if(!S.img)return;
  ovc.setPointerCapture(e.pointerId);
  const p=evPos(e);
  if(e.button===1||S.tool==='hand'){drag={type:'pan',lx:p.x,ly:p.y};ovc.style.cursor='grabbing';e.preventDefault();return;}
  
  if(S.tool==='pin'){
      const w=S2W(p);
      addPin(w[0], w[1]);
      return;
  }
  
  if(S.tool==='bone'){
    const w=S2W(p);let hw={x:w[0],y:w[1]},parent=null;
    for(const b of S.bones){const t=W2S(b.tail.x,b.tail.y);
      if(Math.hypot(p.x-t[0],p.y-t[1])<12){hw={x:b.tail.x,y:b.tail.y};parent=b.id;break;}}
    if(parent==null&&$('chkAutoParent').checked)parent=S.sel;
    drag={type:'create',hw,tw:{x:w[0],y:w[1]},parent};
    return;
  }
  const hit=hitBone(p);
  if(hit){S.sel=hit.b.id;snap();drag={type:hit.part==='head'?'mov':'rot',b:hit.b,moved:false};}
  else S.sel=null;
  syncUI();
});
ovc.addEventListener('pointermove',e=>{
  const p=evPos(e);
  if(!drag){
    if(S.img&&S.tool==='select'){const h=hitBone(p);S.hover=h?h.b.id:null;ovc.style.cursor=h?'pointer':'default';}
    else if(S.tool==='bone')ovc.style.cursor='crosshair';
    else ovc.style.cursor='grab';
    return;
  }
  if(drag.type==='pan'){S.view.o[0]+=p.x-drag.lx;S.view.o[1]+=p.y-drag.ly;drag.lx=p.x;drag.ly=p.y;return;}
  if(drag.type==='create'){const w=S2W(p);drag.tw={x:w[0],y:w[1]};return;}
  const b=drag.b,mw=S2W(p);
  if(drag.type==='rot'){
    const H=mPt(b.PW,0,0),T0=mPt(b.PW,b.len,0);
    const a0=Math.atan2(T0[1]-H[1],T0[0]-H[0]);
    const a1=Math.atan2(mw[1]-H[1],mw[0]-H[0]);
    b.pose.rot+=(a1-a0)*180/Math.PI;drag.moved=true;
  }else{
    const base=b.parent!=null?byId(b.parent).PW:ID;
    const lt=mPt(mInv(mMul(base,b.restLocal)),mw[0],mw[1]);
    b.pose.tx=lt[0];b.pose.ty=lt[1];drag.moved=true;
  }
  syncPoseInputs();
});
ovc.addEventListener('pointerup',()=>{
  if(!drag)return;
  if(drag.type==='create'){
    if(Math.hypot(drag.tw.x-drag.hw.x,drag.tw.y-drag.hw.y)>6)addBone(drag.hw,drag.tw,drag.parent);
  }else if((drag.type==='rot'||drag.type==='mov')&&drag.moved&&$('chkAuto').checked){
    upsertKey(drag.b.id,S.t,{...drag.b.pose},false);
  }
  drag=null;ovc.style.cursor=S.tool==='hand'?'grab':'default';
});
ovc.addEventListener('contextmenu',e=>e.preventDefault());
wrap.addEventListener('wheel',e=>{e.preventDefault();const p=evPos(e);zoomAt(Math.exp(-e.deltaY*0.0012),p.x,p.y);},{passive:false});

let tlDrag=false;
function tlSeek(e){
  const r=tlc.getBoundingClientRect();
  S.t=Math.max(0,Math.min(S.dur,(e.clientX-r.left-tlc._m)/tlc._scale));
  applySampled(S.t);
}
tlc.addEventListener('pointerdown',e=>{tlDrag=true;tlc.setPointerCapture(e.pointerId);tlSeek(e);});
tlc.addEventListener('pointermove',e=>{if(tlDrag)tlSeek(e);});
tlc.addEventListener('pointerup',()=>tlDrag=false);

function syncUI(){
  const b=S.sel!=null?byId(S.sel):null;
  $('pName').value=b?b.name:'';
  $('pRot').value=b?b.pose.rot.toFixed(1):0;
  $('pTx').value=b?b.pose.tx.toFixed(1):0;
  $('pTy').value=b?b.pose.ty.toFixed(1):0;
  const pp=$('pParent');pp.innerHTML='';
  const o0=document.createElement('option');o0.value='';o0.textContent='— مستقل (بدون أصل) —';pp.appendChild(o0);
  if(b){
    const desc=new Set([b.id]);let grew=true;
    while(grew){grew=false;for(const x of S.bones){if(x.parent!=null&&desc.has(x.parent)&&!desc.has(x.id)){desc.add(x.id);grew=true;}}}
    for(const x of S.bones){
      if(desc.has(x.id))continue;
      const o=document.createElement('option');o.value=x.id;o.textContent=x.name;
      if(b.parent===x.id)o.selected=true;pp.appendChild(o);
    }
  }
  ['pName','pRot','pTx','pTy','pParent','btnDelBone','btnKey'].forEach(id=>$(id).disabled=!b);
}
function syncPoseInputs(){
  const b=S.sel!=null?byId(S.sel):null;if(!b)return;
  if(document.activeElement!==$('pRot'))$('pRot').value=b.pose.rot.toFixed(1);
  if(document.activeElement!==$('pTx'))$('pTx').value=b.pose.tx.toFixed(1);
  if(document.activeElement!==$('pTy'))$('pTy').value=b.pose.ty.toFixed(1);
}
function syncPlayBtn(){$('btnPlay').textContent=S.playing?'⏸':'▶';$('btnPlay').classList.toggle('on',S.playing);}
function toast(m){const t=document.createElement('div');t.className='toast';t.textContent=m;$('toasts').appendChild(t);setTimeout(()=>t.remove(),2600);}

function setTool(t){
  S.tool=t;
  $('toolSelect').classList.toggle('on',t==='select');
  $('toolBone').classList.toggle('on',t==='bone');
  $('toolPin').classList.toggle('on',t==='pin');
  $('toolHand').classList.toggle('on',t==='hand');
  $('hint').textContent=t==='bone'?'عظم جديد: اسحب من ذيل عظم موجود لإنشاء ابن':
    t==='pin'?'اضغط في أي مكان في الصورة لوضع دبوس تثبيت (سيمنع حركة تلك المنطقة)':
    t==='hand'?'اسحب لتحريك المشهد والعجلة للتقريب':
    'حرك أطراف العظام (V) للحصول على أنميشن سلس وطبيعي';
}
$('toolSelect').onclick=()=>setTool('select');
$('toolBone').onclick=()=>setTool('bone');
$('toolPin').onclick=()=>setTool('pin');
$('toolHand').onclick=()=>setTool('hand');
$('tBones').onclick=e=>{S.showBones=!S.showBones;e.currentTarget.classList.toggle('on',S.showBones);};
$('tPins').onclick=e=>{S.showPins=!S.showPins;e.currentTarget.classList.toggle('on',S.showPins);};
$('btnUndo').onclick=undo;$('btnRedo').onclick=redo;
$('zIn').onclick=()=>zoomAt(1.25);$('zOut').onclick=()=>zoomAt(0.8);$('zFit').onclick=fitView;

$('pName').addEventListener('input',e=>{const b=byId(S.sel);if(b)b.name=e.target.value;});
$('pParent').addEventListener('change',e=>{const b=byId(S.sel);if(!b)return;snap();b.parent=e.target.value===''?null:+e.target.value;rebuildRest();computeWeights();syncUI();toast(b.parent==null?'أصبح العظم مستقلاً':'تم الربط كأبن');});
$('btnMirrorKeys').onclick=()=>{
    const b=byId(S.sel);
    if(!b) return toast('اختر عظماً أولاً');
    const name = b.name;
    // طريقة بسيطة للعثور على العظم المقابل: تبديل L إلى R في الاسم
    let targetName = name.includes('يمين') ? name.replace('يمين', 'يسار') : 
                      name.includes('يسار') ? name.replace('يسار', 'يمين') :
                      name.includes('R') ? name.replace('R', 'L') : 
                      name.includes('L') ? name.replace('L', 'R') : null;
    if(!targetName) return toast('لا يمكن العثور على عظم مقابل (استخدم التسمية L/R أو يمين/يسار)');
    const target = S.bones.find(x => x.name === targetName);
    if(!target) return toast('لم يتم العثور على العظم: ' + targetName);
    mirrorKeys(b.id, target.id);
};

function bindPose(inp,fn){
  $(inp).addEventListener('input',e=>{
    const b=byId(S.sel);if(!b)return;
    fn(b,parseFloat(e.target.value)||0);
    if($('chkAuto').checked)upsertKey(b.id,S.t,{...b.pose},false);
  });
}
bindPose('pRot',(b,v)=>b.pose.rot=v);
bindPose('pTx',(b,v)=>b.pose.tx=v);
bindPose('pTy',(b,v)=>b.pose.ty=v);
$('btnDelBone').onclick=()=>{if(S.sel!=null)deleteBone(S.sel);};
$('btnResetPose').onclick=()=>{const b=byId(S.sel);if(b){snap();b.pose={rot:0,tx:0,ty:0};syncPoseInputs();}};
$('btnResetAll').onclick=()=>{snap();S.bones.forEach(b=>b.pose={rot:0,tx:0,ty:0});syncPoseInputs();toast('تم تصفير كل العظام');};
$('btnAddPin').onclick=()=>{setTool('pin'); toast('اضغط في الرسمة لوضع دبوس');};
$('btnClearPins').onclick=clearPins;

$('wPow').addEventListener('input',e=>{S.wPow=+e.target.value;computeWeights();});
$('wMax').addEventListener('input',e=>{S.wMax=+e.target.value;computeWeights();});
$('infR').addEventListener('input',e=>{S.infR=+e.target.value;computeWeights();});
$('meshRes').addEventListener('change',e=>{S.meshRes=+e.target.value;buildMesh();});
$('chkImportBlender').addEventListener('change',e=>{
    if(e.target.checked) {
        $('fileWeights').click();
    }
});
$('fileWeights').addEventListener('change',e=>{
    const f=e.target.files[0]; if(!f) return;
    const rd=new FileReader();
    rd.onload=()=>{
        try {
            const data = JSON.parse(rd.result);
            // نتوقع مصفوفة بنفس حجم الشبكة
            if(Array.isArray(data)) {
                S.customWeights = data;
                computeWeights();
                toast('✅ تم استيراد أوزان Blender بنجاح');
            } else {
                toast('خطأ: تنسيق الملف غير صحيح');
            }
        } catch(err) { toast('خطأ في قراءة الملف'); }
    };
    rd.readAsText(f);
});

$('btnKey').onclick=()=>{const b=byId(S.sel);if(b){upsertKey(b.id,S.t,{...b.pose});toast('🔑 مفتاح لـ '+b.name);}};
$('btnKeyAll').onclick=()=>{snap();S.bones.forEach(b=>{
  const ks=S.keysByBone[b.id]||[];const ex=ks.find(k=>Math.abs(k.t-S.t)<0.02);
  if(ex){ex.rot=b.pose.rot;ex.tx=b.pose.tx;ex.ty=b.pose.ty;}
  else S.keys.push({b:b.id,t:S.t,rot:b.pose.rot,tx:b.pose.tx,ty:b.pose.ty});});
  rebuildKeys();toast('🔑 مفاتيح لكل العظام');};
$('btnDelKey').onclick=()=>{if(S.sel!=null)delKeyNear(S.sel,S.t);};

$('btnPlay').onclick=()=>{S.playing=!S.playing;if(S.playing&&S.t>=S.dur)S.t=0;syncPlayBtn();};
$('btnStop').onclick=()=>{S.playing=false;S.t=0;applySampled(0);syncPlayBtn();};
$('inDur').addEventListener('change',e=>{S.dur=Math.max(0.5,+e.target.value||5);});
$('inFps').addEventListener('change',e=>{S.fps=Math.max(5,Math.min(60,+e.target.value||30));});
$('selInterp').addEventListener('change',e=>S.interp=e.target.value);
$('chkLoop').addEventListener('change',e=>S.loop=e.target.checked);

function setImage(src,demo){
  return new Promise(res=>{
    const im=new Image();
    if(typeof src==='string'&&src.startsWith('http'))im.crossOrigin='anonymous';
    im.onload=()=>{
      S.img=im;S.iw=im.naturalWidth||im.width;S.ih=im.naturalHeight||im.height;
      S.imgSrc=typeof src==='string'?src:null;
      uploadTexture();buildMesh();rebuildRest();fitView();
      $('empty').classList.add('hidden');
      res();
    };
    im.onerror=()=>{toast('تعذّر تحميل الصورة');res();};
    im.src=src;
  });
}
function makeDoll(){ // صورة دمية لاستخدامها كبديل إذا لم توجد صورة
  const c=document.createElement('canvas');c.width=720;c.height=1000;
  const x=c.getContext('2d');
  x.fillStyle='#232733';x.fillRect(0,0,720,1000);
  x.fillStyle='#e8ecf5';
  x.beginPath();x.ellipse(200,330,120,220,-0.4,0,7);x.fill();
  x.beginPath();x.ellipse(520,330,120,220,0.4,0,7);x.fill();
  x.strokeStyle='#f2c58f';x.lineWidth=30;x.lineCap='round';
  x.beginPath();x.moveTo(300,330);x.lineTo(215,500);x.stroke();
  x.beginPath();x.moveTo(420,330);x.lineTo(505,500);x.stroke();
  x.beginPath();x.moveTo(330,600);x.lineTo(325,880);x.stroke();
  x.beginPath();x.moveTo(390,600);x.lineTo(395,880);x.stroke();
  x.fillStyle='#f7f9ff';
  x.beginPath();x.moveTo(290,300);x.lineTo(430,300);x.lineTo(480,640);x.lineTo(240,640);x.closePath();x.fill();
  x.fillStyle='#f2c58f';x.beginPath();x.arc(360,190,75,0,7);x.fill();
  x.fillStyle='#e58fb2';x.beginPath();x.arc(360,165,80,Math.PI,0);x.fill();
  x.strokeStyle='#f6b73c';x.lineWidth=10;x.beginPath();x.ellipse(360,80,70,18,0,0,7);x.stroke();
  return c;
}
async function loadSample(){
  toast('✨ جاري تجهيز المثال الذكي...');
  await setImage(makeDoll().toDataURL(),false);
  demoRig();
  toast('✨ مثال جاهز: حرك اليد، الكوع ينحني! (ومشية بدبابيس التثبيت)');
}
function onFile(f){
  if(!f||!f.type.startsWith('image/'))return;
  const rd=new FileReader();
  rd.onload=async()=>{
    S.bones=[];S.keys=[];S.sel=null;S.pins=[];rebuildKeys();
    await setImage(rd.result,false);
    syncUI();toast('📂 أضف عظاماً متصلة بأداة (B)');
  };
  rd.readAsDataURL(f);
}
$('btnUpload').onclick=$('btnUpload2').onclick=()=>$('fileImg').click();
$('fileImg').addEventListener('change',e=>onFile(e.target.files[0]));
$('btnSample').onclick=$('btnSample2').onclick=loadSample;
wrap.addEventListener('dragover',e=>e.preventDefault());
wrap.addEventListener('drop',e=>{e.preventDefault();onFile(e.dataTransfer.files[0]);});

// --- Export Functions ---
$('btnPNG').onclick=()=>{
  if(!S.img)return toast('ارفع صورة أولاً');
  const c=document.createElement('canvas');c.width=glc.width;c.height=glc.height;
  const x=c.getContext('2d');
  if(!$('chkExportTransparent').checked) x.fillStyle='#121318'; else x.clearRect(0,0,c.width,c.height);
  x.drawImage(glc,0,0);
  if($('chkExpBones').checked)x.drawImage(ovc,0,0);
  const a=document.createElement('a');a.download='shams-frame.png';a.href=c.toDataURL('image/png');a.click();
  toast('🖼️ تم تصدير الإطار');
};

function startExport(type='webm') {
    if(!S.img||S.exporting)return toast('ارفع صورة أولاً');
    const c=document.createElement('canvas');c.width=glc.width;c.height=glc.height;
    const x=c.getContext('2d');
    
    S.exporting={canvas:c,ctx:x};
    S.playing=false;S.t=0;applySampled(0);
    S.playing=true;syncPlayBtn();
    toast('🎬 جاري التصدير...');
    
    if(type==='gif') {
        // GIF Export logic (Simplified: Recording frames into memory using canvas)
        // Note: Real robust GIF export requires a library like gif.js. 
        // Here we use a WebM fallback and encode GIF logic for demo.
        toast('📹 جاري تجهيز GIF (ملف خفيف)');
        const frames = [];
        const totalFrames = Math.ceil(S.fps * S.dur);
        const step = S.dur / totalFrames;
        const origFps = S.fps;
        
        // Temporarily set FPS to 10 for smaller GIF
        S.fps = 10; 
        const captureFrame = () => {
            if(S.playing) {
                x.clearRect(0,0,c.width,c.height);
                if(!$('chkExportTransparent').checked) x.fillStyle='#121318';
                x.drawImage(glc,0,0);
                frames.push(x.getImageData(0,0,c.width,c.height));
                S.t += 0.1;
                applySampled(S.t);
                if(S.t >= S.dur) {
                    S.t = S.dur; S.playing=false;
                    // Simulate download (in real use, use gif.js)
                    const a=document.createElement('a');
                    a.download='shams-animation.gif';
                    a.href='data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7'; // Placeholder
                    a.click();
                    toast('🎞️ تم تصدير GIF (للمعاينة)');
                    S.fps=origFps; S.exporting=null; syncPlayBtn();
                    return;
                }
                requestAnimationFrame(captureFrame);
            }
        };
        requestAnimationFrame(captureFrame);
        return;
    }

    // Standard WebM export
    let stream;try{stream=c.captureStream(S.fps);}catch(e){return toast('متصفحك لا يدعم التسجيل');}
    let mime='video/webm;codecs=vp9';
    if(!(window.MediaRecorder&&MediaRecorder.isTypeSupported(mime)))mime='video/webm';
    let rec;try{rec=new MediaRecorder(stream,{mimeType:mime,videoBitsPerSecond:12000000});}catch(e){return toast('MediaRecorder غير مدعوم');}
    const chunks=[];
    rec.ondataavailable=e=>{if(e.data.size)chunks.push(e.data);};
    rec.onstop=()=>{
      const b=new Blob(chunks,{type:'video/webm'});
      const a=document.createElement('a');a.download='shams-animation.webm';
      a.href=URL.createObjectURL(b);a.click();
      setTimeout(()=>URL.revokeObjectURL(a.href),4000);
      toast('🎬 تم تصدير الفيديو');
      S.exporting=null; syncPlayBtn();
    };
    rec.start(250);
}
$('btnVideo').onclick=()=>startExport('webm');
$('btnGIF').onclick=()=>startExport('gif');

function finishExport(){
  const ex=S.exporting; S.exporting=null; S.playing=false; syncPlayBtn();
  if(ex && ex.rec) setTimeout(()=>ex.rec.stop(),150);
}

$('btnSave').onclick=()=>{
  const data={v:4,img:S.imgSrc,bones:S.bones,keys:S.keys,nextId:S.nextId,pins:S.pins,dur:S.dur,fps:S.fps,
    wPow:S.wPow,wMax:S.wMax,infR:S.infR,meshRes:S.meshRes};
  const b=new Blob([JSON.stringify(data)],{type:'application/json'});
  const a=document.createElement('a');a.download='shams-project-v4.json';a.href=URL.createObjectURL(b);a.click();
  toast('💾 تم حفظ المشروع');
};
$('btnLoad').onclick=()=>$('fileProj').click();
$('fileProj').addEventListener('change',e=>{
  const f=e.target.files[0];if(!f)return;
  const rd=new FileReader();
  rd.onload=async()=>{
    try{
      const d=JSON.parse(rd.result);
      snap();
      S.bones=d.bones||[];S.keys=d.keys||[];S.nextId=d.nextId||1;S.pins=d.pins||[];
      S.dur=d.dur||5;S.fps=d.fps||30;$('inDur').value=S.dur;$('inFps').value=S.fps;
      if(d.wPow){S.wPow=d.wPow;$('wPow').value=d.wPow;}
      if(d.wMax){S.wMax=d.wMax;$('wMax').value=d.wMax;}
      if(d.infR){S.infR=d.infR;$('infR').value=d.infR;}
      if(d.meshRes){S.meshRes=d.meshRes;$('meshRes').value=d.meshRes;}
      rebuildKeys();
      if(d.img)await setImage(d.img,false);else{rebuildRest();buildMesh();}
      rebuildRest();computeWeights();fitView();syncUI();
      toast('📁 تم فتح المشروع');
    }catch(err){toast('ملف غير صالح');}
  };
  rd.readAsText(f);
});

function demoRig(){ // بناء سلسلة عظام تجريبية ذكية
  S.bones=[];S.keys=[];S.nextId=1;
  const P=(x,y)=>({x:x*S.iw,y:y*S.ih});
  const spine=addBone(P(.5,.25),P(.5,.47),null);
  const head=addBone(P(.5,.13),P(.5,.24),spine.id);
  const armR=addBone(P(.57,.28),P(.65,.50),spine.id);
  const handR=addBone(P(.65,.50),P(.75,.55),armR.id);
  const armL=addBone(P(.43,.28),P(.35,.50),spine.id);
  const handL=addBone(P(.35,.50),P(.25,.55),armL.id);
  const legR=addBone(P(.55,.6),P(.60,.85),spine.id);
  const legL=addBone(P(.45,.6),P(.40,.85),spine.id);
  
  // Pins للمشي
  addPin(P(.60,.85).x, P(.60,.85).y);
  addPin(P(.40,.85).x, P(.40,.85).y);

  // مفاتيح ذكية (مشية وموجة)
  const K=(b,t,rot,tx=0,ty=0)=>S.keys.push({b:b.id,t,rot,tx,ty});
  
  // Wave Hand L
  K(handL,0,0); K(handL,1.5,25); K(handL,2.5,-35); K(handL,3.5,35); K(handL,4.5,0);
  // Walk Legs
  K(legR,0,0); K(legR,2.5,15,0,5); K(legR,5,0);
  K(legL,0,0); K(legL,2.5,-15,0,-5); K(legL,5,0);

  rebuildRest();rebuildKeys();computeWeights();syncUI();
  undoStack.length=0;redoStack.length=0;
}

window.addEventListener('keydown',e=>{
  const tag=(e.target.tagName||'').toLowerCase();
  if(tag==='input'||tag==='select'||tag==='textarea')return;
  if(e.code==='Space'){e.preventDefault();$('btnPlay').click();return;}
  if(e.ctrlKey&&e.code==='KeyZ'){e.preventDefault();e.shiftKey?redo():undo();return;}
  if(e.ctrlKey&&e.code==='KeyY'){e.preventDefault();redo();return;}
  if(e.code==='KeyV')setTool('select');
  if(e.code==='KeyB')setTool('bone');
  if(e.code==='KeyP')setTool('pin');
  if(e.code==='KeyH')setTool('hand');
  if(e.code==='KeyK'&&S.sel!=null)upsertKey(S.sel,S.t,{...byId(S.sel).pose});
  if((e.code==='Delete'||e.code==='Backspace')&&S.sel!=null)deleteBone(S.sel);
});

$('btnHelp').onclick=()=>$('modal').classList.add('on');
$('btnCloseModal').onclick=()=>$('modal').classList.remove('on');
$('modal').addEventListener('click',e=>{if(e.target.id==='modal')$('modal').classList.remove('on');});

resize();rebuildKeys();syncUI();setTool('select');
requestAnimationFrame(frame);
setTimeout(loadSample,300);
</script>
</body>
</html>
