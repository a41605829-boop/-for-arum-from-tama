# -for-arum-from-tama
hi
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Arum 💜</title>

<style>
body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: radial-gradient(circle at top, #2a003f, #120018 60%, #000000);
    overflow: hidden;
    font-family: Arial, sans-serif;
    color: white;
}

/* INTRO CINEMATIC */
#intro {
    position: absolute;
    width: 100%;
    height: 100%;
    background: black;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 32px;
    letter-spacing: 3px;
    animation: fadeOut 4s ease forwards;
}

@keyframes fadeOut {
    0% { opacity: 1; }
    70% { opacity: 1; }
    100% { opacity: 0; visibility: hidden; }
}

#mainContent {
    opacity: 0;
    animation: fadeIn 3s ease 4s forwards;
}

@keyframes fadeIn {
    to { opacity: 1; }
}

/* BUTTON */
a {
    text-decoration: none;
    font-size: 26px;
    background: rgba(255,255,255,0.08);
    padding: 15px 40px;
    border-radius: 40px;
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255,255,255,0.2);
    color: #d966ff;
    font-weight: bold;
    box-shadow: 0 0 30px rgba(217,102,255,0.9);
    transition: 0.3s;
    z-index: 10;
}

a:hover {
    transform: scale(1.1);
    box-shadow: 0 0 60px rgba(217,102,255,1);
}

/* FLOATING TEXT */
.floating {
    position: absolute;
    font-size: 20px;
    font-weight: bold;
    animation: floatUp 3s linear forwards;
    pointer-events: none;
}

@keyframes floatUp {
    0% { opacity: 1; transform: translateY(0) scale(1); }
    100% { opacity: 0; transform: translateY(-200px) scale(1.5); }
}

/* HEARTS */
.heart {
    position: absolute;
    top: -10px;
    font-size: 20px;
    animation: fall linear forwards;
    opacity: 0.9;
}

@keyframes fall {
    to {
        transform: translateY(100vh);
        opacity: 0;
    }
}

/* ULTRA GLOW PARTICLES */
.particle {
    position: absolute;
    border-radius: 50%;
    pointer-events: none;
    background: radial-gradient(circle,
        rgba(220,150,255,1) 0%,
        rgba(180,80,255,0.9) 40%,
        rgba(120,0,255,0) 80%);
    box-shadow:
        0 0 20px rgba(200,120,255,1),
        0 0 40px rgba(180,80,255,0.9),
        0 0 70px rgba(150,50,255,0.8);
    animation: floatParticle linear infinite, pulse 3s ease-in-out infinite;
}

@keyframes floatParticle {
    from {
        transform: translateY(0px) translateX(0px);
        opacity: 0.9;
    }
    to {
        transform: translateY(-110vh) translateX(80px);
        opacity: 0;
    }
}

@keyframes pulse {
    0%,100% { filter: brightness(1); }
    50% { filter: brightness(2); }
}
</style>
</head>

<body>

<div id="intro">
    For Arum 💜
</div>

<div id="mainContent">
    <a href="#" onclick="showLove(); playMusic(); return false;">tekan ini ♥️</a>
</div>

<audio id="bgMusic" loop>
    <source src="pink.mp3" type="audio/mpeg">
</audio>

<script>

/* MUSIC */
function playMusic(){
    document.getElementById("bgMusic").play();
}

/* FLOATING LOVE TEXT */
function showLove() {
    for (let i = 0; i < 16; i++) {
        let love = document.createElement("div");
        love.className = "floating";
        love.innerText = "i love you arummm♥️💖💓💫🫶";
        
        love.style.left = Math.random() * window.innerWidth + "px";
        love.style.top = Math.random() * window.innerHeight + "px";
        love.style.color = `hsl(${Math.random()*360}, 100%, 70%)`;

        document.body.appendChild(love);

        setTimeout(() => {
            love.remove();
        }, 3000);
    }
}

/* FALLING HEARTS */
function createHeart() {
    let heart = document.createElement("div");
    heart.className = "heart";
    heart.innerText = "💜";

    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.fontSize = (Math.random() * 25 + 15) + "px";
    heart.style.animationDuration = (Math.random() * 3 + 2) + "s";

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 5000);
}

setInterval(createHeart, 350);

/* ULTRA PARTICLE SYSTEM (lebih banyak & lebih glowing) */
function createParticle() {
    let particle = document.createElement("div");
    particle.className = "particle";

    let size = Math.random() * 30 + 15;
    particle.style.width = size + "px";
    particle.style.height = size + "px";

    particle.style.left = Math.random() * window.innerWidth + "px";
    particle.style.bottom = "-40px";

    particle.style.animationDuration = (Math.random() * 15 + 12) + "s";

    document.body.appendChild(particle);

    setTimeout(() => {
        particle.remove();
    }, 25000);
}

/* Lebih padat */
setInterval(createParticle, 120);

</script>

</body>
</html>
