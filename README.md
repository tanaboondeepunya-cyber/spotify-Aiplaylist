<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Spotifly — Black Snow UI (fixed)</title>
  <style>
    :root{ --accent1:#a86bff; --accent2:#6a1eff; }
    html,body{height:100%;margin:0;font-family:Inter,Arial;color:#fff;background:#000;overflow:hidden}

    /* snow canvas sits behind content (low z-index) */
    #snow{position:fixed;top:0;left:0;pointer-events:none;z-index:0;opacity:0.25}

    .stage{position:relative;min-height:100%;display:flex;align-items:center;justify-content:center;padding:40px;z-index:5}

    .card{
      width:980px;max-width:96%;border-radius:18px;padding:28px;
      background:rgba(40,40,40,0.35);backdrop-filter:blur(8px);
      border:1px solid rgba(255,255,255,0.05);
      box-shadow:0 12px 40px rgba(0,0,0,0.7);
      display:flex;gap:20px;position:relative;overflow:hidden;z-index:6;
    }

    .left{width:360px;min-width:260px}
    .right{flex:1;display:flex;flex-direction:column}

    h1{margin:0;font-size:28px;letter-spacing:0.6px}
    p.sub{margin:6px 0 18px;color:#dcdcff}

    .controls{display:flex;gap:12px;margin-top:12px}
    .btn{padding:12px 16px;border-radius:12px;cursor:pointer;font-weight:700;background:rgba(255,255,255,0.1);border:1px solid rgba(255,255,255,0.15);color:#fff}
    .btn.primary{background:linear-gradient(180deg,var(--accent1),var(--accent2));border:none;box-shadow:0 6px 20px rgba(120,60,255,0.4)}

    iframe{width:100%;height:100%;min-height:420px;border:0;border-radius:12px}

    /* relax canvas styling */
    #relaxCanvas{width:100%;height:240px;border-radius:12px;display:block;margin-bottom:16px;background:#000}

    /* visualizer */
    #visualizer{width:100%;height:100px;display:block;margin-top:12px}
  </style>
</head>
<body>
  <canvas id="snow"></canvas>

  <div class="stage">
    <div class="card" id="card">

      <div class="left">
        <h1>Spotifly</h1>
        <p class="sub">Black UI + Snowfall Edition</p>
        <canvas id="relaxCanvas"></canvas>
        <div class="controls">
          <button class="btn primary" id="playBtn">▶ Play Playlist</button>
          <button class="btn" id="openBtn">Open in Spotify</button>
        </div>
      </div>

      <div class="right">
        <iframe id="spIframe" src="" allow="encrypted-media"></iframe>
        <canvas id="visualizer"></canvas>
      </div>

    </div>
  </div>

<script>
// Playlist controls
const PLAYLIST_EMBED = "https://open.spotify.com/embed/playlist/6cZo2mBOrhyftYLjbS7FRP?si=dX0ZloRdT4mFnNPBQHwD2A";
const PLAYLIST_WEB = "https://open.spotify.com/playlist/6cZo2mBOrhyftYLjbS7FRP?si=dX0ZloRdT4mFnNPBQHwD2A";
const btnPlay = document.getElementById("playBtn");
const btnOpen = document.getElementById("openBtn");
const iframe = document.getElementById("spIframe");
btnPlay.onclick = () => iframe.src = PLAYLIST_EMBED;
btnOpen.onclick = () => window.open(PLAYLIST_WEB, "_blank");
</script>

<script>
// Relaxing silent clip (canvas waves)
const relax = document.getElementById('relaxCanvas');
const rctx = relax.getContext('2d');
function resizeRelax(){relax.width = relax.clientWidth; relax.height = relax.clientHeight;}
window.addEventListener('resize', resizeRelax);
resizeRelax();
let t=0;
function wave(){
  t += 0.008;
  const w = relax.width, h = relax.height;
  rctx.clearRect(0,0,w,h);
  let grad = rctx.createLinearGradient(0,0,w,h);
  grad.addColorStop(0,'#1a1a1a');
  grad.addColorStop(1,'#000');
  rctx.fillStyle = grad; rctx.fillRect(0,0,w,h);

  rctx.strokeStyle='rgba(140,100,255,0.45)';
  rctx.lineWidth=4; rctx.beginPath();
  for(let x=0;x<w;x+=2){
    let y = h/2 + Math.sin(x*0.01 + t)*22 + Math.cos(x*0.02 + t*0.4)*14;
    rctx.lineTo(x,y);
  }
  rctx.stroke();
  requestAnimationFrame(wave);
}
wave();
</script>

<script>
// Snow Effect (draws behind card)
const snow = document.getElementById('snow');
const sctx = snow.getContext('2d');
let W, H;
function resizeSnow(){W = snow.width = window.innerWidth; H = snow.height = window.innerHeight;}
window.addEventListener('resize', resizeSnow); resizeSnow();

let flakes = [];
for(let i=0;i<160;i++){
  flakes.push({x:Math.random()*W, y:Math.random()*H, r:1+Math.random()*3, dx:(Math.random()-.5)*0.5, dy:0.4+Math.random()*1});
}

function drawSnow(){
  sctx.clearRect(0,0,W,H);
  // draw soft, subtle flakes
  sctx.fillStyle = 'rgba(255,255,255,0.45)';
  sctx.beginPath();
  for(const f of flakes){ sctx.moveTo(f.x,f.y); sctx.arc(f.x,f.y,f.r,0,Math.PI*2); }
  sctx.fill();

  for(const f of flakes){ f.x += f.dx; f.y += f.dy; if(f.y>H) f.y = -5; if(f.x>W) f.x = 0; if(f.x<0) f.x = W; }
  requestAnimationFrame(drawSnow);
}
drawSnow();
</script>

<script>
// Visualizer (simulated or can be connected to an audio source)
const vis = document.getElementById('visualizer');
const vctx = vis.getContext('2d');
function resizeVis(){vis.width = vis.clientWidth; vis.height = 120;}
window.addEventListener('resize', resizeVis); resizeVis();

let bars = 48;
function drawVis(){
  vctx.clearRect(0,0,vis.width,vis.height);
  const bw = vis.width / bars;
  const time = Date.now()/500;
  for(let i=0;i<bars;i++){
    // smooth, soft white bars (simulate amplitude)
    let h = (Math.abs(Math.sin(time + i*0.3)) * 0.9 + Math.abs(Math.cos(time*0.5 + i*0.1))*0.2) * vis.height * 0.85;
    const x = i*bw + 2;
    const y = vis.height - h;
    // gradient for each bar (soft)
    const g = vctx.createLinearGradient(x,y,x,y+h);
    g.addColorStop(0,'rgba(255,255,255,0.95)');
    g.addColorStop(1,'rgba(255,255,255,0.35)');
    vctx.fillStyle = g;
    vctx.fillRect(x, y, bw-4, h);
  }
  requestAnimationFrame(drawVis);
}
drawVis();
</script>

</body>
</html>
