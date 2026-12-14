
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Arpita Mam! 🎂</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Trebuchet MS', sans-serif;
  background: linear-gradient(135deg,#1d1640,#6c277d,#d94d91);
  color: white;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  text-align: center;
}

.screen {
  display: none;
  width: 100%;
  max-width: 700px;
  padding: 25px;
  animation: fade 0.7s ease;
}

.screen.active {
  display: block;
}

@keyframes fade {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  font-size: clamp(30px,7vw,52px);
}

p {
  font-size: 18px;
  line-height: 1.7;
}

button {
  background: #ff6eb4;
  color: white;
  border: none;
  padding: 15px 30px;
  border-radius: 35px;
  font-size: 17px;
  cursor: pointer;
  margin-top: 20px;
  box-shadow: 0 5px 20px #ff6eb477;
  transition: .3s;
}

button:hover {
  transform: scale(1.08);
  background: #ff3e9e;
}

.card {
  background: #ffffff18;
  border: 1px solid #ffffff40;
  border-radius: 25px;
  padding: 30px 20px;
  backdrop-filter: blur(10px);
}

.balloons {
  display: grid;
  grid-template-columns: repeat(5,1fr);
  gap: 20px;
  margin: 35px auto;
  max-width: 480px;
}

.balloon {
  font-size: 55px;
  cursor: pointer;
  animation: float 2s infinite ease-in-out;
  transition: .3s;
  user-select: none;
}

.balloon:nth-child(even) {
  animation-delay: .5s;
}

.balloon:hover {
  transform: scale(1.2);
}

.balloon.popped {
  visibility: hidden;
  animation: pop .3s forwards;
  pointer-events: none;
}

@keyframes float {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-13px); }
}

@keyframes pop {
  to { transform: scale(2); opacity: 0; }
}

.counter {
  font-size: 20px;
  color: #ffe5a5;
  font-weight: bold;
}

#confetti {
  position: fixed;
  inset: 0;
  pointer-events: none;
}

@media(max-width:450px) {
  .balloons { gap: 12px; }
  .balloon { font-size: 42px; }
}
</style>
</head>

<body>

<canvas id="confetti"></canvas>

<!-- STEP 1: INTRO SCREEN -->

<section class="screen active" id="intro">
  <div class="card">

    <h1>🎁 Hey Arpita Mam!</h1>

    <p>
      Someone has planned a little surprise for you... 👀
    </p>

    <h2>But wait... 😏</h2>

    <p>
      You need to complete a very important mission first!
    </p>

    <p>
      ⚠️ Warning: This website contains extreme
      levels of cuteness. Proceed at your own risk! 😂
    </p>

    <button onclick="startSurprise()">
      LET'S UNLOCK THE SURPRISE 💗
    </button>

  </div>
</section>


<!-- STEP 2: BALLOON POPPING GAME -->

<section class="screen" id="game">
  <div class="card">

    <h1>🎈 Balloon Challenge!</h1>

    <p>
      Please pop ALL the balloons to get your
      birthday message! 😂
    </p>

    <div class="balloons" id="balloons"></div>

    <div class="counter" id="counter">
      0 / 15 balloons popped
    </div>

    <p id="hint">
      Come on Mam! Don't be shy... POP THEM! 🤭
    </p>

  </div>
</section>


<!-- STEP 3: FINAL BIRTHDAY WISH -->

<section class="screen" id="birthday">
  <div class="card">

    <h1>🎉 SURPRISE UNLOCKED! 🎉</h1>

    <h1>Happy Birthday, Arpita Mam! ❤️</h1>

    <p>
      May your life be filled with happiness,
      laughter, success, and especially the
      superpower to overlook all my mistakes! 😂🙈
    </p>

    <p>
      Wishing you endless beautiful moments.
      Keep smiling and shining always! 🌸
    </p>

    <h2>Stay Blessed, Mam! 💐❤️</h2>

    <p>
      And please... keep forgiving my mistakes! 😂
    </p>

    <h3>Made with lots of respect and a little mischief! ❤️</h3>

  </div>
</section>


<script>

const total = 15;
let popped = 0;

function showScreen(id) {
  document.querySelectorAll('.screen').forEach(screen => {
    screen.classList.remove('active');
  });

  document.getElementById(id).classList.add('active');
}


// START SURPRISE

function startSurprise() {
  showScreen('game');
  createBalloons();
}


// CREATE BALLOONS

function createBalloons() {

  const container = document.getElementById('balloons');

  container.innerHTML = '';
  popped = 0;

  document.getElementById('counter').textContent =
    `0 / ${total} balloons popped`;

  for(let i = 0; i < total; i++) {

    const balloon = document.createElement('div');

    balloon.className = 'balloon';
    balloon.textContent = '🎈';

    balloon.onclick = function() {

      if(balloon.classList.contains('popped')) return;

      balloon.classList.add('popped');

      popped++;

      document.getElementById('counter').textContent =
        `${popped} / ${total} balloons popped`;

      if(popped === total) {

        document.getElementById('hint').textContent =
          'MISSION COMPLETED! 🎊';

        setTimeout(() => {
          showScreen('birthday');
          launchConfetti();
        }, 1200);

      }
    };

    container.appendChild(balloon);
  }
}


// CONFETTI CELEBRATION

function launchConfetti() {

  const canvas = document.getElementById('confetti');
  const ctx = canvas.getContext('2d');

  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;

  let pieces = [];

  for(let i = 0; i < 150; i++) {

    pieces.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height - canvas.height,
      size: Math.random() * 8 + 4,
      speed: Math.random() * 4 + 2,
      color: ['#ff6eb4','#ffe066','#ffffff','#8cf0ff'][
        Math.floor(Math.random() * 4)
      ]
    });

  }

  let frame = 0;

  function animate() {

    ctx.clearRect(0,0,canvas.width,canvas.height);

    pieces.forEach(p => {

      ctx.fillStyle = p.color;
      ctx.fillRect(p.x,p.y,p.size,p.size);

      p.y += p.speed;
      p.x += Math.sin(frame / 20) * 1.5;

      if(p.y > canvas.height) {
        p.y = -10;
      }

    });

    frame++;

    if(frame < 400) {
      requestAnimationFrame(animate);
    } else {
      ctx.clearRect(0,0,canvas.width,canvas.height);
    }

  }

  animate();
}

</script>

</body>
</html>
