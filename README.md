<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Selamat Ulang Tahun Aqshakuu 🎉</title>
  <style>
    body {
      font-family: 'Comic Sans MS', cursive;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      text-align: center;
      padding: 50px;
      color: #333;
      overflow: hidden;
    }

    h1 {
      font-size: 2.8em;
      animation: bounce 1s infinite alternate;
    }

    @keyframes bounce {
      from { transform: translateY(0px); }
      to { transform: translateY(-10px); }
    }

    button {
      padding: 12px 25px;
      font-size: 16px;
      border: none;
      border-radius: 12px;
      background-color: #ff6f61;
      color: white;
      cursor: pointer;
      margin: 10px;
    }

    button:hover {
      background-color: #ff3b2f;
    }

    #message {
      margin-top: 30px;
      font-size: 1.5em;
      font-weight: bold;
    }

    .confetti {
      position: absolute;
      width: 10px;
      height: 10px;
      background-color: red;
      top: -10px;
      animation: fall linear infinite;
    }

    @keyframes fall {
      to {
        transform: translateY(100vh);
      }
    }
  </style>
</head>
<body>

  <h1>🎂 Selamat Ulang Tahun Aqshakuu! 🎉</h1>
  <p>Hari ini kamu resmi naik level 😎</p>

  <button onclick="playMusic()">🎵 Putar Musik</button>
  <button onclick="showMessage()">💌 Pesan Spesial</button>
  <button onclick="confettiEffect()">🎊 Kejutan!</button>

  <div id="message"></div>

  <!-- Musik -->
  <audio id="music">
    <source src="https://www2.cs.uic.edu/~i101/SoundFiles/HappyBirthday.mid" type="audio/midi">
  </audio>

  <script>
    function playMusic() {
      document.getElementById("music").play();
    }

    function showMessage() {
      const messages = [
        "Aqshakuu, selamat ulang tahun! Semoga makin kece dan makin kaya 😆",
        "Umur nambah, tapi semoga kelakuan nggak makin aneh ya 😂",
        "Hari ini spesial banget... karena kamu traktir kan? 😜",
        "Semoga panjang umur dan panjang sabar menghadapi hidup 🤣",
        "Level up! Skill bertambah: rebahan pro max 😎"
      ];

      const random = messages[Math.floor(Math.random() * messages.length)];
      document.getElementById("message").innerText = random;
    }

    function confettiEffect() {
      for (let i = 0; i < 50; i++) {
        let confetti = document.createElement("div");
        confetti.classList.add("confetti");
        confetti.style.left = Math.random() * window.innerWidth + "px";
        confetti.style.animationDuration = (Math.random() * 3 + 2) + "s";
        confetti.style.backgroundColor = "hsl(" + Math.random() * 360 + ", 100%, 50%)";
        document.body.appendChild(confetti);

        setTimeout(() => {
          confetti.remove();
        }, 5000);
      }
    }
  </script>

</body>
</html>
