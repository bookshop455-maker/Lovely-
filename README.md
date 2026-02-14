<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<title>Para Você ❤️</title>
<style>
body {
  margin: 0;
  background: linear-gradient(135deg, #8B0000, #B22222);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  overflow: hidden;
  font-family: 'Georgia', serif;
  color: white;
  text-align: center;
}

#gift {
  font-size: 100px;
  cursor: pointer;
  transition: transform 0.3s;
}

#gift:hover {
  transform: scale(1.1);
}

#message {
  display: none;
  max-width: 700px;
  font-size: 20px;
  padding: 20px;
  animation: fadeIn 3s ease forwards;
}

@keyframes fadeIn {
  from {opacity: 0;}
  to {opacity: 1;}
}

.heart {
  position: absolute;
  color: gold;
  font-size: 20px;
  animation: float 5s linear infinite;
}

@keyframes float {
  from {transform: translateY(100vh);}
  to {transform: translateY(-10vh);}
}
</style>
</head>

<body>

<div id="gift">🎁</div>

<div id="message">
<p>
Eu ia fingir que hoje é só mais um dia normal…<br><br>
Mas infelizmente o calendário me lembrou que é 14 de fevereiro.<br><br>
E eu pensei:<br>
“Será que é exagero fazer algo assim pra minha amiga?”<br><br>
Aí eu lembrei…<br><br>
Você nunca foi “só” minha amiga.<br><br>
Você é a pessoa que me faz rir do nada.<br>
A que eu quero contar as coisas primeiro.<br>
A que eu sinto algo a mais…<br>
Mesmo que eu ainda não saiba colocar nome nisso.<br><br>
Então hoje, oficialmente:<br><br>
Feliz Dia dos Namorados…<br>
pra minha namorada entre aspas. 💌<br><br>
Obrigada por existir do jeitinho que você é.<br><br>
Assinado:<br>
Tua Ratinha e marida 😌💘
</p>
</div>

<script>
const gift = document.getElementById("gift");
const message = document.getElementById("message");

gift.addEventListener("click", () => {
  gift.style.display = "none";
  message.style.display = "block";
  createHearts();
  playMusic();
});

function createHearts() {
  for (let i = 0; i < 40; i++) {
    let heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💛";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (Math.random() * 3 + 2) + "s";
    document.body.appendChild(heart);
  }
}

function playMusic() {
  const AudioContext = window.AudioContext || window.webkitAudioContext;
  const ctx = new AudioContext();

  const notes = [261.63, 329.63, 392.00, 523.25, 392.00, 329.63, 261.63];
  let time = ctx.currentTime;

  notes.forEach((freq, i) => {
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = "sine";
    osc.frequency.value = freq;
    osc.connect(gain);
    gain.connect(ctx.destination);
    gain.gain.setValueAtTime(0.2, time);
    osc.start(time);
    osc.stop(time + 0.5);
    time += 0.5;
  });
}
</script>

</body>
</html># Lovely-
Love 
