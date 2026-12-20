<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أحبك ❤️</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: radial-gradient(circle at top, #ff9a9e 0%, #fad0c4 45%, #ff758c 100%);
      color: #fff;
      position: relative;
    }

    .card {
      position: relative;
      z-index: 2;
      text-align: center;
      padding: 2.5rem 2rem;
      border-radius: 28px;
      background: rgba(255, 255, 255, 0.18);
      backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.35);
      box-shadow: 0 20px 50px rgba(170, 20, 60, 0.25);
      max-width: 90vw;
      width: 380px;
    }

    .heart-beat {
      font-size: 4rem;
      display: inline-block;
      animation: beat 1.1s infinite ease-in-out;
      filter: drop-shadow(0 8px 18px rgba(255, 0, 76, 0.35));
    }

    h1 {
      font-size: 3rem;
      margin: 0.5rem 0;
      letter-spacing: 1px;
      text-shadow: 0 4px 16px rgba(150, 10, 50, 0.3);
    }

    p {
      font-size: 1.05rem;
      opacity: 0.95;
      margin-bottom: 1.6rem;
      line-height: 1.7;
    }

    button {
      border: none;
      outline: none;
      cursor: pointer;
      padding: 0.9rem 1.8rem;
      border-radius: 999px;
      font-size: 1rem;
      font-weight: 700;
      color: #d61c4e;
      background: #fff;
      box-shadow: 0 10px 25px rgba(150, 10, 50, 0.22);
      transition: transform 0.18s ease, box-shadow 0.18s ease;
    }

    button:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 14px 30px rgba(150, 10, 50, 0.3);
    }

    button:active {
      transform: scale(0.97);
    }

    .floating-heart {
      position: fixed;
      bottom: -40px;
      pointer-events: none;
      z-index: 1;
      animation: floatUp linear forwards;
      user-select: none;
    }

    @keyframes beat {
      0%, 100% { transform: scale(1); }
      25% { transform: scale(1.18); }
      50% { transform: scale(0.98); }
      75% { transform: scale(1.12); }
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) translateX(0) rotate(0deg) scale(0.8);
        opacity: 0;
      }
      15% {
        opacity: 0.95;
      }
      100% {
        transform: translateY(-115vh) translateX(var(--drift, 30px)) rotate(var(--rot, 25deg)) scale(1.25);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="heart-beat">💖</div>
    <h1>أحبك</h1>
    <p id="message">كل نبضة قلب تقول لك إنك الأجمل والأقرب.</p>
    <button id="loveBtn" type="button">أرسل قلوباً ✨</button>
  </div>

  <script>
    const hearts = ["❤️", "💖", "💕", "💗", "💘", "🌹"];
    const messages = [
      "كل نبضة قلب تقول لك إنك الأجمل والأقرب.",
      "وجودك لحاله يخلّي اليوم أهدى وأحلى.",
      "لو كان للحب عنوان، كان اسمك أوله.",
      "أحبك اليوم أكثر من أمس، وبكرة أكثر."
    ];
    let msgIndex = 0;

    function spawnHeart(sizeMin = 18, sizeMax = 34, durationMin = 4, durationMax = 7) {
      const el = document.createElement("div");
      el.className = "floating-heart";
      el.textContent = hearts[Math.floor(Math.random() * hearts.length)];

      const size = sizeMin + Math.random() * (sizeMax - sizeMin);
      const left = Math.random() * 100;
      const duration = durationMin + Math.random() * (durationMax - durationMin);
      const drift = (Math.random() * 120 - 60).toFixed(0) + "px";
      const rot = (Math.random() * 60 - 30).toFixed(0) + "deg";

      el.style.left = left + "vw";
      el.style.fontSize = size + "px";
      el.style.animationDuration = duration + "s";
      el.style.setProperty("--drift", drift);
      el.style.setProperty("--rot", rot);

      document.body.appendChild(el);
      setTimeout(() => el.remove(), duration * 1000);
    }

    // قلوب مستمرة في الخلفية
    setInterval(() => spawnHeart(), 450);

    // دفعة قلوب وتغيير رسالة عند الضغط
    document.getElementById("loveBtn").addEventListener("click", () => {
      msgIndex = (msgIndex + 1) % messages.length;
      document.getElementById("message").textContent = messages[msgIndex];

      for (let i = 0; i < 18; i++) {
        setTimeout(() => spawnHeart(22, 42, 2.5, 4.5), i * 60);
      }
    });
  </script>
</body>
</html>
