    
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday Tyrese 💚</title>

<style>
body {
    margin: 0;
    font-family: 'Comic Sans MS', cursive;
    background: linear-gradient(135deg, #021f02, #00ff88);
    overflow: hidden;
    text-align: center;
    color: white;
}

h1 {
    margin-top: 20px;
    font-size: 2.5em;
    text-shadow: 0 0 15px #00ff88;
}

img {
    width: 300px;
    transition: 0.5s;
}

button {
    margin: 10px;
    padding: 15px 25px;
    font-size: 1.1em;
    border: none;
    border-radius: 20px;
    cursor: pointer;
}

#eatBtn { background: #145214; color: white; }
#chaosBtn { background: red; color: white; }

.eating { transform: scale(1.1) rotate(10deg); }

#donkey {
    position: absolute;
    width: 150px;
    display: none;
}

.popup {
    position: absolute;
    background: black;
    color: #00ff88;
    padding: 10px 20px;
    border-radius: 10px;
    font-size: 1.2em;
    animation: fade 3s forwards;
}

@keyframes fade {
    0% { opacity: 1; transform: scale(1); }
    100% { opacity: 0; transform: scale(1.5); }
}

.confetti {
    position: absolute;
    width: 8px;
    height: 8px;
    animation: fall 3s linear forwards;
}

@keyframes fall {
    to {
        transform: translateY(600px) rotate(720deg);
        opacity: 0;
    }
}
</style>
</head>

<body>

<h1 id="title">💚 Happy Birthday Tyrese 💚</h1>

<img id="shrek" src="https://i.imgur.com/6RLJYyM.png">

<br>

<button id="eatBtn" onclick="eatCake()">🍰 Eat Cake</button>
<button id="chaosBtn" onclick="startChaos()">🚫 DON'T PRESS THIS</button>

<img id="donkey" src="https://i.imgur.com/Z6XKX5p.png">

<!-- audio -->
<audio id="music" loop>
  <source src="https://www.myinstants.com/media/sounds/all-star.mp3">
</audio>

<audio id="shrekVoice"></audio>
<audio id="donkeyScream"></audio>

<script>

// start music on first click (fix mobile autoplay)
document.body.addEventListener("click", () => {
    document.getElementById("music").play();
}, { once: true });

function eatCake() {
    const shrek = document.getElementById("shrek");
    shrek.classList.add("eating");

    setTimeout(() => {
        shrek.src = "https://i.imgur.com/4AiXzf8.png";
        document.getElementById("title").innerText = "Shrek ate EVERYTHING 😭💚";
    }, 800);

    playShrekVoice();
}

// 🎤 SHREK VOICE LINES
const shrekSounds = [
    "https://www.myinstants.com/media/sounds/shrek1.mp3",
    "https://www.myinstants.com/media/sounds/get-out-of-my-swamp.mp3",
    "https://www.myinstants.com/media/sounds/what-are-you-doing-in-my-swamp.mp3"
];

function playShrekVoice() {
    const audio = document.getElementById("shrekVoice");
    audio.src = shrekSounds[Math.floor(Math.random()*shrekSounds.length)];
    audio.play();
}

// 🐴 DONKEY SCREAMS
const donkeySounds = [
    "https://www.myinstants.com/media/sounds/donkey1.mp3",
    "https://www.myinstants.com/media/sounds/donkey-scream.mp3"
];

function playDonkey() {
    const audio = document.getElementById("donkeyScream");
    audio.src = donkeySounds[Math.floor(Math.random()*donkeySounds.length)];
    audio.play();
}

// 💬 MEME POPUPS
const memes = [
    "GET OUT OF MY SWAMP",
    "SOMEBODY ONCE TOLD ME",
    "WHAT ARE YOU DOING IN MY SWAMP",
    "OGRE ENERGY ACTIVATED",
    "THIS IS MY SWAMP NOW"
];

function spawnPopup() {
    let p = document.createElement("div");
    p.classList.add("popup");
    p.innerText = memes[Math.floor(Math.random()*memes.length)];
    p.style.left = Math.random()*window.innerWidth + "px";
    p.style.top = Math.random()*window.innerHeight + "px";
    document.body.appendChild(p);

    setTimeout(() => p.remove(), 3000);
}

// CHAOS MODE
function startChaos() {
    document.getElementById("title").innerText = "YOU SHOULD NOT HAVE PRESSED THAT 😭";

    const donkey = document.getElementById("donkey");
    donkey.style.display = "block";

    // donkey movement + scream
    setInterval(() => {
        donkey.style.left = Math.random()*window.innerWidth + "px";
        donkey.style.top = Math.random()*window.innerHeight + "px";
        playDonkey();
    }, 1000);

    // meme popups spam
    setInterval(spawnPopup, 800);

    // confetti spam
    setInterval(() => {
        for (let i=0;i<20;i++) {
            let c = document.createElement("div");
            c.classList.add("confetti");
            c.style.left = Math.random()*window.innerWidth + "px";
            c.style.background = `hsl(${Math.random()*360},100%,50%)`;
            document.body.appendChild(c);
            setTimeout(()=>c.remove(),3000);
        }
    }, 500);

    // random shrek voice
    setInterval(playShrekVoice, 2000);

    // screen shake
    setInterval(() => {
        document.body.style.transform =
          `translate(${Math.random()*10-5}px, ${Math.random()*10-5}px)`;
    }, 100);
}

</script>

</body>
</html>/upload/main/
