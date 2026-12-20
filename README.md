
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Care Corner ♡</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Trebuchet MS', sans-serif;
  background: linear-gradient(150deg, #fff0f5, #ffe1ec, #fff5f8);
  color: #75465a;
  min-height: 100vh;
  overflow-x: hidden;
}

header {
  text-align: center;
  padding: 45px 18px 25px;
}

.tag {
  display: inline-block;
  background: white;
  padding: 8px 17px;
  border-radius: 30px;
  color: #df83a4;
  font-size: 12px;
  letter-spacing: 2px;
}

h1 {
  font-size: 37px;
  color: #d76f96;
  margin: 20px 0 10px;
}

.subtitle {
  color: #a87589;
  font-size: 14px;
  line-height: 1.7;
}

.container {
  width: 90%;
  max-width: 500px;
  margin: auto;
}

.card {
  background: rgba(255,255,255,0.85);
  border: 1px solid #ffe0eb;
  border-radius: 23px;
  padding: 25px 20px;
  margin: 18px 0;
  text-align: center;
  box-shadow: 0 8px 25px rgba(211,116,153,0.09);
}

.card h2 {
  color: #d87599;
  font-size: 21px;
  margin-bottom: 13px;
}

.card p {
  font-size: 14px;
  line-height: 1.8;
  color: #986b7d;
}

button {
  border: none;
  border-radius: 30px;
  padding: 13px 22px;
  background: #e990ae;
  color: white;
  font-size: 14px;
  font-weight: bold;
  margin-top: 17px;
  cursor: pointer;
  transition: 0.2s;
}

button:active {
  transform: scale(0.95);
}

button:hover {
  background: #d87599;
}

#message {
  margin-top: 18px;
  color: #d16e96;
  font-weight: bold;
  min-height: 45px;
}

.hug {
  font-size: 65px;
  margin: 10px;
  display: inline-block;
}

.hug.active {
  animation: hug 0.7s ease;
}

@keyframes hug {
  50% { transform: scale(1.35) rotate(-10deg); }
}

.reminder {
  text-align: left;
  margin: 12px 0;
  background: #fff3f7;
  padding: 13px;
  border-radius: 13px;
  font-size: 14px;
  color: #986b7d;
}

.reminder input {
  accent-color: #dc81a2;
  margin-right: 9px;
}

#surprise {
  display: none;
  background: #fff0f5;
  border-radius: 15px;
  padding: 18px;
  margin-top: 18px;
  line-height: 1.8;
  color: #d16e96;
  animation: appear 0.5s ease;
}

@keyframes appear {
  from {opacity: 0; transform: translateY(10px);}
  to {opacity: 1; transform: translateY(0);}
}

footer {
  text-align: center;
  padding: 35px 15px;
  color: #c18a9f;
  font-size: 13px;
}

.heart {
  position: fixed;
  bottom: -30px;
  color: #ed9db8;
  pointer-events: none;
  animation: float 6s linear forwards;
  z-index: -1;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}
</style>
</head>

<body>

<header>
  <div class="tag">A LITTLE PLACE MADE WITH LOVE ♡</div>
  <h1>Hey, Ananya! 🎀</h1>
  <p class="subtitle">
    Welcome to your little comfort corner.<br>
    A small reminder that you're loved, always.
  </p>
</header>

<div class="container">

  <section class="card">
    <h2>💌 A little message for you</h2>
    <p>
      My favourite girl,<br>
      I know today might be a little difficult.
      I wish I could be beside you, make you smile
      and take care of you.
      <br><br>
      Until that day comes, let this little website
      remind you how special you are to me.
      <br><br>
      Take your time, rest and be gentle with yourself.
      You deserve all the love in the world. ♡
    </p>
  </section>

  <section class="card">
    <h2>🫂 Sending you a hug!</h2>
    <div class="hug" id="hug">🧸</div>
    <p>Distance can't stop me from sending you a hug!</p>
    <button onclick="sendHug()">Tap for a virtual hug</button>
    <div id="hugText"></div>
  </section>

  <section class="card">
    <h2>🎁 A little surprise</h2>
    <p>There's something waiting for you...</p>
    <button onclick="showSurprise()">Open your surprise ♡</button>
    <div id="surprise">
      You're my favourite notification,<br>
      my favourite person to talk to,<br>
      and my favourite part of every day.
      <br><br>
      I LOVE YOU, ANANYA! 💗
      <br>— Your Rupesh
    </div>
  </section>

  <section class="card">
    <h2>🌷 A little self-care checklist</h2>
    <p>Just a few gentle reminders for today.</p>

    <div class="reminder">
      <label><input type="checkbox"> Drink some water 💧</label>
    </div>

    <div class="reminder">
      <label><input type="checkbox"> Get enough rest 💤</label>
    </div>

    <div class="reminder">
      <label><input type="checkbox"> Try a warm compress if you're cramping 🌸</label>
    </div>

    <div class="reminder">
      <label><input type="checkbox"> Eat something nourishing 🍓</label>
    </div>

    <div class="reminder">
      <label><input type="checkbox"> Do something that makes you happy 🎀</label>
    </div>

    <p style="margin-top:15px;font-size:12px;">
      No pressure to do everything. Take care at your own pace. ♡
    </p>
  </section>

  <section class="card">
    <h2>🌙 One last thing...</h2>
    <p>
      Even on your hardest days, remember that
      you don't have to pretend to be okay.
      You can always talk to me.
      <br><br>
      I'm always cheering for you. ♡
    </p>
    <p style="margin-top:18px;color:#d87599;">
      Made with love, just for Ananya.
    </p>
  </section>

</div>

<footer>
  Made with ♡ by Rupesh<br>
  Miles apart, but always connected. 🌷
</footer>

<script>
function sendHug() {
  const hug = document.getElementById("hug");
  hug.classList.remove("active");
  void hug.offsetWidth;
  hug.classList.add("active");

  document.getElementById("hugText").innerHTML =
    "A BIG WARM HUG FOR YOU, ANANYA! 🫂💗";
}

function showSurprise() {
  const box = document.getElementById("surprise");
  box.style.display =
    box.style.display === "block" ? "none" : "block";
}

function createHeart() {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = Math.random() > 0.5 ? "♡" : "♥";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = (15 + Math.random() * 20) + "px";
  document.body.appendChild(heart);

  setTimeout(() => heart.remove(), 6000);
}

setInterval(createHeart, 900);
</script>

</body>
</html>
