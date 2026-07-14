<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NaresLowly - Shiraori System</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root { --bg:#070708; --card:#121214; --accent:#ff2a4a; --accent2:#ffffff; --text:#fff; --muted:#888; }
  *{margin:0;padding:0;box-sizing:border-box}
  body{background:var(--bg);color:var(--text);font-family:'Space Grotesk',sans-serif;overflow-x:hidden}
  canvas#web{position:fixed;top:0;left:0;width:100%;height:100%;z-index:0;pointer-events:none;opacity:0.6}
 .container{max-width:950px;margin:0 auto;padding:24px;position:relative;z-index:1}
  nav{display:flex;justify-content:space-between;align-items:center;padding:18px 0;border-bottom:1px solid #1e1e20}
 .logo{font-weight:700;letter-spacing:3px;font-size:14px}
 .hero{padding:90px 0 30px}
 .hero h1{font-size:72px;line-height:0.9;font-weight:700;letter-spacing:-2px}
 .hero h1 i{font-style:normal;color:var(--accent);text-shadow:0 0 20px #ff2a4a88}
 .glitch{position:relative}
 .hero p{color:#aaa;max-width:520px;margin-top:22px;font-size:17px;line-height:1.7}
 .badge{border:1px solid #2a2a2e;background:#111;padding:7px 14px;border-radius:99px;font-size:11px;color:#aaa;font-family:'JetBrains Mono',monospace}
 .grid{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-top:50px}
 .card{background:rgba(18,18,20,0.9);backdrop-filter:blur(10px);border:1px solid #232326;border-radius:20px;padding:28px;transition:.3s}
 .card:hover{border-color:var(--accent);transform:translateY(-4px)}
 .card h3{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:1.5px;color:var(--muted);text-transform:uppercase;margin-bottom:14px}
 .card h2{font-size:26px;margin-bottom:10px}
 .thread{width:100%;height:1px;background:linear-gradient(90deg,transparent,var(--accent),transparent);margin:14px 0;opacity:0.5}
 .footer{margin-top:90px;padding:40px 0;border-top:1px solid #1e1e1e;text-align:center;color:#666;font-family:'JetBrains Mono',monospace;font-size:11px}
  @media(max-width:720px){.hero h1{font-size:44px}.grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<canvas id="web"></canvas>
<div class="container">
  <nav>
    <div class="logo">NARESLOWLY // SHIRAORI.SYS</div>
    <div style="font-family:'JetBrains Mono';font-size:10px;color:#666">MID TIER / GOD TIER CONTROL</div>
  </nav>

  <section class="hero">
    <div class="badge">● THREAD CONNECTED - READY TO HUNT</div>
    <h1>I AM <i>NARES</i>.<br>THE TRAP<br>IS ALREADY SET.</h1>
    <p>Debatter. Bukan yang teriak paling kencang, tapi yang bikin lawan sadar dia sudah kalah dari 2 argumen lalu. Main seperti <b>Shiraori</b>: sabar, dingin, mematikan.</p>
  </section>

  <div class="grid">
    <div class="card">
      <h3>01 // Status</h3>
      <h2>Debatter</h2>
      <div class="thread"></div>
      <p style="color:#999">Framing, rebuttal, dan closing yang tidak memberi ruang napas. Kalau kamu masuk ke web gue, kamu sudah di dalam argumen gue.</p>
    </div>
    <div class="card" style="border-color:#ff2a4a55">
      <h3>02 // Main Weapon</h3>
      <h2>Shiraori - Mid Tier</h2>
      <div class="thread"></div>
      <p style="color:#999">Semua bilang mid. Gue bilang: <i>perfectly balanced</i>. Kontrol peta, baca gerakan, punish kesalahan kecil jadi kekalahan besar.</p>
      <p style="font-family:'JetBrains Mono';font-size:11px;margin-top:12px;color:var(--accent)">[ MASTERY: 87% ] ████████▊</p>
    </div>
    <div class="card">
      <h3>03 // Abilities</h3>
      <h2>Skillset</h2>
      <div class="thread"></div>
      <p>🕸️ <b>Thread Prison</b> - Mengunci lawan dalam definisi gue</p><br>
      <p>👁️ <b>Evil Eye</b> - Nemu fallacy sekecil apapun</p><br>
      <p>⚡ <b>Instant Rebuttal</b> - Counter sebelum lawan selesai ngomong</p>
    </div>
    <div class="card">
      <h3>04 // Quote</h3>
      <h2 style="font-weight:400;font-style:italic">"Kamu tidak kalah karena argumenmu lemah. Kamu kalah karena kamu main di jaringku."</h2>
      <p style="font-family:'JetBrains Mono';font-size:11px;margin-top:14px;color:#666">- NaresLowly</p>
    </div>
  </div>

  <div class="footer">NaresLowly © 2026 — No sosmed. No escape. 🕷️</div>
</div>

<script>
// Efek jaring laba-laba ngikutin kursor
const c = document.getElementById('web'), ctx = c.getContext('2d');
let w, h, mouse={x:-1000,y:-1000}, dots=[];
function resize(){w=c.width=window.innerWidth;h=c.height=window.innerHeight}
window.addEventListener('resize',resize); resize();
window.addEventListener('mousemove',e=>{mouse.x=e.clientX;mouse.y=e.clientY});
dots = Array.from({length:45},()=>({x:Math.random()*w,y:Math.random()*h,vx:(Math.random()-.5)*0.5,vy:(Math.random()-.5)*0.5}));
function draw(){
  ctx.clearRect(0,0,w,h);
  dots.forEach(d=>{d.x+=d.vx; d.y+=d.vy; if(d.x<0||d.x>w)d.vx*=-1; if(d.y<0||d.y>h)d.vy*=-1;
    let dist=Math.hypot(d.x-mouse.x,d.y-mouse.y);
    if(dist<180){ctx.strokeStyle=`rgba(255,42,74,${1-dist/180})`;ctx.beginPath();ctx.moveTo(d.x,d.y);ctx.lineTo(mouse.x,mouse.y);ctx.stroke();}
  });
  for(let i=0;i<dots.length;i++)for(let j=i+1;j<dots.length;j++){
    let dx=dots[i].x-dots[j].x, dy=dots[i].y-dots[j].y, d=Math.hypot(dx,dy);
    if(d<140){ctx.strokeStyle=`rgba(255,255,255,${0.15-d/1000})`;ctx.beginPath();ctx.moveTo(dots[i].x,dots[i].y);ctx.lineTo(dots[j].x,dots[j].y);ctx.stroke();}
  }
  requestAnimationFrame(draw);
} draw();
</script>
</body>
</html>
