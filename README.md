<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Frame & Flow – Digital Marketing</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#060608;--surface:#0e0e12;--surface2:#141418;
  --accent:#7C5CFC;--accent2:#FC5C7D;--accent3:#56CCF2;--gold:#F7C948;
  --text:#F2F0FF;--muted:#6B6880;--border:rgba(255,255,255,0.07);
  --font-head:'Syne',sans-serif;--font-body:'DM Sans',sans-serif;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:var(--font-body);font-weight:300;overflow-x:hidden;perspective:1px}

/* CURSOR */
.cursor{width:8px;height:8px;background:#fff;border-radius:50%;position:fixed;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);mix-blend-mode:difference;transition:transform .1s}
.cursor-ring{width:38px;height:38px;border:1.5px solid rgba(124,92,252,0.55);border-radius:50%;position:fixed;pointer-events:none;z-index:9998;transform:translate(-50%,-50%)}

/* CANVAS */
#bgCanvas{position:fixed;top:0;left:0;width:100%;height:100%;z-index:0;pointer-events:none}

/* 3D SCROLL LAYER WRAPPER */
.scene{position:relative;z-index:1;transform-style:preserve-3d}

/* NAV */
nav{
  position:fixed;top:0;left:0;right:0;z-index:200;
  display:flex;align-items:center;justify-content:space-between;
  padding:1.1rem 5vw;
  background:rgba(6,6,8,0.72);backdrop-filter:blur(22px);
  border-bottom:1px solid var(--border);
}
.nav-logo img{height:44px;width:auto;display:block;filter:brightness(1.1)}
.nav-links{display:flex;gap:2rem}
.nav-links a{font-size:.78rem;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);text-decoration:none;transition:color .2s}
.nav-links a:hover{color:var(--text)}
.nav-cta{
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  color:#fff;padding:.55rem 1.4rem;border-radius:2rem;
  font-size:.78rem;font-weight:500;letter-spacing:.04em;text-decoration:none;
  transition:.2s;box-shadow:0 0 26px rgba(124,92,252,0.3);white-space:nowrap;
}
.nav-cta:hover{opacity:.9;transform:translateY(-1px)}

/* PARALLAX FLOATING ORBS */
.orb{position:fixed;border-radius:50%;pointer-events:none;z-index:0;filter:blur(80px);will-change:transform}
.orb1{width:600px;height:600px;background:radial-gradient(circle,rgba(124,92,252,0.18),transparent 70%);top:-10%;left:-10%}
.orb2{width:500px;height:500px;background:radial-gradient(circle,rgba(252,92,125,0.14),transparent 70%);top:30%;right:-8%}
.orb3{width:400px;height:400px;background:radial-gradient(circle,rgba(86,204,242,0.12),transparent 70%);bottom:10%;left:20%}

/* HERO */
.hero{
  min-height:100vh;display:flex;align-items:center;
  padding:10rem 5vw 6rem;position:relative;z-index:1;
  transform-style:preserve-3d;
}
.hero-inner{max-width:820px;position:relative}

/* 3D floating cards behind hero text */
.hero-3d-card{
  position:absolute;border-radius:20px;pointer-events:none;
  border:1px solid var(--border);backdrop-filter:blur(6px);
  background:rgba(255,255,255,0.03);
  animation:float3d 6s ease-in-out infinite;
  will-change:transform;
}
.hero-3d-card:nth-child(1){width:180px;height:100px;right:-60px;top:40px;animation-delay:0s;transform:rotateY(-12deg) rotateX(6deg)}
.hero-3d-card:nth-child(2){width:140px;height:80px;right:60px;top:-30px;animation-delay:2s;transform:rotateY(-8deg) rotateX(4deg)}
.hero-3d-card:nth-child(3){width:120px;height:70px;right:-20px;bottom:20px;animation-delay:4s;transform:rotateY(-15deg) rotateX(8deg)}
@keyframes float3d{
  0%,100%{transform:rotateY(-12deg) rotateX(6deg) translateY(0)}
  50%{transform:rotateY(-10deg) rotateX(8deg) translateY(-12px)}
}

.hero-eyebrow{
  display:inline-flex;align-items:center;gap:.6rem;
  background:rgba(124,92,252,0.1);border:1px solid rgba(124,92,252,0.25);
  border-radius:2rem;padding:.38rem 1.1rem;
  font-size:.72rem;letter-spacing:.14em;text-transform:uppercase;color:var(--accent);
  margin-bottom:2rem;animation:fadeUp .8s .1s both;
}
.hero-eyebrow::before{content:'';width:6px;height:6px;background:var(--accent);border-radius:50%;animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.3;transform:scale(1.5)}}

h1{font-family:var(--font-head);font-size:clamp(3.2rem,7.5vw,6.5rem);font-weight:800;line-height:.92;letter-spacing:-0.05em;animation:fadeUp .9s .2s both}
.h1-g{display:block;background:linear-gradient(135deg,var(--accent) 0%,var(--accent2) 50%,var(--accent3) 100%);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.hero-sub{margin-top:2rem;font-size:1.05rem;color:var(--muted);max-width:500px;line-height:1.75;animation:fadeUp .8s .35s both}

.hero-btns{display:flex;gap:1rem;margin-top:2.5rem;flex-wrap:wrap;animation:fadeUp .8s .5s both}
.btn-p{background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;padding:.95rem 2.2rem;border-radius:2rem;font-weight:500;font-size:.88rem;text-decoration:none;transition:.25s;box-shadow:0 0 40px rgba(124,92,252,0.22);display:inline-flex;align-items:center;gap:.5rem}
.btn-p:hover{transform:translateY(-3px) scale(1.02);box-shadow:0 0 60px rgba(124,92,252,0.4)}
.btn-g{border:1px solid rgba(255,255,255,0.12);color:var(--text);padding:.95rem 2.2rem;border-radius:2rem;font-size:.88rem;text-decoration:none;transition:.25s;display:inline-flex;align-items:center;gap:.5rem;backdrop-filter:blur(8px)}
.btn-g:hover{border-color:var(--accent);transform:translateY(-3px)}

.hero-stats{display:flex;gap:3.5rem;margin-top:5rem;animation:fadeUp .8s .65s both}
/* Fixed Line 101 */
.sn { 
    font-family: var(--font-head); font-size: 2.4rem; font-weight: 800; 
    background: linear-gradient(to right, #fff, #ccc);
    -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent; 
}
.sl{font-size:.7rem;color:var(--muted);letter-spacing:.1em;text-transform:uppercase;margin-top:.4rem}

/* MARQUEE */
.mq-wrap{overflow:hidden;border-top:1px solid var(--border);border-bottom:1px solid var(--border);padding:1.2rem 0;background:rgba(14,14,18,0.9);position:relative;z-index:1}
.mq-track{display:flex;gap:2.5rem;width:max-content;animation:mq 24s linear infinite}
.mq-item{font-family:var(--font-head);font-size:.8rem;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);white-space:nowrap;display:flex;align-items:center;gap:.6rem}
.mq-item em{color:var(--accent);font-style:normal}
@keyframes mq{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* SECTIONS */
section{padding:7rem 5vw;position:relative;z-index:1}
.stag{font-size:.7rem;letter-spacing:.18em;text-transform:uppercase;color:var(--accent);margin-bottom:.8rem;display:flex;align-items:center;gap:.6rem}
.stag::before{content:'';width:20px;height:1px;background:var(--accent)}
h2{font-family:var(--font-head);font-size:clamp(2.2rem,4.5vw,3.4rem);font-weight:800;letter-spacing:-0.04em;line-height:1}

/* 3D SECTION DIVIDERS */
.divider-3d{
  height:120px;position:relative;z-index:1;overflow:hidden;
  background:linear-gradient(180deg,transparent,rgba(14,14,18,0.95));
}

/* SERVICES */
.svc-intro{display:flex;align-items:flex-end;justify-content:space-between;gap:2rem;flex-wrap:wrap;margin-bottom:4rem}
.svc-intro p{color:var(--muted);max-width:340px;font-size:.88rem;line-height:1.75}
.svc-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--border);border-radius:24px;overflow:hidden}
.svc-card{
  background:var(--surface);padding:2.6rem 2.1rem;
  transition:background .3s,transform .4s;position:relative;overflow:hidden;cursor:default;
  transform-style:preserve-3d;
}
.svc-card:hover{background:var(--surface2);transform:translateZ(8px) scale(1.01)}
.svc-n{font-family:var(--font-head);font-size:.62rem;letter-spacing:.2em;color:var(--muted);margin-bottom:1.4rem}
.svc-i{font-size:1.8rem;margin-bottom:1rem;display:block}
.svc-card h3{font-family:var(--font-head);font-size:1rem;font-weight:700;margin-bottom:.5rem;letter-spacing:-0.02em}
.svc-card p{font-size:.83rem;color:var(--muted);line-height:1.65}

/* AI VIDEO */
#ai-video{background:var(--surface)}
.aiv-grid{display:grid;grid-template-columns:1fr 1fr;gap:6rem;align-items:center}
.aiv-pbox{background:rgba(124,92,252,0.06);border:1px solid rgba(124,92,252,0.2);border-radius:20px;padding:2rem;margin-top:1.5rem}
/* Fixed Line 151 */
.aiv-amt{font-family:var(--font-head);font-size:2.9rem;font-weight:800;background:linear-gradient(90deg,var(--accent),var(--accent3));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.aiv-lbl{font-size:.7rem;color:var(--muted);letter-spacing:.1em;text-transform:uppercase;margin-bottom:1.2rem}
.aiv-ul{list-style:none;display:flex;flex-direction:column;gap:.6rem}
.aiv-ul li{font-size:.84rem;display:flex;gap:.65rem;align-items:center}
.aiv-ul li::before{content:'✦';color:var(--accent);font-size:.58rem;flex-shrink:0}
.vid-wrap{
  border-radius:24px;overflow:hidden;
  border:1px solid rgba(124,92,252,0.25);
  box-shadow:0 0 80px rgba(124,92,252,0.18),0 40px 80px rgba(0,0,0,0.4);
  position:relative;
  transform:perspective(800px) rotateY(-4deg) rotateX(2deg);
  transition:transform .5s;
}
.vid-wrap:hover{transform:perspective(800px) rotateY(0deg) rotateX(0deg)}
.vid-wrap video{width:100%;display:block}
.vid-badge{position:absolute;bottom:1rem;left:1rem;background:rgba(0,0,0,0.75);backdrop-filter:blur(10px);border:1px solid rgba(124,92,252,0.4);border-radius:2rem;padding:.38rem .95rem;font-size:.68rem;color:var(--accent);font-family:var(--font-head);letter-spacing:.1em;text-transform:uppercase}

/* PACKAGES */
#packages{background:var(--bg)}
.pkg-hd{display:flex;align-items:flex-end;justify-content:space-between;flex-wrap:wrap;gap:1rem;margin-bottom:3.5rem}
.pkg-note{color:var(--muted);font-size:.84rem;max-width:280px;line-height:1.7}
.pkg-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.5rem;perspective:1000px}
.pc{
  background:var(--surface);border:1px solid var(--border);border-radius:24px;
  padding:2.5rem;display:flex;flex-direction:column;position:relative;
  transition:border-color .3s,transform .4s,box-shadow .4s;
  transform-style:preserve-3d;
}
.pc:hover{transform:translateY(-10px) rotateX(2deg);box-shadow:0 30px 60px rgba(0,0,0,0.4),0 0 40px rgba(124,92,252,0.1)}
.pc.feat{border-color:rgba(124,92,252,0.4);background:linear-gradient(160deg,rgba(124,92,252,0.09) 0%,var(--surface) 55%)}
.pc.feat:hover{border-color:rgba(124,92,252,0.7);box-shadow:0 30px 60px rgba(0,0,0,0.4),0 0 60px rgba(124,92,252,0.2)}
.pc-badge{position:absolute;top:-13px;left:50%;transform:translateX(-50%);background:linear-gradient(90deg,var(--accent),var(--accent2));color:#fff;font-size:.64rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;padding:.3rem 1rem;border-radius:2rem;white-space:nowrap}
.pc-tier{font-size:.66rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);margin-bottom:.55rem}
.pc-amt{font-family:var(--font-head);font-size:2.7rem;font-weight:800;letter-spacing:-0.04em;line-height:1}
.pc-amt sup{font-size:1.2rem;color:var(--accent)}
.pc-amt .mo{font-family:var(--font-body);font-size:.86rem;font-weight:300;color:var(--muted)}
.pc-desc{font-size:.82rem;color:var(--muted);margin:.7rem 0 1.4rem;line-height:1.6}
.pc-div{border:none;border-top:1px solid var(--border);margin:.4rem 0 1rem}
.pc-ul{list-style:none;flex:1;display:flex;flex-direction:column;gap:.22rem}
.pc-ul li{font-size:.83rem;padding:.42rem 0;border-bottom:1px solid var(--border);display:flex;gap:.6rem;align-items:flex-start}
.pc-ul li:last-child{border-bottom:none}
.pc-ul li::before{content:'✦';color:var(--accent);font-size:.55rem;margin-top:.28rem;flex-shrink:0}
.pc-cta{display:block;text-align:center;margin-top:1.8rem;padding:.88rem;border-radius:2rem;font-size:.82rem;font-weight:500;letter-spacing:.04em;text-decoration:none;transition:.2s;border:1px solid rgba(124,92,252,0.3);color:var(--accent)}
.pc.feat .pc-cta{background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;border:none;box-shadow:0 0 28px rgba(124,92,252,0.28)}
.pc-cta:hover{opacity:.85;transform:translateY(-1px)}

.ao-wrap{margin-top:3rem}
.ao-wrap h3{font-family:var(--font-head);font-size:1.1rem;font-weight:700;margin-bottom:1.1rem}
.ao-row{display:flex;flex-wrap:wrap;gap:.75rem}
.ao-chip{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:.68rem 1.2rem;font-size:.8rem;display:flex;align-items:center;gap:.5rem;transition:.2s}
.ao-chip:hover{border-color:rgba(124,92,252,0.35);transform:translateY(-2px)}
.ao-chip strong{color:var(--accent);font-family:var(--font-head)}

/* ABOUT */
#about{background:var(--surface)}
.ab-grid{display:grid;grid-template-columns:1fr 1fr;gap:6rem;align-items:center}
.ab-card{
  background:var(--bg);border:1px solid var(--border);border-radius:24px;padding:2.8rem;
  position:relative;overflow:hidden;
  transform:perspective(800px) rotateY(3deg);transition:transform .5s;
}
.ab-card:hover{transform:perspective(800px) rotateY(0deg)}
.ab-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,var(--accent),var(--accent2),var(--accent3))}
.ab-name{font-family:var(--font-head);font-size:1.9rem;font-weight:800;letter-spacing:-0.04em;margin-bottom:.28rem}
.ab-role{font-size:.7rem;letter-spacing:.12em;text-transform:uppercase;color:var(--accent);margin-bottom:1.4rem}
.ab-bio{color:var(--muted);font-size:.85rem;line-height:1.75}
.exp-list{display:flex;flex-direction:column;gap:.8rem;margin-top:1.4rem}
.exp-item{display:flex;gap:.8rem;align-items:flex-start}
.exp-icon{width:36px;height:36px;border-radius:9px;background:rgba(124,92,252,0.1);border:1px solid rgba(124,92,252,0.18);display:flex;align-items:center;justify-content:center;font-size:.86rem;flex-shrink:0}
.exp-role{font-size:.8rem;font-weight:500}
.exp-co{font-size:.7rem;color:var(--accent);margin-top:.1rem}
.sk-tags{display:flex;flex-wrap:wrap;gap:.45rem;margin-top:1.4rem}
.sk-tag{background:rgba(124,92,252,0.08);border:1px solid rgba(124,92,252,0.18);color:var(--accent);border-radius:2rem;padding:.25rem .8rem;font-size:.7rem;letter-spacing:.04em}
.ab-text h2{margin-bottom:1.4rem}
.ab-text p{color:var(--muted);line-height:1.8;font-size:.88rem;margin-bottom:.9rem}
.gbox{background:rgba(247,201,72,0.05);border:1px solid rgba(247,201,72,0.18);border-radius:16px;padding:1.4rem;margin-top:1.8rem}
.gbox h4{color:var(--gold);font-family:var(--font-head);font-size:.9rem;font-weight:700;margin-bottom:.7rem}
.gbox ul{list-style:none;display:flex;flex-direction:column;gap:.45rem}
.gbox li{font-size:.82rem;color:var(--muted);display:flex;gap:.55rem}
.gbox li::before{content:'→';color:var(--gold);flex-shrink:0}

/* CONTACT */
#contact{background:var(--bg)}
.ct-grid{display:grid;grid-template-columns:1fr 1.1fr;gap:5rem;align-items:start}
.ct-info h2{margin-bottom:1.1rem}
.ct-info p{color:var(--muted);line-height:1.8;font-size:.88rem;margin-bottom:2rem}
.cm{display:flex;align-items:center;gap:.9rem;padding:.9rem 0;border-bottom:1px solid var(--border)}
.cm:last-of-type{border-bottom:none}
.cm-icon{width:42px;height:42px;border-radius:10px;background:rgba(124,92,252,0.1);border:1px solid rgba(124,92,252,0.18);display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0}
.cm-lbl{font-size:.68rem;letter-spacing:.1em;text-transform:uppercase;color:var(--muted)}
.cm-val{font-size:.85rem;font-weight:500;margin-top:.1rem}
.fbox{background:var(--surface);border:1px solid var(--border);border-radius:24px;padding:2.6rem;transform:perspective(800px) rotateY(-3deg);transition:transform .5s}
.fbox:focus-within{transform:perspective(800px) rotateY(0deg)}
.f-title{font-family:var(--font-head);font-size:1.35rem;font-weight:700;margin-bottom:.3rem;letter-spacing:-0.02em}
.f-sub{font-size:.76rem;color:var(--muted);margin-bottom:1.8rem}
.frow{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:.9rem}
.fg{display:flex;flex-direction:column;gap:.42rem;margin-bottom:.88rem}
.fg label{font-size:.68rem;letter-spacing:.1em;text-transform:uppercase;color:var(--muted)}
.fg input,.fg select,.fg textarea{background:var(--bg);border:1px solid var(--border);border-radius:10px;padding:.8rem 1rem;color:var(--text);font-family:var(--font-body);font-size:.85rem;transition:border-color .2s,box-shadow .2s;outline:none;appearance:none;-webkit-appearance:none}
.fg input:focus,.fg select:focus,.fg textarea:focus{border-color:var(--accent);box-shadow:0 0 0 3px rgba(124,92,252,0.12)}
.fg input::placeholder,.fg textarea::placeholder{color:var(--muted)}
.fg textarea{resize:vertical;min-height:88px}
.fg select option{background:#111}
.sub-btn{width:100%;padding:1rem;background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;border:none;border-radius:2rem;font-family:var(--font-body);font-size:.9rem;font-weight:500;cursor:pointer;transition:.25s;display:flex;align-items:center;justify-content:center;gap:.55rem;box-shadow:0 0 36px rgba(124,92,252,0.2)}
.sub-btn:hover{opacity:.9;transform:translateY(-2px);box-shadow:0 0 56px rgba(124,92,252,0.38)}
.sub-btn:disabled{opacity:.4;cursor:not-allowed;transform:none}
.f-note{text-align:center;font-size:.68rem;color:var(--muted);margin-top:.75rem}
.suc-box{display:none;background:rgba(124,92,252,0.06);border:1px solid rgba(124,92,252,0.25);border-radius:20px;padding:2.5rem;text-align:center}
.suc-box h3{font-family:var(--font-head);font-size:1.2rem;margin:.7rem 0 .4rem}
.suc-box p{font-size:.83rem;color:var(--muted)}

/* FOOTER */
footer{padding:2.5rem 5vw;border-top:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:1rem;position:relative;z-index:1}
/* Fixed Line 295 */
.f-logo img{height:36px;width:auto;filter:brightness(1.1)}
.f-copy{font-size:.75rem;color:var(--muted)}

/* SCROLL REVEAL */
.reveal{opacity:0;transform:translateY(40px) rotateX(6deg);transform-origin:top center;transition:opacity .8s ease,transform .8s ease}
.reveal.visible{opacity:1;transform:translateY(0) rotateX(0deg)}
.reveal-left{opacity:0;transform:translateX(-40px);transition:opacity .8s ease,transform .8s ease}
.reveal-left.visible{opacity:1;transform:translateX(0)}
.reveal-right{opacity:0;transform:translateX(40px);transition:opacity .8s ease,transform .8s ease}
.reveal-right.visible{opacity:1;transform:translateX(0)}

/* RESPONSIVE */
@media(max-width:1000px){.svc-grid{grid-template-columns:repeat(2,1fr) !important}.pkg-grid{grid-template-columns:1fr}.aiv-grid,.ab-grid,.ct-grid{grid-template-columns:1fr;gap:3rem}.hero-3d-card{display:none}}
@media(max-width:700px){h1{font-size:2.8rem}.hero-stats{gap:2rem}.nav-links{display:none}.frow{grid-template-columns:1fr}.svc-grid{grid-template-columns:1fr}.fbox{padding:1.5rem}.hero-btns{flex-direction:column}.vid-wrap{transform:none}.ab-card{transform:none}.fbox{transform:none}}
</style>
</head>
<body>

<canvas id="bgCanvas"></canvas>
<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<div class="orb orb1" id="orb1"></div>
<div class="orb orb2" id="orb2"></div>
<div class="orb orb3" id="orb3"></div>

<nav>
  <div class="nav-logo">
    <img src="logo.jpg" alt="Frame & Flow" onerror="this.style.display='none';this.nextElementSibling.style.display='block'">
    <span style="display:none;font-family:'Syne',sans-serif;font-size:1.2rem;font-weight:800;background:linear-gradient(90deg,#7C5CFC,#FC5C7D);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent">Frame&Flow</span>
  </div>
  <div class="nav-links">
    <a href="#services">Services</a>
    <a href="#ai-video">AI Video</a>
    <a href="#packages">Packages</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </div>
  <a href="#contact" class="nav-cta">Get a Quote →</a>
</nav>

<section class="hero" id="home">
  <div class="hero-inner">
    <div class="hero-3d-card"></div>
    <div class="hero-3d-card"></div>
    <div class="hero-3d-card"></div>
    <div class="hero-eyebrow">✦ Digital Marketing Studio</div>
    <h1>We Make Brands<span class="h1-g">Unforgettable.</span></h1>
    <p class="hero-sub">Premium content, reels, posters and social media strategy — crafted to turn your audience into customers.</p>
    <div class="hero-btns">
      <a href="#packages" class="btn-p">See Packages →</a>
      <a href="#contact" class="btn-g">📩 Get in Touch</a>
    </div>
    <div class="hero-stats">
      <div><div class="sn">30+</div><div class="sl">Happy Clients</div></div>
      <div><div class="sn">100%</div><div class="sl">On-Time Delivery</div></div>
      <div><div class="sn">8</div><div class="sl">Packages</div></div>
    </div>
  </div>
</section>

<div class="mq-wrap">
  <div class="mq-track">
    <span class="mq-item"><em>✦</em> Video Reels</span><span class="mq-item"><em>✦</em> Poster Design</span><span class="mq-item"><em>✦</em> Social Media Management</span><span class="mq-item"><em>✦</em> AI Product Videos</span><span class="mq-item"><em>✦</em> Website Development</span><span class="mq-item"><em>✦</em> SEO & Google Ranking</span><span class="mq-item"><em>✦</em> Brand Strategy</span><span class="mq-item"><em>✦</em> Copywriting</span>
    <span class="mq-item"><em>✦</em> Video Reels</span><span class="mq-item"><em>✦</em> Poster Design</span><span class="mq-item"><em>✦</em> Social Media Management</span><span class="mq-item"><em>✦</em> AI Product Videos</span><span class="mq-item"><em>✦</em> Website Development</span><span class="mq-item"><em>✦</em> SEO & Google Ranking</span><span class="mq-item"><em>✦</em> Brand Strategy</span><span class="mq-item"><em>✦</em> Copywriting</span>
  </div>
</div>

<section id="services">
  <div class="svc-intro reveal">
    <div><div class="stag">What We Do</div><h2>Services Built<br>for Your Brand & SEO</h2></div>
    <p>From trend-driven reels to Google SEO — every deliverable is polished, on-brand, and drives real results.</p>
  </div>
  <div class="svc-grid" style="grid-template-columns:repeat(4,1fr)">
    <div class="svc-card reveal"><div class="svc-n">01</div><span class="svc-i">🎬</span><h3>Video Reels</h3><p>High-quality, trend-driven short-form videos to boost engagement and reach on Instagram & beyond.</p></div>
    <div class="svc-card reveal"><div class="svc-n">02</div><span class="svc-i">🎨</span><h3>Creative Poster Design</h3><p>Eye-catching graphic designs and promotional posters that elevate your brand to a premium visual identity.</p></div>
    <div class="svc-card reveal"><div class="svc-n">03</div><span class="svc-i">📱</span><h3>Social Media Management</h3><p>Complete page handling — strategy, creation, posting — transforming your profile into a business-focused presence.</p></div>
    <div class="svc-card reveal"><div class="svc-n">04</div><span class="svc-i">🔍</span><h3>SEO Optimization</h3><p>Get found on Google. We optimize your business so it ranks higher in search — driving real, organic traffic to you.</p></div>
    <div class="svc-card reveal"><div class="svc-n">05</div><span class="svc-i">🌐</span><h3>Website Development</h3><p>Clean, modern websites built to convert visitors into customers and reflect your brand at its very best.</p></div>
    <div class="svc-card reveal"><div class="svc-n">06</div><span class="svc-i">📣</span><h3>Promotional Content</h3><p>Anchor-hosted promo videos and brand storytelling designed to bring more customers through your door.</p></div>
    <div class="svc-card reveal" style="background:linear-gradient(135deg,rgba(124,92,252,0.12),rgba(86,204,242,0.06))"><div class="svc-n">07</div><span class="svc-i">🤖</span><h3>AI Product Videos</h3><p>Cutting-edge AI-generated product visuals that make your offering stand out. Cinematic quality, fast turnaround.</p></div>
    <div class="svc-card reveal"><div class="svc-n">08</div><span class="svc-i">📊</span><h3>Content Strategy</h3><p>Data-driven content planning that aligns with trends and turns your brand into a consistent, recognizable presence.</p></div>
  </div>
</section>

<section id="ai-video">
  <div class="aiv-grid">
    <div class="reveal-left">
      <div class="stag">AI Video Production</div>
      <h2>Next-Level<br>Product Videos</h2>
      <p style="color:var(--muted);line-height:1.8;margin:1.2rem 0;font-size:.88rem">Cinematic, AI-generated product videos that make your brand look premium — without the cost of a full production crew. Perfect for ads, social media, and product launches.</p>
      <div class="aiv-pbox">
        <div style="display:flex;align-items:baseline;gap:.5rem">
          <div class="aiv-amt">₹18000,</div>
          <div style="font-size:.75rem;color:var(--muted);letter-spacing:.06em">STARTING PRICE</div>
        </div>
        <div class="aiv-lbl" style="margin-top:.2rem">Per AI Video · Prices vary by complexity</div>
        <ul class="aiv-ul">
          <li>Cinematic AI-generated visuals</li>
          <li>Custom to your product & brand identity</li>
          <li>Ready for ads & social media</li>
          <li>Fast turnaround delivery</li>
        </ul>
        <a href="#contact" class="btn-p" style="display:inline-flex;margin-top:1.5rem;font-size:.82rem;padding:.72rem 1.7rem">Order AI Video →</a>
      </div>
    </div>
    <div class="reveal-right">
      <div class="vid-wrap">
        <video src="SaveGram_App_AQMVQMc75Y9pThy9SQRN1sZKrw2T_5SsSWPrLMtz0_WmdNRh3T-HaGWe5-jaaPZt_dX6zk0098rlbbgorCWxS56w.mp4" autoplay muted loop playsinline></video>
        <div class="vid-badge">🤖 AI Generated</div>
      </div>
    </div>
  </div>
</section>

<section id="packages">
  <div class="pkg-hd reveal">
    <div><div class="stag">Pricing</div><h2>Transparent Packages,<br>Real Results</h2></div>
    <p class="pkg-note">25% advance to kick off. Balance due before final delivery. No hidden fees.</p>
  </div>

  <div style="margin-bottom:1rem" class="reveal">
    <div style="display:inline-flex;align-items:center;gap:.6rem;font-family:var(--font-head);font-size:.72rem;letter-spacing:.15em;text-transform:uppercase;color:var(--accent);margin-bottom:1.5rem">
      <span style="width:20px;height:1px;background:var(--accent);display:inline-block"></span>
      Content Packages
    </div>
  </div>
  <div class="pkg-grid" style="margin-bottom:2rem">
    <div class="pc reveal">
      <div class="pc-tier">Starter Plan</div>
      <div class="pc-amt"><sup>₹</sup>5,000<span class="mo"> / mo</span></div>
      <div class="pc-desc">Perfect for individuals and small brands starting out.</div>
      <hr class="pc-div">
      <ul class="pc-ul"><li>4 Videos (Reels — weekly 1 video)</li><li>2 Creative Posters</li><li>Basic content support</li></ul>
      <a href="#contact" class="pc-cta">Get Started →</a>
    </div>
    <div class="pc feat reveal">
      <div class="pc-badge">Recommended</div>
      <div class="pc-tier">Growth Plan</div>
      <div class="pc-amt"><sup>₹</sup>10,000<span class="mo"> / mo</span></div>
      <div class="pc-desc">For consistent content and better audience engagement.</div>
      <hr class="pc-div">
      <ul class="pc-ul"><li>8 Videos (Reels — weekly 2 videos)</li><li>4 Creative Posters</li><li>Trend-based content approach</li></ul>
      <a href="#contact" class="pc-cta">Get Started →</a>
    </div>
    <div class="pc reveal">
      <div class="pc-tier">Premium Plan</div>
      <div class="pc-amt"><sup>₹</sup>15,000<span class="mo"> / mo</span></div>
      <div class="pc-desc">For brands aiming for a strong, professional presence.</div>
      <hr class="pc-div">
      <ul class="pc-ul"><li>12 Videos (Reels — weekly 3 videos)</li><li>6 Creative Posters</li><li>Advanced content strategy</li></ul>
      <a href="#contact" class="pc-cta">Get Started →</a>
    </div>
    <div class="pc reveal">
      <div class="pc-badge">Best for Growth</div>
      <div class="pc-tier">Elite Plan</div>
      <div class="pc-amt"><sup>₹</sup>20,000<span class="mo"> / mo</span></div>
      <div class="pc-desc">Full monthly content support with premium video volume, posters and SEO built in.</div>
      <hr class="pc-div">
      <ul class="pc-ul"><li>14 Videos (Reels — weekly 3/4 videos)</li><li>8 Creative Posters</li><li>SEO included for Google visibility</li><li>Monthly analytics & content optimization</li></ul>
      <a href="#contact" class="pc-cta">Get Started →</a>
    </div>
  </div>

  <div style="margin-bottom:1rem;margin-top:3.5rem" class="reveal">
    <div style="display:inline-flex;align-items:center;gap:.6rem;font-family:var(--font-head);font-size:.72rem;letter-spacing:.15em;text-transform:uppercase;color:var(--accent3);margin-bottom:1.5rem">
      <span style="width:20px;height:1px;background:var(--accent3);display:inline-block"></span>
      SEO Packages — Get Found on Google
    </div>
  </div>
  <div style="display:grid;grid-template-columns:repeat(2,1fr);gap:1.5rem;margin-bottom:2rem">
    <div class="pc reveal" style="border-color:rgba(86,204,242,0.2)">
      <div class="pc-tier" style="color:var(--accent3)">SEO Basic</div>
      <div class="pc-amt"><sup style="color:var(--accent3)">₹</sup>5,000<span class="mo"> / mo</span></div>
      <div class="pc-desc">Get your business indexed, visible and climbing Google search rankings.</div>
      <hr class="pc-div">
      <ul class="pc-ul">
        <li>Google My Business setup & optimization</li>
        <li>On-page SEO (titles, meta, keywords)</li>
        <li>Basic keyword research</li>
        <li>Monthly performance report</li>
      </ul>
      <a href="#contact" class="pc-cta" style="border-color:rgba(86,204,242,0.35);color:var(--accent3)">Get Started →</a>
    </div>
    <div class="pc reveal" style="border-color:rgba(86,204,242,0.45);background:linear-gradient(160deg,rgba(86,204,242,0.07) 0%,var(--surface) 55%);position:relative">
      <div class="pc-badge" style="background:linear-gradient(90deg,#1a8fe0,var(--accent3))">🔍 Rank #1 on Google</div>
      <div class="pc-tier" style="color:var(--accent3)">SEO Professional</div>
      <div class="pc-amt"><sup style="color:var(--accent3)">₹</sup>12,000<span class="mo"> / mo</span></div>
      <div class="pc-desc">Your store highlighted at the very top of Google search — customers find you first, every time.</div>
      <hr class="pc-div">
      <ul class="pc-ul">
        <li>Everything in SEO Basic</li>
        <li>Google Ads management & targeting</li>
        <li>Advanced keyword & competitor analysis</li>
        <li>Local SEO — your store pops up first!</li>
        <li>Google Shopping / Maps optimization</li>
        <li>Bi-weekly detailed ranking reports</li>
      </ul>
      <a href="#contact" class="pc-cta" style="background:linear-gradient(135deg,#1a8fe0,var(--accent3));color:#000;border:none;box-shadow:0 0 28px rgba(86,204,242,0.25)">Get Ranked First →</a>
    </div>
  </div>

  <div style="margin-top:3.5rem" class="reveal">
    <div style="display:inline-flex;align-items:center;gap:.6rem;font-family:var(--font-head);font-size:.72rem;letter-spacing:.15em;text-transform:uppercase;color:var(--gold);margin-bottom:1.5rem">
      <span style="width:20px;height:1px;background:var(--gold);display:inline-block"></span>
      Ultimate Bundle — Everything in One
    </div>
    <div class="pc" style="border-color:rgba(247,201,72,0.35);background:linear-gradient(135deg,rgba(247,201,72,0.05) 0%,rgba(124,92,252,0.07) 50%,var(--surface) 100%);max-width:100%">
      <div class="pc-badge" style="background:linear-gradient(90deg,var(--gold),#FC5C7D);color:#000;font-size:.68rem;top:-14px">🔥 Best Value — Most Complete</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:2rem;align-items:start">
        <div>
          <div class="pc-tier" style="color:var(--gold)">Video + SEO Bundle</div>
          <div class="pc-amt"><sup style="color:var(--gold)">₹</sup>30000<span class="mo"> / mo</span></div>
          <div class="pc-desc" style="max-width:380px">The complete growth package — premium video content, poster design, AND Google SEO all in one. Maximum reach, maximum impact.</div>
        </div>
        <div>
          <hr class="pc-div">
          <ul class="pc-ul">
            <li><strong style="color:var(--gold)">14 Videos</strong> (Reels — weekly 4 videos)</li>
            <li><strong style="color:var(--gold)">8 Creative Posters</strong> per month</li>
            <li>Advanced trend-based content strategy</li>
            <li><strong style="color:var(--accent3)">SEO Included</strong> — Google ranking optimization</li>
            <li>Your store highlighted & pops up first on Google!</li>
            <li>Monthly analytics & performance report</li>
          </ul>
        </div>
      </div>
      <a href="#contact" class="pc-cta" style="background:linear-gradient(135deg,var(--gold),#FC5C7D);color:#000;border:none;box-shadow:0 0 36px rgba(247,201,72,0.2);margin-top:1.5rem;font-weight:600">Get the Bundle →</a>
    </div>
  </div>

  <div class="ao-wrap reveal">
    <h3>Add-Ons</h3>
    <div class="ao-row">
      <div class="ao-chip">📲 Social Media Page Handling — <strong>₹2,000/mo</strong></div>
      <div class="ao-chip">🎙️ Anchor for Promo Videos — <strong>₹1,000/project</strong></div>
      <div class="ao-chip">🎬 Individual Videos — <strong>₹1,500 each</strong></div>
      <div class="ao-chip">🤖 AI Product Video — <strong>from ₹18000</strong></div>
      <div class="ao-chip">🌐 Website Development — <strong>Custom quote</strong></div>
    </div>
  </div>
</section>

<section id="about">
  <div class="ab-grid">
    <div class="reveal-left">
      <div class="ab-card">
        <div class="ab-name">Yohan Raju</div>
        <div class="ab-role">Creative Digital Marketer & Content Creator</div>
        <p class="ab-bio">Helping businesses grow through content, branding & social media. Currently pursuing BCA at Kristu Jayanti University, Bangalore.</p>
        <div class="exp-list">
          <div class="exp-item"><div class="exp-icon">💼</div><div><div class="exp-role">Digital Marketer & Content Creator</div><div class="exp-co">Toastmark · Jan 2026 – Present</div></div></div>
          <div class="exp-item"><div class="exp-icon">📢</div><div><div class="exp-role">Product Advertiser, Digital Marketing</div><div class="exp-co">Thirdeye Security Solutions · Jul 2023 – Present</div></div></div>
          <div class="exp-item"><div class="exp-icon">📸</div><div><div class="exp-role">Freelance Photographer & Videographer</div><div class="exp-co">Events, Receptions & Brands · Sept 2024 – Present</div></div></div>
          <div class="exp-item"><div class="exp-icon">🎓</div><div><div class="exp-role">BCA — Bachelor of Computer Applications</div><div class="exp-co">Kristu Jayanti University · 2025 – Present</div></div></div>
        </div>
        <div class="sk-tags">
          <span class="sk-tag">CapCut</span><span class="sk-tag">Premiere Pro</span><span class="sk-tag">Canva</span><span class="sk-tag">Photoshop</span><span class="sk-tag">Photography</span><span class="sk-tag">Videography</span><span class="sk-tag">Copywriting</span><span class="sk-tag">HTML/CSS/JS</span>
        </div>
      </div>
    </div>
    <div class="reveal-right">
      <div class="stag">About</div>
      <h2>Marketing That<br>Tells Your Story</h2>
      <p style="color:var(--muted);line-height:1.8;font-size:.88rem;margin-top:1.4rem">Frame & Flow is run by Yohan Raju — a Creative Digital Marketer with hands-on experience at two companies, managing social media, video content, and branding strategies.</p>
      <p style="color:var(--muted);line-height:1.8;font-size:.88rem;margin-top:.9rem">From food & cafe campaigns to security brand ads, every project is executed with precision tools and a sharp eye for what converts.</p>
      <div class="gbox">
        <h4>Our Guarantee</h4>
        <ul>
          <li>Clean, high-quality visuals with attention to detail</li>
          <li>Creative content aligned with current trends</li>
          <li>Premium and professional brand image</li>
          <li>Reliable communication and on-time delivery</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="ct-grid">
    <div class="reveal-left">
      <div class="stag">Get in Touch</div>
      <h2>Let's Build Something<br>Great Together</h2>
      <p style="margin-top:1rem;color:var(--muted);line-height:1.8;font-size:.88rem">Fill out the form and Yohan will respond within 24 hours — via WhatsApp and email.</p>
      <div style="margin-top:2rem">
        <div class="cm"><div class="cm-icon">📱</div><div><div class="cm-lbl">WhatsApp / Phone</div><div class="cm-val">+91 90613 77141</div></div></div>
        <div class="cm"><div class="cm-icon">📧</div><div><div class="cm-lbl">Email</div><div class="cm-val">yohanraju685@gmail.com</div></div></div>
        <div class="cm"><div class="cm-icon">🌐</div><div><div class="cm-lbl">Portfolio</div><div class="cm-val">yohanraju2007.github.io/Portfolio</div></div></div>
        <div class="cm"><div class="cm-icon">📍</div><div><div class="cm-lbl">Based In</div><div class="cm-val">Bangalore, India</div></div></div>
      </div>
    </div>
    <div class="reveal-right">
      <div class="fbox" id="inquiryForm">
        <div class="f-title">Send an Inquiry</div>
        <div class="f-sub">We'll confirm via WhatsApp + Email within 24 hours.</div>
        <div class="frow">
          <div class="fg"><label>Your Name *</label><input type="text" id="name" placeholder="Rahul Sharma"></div>
          <div class="fg"><label>Phone / WhatsApp *</label><input type="tel" id="phone" placeholder="+91 98765 43210"></div>
        </div>
        <div class="fg"><label>Email Address *</label><input type="email" id="email" placeholder="you@brand.com"></div>
        <div class="fg"><label>Brand / Business Name</label><input type="text" id="brand" placeholder="Your Brand Name"></div>
        <div class="fg">
          <label>Package Interested In *</label>
          <select id="package">
            <option value="" disabled selected>Select a package…</option>
            <optgroup label="Content Packages">
              <option>Starter Plan – ₹5,000/mo</option>
              <option>Growth Plan – ₹10,000/mo</option>
              <option>Premium Plan – ₹15,000/mo</option>
            </optgroup>
            <optgroup label="SEO Packages">
              <option>SEO Basic – ₹5,000/mo</option>
              <option>SEO Professional – ₹12,000/mo (Rank #1 on Google)</option>
            </optgroup>
            <optgroup label="Bundle & AI">
              <option>Video + SEO Bundle – ₹30,000/mo (14 Videos + 8 Posters + SEO)</option>
              <option>AI Product Video – from 18000/project</option>
              <option>Individual Videos – ₹1,500 each</option>
            </optgroup>
            <option>Add-Ons Only</option>
            <option>Custom / Not sure yet</option>
          </select>
        </div>
        <div class="fg"><label>Tell Us About Your Brand</label><textarea id="message" placeholder="What do you sell? Goal? Any content ideas?"></textarea></div>
        <button class="sub-btn" id="submitBtn" onclick="submitInquiry()">
          <span id="btnText">Send Inquiry</span><span>→</span>
        </button>
        <p class="f-note">By submitting, you agree to be contacted via WhatsApp & email.</p>
      </div>
      <div class="suc-box" id="successMsg">
        <div style="font-size:2.5rem">✅</div>
        <h3>Inquiry Sent!</h3>
        <p>Yohan will reach out on WhatsApp and email within 24 hours.</p>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="f-logo">
    <img src="logo.jpg" alt="Frame & Flow" onerror="this.style.display='none'">
  </div>
  <div class="f-copy">© 2026 Frame & Flow by Yohan Raju · All rights reserved</div>
</footer>

<script>
/* ── CURSOR ── */
const cur=document.getElementById('cursor'),ring=document.getElementById('cursorRing');
let rx=0,ry=0,mx=window.innerWidth/2,my=window.innerHeight/2;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;cur.style.left=mx+'px';cur.style.top=my+'px'});
(function loop(){rx+=(mx-rx)*.1;ry+=(my-ry)*.1;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(loop)})();

/* ── SCROLL REVEAL ── */
const obs=new IntersectionObserver(e=>e.forEach(x=>{if(x.isIntersecting)x.target.classList.add('visible')}),{threshold:.08});
document.querySelectorAll('.reveal,.reveal-left,.reveal-right').forEach(el=>obs.observe(el));

/* ── 3D PARALLAX SCROLL ── */
let scrollY=0,targetScrollY=0;
window.addEventListener('scroll',()=>{targetScrollY=window.scrollY});

const orb1=document.getElementById('orb1');
const orb2=document.getElementById('orb2');
const orb3=document.getElementById('orb3');

let mouseX=0,mouseY=0;
document.addEventListener('mousemove',e=>{mouseX=(e.clientX/window.innerWidth-.5)*2;mouseY=(e.clientY/window.innerHeight-.5)*2});

(function parallaxLoop(){
  scrollY+=(targetScrollY-scrollY)*.08;
  const s=scrollY;
  orb1.style.transform=`translate(${mouseX*-18}px, ${mouseY*-18+s*-.25}px)`;
  orb2.style.transform=`translate(${mouseX*22}px, ${mouseY*22+s*-.18}px)`;
  orb3.style.transform=`translate(${mouseX*-14}px, ${mouseY*-14+s*-.3}px)`;
  requestAnimationFrame(parallaxLoop);
})();

/* ── WEBGL 3D FLUID ── */
(function(){
  const canvas=document.getElementById('bgCanvas');
  const gl=canvas.getContext('webgl');
  if(!gl)return;
  let W,H,t=0;
  const mouse={x:.5,y:.5};
  function resize(){W=canvas.width=window.innerWidth;H=canvas.height=window.innerHeight;gl.viewport(0,0,W,H)}
  window.addEventListener('resize',resize);
  document.addEventListener('mousemove',e=>{mouse.x=e.clientX/window.innerWidth;mouse.y=1-e.clientY/window.innerHeight});

  const VS=`attribute vec2 p;void main(){gl_Position=vec4(p,0.,1.);}`;
  const FS=`precision highp float;
uniform vec2 R;uniform float T;uniform vec2 M;
mat2 rot(float a){float c=cos(a),s=sin(a);return mat2(c,-s,s,c);}
float sm(float a,float b,float k){float h=clamp(.5+.5*(b-a)/k,0.,1.);return mix(b,a,h)-k*h*(1.-h);}
float blob(vec3 p,float r){return length(p)-r;}
float scene(vec3 p){
  vec3 q=p;q.xy*=rot(T*.17);q.yz*=rot(T*.12);
  float d=blob(q,1.1);
  vec3 b2=p+vec3(sin(T*.21+1.5)*2.0,cos(T*.16)*1.8,sin(T*.13)*.9);
  b2.xy*=rot(T*.14+.8);d=sm(d,blob(b2,.85),.9);
  vec3 b3=p+vec3(cos(T*.18+3.0)*1.9,sin(T*.2+2.0)*1.7,cos(T*.11+1.0)*.8);
  b3.yz*=rot(T*.15+1.2);d=sm(d,blob(b3,.78),.8);
  vec3 b4=p+vec3(sin(T*.1)*2.3,cos(T*.23+4.0)*1.4,sin(T*.18+2.5)*1.5);
  d=sm(d,blob(b4,.62),.7);
  return d;
}
vec3 norm(vec3 p){float e=.001;return normalize(vec3(scene(p+vec3(e,0,0))-scene(p-vec3(e,0,0)),scene(p+vec3(0,e,0))-scene(p-vec3(0,e,0)),scene(p+vec3(0,0,e))-scene(p-vec3(0,0,e))));}
vec3 pal(float t,vec3 a,vec3 b,vec3 c,vec3 d){return a+b*cos(6.2832*(c*t+d));}
void main(){
  vec2 uv=(gl_FragCoord.xy-.5*R)/min(R.x,R.y);
  vec3 ro=vec3(0,0,5.5);
  vec3 rd=normalize(vec3(uv+(M-.5)*.28,-1.2));
  float tot=0.;bool hit=false;vec3 p;
  for(int i=0;i<80;i++){p=ro+rd*tot;float d=scene(p);if(d<.002){hit=true;break;}if(tot>16.)break;tot+=d*.85;}
  vec3 col=vec3(.023,.023,.032);
  if(hit){
    vec3 n=norm(p);
    vec3 ld=normalize(vec3(sin(T*.2)*2.,cos(T*.15)*2.,3.));
    float diff=max(dot(n,ld),0.);
    float spec=pow(max(dot(reflect(-ld,n),-rd),0.),28.);
    float fres=pow(1.-max(dot(n,-rd),0.),3.);
    float ti=tot*.09+T*.12;
    vec3 c1=pal(ti,vec3(.5,.5,.5),vec3(.5,.5,.5),vec3(1.,1.,1.),vec3(.3,.2,.7));
    vec3 c2=pal(ti+.35,vec3(.5,.5,.5),vec3(.5,.5,.5),vec3(1.,1.,1.),vec3(.0,.33,.67));
    vec3 c3=pal(ti+.65,vec3(.5,.5,.5),vec3(.5,.4,.5),vec3(2.,1.,1.),vec3(.5,.2,.25));
    col=mix(c1,c2,fres*.65)+c3*spec*.55;
    col=mix(col,c1*diff*.4,.25);
    col*=.72;
  }
  vec2 sc=gl_FragCoord.xy/R;
  col*=.6+.4*(1.-length((sc-.5)*vec2(1.1,1.5)));
  col=pow(clamp(col,0.,1.),vec3(.42));
  col*=.55;
  gl_FragColor=vec4(col,1.);
}`;

  function mkS(type,src){const s=gl.createShader(type);gl.shaderSource(s,src);gl.compileShader(s);return s;}
  const prog=gl.createProgram();
  gl.attachShader(prog,mkS(gl.VERTEX_SHADER,VS));
  gl.attachShader(prog,mkS(gl.FRAGMENT_SHADER,FS));
  gl.linkProgram(prog);gl.useProgram(prog);
  const buf=gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER,buf);
  gl.bufferData(gl.ARRAY_BUFFER,new Float32Array([-1,-1,1,-1,-1,1,1,1]),gl.STATIC_DRAW);
  const al=gl.getAttribLocation(prog,'p');
  gl.enableVertexAttribArray(al);gl.vertexAttribPointer(al,2,gl.FLOAT,false,0,0);
  const uR=gl.getUniformLocation(prog,'R'),uT=gl.getUniformLocation(prog,'T'),uM=gl.getUniformLocation(prog,'M');
  resize();
  (function frame(){
    t+=.007;
    gl.uniform2f(uR,W,H);gl.uniform1f(uT,t);gl.uniform2f(uM,mouse.x,mouse.y);
    gl.drawArrays(gl.TRIANGLE_STRIP,0,4);
    requestAnimationFrame(frame);
  })();
})();

/* ── FORM ── */
function submitInquiry(){
  const n=document.getElementById('name').value.trim();
  const ph=document.getElementById('phone').value.trim();
  const em=document.getElementById('email').value.trim();
  const br=document.getElementById('brand').value.trim();
  const pk=document.getElementById('package').value;
  const ms=document.getElementById('message').value.trim();
  if(!n||!ph||!em||!pk){alert('Please fill in all required fields.');return;}
  const btn=document.getElementById('submitBtn');
  btn.disabled=true;document.getElementById('btnText').textContent='Sending…';
  
  fetch('https://formsubmit.co/ajax/yohanraju685@gmail.com', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
    body: JSON.stringify({ name: n, phone: ph, email: em, brand: br, package: pk, message: ms, _subject: `New Inquiry from ${n} – Frame & Flow` })
  })
  .then(res => {
    if (res.ok) {
      document.getElementById('inquiryForm').style.display = 'none';
      document.getElementById('successMsg').style.display = 'block';

      /* WHATSAPP REDIRECT */
      window.open(`https://wa.me/919061377141?text=${wt}`, '_blank');
    }
  })
  .catch(() => {
    alert('Something went wrong. Please try again.');
    btn.disabled = false;
    document.getElementById('btnText').textContent = 'Send Inquiry';
  });
} // This last bracket closes the submitInquiry function
</script>
</body>
</html>
