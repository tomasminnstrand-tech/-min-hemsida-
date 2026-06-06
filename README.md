# -min-hemsida-
Tomas
<!DOCTYPE html>
<html lang="sv">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tomas Minnstrand</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #000;
    color: #fff;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
}

/* bakgrund animation */
body::before {
    content: "";
    position: absolute;
    width: 200%;
    height: 200%;
    background: radial-gradient(circle, rgba(255,255,255,0.08), transparent 40%);
    animation: moveBg 10s linear infinite;
}

@keyframes moveBg {
    0% { transform: translate(0,0); }
    50% { transform: translate(-10%, -10%); }
    100% { transform: translate(0,0); }
}

/* 🔐 LOGIN OVERLAY */
#login {
    position: fixed;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.95);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 9999;
}

.login-box {
    background: rgba(255,255,255,0.08);
    padding: 30px;
    border-radius: 15px;
    text-align: center;
    backdrop-filter: blur(10px);
}

.login-box input {
    padding: 10px;
    margin-top: 10px;
    border-radius: 10px;
    border: none;
    outline: none;
    text-align: center;
}

.login-box button {
    margin-top: 10px;
    padding: 10px 15px;
    border-radius: 10px;
    border: none;
    cursor: pointer;
    background: white;
    color: black;
}

/* MAIN CONTENT */
.container {
    position: relative;
    text-align: center;
    background: rgba(20,20,20,0.9);
    padding: 40px;
    border-radius: 20px;
    box-shadow: 0 0 30px rgba(255,255,255,0.08);
    max-width: 600px;
    width: 90%;
    animation: fadeIn 1.2s ease-out, float 6s ease-in-out infinite;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
}

@keyframes float {
    0% { transform: translateY(0px); }
    50% { transform: translateY(-10px); }
    100% { transform: translateY(0px); }
}

h1 {
    margin-bottom: 10px;
    font-size: 2.5rem;
}

p {
    margin: 15px 0;
    color: #ccc;
}

.info a {
    display: block;
    margin: 12px 0;
    padding: 12px;
    background: #111;
    color: white;
    text-decoration: none;
    border-radius: 10px;
    transition: 0.3s;
    border: 1px solid rgba(255,255,255,0.1);
}

.info a:hover {
    background: #222;
    transform: scale(1.05);
}

.footer {
    margin-top: 25px;
    color: #777;
    font-size: 0.9rem;
}

.sound-btn {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: rgba(255,255,255,0.1);
    border: 1px solid rgba(255,255,255,0.2);
    color: white;
    padding: 12px 16px;
    border-radius: 12px;
    cursor: pointer;
    backdrop-filter: blur(10px);
}
</style>
</head>

<body>

<!-- 🔐 LOGIN -->
<div id="login">
    <div class="login-box">
        <h2>🔐 Logga in</h2>
        <p>Skriv koden för att komma in</p>
        <input type="password" id="code" placeholder="Kod">
        <br>
        <button onclick="checkLogin()">Logga in</button>
        <p id="error" style="color:red;"></p>
    </div>
</div>

<!-- 🔊 BAKGRUNDSLJUD -->
<audio id="bgMusic" loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/10/16/audio_c8b1b1.mp3?filename=lofi-study-112191.mp3" type="audio/mpeg">
</audio>

<div class="container">
    <h1>Tomas Minnstrand</h1>
    <p>Välkommen till min personliga kontaktsida.</p>

    <div class="info">
        <a href="tel:+46724481475">📞 +46 72-448 14 75</a>
        <a href="mailto:tomas.minnstrand@icloud.com">✉️ tomas.minnstrand@icloud.com</a>

        <a href="https://www.tiktok.com/@hejli47?_r=1&_t=ZN-96z1ztrtKoo" target="_blank">🎵 Min TikTok</a>

        <a href="https://www.roblox.com/share?code=6e57f0a9faf8c24986b94f43379e87b4&type=Profile&source=ProfileShare&stamp=1780745294716" target="_blank">🎮 Min Roblox-profil</a>
    </div>

    <div class="footer">
        © 2026 Tomas Minnstrand
    </div>
</div>

<button class="sound-btn" onclick="toggleMusic()">▶️ Musik</button>

<script>
let music = document.getElementById("bgMusic");
let playing = false;

function toggleMusic() {
    if (playing) {
        music.pause();
        playing = false;
    } else {
        music.play();
        playing = true;
    }
}

/* 🔐 LOGIN SYSTEM */
function checkLogin() {
    let code = document.getElementById("code").value;

    if (code === "2525") {
        document.getElementById("login").style.display = "none";
    } else {
        document.getElementById("error").innerText = "Fel kod!";
    }
}
</script>

</body>
</html>
