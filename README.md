<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Simulation Patient Monitor</title>
<style>
:root{--bg:#05090d;--panel:#0d151c;--line:#243440;--muted:#8da0ad;--green:#55f28b;--cyan:#47e5f2;--yellow:#ffd34f;--orange:#ff9f43;--red:#ff4545;--white:#eaf1f5}
*{box-sizing:border-box}body{margin:0;background:#111a21;color:var(--white);font-family:Arial,Helvetica,sans-serif}
.app{max-width:1500px;margin:auto;padding:14px;display:grid;grid-template-columns:minmax(0,1fr) 330px;gap:12px}
.monitor{background:var(--bg);border:2px solid #31424d;border-radius:12px;overflow:hidden;min-width:0;box-shadow:0 10px 35px #0008}
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:10px 14px;background:#101a22;border-bottom:1px solid var(--line);font-size:13px}
.brand{font-weight:700;letter-spacing:1.4px}.simtag{color:var(--yellow);font-weight:bold;border:1px solid #78652c;padding:4px 7px;border-radius:4px}
.status{color:var(--muted);text-align:right}.alarm-banner{display:none;padding:8px 12px;background:#5b1111;color:white;font-weight:bold;text-align:center;letter-spacing:1px;animation:flash 1s infinite}
.alarm-banner.show{display:block}@keyframes flash{50%{background:#a21b1b}}
.vitals{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:6px;padding:9px;background:#070d12}
.vital{background:#0b1319;border:1px solid #1b2b35;border-radius:5px;padding:7px 9px;min-width:0}
.vital .label{font-size:12px;font-weight:bold;letter-spacing:.8px;color:var(--muted)}
.vital .value{font-size:clamp(28px,4vw,52px);font-weight:600;line-height:1.15;white-space:nowrap;font-variant-numeric:tabular-nums}
.vital .unit{font-size:12px;color:var(--muted)}
.green{color:var(--green)}.cyan{color:var(--cyan)}.yellow{color:var(--yellow)}.orange{color:var(--orange)}.red{color:var(--red)}
.wave-area{padding:6px 10px 10px}.wave{position:relative;margin:5px 0 8px;background:#071017;border:1px solid #182b35;border-radius:3px;overflow:hidden}
.wave-head{position:absolute;z-index:2;top:5px;left:8px;font-size:11px;letter-spacing:1px;font-weight:bold;opacity:.9}
canvas{display:block;width:100%;height:105px}.wave.small canvas{height:78px}
.bottom{display:flex;justify-content:space-between;gap:10px;padding:8px 12px;border-top:1px solid var(--line);font-size:11px;color:var(--muted)}
.controls{background:#f4f6f7;color:#1b2931;border-radius:10px;padding:14px;align-self:start}
.controls h2{font-size:18px;margin:0 0 5px}.intro{font-size:12px;color:#596a74;margin:0 0 14px}
.section{border-top:1px solid #d8e0e4;padding-top:12px;margin-top:12px}
.section h3{font-size:13px;text-transform:uppercase;letter-spacing:.7px;margin:0 0 9px;color:#41535d}
.field{display:grid;grid-template-columns:1fr 100px;align-items:center;gap:8px;margin:8px 0;font-size:13px}
input[type=number],select{width:100%;padding:7px;border:1px solid #bdc9cf;border-radius:5px;background:white;color:#15232b;font-size:14px}
button{border:0;border-radius:5px;padding:9px 10px;font-weight:bold;cursor:pointer;background:#203e50;color:white}
button:hover{filter:brightness(1.12)}button.secondary{background:#dce5e9;color:#20323d}button.danger{background:#a92323;color:white}
.actions{display:grid;grid-template-columns:1fr 1fr;gap:7px}.actions button{font-size:12px}
.full{width:100%;margin-top:7px}
.note{font-size:11px;line-height:1.45;color:#61717a;margin-top:12px}
.alarm-list{font-size:12px;line-height:1.6;color:#a92323;min-height:18px}
@media(max-width:900px){.app{grid-template-columns:1fr}.controls{order:2}.vitals{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:480px){.app{padding:5px;gap:7px}.top{font-size:10px;padding:8px}.status{max-width:48%}.vital{padding:6px}.vital .value{font-size:34px}canvas{height:82px}.wave.small canvas{height:65px}}
</style>
</head>
<body>
<div class="app">
<main class="monitor">
  <header class="top">
    <div><div class="brand">SIMULATION MONITOR</div><div style="color:#91a4af;margin-top:4px">PATIENT: SIM PATIENT &nbsp; | &nbsp; BED 01</div></div>
    <div class="status"><div id="clock">--:--:--</div><div id="modeText">MANUAL MODE</div><div class="simtag">SIMULATION ONLY</div></div>
  </header>
  <div id="alarmBanner" class="alarm-banner">⚠ ALARM – CHECK PATIENT</div>
  <section class="vitals">
    <div class="vital"><div class="label">HR · ECG</div><div id="hrDisplay" class="value green">82</div><div class="unit">bpm</div></div>
    <div class="vital"><div class="label">SpO₂</div><div id="spo2Display" class="value cyan">98</div><div class="unit">%</div></div>
    <div class="vital"><div class="label">NIBP</div><div id="bpDisplay" class="value yellow" style="font-size:clamp(25px,3.2vw,42px)">120/80</div><div class="unit">mmHg <span id="mapDisplay"> (MAP 93)</span></div></div>
    <div class="vital"><div class="label">RESP</div><div id="rrDisplay" class="value yellow">16</div><div class="unit">/min</div></div>
    <div class="vital"><div class="label">EtCO₂</div><div id="etco2Display" class="value orange">38</div><div class="unit">mmHg</div></div>
    <div class="vital"><div class="label">NIBP CYCLE</div><div id="bpTime" class="value yellow" style="font-size:25px">--:--</div><div class="unit">Last measurement</div></div>
    <div class="vital"><div class="label">ALARM STATUS</div><div id="alarmStatus" class="value green" style="font-size:24px">NORMAL</div><div class="unit">Simulation alarms</div></div>
    <div class="vital"><div class="label">RHYTHM</div><div id="rhythmDisplay" class="value green" style="font-size:23px">SINUS</div><div class="unit">ECG pattern</div></div>
  </section>
  <section class="wave-area">
    <div class="wave"><div class="wave-head green">ECG · LEAD II</div><canvas id="ecg"></canvas></div>
    <div class="wave"><div class="wave-head cyan">PLETH · SpO₂</div><canvas id="pleth"></canvas></div>
    <div class="wave small"><div class="wave-head yellow">RESP</div><canvas id="resp"></canvas></div>
    <div class="wave small"><div class="wave-head orange">CO₂ · CAPNOGRAPHY</div><canvas id="co2"></canvas></div>
  </section>
  <footer class="bottom"><span>LEAD II &nbsp; FILTER: MONITOR</span><span>DEMO SOFTWARE · NOT FOR CLINICAL USE</span><span id="connection">SIMULATION ACTIVE</span></footer>
</main>

<aside class="controls">
  <h2>Monitor controls</h2><p class="intro">Change readings or run a preset scenario.</p>
  <div class="section" style="border:0;padding:0;margin:0">
    <h3>Operating mode</h3>
    <div class="actions"><button id="manualBtn" class="secondary">Manual</button><button id="autoBtn">Automatic</button></div>
    <label class="field" style="grid-template-columns:1fr"><span>Preset scenario</span>
      <select id="preset"><option value="stable">Stable patient</option><option value="sepsis">Sepsis – deteriorating</option><option value="anaphylaxis">Anaphylaxis</option><option value="respiratory">Respiratory distress</option><option value="svt">SVT</option><option value="arrest">Cardiac arrest</option></select>
    </label>
    <button id="loadPreset" class="full">Load scenario</button>
  </div>
  <div class="section">
    <h3>Patient observations</h3>
    <div class="field"><label for="hr">Heart rate (bpm)</label><input id="hr" type="number" min="0" max="250" value="82"></div>
    <div class="field"><label for="spo2">SpO₂ (%)</label><input id="spo2" type="number" min="0" max="100" value="98"></div>
    <div class="field"><label for="sys">Systolic BP</label><input id="sys" type="number" min="0" max="260" value="120"></div>
    <div class="field"><label for="dia">Diastolic BP</label><input id="dia" type="number" min="0" max="180" value="80"></div>
    <div class="field"><label for="rr">Respiratory rate</label><input id="rr" type="number" min="0" max="80" value="16"></div>
    <div class="field"><label for="etco2">EtCO₂ (mmHg)</label><input id="etco2" type="number" min="0" max="100" value="38"></div>
    <div class="field"><label for="rhythm">ECG rhythm</label><select id="rhythm"><option value="sinus">Sinus rhythm</option><option value="af">Atrial fibrillation</option><option value="svt">SVT</option><option value="vt">Ventricular tachycardia</option><option value="vf">Ventricular fibrillation</option><option value="asystole">Asystole</option></select></div>
    <button id="apply" class="full">Apply observations</button>
  </div>
  <div class="section">
    <h3>Scenario progression</h3>
    <div class="actions"><button id="play">▶ Start progression</button><button id="pause" class="secondary">Ⅱ Pause</button></div>
    <p class="note">Automatic progression changes observations over time for demonstration. You can pause at any point.</p>
  </div>
  <div class="section">
    <h3>Alarms</h3>
    <div class="field"><label for="alarmSound">Audible alarm</label><select id="alarmSound"><option value="on">On</option><option value="off">Off</option></select></div>
    <div class="actions"><button id="silence" class="secondary">Silence 30 sec</button><button id="testAlarm" class="danger">Test alarm</button></div>
    <div id="alarmMessages" class="alarm-list" aria-live="polite">No active alarms</div>
  </div>
  <div class="section">
    <h3>Blood pressure</h3>
    <button id="bpCycle" class="full">Take NIBP measurement</button>
    <p class="note">NIBP is a displayed simulated measurement, not a live waveform.</p>
  </div>
  <p class="note"><b>Important:</b> This application is for education and simulation only. It is not a medical device and must never be used to monitor real patients.</p>
</aside>
</div>
<script>
const $=id=>document.getElementById(id);
let state={hr:82,spo2:98,sys:120,dia:80,rr:16,etco2:38,rhythm:'sinus'};
let auto=false,progress=false,step=0,silencedUntil=0,testUntil=0,lastBP='--:--',audioCtx=null;
const presets={
 stable:{hr:82,spo2:98,sys:120,dia:80,rr:16,etco2:38,rhythm:'sinus'},
 sepsis:{hr:126,spo2:94,sys:88,dia:52,rr:29,etco2:29,rhythm:'sinus'},
 anaphylaxis:{hr:138,spo2:88,sys:76,dia:42,rr:32,etco2:25,rhythm:'sinus'},
 respiratory:{hr:116,spo2:86,sys:138,dia:84,rr:34,etco2:55,rhythm:'sinus'},
 svt:{hr:188,spo2:96,sys:102,dia:68,rr:24,etco2:34,rhythm:'svt'},
 arrest:{hr:0,spo2:0,sys:0,dia:0,rr:0,etco2:0,rhythm:'vf'}
};
function clamp(v,min,max){return Math.max(min,Math.min(max,Number(v)||0))}
function syncInputs(){for(const k of ['hr','spo2','sys','dia','rr','etco2'])$(k).value=state[k];$('rhythm').value=state.rhythm}
function applyState(){state.hr=clamp(state.hr,0,250);state.spo2=clamp(state.spo2,0,100);state.sys=clamp(state.sys,0,260);state.dia=clamp(state.dia,0,180);state.rr=clamp(state.rr,0,80);state.etco2=clamp(state.etco2,0,100);
$('hrDisplay').textContent=state.hr;$('spo2Display').textContent=state.spo2;$('bpDisplay').textContent=state.sys+'/'+state.dia;$('rrDisplay').textContent=state.rr;$('etco2Display').textContent=state.etco2;
$('mapDisplay').textContent=' (MAP '+Math.round((state.sys+2*state.dia)/3)+')';$('rhythmDisplay').textContent=state.rhythm.toUpperCase();syncInputs();checkAlarms()}
function readInputs(){for(const k of ['hr','spo2','sys','dia','rr','etco2'])state[k]=clamp($(k).value,0,{hr:250,spo2:100,sys:260,dia:180,rr:80,etco2:100}[k]);state.rhythm=$('rhythm').value;applyState()}
function checkAlarms(){let a=[];if(state.hr>140)a.push('HIGH HR');if(state.hr>0&&state.hr<45)a.push('LOW HR');if(state.spo2<90)a.push('LOW SpO₂');if(state.sys>0&&state.sys<90)a.push('LOW BP');if(state.rr>30)a.push('HIGH RESP');if(state.rr>0&&state.rr<8)a.push('LOW RESP');if(state.etco2>50)a.push('HIGH EtCO₂');if(state.etco2>0&&state.etco2<20)a.push('LOW EtCO₂');if(state.rhythm==='vf'||state.rhythm==='asystole'||state.rhythm==='vt')a.push('ABNORMAL RHYTHM');if(Date.now()<testUntil)a.push('ALARM TEST');$('alarmMessages').textContent=a.length?a.join(' · '):'No active alarms';$('alarmBanner').classList.toggle('show',a.length>0);$('alarmStatus').textContent=a.length?'ALARM':'NORMAL';$('alarmStatus').className='value '+(a.length?'red':'green');if(!a.length)$('alarmStatus').style.fontSize='24px';else $('alarmStatus').style.fontSize='24px';if(a.length&&$('alarmSound').value==='on'&&Date.now()>silencedUntil)beep()}
let lastBeep=0;function beep(){if(Date.now()-lastBeep<1700)return;lastBeep=Date.now();try{audioCtx=audioCtx||new(window.AudioContext||window.webkitAudioContext)();let o=audioCtx.createOscillator(),g=audioCtx.createGain();o.connect(g);g.connect(audioCtx.destination);o.frequency.value=880;g.gain.value=.045;o.start();o.stop(audioCtx.currentTime+.13)}catch(e){}}
function setPreset(name){state={...presets[name]};applyState()}
$('apply').onclick=()=>{readInputs();auto=false;progress=false;setMode()};
$('loadPreset').onclick=()=>{setPreset($('preset').value);auto=true;progress=false;setMode()};
function setMode(){$('modeText').textContent=auto?'AUTOMATIC MODE':'MANUAL MODE';$('manualBtn').className=auto?'secondary':'';$('autoBtn').className=auto?'':'secondary'}
$('manualBtn').onclick=()=>{auto=false;progress=false;setMode()};
$('autoBtn').onclick=()=>{auto=true;setMode()};
$('play').onclick=()=>{progress=true;auto=true;step=0;setMode()};
$('pause').onclick=()=>{progress=false};
$('silence').onclick=()=>{silencedUntil=Date.now()+30000};
$('testAlarm').onclick=()=>{testUntil=Date.now()+5000;checkAlarms()};
$('bpCycle').onclick=()=>{lastBP=new Date().toLocaleTimeString([],{hour:'2-digit',minute:'2-digit'});$('bpTime').textContent=lastBP};
function progression(){if(!progress)return;step++;if(step===1){state.hr+=12;state.rr+=3;state.spo2-=1}if(step===2){state.sys-=12;state.dia-=8;state.etco2-=3}if(step===3){state.hr+=10;state.spo2-=3;state.rr+=4}if(step===4){state.sys-=15;state.dia-=8;state.etco2-=5}if(step>=5){progress=false}applyState()}
setInterval(progression,7000);
setInterval(()=>{$('clock').textContent=new Date().toLocaleTimeString();checkAlarms()},1000);
$('preset').addEventListener('change',()=>{});
const canvases={};let phase=0;
function setupCanvas(id){let c=$(id),ctx=c.getContext('2d');canvases[id]={c,ctx};resize(c);window.addEventListener('resize',()=>resize(c))}
function resize(c){let r=c.getBoundingClientRect(),d=window.devicePixelRatio||1;c.width=Math.max(1,Math.floor(r.width*d));c.height=Math.max(1,Math.floor(r.height*d))}
['ecg','pleth','resp','co2'].forEach(setupCanvas);
function ecgY(x,w,h){let bpm=state.hr;if(!bpm||state.rhythm==='asystole')return h*.5;let period=w*(60/Math.max(35,bpm))/2.8;let t=((x+phase*2)%period)/period;let y=0;if(state.rhythm==='vf')return h*.5+Math.sin(x*.16+phase)*h*.18+Math.sin(x*.39+phase*1.7)*h*.1;if(state.rhythm==='vt')return h*.5+Math.sin(t*Math.PI*2)*h*.32;if(state.rhythm==='af')return h*.5+Math.sin(t*Math.PI*2)*h*.05+(t>.48&&t<.55?-h*.35:0);if(t<.12)y=-.08*Math.sin(t/.12*Math.PI);else if(t>.22&&t<.27)y=.08;else if(t>=.27&&t<.31)y=-.42*(t-.27)/.04;else if(t>=.31&&t<.36)y=.65*(1-Math.abs((t-.335)/.025));else if(t>=.36&&t<.41)y=-.42*(1-(t-.36)/.05);else if(t>.58&&t<.78)y=-.13*Math.sin((t-.58)/.2*Math.PI);return h*.5-y*h}
function plethY(x,w,h){let p=(x+phase*1.4)%(w*(60/Math.max(35,state.hr)))/ (w*(60/Math.max(35,state.hr)));let v=p<.18?p/.18:p<.28?1-(p-.18)/.1*.55:p<.65?.45-(p-.28)/.37*.35:.1;return h*.88-v*h*.72}
function respY(x,w,h){let p=(x+phase*.35)/(w)*Math.max(1,state.rr/10);return h*.5-Math.sin(p*Math.PI*2)*h*.28}
function co2Y(x,w,h){let p=((x+phase*.7)/w*Math.max(1,state.rr/10))%1;let v=p<.12?0:p<.2?(p-.12)/.08*.72:p<.7?.72:p<.82?.72*(1-(p-.7)/.12):0;return h*.88-v*h*.72}
function draw(id,color,fn){let {c,ctx}=canvases[id],w=c.width,h=c.height;ctx.clearRect(0,0,w,h);ctx.strokeStyle='#142a31';ctx.lineWidth=1;for(let x=0;x<w;x+=w/10){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,h);ctx.stroke()}for(let y=0;y<h;y+=h/4){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(w,y);ctx.stroke()}ctx.strokeStyle=color;ctx.lineWidth=2*(window.devicePixelRatio||1);ctx.shadowColor=color;ctx.shadowBlur=4;ctx.beginPath();for(let x=0;x<w;x+=2){let y=fn(x,w,h);if(x===0)ctx.moveTo(x,y);else ctx.lineTo(x,y)}ctx.stroke();ctx.shadowBlur=0}
function animate(){phase+=2;draw('ecg','#55f28b',ecgY);draw('pleth','#47e5f2',plethY);draw('resp','#ffd34f',respY);draw('co2','#ff9f43',co2Y);requestAnimationFrame(animate)}
applyState();setMode();animate();
</script>
</body>
</html>
