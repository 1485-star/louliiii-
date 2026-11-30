
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Lyan 🤍</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Georgia, serif;
  color: white;
  background: linear-gradient(135deg, #190e20, #401c37, #211128);
  min-height: 100vh;
  text-align: center;
}

.page {
  display: none;
  min-height: 100vh;
  padding: 30px 20px;
  align-items: center;
  justify-content: center;
  flex-direction: column;
}

.page.active {
  display: flex;
}

h1 {
  font-size: clamp(2rem, 6vw, 4rem);
  color: #ffd6e7;
  margin-bottom: 15px;
}

h2 {
  color: #ffd6e7;
}

p {
  line-height: 1.8;
}

button {
  border: none;
  padding: 14px 25px;
  margin: 10px;
  border-radius: 30px;
  font-size: 17px;
  background: #f5b9d3;
  color: #32152c;
  cursor: pointer;
  transition: 0.25s;
}

button:hover {
  transform: scale(1.06);
  background: #ffe0ed;
}

.card {
  width: min(900px, 95%);
  padding: 30px;
  border-radius: 25px;
  background: rgba(255,255,255,0.09);
  backdrop-filter: blur(10px);
  box-shadow: 0 0 35px rgba(255,160,200,0.15);
}

input {
  padding: 14px;
  border-radius: 20px;
  border: none;
  text-align: center;
  font-size: 18px;
  width: min(300px, 90%);
  margin: 10px;
}

#cake {
  font-size: 100px;
  background: transparent;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  50% { transform: scale(1.1); }
}

#slideshow {
  width: 100%;
  height: min(60vh, 500px);
  background: #140b19;
  border-radius: 20px;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 20px 0;
}

#slideshow img,
#slideshow video {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

#caption {
  color: #ffe1ef;
  font-size: 18px;
}

#countdown {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 12px;
  margin: 20px 0;
}

.time-box {
  background: rgba(255,255,255,0.1);
  padding: 20px;
  border-radius: 15px;
  min-width: 100px;
}

.time-box strong {
  display: block;
  font-size: 30px;
  color: #ffd1e5;
}

.time-box span {
  font-size: 14px;
}

#message {
  white-space: pre-line;
  text-align: left;
  max-height: 50vh;
  overflow-y: auto;
  padding: 20px;
  line-height: 2;
  font-size: 17px;
}

#popup {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(10,0,15,0.9);
  z-index: 100;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

#popup.show {
  display: flex;
}

.popup-card {
  background: linear-gradient(135deg, #6b2454, #35132f);
  padding: 35px;
  border-radius: 30px;
  animation: pop 0.5s ease;
}

@keyframes pop {
  from { transform: scale(0.2); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

.small {
  color: #eec9dd;
  font-size: 14px;
}

.error {
  color: #ffb5c7;
}

</style>
</head>

<body>

<!-- PAGE 1: CAKE -->
<section class="page active" id="page1">
  <div class="card">
    <h1>Happy Birthday Lyan 🤍</h1>
    <p>Something special is waiting for you...</p>
    <button id="cake" onclick="goToPage(2)">🎂</button>
    <p>Press on the cake</p>
  </div>
</section>

<!-- PAGE 2: PASSWORD -->
<section class="page" id="page2">
  <div class="card">
    <h1>A little secret 🤍</h1>
    <p>Enter the password to unlock your surprise</p>

    <input type="password" id="password"
      placeholder="Enter password">

    <br>
    <button onclick="checkPassword()">Unlock ♡</button>
    <p class="error" id="error"></p>
  </div>
</section>

<!-- PAGE 3: MUSIC -->
<section class="page" id="page3">
  <div class="card">
    <h1>Before we begin 🎶</h1>
    <p>Press play and enjoy your surprise</p>

    <button onclick="playMusic()">▶ Play the song</button>
    <button onclick="stopMusic()">■ Stop</button>

    <br><br>
    <button onclick="goToPage(4)">Continue ♡</button>
  </div>
</section>

<!-- PAGE 4: MEMORIES SLIDESHOW + COUNTDOWN -->
<section class="page" id="page4">
  <div class="card">
    <h1>Our memories 🤍</h1>
    <p>Every little memory is special</p>

    <div id="slideshow"></div>

    <p id="caption"></p>

    <div>
      <button onclick="previousSlide()">❮ Previous</button>
      <button onclick="nextSlide()">Next ❯</button>
    </div>

    <h2>Time since January 5, 2026</h2>

    <div id="countdown">
      <div class="time-box">
        <strong id="days">0</strong>
        <span>Days</span>
      </div>

      <div class="time-box">
        <strong id="hours">0</strong>
        <span>Hours</span>
      </div>

      <div class="time-box">
        <strong id="minutes">0</strong>
        <span>Minutes</span>
      </div>

      <div class="time-box">
        <strong id="seconds">0</strong>
        <span>Seconds</span>
      </div>
    </div>

    <button onclick="goToPage(5)">Read your message 💌</button>
  </div>
</section>

<!-- PAGE 5: MESSAGE -->
<section class="page" id="page5">
  <div class="card">
    <h1>For my Louliiiii 💌</h1>

    <div id="message">
Happy 15th birthday to my beautiful girl, my love, my favorite person, and the sweetest soul ever. ❤️ I honestly don’t even know where to start because there are so many things I want to tell you and so many feelings I wish I could put into words. Today is your special day, and I just want to remind you how incredibly important you are to me and how lucky I feel to have you in my life. You deserve the happiest birthday ever, filled with love, laughter, beautiful memories, and everything that makes your heart happy. I hope today makes you feel as special as you truly are, because you deserve to feel loved and appreciated not just today, but every single day of your life.

I honestly can’t explain how much you mean to me. You have become such an important part of my life, and I don’t think you realize how much happiness you bring me. Even the smallest things you do can make my entire day better. A simple message from you, a random conversation, your laugh, or even just knowing that you’re there can make me feel so much happier. I love how you can make me smile without even trying, and how talking to you can make everything feel a little easier. You have this special way of making ordinary moments feel so meaningful, and I appreciate every single moment I get to spend with you.

I love everything about the way you are, your personality, your smile, your laugh, your kindness, your little habits, and all the things that make you uniquely you. I love the way you make me laugh, the way we talk about random things for hours, and the way we can turn the most boring moments into something fun. I love all our memories, all our conversations, all the jokes that probably wouldn’t make sense to anyone else, and all the little moments that mean so much to me. These things might seem simple, but they are some of the things I treasure the most, and I hope we continue making so many more memories together.

On your 15th birthday, I wish you nothing but happiness, success, peace, love, and endless beautiful moments. I hope this year brings you everything you have been wishing for and even more than you could ever imagine. I hope you achieve all your dreams, reach all your goals, and never stop believing in yourself. I hope you always have reasons to smile, people who genuinely care about you, and moments that remind you how beautiful life can be. Whenever things get difficult, I hope you remember how strong, amazing, and capable you are. Never let a bad day make you forget how wonderful you are, and never let anyone make you feel like you are not enough, because you are more than enough exactly as you are.

I want you to know that you never have to pretend to be someone else around me. You can always be yourself, whether you’re happy, sad, excited, annoyed, tired, or just feeling weird for no reason. I love seeing every side of you, and I hope you always feel comfortable being completely yourself. You don’t have to hide your feelings, your thoughts, or the things that make you different. You deserve to be understood, listened to, respected, and appreciated. I hope you never forget that your feelings matter, your dreams matter, and you matter so much more than you sometimes realize.

I am genuinely so grateful for every moment we have shared together. If I could go back and relive some of our memories, I honestly would, because every little moment with you has a special place in my heart. I love remembering the times we laughed so much that we couldn’t stop, the random conversations, the sweet moments, and even the little disagreements that we eventually got through. Every memory means something to me because it involves you, and I hope that when we look back at this time in our lives, we’ll have so many beautiful memories to smile about. I hope we keep growing, learning, laughing, and making memories together for a long, long time.

You deserve a love that makes you feel safe, happy, appreciated, and understood. You deserve people who notice the little things about you, who care about how you feel, who celebrate your happiness, and who remind you of your worth when you forget it yourself. I hope I can always be someone who brings happiness into your life, someone who makes you smile when you need it, someone you can talk to without feeling judged, and someone who reminds you that you are never alone in whatever you’re going through. I may not always know the perfect words to say, but I will always try my best to make you feel cared for and appreciated.

I hope your 15th year is one of the most beautiful years of your life so far. I hope you experience things that make you genuinely happy, meet people who bring good energy into your life, discover new things about yourself, and create memories that you will never forget. I hope you laugh until your stomach hurts, take pictures of moments you never want to forget, have the best days with the people you love, and find happiness in even the smallest things. I hope every month brings you something to look forward to, and I hope you never lose the excitement of dreaming about your future and all the amazing things you can become.

And most importantly, I hope you always know how much I love and appreciate you. I know I might not always say everything perfectly, and sometimes I might not be able to explain how I feel, but I hope my actions and the way I treat you show you how much you mean to me. You are such a special person in my life, and I never want you to think that you are ordinary or that you don’t make a difference, because you do. You have made so many of my days happier, and I am thankful for you in ways I can’t even explain. I hope you always feel loved, not just through words, but through the little things that matter.

Happy 15th birthday, my love. I hope today is filled with your favorite things, your favorite people, your biggest smiles, and the kind of happiness that stays with you long after the day is over. I hope all your wishes come true, and I hope this new chapter of your life brings you so much love, success, happiness, and beautiful surprises. Thank you for being you, for being such an amazing person, and for bringing so much happiness into my life. I love you more than words can explain, and I hope you have the most amazing birthday ever. You deserve the world, and I hope life gives you so many beautiful reasons to smile. Happy birthday, my beautiful girl. I love you endlessly. ❤️<!--
PASTE YOUR FULL LONG BIRTHDAY MESSAGE HERE.
You can paste it between these comments.
-->
    </div>

    <button onclick="playMusic()">▶ Play</button>
    <button onclick="stopMusic()">■ Stop</button>

    <br>

    <button onclick="showBirthdayPopup()">
      Press for your final surprise 🎁
    </button>
  </div>
</section>

<!-- FINAL POPUP -->
<div id="popup">
  <div class="popup-card">
    <h1>🎉 HAPPY BIRTHDAY 🎉</h1>
    <h1>MY LOULIIIIII 🤍</h1>
    <p>You deserve all the happiness in the world</p>
    <p>Love youuuuu 🤍</p>
    <button onclick="closePopup()">Close ♡</button>
  </div>
</div>

<!-- MUSIC -->
<audio id="music" src="music/birthday-song.mpeg" loop></audio>

<script>

// ==============================
// PASSWORD
// ==============================

const correctPassword = "30112011";

function checkPassword() {
  const entered = document.getElementById("password").value;

  if (entered === correctPassword) {
    document.getElementById("error").textContent = "";
    goToPage(3);
  } else {
    document.getElementById("error").textContent =
      "Wrong password, try again 🤍";
  }
}

// ==============================
// PAGE NAVIGATION
// ==============================

function goToPage(number) {
  document.querySelectorAll(".page").forEach(page => {
    page.classList.remove("active");
  });

  document.getElementById("page" + number).classList.add("active");

  if (number === 4) {
    startSlideshow();
  }
}

// ==============================
// MUSIC
// ==============================

const music = document.getElementById("music");

function playMusic() {
  music.play().catch(() => {
    alert("Please press play again to start the song");
  });
}

function stopMusic() {
  music.pause();
}

// ==============================
// SLIDESHOW
// Add as many pictures and videos as you like
// type: "image" or "video"
// ==============================

const memories = [
  {
    type: "image",
    src: "memories/photo1.jpeg",
    caption: "One of my favorite memories 🤍"
  },
  {
    type: "image",
    src: "memories/photo2.jpeg",
    caption: "A beautiful memory"
  },
  {
    type: "video",
    src: "memories/video1.mp4",
    caption: "A moment I will always remember"
  },
  {
    type: "image",
    src: "memories/photo3.jpeg",
    caption: "My favorite girl ♡"
  },
  {
    type: "video",
    src: "memories/video2.mp4",
    caption: "Another little memory"
  },
 {
    type: "image",
    src: "memories/photo4.jpeg",
    caption: "My favorite girl ♡"
  }, {
    type: "image",
    src: "memories/photo5.jpeg",
    caption: "My favorite girl ♡"
  },
 {
    type: "image",
    src: "memories/photo6.jpeg",
    caption: "My favorite girl ♡"
  }, {
    type: "image",
    src: "memories/photo7.jpeg",
    caption: "My favorite girl ♡"
  },
{
    type: "video",
    src: "memories/video3.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video4.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video5.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video6.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video7.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video8.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video9.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video10.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video11.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video12.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video13.mp4",
    caption: "Another little memory"
  },
{
    type: "video",
    src: "memories/video14.mp4",
    caption: "Another little memory"
  }
];

let currentSlide = 0;
let slideTimer = null;

function displaySlide() {
  const container = document.getElementById("slideshow");
  const caption = document.getElementById("caption");

  const item = memories[currentSlide];

  container.innerHTML = "";

  caption.textContent = item.caption || "";

  if (item.type === "video") {
    const video = document.createElement("video");

    video.src = item.src;
    video.controls = true;
    video.autoplay = true;
    video.playsInline = true;

    video.onended = () => nextSlide();

    container.appendChild(video);

    // Automatically move on if video cannot play
    video.onerror = () => {
      setTimeout(nextSlide, 3000);
    };

  } else {
    const image = document.createElement("img");

    image.src = item.src;
    image.alt = item.caption || "Memory";

    image.onerror = () => {
      caption.textContent =
        "Please check that this picture exists: " + item.src;
    };

    container.appendChild(image);

    // Photos automatically change after 5 seconds
    slideTimer = setTimeout(nextSlide, 5000);
  }
}

function startSlideshow() {
  clearTimeout(slideTimer);
  displaySlide();
}

function nextSlide() {
  clearTimeout(slideTimer);

  currentSlide = (currentSlide + 1) % memories.length;

  displaySlide();
}

function previousSlide() {
  clearTimeout(slideTimer);

  currentSlide =
    (currentSlide - 1 + memories.length) % memories.length;

  displaySlide();
}

// ==============================
// COUNT UP FROM JANUARY 5, 2026
// ==============================

function updateCountdown() {
  const startDate = new Date("2026-01-05T00:00:00");
  const now = new Date();

  let difference = Math.max(0, now - startDate);

  const days = Math.floor(difference / (1000 * 60 * 60 * 24));
  difference %= 1000 * 60 * 60 * 24;

  const hours = Math.floor(difference / (1000 * 60 * 60));
  difference %= 1000 * 60 * 60;

  const minutes = Math.floor(difference / (1000 * 60));
  difference %= 1000 * 60;

  const seconds = Math.floor(difference / 1000);

  document.getElementById("days").textContent = days;
  document.getElementById("hours").textContent = hours;
  document.getElementById("minutes").textContent = minutes;
  document.getElementById("seconds").textContent = seconds;
}

updateCountdown();
setInterval(updateCountdown, 1000);

// ==============================
// FINAL BIRTHDAY POPUP
// ==============================

function showBirthdayPopup() {
  document.getElementById("popup").classList.add("show");
}

function closePopup() {
  document.getElementById("popup").classList.remove("show");
}

</script>

</body>
</html>
