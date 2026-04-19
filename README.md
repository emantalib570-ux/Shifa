<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PNS SHIFA — Naval Hospital Karachi</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{--navy:#0a1628;--navy2:#112240;--blue:#1a56db;--light:#f4f7fc;--gold:#d4a843;--white:#ffffff;--gray:#6b7a99;--border:#e2e8f4}
body{font-family:'DM Sans',sans-serif;background:#fff;color:#0a1628;overflow-x:hidden}
nav{position:fixed;top:0;left:0;right:0;z-index:999;background:rgba(10,22,40,0.97);border-bottom:1px solid rgba(212,168,67,0.2);padding:0 40px;display:flex;align-items:center;justify-content:space-between;height:68px}
.nav-logo{display:flex;align-items:center;gap:12px;text-decoration:none;cursor:pointer}
.logo-name{font-family:'Playfair Display',serif;font-size:1.25rem;font-weight:700;color:#fff;line-height:1;display:block}
.logo-tag{font-size:0.6rem;letter-spacing:2.5px;text-transform:uppercase;color:#d4a843;margin-top:2px;display:block}
.nav-links{display:flex;gap:6px;list-style:none}
.nav-links li a{color:rgba(255,255,255,0.7);text-decoration:none;font-size:0.82rem;font-weight:500;padding:7px 14px;border-radius:6px;transition:all 0.2s;cursor:pointer;display:block}
.nav-links li a:hover,.nav-links li a.active{color:#fff;background:rgba(255,255,255,0.1)}
.nav-emg{background:#d4a843 !important;color:#0a1628 !important;font-weight:600 !important}
.nav-emg:hover{background:#e8bc55 !important}
.hamburger{display:none;flex-direction:column;gap:5px;cursor:pointer;padding:6px}
.hamburger span{width:22px;height:2px;background:#fff;border-radius:2px}
.page{display:none;padding-top:68px;min-height:100vh}
.page.active{display:block}
/* HOME */
.hero{background:linear-gradient(135deg,#0a1628 0%,#112240 60%,#0d1f3c 100%);min-height:90vh;display:flex;align-items:center;padding:60px 40px;position:relative;overflow:hidden}
.hero-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(255,255,255,0.02) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,0.02) 1px,transparent 1px);background-size:60px 60px;pointer-events:none}
.hero-glow{position:absolute;inset:0;background:radial-gradient(circle at 20% 50%,rgba(26,86,219,0.1) 0%,transparent 50%);pointer-events:none}
.hero-content{max-width:620px;position:relative;z-index:1}
.hero-badge{display:inline-flex;align-items:center;gap:8px;background:rgba(212,168,67,0.1);border:1px solid rgba(212,168,67,0.3);border-radius:20px;padding:6px 14px;font-size:0.72rem;color:#d4a843;letter-spacing:1.5px;text-transform:uppercase;font-weight:500;margin-bottom:24px}
.pulse{width:6px;height:6px;background:#d4a843;border-radius:50%;animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:0.5;transform:scale(1.4)}}
.hero h1{font-family:'Playfair Display',serif;font-size:3.2rem;font-weight:700;color:#fff;line-height:1.15;margin-bottom:20px}
.hero h1 span{color:#d4a843}
.hero-desc{font-size:0.98rem;color:rgba(255,255,255,0.6);line-height:1.8;margin-bottom:36px;max-width:500px}
.hero-btns{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:52px}
.btn-blue{background:#1a56db;color:#fff;border:none;border-radius:8px;padding:13px 28px;font-size:0.85rem;font-weight:500;cursor:pointer;font-family:'DM Sans',sans-serif;transition:all 0.2s}
.btn-blue:hover{background:#1648c0;transform:translateY(-1px)}
.btn-white{background:transparent;color:#fff;border:1px solid rgba(255,255,255,0.3);border-radius:8px;padding:13px 28px;font-size:0.85rem;font-weight:500;cursor:pointer;font-family:'DM Sans',sans-serif;transition:all 0.2s}
.btn-white:hover{border-color:rgba(255,255,255,0.7);background:rgba(255,255,255,0.05)}
.hero-stats{display:flex;gap:40px;padding-top:32px;border-top:1px solid rgba(255,255,255,0.08)}
.stat-num{font-family:'Playfair Display',serif;font-size:2rem;font-weight:700;color:#fff}
.stat-lbl{font-size:0.7rem;color:rgba(255,255,255,0.4);text-transform:uppercase;letter-spacing:1px;margin-top:2px}
.notice-bar{background:#fff8e1;border-top:1px solid #f0d080;border-bottom:1px solid #f0d080;padding:11px 40px;font-size:0.8rem;color:#7a5f00}
.section{padding:70px 40px;max-width:1100px;margin:0 auto}
.sec-label{font-size:0.68rem;letter-spacing:3px;text-transform:uppercase;color:#1a56db;font-weight:500;margin-bottom:10px}
.sec-title{font-family:'Playfair Display',serif;font-size:2.1rem;font-weight:700;color:#0a1628;margin-bottom:12px}
.sec-sub{font-size:0.92rem;color:#6b7a99;line-height:1.7;max-width:500px;margin-bottom:44px}
.svc-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:16px}
.svc-card{background:#f4f7fc;border:1px solid #e2e8f4;border-radius:12px;padding:22px;transition:all 0.25s;position:relative;overflow:hidden}
.svc-card::after{content:'';position:absolute;bottom:0;left:0;right:0;height:3px;background:linear-gradient(to right,#1a56db,#d4a843);opacity:0;transition:opacity 0.3s}
.svc-card:hover{transform:translateY(-3px);box-shadow:0 10px 28px rgba(26,86,219,0.08);border-color:#c5d3f0}
.svc-card:hover::after{opacity:1}
.svc-icon{width:42px;height:42px;background:rgba(26,86,219,0.08);border-radius:10px;display:flex;align-items:center;justify-content:center;margin-bottom:12px;font-size:1.2rem}
.svc-name{font-weight:600;font-size:0.88rem;color:#0a1628;margin-bottom:5px}
.svc-desc{font-size:0.76rem;color:#6b7a99;line-height:1.5}
.why-section{background:#0a1628;padding:70px 40px}
.why-inner{max-width:1100px;margin:0 auto}
.why-grid{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;margin-top:44px}
.why-feats{display:flex;flex-direction:column;gap:20px}
.why-feat{display:flex;gap:14px;align-items:flex-start}
.why-ico{width:40px;height:40px;background:rgba(212,168,67,0.1);border:1px solid rgba(212,168,67,0.2);border-radius:10px;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:1rem}
.why-txt h4{color:#fff;font-size:0.88rem;font-weight:600;margin-bottom:4px}
.why-txt p{color:rgba(255,255,255,0.45);font-size:0.78rem;line-height:1.5}
.why-panel{background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.07);border-radius:18px;padding:28px;display:flex;flex-direction:column;gap:12px}
.opd-item{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.06);border-radius:10px;padding:14px;display:flex;align-items:center;gap:12px}
.opd-dot{width:9px;height:9px;border-radius:50%;flex-shrink:0}
.opd-info h5{color:#fff;font-size:0.8rem;font-weight:500}
.opd-info p{color:rgba(255,255,255,0.38);font-size:0.7rem;margin-top:1px}
.cta-section{background:#f4f7fc;padding:60px 40px;text-align:center}
/* DOCTORS */
.page-hero{background:linear-gradient(135deg,#0a1628,#112240);padding:55px 40px;text-align:center}
.page-hero h1{font-family:'Playfair Display',serif;font-size:2.3rem;color:#fff;margin-bottom:8px}
.page-hero p{color:rgba(255,255,255,0.5);font-size:0.9rem}
.doc-body{max-width:980px;margin:0 auto;padding:32px 20px 60px}
.filters{display:flex;flex-wrap:wrap;gap:7px;margin-bottom:22px;justify-content:center}
.f-btn{background:#fff;border:1px solid #e2e8f4;color:#555;font-size:0.72rem;padding:6px 14px;border-radius:16px;cursor:pointer;font-family:'DM Sans',sans-serif;transition:all 0.2s}
.f-btn.active,.f-btn:hover{background:#0a1628;color:#fff;border-color:#0a1628}
table{width:100%;border-collapse:collapse;background:#fff;border-radius:12px;overflow:hidden;box-shadow:0 2px 14px rgba(0,0,0,0.06)}
thead{background:#0a1628;color:#fff}
th{padding:13px 16px;font-size:0.68rem;font-weight:500;letter-spacing:1px;text-transform:uppercase;text-align:left}
td{padding:13px 16px;font-size:0.83rem;border-bottom:1px solid #f0f3f9;vertical-align:middle}
tr:last-child td{border-bottom:none}
tr:hover td{background:#f8faff}
.dpill{background:#eef2ff;color:#3b5bdb;font-size:0.67rem;font-weight:500;padding:3px 10px;border-radius:10px;display:inline-block}
.dname{font-weight:600;color:#0a1628}
.drole{font-size:0.68rem;color:#bbb;margin-top:2px}
.dbadge{background:#f0f5ff;color:#4a6fa5;font-size:0.7rem;padding:3px 9px;border-radius:5px}
.dtime{font-size:0.76rem;color:#555;font-weight:500}
.book-btn{background:#0a1628;color:#fff;border:none;border-radius:6px;padding:7px 16px;font-size:0.72rem;font-family:'DM Sans',sans-serif;cursor:pointer;font-weight:500;transition:background 0.2s}
.book-btn:hover{background:#1a56db}
/* ABOUT */
.about-body{max-width:940px;margin:0 auto;padding:55px 20px}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:55px;align-items:start;margin-bottom:65px}
.about-txt h2{font-family:'Playfair Display',serif;font-size:1.75rem;color:#0a1628;margin-bottom:14px}
.about-txt p{color:#6b7a99;font-size:0.88rem;line-height:1.8;margin-bottom:12px}
.hl-box{background:#f4f7fc;border:1px solid #e2e8f4;border-left:3px solid #1a56db;border-radius:0 10px 10px 0;padding:14px 18px;margin-bottom:12px}
.hl-box h4{font-size:0.83rem;font-weight:600;color:#0a1628;margin-bottom:3px}
.hl-box p{font-size:0.76rem;color:#6b7a99;line-height:1.4}
.tl-title{font-family:'Playfair Display',serif;font-size:1.5rem;color:#0a1628;margin-bottom:28px;text-align:center}
.timeline{position:relative;padding-left:30px;margin-bottom:60px}
.timeline::before{content:'';position:absolute;left:8px;top:0;bottom:0;width:2px;background:#e2e8f4}
.tl-item{position:relative;margin-bottom:28px}
.tl-dot{position:absolute;left:-25px;top:3px;width:14px;height:14px;border-radius:50%;background:#1a56db;border:3px solid #fff;box-shadow:0 0 0 2px #1a56db}
.tl-year{font-size:0.68rem;font-weight:600;color:#1a56db;letter-spacing:1px;text-transform:uppercase;margin-bottom:3px}
.tl-item h4{font-size:0.88rem;font-weight:600;color:#0a1628;margin-bottom:3px}
.tl-item p{font-size:0.78rem;color:#6b7a99;line-height:1.5}
.vals{background:#f4f7fc;border-radius:14px;padding:36px;margin-bottom:60px}
.vals-title{font-family:'Playfair Display',serif;font-size:1.4rem;color:#0a1628;margin-bottom:24px;text-align:center}
.vals-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.val-card{background:#fff;border:1px solid #e2e8f4;border-radius:12px;padding:20px;text-align:center}
.val-icon{font-size:1.7rem;margin-bottom:10px}
.val-card h4{font-size:0.85rem;font-weight:600;color:#0a1628;margin-bottom:5px}
.val-card p{font-size:0.75rem;color:#6b7a99;line-height:1.5}
.team-title{font-family:'Playfair Display',serif;font-size:1.5rem;color:#0a1628;margin-bottom:28px;text-align:center}
.team-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:16px}
.team-card{background:#f4f7fc;border:1px solid #e2e8f4;border-radius:12px;padding:22px;text-align:center;transition:all 0.2s}
.team-card:hover{border-color:#c5d3f0;transform:translateY(-2px)}
.t-avatar{width:60px;height:60px;border-radius:50%;background:linear-gradient(135deg,#0a1628,#1a56db);display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:1.2rem;color:#fff;font-weight:700;margin:0 auto 12px}
.t-name{font-size:0.85rem;font-weight:600;color:#0a1628;margin-bottom:3px}
.t-dept{font-size:0.7rem;color:#1a56db;font-weight:500}
.t-rank{font-size:0.68rem;color:#6b7a99;margin-top:2px}
/* CONTACT */
.contact-body{max-width:940px;margin:0 auto;padding:55px 20px}
.contact-grid{display:grid;grid-template-columns:1fr 1.4fr;gap:36px;margin-bottom:50px}
.ct-cards{display:flex;flex-direction:column;gap:14px}
.ct-card{background:#f4f7fc;border:1px solid #e2e8f4;border-radius:12px;padding:18px;display:flex;gap:12px;align-items:flex-start}
.ct-ico{width:40px;height:40px;background:rgba(26,86,219,0.08);border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0}
.ct-det h4{font-size:0.8rem;font-weight:600;color:#0a1628;margin-bottom:3px}
.ct-det p{font-size:0.76rem;color:#6b7a99;line-height:1.5}
.ct-det a{color:#1a56db;text-decoration:none;font-size:0.76rem}
.map-box{background:linear-gradient(135deg,#dde4f0,#c8d4e8);border-radius:12px;height:200px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;color:#6b7a99;margin-top:12px}
.map-box svg{width:36px;height:36px;opacity:0.4}
.map-box span{font-size:0.78rem;text-align:center;line-height:1.5}
.cf-wrap{background:#fff;border:1px solid #e2e8f4;border-radius:14px;padding:28px}
.cf-wrap h3{font-family:'Playfair Display',serif;font-size:1.25rem;color:#0a1628;margin-bottom:20px}
.fg{margin-bottom:14px}
.fl{display:block;font-size:0.68rem;font-weight:500;color:#6b7a99;margin-bottom:5px;text-transform:uppercase;letter-spacing:0.8px}
.fi,.fta,.fsel{width:100%;border:1px solid #e2e8f4;border-radius:7px;padding:10px 12px;font-size:0.84rem;font-family:'DM Sans',sans-serif;outline:none;color:#0a1628;transition:border-color 0.2s;background:#fafbfd}
.fi:focus,.fta:focus,.fsel:focus{border-color:#1a56db;background:#fff}
.fta{resize:vertical;min-height:100px}
.fsel{cursor:pointer}
.frow{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.fsub{width:100%;background:#0a1628;color:#fff;border:none;border-radius:8px;padding:12px;font-size:0.8rem;font-family:'DM Sans',sans-serif;font-weight:500;cursor:pointer;transition:background 0.2s;margin-top:4px}
.fsub:hover{background:#1a56db}
.hrs-box{background:#0a1628;border-radius:14px;padding:32px}
.hrs-title{font-family:'Playfair Display',serif;font-size:1.25rem;color:#fff;margin-bottom:20px;text-align:center}
.hrs-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.hr-card{background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.07);border-radius:9px;padding:14px;text-align:center}
.hr-day{font-size:0.68rem;letter-spacing:1.5px;text-transform:uppercase;color:#d4a843;margin-bottom:5px;font-weight:500}
.hr-time{font-size:0.85rem;color:#fff;font-weight:500}
.hr-note{font-size:0.66rem;color:rgba(255,255,255,0.3);margin-top:2px}
/* MODAL */
.overlay{position:fixed;inset:0;z-index:1000;background:rgba(0,0,0,0.45);display:flex;align-items:center;justify-content:center;padding:20px;opacity:0;pointer-events:none;transition:opacity 0.25s}
.overlay.open{opacity:1;pointer-events:all}
.modal{background:#fff;border-radius:16px;width:100%;max-width:430px;padding:30px;position:relative;transform:translateY(16px);transition:transform 0.3s}
.overlay.open .modal{transform:translateY(0)}
.m-close{position:absolute;top:14px;right:16px;background:none;border:none;font-size:1.4rem;color:#aaa;cursor:pointer;line-height:1}
.m-close:hover{color:#333}
.m-dept{font-size:0.67rem;letter-spacing:2px;text-transform:uppercase;color:#1a56db;font-weight:500;margin-bottom:5px}
.m-name{font-family:'Playfair Display',serif;font-size:1.25rem;color:#0a1628;font-weight:700;margin-bottom:20px}
.m-div{height:1px;background:#e2e8f4;margin-bottom:18px}
.m-grp{margin-bottom:14px}
.m-lbl{display:block;font-size:0.67rem;font-weight:500;color:#6b7a99;margin-bottom:5px;text-transform:uppercase;letter-spacing:0.8px}
.m-inp{width:100%;border:1px solid #e2e8f4;border-radius:7px;padding:10px 12px;font-size:0.84rem;font-family:'DM Sans',sans-serif;outline:none;color:#0a1628;transition:border-color 0.2s;background:#fafbfd}
.m-inp:focus{border-color:#1a56db}
.m-row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.m-sub{width:100%;background:#0a1628;color:#fff;border:none;border-radius:8px;padding:12px;font-size:0.8rem;font-family:'DM Sans',sans-serif;font-weight:500;cursor:pointer;transition:background 0.2s;margin-top:4px}
.m-sub:hover{background:#1a56db}
.m-ok{margin-top:12px;background:#f0fdf4;border:1px solid #bbf7d0;border-radius:8px;padding:14px;text-align:center;display:none}
.m-ok-t{font-weight:600;color:#14532d;font-size:0.88rem;margin-bottom:3px}
.m-ok-s{font-size:0.76rem;color:#166534;line-height:1.5}
/* FOOTER */
footer{background:#0a1628;color:rgba(255,255,255,0.45);padding:40px 40px 22px}
.ft-inner{max-width:1100px;margin:0 auto}
.ft-top{display:grid;grid-template-columns:2fr 1fr 1fr;gap:40px;margin-bottom:28px;padding-bottom:28px;border-bottom:1px solid rgba(255,255,255,0.06)}
.ft-brand .fn{color:#fff;font-family:'Playfair Display',serif;font-size:1.05rem;display:block;margin-bottom:3px}
.ft-brand .ft{color:#d4a843;font-size:0.6rem;letter-spacing:2px;text-transform:uppercase}
.ft-brand p{font-size:0.78rem;margin-top:10px;line-height:1.6;max-width:250px}
.ft-col h5{color:#fff;font-size:0.75rem;font-weight:600;text-transform:uppercase;letter-spacing:1px;margin-bottom:12px}
.ft-col ul{list-style:none;display:flex;flex-direction:column;gap:7px}
.ft-col ul li a{color:rgba(255,255,255,0.4);text-decoration:none;font-size:0.76rem;cursor:pointer;transition:color 0.2s}
.ft-col ul li a:hover{color:#d4a843}
.ft-bot{display:flex;justify-content:space-between;font-size:0.7rem;color:rgba(255,255,255,0.25)}
@media(max-width:768px){
  nav{padding:0 18px}
  .nav-links{display:none}
  .hamburger{display:flex}
  .nav-links.open{display:flex;flex-direction:column;position:fixed;top:68px;left:0;right:0;background:#0a1628;padding:18px;gap:4px;z-index:998}
  .hero{padding:44px 20px;min-height:auto}
  .hero h1{font-size:2rem}
  .hero-stats{gap:20px;flex-wrap:wrap}
  .notice-bar{padding:10px 20px}
  .section{padding:44px 18px}
  .why-grid,.about-grid,.contact-grid,.frow,.m-row{grid-template-columns:1fr}
  .vals-grid,.hrs-grid{grid-template-columns:1fr 1fr}
  .ft-top{grid-template-columns:1fr}
  .page-hero,.about-hero,.contact-hero{padding:44px 20px}
  table{font-size:0.78rem}
  th,td{padding:10px 10px}
}
</style>
</head>
<body>

<nav>
  <div class="nav-logo" onclick="showPage('home')">
    <svg width="36" height="36" viewBox="0 0 36 36" fill="none">
      <circle cx="18" cy="18" r="16.5" stroke="#d4a843" stroke-width="1.2"/>
      <circle cx="18" cy="11" r="3.2" stroke="#d4a843" stroke-width="1.2"/>
      <line x1="18" y1="14.2" x2="18" y2="27" stroke="#d4a843" stroke-width="1.2"/>
      <path d="M11 22 Q10 26 14.5 27 L18 27.5 L21.5 27 Q26 26 25 22" stroke="#d4a843" stroke-width="1.2" fill="none"/>
      <line x1="13" y1="18" x2="23" y2="18" stroke="#d4a843" stroke-width="1.2"/>
    </svg>
    <div>
      <span class="logo-name">PNS SHIFA</span>
      <span class="logo-tag">Naval Hospital</span>
    </div>
  </div>
  <ul class="nav-links" id="navLinks">
    <li><a id="n-home" class="active" onclick="showPage('home')">Home</a></li>
    <li><a id="n-doctors" onclick="showPage('doctors')">OPD / Doctors</a></li>
    <li><a id="n-about" onclick="showPage('about')">About Us</a></li>
    <li><a id="n-contact" onclick="showPage('contact')">Contact</a></li>
    <li><a class="nav-emg" href="tel:02148506500">📞 Emergency</a></li>
  </ul>
  <div class="hamburger" onclick="toggleMenu()">
    <span></span><span></span><span></span>
  </div>
</nav>

<!-- HOME -->
<div id="page-home" class="page active">
  <section class="hero">
    <div class="hero-grid"></div>
    <div class="hero-glow"></div>
    <div class="hero-content">
      <div class="hero-badge"><span class="pulse"></span> Pakistan Naval Station — Since 1971</div>
      <h1>Where Naval <span>Precision</span><br>Meets Compassionate Care</h1>
      <p class="hero-desc">PNS Shifa is Karachi's premier naval medical facility — delivering world-class healthcare to naval personnel, families, and the wider community with discipline and dedication.</p>
      <div class="hero-btns">
        <button class="btn-blue" onclick="showPage('doctors')">Book Appointment</button>
        <button class="btn-white" onclick="showPage('about')">Learn More</button>
      </div>
      <div class="hero-stats">
        <div><div class="stat-num">15+</div><div class="stat-lbl">Specialities</div></div>
        <div><div class="stat-num">50+</div><div class="stat-lbl">Consultants</div></div>
        <div><div class="stat-num">24/7</div><div class="stat-lbl">Emergency</div></div>
        <div><div class="stat-num">30K+</div><div class="stat-lbl">Patients/Year</div></div>
      </div>
    </div>
  </section>

  <div class="notice-bar">⚠️ <strong>Important:</strong> Doctor availability is subject to military duties. Please confirm before your visit.</div>

  <div class="section">
    <div class="sec-label">Our Specialities</div>
    <h2 class="sec-title">Comprehensive Medical Departments</h2>
    <p class="sec-sub">From routine OPD to complex surgery — our specialists cover all major medical disciplines.</p>
    <div class="svc-grid">
      <div class="svc-card"><div class="svc-icon">🫀</div><div class="svc-name">Cardiology</div><div class="svc-desc">Cardiac care, ECGs, echo and interventional procedures.</div></div>
      <div class="svc-card"><div class="svc-icon">🧠</div><div class="svc-name">Neurology</div><div class="svc-desc">Stroke, epilepsy, headaches and neurological diagnostics.</div></div>
      <div class="svc-card"><div class="svc-icon">👂</div><div class="svc-name">ENT</div><div class="svc-desc">Ear, nose and throat consultations and procedures.</div></div>
      <div class="svc-card"><div class="svc-icon">👁️</div><div class="svc-name">Ophthalmology</div><div class="svc-desc">Eye care, vision testing and surgical interventions.</div></div>
      <div class="svc-card"><div class="svc-icon">🦴</div><div class="svc-name">Orthopedics</div><div class="svc-desc">Bone, joint and sports injury treatment and surgery.</div></div>
      <div class="svc-card"><div class="svc-icon">🧬</div><div class="svc-name">Oncology</div><div class="svc-desc">Cancer diagnosis, treatment planning and palliative care.</div></div>
      <div class="svc-card"><div class="svc-icon">👶</div><div class="svc-name">Pediatrics</div><div class="svc-desc">Child health, vaccinations, growth monitoring and care.</div></div>
      <div class="svc-card"><div class="svc-icon">🔬</div><div class="svc-name">Pathology Lab</div><div class="svc-desc">Full diagnostic laboratory services and imaging.</div></div>
    </div>
  </div>

  <div class="why-section">
    <div class="why-inner">
      <div class="sec-label" style="color:#d4a843">Why Choose Us</div>
      <h2 class="sec-title" style="color:#fff">Military-Grade Care, Human Heart</h2>
      <div class="why-grid">
        <div class="why-feats">
          <div class="why-feat"><div class="why-ico">🏅</div><div class="why-txt"><h4>Experienced Naval Consultants</h4><p>Highly trained military and civilian consultants with decades of combined experience.</p></div></div>
          <div class="why-feat"><div class="why-ico">🚑</div><div class="why-txt"><h4>24/7 Emergency Services</h4><p>Round-the-clock emergency care with fully equipped trauma and ICU facilities.</p></div></div>
          <div class="why-feat"><div class="why-ico">🧪</div><div class="why-txt"><h4>In-House Diagnostics</h4><p>Advanced imaging, laboratory and diagnostic services all under one roof.</p></div></div>
          <div class="why-feat"><div class="why-ico">🛡️</div><div class="why-txt"><h4>Confidential &amp; Secure</h4><p>Military-standard patient privacy with strict data confidentiality.</p></div></div>
        </div>
        <div class="why-panel">
          <div style="color:rgba(255,255,255,0.35);font-size:0.68rem;letter-spacing:2px;text-transform:uppercase;margin-bottom:4px">OPD Status</div>
          <div class="opd-item"><div class="opd-dot" style="background:#22c55e"></div><div class="opd-info"><h5>General Medicine — Open</h5><p>Dr. Tariq Mahmood · Mon–Sat · 09:00–14:00</p></div></div>
          <div class="opd-item"><div class="opd-dot" style="background:#22c55e"></div><div class="opd-info"><h5>Pediatrics — Open</h5><p>Lt. Col. Saima · Mon–Fri · 09:00–15:00</p></div></div>
          <div class="opd-item"><div class="opd-dot" style="background:#f59e0b"></div><div class="opd-info"><h5>Cardiology — Selected Days</h5><p>Surgeon Capt. Nasir · Mon/Wed/Fri · 10:00–14:00</p></div></div>
          <div class="opd-item"><div class="opd-dot" style="background:#ef4444"></div><div class="opd-info"><h5>Neurology — Thursday Only</h5><p>Dr. Fahad Ahmed · Thursday · 11:00–15:00</p></div></div>
          <button class="btn-blue" style="width:100%;margin-top:6px" onclick="showPage('doctors')">View All Doctors →</button>
        </div>
      </div>
    </div>
  </div>

  <div class="cta-section">
    <div class="sec-label" style="text-align:center">Get Started</div>
    <h2 class="sec-title" style="text-align:center;max-width:400px;margin:0 auto 12px">Ready to Book Your Appointment?</h2>
    <p style="color:#6b7a99;font-size:0.88rem;margin-bottom:26px">Browse our specialists and secure your slot today.</p>
    <button class="btn-blue" style="padding:13px 34px;font-size:0.9rem" onclick="showPage('doctors')">View Doctors &amp; Book</button>
  </div>
</div>

<!-- DOCTORS -->
<div id="page-doctors" class="page">
  <div class="page-hero">
    <h1>OPD Consultants</h1>
    <p>Browse specialist doctors, view schedules and book your appointment</p>
  </div>
  <div class="notice-bar" style="text-align:center">⚠️ Doctor availability subject to military duties. Please confirm before your visit.</div>
  <div class="doc-body">
    <div class="filters" id="filterBar"></div>
    <table>
      <thead><tr><th>Doctor</th><th>Department</th><th>Schedule</th><th>OPD Timings</th><th>Action</th></tr></thead>
      <tbody id="tableBody"></tbody>
    </table>
  </div>
</div>

<!-- ABOUT -->
<div id="page-about" class="page">
  <div class="page-hero">
    <h1>About PNS Shifa</h1>
    <p>A legacy of service, discipline and compassionate healthcare since 1971</p>
  </div>
  <div class="about-body">
    <div class="about-grid">
      <div class="about-txt">
        <h2>A Hospital Built on Service &amp; Sacrifice</h2>
        <p>PNS Shifa is the premier medical facility of the Pakistan Navy, located in DHA Phase II, Karachi. Established to serve naval personnel and their families, the hospital has grown into a full-service tertiary care institution.</p>
        <p>Our consultants — many holding senior naval ranks — bring both military precision and genuine compassion to every patient interaction.</p>
        <p>Today, PNS Shifa operates 15+ specialized departments, a modern diagnostic center, a 24/7 emergency unit, and inpatient facilities all under one roof.</p>
      </div>
      <div>
        <div class="hl-box"><h4>Established 1971</h4><p>Over five decades of continuous service to Pakistan's naval community.</p></div>
        <div class="hl-box" style="border-left-color:#d4a843"><h4>ISO-Certified Facility</h4><p>Fully compliant with national and international healthcare standards.</p></div>
        <div class="hl-box" style="border-left-color:#22c55e"><h4>Community Service</h4><p>Regular free medical camps and health drives across Karachi.</p></div>
        <div class="hl-box" style="border-left-color:#a855f7"><h4>Training Institution</h4><p>Affiliated training hospital for medical and nursing students.</p></div>
      </div>
    </div>

    <h3 class="tl-title">Our Journey</h3>
    <div class="timeline">
      <div class="tl-item"><div class="tl-dot"></div><div class="tl-year">1971</div><h4>Foundation</h4><p>PNS Shifa established as a naval dispensary to support Pakistan Navy operations.</p></div>
      <div class="tl-item"><div class="tl-dot"></div><div class="tl-year">1985</div><h4>Hospital Expansion</h4><p>Upgraded to a full-service hospital with inpatient facilities and specialist departments.</p></div>
      <div class="tl-item"><div class="tl-dot"></div><div class="tl-year">1998</div><h4>Diagnostic Centre</h4><p>Modern radiology, pathology and imaging labs established.</p></div>
      <div class="tl-item"><div class="tl-dot"></div><div class="tl-year">2008</div><h4>ICU &amp; Cardiac Unit</h4><p>Dedicated intensive care and cardiac care units commissioned.</p></div>
      <div class="tl-item"><div class="tl-dot"></div><div class="tl-year">2024</div><h4>Digital Transformation</h4><p>Launch of digital OPD portal and electronic health records system.</p></div>
    </div>

    <div class="vals">
      <div class="vals-title">Our Core Values</div>
      <div class="vals-grid">
        <div class="val-card"><div class="val-icon">⚓</div><h4>Duty &amp; Commitment</h4><p>We treat every patient with the same dedication that drives our naval mission.</p></div>
        <div class="val-card"><div class="val-icon">🎯</div><h4>Excellence</h4><p>Continuous improvement in clinical skills, infrastructure and patient outcomes.</p></div>
        <div class="val-card"><div class="val-icon">🤝</div><h4>Compassion</h4><p>Behind every diagnosis is a human being — we lead with empathy always.</p></div>
      </div>
    </div>

    <div class="team-title">Key Consultants</div>
    <div class="team-grid">
      <div class="team-card"><div class="t-avatar">SN</div><div class="t-name">Surgeon Capt. Nasir</div><div class="t-dept">Cardiology</div><div class="t-rank">Senior Consultant</div></div>
      <div class="team-card"><div class="t-avatar">LS</div><div class="t-name">Lt. Col. Saima</div><div class="t-dept">Pediatrics</div><div class="t-rank">HOD Pediatrics</div></div>
      <div class="team-card"><div class="t-avatar">SP</div><div class="t-name">Dr. Samina Pervez</div><div class="t-dept">Gynaecology</div><div class="t-rank">Senior Consultant</div></div>
      <div class="team-card"><div class="t-avatar">FA</div><div class="t-name">Dr. Fahad Ahmed</div><div class="t-dept">Neurology</div><div class="t-rank">Consultant Neurologist</div></div>
      <div class="team-card"><div class="t-avatar">TM</div><div class="t-name">Dr. Tariq Mahmood</div><div class="t-dept">General Medicine</div><div class="t-rank">Senior Physician</div></div>
      <div class="team-card"><div class="t-avatar">SI</div><div class="t-name">Surgeon Cdr. Irfan</div><div class="t-dept">Orthopedics</div><div class="t-rank">Orthopedic Surgeon</div></div>
    </div>
  </div>
</div>

<!-- CONTACT -->
<div id="page-contact" class="page">
  <div class="page-hero">
    <h1>Contact Us</h1>
    <p>Reach out for appointments, queries or emergency assistance</p>
  </div>
  <div class="contact-body">
    <div class="contact-grid">
      <div class="ct-cards">
        <div class="ct-card"><div class="ct-ico">📍</div><div class="ct-det"><h4>Address</h4><p>PNS Shifa Hospital<br>DHA Phase II, Karachi<br>Sindh, Pakistan</p></div></div>
        <div class="ct-card"><div class="ct-ico">📞</div><div class="ct-det"><h4>Phone Numbers</h4><p>Emergency: <a href="tel:02148506500">(021) 48506500</a><br>OPD: <a href="tel:02148506501">(021) 48506501</a><br>Admin: <a href="tel:02148506502">(021) 48506502</a></p></div></div>
        <div class="ct-card"><div class="ct-ico">✉️</div><div class="ct-det"><h4>Email</h4><p><a href="mailto:opd@pnsshifa.gov.pk">opd@pnsshifa.gov.pk</a><br><a href="mailto:admin@pnsshifa.gov.pk">admin@pnsshifa.gov.pk</a></p></div></div>
        <div class="ct-card"><div class="ct-ico">🕐</div><div class="ct-det"><h4>OPD Hours</h4><p>Monday – Saturday<br>08:00 AM – 02:00 PM<br><strong>Emergency: 24/7</strong></p></div></div>
        <div class="map-box">
          <svg viewBox="0 0 48 48" fill="none"><path d="M24 4C16.3 4 10 10.3 10 18c0 10.5 14 26 14 26s14-15.5 14-26c0-7.7-6.3-14-14-14z" stroke="#0a1628" stroke-width="2"/><circle cx="24" cy="18" r="4" stroke="#0a1628" stroke-width="2"/></svg>
          <span><strong>PNS Shifa</strong><br>DHA Phase II, Karachi</span>
        </div>
      </div>
      <div class="cf-wrap">
        <h3>Send Us a Message</h3>
        <div class="frow">
          <div class="fg"><label class="fl">First Name</label><input class="fi" id="cFN" placeholder="First name"/></div>
          <div class="fg"><label class="fl">Last Name</label><input class="fi" id="cLN" placeholder="Last name"/></div>
        </div>
        <div class="fg"><label class="fl">Email</label><input class="fi" type="email" id="cEM" placeholder="your@email.com"/></div>
        <div class="fg"><label class="fl">Phone</label><input class="fi" id="cPH" placeholder="03xx-xxxxxxx"/></div>
        <div class="fg"><label class="fl">Subject</label>
          <select class="fsel" id="cSUB">
            <option value="">Select a subject</option>
            <option>Appointment Inquiry</option>
            <option>Medical Records Request</option>
            <option>Complaint / Feedback</option>
            <option>General Inquiry</option>
          </select>
        </div>
        <div class="fg"><label class="fl">Message</label><textarea class="fta" id="cMSG" placeholder="Write your message here..."></textarea></div>
        <button class="fsub" onclick="submitContact()">Send Message</button>
        <div id="ctSuccess" style="display:none;margin-top:12px;background:#f0fdf4;border:1px solid #bbf7d0;border-radius:8px;padding:14px;text-align:center;font-size:0.8rem;color:#166534"><strong>Message Sent!</strong><br>We will get back to you within 1–2 business days.</div>
      </div>
    </div>
    <div class="hrs-box">
      <div class="hrs-title">Department Hours</div>
      <div class="hrs-grid">
        <div class="hr-card"><div class="hr-day">Emergency</div><div class="hr-time">24 / 7</div><div class="hr-note">Always Open</div></div>
        <div class="hr-card"><div class="hr-day">OPD General</div><div class="hr-time">09:00 – 14:00</div><div class="hr-note">Mon – Sat</div></div>
        <div class="hr-card"><div class="hr-day">Specialist OPD</div><div class="hr-time">Varies</div><div class="hr-note">See Doctors Page</div></div>
        <div class="hr-card"><div class="hr-day">Pharmacy</div><div class="hr-time">08:00 – 20:00</div><div class="hr-note">Daily</div></div>
        <div class="hr-card"><div class="hr-day">Laboratory</div><div class="hr-time">07:00 – 15:00</div><div class="hr-note">Mon – Sat</div></div>
        <div class="hr-card"><div class="hr-day">Radiology</div><div class="hr-time">08:00 – 14:00</div><div class="hr-note">Mon – Fri</div></div>
      </div>
    </div>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <div class="ft-inner">
    <div class="ft-top">
      <div class="ft-brand">
        <span class="fn">PNS SHIFA</span>
        <span class="ft">Naval Hospital · Karachi</span>
        <p>Serving Pakistan's naval community and the people of Karachi with excellence and compassion since 1971.</p>
      </div>
      <div class="ft-col"><h5>Quick Links</h5><ul>
        <li><a onclick="showPage('home')">Home</a></li>
        <li><a onclick="showPage('doctors')">OPD Doctors</a></li>
        <li><a onclick="showPage('about')">About Us</a></li>
        <li><a onclick="showPage('contact')">Contact</a></li>
      </ul></div>
      <div class="ft-col"><h5>Contact</h5><ul>
        <li><a>DHA Phase II, Karachi</a></li>
        <li><a href="tel:02148506500">(021) 48506500</a></li>
        <li><a href="mailto:opd@pnsshifa.gov.pk">opd@pnsshifa.gov.pk</a></li>
        <li><a>Emergency: 24/7</a></li>
      </ul></div>
    </div>
    <div class="ft-bot"><span>© 2024 PNS Shifa — Pakistan Naval Station Hospital, Karachi</span><span>All Rights Reserved</span></div>
  </div>
</footer>

<!-- BOOKING MODAL -->
<div class="overlay" id="overlay">
  <div class="modal">
    <button class="m-close" onclick="closeModal()">×</button>
    <div class="m-dept" id="mDept"></div>
    <div class="m-name" id="mName"></div>
    <div class="m-div"></div>
    <div class="m-grp"><label class="m-lbl">Patient Full Name</label><input class="m-inp" id="fName" placeholder="Enter full name"/></div>
    <div class="m-row">
      <div class="m-grp"><label class="m-lbl">Contact Number</label><input class="m-inp" id="fPhone" placeholder="03xx-xxxxxxx"/></div>
      <div class="m-grp"><label class="m-lbl">Preferred Date</label><input class="m-inp" type="date" id="fDate"/></div>
    </div>
    <div class="m-grp"><label class="m-lbl">Notes (Optional)</label><input class="m-inp" id="fNotes" placeholder="Any specific concern..."/></div>
    <button class="m-sub" onclick="submitBooking()">Confirm Appointment</button>
    <div class="m-ok" id="mOk">
      <div class="m-ok-t">✓ Appointment Confirmed!</div>
      <div class="m-ok-s" id="mOkS"></div>
    </div>
  </div>
</div>

<script>
var doctors=[
  {dept:"Ophthalmology",name:"Dr. Binish",days:"Tuesday",time:"09:00 - 13:00"},
  {dept:"Cardiology",name:"Surgeon Capt. Nasir",days:"Mon, Wed, Fri",time:"10:00 - 14:00"},
  {dept:"Pediatrics",name:"Lt. Col. Saima",days:"Mon - Fri",time:"09:00 - 15:00"},
  {dept:"ENT",name:"Major Dr. Jawad",days:"Tue, Thu, Sat",time:"09:00 - 13:00"},
  {dept:"Dermatology",name:"Major Dr. Noreen",days:"Wed, Sat",time:"10:00 - 13:00"},
  {dept:"Orthopedics",name:"Surgeon Cdr. Irfan",days:"Mon, Wed",time:"09:00 - 13:00"},
  {dept:"Neurology",name:"Dr. Fahad Ahmed",days:"Thursday",time:"11:00 - 15:00"},
  {dept:"Gynaecology",name:"Dr. Samina Pervez",days:"Mon, Tue, Thu",time:"08:30 - 12:30"},
  {dept:"Urology",name:"Lt. Col. Kamran",days:"Wed, Sat",time:"10:00 - 14:00"},
  {dept:"Oncology",name:"Dr. Zebaish",days:"Monday",time:"09:00 - 13:00"},
  {dept:"Psychiatry",name:"Major Dr. Asma",days:"Tue, Fri",time:"10:00 - 13:30"},
  {dept:"General Medicine",name:"Dr. Tariq Mahmood",days:"Mon - Sat",time:"09:00 - 14:00"},
  {dept:"General Surgery",name:"Surgeon Capt. Riaz",days:"Mon, Thu",time:"10:00 - 13:00"},
  {dept:"Pulmonology",name:"Dr. Khalid Khan",days:"Wednesday",time:"11:00 - 14:00"},
  {dept:"Nephrology",name:"Dr. Uzair",days:"Tue, Sat",time:"09:00 - 12:00"}
];

var activeFilter='All';

function initFilters(){
  var depts=['All'];
  doctors.forEach(function(d){if(depts.indexOf(d.dept)===-1)depts.push(d.dept);});
  var bar=document.getElementById('filterBar');
  bar.innerHTML='';
  depts.forEach(function(d){
    var b=document.createElement('button');
    b.className='f-btn'+(d==='All'?' active':'');
    b.textContent=d;
    b.onclick=function(){
      activeFilter=d;
      document.querySelectorAll('.f-btn').forEach(function(x){x.classList.remove('active');});
      b.classList.add('active');
      renderTable();
    };
    bar.appendChild(b);
  });
}

function renderTable(){
  var tb=document.getElementById('tableBody');
  tb.innerHTML='';
  doctors.forEach(function(doc){
    if(activeFilter!=='All'&&doc.dept!==activeFilter)return;
    var tr=document.createElement('tr');
    var safeName=doc.name.replace(/'/g,"&#39;");
    var safeDept=doc.dept.replace(/'/g,"&#39;");
    tr.innerHTML='<td><div class="dname">'+doc.name+'</div><div class="drole">Consultant Specialist</div></td>'
      +'<td><span class="dpill">'+doc.dept+'</span></td>'
      +'<td><span class="dbadge">'+doc.days+'</span></td>'
      +'<td><span class="dtime">'+doc.time+'</span></td>'
      +'<td><button class="book-btn" onclick="openModal(\''+safeDept+'\',\''+safeName+'\')">Book</button></td>';
    tb.appendChild(tr);
  });
}

function showPage(id){
  document.querySelectorAll('.page').forEach(function(p){p.classList.remove('active');});
  document.querySelectorAll('.nav-links a').forEach(function(a){a.classList.remove('active');});
  document.getElementById('page-'+id).classList.add('active');
  var nav=document.getElementById('n-'+id);
  if(nav)nav.classList.add('active');
  window.scrollTo(0,0);
  document.getElementById('navLinks').classList.remove('open');
  if(id==='doctors'){initFilters();renderTable();}
}

function toggleMenu(){
  document.getElementById('navLinks').classList.toggle('open');
}

function openModal(dept,name){
  document.getElementById('mDept').textContent=dept;
  document.getElementById('mName').textContent=name;
  document.getElementById('mOk').style.display='none';
  document.getElementById('fName').value='';
  document.getElementById('fPhone').value='';
  document.getElementById('fDate').value='';
  document.getElementById('fNotes').value='';
  document.getElementById('overlay').classList.add('open');
}

function closeModal(){
  document.getElementById('overlay').classList.remove('open');
}

document.getElementById('overlay').addEventListener('click',function(e){
  if(e.target===document.getElementById('overlay'))closeModal();
});

function submitBooking(){
  var name=document.getElementById('fName').value.trim();
  if(!name){document.getElementById('fName').focus();return;}
  var tid='SHIFA-'+Math.floor(10000+Math.random()*89999);
  document.getElementById('mOkS').innerHTML='Patient: <strong>'+name+'</strong><br>Tracking ID: <strong>'+tid+'</strong><br>We will confirm your slot shortly.';
  document.getElementById('mOk').style.display='block';
}

function submitContact(){
  var name=document.getElementById('cFN').value.trim();
  if(!name){document.getElementById('cFN').focus();return;}
  document.getElementById('ctSuccess').style.display='block';
  ['cFN','cLN','cEM','cPH','cMSG'].forEach(function(id){document.getElementById(id).value='';});
  document.getElementById('cSUB').selectedIndex=0;
}

initFilters();
renderTable();
</script>
</body>
</html>
