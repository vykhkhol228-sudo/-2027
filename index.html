<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Тап-Мастер</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; user-select: none; }
  body {
    font-family: 'Segoe UI', Arial, sans-serif;
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
    min-height: 100vh;
    display: flex; flex-direction: column; align-items: center;
    color: #fff; overflow: hidden;
  }
  h1 { margin-top: 15px; font-size: 32px; color: #ffd93d; text-shadow: 2px 2px 8px rgba(0,0,0,.5); }
  .hud {
    display: flex; gap: 25px; margin: 12px 0;
    font-size: 20px; font-weight: bold;
  }
  .hud span { background: rgba(255,255,255,.1); padding: 8px 18px; border-radius: 12px; }
  #combo { color: #ff6b6b; transition: transform .1s; }
  #playfield {
    position: relative; width: min(90vw, 500px); height: min(60vh, 420px);
    background: rgba(255,255,255,.07); border-radius: 20px;
    border: 3px solid rgba(255,255,255,.2); overflow: hidden;
  }
  .target {
    position: absolute; width: 70px; height: 70px; border-radius: 50%;
    background: radial-gradient(circle at 35% 35%, #ffd93d, #f0932b);
    cursor: pointer; display: flex; align-items: center; justify-content: center;
    font-size: 34px; box-shadow: 0 0 20px rgba(255,217,61,.7);
    animation: pop .25s ease;
    transition: transform .1s;
  }
  .target:active { transform: scale(.85); }
  .target.gold { background: radial-gradient(circle at 35% 35%, #fff, #f5cd47); box-shadow: 0 0 28px rgba(255,255,255,.9); }
  .target.bomb { background: radial-gradient(circle at 35% 35%, #666, #222); box-shadow: 0 0 20px rgba(0,0,0,.8); }
  @keyframes pop { from { transform: scale(0); } to { transform: scale(1); } }
  .float-score {
    position: absolute; font-weight: bold; font-size: 24px; pointer-events: none;
    animation: floatUp .8s ease forwards; color: #7bed9f;
    text-shadow: 1px 1px 3px rgba(0,0,0,.6);
  }
  .float-score.bad { color: #ff6b6b; }
  @keyframes floatUp {
    from { opacity: 1; transform: translateY(0); }
    to   { opacity: 0; transform: translateY(-60px); }
  }
  .miss { position: absolute; width: 100%; height: 100%; cursor: crosshair; }
  .overlay {
    position: absolute; inset: 0; background: rgba(0,0,0,.75);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    border-radius: 17px; text-align: center; gap: 12px; padding: 20px; z-index: 5;
  }
  .overlay h2 { font-size: 34px; color: #ffd93d; }
  .overlay p { font-size: 18px; }
  button {
    font-size: 20px; font-weight: bold; padding: 12px 40px;
    border: none; border-radius: 30px; cursor: pointer;
    background: linear-gradient(135deg, #ff6b6b, #ee5253); color: #fff;
    transition: transform .15s;
  }
  button:hover { transform: scale(1.08); }
  .timebar { width: min(90vw, 500px); height: 14px; background: rgba(255,255,255,.15); border-radius: 7px; margin-bottom: 10px; overflow: hidden; }
  #timefill { height: 100%; width: 100%; background: linear-gradient(90deg, #7bed9f, #ffd93d); border-radius: 7px; transition: width .1s linear; }
  .rec { font-size: 14px; opacity: .7; margin: 6px 0; }
</style>
</head>
<body>
  <h1>🐾 Тап-Мастер</h1>
  <div class="timebar"><div id="timefill"></div></div>
  <div class="hud">
    <span>Очки: <span id="score">0</span></span>
    <span id="combo">Комбо ×1</span>
    <span>Время: <span id="time">30</span>с</span>
  </div>
  <div id="playfield">
    <div class="overlay" id="startScreen">
      <h2>Тап-Мастер!</h2>
      <p>Тапай по мишеням, набирай очки.<br>
      🟡 Обычная мишень — +10 очков<br>
      ⭐ Золотая — +50 очков<br>
      💣 Бомба — минус 100 и сброс комбо!<br>
      Промах тоже отнимает 20 очков.</p>
      <button id="startBtn">Играть!</button>
      <div class="rec" id="recStart"></div>
    </div>
    <div class="overlay" id="endScreen" style="display:none">
      <h2>Время вышло!</h2>
      <p id="finalText"></p>
      <button id="againBtn">Ещё раз!</button>
    </div>
  </div>
  <div class="rec" id="recEnd"></div>

<script>
const playfield = document.getElementById('playfield');
const scoreEl = document.getElementById('score');
const comboEl = document.getElementById('combo');
const timeEl = document.getElementById('time');
const timefill = document.getElementById('timefill');
const startScreen = document.getElementById('startScreen');
const endScreen = document.getElementById('endScreen');
const finalText = document.getElementById('finalText');
const recStart = document.getElementById('recStart');
const recEnd = document.getElementById('recEnd');

const GAME_TIME = 30;
const SPAWN_MS = 900;
const TARGET_LIFE = 1600;

let score = 0, combo = 1, timeLeft = GAME_TIME, playing = false;
let spawnTimer = null, gameTimer = null;
let record = +(localStorage.getItem('tapMasterRecord') || 0);
showRecord();

function showRecord() {
  const txt = record ? '🏆 Рекорд: ' + record : 'Рекорда пока нет — стань первым!';
  recStart.textContent = txt;
  recEnd.textContent = txt;
}

function startGame() {
  score = 0; combo = 1; timeLeft = GAME_TIME;
  scoreEl.textContent = 0; comboEl.textContent = 'Комбо ×1';
  startScreen.style.display = 'none';
  endScreen.style.display = 'none';
  playing = true;
  spawn();
  gameTimer = setInterval(tick, 100);
  spawnTimer = setInterval(spawn, SPAWN_MS);
}

function spawn() {
  if (!playing) return;
  const t = document.createElement('div');
  const roll = Math.random();
  if (roll < 0.12) { t.className = 'target bomb'; t.textContent = '💣'; }
  else if (roll < 0.27) { t.className = 'target gold'; t.textContent = '⭐'; }
  else { t.className = 'target'; t.textContent = '🐾'; }

  const w = playfield.clientWidth, h = playfield.clientHeight;
  t.style.left = Math.random() * (w - 80) + 'px';
  t.style.top = Math.random() * (h - 80) + 'px';

  t.addEventListener('pointerdown', e => {
    e.stopPropagation();
    if (!playing) return;
    if (t.classList.contains('bomb')) {
      addFloat(t, '-100', true);
      score = Math.max(0, score - 100);
      combo = 1;
    } else if (t.classList.contains('gold')) {
      addFloat(t, '+50');
      score += 50 * combo;
      combo = Math.min(combo + 1, 8);
    } else {
      addFloat(t, '+' + (10 * combo));
      score += 10 * combo;
      combo = Math.min(combo + 1, 8);
    }
    comboEl.textContent = 'Комбо ×' + combo;
    comboEl.style.transform = 'scale(1.3)';
    setTimeout(() => comboEl.style.transform = 'scale(1)', 120);
    scoreEl.textContent = score;
    t.remove();
  });

  playfield.appendChild(t);
  setTimeout(() => t.remove(), TARGET_LIFE);
}

// промах по полю
playfield.addEventListener('pointerdown', () => {
  if (!playing) return;
  score = Math.max(0, score - 20);
  combo = 1;
  scoreEl.textContent = score;
  comboEl.textContent = 'Комбо ×1';
  const f = document.createElement('div');
  f.className = 'float-score bad';
  f.textContent = '-20';
  f.style.left = (playfield.clientWidth / 2 - 30) + 'px';
  f.style.top = (playfield.clientHeight / 2 - 30) + 'px';
  playfield.appendChild(f);
  setTimeout(() => f.remove(), 800);
});

function addFloat(target, text, bad) {
  const f = document.createElement('div');
  f.className = 'float-score' + (bad ? ' bad' : '');
  f.textContent = text;
  f.style.left = target.style.left;
  f.style.top = target.style.top;
  playfield.appendChild(f);
  setTimeout(() => f.remove(), 800);
}

function tick() {
  timeLeft -= 0.1;
  if (timeLeft <= 0) { timeLeft = 0; endGame(); }
  timeEl.textContent = Math.ceil(timeLeft);
  timefill.style.width = (timeLeft / GAME_TIME * 100) + '%';
}

function endGame() {
  playing = false;
  clearInterval(gameTimer);
  clearInterval(spawnTimer);
  playfield.querySelectorAll('.target').forEach(t => t.remove());
  let msg = 'Ваш результат: <b>' + score + '</b> очков!';
  if (score > record) {
    record = score;
    localStorage.setItem('tapMasterRecord', score);
    msg += '<br>🎉 Новый рекорд!';
    showRecord();
  }
  finalText.innerHTML = msg;
  endScreen.style.display = 'flex';
}

document.getElementById('startBtn').addEventListener('click', startGame);
document.getElementById('againBtn').addEventListener('click', startGame);
</script>
</body>
</html>
