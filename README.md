<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Deviens un Super-Héros</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Bangers&display=swap');

  body {
    font-family: 'Bangers', cursive;
    background: radial-gradient(circle at center, #000 50%, #111);
    color: white;
    text-align: center;
    margin: 0;
    padding: 0;
    overflow-x: hidden;
  }

  .intro {
    background: rgba(0,0,0,0.85);
    padding: 50px 20px;
    animation: fadeIn 1.5s;
  }

  h1 {
    color: #ffeb3b;
    text-shadow: 3px 3px red;
    font-size: clamp(30px, 7vw, 48px);
  }

  .start-btn {
    background: #ff4444;
    border: none;
    padding: 15px 30px;
    border-radius: 12px;
    font-size: 22px;
    color: #fff;
    cursor: pointer;
    margin-top: 20px;
    transition: 0.3s;
  }

  .start-btn:hover { transform: scale(1.05); background: #ff6666; }

  .creator {
    display: none;
    background: #111;
    padding: 20px;
    border-top: 3px solid yellow;
    animation: fadeIn 1.2s;
  }

  select, input {
    font-family: 'Bangers', cursive;
    width: 80%;
    margin: 8px 0;
    padding: 10px;
    font-size: 18px;
    text-align: center;
    border-radius: 8px;
    border: none;
  }

  button {
    background: #ff4444;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 10px;
    font-size: 20px;
    cursor: pointer;
    transition: 0.3s;
    width: 85%;
    margin-top: 10px;
  }

  button:hover { background: #ff6666; transform: scale(1.05); }

  .hero-card {
    display: none;
    margin-top: 20px;
    padding: 20px;
    border-radius: 10px;
    background: rgba(0,0,0,0.8);
    border: 3px solid #ffeb3b;
    box-shadow: 0 0 15px #ffeb3b;
    animation: fadeIn 1s;
  }

  .hero-emoji { font-size: 60px; margin-bottom: 10px; }
  .hero-name { font-size: 30px; color: #ffeb3b; text-shadow: 2px 2px red; }
  .hero-line { margin: 8px 0; font-size: 20px; }
  .devise { color: #00e5ff; font-style: italic; }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  canvas#bg {
    position: fixed;
    top: 0; left: 0;
    z-index: -1;
    width: 100%; height: 100%;
  }
</style>
</head>
<body>

<canvas id="bg"></canvas>

<div class="intro" id="intro">
  <h1>💥 Ton destin t’appelle ! 💥</h1>
  <p>Une explosion cosmique bouleverse ton ADN. Tes pouvoirs s’éveillent… 🌀<br>
  Qui deviendras-tu ? Héros ou menace ? Le monde attend ton nom.</p>
  <button class="start-btn" onclick="startCreation()">Commencer ma transformation</button>
</div>

<div class="creator" id="creator">
  <input type="text" id="heroName" placeholder="Nom de ton héros...">
  <select id="heroPower">
    <option value="">-- Pouvoir principal --</option>
    <option>Contrôle du feu 🔥</option>
    <option>Super vitesse ⚡</option>
    <option>Télépathie 🧠</option>
    <option>Force surhumaine 💪</option>
    <option>Invisibilité 👻</option>
    <option>Technologie avancée 🤖</option>
    <option>Énergie cosmique 🌌</option>
  </select>
  <select id="heroOrigin">
    <option value="">-- Origine --</option>
    <option>New York 🇺🇸</option>
    <option>Wakanda 🌍</option>
    <option>Asgard 🌩️</option>
    <option>Gotham City 🌃</option>
    <option>Tokyo 🇯🇵</option>
    <option>Krypton 💫</option>
  </select>
  <select id="heroEmoji">
    <option value="">-- Avatar --</option>
    <option>🦸</option><option>🦹</option><option>🤖</option><option>🕷️</option>
    <option>🐆</option><option>⚡</option><option>🔥</option><option>💀</option>
  </select>
  <input type="text" id="heroMotto" placeholder="Devise héroïque...">
  <button onclick="generateHero()">✨ Révéler mon identité</button>
</div>

<div class="hero-card" id="heroCard">
  <div class="hero-emoji" id="displayEmoji">🦸</div>
  <div class="hero-name" id="displayName"></div>
  <div class="hero-line" id="displayPower"></div>
  <div class="hero-line" id="displayOrigin"></div>
  <div class="hero-line devise" id="displayMotto"></div>
  <p>🌌 Le monde a changé... et tu en es désormais le gardien.</p>
</div>

<script>
function startCreation() {
  document.getElementById('intro').style.display = 'none';
  document.getElementById('creator').style.display = 'block';
  playSound();
}

function generateHero() {
  const name = document.getElementById('heroName').value.trim() || "Héros mystère";
  const power = document.getElementById('heroPower').value || "Pouvoir inconnu";
  const origin = document.getElementById('heroOrigin').value || "Origine secrète";
  const emoji = document.getElementById('heroEmoji').value || "🦸";
  const motto = document.getElementById('heroMotto').value.trim() || "La justice triomphe toujours !";

  document.getElementById('displayEmoji').innerText = emoji;
  document.getElementById('displayName').innerText = name;
  document.getElementById('displayPower').innerText = "Pouvoir : " + power;
  document.getElementById('displayOrigin').innerText = "Origine : " + origin;
  document.getElementById('displayMotto').innerText = `"${motto}"`;

  document.getElementById('heroCard').style.display = 'block';

  // Change background according to power
  changeBackground(power);
}

// ambient particle effect
const canvas = document.getElementById('bg');
const ctx = canvas.getContext('2d');
let particles = [];
resizeCanvas();

window.addEventListener('resize', resizeCanvas);

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}

function createParticles(color) {
  particles = [];
  for (let i = 0; i < 60; i++) {
    particles.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      r: Math.random() * 3 + 1,
      dx: (Math.random() - 0.5) * 1.5,
      dy: (Math.random() - 0.5) * 1.5,
      color
    });
  }
}

function animate() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  particles.forEach(p => {
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
    ctx.fillStyle = p.color;
    ctx.fill();
    p.x += p.dx;
    p.y += p.dy;
    if (p.x < 0 || p.x > canvas.width) p.dx *= -1;
    if (p.y < 0 || p.y > canvas.height) p.dy *= -1;
  });
  requestAnimationFrame(animate);
}

function changeBackground(power) {
  let color = '#fff';
  if (power.includes('feu')) color = 'rgba(255,80,0,0.7)';
  else if (power.includes('vitesse')) color = 'rgba(255,255,0,0.7)';
  else if (power.includes('Technologie')) color = 'rgba(0,200,255,0.7)';
  else if (power.includes('Énergie')) color = 'rgba(150,0,255,0.7)';
  else color = 'rgba(255,255,255,0.5)';
  createParticles(color);
}

animate();

// basic sound feedback
function playSound() {
  const audio = new Audio('https://cdn.pixabay.com/download/audio/2022/03/15/audio_c17f61c367.mp3?filename=cinematic-whoosh-transition-1-14687.mp3');
  audio.volume = 0.2;
  audio.play();
}
</script>

</body>
</html>
