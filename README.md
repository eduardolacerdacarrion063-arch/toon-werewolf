# toon-werewolf
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Toon Werewolf — Lançamento 25/02/2026</title>
  <style>
    :root{
      --bg:#0b0f17;
      --card:#0f1720;
      --accent:#7dd3fc; /* azul claro */
      --moon:#fef08a;   /* amarelo lunar */
      --muted:#9aa4b2;
      --glass: rgba(255,255,255,0.04);
      font-family: Inter, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      min-height:100vh;
      background:
        radial-gradient(1200px 600px at 10% 10%, rgba(125,211,252,0.06), transparent 10%),
        radial-gradient(900px 400px at 90% 90%, rgba(254,208,0,0.03), transparent 10%),
        var(--bg);
      color:#e6eef6;
      -webkit-font-smoothing:antialiased;
      display:flex;
      align-items:center;
      justify-content:center;
      padding:28px;
    }
    .wrap{
      width:100%;
      max-width:980px;
    }
    .card{
      background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:16px;
      padding:22px;
      box-shadow: 0 10px 30px rgba(2,6,23,0.6);
      display:flex;
      gap:20px;
      align-items:flex-start;
    }
    .left{
      flex:1.1;
      min-width:260px;
    }
    .right{
      flex:0.9;
      min-width:260px;
      display:flex;
      flex-direction:column;
      gap:12px;
    }
    .logo{
      display:flex;
      align-items:center;
      gap:12px;
    }
    .logo .badge{
      width:64px;
      height:64px;
      border-radius:12px;
      background:linear-gradient(135deg,var(--moon), #ffd27f);
      display:flex;
      align-items:center;
      justify-content:center;
      color:#111;
      font-weight:800;
      font-size:20px;
      box-shadow:0 6px 20px rgba(255,208,90,0.12), inset 0 -6px 20px rgba(0,0,0,0.05);
    }
    h1{
      margin:0;
      font-size:22px;
      letter-spacing:0.2px;
    }
    p.lead{
      margin:10px 0 0 0;
      color:var(--muted);
      font-size:14px;
      line-height:1.4;
    }
    .hero{
      margin-top:14px;
      border-radius:12px;
      overflow:hidden;
      background:var(--card);
      border:1px solid rgba(255,255,255,0.03);
    }
    .hero img{
      width:100%;
      display:block;
      height:220px;
      object-fit:cover;
      background:#08121a;
    }
    .controls{
      display:flex;
      gap:10px;
      margin-top:12px;
      align-items:center;
      flex-wrap:wrap;
    }
    .btn{
      background:linear-gradient(180deg,var(--accent), #46c7f0);
      color:#052028;
      border:none;
      padding:10px 14px;
      border-radius:10px;
      font-weight:700;
      cursor:pointer;
      text-decoration:none;
      display:inline-flex;
      gap:8px;
      align-items:center;
      box-shadow:0 6px 18px rgba(73,199,224,0.12);
      font-size:14px;
    }
    .btn.ghost{
      background:transparent;
      color:var(--accent);
      border:1px solid rgba(125,211,252,0.12);
      box-shadow:none;
      font-weight:600;
    }
    .countdown{
      background:var(--glass);
      padding:12px;
      border-radius:10px;
      display:flex;
      gap:8px;
      align-items:center;
      justify-content:space-between;
      width:100%;
    }
    .time{
      display:flex;gap:8px;align-items:center;
    }
    .time > div{
      background:rgba(255,255,255,0.03);
      padding:8px 10px;
      border-radius:8px;
      text-align:center;
      min-width:54px;
    }
    .time .num{
      font-weight:800;
      font-size:18px;
      display:block;
    }
    .time .lbl{font-size:11px;color:var(--muted);}
    .meta{
      color:var(--muted);
      font-size:13px;
      margin-top:6px;
    }
    .socials{
      display:flex;
      gap:8px;
      margin-top:8px;
    }
    .socials a{
      color:var(--muted);
      font-size:13px;
      text-decoration:none;
      border-radius:8px;
      padding:6px 8px;
      background:rgba(255,255,255,0.02);
    }
    .video{
      border-radius:10px;
      overflow:hidden;
      background:#000;
      height:160px;
    }
    footer{
      margin-top:12px;
      color:var(--muted);
      font-size:12px;
    }
    @media (max-width:820px){
      .card{flex-direction:column}
      .hero img{height:200px}
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card" role="region" aria-label="Toon Werewolf Lançamento">
      <div class="left">
        <div class="logo">
          <div class="badge">TW</div>
          <div>
            <h1>TOON WEREWOLF</h1>
            <div class="meta">RPG de Corrida & Transformação • Android & iOS • Lançamento: 25/02/2026</div>
          </div>
        </div>

        <div class="hero" style="margin-top:14px;">
          <!-- Substitua pela arte do jogo -->
          <img src="https://via.placeholder.com/900x400.png?text=TOON+WEREWOLF+-+Loba+Lunar" alt="Arte do Toon Werewolf">
        </div>

        <div class="controls">
          <!-- Substitua hrefs pelos links reais (pré-registro / play store / app store) -->
          <a class="btn" href="#" id="playstore">Pré-registro Play Store</a>
          <a class="btn ghost" href="#" id="appstore">Entrar na fila App Store</a>
          <a class="btn ghost" href="#" id="discord">Junte-se ao Discord</a>
          <a class="btn" href="#" id="trailer" onclick="openTrailer(event)">Assistir Trailer</a>
        </div>

        <div style="margin-top:12px;">
          <div class="countdown" aria-live="polite">
            <div>
              <strong style="display:block">Lançamento em:</strong>
              <div class="time" style="margin-top:8px;">
                <div><span class="num" id="days">--</span><span class="lbl">dias</span></div>
                <div><span class="num" id="hours">--</span><span class="lbl">horas</span></div>
                <div><span class="num" id="minutes">--</span><span class="lbl">min</span></div>
                <div><span class="num" id="seconds">--</span><span class="lbl">seg</span></div>
              </div>
            </div>
            <div style="text-align:right;min-width:180px;">
              <div style="font-weight:700">25 de fevereiro de 2026</div>
              <div style="color:var(--muted);font-size:12px;margin-top:6px">Horário alvo: 00:00 (BRT)</div>
            </div>
          </div>
        </div>

        <footer>
          <div>© <strong>Toon Werewolf</strong> — Projeto independente • Arte e gameplay sujeitos a mudanças.</div>
        </footer>
      </div>

      <div class="right">
        <div style="font-weight:700">Trailer</div>
        <div class="video" id="videoWrap">
          <!-- Troque o iframe pelo embed final do YouTube/Vimeo -->
          <iframe id="trailerFrame" width="100%" height="100%" src="about:blank" title="Trailer Toon Werewolf" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:0"></iframe>
        </div>

        <div style="margin-top:6px;">
          <div style="font-weight:700">Siga-nos</div>
          <div class="socials">
            <a href="#" id="linkTik">TikTok</a>
            <a href="#" id="linkIg">Instagram</a>
            <a href="#" id="linkYT">YouTube</a>
            <a href="#" id="linkX">X</a>
          </div>
        </div>

        <div style="margin-top:10px;">
          <div style="font-weight:700">Sobre</div>
          <div class="meta">Toon Werewolf — Lançamento 25/02/2026. RPG de corrida, transformação e PvP com a Loba Lunar como protagonista.</div>
        </div>
      </div>
    </div>
  </div>

<script>
  // CONFIG: ajuste a data/hora alvo abaixo se quiser
  // Aqui definido para 25 de fevereiro de 2026 às 00:00 -03:00 (BRT)
  const target = new Date('2026-02-25T00:00:00-03:00').getTime();

  function updateCountdown(){
    const now = Date.now();
    const diff = target - now;
    if(diff <= 0){
      document.getElementById('days').textContent='00';
      document.getElementById('hours').textContent='00';
      document.getElementById('minutes').textContent='00';
      document.getElementById('seconds').textContent='00';
      // Optional: change UI when live
      document.querySelector('.countdown').style.background = 'linear-gradient(90deg, rgba(125,211,252,0.06), rgba(254,208,90,0.03))';
      return;
    }
    const s = Math.floor(diff/1000);
    const days = Math.floor(s / (3600*24));
    const hours = Math.floor((s % (3600*24)) / 3600);
    const minutes = Math.floor((s % 3600) / 60);
    const seconds = s % 60;

    document.getElementById('days').textContent = String(days).padStart(2,'0');
    document.getElementById('hours').textContent = String(hours).padStart(2,'0');
    document.getElementById('minutes').textContent = String(minutes).padStart(2,'0');
    document.getElementById('seconds').textContent = String(seconds).padStart(2,'0');
  }
  updateCountdown();
  setInterval(updateCountdown, 1000);

  // Trailer placeholder: substitua pelo link do YouTube (embed)
  const youtubeId = ''; // ex: 'dQw4w9WgXcQ'
  function openTrailer(e){
    e && e.preventDefault();
    if(!youtubeId){
      alert('Substitua "youtubeId" no código pelo ID do trailer (YouTube) para carregar o vídeo aqui.');
      return;
    }
    const url = 'https://www.youtube.com/embed/' + youtubeId + '?autoplay=1&rel=0';
    document.getElementById('trailerFrame').src = url;
    document.getElementById('videoWrap').scrollIntoView({behavior:'smooth'});
  }

  // Hooks para botões (troque pelos links reais)
  document.getElementById('playstore').href = '#'; // link de pré-registro Play Store
  document.getElementById('appstore').href = '#'; // link da App Store / TestFlight
  document.getElementById('discord').href = '#'; // invite do Discord
  document.getElementById('linkTik').href = '#';
  document.getElementById('linkIg').href = '#';
  document.getElementById('linkYT').href = '#';
  document.getElementById('linkX').href = '#';

  // Acessibilidade: permitir tocar para abrir trailer no mobile
  document.getElementById('trailer').addEventListener('touchstart', function(e){ openTrailer(e); }, {passive:true});
</script>
</body>
</html>
