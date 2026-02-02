<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Will You Be My Valentine? 💝</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <style>
    :root {
      --bg-start: #ffafbd;
      --bg-end: #ffc3a0;
      --btn-bg: #ff6b6b;
      --btn-hover: #ff8787;
      --text-color: #ff4757;
    }

    * {
      box-sizing: border-box;
      font-family: "Poppins", sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: linear-gradient(135deg, var(--bg-start), var(--bg-end));
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      color: var(--text-color);
      text-align: center;
    }

    .container {
      background: rgba(255, 255, 255, 0.9);
      padding: 30px;
      border-radius: 20px;
      width: 90%;
      max-width: 420px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.2);
      z-index: 2;
    }

    h1 {
      margin-bottom: 10px;
    }

    p {
      font-size: 1.1rem;
    }

    .buttons {
      margin-top: 20px;
      display: flex;
      justify-content: center;
      gap: 15px;
      flex-wrap: wrap;
    }

    button {
      padding: 12px 22px;
      border: none;
      border-radius: 30px;
      background: var(--btn-bg);
      color: white;
      font-size: 1rem;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    button:hover {
      background: var(--btn-hover);
      transform: scale(1.05);
    }

    .hidden {
      display: none;
    }

    .meter {
      font-size: 2.2rem;
      font-weight: bold;
      margin: 15px 0;
    }

    .floating {
      position: absolute;
      font-size: 24px;
      animation: float 15s linear infinite;
      opacity: 0.85;
    }

    @keyframes float {
      from {
        transform: translateY(100vh) translateX(0);
      }
      to {
        transform: translateY(-10vh) translateX(50px);
      }
    }

    .music-btn {
      margin-top: 15px;
      background: #ffa502;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

<div class="container">
  <h1 id="title">Hi Juri🍠 💖</h1>
  <p id="question">Do you like me?</p>

  <div class="meter hidden" id="meter">100%</div>
  <p class="hidden" id="loveText"></p>

  <div class="buttons" id="buttons">
    <button id="yesBtn">Yes</button>
    <button id="noBtn">No</button>
  </div>

  <button class="music-btn" id="musicBtn">🎵 Play Music</button>
</div>

<audio id="music" loop>
  <source src="YOUR_CLOUDINARY_URL_HERE" type="audio/mpeg">
</audio>

<script>
  const config = {
    secretAnswer: "I don't like you, I love you! ❤️",
    loveMessages: {
      extreme: "WOOOOW Ganon Mo Ako Kamahal?!🥰",
      high: "Ganon kataad ah!",
      normal: "And beyond! 🥰"
    }
  };

  function vibrate(pattern = [60]) {
    if (navigator.vibrate) {
      navigator.vibrate(pattern);
    }
  }

  const question = document.getElementById("question");
  const yesBtn = document.getElementById("yesBtn");
  const noBtn = document.getElementById("noBtn");
  const meter = document.getElementById("meter");
  const loveText = document.getElementById("loveText");
  const buttons = document.getElementById("buttons");
  const title = document.getElementById("title");
  const music = document.getElementById("music");
  const musicBtn = document.getElementById("musicBtn");

  let step = 1;
  let percent = 100;

  yesBtn.onclick = () => {
    vibrate([60]);

    if (step === 1) {
      question.textContent = "How much do you love me?";
      meter.classList.remove("hidden");
      noBtn.classList.add("hidden");
      step++;
    } else if (step === 2) {
      question.textContent = "Will you be my Valentine...?";
      meter.classList.add("hidden");
      loveText.classList.add("hidden");
      noBtn.classList.remove("hidden");
      yesBtn.textContent = "Yes!";
      step++;
    } else {
      vibrate([120, 60, 200]);
      title.textContent = "Ako na pinaka swerteng BF🥰🍠";
      question.textContent = "now sending virtual hugs 🤗💖";
      buttons.classList.add("hidden");
      musicBtn.classList.add("hidden");
      explodeHearts();
    }
  };

  noBtn.onclick = () => {
    vibrate([80, 40, 80]);

    if (step === 1) {
      question.textContent = config.secretAnswer;
      noBtn.classList.add("hidden");
    } else {
      noBtn.style.position = "absolute";
      noBtn.style.left = Math.random() * 80 + "%";
      noBtn.style.top = Math.random() * 80 + "%";
    }
  };

  setInterval(() => {
    if (step === 2) {
      percent += Math.floor(Math.random() * 200);
      meter.textContent = percent + "%";
      loveText.classList.remove("hidden");

      vibrate(30);

      if (percent > 5000) {
        vibrate([200, 100, 200, 100, 300]);
        loveText.textContent = config.loveMessages.extreme;
      } else if (percent > 1000) {
        loveText.textContent = config.loveMessages.high;
      } else {
        loveText.textContent = config.loveMessages.normal;
      }
    }
  }, 400);

  function explodeHearts() {
    for (let i = 0; i < 40; i++) {
      const heart = document.createElement("div");
      heart.textContent = "💖";
      heart.style.position = "absolute";
      heart.style.left = Math.random() * 100 + "%";
      heart.style.top = Math.random() * 100 + "%";
      heart.style.fontSize = "30px";
      heart.style.animation = "float 5s linear";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 5000);
    }
  }

  musicBtn.onclick = () => {
    vibrate([60]);
    if (music.paused) {
      music.volume = 0.5;
      music.play();
      musicBtn.textContent = "🔇 Stop Music";
    } else {
      music.pause();
      musicBtn.textContent = "🎵 Play Music";
    }
  };

  const emojis = ["❤️","💖","💝","💗","💓","🧸","🐻"];
  setInterval(() => {
    const e = document.createElement("div");
    e.className = "floating";
    e.textContent = emojis[Math.floor(Math.random() * emojis.length)];
    e.style.left = Math.random() * 100 + "%";
    e.style.animationDuration = (10 + Math.random() * 10) + "s";
    document.body.appendChild(e);
    setTimeout(() => e.remove(), 20000);
  }, 700);
</script>

</body>
</html>
