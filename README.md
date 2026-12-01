[index.html](https://github.com/user-attachments/files/35704381/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Сердце: «Я тебя люблю» на 20 языках</title>
<style>
  html, body {
    margin: 0;
    height: 100%;
    background: radial-gradient(circle at center, #2a0a12 0%, #0d0d0d 70%);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-family: monospace;
    overflow: hidden;
  }
  #heart {
    white-space: pre;
    line-height: 1.0;
    font-size: 16px;
    text-align: center;
    text-shadow: 0 0 6px currentColor, 0 0 14px currentColor;
    animation: beat 0.9s ease-in-out infinite alternate;
    transition: color 0.6s ease;
  }
  @keyframes beat {
    from { transform: scale(1); }
    to   { transform: scale(1.05); }
  }
  #caption {
    margin-top: 18px;
    font-family: sans-serif;
    font-size: 18px;
    color: #ffb3c1;
    letter-spacing: 1px;
    opacity: 0;
    transition: opacity 1s ease;
    text-align: center;
    max-width: 90vw;
    line-height: 1.6;
  }
  #caption.show { opacity: 1; }
  #hint {
    position: fixed;
    bottom: 12px;
    font-family: sans-serif;
    font-size: 13px;
    color: #6b6b6b;
  }
</style>
</head>
<body>
<div id="heart"></div>
<div id="caption"></div>
<div id="hint">нажмите на страницу, чтобы перерисовать сердце заново</div>

<script>
const LOVE_WORDS = [
  "Я тебя люблю",      // Русский
  "I love you",         // Английский
  "Je t'aime",          // Французский
  "Ich liebe dich",     // Немецкий
  "Ti amo",             // Итальянский
  "Te quiero",          // Испанский
  "Ik hou van je",      // Нидерландский
  "Jag älskar dig",     // Шведский
  "Jeg elsker dig",     // Датский
  "Minä rakastan sinua",// Финский
  "Kocham cię",         // Польский
  "Miluji tě",          // Чешский
  "Seni seviyorum",     // Турецкий
  "愛してる",            // Японский
  "사랑해",              // Корейский
  "我爱你",              // Китайский
  "أحبك",               // Арабский
  "אני אוהב אותך",      // Иврит
  "Aku cinta kamu",     // Индонезийский
  "Main tumse pyar karta hoon" // Хинди
];
const COLORS = ["#ff4d6d", "#ff758f", "#ffb3c1", "#ff8fa3", "#e5383b", "#ba1826"];

function heartPoint(t) {
  return {
    x: 16 * Math.pow(Math.sin(t), 3),
    y: 13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t)
  };
}

// Собираем список ВСЕХ точек сердца (контур + внутренность)
function collectHeartCells() {
  const W = 60, H = 28;
  const cells = new Map(); // ключ y*W+x -> {x, y}
  const add = (px, py) => {
    if (px >= 0 && px < W && py >= 0 && py < H) {
      cells.set(py * W + px, { x: px, y: py });
    }
  };
  // контур
  for (let i = 0; i < 400; i++) {
    const t = 2 * Math.PI * i / 400;
    const {x, y} = heartPoint(t);
    add(Math.floor(W/2 + x * 1.6), Math.floor(H/2 - y * 0.9));
  }
  // внутренность
  for (let i = 0; i < 3000; i++) {
    const t = 2 * Math.PI * i / 3000;
    const r = (i % 100) / 100;
    const {x, y} = heartPoint(t);
    add(Math.floor(W/2 + x * 1.6 * r), Math.floor(H/2 - y * 0.9 * r));
  }
  return { W, H, cells: Array.from(cells.values()) };
}

// Распределяем 20 фраз по точкам: каждая фраза занимает свою полосу,
// чтобы все 20 языков были видны сразу.
function assignWordsToCells(cells, W, H) {
  const totalWords = LOVE_WORDS.length;
  const byRow = Array.from({length: H}, () => []);
  cells.forEach(c => byRow[c.y].push(c));
  byRow.forEach(row => row.sort((a, b) => a.x - b.x));

  const ordered = [];
  for (let y = 0; y < H; y++) ordered.push(...byRow[y]);

  const total = ordered.length;
  for (let i = 0; i < total; i++) {
    const word = LOVE_WORDS[Math.floor(i * totalWords / total) % totalWords];
    ordered[i].letter = word[i % word.length];
  }
  return ordered;
}

let currentOrder = [];

function buildGrid(visibleCount) {
  const { W, H, cells } = collectHeartCells();
  const ordered = assignWordsToCells(cells, W, H);
  currentOrder = ordered;

  const grid = Array.from({length: H}, () => Array(W).fill(" "));
  const n = Math.min(visibleCount, ordered.length);
  for (let i = 0; i < n; i++) {
    const c = ordered[i];
    grid[c.y][c.x] = c.letter;
  }
  return { text: grid.map(r => r.join("")).join("\n"), total: ordered.length };
}

const heartEl = document.getElementById("heart");
const captionEl = document.getElementById("caption");
let animationTimer = null;
let wordTimer = null;

function playEntrance() {
  if (animationTimer) clearTimeout(animationTimer);
  if (wordTimer) clearInterval(wordTimer);
  heartEl.style.color = COLORS[Math.floor(Math.random() * COLORS.length)];
  captionEl.classList.remove("show");
  captionEl.textContent = "";
  heartEl.textContent = "";

  const info = buildGrid(0);
  const total = info.total;
  const durationMs = 2200;         // за сколько «прорисовывается» сердце
  const steps = 90;
  const stepMs = durationMs / steps;

  let step = 0;
  function frame() {
    step++;
    const visible = Math.floor(total * step / steps);
    heartEl.textContent = buildGrid(visible).text;
    if (step < steps) {
      animationTimer = setTimeout(frame, stepMs);
    } else {
      let frameIdx = 0;
      wordTimer = setInterval(() => {
        frameIdx++;
        heartEl.style.color = COLORS[frameIdx % COLORS.length];
      }, 900);
      // Подпись: все 20 фраз, каждая с новой строки — чтобы длинные фразы читались
      captionEl.innerHTML = "❤<br>" + LOVE_WORDS.map(w => "· " + w).join("<br>") + "<br>❤";
      captionEl.classList.add("show");
    }
  }
  frame();
}

document.body.addEventListener("click", playEntrance);
playEntrance();
</script>
</body>
</html>
