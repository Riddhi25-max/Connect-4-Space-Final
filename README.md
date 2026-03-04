<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover"/>
  <title>Connect 4 Space</title>
  <link rel="preconnect" href="https://fonts.googleapis.com"/>
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Exo+2:wght@400;600;700&display=swap" rel="stylesheet"/>
  <style>
    *,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
    html,body{width:100%;height:100%;overflow:hidden;background:#000;}
    #root{width:100%;height:100%;}
  </style>
</head>
<body>
  <div id="root"></div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
  <script>
const { useState, useEffect, useCallback, useMemo, useRef } = React;

// Galaxy background is now CSS-based


// --- Audio Engine -------------------------------------------------------------
class AudioEngine {
  constructor() {
    this.ctx = null;
    this.masterMusic = null;
    this.masterSfx = null;
    this.musicVol = 0.85;
    this.sfxVol = 0.9;
    this.musicNodes = [];
    this.musicType = null;
    this._homeArpTimer = null;
    this._gameTimer = null;
    window.addEventListener("beforeunload", () => this.destroy());
    window.addEventListener("pagehide", () => this.destroy());
    document.addEventListener("visibilitychange", () => {
      if (document.hidden) { this._suspendCtx(); } else { this._resumeCtx(); }
    });
  }

  _initCtx() {
    if (this.ctx) return this.ctx;
    this.ctx = new (window.AudioContext || window.webkitAudioContext)();
    this.masterMusic = this.ctx.createGain();
    this.masterSfx   = this.ctx.createGain();
    this.masterMusic.gain.value = this.musicVol;
    this.masterSfx.gain.value   = this.sfxVol;
    this.masterMusic.connect(this.ctx.destination);
    this.masterSfx.connect(this.ctx.destination);
    return this.ctx;
  }

  _ctx() { return this._initCtx(); }
  _suspendCtx() { if (this.ctx && this.ctx.state === "running") this.ctx.suspend().catch(()=>{}); }
  _resumeCtx()  { if (this.ctx && this.ctx.state === "suspended") this.ctx.resume().catch(()=>{}); }

  unlock() {
    const ctx = this._initCtx();
    if (ctx.state === "suspended") {
      ctx.resume().then(() => {
        if (!this.musicType) this.playHomeMusic();
      }).catch(()=>{});
    } else if (ctx.state === "running") {
      if (!this.musicType) this.playHomeMusic();
    }
  }

  destroy() {
    this.stopMusic();
    if (this.ctx) {
      try { this.ctx.close(); } catch(e) {}
      this.ctx = null;
    }
  }

  setMusicVol(v) {
    this.musicVol = v;
    if (this.masterMusic) this.masterMusic.gain.setTargetAtTime(v, this._ctx().currentTime, 0.05);
  }

  setSfxVol(v) {
    this.sfxVol = v;
    if (this.masterSfx) this.masterSfx.gain.setTargetAtTime(v, this._ctx().currentTime, 0.05);
  }

  stopMusic() {
    if (this._homeArpTimer) { clearTimeout(this._homeArpTimer); this._homeArpTimer = null; }
    if (this._gameTimer)    { clearTimeout(this._gameTimer);    this._gameTimer    = null; }
    this.musicNodes.forEach(n => { try { n.stop(); } catch(e) {} });
    this.musicNodes = [];
    this.musicType = null;
  }

  playHomeMusic() {
    if (this.musicType === "home") return;
    this.stopMusic();
    this.musicType = "home";
    const ctx = this._ctx();
    const freqs = [73.4, 87.3, 110, 130.8, 146.8, 174.6, 220, 261.6];
    freqs.forEach((f, i) => {
      const osc = ctx.createOscillator();
      const g = ctx.createGain();
      const filt = ctx.createBiquadFilter();
      osc.type = i % 3 === 0 ? "sine" : i % 3 === 1 ? "triangle" : "sine";
      osc.frequency.value = f;
      osc.detune.setValueAtTime(-8 + i * 2, ctx.currentTime);
      osc.detune.linearRampToValueAtTime(8 - i * 2, ctx.currentTime + 12 + i * 3);
      filt.type = "lowpass";
      filt.frequency.value = 900;
      filt.Q.value = 1.2;
      g.gain.setValueAtTime(0, ctx.currentTime);
      g.gain.linearRampToValueAtTime(0.18 - i * 0.012, ctx.currentTime + 2.5 + i * 0.4);
      osc.connect(filt);
      filt.connect(g);
      g.connect(this.masterMusic);
      osc.start();
      this.musicNodes.push(osc);
    });
    this._scheduleHomeArp();
  }

  _scheduleHomeArp() {
    if (this.musicType !== "home") return;
    const ctx = this._ctx();
    const scale = [293.7, 349.2, 392, 440, 523.3, 587.3];
    let t = ctx.currentTime + 0.1;
    scale.forEach((f, i) => {
      const osc = ctx.createOscillator();
      const g = ctx.createGain();
      osc.type = "sine";
      osc.frequency.value = f;
      g.gain.setValueAtTime(0, t + i * 0.55);
      g.gain.linearRampToValueAtTime(0.16, t + i * 0.55 + 0.08);
      g.gain.exponentialRampToValueAtTime(0.001, t + i * 0.55 + 1.2);
      osc.connect(g);
      g.connect(this.masterMusic);
      osc.start(t + i * 0.55);
      osc.stop(t + i * 0.55 + 1.4);
      this.musicNodes.push(osc);
    });
    const loopDelay = (scale.length * 0.55 + 4.5) * 1000;
    this._homeArpTimer = setTimeout(() => this._scheduleHomeArp(), loopDelay);
  }

  playGameMusic() {
    if (this.musicType === "game") return;
    this.stopMusic();
    this.musicType = "game";
    const ctx = this._ctx();
    [55, 82.4, 110].forEach((f, i) => {
      const osc = ctx.createOscillator();
      const g = ctx.createGain();
      osc.type = "sawtooth";
      osc.frequency.value = f;
      const filt = ctx.createBiquadFilter();
      filt.type = "lowpass";
      filt.frequency.value = 300 + i * 80;
      filt.Q.value = 2;
      g.gain.value = 0.13 - i * 0.022;
      osc.connect(filt);
      filt.connect(g);
      g.connect(this.masterMusic);
      osc.start();
      this.musicNodes.push(osc);
    });
    this._scheduleGameBeat(ctx.currentTime);
  }

  _scheduleGameBeat(startT) {
    if (this.musicType !== "game") return;
    const ctx = this._ctx();
    const bpm = 108;
    const beat = 60 / bpm;
    const pattern = [220, 0, 293.7, 0, 349.2, 220, 0, 392];
    for (let i = 0; i < 16; i++) {
      const f = pattern[i % pattern.length];
      if (!f) continue;
      const osc = ctx.createOscillator();
      const g = ctx.createGain();
      osc.type = "triangle";
      osc.frequency.value = f * (i > 7 ? 1.5 : 1);
      const t = startT + i * beat;
      g.gain.setValueAtTime(0, t);
      g.gain.linearRampToValueAtTime(0.18, t + 0.02);
      g.gain.exponentialRampToValueAtTime(0.001, t + beat * 0.7);
      osc.connect(g);
      g.connect(this.masterMusic);
      osc.start(t);
      osc.stop(t + beat * 0.9);
      this.musicNodes.push(osc);
    }
    const loopMs = 16 * beat * 1000;
    this._gameTimer = setTimeout(() => {
      if (this.musicType === "game") this._scheduleGameBeat(ctx.currentTime);
    }, loopMs - 100);
  }

  _sfx(fn) {
    try { fn(this._ctx(), this.masterSfx); } catch(e) {}
  }

  playDrop() {
    this._sfx((ctx, dest) => {
      const osc = ctx.createOscillator();
      const g = ctx.createGain();
      osc.type = "sine";
      osc.frequency.setValueAtTime(520, ctx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(180, ctx.currentTime + 0.18);
      g.gain.setValueAtTime(0.75, ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.22);
      osc.connect(g); g.connect(dest);
      osc.start(); osc.stop(ctx.currentTime + 0.25);
    });
  }

  playHover() {
    this._sfx((ctx, dest) => {
      const osc = ctx.createOscillator();
      const g = ctx.createGain();
      osc.type = "sine";
      osc.frequency.value = 880;
      g.gain.setValueAtTime(0.55, ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.07);
      osc.connect(g); g.connect(dest);
      osc.start(); osc.stop(ctx.currentTime + 0.08);
    });
  }

  playWin() {
    this._sfx((ctx, dest) => {
      const notes = [523.3, 659.3, 784, 1046.5];
      notes.forEach((f, i) => {
        const osc = ctx.createOscillator();
        const g = ctx.createGain();
        osc.type = "triangle";
        osc.frequency.value = f;
        const t = ctx.currentTime + i * 0.14;
        g.gain.setValueAtTime(0, t);
        g.gain.linearRampToValueAtTime(0.75, t + 0.04);
        g.gain.exponentialRampToValueAtTime(0.001, t + 0.55);
        osc.connect(g); g.connect(dest);
        osc.start(t); osc.stop(t + 0.6);
      });
    });
  }

  playDraw() {
    this._sfx((ctx, dest) => {
      [392, 370, 349, 330].forEach((f, i) => {
        const osc = ctx.createOscillator();
        const g = ctx.createGain();
        osc.type = "sine";
        osc.frequency.value = f;
        const t = ctx.currentTime + i * 0.12;
        g.gain.setValueAtTime(0.55, t);
        g.gain.exponentialRampToValueAtTime(0.001, t + 0.35);
        osc.connect(g); g.connect(dest);
        osc.start(t); osc.stop(t + 0.4);
      });
    });
  }

  playClick() {
    this._sfx((ctx, dest) => {
      const buf = ctx.createBuffer(1, ctx.sampleRate * 0.04, ctx.sampleRate);
      const d = buf.getChannelData(0);
      for (let i = 0; i < d.length; i++) d[i] = (Math.random() * 2 - 1) * Math.exp(-i / (d.length * 0.3));
      const src = ctx.createBufferSource();
      const g = ctx.createGain();
      const filt = ctx.createBiquadFilter();
      filt.type = "bandpass"; filt.frequency.value = 1800; filt.Q.value = 0.8;
      src.buffer = buf;
      g.gain.value = 0.65;
      src.connect(filt); filt.connect(g); g.connect(dest);
      src.start();
    });
  }

}

const audio = new AudioEngine();

// --- Pre-computed star data ---------------------------------------------------
const BOARD_BG_STARS = Array.from({length:55},(_,i)=>({
  x:(Math.sin(i*7.3)*.5+.5)*96+2, y:(Math.cos(i*5.1)*.5+.5)*96+2,
  r:Math.abs(Math.sin(i*3.7))*.85+.28, op:Math.abs(Math.cos(i*4.1))*.32+.07,
  tw:2+Math.abs(Math.sin(i*2.3))*3, dl:Math.abs(Math.cos(i*6.7))*4,
}));
const STAR_FIELD_DATA = Array.from({length:220},(_,i)=>({
  x:(Math.sin(i*127.1+1.3)*.5+.5)*100, y:(Math.cos(i*311.7+2.1)*.5+.5)*100,
  r:Math.abs(Math.sin(i*73.3))*1.5+.25, op:Math.abs(Math.cos(i*59.9))*.55+.35,
  tw:2.5+Math.abs(Math.sin(i*41.1))*4, dl:Math.abs(Math.cos(i*83.7))*5,
  col:i%14===0?"#ffe8c0":i%19===0?"#c8d8ff":i%23===0?"#ffd0d0":"white",
}));
const BRIGHT_STAR_DATA = Array.from({length:18},(_,i)=>({
  x:(Math.sin(i*223.9+5.1)*.5+.5)*96+2, y:(Math.cos(i*179.3+3.7)*.5+.5)*96+2,
  r:1.4+Math.abs(Math.sin(i*61.1))*.8, op:.7+Math.abs(Math.cos(i*43.3))*.3,
  tw:1.8+Math.abs(Math.sin(i*37.7))*2, dl:Math.abs(Math.cos(i*97.1))*3,
  col:i%3===0?"#fff8e8":i%3===1?"#e8eeff":"white",
}));

// --- Star Field ---------------------------------------------------------------
function StarField() {
  return (
    React.createElement("svg",{style:{position:"absolute",inset:0,width:"100%",height:"100%",pointerEvents:"none"}},STAR_FIELD_DATA.map((s,i)=>(
        React.createElement("circle",{key:i,cx:`${s.x}%`,cy:`${s.y}%`,r:s.r,fill:s.col,opacity:s.op,style:{animation:`twinkle ${s.tw}s ease-in-out ${s.dl}s infinite alternate`}})
      )),BRIGHT_STAR_DATA.map((s,i)=>(
        React.createElement("g",{key:`b${i}`},React.createElement("circle",{cx:`${s.x}%`,cy:`${s.y}%`,r:s.r*1.8,fill:s.col,opacity:.12}),React.createElement("circle",{cx:`${s.x}%`,cy:`${s.y}%`,r:s.r,fill:s.col,opacity:s.op,style:{animation:`twinkle ${s.tw}s ease-in-out ${s.dl}s infinite alternate`}}),React.createElement("line",{x1:`${s.x-.5}%`,y1:`${s.y}%`,x2:`${s.x+.5}%`,y2:`${s.y}%`,stroke:s.col,strokeWidth:".5",opacity:".35"}),React.createElement("line",{x1:`${s.x}%`,y1:`${s.y-.7}%`,x2:`${s.x}%`,y2:`${s.y+.7}%`,stroke:s.col,strokeWidth:".5",opacity:".35"}))
      )))
  );
}

// --- Star Cell ----------------------------------------------------------------
const CELL_RING_BASE = Array.from({length:24},(_,i)=>{
  const a=(i/24)*Math.PI*2;
  const isBright=i%6===0;
  return{a,
    jx:Math.sin(i*31.7)*0.6, jy:Math.cos(i*17.3)*0.6,
    r:isBright?1.4:i%3===0?0.85:0.5,
    op:isBright?1.0:i%3===0?0.72:0.44,
    tw:1.8+Math.abs(Math.sin(i*0.9))*2.4,
    dl:Math.abs(Math.cos(i*1.3))*3.5,
    col:i%6===0?"#fff8c0":i%9===0?"#c8d8ff":"white"};
});
function StarCell({ size, seed }) {
  const ring = useMemo(()=>CELL_RING_BASE.map(b=>{
    const rad=size/2-1.5;
    return{...b, bx:size/2+rad*Math.cos(b.a)+b.jx, by:size/2+rad*Math.sin(b.a)+b.jy};
  }),[size]);
  const pts = useMemo(()=>Array.from({length:4},(_,i)=>({
    x:((Math.sin(seed*7.3+i*31.7)*.5+.5)*68+16),
    y:((Math.cos(seed*5.1+i*23.4)*.5+.5)*68+16),
    r:Math.abs(Math.sin(seed*3.7+i*17.1))*.6+.28,
    op:Math.abs(Math.cos(seed*4.1+i*29.3))*.3+.45,
    tw:2+Math.abs(Math.sin(seed*2.3+i*11.9))*3,
    dl:Math.abs(Math.cos(seed*6.7+i*7.8))*4,
  })),[seed]);
  return (
    React.createElement("svg",{width:size,height:size,viewBox:`0 0 ${size} ${size}`,style:{position:"absolute",inset:0,pointerEvents:"none"}},
      ring.map((b,i)=>React.createElement("circle",{key:i,cx:b.bx,cy:b.by,r:b.r,fill:b.col,opacity:b.op,
        style:{animation:`twinkle ${b.tw}s ease-in-out ${b.dl}s infinite alternate`}})),
      pts.map((s,i)=>React.createElement("circle",{key:`s${i}`,cx:`${s.x}%`,cy:`${s.y}%`,r:s.r,fill:"white",opacity:s.op,
        style:{animation:`twinkle ${s.tw}s ease-in-out ${s.dl}s infinite alternate`}}))
    )
  );
}

// --- Backgrounds & Celestials -------------------------------------------------
function GalaxyBackground() {
  return React.createElement("div",{style:{position:"absolute",inset:0,overflow:"hidden",background:"#00000a"}},
    // Deep space base
    React.createElement("div",{style:{position:"absolute",inset:0,background:"radial-gradient(ellipse at 50% 60%, #0a0025 0%, #020010 45%, #000008 100%)"}}),
    // Milky Way band - main glow
    React.createElement("div",{style:{position:"absolute",inset:0,background:"linear-gradient(108deg, transparent 10%, rgba(60,20,120,0.18) 28%, rgba(120,60,200,0.32) 40%, rgba(160,100,255,0.22) 48%, rgba(120,60,200,0.28) 56%, rgba(60,20,120,0.16) 68%, transparent 85%)"}}),
    // Milky Way band - bright core
    React.createElement("div",{style:{position:"absolute",inset:0,background:"linear-gradient(108deg, transparent 30%, rgba(200,160,255,0.06) 38%, rgba(255,220,255,0.12) 44%, rgba(220,180,255,0.16) 48%, rgba(255,220,255,0.12) 52%, rgba(200,160,255,0.06) 58%, transparent 66%)"}}),
    // Nebula clouds
    React.createElement("div",{style:{position:"absolute",left:"5%",top:"15%",width:"35%",height:"40%",background:"radial-gradient(ellipse, rgba(80,20,160,0.22) 0%, rgba(40,0,100,0.10) 50%, transparent 75%)",borderRadius:"50%",transform:"rotate(-15deg)"}}),
    React.createElement("div",{style:{position:"absolute",right:"8%",top:"30%",width:"30%",height:"35%",background:"radial-gradient(ellipse, rgba(20,40,140,0.18) 0%, rgba(10,20,80,0.08) 50%, transparent 75%)",borderRadius:"50%",transform:"rotate(20deg)"}}),
    React.createElement("div",{style:{position:"absolute",left:"40%",bottom:"10%",width:"40%",height:"30%",background:"radial-gradient(ellipse, rgba(100,30,180,0.15) 0%, rgba(50,10,100,0.07) 50%, transparent 75%)",borderRadius:"50%"}}),
    // Dust lanes
    React.createElement("div",{style:{position:"absolute",inset:0,background:"linear-gradient(108deg, transparent 36%, rgba(0,0,0,0.25) 42%, transparent 46%, rgba(0,0,0,0.15) 50%, transparent 54%)"}}),
    // Star field overlay
    React.createElement(StarField,null)
  );
}

function SpaceBackground({ bgKey }) {
  if (bgKey === "Galaxy") return (
    React.createElement(GalaxyBackground,null)
  );
  return (
    React.createElement("div",{style:{position:"absolute",inset:0,overflow:"hidden",background:"linear-gradient(160deg,#000008 0%,#03001a 50%,#000008 100%)"}},React.createElement(StarField,null),React.createElement(MiniAstronaut,{id:"a1",x:"12%",y:"14%",scale:0.38,rotate:-18,floatDur:7.2,floatDelay:0,rotateDur:22}),React.createElement(MiniAstronaut,{id:"a2",x:"78%",y:"8%",scale:0.28,rotate:12,floatDur:9.0,floatDelay:1.5,rotateDur:30}),React.createElement(MiniAstronaut,{id:"a3",x:"82%",y:"68%",scale:0.44,rotate:6,floatDur:8.1,floatDelay:0.8,rotateDur:26}),React.createElement(MiniAstronaut,{id:"a4",x:"6%",y:"72%",scale:0.32,rotate:-8,floatDur:6.8,floatDelay:2.2,rotateDur:35}),React.createElement("svg",{viewBox:"0 0 400 400",style:{position:"absolute",right:"-8%",bottom:"-18%",width:"clamp(160px,36vw,280px)",height:"clamp(160px,36vw,280px)",pointerEvents:"none",opacity:0.7}},React.createElement("defs",null,React.createElement("radialGradient",{id:"mEarth",cx:"36%",cy:"28%",r:"70%"},React.createElement("stop",{offset:"0%",stopColor:"#8ed4f8"}),React.createElement("stop",{offset:"30%",stopColor:"#1a72cc"}),React.createElement("stop",{offset:"70%",stopColor:"#0a2888"}),React.createElement("stop",{offset:"100%",stopColor:"#040e32"})),React.createElement("radialGradient",{id:"mAtmo",cx:"50%",cy:"50%",r:"50%"},React.createElement("stop",{offset:"74%",stopColor:"transparent"}),React.createElement("stop",{offset:"90%",stopColor:"rgba(90,170,255,0.45)"}),React.createElement("stop",{offset:"100%",stopColor:"transparent"})),React.createElement("clipPath",{id:"mEarthClip"},React.createElement("circle",{cx:"200",cy:"200",r:"165"}))),React.createElement("circle",{cx:"200",cy:"200",r:"165",fill:"url(#mEarth)"}),React.createElement("g",{clipPath:"url(#mEarthClip)"},React.createElement("ellipse",{cx:"155",cy:"155",rx:"42",ry:"32",fill:"rgba(30,115,30,0.78)"}),React.createElement("ellipse",{cx:"215",cy:"185",rx:"30",ry:"22",fill:"rgba(30,115,30,0.70)"}),React.createElement("ellipse",{cx:"245",cy:"225",rx:"24",ry:"18",fill:"rgba(30,115,30,0.64)"}),React.createElement("ellipse",{cx:"160",cy:"100",rx:"60",ry:"14",fill:"rgba(255,255,255,0.42)"}),React.createElement("ellipse",{cx:"210",cy:"145",rx:"48",ry:"12",fill:"rgba(255,255,255,0.32)"}),React.createElement("ellipse",{cx:"190",cy:"240",rx:"65",ry:"14",fill:"rgba(255,255,255,0.28)"})),React.createElement("circle",{cx:"200",cy:"200",r:"165",fill:"url(#mAtmo)"}),React.createElement("circle",{cx:"200",cy:"200",r:"168",fill:"none",stroke:"rgba(100,185,255,0.30)",strokeWidth:"7"})),React.createElement("div",{style:{position:"absolute",top:"-6%",right:"-4%",width:"clamp(120px,28vw,220px)",height:"clamp(120px,28vw,220px)",
        borderRadius:"50%",background:"radial-gradient(circle,rgba(255,240,180,0.22) 0%,rgba(255,200,80,0.06) 50%,transparent 70%)",
        pointerEvents:"none"}}))
  );
}

// --- Mini Astronaut Component -----------------------------------------------
function MiniAstronaut({ id, x, y, scale, rotate, floatDur, floatDelay, rotateDur }) {
  const animName = `float_${id}`;
  const rotName  = `slowrot_${id}`;
  const kf = `
    @keyframes ${animName} {
      0%,100%{transform:translate(0px,-10px) rotate(${rotate}deg);}
      50%{transform:translate(4px,10px) rotate(${rotate+4}deg);}
    }
    @keyframes ${rotName} {
      from{transform:rotate(${rotate}deg);}
      to{transform:rotate(${rotate+360}deg);}
    }
  `;
  const W=120, H=200;
  return (
    React.createElement(React.Fragment,null,React.createElement("style",null,kf),React.createElement("div",{style:{
        position:"absolute", left:x, top:y,
        width: W*scale, height: H*scale,
        transform:`rotate(${rotate}deg)`,
        transformOrigin:"center center",
        animation:`${animName} ${floatDur}s ease-in-out ${floatDelay}s infinite`,
        pointerEvents:"none", filter:"drop-shadow(0 0 6px rgba(200,220,255,0.35))",
      }},React.createElement("svg",{viewBox:`0 0 ${W} ${H}`,width:W*scale,height:H*scale,style:{overflow:"visible"}},React.createElement("defs",null,React.createElement("radialGradient",{id:`s${id}`,cx:"35%",cy:"25%",r:"70%"},React.createElement("stop",{offset:"0%",stopColor:"#f0f4ff"}),React.createElement("stop",{offset:"45%",stopColor:"#c8d0e8"}),React.createElement("stop",{offset:"100%",stopColor:"#6a7282"})),React.createElement("radialGradient",{id:`sh${id}`,cx:"50%",cy:"50%",r:"50%"},React.createElement("stop",{offset:"60%",stopColor:"transparent"}),React.createElement("stop",{offset:"100%",stopColor:"rgba(0,0,20,0.55)"})),React.createElement("radialGradient",{id:`h${id}`,cx:"34%",cy:"26%",r:"67%"},React.createElement("stop",{offset:"0%",stopColor:"#f0f4ff"}),React.createElement("stop",{offset:"40%",stopColor:"#bcc8e0"}),React.createElement("stop",{offset:"100%",stopColor:"#5a6270"})),React.createElement("radialGradient",{id:`v${id}`,cx:"34%",cy:"28%",r:"67%"},React.createElement("stop",{offset:"0%",stopColor:"#ffd858"}),React.createElement("stop",{offset:"25%",stopColor:"#cc8c08"}),React.createElement("stop",{offset:"55%",stopColor:"#6e2c00"}),React.createElement("stop",{offset:"100%",stopColor:"#1e0600"})),React.createElement("radialGradient",{id:`g${id}`,cx:"38%",cy:"28%",r:"67%"},React.createElement("stop",{offset:"0%",stopColor:"#e2eaff"}),React.createElement("stop",{offset:"52%",stopColor:"#9ca4be"}),React.createElement("stop",{offset:"100%",stopColor:"#4c5468"})),React.createElement("linearGradient",{id:`p${id}`,x1:"0%",y1:"0%",x2:"100%",y2:"100%"},React.createElement("stop",{offset:"0%",stopColor:"#d2daf2"}),React.createElement("stop",{offset:"55%",stopColor:"#8e98b2"}),React.createElement("stop",{offset:"100%",stopColor:"#4e5666"})),React.createElement("clipPath",{id:`vc${id}`},React.createElement("ellipse",{cx:"60",cy:"54",rx:"20",ry:"17"}))),React.createElement("rect",{x:"42",y:"72",width:"36",height:"48",rx:"5",fill:`url(#p${id})`}),React.createElement("rect",{x:"44",y:"74",width:"32",height:"44",rx:"4",fill:"none",stroke:"rgba(255,255,255,0.14)",strokeWidth:"0.5"}),React.createElement("rect",{x:"46",y:"80",width:"24",height:"4",rx:"1.5",fill:"rgba(178,188,212,0.55)"}),React.createElement("rect",{x:"46",y:"88",width:"24",height:"4",rx:"1.5",fill:"rgba(178,188,212,0.45)"}),React.createElement("rect",{x:"42",y:"72",width:"36",height:"48",rx:"5",fill:`url(#sh${id})`}),React.createElement("ellipse",{cx:"60",cy:"120",rx:"22",ry:"12",fill:`url(#s${id})`}),React.createElement("ellipse",{cx:"60",cy:"120",rx:"22",ry:"12",fill:`url(#sh${id})`}),React.createElement("ellipse",{cx:"60",cy:"106",rx:"26",ry:"30",fill:`url(#s${id})`}),React.createElement("ellipse",{cx:"60",cy:"106",rx:"26",ry:"30",fill:`url(#sh${id})`}),React.createElement("rect",{x:"48",y:"95",width:"24",height:"18",rx:"2.5",fill:"rgba(28,36,58,0.88)"}),React.createElement("rect",{x:"49",y:"96",width:"22",height:"6",rx:"1",fill:"rgba(0,195,78,0.65)"}),React.createElement("circle",{cx:"52",cy:"107",r:"2",fill:"rgba(255,75,75,0.85)"}),React.createElement("circle",{cx:"57",cy:"107",r:"2",fill:"rgba(255,198,0,0.85)"}),React.createElement("circle",{cx:"62",cy:"107",r:"2",fill:"rgba(0,198,255,0.85)"}),React.createElement("circle",{cx:"67",cy:"107",r:"2",fill:"rgba(75,255,75,0.85)"}),React.createElement("ellipse",{cx:"33",cy:"95",rx:"8",ry:"20",fill:`url(#s${id})`,transform:"rotate(-25,33,95)"}),React.createElement("ellipse",{cx:"33",cy:"95",rx:"8",ry:"20",fill:`url(#sh${id})`,transform:"rotate(-25,33,95)"}),React.createElement("ellipse",{cx:"22",cy:"76",rx:"7",ry:"11",fill:`url(#g${id})`,transform:"rotate(-18,22,76)"}),React.createElement("ellipse",{cx:"15",cy:"68",rx:"3",ry:"6",fill:`url(#g${id})`,transform:"rotate(-22,15,68)"}),React.createElement("ellipse",{cx:"20",cy:"64",rx:"3",ry:"6",fill:`url(#g${id})`,transform:"rotate(-12,20,64)"}),React.createElement("ellipse",{cx:"87",cy:"95",rx:"8",ry:"20",fill:`url(#s${id})`,transform:"rotate(25,87,95)"}),React.createElement("ellipse",{cx:"87",cy:"95",rx:"8",ry:"20",fill:`url(#sh${id})`,transform:"rotate(25,87,95)"}),React.createElement("ellipse",{cx:"98",cy:"76",rx:"7",ry:"11",fill:`url(#g${id})`,transform:"rotate(18,98,76)"}),React.createElement("ellipse",{cx:"105",cy:"68",rx:"3",ry:"6",fill:`url(#g${id})`,transform:"rotate(22,105,68)"}),React.createElement("ellipse",{cx:"100",cy:"64",rx:"3",ry:"6",fill:`url(#g${id})`,transform:"rotate(12,100,64)"}),React.createElement("rect",{x:"44",y:"130",width:"16",height:"32",rx:"8",fill:`url(#s${id})`}),React.createElement("rect",{x:"44",y:"130",width:"16",height:"32",rx:"8",fill:`url(#sh${id})`}),React.createElement("rect",{x:"62",y:"130",width:"16",height:"32",rx:"8",fill:`url(#s${id})`}),React.createElement("rect",{x:"62",y:"130",width:"16",height:"32",rx:"8",fill:`url(#sh${id})`}),React.createElement("ellipse",{cx:"52",cy:"162",rx:"10",ry:"5",fill:"#464c5e"}),React.createElement("ellipse",{cx:"68",cy:"162",rx:"10",ry:"5",fill:"#464c5e"}),React.createElement("ellipse",{cx:"60",cy:"74",rx:"16",ry:"6",fill:"rgba(145,154,176,0.88)"}),React.createElement("ellipse",{cx:"60",cy:"74",rx:"14",ry:"5",fill:"rgba(178,186,210,0.62)"}),React.createElement("ellipse",{cx:"60",cy:"56",rx:"26",ry:"24",fill:`url(#h${id})`}),React.createElement("ellipse",{cx:"60",cy:"56",rx:"26",ry:"24",fill:`url(#sh${id})`}),React.createElement("path",{d:"M 36,64 Q 36,32 60,32 Q 84,32 84,64",fill:"none",stroke:"rgba(255,95,0,0.72)",strokeWidth:"2"}),React.createElement("ellipse",{cx:"60",cy:"54",rx:"20",ry:"17",fill:`url(#v${id})`}),React.createElement("g",{clipPath:`url(#vc${id})`},React.createElement("ellipse",{cx:"60",cy:"54",rx:"20",ry:"17",fill:"rgba(70,130,255,0.22)"}),React.createElement("circle",{cx:"52",cy:"47",r:"2.5",fill:"rgba(255,255,255,0.18)"})),React.createElement("ellipse",{cx:"60",cy:"54",rx:"20",ry:"17",fill:"none",stroke:"rgba(178,145,78,0.58)",strokeWidth:"1.2"}),React.createElement("ellipse",{cx:"38",cy:"55",rx:"4",ry:"3",fill:"rgba(255,242,185,0.7)"}),React.createElement("ellipse",{cx:"82",cy:"55",rx:"4",ry:"3",fill:"rgba(255,242,185,0.7)"}),React.createElement("rect",{x:"25",y:"88",width:"9",height:"6",rx:"1",fill:"#b22234"}),React.createElement("rect",{x:"25",y:"90",width:"9",height:"2",fill:"white"}),React.createElement("rect",{x:"25",y:"92",width:"9",height:"2",rx:".5",fill:"#3c3b6e"}),React.createElement("rect",{x:"25",y:"88",width:"3.5",height:"4",rx:".5",fill:"#3c3b6e"}),React.createElement("circle",{cx:"26",cy:"89.2",r:".35",fill:"white"}),React.createElement("circle",{cx:"27.2",cy:"89.2",r:".35",fill:"white"}),React.createElement("circle",{cx:"28.4",cy:"89.2",r:".35",fill:"white"}))))
  );
}

const CELESTIAL = {
  Mercury:{color:"#b5b5b5"},Venus:{color:"#e8c97e"},Earth:{color:"#4fa3e0"},
  Mars:{color:"#c1440e"},Jupiter:{color:"#c88b3a"},Saturn:{color:"#e4d191"},
  Uranus:{color:"#7de8e8"},Neptune:{color:"#4b70dd"},Pluto:{color:"#a0785a"},
  Eris:{color:"#c0b0a0"},Ceres:{color:"#bda98a"},Sun:{color:"#ffd700"},Moon:{color:"#e8e8d0"},
};
const CELESTIAL_KEYS = Object.keys(CELESTIAL);

const GRIDS = {
  Nebula:        {label:"Nebula",      color:"rgba(100,45,185,0.42)",border:"rgba(155,75,255,0.82)",type:"normal"},
  Pulsar:        {label:"Pulsar",      color:"rgba(0,165,190,0.28)", border:"rgba(0,220,248,0.82)", type:"normal"},
  "Solar Flare":  {label:"Solar Flare", color:"rgba(188,72,0,0.28)",  border:"rgba(248,122,0,0.82)", type:"normal"},
};
const GRID_KEYS = Object.keys(GRIDS);
const BG_KEYS = ["Galaxy","Astronauts"];

// --- Planet Token -------------------------------------------------------------
function PlanetToken({ type, size=40, glow=false, showName=false }) {
  const id=`pt${type}${Math.round(size)}`;
  const s=size,c=s/2,r=s*.43;
  const GC={Mercury:"#c8bfb0",Venus:"#e8c97e",Earth:"#4fa3e0",Mars:"#d45a2a",Jupiter:"#c88b3a",Saturn:"#e4d191",Uranus:"#7de8e8",Neptune:"#4b70dd",Pluto:"#b08870",Eris:"#d0c0b0",Ceres:"#c0a880",Sun:"#ffd700",Moon:"#d8d8c0"};
  const gc=GC[type]||"#fff";
  const gf=glow?{filter:`drop-shadow(0 0 ${s*.22}px ${gc}) drop-shadow(0 0 ${s*.08}px ${gc})`}:{};
  return (
    React.createElement("div",{style:{display:"flex",flexDirection:"column",alignItems:"center",gap:2,flexShrink:0}},React.createElement("div",{style:{width:s,height:s,display:"flex",alignItems:"center",justifyContent:"center",...gf}},React.createElement("svg",{width:s,height:s,viewBox:`0 0 ${s} ${s}`,style:{overflow:"visible"}},React.createElement("defs",null,type==="Mercury"&&React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#e0d4c4"}),React.createElement("stop",{offset:"35%",stopColor:"#a89888"}),React.createElement("stop",{offset:"100%",stopColor:"#3e3428"})),type==="Venus"&&React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#faf0b0"}),React.createElement("stop",{offset:"30%",stopColor:"#dca83a"}),React.createElement("stop",{offset:"65%",stopColor:"#a86818"}),React.createElement("stop",{offset:"100%",stopColor:"#583008"})),type==="Earth"&&React.createElement(React.Fragment,null,React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#90d8f0"}),React.createElement("stop",{offset:"38%",stopColor:"#1870c0"}),React.createElement("stop",{offset:"100%",stopColor:"#081e48"})),React.createElement("radialGradient",{id:`${id}at`,cx:"50%",cy:"50%",r:"50%"},React.createElement("stop",{offset:"76%",stopColor:"transparent"}),React.createElement("stop",{offset:"100%",stopColor:"rgba(80,160,255,0.38)"}))),type==="Mars"&&React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#f09070"}),React.createElement("stop",{offset:"38%",stopColor:"#c84010"}),React.createElement("stop",{offset:"100%",stopColor:"#521400"})),type==="Jupiter"&&React.createElement(React.Fragment,null,React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#ecdcb0"}),React.createElement("stop",{offset:"48%",stopColor:"#cc9048"}),React.createElement("stop",{offset:"100%",stopColor:"#623808"})),React.createElement("clipPath",{id:`${id}cl`},React.createElement("circle",{cx:c,cy:c,r:r}))),type==="Saturn"&&React.createElement(React.Fragment,null,React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#f8f0c0"}),React.createElement("stop",{offset:"42%",stopColor:"#caa850"}),React.createElement("stop",{offset:"100%",stopColor:"#685010"})),React.createElement("clipPath",{id:`${id}cl`},React.createElement("circle",{cx:c,cy:c,r:r}))),type==="Uranus"&&React.createElement(React.Fragment,null,React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#d0f8f8"}),React.createElement("stop",{offset:"38%",stopColor:"#48c8d0"}),React.createElement("stop",{offset:"100%",stopColor:"#0c3848"})),React.createElement("radialGradient",{id:`${id}at`,cx:"50%",cy:"50%",r:"50%"},React.createElement("stop",{offset:"76%",stopColor:"transparent"}),React.createElement("stop",{offset:"100%",stopColor:"rgba(70,200,220,0.32)"})),React.createElement("clipPath",{id:`${id}cl`},React.createElement("circle",{cx:c,cy:c,r:r}))),type==="Neptune"&&React.createElement(React.Fragment,null,React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#90a0f0"}),React.createElement("stop",{offset:"38%",stopColor:"#1840c0"}),React.createElement("stop",{offset:"100%",stopColor:"#060820"})),React.createElement("clipPath",{id:`${id}cl`},React.createElement("circle",{cx:c,cy:c,r:r}))),type==="Pluto"&&React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#dcc8a8"}),React.createElement("stop",{offset:"38%",stopColor:"#a87858"}),React.createElement("stop",{offset:"100%",stopColor:"#3c2010"})),type==="Eris"&&React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#eee8e0"}),React.createElement("stop",{offset:"42%",stopColor:"#b8b0a0"}),React.createElement("stop",{offset:"100%",stopColor:"#3c3830"})),type==="Ceres"&&React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#d8d0b8"}),React.createElement("stop",{offset:"38%",stopColor:"#a89068"}),React.createElement("stop",{offset:"100%",stopColor:"#382c18"})),type==="Sun"&&React.createElement(React.Fragment,null,React.createElement("radialGradient",{id:`${id}g`,cx:"38%",cy:"32%",r:"65%"},React.createElement("stop",{offset:"0%",stopColor:"#fffce0"}),React.createElement("stop",{offset:"25%",stopColor:"#ffe840"}),React.createElement("stop",{offset:"65%",stopColor:"#ff9000"}),React.createElement("stop",{offset:"100%",stopColor:"#c84000"})),React.createElement("radialGradient",{id:`${id}co`,cx:"50%",cy:"50%",r:"50%"},React.createElement("stop",{offset:"74%",stopColor:"transparent"}),React.createElement("stop",{offset:"100%",stopColor:"rgba(255,180,0,0.3)"})),React.createElement("clipPath",{id:`${id}cl`},React.createElement("circle",{cx:c,cy:c,r:r}))),type==="Moon"&&React.createElement("radialGradient",{id:`${id}g`,cx:"32%",cy:"25%",r:"68%"},React.createElement("stop",{offset:"0%",stopColor:"#f4f0e8"}),React.createElement("stop",{offset:"38%",stopColor:"#c0b8a8"}),React.createElement("stop",{offset:"100%",stopColor:"#484038"})),React.createElement("radialGradient",{id:`${id}sp`,cx:"28%",cy:"20%",r:"36%"},React.createElement("stop",{offset:"0%",stopColor:"rgba(255,255,255,0.55)"}),React.createElement("stop",{offset:"100%",stopColor:"transparent"})),React.createElement("radialGradient",{id:`${id}li`,cx:"50%",cy:"50%",r:"50%"},React.createElement("stop",{offset:"68%",stopColor:"transparent"}),React.createElement("stop",{offset:"100%",stopColor:"rgba(0,0,0,0.78)"})),React.createElement("clipPath",{id:`${id}mc`},React.createElement("circle",{cx:c,cy:c,r:r}))),type==="Sun"&&React.createElement(React.Fragment,null,[0,22,45,67,90,112,135,157,180,202,225,247,270,292,315,337].map(a=>React.createElement("line",{key:a,x1:c+(r+1)*Math.cos(a*Math.PI/180),y1:c+(r+1)*Math.sin(a*Math.PI/180),x2:c+(r+s*.13)*Math.cos(a*Math.PI/180),y2:c+(r+s*.13)*Math.sin(a*Math.PI/180),stroke:"#ffcc00",strokeWidth:s*.022,strokeLinecap:"round",opacity:"0.72"})),React.createElement("circle",{cx:c,cy:c,r:r+s*.05,fill:`url(#${id}co)`})),type==="Saturn"&&React.createElement("ellipse",{cx:c,cy:c+r*.2,rx:r*1.75,ry:r*.37,fill:"none",stroke:"rgba(180,152,62,0.62)",strokeWidth:r*.3,opacity:"0.58"}),React.createElement("circle",{cx:c,cy:c,r:r,fill:`url(#${id}g)`}),type==="Mercury"&&React.createElement("g",{clipPath:`url(#${id}mc)`},[[.30,.33,.083],[.63,.50,.062],[.44,.65,.052],[.54,.26,.042],[.26,.54,.072],[.70,.70,.048]].map(([ox,oy,cr],i)=>React.createElement("circle",{key:i,cx:c+(ox-.5)*r*1.75,cy:c+(oy-.5)*r*1.75,r:cr*s,fill:"rgba(0,0,0,0.3)"}))),type==="Venus"&&React.createElement("g",{clipPath:`url(#${id}mc)`},[.25,.38,.52,.65,.78].map((y,i)=>React.createElement("ellipse",{key:i,cx:c,cy:c+(y-.5)*r*2.1,rx:r*.9,ry:r*.1,fill:i%2===0?"rgba(200,138,28,0.36)":"rgba(158,88,8,0.26)"}))),type==="Earth"&&React.createElement(React.Fragment,null,React.createElement("g",{clipPath:`url(#${id}mc)`},React.createElement("ellipse",{cx:c-r*.27,cy:c-r*.08,rx:r*.3,ry:r*.4,fill:"rgba(30,130,30,0.88)"}),React.createElement("ellipse",{cx:c+r*.18,cy:c+r*.22,rx:r*.34,ry:r*.28,fill:"rgba(30,130,30,0.82)"}),React.createElement("ellipse",{cx:c+r*.37,cy:c-r*.33,rx:r*.17,ry:r*.22,fill:"rgba(30,130,30,0.78)"}),React.createElement("ellipse",{cx:c,cy:c-r*.85,rx:r*.5,ry:r*.13,fill:"rgba(240,250,255,0.92)"}),React.createElement("ellipse",{cx:c,cy:c+r*.88,rx:r*.39,ry:r*.11,fill:"rgba(240,250,255,0.82)"}),React.createElement("ellipse",{cx:c+r*.1,cy:c-r*.43,rx:r*.39,ry:r*.08,fill:"rgba(255,255,255,0.46)"}),React.createElement("ellipse",{cx:c-r*.19,cy:c+r*.53,rx:r*.33,ry:r*.07,fill:"rgba(255,255,255,0.37)"})),React.createElement("circle",{cx:c,cy:c,r:r,fill:`url(#${id}at)`})),type==="Mars"&&React.createElement("g",{clipPath:`url(#${id}mc)`},React.createElement("ellipse",{cx:c+r*.12,cy:c+r*.18,rx:r*.45,ry:r*.25,fill:"rgba(75,18,0,0.42)"}),React.createElement("ellipse",{cx:c-r*.2,cy:c-r*.23,rx:r*.2,ry:r*.18,fill:"rgba(95,28,0,0.35)"}),React.createElement("ellipse",{cx:c,cy:c-r*.84,rx:r*.37,ry:r*.12,fill:"rgba(232,240,255,0.88)"})),type==="Jupiter"&&React.createElement("g",{clipPath:`url(#${id}cl)`},[[-.58,.115,.32],[-.34,.105,.36],[-.11,.112,.38],[.12,.105,.35],[.35,.112,.34],[.57,.105,.31]].map(([dy,h,op],i)=>React.createElement("ellipse",{key:i,cx:c,cy:c+dy*r,rx:r,ry:r*h,fill:i%2===0?`rgba(155,75,18,${op})`:`rgba(75,28,5,${op})`})),React.createElement("ellipse",{cx:c+r*.27,cy:c+r*.24,rx:r*.23,ry:r*.12,fill:"rgba(175,48,18,0.72)"}),React.createElement("ellipse",{cx:c+r*.27,cy:c+r*.24,rx:r*.13,ry:r*.07,fill:"rgba(198,78,28,0.5)"})),type==="Saturn"&&React.createElement("g",{clipPath:`url(#${id}cl)`},[[-.52,.1,.29],[-.28,.09,.33],[0,.1,.30],[.28,.09,.33],[.52,.1,.29]].map(([dy,h,op],i)=>React.createElement("ellipse",{key:i,cx:c,cy:c+dy*r,rx:r,ry:r*h,fill:i%2===0?`rgba(178,138,38,${op})`:`rgba(128,98,18,${op})`}))),type==="Uranus"&&React.createElement(React.Fragment,null,React.createElement("g",{clipPath:`url(#${id}cl)`},[[-.38,.12,.18],[-.1,.11,.17],[.2,.12,.18],[.5,.11,.17]].map(([dy,h,op],i)=>React.createElement("ellipse",{key:i,cx:c,cy:c+dy*r,rx:r,ry:r*h,fill:`rgba(75,185,195,${op})`}))),React.createElement("circle",{cx:c,cy:c,r:r,fill:`url(#${id}at)`})),type==="Neptune"&&React.createElement("g",{clipPath:`url(#${id}cl)`},[[-.38,.12,.37],[-.1,.10,.41],[.22,.12,.37]].map(([dy,h,op],i)=>React.createElement("ellipse",{key:i,cx:c,cy:c+dy*r,rx:r,ry:r*h,fill:`rgba(38,58,175,${op})`})),React.createElement("ellipse",{cx:c-r*.2,cy:c-r*.17,rx:r*.19,ry:r*.11,fill:"rgba(8,18,72,0.72)"})),type==="Moon"&&React.createElement("g",{clipPath:`url(#${id}mc)`},[[.22,.30,.09],[.62,.56,.07],[.36,.67,.05],[.50,.20,.08],[.72,.36,.06],[.26,.53,.07],[.48,.72,.05]].map(([ox,oy,cr],i)=>React.createElement("circle",{key:i,cx:c+(ox-.5)*r*1.85,cy:c+(oy-.5)*r*1.85,r:cr*s,fill:"rgba(0,0,0,0.28)"}))),type==="Pluto"&&React.createElement("g",{clipPath:`url(#${id}mc)`},React.createElement("ellipse",{cx:c+r*.06,cy:c-r*.12,rx:r*.46,ry:r*.38,fill:"rgba(198,168,128,0.58)"}),React.createElement("ellipse",{cx:c,cy:c+r*.62,rx:r*.55,ry:r*.22,fill:"rgba(75,38,18,0.4)"})),type==="Eris"&&React.createElement("g",{clipPath:`url(#${id}mc)`},React.createElement("ellipse",{cx:c,cy:c-r*.52,rx:r*.7,ry:r*.29,fill:"rgba(228,218,208,0.5)"}),[[.30,.34,.06],[.65,.60,.05],[.44,.70,.04]].map(([ox,oy,cr],i)=>React.createElement("circle",{key:i,cx:c+(ox-.5)*r*1.65,cy:c+(oy-.5)*r*1.65,r:cr*s,fill:"rgba(0,0,0,0.2)"}))),type==="Ceres"&&React.createElement("g",{clipPath:`url(#${id}mc)`},[[.34,.40,.07],[.60,.55,.05],[.44,.65,.04],[.54,.30,.06]].map(([ox,oy,cr],i)=>React.createElement("circle",{key:i,cx:c+(ox-.5)*r*1.65,cy:c+(oy-.5)*r*1.65,r:cr*s,fill:"rgba(0,0,0,0.26)"})),React.createElement("circle",{cx:c+r*.21,cy:c-r*.11,r:r*.072,fill:"rgba(255,255,255,0.72)"})),type==="Sun"&&React.createElement("g",{clipPath:`url(#${id}cl)`},[[.2,.2],[.7,.3],[.4,.7],[.6,.6],[.3,.5],[.8,.7],[.5,.35],[.15,.6]].map(([ox,oy],i)=>React.createElement("circle",{key:i,cx:c+(ox-.5)*r*1.6,cy:c+(oy-.5)*r*1.6,r:r*.17,fill:"rgba(255,198,0,0.22)"})),React.createElement("circle",{cx:c-r*.23,cy:c+r*.17,r:r*.1,fill:"rgba(175,58,0,0.52)"}),React.createElement("circle",{cx:c+r*.31,cy:c-r*.23,r:r*.07,fill:"rgba(175,58,0,0.46)"})),React.createElement("circle",{cx:c,cy:c,r:r,fill:`url(#${id}li)`}),React.createElement("circle",{cx:c,cy:c,r:r,fill:`url(#${id}sp)`}))),showName&&React.createElement("span",{style:{fontSize:Math.max(8,s*.22),color:"#d0c8e8",fontFamily:"'Exo 2',sans-serif",fontWeight:600,letterSpacing:".05em",textAlign:"center",lineHeight:1,textShadow:"0 1px 4px rgba(0,0,0,0.9)",whiteSpace:"nowrap"}},type))
  );
}

// --- Game Logic ---------------------------------------------------------------
const ROWS=6,COLS=7;
const emptyBoard=()=>Array(ROWS).fill(null).map(()=>Array(COLS).fill(null));
function dropPiece(board,col,player){const nb=board.map(r=>[...r]);for(let r=ROWS-1;r>=0;r--){if(!nb[r][col]){nb[r][col]=player;return{board:nb,row:r};}}return null;}
function checkWin(board,player){
  for(let r=0;r<ROWS;r++)for(let c=0;c<=COLS-4;c++)if([0,1,2,3].every(i=>board[r][c+i]===player))return true;
  for(let r=0;r<=ROWS-4;r++)for(let c=0;c<COLS;c++)if([0,1,2,3].every(i=>board[r+i][c]===player))return true;
  for(let r=3;r<ROWS;r++)for(let c=0;c<=COLS-4;c++)if([0,1,2,3].every(i=>board[r-i][c+i]===player))return true;
  for(let r=0;r<=ROWS-4;r++)for(let c=0;c<=COLS-4;c++)if([0,1,2,3].every(i=>board[r+i][c+i]===player))return true;
  return false;
}
function getWinCells(board,player){
  const chk=cells=>cells.every(([r,c])=>board[r]?.[c]===player);
  for(let r=0;r<ROWS;r++)for(let c=0;c<=COLS-4;c++){const cl=[[r,c],[r,c+1],[r,c+2],[r,c+3]];if(chk(cl))return cl;}
  for(let r=0;r<=ROWS-4;r++)for(let c=0;c<COLS;c++){const cl=[[r,c],[r+1,c],[r+2,c],[r+3,c]];if(chk(cl))return cl;}
  for(let r=3;r<ROWS;r++)for(let c=0;c<=COLS-4;c++){const cl=[[r,c],[r-1,c+1],[r-2,c+2],[r-3,c+3]];if(chk(cl))return cl;}
  for(let r=0;r<=ROWS-4;r++)for(let c=0;c<=COLS-4;c++){const cl=[[r,c],[r+1,c+1],[r+2,c+2],[r+3,c+3]];if(chk(cl))return cl;}
  return[];
}
function isFull(board){return board[0].every(c=>c!==null);}
function scoreW(w,p){const o=p===1?2:1,m=w.filter(c=>c===p).length,b=w.filter(c=>c===null).length,t=w.filter(c=>c===o).length;let s=0;if(m===4)s+=100;else if(m===3&&b===1)s+=5;else if(m===2&&b===2)s+=2;if(t===3&&b===1)s-=4;return s;}
function scoreB(board,p){let s=board.map(r=>r[3]).filter(c=>c===p).length*3;for(let r=0;r<ROWS;r++)for(let c=0;c<=COLS-4;c++)s+=scoreW([board[r][c],board[r][c+1],board[r][c+2],board[r][c+3]],p);for(let c=0;c<COLS;c++)for(let r=0;r<=ROWS-4;r++)s+=scoreW([board[r][c],board[r+1][c],board[r+2][c],board[r+3][c]],p);for(let r=3;r<ROWS;r++)for(let c=0;c<=COLS-4;c++)s+=scoreW([board[r][c],board[r-1][c+1],board[r-2][c+2],board[r-3][c+3]],p);for(let r=0;r<=ROWS-4;r++)for(let c=0;c<=COLS-4;c++)s+=scoreW([board[r][c],board[r+1][c+1],board[r+2][c+2],board[r+3][c+3]],p);return s;}
function validCols(board){return Array.from({length:COLS},(_,i)=>i).filter(c=>!board[0][c]);}
function minimax(board,depth,alpha,beta,maxi,aiP){
  const humP=aiP===2?1:2;
  if(checkWin(board,aiP))return{score:10000+depth};
  if(checkWin(board,humP))return{score:-10000-depth};
  const valid=validCols(board);
  if(depth===0||!valid.length)return{score:scoreB(board,aiP)};
  if(maxi){let best={score:-Infinity,col:valid[Math.floor(valid.length/2)]};for(const col of valid){const res=dropPiece(board,col,aiP);if(!res)continue;const{score}=minimax(res.board,depth-1,alpha,beta,false,aiP);if(score>best.score)best={score,col};alpha=Math.max(alpha,score);if(alpha>=beta)break;}return best;}
  else{let best={score:Infinity,col:valid[0]};for(const col of valid){const res=dropPiece(board,col,humP);if(!res)continue;const{score}=minimax(res.board,depth-1,alpha,beta,true,aiP);if(score<best.score)best={score,col};beta=Math.min(beta,score);if(alpha>=beta)break;}return best;}
}
function getAIMove(board,diff){
  const valid=validCols(board);if(!valid.length)return null;
  if(diff==="Easy")return Math.random()<.6?valid[Math.floor(Math.random()*valid.length)]:minimax(board,2,-Infinity,Infinity,true,2).col;
  if(diff==="Medium")return minimax(board,3,-Infinity,Infinity,true,2).col;
  return minimax(board,5,-Infinity,Infinity,true,2).col;
}

// --- Stats helpers ------------------------------------------------------------
const EMPTY_STATS = ()=>({wins:0,losses:0,draws:0});
const DIFFS = ["Easy","Medium","Hard"];
function loadStats(){
  try{ const s=JSON.parse(localStorage.getItem("c4space_stats")||"{}");
    return DIFFS.reduce((a,d)=>({...a,[d]:{wins:s[d]?.wins||0,losses:s[d]?.losses||0,draws:s[d]?.draws||0}}),{});
  }catch{return DIFFS.reduce((a,d)=>({...a,[d]:EMPTY_STATS()}),{});}
}
function saveStats(stats){try{localStorage.setItem("c4space_stats",JSON.stringify(stats));}catch{}}

// --- Responsive Cell Size ----------------------------------------------------
function useCellSize(){
  const calc=()=>{
    const vw=window.innerWidth, vh=window.innerHeight;
    const safeH=vh - (window.screen?.availHeight>0 ? (vh-window.screen.availHeight)*0.5 : 0);
    const hCell=Math.floor((safeH - 220)/(ROWS+1.4));
    const wCell=Math.floor((vw*0.97)/COLS);
    return Math.min(Math.max(Math.min(hCell,wCell),30),72);
  };
  const[cell,setCell]=useState(calc);
  useEffect(()=>{
    const onResize=()=>setCell(calc());
    window.addEventListener("resize",onResize);
    window.addEventListener("orientationchange",()=>setTimeout(onResize,150));
    return()=>{window.removeEventListener("resize",onResize);};
  },[]);
  return cell;
}

// --- Shooting Stars (decorative, only on result screens) ---------------------
function ShootingStars(){
  const stars=useMemo(()=>Array.from({length:7},(_,i)=>({
    top:`${8+i*12}%`, delay:`${i*0.7}s`, dur:`${1.6+i*0.3}s`,
    width:`${60+i*25}px`, opacity:0.6+i*0.05,
  })),[]);
  return(
    React.createElement("div",{style:{position:"absolute",inset:0,pointerEvents:"none",overflow:"hidden"}},stars.map((s,i)=>(
        React.createElement("div",{key:i,style:{position:"absolute",top:s.top,left:"-120px",width:s.width,height:"2px",
          background:"linear-gradient(90deg,transparent,rgba(255,255,255,0.9),transparent)",
          borderRadius:"1px",animation:`shootStar ${s.dur} ease-in ${s.delay} infinite`,opacity:s.opacity}})
      )))
  );
}

// =============================================================================
// --- BOOT SCREEN (NEW) -------------------------------------------------------
// =============================================================================
function BootScreen({ onLaunch }) {
  const [fading, setFading] = React.useState(false);
  const orbitPlanets = useMemo(() => [
    { type:"Sun",     angle:0,   size:20 },
    { type:"Earth",   angle:52,  size:15 },
    { type:"Mars",    angle:103, size:13 },
    { type:"Jupiter", angle:154, size:19 },
    { type:"Saturn",  angle:205, size:17 },
    { type:"Neptune", angle:257, size:14 },
    { type:"Moon",    angle:308, size:11 },
  ], []);

  const ringSize = Math.min(220, Math.max(170, window.innerWidth * 0.48));
  const ringR = ringSize / 2 - 14;

  const handleLaunch = () => {
    if (fading) return;
    setFading(true);
    setTimeout(() => onLaunch(), 500);
  };

  return React.createElement("div", {
    onClick: handleLaunch,
    onTouchEnd: (e) => { e.preventDefault(); handleLaunch(); },
    style: {
      position: "fixed", inset: 0, zIndex: 999,
      display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center",
      cursor: "pointer", touchAction: "manipulation",
      WebkitTapHighlightColor: "transparent",
      overflow: "hidden",
      background: "radial-gradient(ellipse at 50% 55%, #080020 0%, #020010 55%, #000008 100%)",
      transition: "opacity 0.5s ease",
      opacity: fading ? 0 : 1,
    }
  },
    // Deep space stars
    React.createElement(StarField, null),

    // Nebula glow behind logo
    React.createElement("div", { style: {
      position: "absolute",
      width: ringSize * 2.2, height: ringSize * 2.2,
      borderRadius: "50%",
      background: "radial-gradient(ellipse, rgba(80,30,180,0.18) 0%, rgba(40,0,120,0.10) 40%, transparent 70%)",
      pointerEvents: "none",
    }}),

    // Main content block
    React.createElement("div", {
      style: {
        position: "relative", zIndex: 10,
        display: "flex", flexDirection: "column", alignItems: "center",
        gap: "clamp(10px,2.5vh,20px)",
        animation: "bootSlideIn 1s cubic-bezier(.16,1,.3,1) forwards",
        opacity: 0,
      }
    },

      // Orbital system
      React.createElement("div", {
        style: {
          position: "relative",
          width: ringSize, height: ringSize,
          flexShrink: 0,
        }
      },
        // Orbit ring track
        React.createElement("div", { style: {
          position: "absolute", inset: 0, borderRadius: "50%",
          border: "1px solid rgba(140,80,255,0.25)",
          boxShadow: "0 0 24px rgba(120,60,255,0.15), inset 0 0 24px rgba(100,40,255,0.08)",
        }}),

        // Center title
        React.createElement("div", { style: {
          position: "absolute", inset: 0,
          display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center",
          gap: 0,
        }},
          React.createElement("div", { style: {
            fontFamily: "'Orbitron'", fontWeight: 900,
            fontSize: "clamp(14px,4vw,24px)", letterSpacing: "clamp(1px,0.4vw,3px)",
            background: "linear-gradient(135deg,#fff 0%,#c4b5fd 40%,#93c5fd 70%,#fff 100%)",
            backgroundSize: "200% auto",
            WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent",
            animation: "shimmer 3s linear infinite", lineHeight: 1.1,
          }}, "CONNECT"),
          React.createElement("div", { style: {
            fontFamily: "'Orbitron'", fontWeight: 900,
            fontSize: "clamp(34px,10vw,62px)", letterSpacing: "clamp(1px,0.3vw,2px)",
            background: "linear-gradient(135deg,#fff 0%,#c4b5fd 40%,#93c5fd 70%,#fff 100%)",
            backgroundSize: "200% auto",
            WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent",
            animation: "shimmer 3s linear infinite", lineHeight: 0.9,
          }}, "4"),
          React.createElement("div", { style: {
            fontFamily: "'Orbitron'", fontWeight: 700,
            fontSize: "clamp(8px,2.2vw,13px)", letterSpacing: "clamp(3px,1.5vw,8px)",
            color: "#c4b5fd",
            textShadow: "0 0 14px rgba(196,181,253,0.9)",
            marginTop: 3,
          }}, "SPACE"),
        ),

        // Orbiting planets — the ring div spins, each planet counter-spins
        React.createElement("div", {
          style: {
            position: "absolute", inset: 0, borderRadius: "50%",
            animation: "bootOrbit 14s linear infinite",
          }
        },
          orbitPlanets.map((p, i) => {
            const rad = (p.angle * Math.PI) / 180;
            const cx = 50 + (ringR / (ringSize / 2)) * 50 * Math.cos(rad);
            const cy = 50 + (ringR / (ringSize / 2)) * 50 * Math.sin(rad);
            return React.createElement("div", { key: i, style: {
              position: "absolute",
              left: `calc(${cx}% - ${p.size / 2}px)`,
              top:  `calc(${cy}% - ${p.size / 2}px)`,
              animation: "bootOrbitCounter 14s linear infinite",
            }},
              React.createElement(PlanetToken, { type: p.type, size: p.size })
            );
          })
        ),
      ),



      // Tap to Launch button
      React.createElement("div", { style: {
        marginTop: "clamp(4px,1.5vh,12px)",
        fontFamily: "'Orbitron'", fontWeight: 700,
        fontSize: "clamp(9px,2.5vw,14px)",
        letterSpacing: "clamp(3px,1.5vw,8px)",
        color: "#e0d0ff",
        textShadow: "0 0 18px rgba(167,139,250,0.9), 0 0 36px rgba(167,139,250,0.35)",
        animation: "bootTapPulse 1.6s ease-in-out 0.9s infinite",
        padding: "clamp(8px,1.8vh,12px) clamp(18px,5vw,30px)",
        border: "1px solid rgba(167,139,250,0.45)",
        borderRadius: 40,
        background: "rgba(90,40,180,0.14)",
        backdropFilter: "blur(8px)",
        boxShadow: "0 0 24px rgba(120,70,220,0.22), inset 0 0 12px rgba(100,50,200,0.10)",
      }}, "▶  TAP TO LAUNCH"),

      // Version / studio badge
      React.createElement("div", { style: {
        fontFamily: "'Exo 2'",
        fontSize: "clamp(7px,1.6vw,9px)",
        color: "rgba(255,255,255,0.18)",
        letterSpacing: 2,
        marginTop: 2,
      }}, "v2.0  •  CONNECT 4 SPACE"),
    )
  );
}
// =============================================================================

// --- Victory Screen -----------------------------------------------------------
function VictoryScreen({winner,mode,difficulty,p1Token,p2Token,onPlayAgain,onMenu,settings}){
  const isDraw=winner==="draw";
  const winnerName=winner===1?"PLAYER 1":"PLAYER 2";
  const tok=winner===1?p1Token:p2Token;
  const starCount=12;
  const burst=useMemo(()=>Array.from({length:starCount},(_,i)=>{
    const angle=(i/starCount)*Math.PI*2;
    const dist=80+Math.random()*60;
    return{x:50+Math.cos(angle)*dist*0.6,y:50+Math.sin(angle)*dist*0.6,
      r:2+Math.random()*3,del:`${Math.random()*0.4}s`,col:["#f9a8d4","#c084fc","#60a5fa","#fbbf24","#34d399"][i%5]};
  }),[]);

  return(
    React.createElement("div",{style:{position:"fixed",inset:0,zIndex:150,display:"flex",alignItems:"center",justifyContent:"center",
      background:"rgba(0,0,12,0.88)",backdropFilter:"blur(14px)",padding:"16px"}},React.createElement(ShootingStars,null),React.createElement("div",{style:{position:"relative",textAlign:"center",animation:"slideUp 0.7s cubic-bezier(.16,1,.3,1)",
        display:"flex",flexDirection:"column",alignItems:"center",gap:"clamp(10px,2.5vh,22px)",
        maxWidth:"min(92vw,520px)",width:"100%"}},!isDraw&&(
          React.createElement("svg",{style:{position:"absolute",top:"50%",left:"50%",transform:"translate(-50%,-50%)",
            width:"320px",height:"320px",pointerEvents:"none",overflow:"visible"},viewBox:"0 0 100 100"},burst.map((b,i)=>(
              React.createElement("circle",{key:i,cx:b.x,cy:b.y,r:b.r,fill:b.col,style:{animation:`burstFade 1.4s ease-out ${b.del} infinite`,opacity:0}})
            )))
        ),!isDraw&&(
          React.createElement("div",{style:{animation:"victoryBounce 0.9s cubic-bezier(.36,.07,.19,.97) forwards",
            overflow:"visible",padding:"20%",margin:"-20%",
            filter:`drop-shadow(0 0 28px ${CELESTIAL[tok]?.color||"#a78bfa"}) drop-shadow(0 0 8px ${CELESTIAL[tok]?.color||"#a78bfa"})`}},React.createElement(PlanetToken,{type:tok,size:Math.min(90,window.innerWidth*0.22),glow:true}))
        ),isDraw&&(
          React.createElement("div",{style:{fontSize:"clamp(52px,12vw,90px)",lineHeight:1,filter:"drop-shadow(0 0 20px rgba(148,163,184,0.6))"}},"\u2694")
        ),React.createElement("div",{style:{display:"flex",flexDirection:"column",alignItems:"center",gap:6}},!isDraw&&(
            React.createElement("div",{style:{fontFamily:"'Orbitron'",fontWeight:900,
              fontSize:"clamp(13px,3.5vw,22px)",letterSpacing:"clamp(2px,1vw,6px)",
              color:"#c084fc",textShadow:"0 0 20px #c084fc",animation:"shimmer 3s linear infinite",
              background:"linear-gradient(135deg,#e0c7ff,#c084fc,#93c5fd,#e0c7ff)",
              backgroundSize:"200% auto",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent"}},winnerName)
          ),React.createElement("div",{style:{fontFamily:"'Orbitron'",fontWeight:900,
            fontSize:"clamp(22px,6vw,52px)",letterSpacing:"clamp(1px,0.5vw,3px)",
            color:isDraw?"#94a3b8":"#fff",
            textShadow:isDraw?"0 0 18px rgba(148,163,184,0.7)":"0 0 28px rgba(192,132,252,0.9), 0 0 60px rgba(147,197,253,0.4)",
            lineHeight:1.1,
            animation:isDraw?"none":"winPulse 2s ease-in-out infinite"}},isDraw?"NO CONQUERORS":"CONQUERS"),React.createElement("div",{style:{fontFamily:"'Orbitron'",fontWeight:700,
            fontSize:"clamp(16px,4.5vw,36px)",letterSpacing:"clamp(2px,1vw,8px)",
            color:isDraw?"#64748b":"#60a5fa",
            textShadow:isDraw?"none":"0 0 16px #60a5fa"}},isDraw?"TODAY":"SPACE"),mode==="1P"&&!isDraw&&(
            React.createElement("div",{style:{fontFamily:"'Exo 2'",fontSize:"clamp(9px,2vw,13px)",
              color:"rgba(167,139,250,0.7)",letterSpacing:2,marginTop:4}},difficulty.toUpperCase(),' DIFFICULTY')
          )),React.createElement("div",{style:{display:"flex",gap:"clamp(8px,2vw,16px)",flexWrap:"wrap",justifyContent:"center",marginTop:4}},React.createElement("button",{onClick:onPlayAgain,style:{
            background:"linear-gradient(135deg,#7c3aed,#4c1d95)",border:"none",borderRadius:12,
            padding:"clamp(8px,1.5vh,12px) clamp(18px,4vw,28px)",color:"#fff",
            fontFamily:"'Orbitron'",fontSize:"clamp(10px,2.5vw,13px)",fontWeight:700,letterSpacing:2,
            cursor:"pointer",boxShadow:"0 4px 20px rgba(124,58,237,0.5)",
            touchAction:"manipulation",WebkitTapHighlightColor:"transparent"}},'PLAY AGAIN'),React.createElement("button",{onClick:onMenu,style:{
            background:"rgba(255,255,255,0.08)",border:"1px solid rgba(255,255,255,0.2)",borderRadius:12,
            padding:"clamp(8px,1.5vh,12px) clamp(18px,4vw,28px)",color:"#cbd5e1",
            fontFamily:"'Orbitron'",fontSize:"clamp(10px,2.5vw,13px)",fontWeight:700,letterSpacing:2,
            cursor:"pointer",touchAction:"manipulation",WebkitTapHighlightColor:"transparent"}},'MENU'))))
  );
}

// --- Stats Screen -------------------------------------------------------------
function StatsScreen({stats,onClose,onResetStats}){
  const cols={Easy:{label:"Easy",c1:"#34d399",c2:"rgba(6,95,70,0.4)"},Medium:{label:"Medium",c1:"#fbbf24",c2:"rgba(120,53,15,0.4)"},Hard:{label:"Hard",c1:"#f87171",c2:"rgba(127,29,29,0.4)"}};
  return(
    React.createElement("div",{style:{position:"fixed",inset:0,zIndex:200,background:"rgba(0,0,8,.92)",backdropFilter:"blur(14px)",
      display:"flex",alignItems:"center",justifyContent:"center",padding:"clamp(8px,3vw,20px)"}},React.createElement("div",{style:{background:"linear-gradient(158deg,#080618 0%,#120830 100%)",border:"1px solid rgba(160,130,250,.25)",
        borderRadius:20,padding:"clamp(16px,4vw,28px)",width:"min(96vw,480px)",maxHeight:"90vh",overflowY:"auto",
        boxShadow:"0 0 60px rgba(110,50,200,.28)"}},React.createElement("div",{style:{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:20}},React.createElement("h2",{style:{fontFamily:"'Orbitron'",color:"#e0d0ff",fontSize:"clamp(14px,4vw,20px)",fontWeight:700,letterSpacing:3,margin:0}},'1P STATISTICS'),React.createElement("button",{onClick:onClose,style:{background:"rgba(255,255,255,.08)",border:"1px solid rgba(255,255,255,.14)",
            borderRadius:8,padding:"5px 12px",color:"#9ca3af",fontFamily:"'Orbitron'",fontSize:10,letterSpacing:2,cursor:"pointer",
            touchAction:"manipulation"}},'CLOSE')),DIFFS.map(d=>{
          const st=stats[d];
          const total=st.wins+st.losses+st.draws;
          const pct=total>0?Math.round((st.wins/total)*100):0;
          const col=cols[d];
          return(
            React.createElement("div",{key:d,style:{background:col.c2,border:`1px solid ${col.c1}33`,borderRadius:14,
              padding:"clamp(10px,3vw,16px)",marginBottom:12}},React.createElement("div",{style:{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:10}},React.createElement("span",{style:{fontFamily:"'Orbitron'",color:col.c1,fontSize:"clamp(11px,3vw,14px)",fontWeight:700,letterSpacing:2}},d.toUpperCase()),React.createElement("span",{style:{fontFamily:"'Orbitron'",color:"rgba(255,255,255,0.5)",fontSize:"clamp(9px,2vw,11px)"}},total,total===1?" GAME":" GAMES")),React.createElement("div",{style:{display:"grid",gridTemplateColumns:"repeat(3,1fr)",gap:"clamp(4px,2vw,10px)",marginBottom:total>0?10:0}},[["WINS",st.wins,"#34d399"],["LOSSES",st.losses,"#f87171"],["DRAWS",st.draws,"#94a3b8"]].map(([lbl,val,c])=>(
                  React.createElement("div",{key:lbl,style:{background:"rgba(0,0,0,0.3)",borderRadius:10,padding:"clamp(6px,2vw,10px) 4px",textAlign:"center"}},React.createElement("div",{style:{fontFamily:"'Orbitron'",color:c,fontSize:"clamp(18px,5vw,26px)",fontWeight:900,lineHeight:1}},val),React.createElement("div",{style:{fontFamily:"'Exo 2'",color:"rgba(200,200,220,0.55)",fontSize:"clamp(7px,1.8vw,10px)",letterSpacing:1,marginTop:3}},lbl))
                ))),total>0&&(
                React.createElement("div",null,React.createElement("div",{style:{display:"flex",justifyContent:"space-between",marginBottom:4}},React.createElement("span",{style:{fontFamily:"'Exo 2'",color:"rgba(200,200,220,0.5)",fontSize:"clamp(8px,2vw,10px)",letterSpacing:1}},'WIN RATE'),React.createElement("span",{style:{fontFamily:"'Orbitron'",color:col.c1,fontSize:"clamp(9px,2vw,11px)",fontWeight:700}},pct,'%')),React.createElement("div",{style:{height:6,background:"rgba(0,0,0,0.4)",borderRadius:3,overflow:"hidden"}},React.createElement("div",{style:{height:"100%",width:`${pct}%`,background:`linear-gradient(90deg,${col.c1}88,${col.c1})`,
                      borderRadius:3,transition:"width 0.8s ease",minWidth:pct>0?4:0}})))
              ),total===0&&(
                React.createElement("div",{style:{textAlign:"center",color:"rgba(255,255,255,0.2)",fontFamily:"'Exo 2'",fontSize:"clamp(9px,2vw,11px)",letterSpacing:1,paddingTop:2}},'NO GAMES YET')
              ))
          );
        }),React.createElement("button",{onClick:onResetStats,style:{width:"100%",marginTop:8,background:"rgba(239,68,68,0.12)",
          border:"1px solid rgba(239,68,68,0.3)",borderRadius:10,padding:"clamp(7px,1.5vh,10px)",
          color:"rgba(239,68,68,0.7)",fontFamily:"'Orbitron'",fontSize:"clamp(9px,2vw,11px)",letterSpacing:2,
          cursor:"pointer",touchAction:"manipulation"}},'RESET ALL STATS')))
  );
}

// --- Main App ----------------------------------------------------------------
function Connect4Space(){
  // *** CHANGE 1: Initial screen is "boot" ***
  const[screen,setScreen]=useState("boot");
  const[mode,setMode]=useState(null);
  const[difficulty,setDiff]=useState("Medium");
  const[board,setBoard]=useState(emptyBoard());
  const[curP,setCurP]=useState(1);
  const[winner,setWinner]=useState(null);
  const[winCells,setWinCells]=useState([]);
  const[hoverCol,setHoverCol]=useState(null);
  const[p2Think,setP2Think]=useState(false);
  const[dropAnim,setDropAnim]=useState(null);
  const[settingsOpen,setSettingsOpen]=useState(false);
  const[abandonOpen,setAbandonOpen]=useState(false);
  const[statsOpen,setStatsOpen]=useState(false);
  const[showVictory,setShowVictory]=useState(false);
  const[pending,setPending]=useState(null);
  const[settings,setSettings]=useState({musicVol:85,sfxVol:90,p1Token:"Earth",p2Token:"Mars",background:"Galaxy",grid:"Nebula"});
  const[stats,setStats]=useState(loadStats);
  const lastHoverCol=useRef(null);
  const statsRecorded=useRef(false);



  // Music by screen — boot screen has no music; home triggers music on unlock
  useEffect(()=>{
    if(screen==="home"||screen==="mode"||screen==="difficulty"){ audio.playHomeMusic(); }
    else if(screen==="game"){ audio.playGameMusic(); }
    // "boot" screen: no music until user taps
  },[screen]);

  const cellSize=useCellSize();
  const tokenSize=Math.max(cellSize-10,22);
  const S=settingsOpen?pending:settings;
  const grid=GRIDS[S.grid];
  const isFireGrid=grid.type==="fire";

  const openSettings=()=>{audio.playClick();setPending({...settings});setSettingsOpen(true);};
  const cancelSettings=()=>{
    audio.playClick();
    setSettingsOpen(false);setPending(null);
  };
  const saveSettings=()=>{
    audio.playClick();
    audio.setMusicVol(pending.musicVol/100);
    audio.setSfxVol(pending.sfxVol/100);
    setSettings({...pending});setSettingsOpen(false);setPending(null);
  };

  useEffect(()=>{
    if(screen!=="game"||mode!=="1P"||curP!==2||winner||settingsOpen)return;
    setP2Think(true);
    const t=setTimeout(()=>{
      const col=getAIMove(board,difficulty);
      setP2Think(false);
      if(col!=null)handleDrop(col,true);
    },700);
    return()=>clearTimeout(t);
  },[curP,screen,mode,winner,settingsOpen]);

  const handleDrop=useCallback((col,isAI=false)=>{
    if(winner||(p2Think&&!isAI))return;
    const res=dropPiece(board,col,curP);if(!res)return;
    audio.playDrop();
    setDropAnim({row:res.row,col});setTimeout(()=>setDropAnim(null),400);
    setBoard(res.board);
    if(checkWin(res.board,curP)){
      setWinner(curP);setWinCells(getWinCells(res.board,curP));
      setTimeout(()=>{audio.playWin();setShowVictory(true);},420);
    } else if(isFull(res.board)){
      setWinner("draw");
      setTimeout(()=>{audio.playDraw();setShowVictory(true);},420);
    } else setCurP(p=>p===1?2:1);
  },[board,curP,winner,p2Think]);

  useEffect(()=>{
    if(!showVictory||mode!=="1P"||statsRecorded.current)return;
    statsRecorded.current=true;
    setStats(prev=>{
      const next={...prev,[difficulty]:{...prev[difficulty]}};
      if(winner===1)next[difficulty].wins++;
      else if(winner===2)next[difficulty].losses++;
      else next[difficulty].draws++;
      saveStats(next);
      return next;
    });
  },[showVictory]);

  const handleHover=(col)=>{
    if(!canAct)return;
    if(col!==lastHoverCol.current){ audio.playHover(); lastHoverCol.current=col; }
    setHoverCol(col);
  };

  const startGame=(m,diff)=>{
    audio.playClick();setMode(m);if(diff)setDiff(diff);
    setBoard(emptyBoard());setCurP(1);setWinner(null);setWinCells([]);
    setShowVictory(false);statsRecorded.current=false;setScreen("game");
  };
  const resetGame=()=>{
    audio.playClick();setBoard(emptyBoard());setCurP(1);setWinner(null);setWinCells([]);
    setShowVictory(false);statsRecorded.current=false;
  };
  const isWC=(r,c)=>winCells.some(([wr,wc])=>wr===r&&wc===c);
  const canAct=!winner&&!(mode==="1P"&&curP===2);

  const p1Color="#c084fc";
  const p2Color="#38bdf8";
  const p1Bg="rgba(88,28,135,0.55)";
  const p2Bg="rgba(7,89,133,0.55)";

  const handleTouch=(col)=>{ if(canAct){ audio.playDrop(); handleDrop(col); } };

  return(
    React.createElement("div",{style:{width:"100dvw",height:"100dvh",position:"relative",overflow:"hidden",display:"flex",
      flexDirection:"column",alignItems:"center",justifyContent:"center",fontFamily:"'Exo 2',sans-serif",
      WebkitUserSelect:"none",userSelect:"none"}},

      // *** CHANGE 3: Boot screen keyframes + existing keyframes ***
      React.createElement("style",null,`
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Exo+2:wght@300;400;600&display=swap');
        *{box-sizing:border-box;margin:0;padding:0;}
        html,body{overflow:hidden;touch-action:none;-webkit-tap-highlight-color:transparent;}
        @keyframes fireBorder{0%,100%{box-shadow:0 0 8px 2px rgba(255,80,0,0.9),0 0 22px 4px rgba(255,140,0,0.6),inset 0 0 12px rgba(255,60,0,0.3)}33%{box-shadow:0 0 14px 4px rgba(255,50,0,1),0 0 32px 8px rgba(255,100,0,0.7),inset 0 0 20px rgba(255,80,0,0.4)}66%{box-shadow:0 0 10px 3px rgba(255,120,0,0.95),0 0 28px 6px rgba(255,160,0,0.65),inset 0 0 16px rgba(255,40,0,0.35)}}
        @keyframes fireCell{0%,100%{box-shadow:0 0 4px 1px rgba(255,80,0,0.7),inset 0 0 6px rgba(255,40,0,0.25)}50%{box-shadow:0 0 8px 2px rgba(255,120,0,0.9),inset 0 0 10px rgba(255,80,0,0.4)}}
        @keyframes fireGlow{0%,100%{border-color:rgba(255,80,0,0.9);filter:drop-shadow(0 0 4px rgba(255,80,0,0.8))}33%{border-color:rgba(255,160,0,1);filter:drop-shadow(0 0 8px rgba(255,160,0,0.9))}66%{border-color:rgba(255,40,0,0.95);filter:drop-shadow(0 0 6px rgba(255,40,0,0.85))}}
        @keyframes twinkle{from{opacity:.18}to{opacity:1}}
        @keyframes dropIn{from{transform:translateY(-60px);opacity:0}to{transform:translateY(0);opacity:1}}
        @keyframes winPulse{0%,100%{transform:scale(1)}50%{transform:scale(1.12)}}
        @keyframes slideUp{from{transform:translateY(32px);opacity:0}to{transform:translateY(0);opacity:1}}
        @keyframes shimmer{0%{background-position:-200% center}100%{background-position:200% center}}
        @keyframes spin{from{transform:rotate(0deg)}to{transform:rotate(360deg)}}
        @keyframes glowP{0%,100%{opacity:.42}50%{opacity:1}}
        @keyframes shootStar{0%{left:-20%;opacity:0}10%{opacity:1}80%{opacity:0.6}100%{left:110%;opacity:0}}
        @keyframes burstFade{0%{opacity:0;transform:scale(0)}30%{opacity:1}100%{opacity:0;transform:scale(1.5)}}
        @keyframes victoryBounce{0%{transform:scale(0) rotate(-15deg);opacity:0}60%{transform:scale(1.18) rotate(4deg);opacity:1}80%{transform:scale(0.94) rotate(-2deg)}100%{transform:scale(1) rotate(0deg);opacity:1}}
        @keyframes bootSlideIn{0%{transform:translateY(30px) scale(0.96);opacity:0}100%{transform:translateY(0) scale(1);opacity:1}}
        @keyframes bootOrbit{from{transform:rotate(0deg)}to{transform:rotate(360deg)}}
        @keyframes bootOrbitCounter{from{transform:rotate(0deg)}to{transform:rotate(-360deg)}}
        @keyframes bootTapPulse{0%,100%{opacity:0.52;transform:scale(1)}50%{opacity:1;transform:scale(1.045)}}
        button{cursor:pointer;font-family:'Exo 2',sans-serif;touch-action:manipulation;-webkit-tap-highlight-color:transparent;}
        ::-webkit-scrollbar{display:none;}
        input[type=range]{-webkit-appearance:none;width:100%;height:6px;border-radius:3px;background:rgba(255,255,255,0.15);outline:none;touch-action:manipulation;}
        input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:22px;height:22px;border-radius:50%;background:#a78bfa;cursor:pointer;border:2px solid rgba(255,255,255,0.4);box-shadow:0 0 6px rgba(167,139,250,0.7);}
        input[type=range]::-moz-range-thumb{width:22px;height:22px;border-radius:50%;background:#a78bfa;cursor:pointer;border:2px solid rgba(255,255,255,0.4);}
        @media(max-width:400px){.board-cell{cursor:default!important;}}
      `),

      React.createElement(SpaceBackground,{bgKey:settings.background}),

      // *** CHANGE 4: Boot screen rendering ***
      screen==="boot"&&React.createElement(BootScreen,{onLaunch:()=>{
        // Unlock audio on user gesture, start home music immediately
        audio.unlock();
        setScreen("home");
      }}),

      screen==="home"&&(
        React.createElement("div",{style:{textAlign:"center",animation:"slideUp .6s ease-out",position:"relative",zIndex:10,padding:"0 clamp(10px,4vw,24px)"}},React.createElement("div",{style:{display:"flex",justifyContent:"center",gap:"clamp(6px,2vw,14px)",marginBottom:"clamp(10px,2vh,20px)"}},["Sun","Earth","Saturn","Moon","Jupiter"].map((p,i)=>(
              React.createElement("div",{key:p,style:{animation:`glowP ${1.8+i*.25}s ease-in-out ${i*.15}s infinite`}},React.createElement(PlanetToken,{type:p,size:Math.min(44,Math.floor(cellSize*.85))}))
            ))),React.createElement("h1",{style:{fontFamily:"'Orbitron'",fontWeight:900,fontSize:"clamp(28px,7vw,70px)",letterSpacing:"clamp(2px,1vw,6px)",
            margin:0,background:"linear-gradient(135deg,#fff 0%,#c4b5fd 35%,#93c5fd 65%,#fff 100%)",
            backgroundSize:"200% auto",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent",
            animation:"shimmer 4s linear infinite"}},'CONNECT 4'),React.createElement("h2",{style:{fontFamily:"'Orbitron'",color:"#c4b5fd",letterSpacing:"clamp(6px,3vw,14px)",
            fontSize:"clamp(11px,3vw,22px)",fontWeight:600,margin:"4px 0 clamp(16px,3vh,32px)",
            textShadow:"0 2px 16px rgba(0,0,0,0.95), 0 0 20px rgba(0,0,0,0.8)",
            background:"rgba(0,0,0,0.35)",borderRadius:8,padding:"2px 12px",
            display:"inline-block"}},'SPACE'),React.createElement("div",{style:{display:"flex",flexDirection:"column",gap:"clamp(8px,1.5vh,14px)",alignItems:"center"}},React.createElement("button",{onClick:()=>{audio.playClick();setScreen("mode");},style:btnSty("#7c3aed","#4c1d95")},'PLAY'),React.createElement("div",{style:{display:"flex",gap:"clamp(6px,2vw,12px)"}},React.createElement("button",{onClick:openSettings,style:bkSty},'SETTINGS'),React.createElement("button",{onClick:()=>{audio.playClick();setStatsOpen(true);},style:bkSty},'STATS'))))
      ),screen==="mode"&&(
        React.createElement("div",{style:{textAlign:"center",animation:"slideUp .5s ease-out",position:"relative",zIndex:10,padding:"0 16px"}},React.createElement("h2",{style:hSty},'SELECT MODE'),React.createElement("div",{style:{display:"flex",gap:"clamp(10px,3vw,20px)",marginBottom:"clamp(16px,3vh,28px)",justifyContent:"center",flexWrap:"wrap"}},React.createElement(ModeCard,{icon:"1P",label:"1 Player",onClick:()=>{audio.playClick();setScreen("difficulty");}}),React.createElement(ModeCard,{icon:"2P",label:"2 Players",onClick:()=>startGame("2P",null)})),React.createElement("button",{onClick:()=>{audio.playClick();setScreen("home");},style:bkSty},'BACK'))
      ),screen==="difficulty"&&(
        React.createElement("div",{style:{textAlign:"center",animation:"slideUp .5s ease-out",position:"relative",zIndex:10,padding:"0 16px"}},React.createElement("h2",{style:hSty},'DIFFICULTY'),React.createElement("div",{style:{display:"flex",gap:"clamp(8px,2vw,16px)",marginBottom:"clamp(16px,3vh,28px)",flexWrap:"wrap",justifyContent:"center"}},["Easy","Medium","Hard"].map(d=>(
              React.createElement("button",{key:d,onClick:()=>startGame("1P",d),style:{...btnSty(d==="Easy"?"#065f46":d==="Medium"?"#92400e":"#7f1d1d",
                  d==="Easy"?"#022c22":d==="Medium"?"#451a03":"#3b0000"),
                  minWidth:"clamp(80px,22vw,120px)",fontSize:"clamp(10px,2.5vw,14px)"}},d.toUpperCase())
            ))),React.createElement("button",{onClick:()=>{audio.playClick();setScreen("mode");},style:bkSty},'BACK'))
      ),screen==="game"&&(
        React.createElement("div",{style:{display:"flex",flexDirection:"column",alignItems:"center",position:"relative",zIndex:10,
          width:"100%",gap:Math.max(3,cellSize*.08),padding:"clamp(2px,1vh,6px) clamp(4px,2vw,10px)"}},React.createElement("div",{style:{display:"flex",justifyContent:"space-between",alignItems:"center",width:"100%",
            maxWidth:cellSize*COLS+32,gap:4}},React.createElement("button",{onClick:()=>{audio.playClick();if(mode==="1P"&&!winner){setAbandonOpen(true);}else{audio.playHomeMusic();setScreen("home");}},style:bkSty},'MENU'),React.createElement("span",{style:{fontFamily:"'Orbitron'",fontSize:"clamp(8px,2vw,11px)",color:"#a78bfa",letterSpacing:2}},mode==="1P"?difficulty.toUpperCase():"2 PLAYER"),React.createElement("span",null)),React.createElement("div",{style:{display:"flex",gap:"clamp(6px,2vw,12px)",alignItems:"center",
            background:"rgba(2,2,16,0.88)",backdropFilter:"blur(12px)",
            borderRadius:40,padding:"clamp(3px,0.8vh,6px) clamp(8px,2vw,14px)",
            border:"1px solid rgba(255,255,255,0.22)",
            boxShadow:"0 2px 16px rgba(0,0,0,0.7)"}},[1,2].map(p=>{
              const tok=p===1?S.p1Token:S.p2Token;
              const active=curP===p&&!winner;
              const col=p===1?p1Color:p2Color;
              const bg=p===1?p1Bg:p2Bg;
              return(
                React.createElement("div",{key:p,style:{display:"flex",alignItems:"center",gap:"clamp(4px,1.2vw,8px)",
                  padding:"clamp(3px,0.8vh,5px) clamp(8px,2vw,14px) clamp(3px,0.8vh,5px) clamp(5px,1.5vw,9px)",
                  borderRadius:28,background:active?bg:"rgba(255,255,255,0.04)",
                  border:`2px solid ${active?col:"rgba(255,255,255,0.12)"}`,transition:"all .3s",
                  boxShadow:active?`0 0 14px ${col}88,inset 0 0 8px rgba(0,0,0,0.3)`:"none"}},React.createElement(PlanetToken,{type:tok,size:Math.min(28,Math.floor(cellSize*.5)),glow:active}),React.createElement("div",{style:{display:"flex",flexDirection:"column",alignItems:"flex-start",gap:1}},React.createElement("span",{style:{color:active?col:"rgba(200,200,220,0.7)",fontFamily:"'Orbitron'",
                      fontSize:"clamp(9px,2.2vw,13px)",fontWeight:700,letterSpacing:1,
                      textShadow:active?`0 0 8px ${col}`:"none",transition:"all .3s"}},`P${p}`),React.createElement("span",{style:{color:active?col:"rgba(140,140,160,0.6)",fontSize:"clamp(7px,1.6vw,10px)",
                      fontFamily:"'Exo 2'",fontWeight:600,letterSpacing:.5,
                      textShadow:active?`0 0 6px ${col}`:"none",transition:"all .3s"}},active?"TURN":"WAIT")),active&&!winner&&React.createElement("span",{style:{color:col,fontSize:"clamp(6px,1.5vw,9px)",marginLeft:2,animation:"glowP 0.8s ease-in-out infinite"}},'\u25BA'))
              );
            })),React.createElement("div",{style:{minHeight:"clamp(18px,3vh,28px)",display:"flex",alignItems:"center",justifyContent:"center"}},p2Think&&!winner&&(
              React.createElement("span",{style:{color:"#a78bfa",fontFamily:"'Orbitron'",fontSize:"clamp(8px,2vw,11px)",letterSpacing:2,
                background:"rgba(0,0,12,0.6)",padding:"3px 10px",borderRadius:8}},React.createElement("span",{style:{display:"inline-block",animation:"spin 1s linear infinite",marginRight:5}},'*'),'P2 THINKING...')
            )),React.createElement("div",{style:{background:isFireGrid?"rgba(8,4,0,0.92)":grid.color,
            border:isFireGrid?"2px solid rgba(255,80,0,0.9)":`2px solid ${grid.border}`,
            borderRadius:16,padding:`${Math.max(3,Math.floor(cellSize*.07))}px`,
            boxShadow:isFireGrid?"0 0 18px 4px rgba(255,80,0,0.8),0 0 40px 8px rgba(255,120,0,0.5),inset 0 0 20px rgba(255,40,0,0.25)":`0 0 32px ${grid.border}55,inset 0 0 18px rgba(0,0,0,.4)`,
            animation:isFireGrid?"fireBorder 2s ease-in-out infinite":undefined,
            backdropFilter:"blur(6px)",position:"relative"}},React.createElement("div",{style:{display:"flex",marginBottom:2}},Array(COLS).fill(null).map((_,c)=>(
                React.createElement("div",{key:c,style:{width:cellSize,height:Math.floor(cellSize*.36),display:"flex",justifyContent:"center",alignItems:"center"}},hoverCol===c&&canAct&&React.createElement(PlanetToken,{type:curP===1?S.p1Token:S.p2Token,size:Math.floor(tokenSize*.52)}))
              ))),board.map((row,r)=>(
              React.createElement("div",{key:r,style:{display:"flex"}},row.map((cell,c)=>{
                  const isWin=isWC(r,c);
                  const isDrop=dropAnim?.row===r&&dropAnim?.col===c;
                  const tok=cell===1?S.p1Token:S.p2Token;
                  return(
                    React.createElement("div",{key:c,className:"board-cell",onMouseEnter:()=>handleHover(c),onMouseLeave:()=>{setHoverCol(null);lastHoverCol.current=null;},onClick:()=>canAct&&handleDrop(c),onTouchEnd:(e)=>{e.preventDefault();handleTouch(c);},style:{width:cellSize,height:cellSize,display:"flex",alignItems:"center",
                        justifyContent:"center",cursor:canAct?"pointer":"default",touchAction:"manipulation"}},React.createElement("div",{style:{width:tokenSize,height:tokenSize,borderRadius:"50%",
                        background:cell?"transparent":isFireGrid?"rgba(12,4,0,0.75)":"rgba(0,0,0,.62)",
                        border:isFireGrid?`2px solid rgba(255,${60+Math.floor((r*COLS+c)%7)*18},0,0.9)`:`2px solid ${grid.border}`,
                        display:"flex",alignItems:"center",justifyContent:"center",
                        position:"relative",overflow:"visible",
                        transition:"background .2s",
                        animation:isWin?"winPulse .55s ease-in-out infinite":isDrop?"dropIn .35s ease-out":isFireGrid&&!cell?`fireCell ${1.5+(r*COLS+c)%7*0.2}s ease-in-out ${(r*COLS+c)%5*0.15}s infinite`:"none",
                        boxShadow:isWin?`0 0 22px ${CELESTIAL[tok]?.color},0 0 8px ${CELESTIAL[tok]?.color}`:"none"}},cell&&React.createElement(PlanetToken,{type:tok,size:tokenSize,glow:isWin})))
                  );
                }))
            ))),React.createElement("button",{onClick:openSettings,style:bkSty},'SETTINGS'))
      ),showVictory&&(
        React.createElement(VictoryScreen,{winner:winner,mode:mode,difficulty:difficulty,p1Token:settings.p1Token,p2Token:settings.p2Token,onPlayAgain:()=>{setShowVictory(false);resetGame();},onMenu:()=>{setShowVictory(false);audio.playHomeMusic();setScreen("home");},settings:settings})
      ),abandonOpen&&(
        React.createElement("div",{style:{position:"fixed",inset:0,zIndex:300,background:"rgba(0,0,8,.92)",backdropFilter:"blur(12px)",
          display:"flex",alignItems:"center",justifyContent:"center",padding:"clamp(8px,3vw,16px)"}},
          React.createElement("div",{style:{background:"linear-gradient(158deg,#0c0820 0%,#160a34 100%)",
            border:"1px solid rgba(239,68,68,0.4)",borderRadius:20,padding:"clamp(20px,4vw,32px)",
            width:"min(92vw,360px)",textAlign:"center",
            boxShadow:"0 0 60px rgba(239,68,68,.2)"}},
            React.createElement("div",{style:{fontSize:"clamp(28px,6vw,40px)",marginBottom:8}},"⚠️"),
            React.createElement("h2",{style:{...hSty,margin:"0 0 8px",fontSize:"clamp(13px,3.5vw,18px)",color:"#f87171"}},"ABANDON MISSION?"),
            React.createElement("p",{style:{fontFamily:"'Exo 2'",color:"rgba(200,180,255,0.75)",fontSize:"clamp(10px,2.5vw,13px)",
              lineHeight:1.6,margin:"0 0 clamp(16px,3vh,24px)"}},
              "Leaving now counts as a loss. Your stats will be updated."),
            React.createElement("div",{style:{display:"flex",gap:12,justifyContent:"center"}},
              React.createElement("button",{onClick:()=>{audio.playClick();setAbandonOpen(false);},style:btnSty("rgba(255,255,255,.1)","rgba(0,0,0,.2)",true)},"CANCEL"),
              React.createElement("button",{onClick:()=>{
                audio.playClick();
                setStats(prev=>{
                  const next={...prev,[difficulty]:{...prev[difficulty]}};
                  next[difficulty].losses++;
                  saveStats(next);
                  return next;
                });
                setAbandonOpen(false);
                audio.playHomeMusic();
                setScreen("home");
              },style:{...btnSty("#991b1b","#7f1d1d"),border:"1px solid rgba(239,68,68,0.5)"}},"ABANDON"))))
      ),settingsOpen&&pending&&(
        React.createElement("div",{style:{position:"fixed",inset:0,zIndex:200,background:"rgba(0,0,8,.9)",backdropFilter:"blur(12px)",
          display:"flex",alignItems:"center",justifyContent:"center",padding:"clamp(8px,3vw,16px)"}},React.createElement("div",{style:{background:"linear-gradient(158deg,#0c0820 0%,#160a34 100%)",
            border:"1px solid rgba(160,130,250,.22)",borderRadius:20,
            padding:0,
            width:"min(98vw,500px)",maxHeight:"min(92vh,680px)",display:"flex",flexDirection:"column",
            boxShadow:"0 0 60px rgba(110,50,200,.22)"}},React.createElement("h2",{style:{...hSty,marginTop:0,fontSize:"clamp(13px,3.5vw,18px)",padding:"clamp(14px,3vw,22px) clamp(14px,3vw,22px) 0",flexShrink:0}},'SETTINGS'),React.createElement("div",{style:{overflowY:"auto",flex:1,padding:"0 clamp(14px,3vw,22px)"}},React.createElement(Sec,{label:"AUDIO"},React.createElement(Sli,{label:"Music",value:pending.musicVol,onChange:v=>setPending(p=>({...p,musicVol:v})),muted:pending.musicVol===0}),React.createElement(Sli,{label:"Sounds",value:pending.sfxVol,onChange:v=>setPending(p=>({...p,sfxVol:v})),muted:pending.sfxVol===0})),React.createElement(Sec,{label:"BACKGROUND"},React.createElement("div",{style:{display:"flex",gap:8,flexWrap:"wrap"}},BG_KEYS.map(k=>(
                  React.createElement("button",{key:k,onClick:()=>setPending(p=>({...p,background:k})),style:optSty(pending.background===k)},k)
                )))),React.createElement(Sec,{label:"GRID"},React.createElement("div",{style:{display:"flex",gap:8,flexWrap:"wrap"}},GRID_KEYS.map(k=>(
                  React.createElement("button",{key:k,onClick:()=>setPending(p=>({...p,grid:k})),style:{...optSty(pending.grid===k),borderColor:GRIDS[k].type==="stars"?"rgba(255,255,255,.55)":GRIDS[k].border}},k)
                )))),screen!=="game"&&React.createElement(React.Fragment,null,React.createElement(Sec,{label:"PLAYER 1 TOKEN"},React.createElement(TokPick,{selected:pending.p1Token,blocked:pending.p2Token,onSelect:t=>setPending(p=>({...p,p1Token:t}))})),React.createElement(Sec,{label:"PLAYER 2 TOKEN"},React.createElement(TokPick,{selected:pending.p2Token,blocked:pending.p1Token,onSelect:t=>setPending(p=>({...p,p2Token:t}))})))),React.createElement("div",{style:{flexShrink:0,padding:"clamp(12px,2.5vh,20px) clamp(14px,3vw,22px) clamp(14px,3vw,22px)",borderTop:"1px solid rgba(255,255,255,0.08)"}},React.createElement("div",{style:{display:"flex",gap:10,justifyContent:"center",marginTop:"clamp(12px,2.5vh,20px)"}},React.createElement("button",{onClick:cancelSettings,style:btnSty("rgba(255,255,255,.1)","rgba(0,0,0,.2)",true)},'CANCEL'),React.createElement("button",{onClick:saveSettings,style:btnSty("#7c3aed","#4c1d95")},'DONE')))))
      ),statsOpen&&(
        React.createElement(StatsScreen,{stats:stats,onClose:()=>{audio.playClick();setStatsOpen(false);},onResetStats:()=>{
            const fresh=DIFFS.reduce((a,d)=>({...a,[d]:EMPTY_STATS()}),{});
            setStats(fresh);saveStats(fresh);audio.playClick();
          }})
      ))
  );
}

// --- Sub-components ----------------------------------------------------------
function ModeCard({icon,label,onClick}){
  return(React.createElement("button",{onClick:onClick,style:{background:"rgba(255,255,255,.06)",border:"1px solid rgba(160,130,250,.35)",
    borderRadius:14,padding:"clamp(12px,3vh,20px) clamp(16px,4vw,24px)",
    display:"flex",flexDirection:"column",alignItems:"center",gap:8,color:"#fff",transition:"all .25s",
    minWidth:"clamp(90px,24vw,120px)",touchAction:"manipulation"},onMouseEnter:e=>{e.currentTarget.style.background="rgba(112,50,190,.22)";e.currentTarget.style.borderColor="#a78bfa";},onMouseLeave:e=>{e.currentTarget.style.background="rgba(255,255,255,.06)";e.currentTarget.style.borderColor="rgba(160,130,250,.35)";}},React.createElement("span",{style:{fontSize:"clamp(18px,5vw,24px)",fontFamily:"monospace",fontWeight:700}},icon),React.createElement("span",{style:{fontFamily:"'Orbitron'",fontSize:"clamp(9px,2.2vw,12px)",letterSpacing:2}},label.toUpperCase())));
}

function Sec({label,children}){
  return(
    React.createElement("div",{style:{marginBottom:14}},React.createElement("div",{style:{color:"#a78bfa",fontFamily:"'Orbitron'",fontSize:"clamp(8px,2vw,10px)",letterSpacing:3,marginBottom:8}},label),children)
  );
}

function Sli({label,value,onChange,muted}){
  const volIcon=value===0?"0":value<40?"L":value<75?"M":"H";
  return(
    React.createElement("div",{style:{display:"flex",alignItems:"center",gap:10,marginBottom:12}},React.createElement("span",{style:{color:"#d1d5db",fontSize:"clamp(10px,2.5vw,12px)",width:54,fontFamily:"'Exo 2'",flexShrink:0}},label),React.createElement("div",{style:{flex:1,position:"relative"}},React.createElement("input",{type:"range",min:0,max:100,value:value,onChange:e=>onChange(Number(e.target.value)),style:{accentColor:muted?"#6b7280":"#a78bfa"}})),React.createElement("div",{style:{display:"flex",alignItems:"center",gap:5,flexShrink:0}},React.createElement("span",{style:{color:muted?"#6b7280":"#9ca3af",fontSize:"clamp(9px,2vw,11px)",width:28,textAlign:"right",fontVariantNumeric:"tabular-nums"}},value,'%'),React.createElement("div",{style:{width:20,height:20,borderRadius:4,background:muted?"rgba(107,114,128,0.3)":"rgba(167,139,250,0.2)",
          border:`1px solid ${muted?"rgba(107,114,128,0.4)":"rgba(167,139,250,0.4)"}`,
          display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}},React.createElement("span",{style:{fontSize:8,fontWeight:700,color:muted?"#6b7280":"#a78bfa",fontFamily:"monospace"}},volIcon))))
  );
}

function TokPick({selected,blocked,onSelect}){
  return(
    React.createElement("div",{style:{display:"flex",flexWrap:"wrap",gap:"clamp(4px,1.5vw,8px)"}},CELESTIAL_KEYS.map(key=>{
        const isSel=selected===key,isBlk=blocked===key;
        return(
          React.createElement("button",{key:key,onClick:()=>!isBlk&&onSelect(key),title:key,style:{display:"flex",flexDirection:"column",alignItems:"center",gap:3,
              padding:"clamp(4px,1.2vw,7px) clamp(3px,1vw,5px)",borderRadius:10,
              minWidth:"clamp(44px,12vw,56px)",
              border:`1.5px solid ${isSel?CELESTIAL[key].color:"rgba(255,255,255,.1)"}`,
              background:isSel?"rgba(255,255,255,.08)":"rgba(0,0,0,.35)",
              cursor:isBlk?"not-allowed":"pointer",opacity:isBlk?.22:1,transition:"all .2s",
              boxShadow:isSel?`0 0 12px ${CELESTIAL[key].color}`:"none",
              touchAction:"manipulation"}},React.createElement(PlanetToken,{type:key,size:Math.min(38,Math.floor(window.innerWidth/8)),glow:isSel,showName:true}))
        );
      }))
  );
}

const hSty={fontFamily:"'Orbitron'",color:"#e0d0ff",fontSize:"clamp(14px,4vw,20px)",fontWeight:700,letterSpacing:"clamp(2px,1vw,5px)",marginBottom:"clamp(12px,2.5vh,20px)"};
function btnSty(bg,bg2,outlined=false){return{background:outlined?bg:`linear-gradient(135deg,${bg},${bg2})`,border:outlined?"1px solid rgba(255,255,255,.17)":"none",borderRadius:10,padding:"clamp(8px,1.8vh,12px) clamp(18px,5vw,30px)",color:"#fff",fontFamily:"'Orbitron'",fontSize:"clamp(10px,2.5vw,13px)",fontWeight:700,letterSpacing:2,transition:"all .25s",boxShadow:outlined?"none":`0 4px 20px ${bg}50`,touchAction:"manipulation",WebkitTapHighlightColor:"transparent"};}
const bkSty={background:"rgba(4,4,20,0.72)",border:"1px solid rgba(255,255,255,.22)",borderRadius:8,padding:"clamp(4px,1vh,6px) clamp(10px,3vw,16px)",color:"#d1d5db",fontFamily:"'Orbitron'",fontSize:"clamp(8px,2vw,10px)",letterSpacing:2,touchAction:"manipulation",WebkitTapHighlightColor:"transparent",backdropFilter:"blur(8px)",textShadow:"0 1px 4px rgba(0,0,0,0.9)"};
function optSty(active){return{background:active?"rgba(112,50,190,.3)":"rgba(255,255,255,.05)",border:`1px solid ${active?"#a78bfa":"rgba(255,255,255,.12)"}`,borderRadius:8,padding:"clamp(4px,1vh,6px) clamp(8px,2.5vw,14px)",color:active?"#e0d0ff":"#9ca3af",fontFamily:"'Exo 2'",fontSize:"clamp(10px,2.5vw,13px)",cursor:"pointer",transition:"all .2s",touchAction:"manipulation"};}


const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(React.createElement(Connect4Space, null));

  </script>
</body>
</html>
