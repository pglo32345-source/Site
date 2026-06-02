<!DOCTYPE html>

<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DiamondStore – Recharge Free Fire | Ultra Premium</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=Exo+2:wght@300;400;600;700;900&family=Noto+Sans:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --flame: #FF4D1C;
    --gold: #FFB800;
    --diamond: #00E5FF;
    --deep: #050A18;
    --card-bg: rgba(10,18,40,0.85);
    --glass: rgba(255,255,255,0.05);
    --border: rgba(0,229,255,0.15);
    --text: #E8F4FF;
    --muted: rgba(200,220,255,0.5);
    --success: #00FF88;
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  html { scroll-behavior: smooth; }

body {
background: var(–deep);
color: var(–text);
font-family: ‘Exo 2’, sans-serif;
overflow-x: hidden;
min-height: 100vh;
}

/* ANIMATED BG */
.bg-canvas {
position: fixed; inset: 0; z-index: 0; pointer-events: none;
background:
radial-gradient(ellipse 80% 60% at 20% 10%, rgba(255,77,28,0.12) 0%, transparent 60%),
radial-gradient(ellipse 60% 80% at 80% 90%, rgba(0,229,255,0.10) 0%, transparent 60%),
radial-gradient(ellipse 100% 100% at 50% 50%, rgba(5,10,24,1) 0%, #000 100%);
}
.grid-overlay {
position: fixed; inset: 0; z-index: 0; pointer-events: none;
background-image:
linear-gradient(rgba(0,229,255,0.03) 1px, transparent 1px),
linear-gradient(90deg, rgba(0,229,255,0.03) 1px, transparent 1px);
background-size: 40px 40px;
}
.particles {
position: fixed; inset: 0; z-index: 0; pointer-events: none; overflow: hidden;
}
.particle {
position: absolute; border-radius: 50%;
animation: float-up linear infinite;
opacity: 0;
}
@keyframes float-up {
0% { transform: translateY(100vh) scale(0); opacity: 0; }
10% { opacity: 1; }
90% { opacity: 0.5; }
100% { transform: translateY(-20px) scale(1); opacity: 0; }
}

/* NAVBAR */
nav {
position: fixed; top: 0; left: 0; right: 0; z-index: 100;
padding: 12px 24px;
display: flex; align-items: center; justify-content: space-between;
background: rgba(5,10,24,0.8);
backdrop-filter: blur(20px);
border-bottom: 1px solid var(–border);
}
.nav-logo {
display: flex; align-items: center; gap: 10px;
font-family: ‘Rajdhani’, sans-serif; font-size: 22px; font-weight: 700;
letter-spacing: 2px;
}
.logo-diamond { font-size: 28px; animation: pulse-glow 2s ease-in-out infinite; }
@keyframes pulse-glow {
0%,100% { filter: drop-shadow(0 0 6px #00E5FF); }
50% { filter: drop-shadow(0 0 18px #00E5FF) drop-shadow(0 0 30px #00E5FF); }
}
.logo-text span { color: var(–diamond); }
.nav-lang {
position: relative;
}
.lang-btn {
background: var(–glass); border: 1px solid var(–border);
color: var(–text); padding: 7px 14px; border-radius: 8px;
cursor: pointer; font-family: ‘Exo 2’, sans-serif; font-size: 13px;
display: flex; align-items: center; gap: 6px; transition: all 0.2s;
}
.lang-btn:hover { background: rgba(0,229,255,0.1); border-color: var(–diamond); }
.lang-dropdown {
display: none; position: absolute; right: 0; top: calc(100% + 6px);
background: rgba(8,16,36,0.98); border: 1px solid var(–border);
border-radius: 12px; padding: 8px; min-width: 200px; z-index: 200;
backdrop-filter: blur(20px);
max-height: 360px; overflow-y: auto;
}
.lang-dropdown.open { display: block; animation: fade-in 0.2s; }
.lang-option {
padding: 8px 14px; border-radius: 8px; cursor: pointer;
font-size: 13px; transition: 0.15s; display: flex; align-items: center; gap: 8px;
}
.lang-option:hover { background: rgba(0,229,255,0.1); color: var(–diamond); }
@keyframes fade-in { from { opacity:0; transform: translateY(-6px); } to { opacity:1; transform: none; } }

/* HERO */
.hero {
position: relative; z-index: 1; padding: 130px 24px 60px;
text-align: center; min-height: 100vh;
display: flex; flex-direction: column; align-items: center; justify-content: center;
}
.hero-badge {
display: inline-flex; align-items: center; gap: 8px;
background: rgba(255,77,28,0.12); border: 1px solid rgba(255,77,28,0.3);
border-radius: 50px; padding: 6px 18px; font-size: 12px; font-weight: 600;
letter-spacing: 2px; text-transform: uppercase; color: var(–flame);
margin-bottom: 24px; animation: slide-up 0.6s ease both;
}
@keyframes slide-up {
from { opacity:0; transform: translateY(30px); }
to { opacity:1; transform: none; }
}
.hero-title {
font-family: ‘Rajdhani’, sans-serif;
font-size: clamp(42px, 10vw, 88px);
font-weight: 700; line-height: 0.95;
letter-spacing: -1px;
animation: slide-up 0.7s 0.1s ease both;
}
.hero-title .line2 { color: var(–diamond); display: block; }
.hero-title .flame { color: var(–flame); }
.hero-subtitle {
font-size: clamp(15px, 3vw, 20px); color: var(–muted); font-weight: 300;
max-width: 520px; margin: 20px auto 0; line-height: 1.6;
animation: slide-up 0.7s 0.2s ease both;
}
.hero-cta {
margin-top: 40px; display: flex; gap: 14px; flex-wrap: wrap; justify-content: center;
animation: slide-up 0.7s 0.3s ease both;
}
.btn-primary {
background: linear-gradient(135deg, var(–flame), #FF8C00);
border: none; color: white; padding: 14px 32px; border-radius: 12px;
font-family: ‘Exo 2’, sans-serif; font-size: 16px; font-weight: 700;
cursor: pointer; letter-spacing: 0.5px;
transition: all 0.3s; box-shadow: 0 6px 30px rgba(255,77,28,0.4);
}
.btn-primary:hover { transform: translateY(-3px); box-shadow: 0 12px 40px rgba(255,77,28,0.5); }
.btn-secondary {
background: var(–glass); border: 1px solid var(–border);
color: var(–diamond); padding: 14px 32px; border-radius: 12px;
font-family: ‘Exo 2’, sans-serif; font-size: 16px; font-weight: 600;
cursor: pointer; transition: all 0.3s; backdrop-filter: blur(10px);
}
.btn-secondary:hover { background: rgba(0,229,255,0.1); border-color: var(–diamond); }

/* TRUST BAR */
.trust-bar {
position: relative; z-index: 1;
display: flex; justify-content: center; gap: 0; flex-wrap: wrap;
padding: 0 24px 60px; max-width: 900px; margin: 0 auto;
}
.trust-item {
flex: 1; min-width: 160px; text-align: center; padding: 20px;
border: 1px solid var(–border); border-radius: 16px; margin: 6px;
background: var(–card-bg); backdrop-filter: blur(10px);
transition: 0.3s;
}
.trust-item:hover { border-color: var(–diamond); transform: translateY(-4px); }
.trust-icon { font-size: 28px; margin-bottom: 8px; }
.trust-val { font-size: 22px; font-weight: 700; color: var(–diamond); font-family: ‘Rajdhani’, sans-serif; }
.trust-label { font-size: 12px; color: var(–muted); }

/* PRODUCTS SECTION */
.section { position: relative; z-index: 1; padding: 60px 24px; max-width: 1100px; margin: 0 auto; }
.section-header { text-align: center; margin-bottom: 48px; }
.section-tag {
display: inline-block; background: rgba(0,229,255,0.1); border: 1px solid rgba(0,229,255,0.25);
border-radius: 50px; padding: 4px 16px; font-size: 12px; font-weight: 600;
letter-spacing: 2px; text-transform: uppercase; color: var(–diamond); margin-bottom: 14px;
}
.section-title {
font-family: ‘Rajdhani’, sans-serif; font-size: clamp(30px, 6vw, 52px);
font-weight: 700; line-height: 1.1;
}
.section-title span { color: var(–flame); }
.section-sub { color: var(–muted); font-size: 16px; margin-top: 12px; }

/* STEP WIZARD */
.wizard {
background: var(–card-bg); border: 1px solid var(–border);
border-radius: 24px; overflow: hidden; backdrop-filter: blur(20px);
box-shadow: 0 30px 80px rgba(0,0,0,0.5);
}
.wizard-steps {
display: flex; background: rgba(0,0,0,0.3); border-bottom: 1px solid var(–border);
overflow-x: auto;
}
.wizard-step {
flex: 1; min-width: 120px; padding: 18px 10px; text-align: center;
font-size: 13px; font-weight: 600; letter-spacing: 0.5px; cursor: pointer;
color: var(–muted); transition: 0.3s; position: relative; white-space: nowrap;
}
.wizard-step.active { color: var(–diamond); }
.wizard-step.done { color: var(–success); }
.wizard-step.active::after {
content: ‘’; position: absolute; bottom: 0; left: 0; right: 0; height: 2px;
background: linear-gradient(90deg, transparent, var(–diamond), transparent);
}
.wizard-step-num {
width: 26px; height: 26px; border-radius: 50%; background: rgba(255,255,255,0.08);
display: flex; align-items: center; justify-content: center; margin: 0 auto 6px;
font-size: 12px; font-weight: 700;
}
.wizard-step.active .wizard-step-num { background: rgba(0,229,255,0.2); color: var(–diamond); border: 1px solid var(–diamond); }
.wizard-step.done .wizard-step-num { background: rgba(0,255,136,0.2); color: var(–success); border: 1px solid var(–success); }

.wizard-body { padding: 32px; }

/* GAME SELECTOR */
.games-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 16px; }
.game-card {
border: 2px solid var(–border); border-radius: 16px; padding: 20px 14px;
cursor: pointer; transition: all 0.3s; text-align: center; background: var(–glass);
position: relative; overflow: hidden;
}
.game-card::before {
content: ‘’; position: absolute; inset: 0; opacity: 0; transition: 0.3s;
background: radial-gradient(circle at center, rgba(0,229,255,0.1), transparent 70%);
}
.game-card:hover::before, .game-card.selected::before { opacity: 1; }
.game-card:hover, .game-card.selected { border-color: var(–diamond); transform: translateY(-4px); }
.game-card.selected { border-color: var(–flame); background: rgba(255,77,28,0.1); }
.game-card.selected::before { background: radial-gradient(circle at center, rgba(255,77,28,0.12), transparent 70%); }
.game-emoji { font-size: 38px; display: block; margin-bottom: 10px; }
.game-name { font-size: 13px; font-weight: 700; letter-spacing: 0.5px; }
.game-badge {
display: inline-block; margin-top: 6px; padding: 2px 8px; border-radius: 50px;
font-size: 10px; font-weight: 700; text-transform: uppercase;
}
.badge-hot { background: rgba(255,77,28,0.2); color: var(–flame); border: 1px solid rgba(255,77,28,0.3); }
.badge-new { background: rgba(0,229,255,0.15); color: var(–diamond); border: 1px solid rgba(0,229,255,0.3); }
.badge-top { background: rgba(255,184,0,0.15); color: var(–gold); border: 1px solid rgba(255,184,0,0.3); }
.check-mark {
position: absolute; top: 8px; right: 8px; width: 20px; height: 20px;
border-radius: 50%; background: var(–flame); display: none;
align-items: center; justify-content: center; font-size: 11px;
}
.game-card.selected .check-mark { display: flex; }

/* PACK SELECTOR */
.packs-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 16px; }
.pack-card {
border: 2px solid var(–border); border-radius: 20px; padding: 24px 18px;
cursor: pointer; transition: all 0.3s; text-align: center; background: var(–glass);
position: relative; overflow: hidden;
}
.pack-card.featured { border-color: var(–gold); }
.pack-card.featured::before {
content: ‘’; position: absolute; inset: 0;
background: radial-gradient(circle at 50% 0%, rgba(255,184,0,0.08), transparent 60%);
}
.pack-card:hover, .pack-card.selected { border-color: var(–diamond); transform: translateY(-5px); box-shadow: 0 20px 50px rgba(0,229,255,0.15); }
.pack-card.selected { border-color: var(–flame); background: rgba(255,77,28,0.08); }
.pack-best {
position: absolute; top: -1px; left: 50%; transform: translateX(-50%);
background: linear-gradient(90deg, var(–gold), var(–flame));
color: white; font-size: 10px; font-weight: 700; padding: 4px 14px;
border-radius: 0 0 10px 10px; letter-spacing: 1px; text-transform: uppercase;
}
.pack-diamonds { font-size: 48px; font-weight: 900; font-family: ‘Rajdhani’, sans-serif; color: var(–diamond); line-height: 1; }
.pack-unit { font-size: 13px; color: var(–muted); margin: 4px 0; }
.pack-price { font-size: 22px; font-weight: 700; color: var(–text); margin-top: 12px; font-family: ‘Rajdhani’, sans-serif; }
.pack-currency { font-size: 12px; color: var(–muted); }
.pack-bonus {
margin-top: 10px; padding: 4px 10px; border-radius: 50px;
background: rgba(0,255,136,0.1); color: var(–success); font-size: 11px; font-weight: 600;
display: inline-block;
}

/* ID FORM */
.form-group { margin-bottom: 24px; }
.form-label { display: block; font-size: 13px; font-weight: 600; color: var(–muted); margin-bottom: 8px; letter-spacing: 0.5px; text-transform: uppercase; }
.form-input {
width: 100%; background: rgba(0,0,0,0.3); border: 1px solid var(–border);
color: var(–text); padding: 14px 18px; border-radius: 12px;
font-family: ‘Exo 2’, sans-serif; font-size: 16px; transition: 0.3s;
outline: none;
}
.form-input:focus { border-color: var(–diamond); box-shadow: 0 0 0 3px rgba(0,229,255,0.1); }
.form-hint { font-size: 12px; color: var(–muted); margin-top: 6px; }

/* PAYMENT METHODS */
.payment-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 12px; margin-bottom: 24px; }
.pay-card {
border: 1px solid var(–border); border-radius: 14px; padding: 14px 12px;
cursor: pointer; transition: all 0.25s; display: flex; align-items: center; gap: 12px;
background: var(–glass);
}
.pay-card:hover { border-color: rgba(0,229,255,0.4); background: rgba(0,229,255,0.05); }
.pay-card.selected { border-color: var(–success); background: rgba(0,255,136,0.08); }
.pay-logo { width: 36px; height: 36px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0; }
.pay-name { font-size: 13px; font-weight: 600; }
.pay-country { font-size: 11px; color: var(–muted); }
.pay-check { margin-left: auto; color: var(–success); display: none; }
.pay-card.selected .pay-check { display: block; }

/* COUNTRY SELECTOR */
.country-select {
width: 100%; background: rgba(0,0,0,0.3); border: 1px solid var(–border);
color: var(–text); padding: 14px 18px; border-radius: 12px;
font-family: ‘Exo 2’, sans-serif; font-size: 15px; cursor: pointer; outline: none;
margin-bottom: 20px; transition: 0.3s;
}
.country-select:focus { border-color: var(–diamond); }
.country-select option { background: #0A1228; }

/* SUMMARY */
.summary-box {
background: rgba(0,0,0,0.3); border: 1px solid var(–border);
border-radius: 16px; padding: 24px; margin-bottom: 24px;
}
.summary-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid rgba(255,255,255,0.05); }
.summary-row:last-child { border: none; font-size: 18px; font-weight: 700; }
.summary-key { color: var(–muted); font-size: 14px; }
.summary-val { font-size: 15px; font-weight: 600; color: var(–text); }
.summary-val.highlight { color: var(–diamond); }
.summary-val.price { color: var(–gold); font-family: ‘Rajdhani’, sans-serif; font-size: 22px; }

/* WHATSAPP BTN */
.btn-whatsapp {
width: 100%; background: linear-gradient(135deg, #25D366, #128C7E);
border: none; color: white; padding: 18px; border-radius: 14px;
font-family: ‘Exo 2’, sans-serif; font-size: 17px; font-weight: 700;
cursor: pointer; transition: all 0.3s; letter-spacing: 0.5px;
display: flex; align-items: center; justify-content: center; gap: 12px;
box-shadow: 0 8px 30px rgba(37,211,102,0.3);
}
.btn-whatsapp:hover { transform: translateY(-3px); box-shadow: 0 14px 40px rgba(37,211,102,0.45); }
.btn-whatsapp svg { width: 24px; height: 24px; }

/* NAVIGATION BUTTONS */
.wizard-nav { display: flex; gap: 12px; justify-content: flex-end; margin-top: 28px; padding-top: 24px; border-top: 1px solid var(–border); }
.btn-next {
background: linear-gradient(135deg, var(–diamond), #0088AA);
border: none; color: var(–deep); padding: 12px 28px; border-radius: 10px;
font-family: ‘Exo 2’, sans-serif; font-size: 15px; font-weight: 700;
cursor: pointer; transition: all 0.3s;
}
.btn-next:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,229,255,0.35); }
.btn-next:disabled { opacity: 0.4; cursor: not-allowed; transform: none; }
.btn-back {
background: var(–glass); border: 1px solid var(–border); color: var(–muted);
padding: 12px 24px; border-radius: 10px;
font-family: ‘Exo 2’, sans-serif; font-size: 15px; font-weight: 600; cursor: pointer; transition: 0.3s;
}
.btn-back:hover { border-color: var(–diamond); color: var(–diamond); }

/* HOW IT WORKS */
.how-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 20px; }
.how-card {
background: var(–card-bg); border: 1px solid var(–border); border-radius: 20px;
padding: 28px 22px; text-align: center; transition: 0.3s; backdrop-filter: blur(10px);
}
.how-card:hover { border-color: var(–diamond); transform: translateY(-5px); }
.how-num {
width: 48px; height: 48px; border-radius: 50%; border: 2px solid var(–diamond);
color: var(–diamond); font-size: 18px; font-weight: 700; display: flex;
align-items: center; justify-content: center; margin: 0 auto 16px; font-family: ‘Rajdhani’, sans-serif;
}
.how-icon { font-size: 36px; margin-bottom: 14px; }
.how-title { font-size: 16px; font-weight: 700; margin-bottom: 8px; }
.how-desc { font-size: 13px; color: var(–muted); line-height: 1.6; }

/* DIVIDER */
.divider { height: 1px; background: linear-gradient(90deg, transparent, var(–border), transparent); margin: 40px 0; }

/* TESTIMONIALS */
.testi-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 16px; }
.testi-card {
background: var(–card-bg); border: 1px solid var(–border); border-radius: 18px; padding: 22px;
backdrop-filter: blur(10px); transition: 0.3s;
}
.testi-card:hover { border-color: rgba(0,229,255,0.3); }
.testi-stars { color: var(–gold); margin-bottom: 12px; font-size: 14px; }
.testi-text { font-size: 14px; color: var(–muted); line-height: 1.7; margin-bottom: 16px; font-style: italic; }
.testi-author { display: flex; align-items: center; gap: 10px; }
.testi-avatar { width: 36px; height: 36px; border-radius: 50%; background: linear-gradient(135deg, var(–flame), var(–diamond)); display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 15px; }
.testi-name { font-size: 14px; font-weight: 700; }
.testi-loc { font-size: 12px; color: var(–muted); }

/* FOOTER */
footer {
position: relative; z-index: 1; background: rgba(0,0,0,0.5);
border-top: 1px solid var(–border); padding: 40px 24px; text-align: center;
}
.footer-logo { font-family: ‘Rajdhani’, sans-serif; font-size: 24px; font-weight: 700; margin-bottom: 16px; }
.footer-text { color: var(–muted); font-size: 13px; line-height: 1.8; }
.footer-links { display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; margin: 16px 0; }
.footer-links a { color: var(–muted); text-decoration: none; font-size: 13px; transition: 0.2s; }
.footer-links a:hover { color: var(–diamond); }

/* RESPONSIVE */
@media (max-width: 600px) {
.wizard-body { padding: 20px 16px; }
.packs-grid { grid-template-columns: 1fr 1fr; }
.payment-grid { grid-template-columns: 1fr 1fr; }
}

/* HIDDEN PANELS */
.panel { display: none; }
.panel.active { display: block; animation: fade-in 0.3s ease; }

/* LIVE INDICATOR */
.live-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; background: var(–success); margin-right: 6px; animation: blink 1s infinite; }
@keyframes blink { 0%,100% { opacity:1; } 50% { opacity:0.3; } }

/* SCROLL REVEAL */
.reveal { opacity: 0; transform: translateY(40px); transition: opacity 0.6s ease, transform 0.6s ease; }
.reveal.visible { opacity: 1; transform: none; }

/* FLOATING BADGE */
.float-badge {
position: fixed; bottom: 24px; right: 24px; z-index: 50;
background: linear-gradient(135deg, #25D366, #128C7E);
color: white; padding: 14px 20px; border-radius: 50px;
font-size: 14px; font-weight: 700; cursor: pointer;
display: flex; align-items: center; gap: 8px;
box-shadow: 0 8px 30px rgba(37,211,102,0.4);
text-decoration: none; animation: bounce 2s ease-in-out infinite;
}
@keyframes bounce { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-6px); } }
</style>

</head>
<body>

<div class="bg-canvas"></div>
<div class="grid-overlay"></div>
<div class="particles" id="particles"></div>

<!-- FLOATING WHATSAPP -->

<a class="float-badge" href="https://wa.me/243900424887" target="_blank">
  <svg width="20" height="20" fill="white" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
  Support WhatsApp
</a>

<!-- NAV -->

<nav>
  <div class="nav-logo">
    <span class="logo-diamond">💎</span>
    <span class="logo-text">DIAMOND<span>STORE</span></span>
  </div>
  <div style="display:flex; align-items:center; gap:14px;">
    <span style="font-size:12px; color:var(--muted);"><span class="live-dot"></span>En ligne</span>
    <div class="nav-lang">
      <button class="lang-btn" onclick="toggleLang()" id="langBtn">🌍 FR ▾</button>
      <div class="lang-dropdown" id="langDropdown">
        <div class="lang-option" onclick="setLang('FR','🇫🇷')">🇫🇷 Français</div>
        <div class="lang-option" onclick="setLang('EN','🇬🇧')">🇬🇧 English</div>
        <div class="lang-option" onclick="setLang('AR','🇸🇦')">🇸🇦 العربية</div>
        <div class="lang-option" onclick="setLang('SW','🇰🇪')">🇰🇪 Kiswahili</div>
        <div class="lang-option" onclick="setLang('HA','🇳🇬')">🇳🇬 Hausa</div>
        <div class="lang-option" onclick="setLang('AM','🇪🇹')">🇪🇹 Amharique</div>
        <div class="lang-option" onclick="setLang('LG','🇺🇬')">🇺🇬 Luganda</div>
        <div class="lang-option" onclick="setLang('LN','🇨🇩')">🇨🇩 Lingala</div>
        <div class="lang-option" onclick="setLang('KI','🇷🇼')">🇷🇼 Kinyarwanda</div>
        <div class="lang-option" onclick="setLang('TW','🇬🇭')">🇬🇭 Twi</div>
        <div class="lang-option" onclick="setLang('YO','🇳🇬')">🇳🇬 Yoruba</div>
        <div class="lang-option" onclick="setLang('IG','🇳🇬')">🇳🇬 Igbo</div>
        <div class="lang-option" onclick="setLang('PT','🇧🇷')">🇧🇷 Português</div>
        <div class="lang-option" onclick="setLang('ES','🇪🇸')">🇪🇸 Español</div>
        <div class="lang-option" onclick="setLang('TR','🇹🇷')">🇹🇷 Türkçe</div>
        <div class="lang-option" onclick="setLang('RU','🇷🇺')">🇷🇺 Русский</div>
        <div class="lang-option" onclick="setLang('ZH','🇨🇳')">🇨🇳 中文</div>
        <div class="lang-option" onclick="setLang('HI','🇮🇳')">🇮🇳 हिन्दी</div>
        <div class="lang-option" onclick="setLang('ID','🇮🇩')">🇮🇩 Bahasa Indonesia</div>
        <div class="lang-option" onclick="setLang('TH','🇹🇭')">🇹🇭 ภาษาไทย</div>
        <div class="lang-option" onclick="setLang('VI','🇻🇳')">🇻🇳 Tiếng Việt</div>
        <div class="lang-option" onclick="setLang('DE','🇩🇪')">🇩🇪 Deutsch</div>
        <div class="lang-option" onclick="setLang('IT','🇮🇹')">🇮🇹 Italiano</div>
        <div class="lang-option" onclick="setLang('NL','🇳🇱')">🇳🇱 Nederlands</div>
      </div>
    </div>
  </div>
</nav>

<!-- HERO -->

<section class="hero">
  <div class="hero-badge">🔥 Recharge Instantanée • Afrique &amp; Monde</div>
  <h1 class="hero-title">
    Rechargez Vos<br>
    <span class="line2">💎 Diamants</span>
    <span class="flame"> Free Fire</span>
  </h1>
  <p class="hero-subtitle" id="heroSub">
    Achetez vos diamants et monnaie de jeux en toute sécurité — paiement Mobile Money, livraison sur WhatsApp en quelques minutes.
  </p>
  <div class="hero-cta">
    <button class="btn-primary" onclick="scrollToOrder()">Commander Maintenant 🚀</button>
    <button class="btn-secondary" onclick="scrollToHow()">Comment ça marche ?</button>
  </div>
</section>

<!-- TRUST -->

<div class="trust-bar reveal">
  <div class="trust-item"><div class="trust-icon">⚡</div><div class="trust-val">< 5 min</div><div class="trust-label">Livraison WhatsApp</div></div>
  <div class="trust-item"><div class="trust-icon">🛡️</div><div class="trust-val">100%</div><div class="trust-label">Sécurisé &amp; Fiable</div></div>
  <div class="trust-item"><div class="trust-icon">💰</div><div class="trust-val">20+</div><div class="trust-label">Méthodes de paiement</div></div>
  <div class="trust-item"><div class="trust-icon">🌍</div><div class="trust-val">50+</div><div class="trust-label">Pays acceptés</div></div>
  <div class="trust-item"><div class="trust-icon">⭐</div><div class="trust-val">4.9/5</div><div class="trust-label">Satisfaction client</div></div>
</div>

<!-- ORDER SECTION -->

<section class="section" id="order">
  <div class="section-header reveal">
    <div class="section-tag">Commander</div>
    <h2 class="section-title">Votre <span>Recharge</span> en 3 étapes</h2>
    <p class="section-sub">Simple, rapide, sécurisé — livraison sur votre WhatsApp</p>
  </div>

  <div class="wizard reveal">
    <!-- STEPS BAR -->
    <div class="wizard-steps">
      <div class="wizard-step active" id="stepTab1">
        <div class="wizard-step-num">1</div>Jeu &amp; Pack
      </div>
      <div class="wizard-step" id="stepTab2">
        <div class="wizard-step-num">2</div>Vos infos
      </div>
      <div class="wizard-step" id="stepTab3">
        <div class="wizard-step-num">3</div>Paiement
      </div>
      <div class="wizard-step" id="stepTab4">
        <div class="wizard-step-num">4</div>Confirmation
      </div>
    </div>

```
<div class="wizard-body">

  <!-- PANEL 1: GAME + PACK -->
  <div class="panel active" id="panel1">
    <h3 style="font-size:18px; font-weight:700; margin-bottom:20px;">🎮 Choisissez votre jeu</h3>
    <div class="games-grid" id="gameGrid">
      <div class="game-card selected" onclick="selectGame(this,'free-fire')" data-game="free-fire">
        <div class="check-mark">✓</div>
        <span class="game-emoji">🔥</span>
        <div class="game-name">FREE FIRE</div>
        <div class="game-badge badge-hot">🔥 TOP #1</div>
      </div>
      <div class="game-card" onclick="selectGame(this,'pubg')" data-game="pubg">
        <div class="check-mark">✓</div>
        <span class="game-emoji">🪖</span>
        <div class="game-name">PUBG MOBILE</div>
        <div class="game-badge badge-top">⭐ Populaire</div>
      </div>
      <div class="game-card" onclick="selectGame(this,'mobile-legends')" data-game="mobile-legends">
        <div class="check-mark">✓</div>
        <span class="game-emoji">⚔️</span>
        <div class="game-name">MOBILE LEGENDS</div>
        <div class="game-badge badge-new">✨ Nouveau</div>
      </div>
      <div class="game-card" onclick="selectGame(this,'clash-of-clans')" data-game="clash-of-clans">
        <div class="check-mark">✓</div>
        <span class="game-emoji">🏰</span>
        <div class="game-name">CLASH OF CLANS</div>
        <div class="game-badge badge-top">⭐ Populaire</div>
      </div>
      <div class="game-card" onclick="selectGame(this,'call-of-duty')" data-game="call-of-duty">
        <div class="check-mark">✓</div>
        <span class="game-emoji">🔫</span>
        <div class="game-name">CALL OF DUTY</div>
        <div class="game-badge badge-new">🆕 Nouveau</div>
      </div>
      <div class="game-card" onclick="selectGame(this,'roblox')" data-game="roblox">
        <div class="check-mark">✓</div>
        <span class="game-emoji">🎲</span>
        <div class="game-name">ROBLOX</div>
        <div class="game-badge badge-hot">🔥 Tendance</div>
      </div>
    </div>

    <div class="divider"></div>

    <h3 style="font-size:18px; font-weight:700; margin-bottom:20px;">💎 Choisissez votre pack</h3>
    <div class="packs-grid" id="packGrid">
      <div class="pack-card" onclick="selectPack(this,100,'Starter','1.90')">
        <div class="pack-diamonds">100</div>
        <div class="pack-unit">Diamants 💎</div>
        <div class="pack-price data-price" data-usd="1.90">$1.90</div>
        <div class="pack-currency">selon votre pays</div>
      </div>
      <div class="pack-card" onclick="selectPack(this,310,'Mini','5.70')">
        <div class="pack-diamonds">310</div>
        <div class="pack-unit">Diamants 💎</div>
        <div class="pack-price data-price" data-usd="5.70">$5.70</div>
        <div class="pack-currency">selon votre pays</div>
        <div class="pack-bonus">+10 BONUS</div>
      </div>
      <div class="pack-card featured" onclick="selectPack(this,520,'Standard','9.50')">
        <div class="pack-best">✨ MEILLEUR PRIX</div>
        <div class="pack-diamonds">520</div>
        <div class="pack-unit">Diamants 💎</div>
        <div class="pack-price data-price" data-usd="9.50">$9.50</div>
        <div class="pack-currency">selon votre pays</div>
        <div class="pack-bonus">+20 BONUS</div>
      </div>
      <div class="pack-card" onclick="selectPack(this,1060,'Pro','19.00')">
        <div class="pack-diamonds">1060</div>
        <div class="pack-unit">Diamants 💎</div>
        <div class="pack-price data-price" data-usd="19.00">$19.00</div>
        <div class="pack-currency">selon votre pays</div>
        <div class="pack-bonus">+60 BONUS</div>
      </div>
      <div class="pack-card" onclick="selectPack(this,2180,'Elite','38.00')">
        <div class="pack-diamonds">2180</div>
        <div class="pack-unit">Diamants 💎</div>
        <div class="pack-price data-price" data-usd="38.00">$38.00</div>
        <div class="pack-currency">selon votre pays</div>
        <div class="pack-bonus">+180 BONUS 🔥</div>
      </div>
      <div class="pack-card" onclick="selectPack(this,5600,'VIP','95.00')">
        <div class="pack-diamonds">5600</div>
        <div class="pack-unit">Diamants 💎</div>
        <div class="pack-price data-price" data-usd="95.00">$95.00</div>
        <div class="pack-currency">selon votre pays</div>
        <div class="pack-bonus">+500 BONUS 👑</div>
      </div>
    </div>

    <div class="wizard-nav">
      <button class="btn-next" id="btn1next" onclick="goStep(2)" disabled>Continuer →</button>
    </div>
  </div>

  <!-- PANEL 2: INFOS -->
  <div class="panel" id="panel2">
    <h3 style="font-size:18px; font-weight:700; margin-bottom:24px;">👤 Vos informations</h3>

    <div class="form-group">
      <label class="form-label">Votre pays</label>
      <select class="country-select" id="countrySelect" onchange="updateCountry()">
        <option value="">-- Sélectionnez votre pays --</option>
        <optgroup label="🌍 Afrique Centrale">
          <option value="CD">🇨🇩 République Démocratique du Congo (CDF)</option>
          <option value="CG">🇨🇬 Congo-Brazzaville (XAF)</option>
          <option value="CM">🇨🇲 Cameroun (XAF)</option>
          <option value="GA">🇬🇦 Gabon (XAF)</option>
          <option value="CF">🇨🇫 Centrafrique (XAF)</option>
        </optgroup>
        <optgroup label="🌍 Afrique de l'Ouest">
          <option value="CI">🇨🇮 Côte d'Ivoire (XOF)</option>
          <option value="SN">🇸🇳 Sénégal (XOF)</option>
          <option value="ML">🇲🇱 Mali (XOF)</option>
          <option value="BF">🇧🇫 Burkina Faso (XOF)</option>
          <option value="GN">🇬🇳 Guinée (GNF)</option>
          <option value="NG">🇳🇬 Nigeria (NGN)</option>
          <option value="GH">🇬🇭 Ghana (GHS)</option>
          <option value="TG">🇹🇬 Togo (XOF)</option>
          <option value="BJ">🇧🇯 Bénin (XOF)</option>
          <option value="NE">🇳🇪 Niger (XOF)</option>
        </optgroup>
        <optgroup label="🌍 Afrique de l'Est">
          <option value="KE">🇰🇪 Kenya (KES)</option>
          <option value="TZ">🇹🇿 Tanzanie (TZS)</option>
          <option value="UG">🇺🇬 Ouganda (UGX)</option>
          <option value="RW">🇷🇼 Rwanda (RWF)</option>
          <option value="BI">🇧🇮 Burundi (BIF)</option>
          <option value="ET">🇪🇹 Éthiopie (ETB)</option>
        </optgroup>
        <optgroup label="🌍 Afrique Australe">
          <option value="ZA">🇿🇦 Afrique du Sud (ZAR)</option>
          <option value="ZM">🇿🇲 Zambie (ZMW)</option>
          <option value="ZW">🇿🇼 Zimbabwe (ZWL)</option>
          <option value="MZ">🇲🇿 Mozambique (MZN)</option>
          <option value="MG">🇲🇬 Madagascar (MGA)</option>
        </optgroup>
        <optgroup label="🌍 Afrique du Nord">
          <option value="MA">🇲🇦 Maroc (MAD)</option>
          <option value="DZ">🇩🇿 Algérie (DZD)</option>
          <option value="TN">🇹🇳 Tunisie (TND)</option>
          <option value="EG">🇪🇬 Égypte (EGP)</option>
        </optgroup>
        <optgroup label="🌎 Reste du monde">
          <option value="FR">🇫🇷 France (EUR)</option>
          <option value="US">🇺🇸 États-Unis (USD)</option>
          <option value="GB">🇬🇧 Royaume-Uni (GBP)</option>
          <option value="BR">🇧🇷 Brésil (BRL)</option>
          <option value="IN">🇮🇳 Inde (INR)</option>
        </optgroup>
      </select>
    </div>

    <div class="form-group">
      <label class="form-label">Votre ID Free Fire / Jeu</label>
      <input type="text" class="form-input" id="gameId" placeholder="Ex: 123456789" oninput="checkStep2()">
      <div class="form-hint">💡 Trouvez votre ID dans le profil de votre jeu</div>
    </div>

    <div class="form-group">
      <label class="form-label">Votre numéro WhatsApp</label>
      <input type="tel" class="form-input" id="waNumber" placeholder="Ex: +243 900 000 000" oninput="checkStep2()">
      <div class="form-hint">📱 Nous livrons votre commande sur ce numéro WhatsApp</div>
    </div>

    <div class="form-group">
      <label class="form-label">Votre pseudo en jeu (facultatif)</label>
      <input type="text" class="form-input" id="pseudo" placeholder="Ex: ProGamer_Fire">
    </div>

    <div class="wizard-nav">
      <button class="btn-back" onclick="goStep(1)">← Retour</button>
      <button class="btn-next" id="btn2next" onclick="goStep(3)" disabled>Continuer →</button>
    </div>
  </div>

  <!-- PANEL 3: PAYMENT -->
  <div class="panel" id="panel3">
    <h3 style="font-size:18px; font-weight:700; margin-bottom:8px;">💳 Mode de paiement</h3>
    <p style="color:var(--muted); font-size:13px; margin-bottom:24px;">Choisissez votre méthode de paiement locale</p>

    <div class="payment-grid" id="paymentGrid">
      <!-- Africa Central -->
      <div class="pay-card" onclick="selectPay(this,'M-Pesa')"><div class="pay-logo" style="background:rgba(255,77,28,0.15);">🔴</div><div><div class="pay-name">M-Pesa</div><div class="pay-country">🇨🇩🇰🇪🇹🇿 RDC/Kenya/TZ</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Airtel Money')"><div class="pay-logo" style="background:rgba(220,50,50,0.15);">📱</div><div><div class="pay-name">Airtel Money</div><div class="pay-country">🇨🇩🇺🇬🇷🇼 RDC/Uganda/RW</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Orange Money')"><div class="pay-logo" style="background:rgba(255,165,0,0.15);">🟠</div><div><div class="pay-name">Orange Money</div><div class="pay-country">🇨🇮🇸🇳🇨🇲🇲🇱 Multi-pays</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'MTN Mobile Money')"><div class="pay-logo" style="background:rgba(255,200,0,0.15);">🟡</div><div><div class="pay-name">MTN MoMo</div><div class="pay-country">🇨🇲🇬🇭🇺🇬🇧🇯 Multi-pays</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Wave')"><div class="pay-logo" style="background:rgba(0,180,255,0.15);">🌊</div><div><div class="pay-name">Wave</div><div class="pay-country">🇸🇳🇨🇮🇧🇫🇲🇱 Afrique Ouest</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Moov Money')"><div class="pay-logo" style="background:rgba(0,100,255,0.15);">🔵</div><div><div class="pay-name">Moov Money</div><div class="pay-country">🇧🇫🇧🇯🇨🇮🇬🇦 Multi-pays</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Mpesa Kenya')"><div class="pay-logo" style="background:rgba(0,150,80,0.15);">🟢</div><div><div class="pay-name">M-Pesa Kenya</div><div class="pay-country">🇰🇪 Kenya</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'EcoCash')"><div class="pay-logo" style="background:rgba(0,180,100,0.15);">💚</div><div><div class="pay-name">EcoCash</div><div class="pay-country">🇿🇼 Zimbabwe</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Tigopesa')"><div class="pay-logo" style="background:rgba(0,80,200,0.15);">🌀</div><div><div class="pay-name">Tigo Pesa</div><div class="pay-country">🇹🇿🇲🇿🇬🇭 Multi-pays</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Free Money')"><div class="pay-logo" style="background:rgba(255,50,100,0.15);">🆓</div><div><div class="pay-name">Free Money</div><div class="pay-country">🇸🇳 Sénégal</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Zamtel Money')"><div class="pay-logo" style="background:rgba(100,0,200,0.15);">💜</div><div><div class="pay-name">Zamtel Money</div><div class="pay-country">🇿🇲 Zambie</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Afrikpay')"><div class="pay-logo" style="background:rgba(255,100,0,0.15);">🌍</div><div><div class="pay-name">Afrikpay</div><div class="pay-country">🌍 Multi-pays</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'CinetPay')"><div class="pay-logo" style="background:rgba(0,200,150,0.15);">💳</div><div><div class="pay-name">CinetPay</div><div class="pay-country">🌍 Afrique Ouest</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Flooz')"><div class="pay-logo" style="background:rgba(255,150,0,0.15);">💰</div><div><div class="pay-name">Flooz</div><div class="pay-country">🇧🇯🇹🇬 Bénin/Togo</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'GCash')"><div class="pay-logo" style="background:rgba(0,100,255,0.15);">🇵🇭</div><div><div class="pay-name">GCash</div><div class="pay-country">🇵🇭 Philippines</div></div><span class="pay-check">✓</span></div>
      <div class="pay-card" onclick="selectPay(this,'Transfirst')"><div class="pay-logo" style="background:rgba(150,0,255,0.15);">⚡</div><div><div class="pay-name">Transfirst</div><div class="pay-country">🌍 International</div></div><span class="pay-check">✓</span></div>
    </div>

    <div id="payPhoneGroup" style="display:none; margin-top:16px;">
      <div class="form-group">
        <label class="form-label">Numéro Mobile Money</label>
        <input type="tel" class="form-input" id="payPhone" placeholder="Ex: +243 993 341 651" oninput="checkStep3()">
        <div class="form-hint" id="payHint">📲 Entrez le numéro utilisé pour le paiement</div>
      </div>
    </div>

    <div class="wizard-nav">
      <button class="btn-back" onclick="goStep(2)">← Retour</button>
      <button class="btn-next" id="btn3next" onclick="goStep(4)" disabled>Vérifier →</button>
    </div>
  </div>

  <!-- PANEL 4: CONFIRMATION -->
  <div class="panel" id="panel4">
    <div style="text-align:center; margin-bottom:28px;">
      <div style="font-size:64px; margin-bottom:12px;">🛒</div>
      <h3 style="font-size:22px; font-weight:700;">Récapitulatif de commande</h3>
      <p style="color:var(--muted); font-size:14px;">Vérifiez vos informations avant de commander</p>
    </div>

    <div class="summary-box" id="summaryBox">
      <div class="summary-row"><span class="summary-key">🎮 Jeu</span><span class="summary-val highlight" id="s-game">-</span></div>
      <div class="summary-row"><span class="summary-key">💎 Pack</span><span class="summary-val highlight" id="s-pack">-</span></div>
      <div class="summary-row"><span class="summary-key">🆔 ID Joueur</span><span class="summary-val" id="s-id">-</span></div>
      <div class="summary-row"><span class="summary-key">📱 WhatsApp</span><span class="summary-val" id="s-wa">-</span></div>
      <div class="summary-row"><span class="summary-key">💳 Paiement</span><span class="summary-val" id="s-pay">-</span></div>
      <div class="summary-row"><span class="summary-key">🌍 Pays</span><span class="summary-val" id="s-country">-</span></div>
      <div class="summary-row">
        <span class="summary-key" style="font-size:16px; font-weight:700;">💰 Total</span>
        <span class="summary-val price" id="s-price">-</span>
      </div>
    </div>

    <div style="background:rgba(37,211,102,0.07); border:1px solid rgba(37,211,102,0.2); border-radius:14px; padding:18px; margin-bottom:24px;">
      <div style="font-size:14px; font-weight:600; color:var(--success); margin-bottom:8px;">📋 Comment ça marche :</div>
      <div style="font-size:13px; color:var(--muted); line-height:1.8;">
        1️⃣ Cliquez sur <strong style="color:white;">"Commander via WhatsApp"</strong><br>
        2️⃣ Envoyez le message automatique à notre équipe<br>
        3️⃣ Nous vous envoyons le lien de paiement<br>
        4️⃣ Après confirmation, votre recharge est livrée instantanément ⚡
      </div>
    </div>

    <button class="btn-whatsapp" id="waBtn" onclick="sendWhatsApp()">
      <svg viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
      🚀 Commander via WhatsApp
    </button>

    <div style="text-align:center; margin-top:16px; color:var(--muted); font-size:12px;">
      🔒 Transaction 100% sécurisée • Livraison garantie
    </div>

    <div class="wizard-nav" style="justify-content:center;">
      <button class="btn-back" onclick="goStep(3)">← Modifier</button>
    </div>
  </div>

</div>
```

  </div>
</section>

<!-- HOW IT WORKS -->

<section class="section" id="how">
  <div class="section-header reveal">
    <div class="section-tag">Processus</div>
    <h2 class="section-title">Comment ça <span>marche</span> ?</h2>
    <p class="section-sub">Recharge en 4 étapes simples</p>
  </div>
  <div class="how-grid">
    <div class="how-card reveal">
      <div class="how-icon">🎮</div>
      <div class="how-num">1</div>
      <div class="how-title">Choisissez votre jeu</div>
      <div class="how-desc">Sélectionnez Free Fire, PUBG, Mobile Legends ou votre jeu préféré et votre pack de diamants.</div>
    </div>
    <div class="how-card reveal">
      <div class="how-icon">📋</div>
      <div class="how-num">2</div>
      <div class="how-title">Entrez vos infos</div>
      <div class="how-desc">Donnez votre ID joueur, votre pays et votre numéro WhatsApp pour la livraison.</div>
    </div>
    <div class="how-card reveal">
      <div class="how-icon">💳</div>
      <div class="how-num">3</div>
      <div class="how-title">Payez via Mobile Money</div>
      <div class="how-desc">Orange Money, M-Pesa, MTN, Wave et plus — payez avec votre méthode locale préférée.</div>
    </div>
    <div class="how-card reveal">
      <div class="how-icon">⚡</div>
      <div class="how-num">4</div>
      <div class="how-title">Recharge instantanée</div>
      <div class="how-desc">Vos diamants sont livrés sur votre WhatsApp en moins de 5 minutes après confirmation.</div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->

<section class="section">
  <div class="section-header reveal">
    <div class="section-tag">Avis clients</div>
    <h2 class="section-title">Ce que disent nos <span>joueurs</span></h2>
  </div>
  <div class="testi-grid">
    <div class="testi-card reveal">
      <div class="testi-stars">⭐⭐⭐⭐⭐</div>
      <div class="testi-text">"Super rapide ! J'ai commandé 520 diamants et j'ai reçu ma recharge en 3 minutes. Vraiment top !"</div>
      <div class="testi-author"><div class="testi-avatar">K</div><div><div class="testi-name">Koffi A.</div><div class="testi-loc">🇨🇮 Côte d'Ivoire</div></div></div>
    </div>
    <div class="testi-card reveal">
      <div class="testi-stars">⭐⭐⭐⭐⭐</div>
      <div class="testi-text">"J'avais peur au début mais tout s'est bien passé. Paiement Orange Money, livraison WhatsApp parfaite."</div>
      <div class="testi-author"><div class="testi-avatar">M</div><div><div class="testi-name">Moise K.</div><div class="testi-loc">🇨🇩 RDC Kinshasa</div></div></div>
    </div>
    <div class="testi-card reveal">
      <div class="testi-stars">⭐⭐⭐⭐⭐</div>
      <div class="testi-text">"Service excellent ! Le vendeur est disponible et réactif. Je recommande à tous les gamers africains."</div>
      <div class="testi-author"><div class="testi-avatar">A</div><div><div class="testi-name">Amara D.</div><div class="testi-loc">🇸🇳 Dakar, Sénégal</div></div></div>
    </div>
  </div>
</section>

<!-- FOOTER -->

<footer>
  <div class="footer-logo">💎 DIAMOND<span style="color:var(--diamond)">STORE</span></div>
  <div class="footer-links">
    <a href="#">Accueil</a>
    <a href="#">Free Fire</a>
    <a href="#">PUBG</a>
    <a href="#">Mobile Legends</a>
    <a href="https://wa.me/243900424887" target="_blank">WhatsApp</a>
  </div>
  <div class="footer-text">
    Paiement Mobile Money accepté : M-Pesa • Airtel Money • Orange Money • MTN MoMo • Wave • Moov Money • EcoCash • Tigo Pesa • Free Money et plus.<br>
    <span style="opacity:0.5; font-size:11px;">© 2025 DiamondStore. Tous droits réservés. | 20+ langues | 50+ pays</span>
  </div>
</footer>

<script>
  // STATE
  let state = {
    game: 'free-fire', gameName: 'FREE FIRE',
    pack: null, packName: null, packPrice: null,
    country: '', countryName: '',
    gameId: '', waNumber: '', pseudo: '',
    payMethod: '', payPhone: '',
    currentStep: 1
  };

  // PARTICLES
  function createParticles() {
    const container = document.getElementById('particles');
    for (let i = 0; i < 25; i++) {
      const p = document.createElement('div');
      p.className = 'particle';
      const size = Math.random() * 4 + 1;
      p.style.cssText = `
        width:${size}px; height:${size}px;
        left:${Math.random()*100}%;
        background: ${Math.random()>0.5 ? '#00E5FF' : '#FF4D1C'};
        animation-duration: ${Math.random()*15+10}s;
        animation-delay: ${Math.random()*10}s;
      `;
      container.appendChild(p);
    }
  }
  createParticles();

  // LANG
  function toggleLang() {
    document.getElementById('langDropdown').classList.toggle('open');
  }
  function setLang(code, flag) {
    document.getElementById('langBtn').textContent = flag + ' ' + code + ' ▾';
    document.getElementById('langDropdown').classList.remove('open');
  }
  document.addEventListener('click', e => {
    if (!e.target.closest('.nav-lang')) document.getElementById('langDropdown').classList.remove('open');
  });

  // SCROLL
  function scrollToOrder() { document.getElementById('order').scrollIntoView({behavior:'smooth'}); }
  function scrollToHow() { document.getElementById('how').scrollIntoView({behavior:'smooth'}); }

  // GAME SELECTION
  function selectGame(el, game) {
    document.querySelectorAll('.game-card').forEach(c => c.classList.remove('selected'));
    el.classList.add('selected');
    state.game = game;
    state.gameName = el.querySelector('.game-name').textContent;
    checkStep1();
  }

  // PACK SELECTION
  function selectPack(el, diamonds, name, usdPrice) {
    document.querySelectorAll('.pack-card').forEach(c => c.classList.remove('selected'));
    el.classList.add('selected');
    state.pack = diamonds;
    state.packName = diamonds + ' Diamants';
    state.packPrice = usdPrice;
    checkStep1();
  }

  function checkStep1() {
    document.getElementById('btn1next').disabled = !(state.game && state.pack);
  }

  // COUNTRY
  const currencies = {
    CD: {sym:'FC',name:'Francs Congolais',rate:2700},
    CG: {sym:'FCFA',name:'Franc CFA',rate:600},
    CM: {sym:'FCFA',name:'Franc CFA',rate:600},
    CI: {sym:'FCFA',name:'Franc CFA',rate:600},
    SN: {sym:'FCFA',name:'Franc CFA',rate:600},
    ML: {sym:'FCFA',name:'Franc CFA',rate:600},
    BF: {sym:'FCFA',name:'Franc CFA',rate:600},
    GN: {sym:'GNF',name:'Franc Guinéen',rate:8600},
    NG: {sym:'₦',name:'Naira',rate:1600},
    GH: {sym:'GH₵',name:'Cedi',rate:13},
    KE: {sym:'KSh',name:'Shilling Kenyan',rate:130},
    TZ: {sym:'TSh',name:'Shilling Tanzanien',rate:2600},
    UG: {sym:'USh',name:'Shilling Ougandais',rate:3700},
    RW: {sym:'RWF',name:'Franc Rwandais',rate:1300},
    ZA: {sym:'R',name:'Rand',rate:19},
    MA: {sym:'MAD',name:'Dirham',rate:10},
    DZ: {sym:'DA',name:'Dinar Algérien',rate:135},
    FR: {sym:'€',name:'Euro',rate:0.92},
    US: {sym:'$',name:'Dollar USD',rate:1},
    GB: {sym:'£',name:'Livre Sterling',rate:0.79},
    BR: {sym:'R$',name:'Real',rate:5.1},
    IN: {sym:'₹',name:'Roupie',rate:83},
    ET: {sym:'ETB',name:'Birr Éthiopien',rate:57},
    TG: {sym:'FCFA',name:'Franc CFA',rate:600},
    BJ: {sym:'FCFA',name:'Franc CFA',rate:600},
    NE: {sym:'FCFA',name:'Franc CFA',rate:600},
    GA: {sym:'FCFA',name:'Franc CFA',rate:600},
  };

  function updateCountry() {
    const sel = document.getElementById('countrySelect');
    state.country = sel.value;
    state.countryName = sel.options[sel.selectedIndex].text;
    updatePackPrices();
    checkStep2();
  }

  // Prix de vente avec 90% de bénéfice (prix officiel × 1.9)
  const packSellPrices = {100:1.90, 310:5.70, 520:9.50, 1060:19.00, 2180:38.00, 5600:95.00};

  function updatePackPrices() {
    const cur = (state.country && currencies[state.country]) ? currencies[state.country] : {sym:'$', rate:1};
    document.querySelectorAll('.pack-card').forEach(card => {
      const diamonds = parseInt(card.querySelector('.pack-diamonds').textContent);
      const usdPrice = packSellPrices[diamonds];
      if (usdPrice) {
        const localPrice = Math.round(usdPrice * cur.rate);
        card.querySelector('.pack-price').textContent = localPrice.toLocaleString() + ' ' + cur.sym;
      }
    });
  }
  // Afficher les prix USD dès le chargement
  window.addEventListener('DOMContentLoaded', updatePackPrices);

  function checkStep2() {
    const ok = document.getElementById('gameId').value.trim().length > 3
      && document.getElementById('waNumber').value.trim().length > 8
      && document.getElementById('countrySelect').value !== '';
    document.getElementById('btn2next').disabled = !ok;
    state.gameId = document.getElementById('gameId').value;
    state.waNumber = document.getElementById('waNumber').value;
  }

  // PAYMENT
  function selectPay(el, method) {
    document.querySelectorAll('.pay-card').forEach(c => c.classList.remove('selected'));
    el.classList.add('selected');
    state.payMethod = method;
    document.getElementById('payPhoneGroup').style.display = 'block';
    document.getElementById('payHint').textContent = '📲 Numéro ' + method + ' pour le paiement';
    checkStep3();
  }

  function checkStep3() {
    const ok = state.payMethod && document.getElementById('payPhone').value.trim().length > 6;
    document.getElementById('btn3next').disabled = !ok;
    state.payPhone = document.getElementById('payPhone').value;
  }

  // STEP NAVIGATION
  function goStep(n) {
    document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
    document.getElementById('panel'+n).classList.add('active');
    document.querySelectorAll('.wizard-step').forEach((t,i) => {
      t.classList.remove('active','done');
      if (i+1 < n) t.classList.add('done');
      else if (i+1 === n) t.classList.add('active');
    });
    state.currentStep = n;
    if (n === 4) fillSummary();
    document.querySelector('.wizard').scrollIntoView({behavior:'smooth', block:'start'});
  }

  function fillSummary() {
    const cur = (state.country && currencies[state.country]) ? currencies[state.country] : {sym:'$', rate:1};
    const usdPrice = state.pack ? (packSellPrices[state.pack] || parseFloat(state.packPrice)) : null;
    const priceLocal = usdPrice ? Math.round(usdPrice * cur.rate).toLocaleString() + ' ' + cur.sym : '-';
    document.getElementById('s-game').textContent = state.gameName;
    document.getElementById('s-pack').textContent = state.pack + ' Diamants 💎';
    document.getElementById('s-id').textContent = state.gameId;
    document.getElementById('s-wa').textContent = state.waNumber;
    document.getElementById('s-pay').textContent = state.payMethod;
    document.getElementById('s-country').textContent = state.countryName;
    document.getElementById('s-price').textContent = priceLocal;
  }

  // WHATSAPP
  function sendWhatsApp() {
    const cur = (state.country && currencies[state.country]) ? currencies[state.country] : {sym:'$', rate:1};
    const usdPrice = state.pack ? (packSellPrices[state.pack] || parseFloat(state.packPrice)) : 0;
    const priceLocal = Math.round(usdPrice * cur.rate).toLocaleString() + ' ' + cur.sym;
    const msg = encodeURIComponent(
`🎮 *NOUVELLE COMMANDE - DiamondStore*
━━━━━━━━━━━━━━━━━━━━
🎯 *Jeu :* ${state.gameName}
💎 *Pack :* ${state.pack} Diamants
🆔 *ID Joueur :* ${state.gameId}
👤 *Pseudo :* ${state.pseudo || 'Non renseigné'}
━━━━━━━━━━━━━━━━━━━━
🌍 *Pays :* ${state.countryName}
💳 *Paiement :* ${state.payMethod}
📲 *N° Mobile Money :* ${state.payPhone}
📱 *WhatsApp livraison :* ${state.waNumber}
━━━━━━━━━━━━━━━━━━━━
💰 *Montant :* ${priceLocal}

✅ Je confirme ma commande et attends le lien de paiement.`
    );
    window.open('https://wa.me/243900424887?text=' + msg, '_blank');
  }

  // SCROLL REVEAL
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>

</body>
</html>
