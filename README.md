<!DOCTYPE html>
<html lang="so">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy birthday Tamina</title>
  <style>
    body {
      margin: 0;
      font-family: system-ui, sans-serif;
      background: linear-gradient(160deg, #1b0b29, #3c1452);
      color: #fff7fb;
      text-align: center;
      padding: 36px 18px 80px;
    }
    .card {
      max-width: 560px;
      margin: 0 auto 20px;
      background: rgba(255,255,255,0.09);
      border: 1px solid rgba(255,255,255,0.18);
      border-radius: 24px;
      padding: 24px;
    }
    h1 { margin: 0 0 10px; color: #ffd27d; }
    .btn {
      display: inline-block;
      margin: 8px;
      padding: 12px 20px;
      border-radius: 999px;
      border: none;
      background: #ff6ea8;
      color: #190616;
      font-weight: 700;
      cursor: pointer;
    }
    .langs { text-align: left; line-height: 1.8; }
    .note { margin-top: 12px; color: #ffd27d; font-weight: 600; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Happy birthday Tamina 🎂</h1>
    <p>Dhalasho wanaagsan jaceylkeyga <strong>Faatima</strong> 🥺🩷🩷 — farxad iyo caafimaad ayaan kuu rajaynayaa.</p>
    <button class="btn" onclick="playMelody()">Daar Melody 🎵</button>
  </div>

  <div class="card langs">
    <h2 style="text-align:center; color:#ffd27d;">10 Luuqadood</h2>
    <p>🇸🇴 Somali: Dhalasho wanaagsan jaceylkeyga Faatima 🥺🩷🩷</p>
    <p>🇸🇦 Arabic: عيد ميلاد سعيد يا حبيبتي فاطمة 🥺🩷🩷</p>
    <p>🇬🇧 English: Happy birthday my love Fatima 🥺🩷🩷</p>
    <p>🇮🇳 Hindi: जन्मदिन मुबारक मेरी जान फ़ातिमा 🥺🩷🩷</p>
    <p>🇹🇷 Turkish: Doğum günün kutlu olsun aşkım Fatima 🥺🩷🩷</p>
    <p>🇪🇸 Spanish: Feliz cumpleaños mi amor Fatima 🥺🩷🩷</p>
    <p>🇫🇷 French: Joyeux anniversaire mon amour Fatima 🥺🩷🩷</p>
    <p>🇮🇹 Italian: Buon compleanno amore mio Fatima 🥺🩷🩷</p>
    <p>🇰🇷 Korean: 생일 축하해 내 사랑 파티마 🥺🩷🩷</p>
    <p>🇰🇪 Swahili: Heri ya siku ya kuzaliwa mpenzi wangu Fatima 🥺🩷🩷</p>
  </div>

  <div class="card">
    <h2 style="color:#ffd27d;">Hadiyadaha 🎁</h2>
    <button class="btn" onclick="showGift('Casho aad adigu doorato goobta — anigaa bixinaya! ❤️')">Casho qurux bdn 🥹❤️</button>
    <button class="btn" onclick="showGift('Hadiyad qarsoodi ah oo gaar kuu ah ayaa ku sugaysa! 💝')">Suprise Gift 🥹💝</button>
    <div id="giftBox" class="note"></div>
  </div>

  <script>
    function showGift(msg) {
      document.getElementById('giftBox').textContent = msg;
    }
    function playMelody() {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      const ctx = new Ctx();
      const notes = [523.25, 523.25, 587.33, 523.25, 698.46, 659.25];
      notes.forEach((f, i) => {
        const o = ctx.createOscillator();
        const g = ctx.createGain();
        o.frequency.value = f;
        g.gain.value = 0.08;
        o.connect(g);
        g.connect(ctx.destination);
        o.start(ctx.currentTime + i * 0.28);
        o.stop(ctx.currentTime + i * 0.28 + 0.24);
      });
    }
  </script>
</body>
</html>
