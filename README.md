# Happy
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <title>İyi ki Doğdun İrem!</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    html, body {
      height: 100%;
      margin: 0;
      padding: 0;
      background: #ffb6d5;
      font-family: 'Comic Sans MS', cursive, sans-serif;
      box-sizing: border-box;
      overflow-x: hidden;
    }
    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
    }
    .main-area {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      width: 100vw;
      position: relative;
    }

    /* Pasta */
    #cake-area {
      width: 260px;
      height: 310px;
      margin-top: 20px;
      margin-bottom: 10px;
      position: relative;
      display: flex;
      justify-content: center;
      align-items: flex-end;
      z-index: 2;
      touch-action: none;
    }
    @media (max-width: 480px) {
      #cake-area {
        width: 90vw;
        height: 45vw;
        min-height: 200px;
        min-width: 200px;
        max-width: 320px;
        max-height: 350px;
      }
    }
    .cake-part {
      opacity: 0;
      transition: opacity 0.8s;
      position: absolute;
      left: 50%;
      transform: translateX(-50%);
    }
    .cake-base1 {
      width: 220px; height: 60px;
      background: #e9b98f;
      border-radius: 0 0 110px 110px/0 0 60px 60px;
      bottom: 0;
      box-shadow: 0 12px 45px rgba(0,0,0,0.16);
      z-index: 1;
    }
    .cake-base2 {
      width: 180px; height: 50px;
      background: #f7dcbe;
      border-radius: 0 0 90px 90px/0 0 50px 50px;
      bottom: 40px;
      z-index: 2;
      box-shadow: 0 8px 30px rgba(0,0,0,0.14);
    }
    .cake-icing1 {
      width: 230px; height: 22px;
      background: #fff7ec;
      border-radius: 115px 115px 28px 28px/12px 12px 20px 20px;
      bottom: 60px;
      z-index: 3;
      box-shadow: 0 3px 8px rgba(0,0,0,0.10);
    }
    .cake-mid {
      width: 140px; height: 40px;
      background: #fdbaaf;
      border-radius: 0 0 70px 70px/0 0 30px 30px;
      bottom: 80px;
      z-index: 4;
      box-shadow: 0 6px 16px rgba(0,0,0,0.13);
    }
    .cake-icing2 {
      width: 150px; height: 18px;
      background: #fff7ec;
      border-radius: 75px 75px 18px 18px/10px 10px 15px 15px;
      bottom: 120px;
      z-index: 5;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }
    .cake-top {
      width: 95px; height: 38px;
      background: #f7c0bb;
      border-radius: 60px 60px 22px 22px/30px 30px 15px 15px;
      bottom: 130px;
      z-index: 6;
      box-shadow: 0 2px 8px rgba(0,0,0,0.09);
    }
    .cake-icing3 {
      width: 105px; height: 12px;
      background: #fff7ec;
      border-radius: 52px 52px 9px 9px/7px 7px 7px 7px;
      bottom: 166px;
      z-index: 7;
    }
    /* Boncuklar */
    .sprinkle {
      position: absolute;
      width: 10px; height: 10px;
      border-radius: 50%;
      background: #fff;
      z-index: 8;
      opacity: 0;
      transition: opacity 0.7s;
    }
    .sprinkle.s1 { left: 44px; bottom: 120px; background: #f6b2b2;}
    .sprinkle.s2 { left: 90px; bottom: 63px; background: #fdfd97;}
    .sprinkle.s3 { left: 160px; bottom: 63px; background: #a1eafb;}
    .sprinkle.s4 { left: 190px; bottom: 115px; background: #b1e1b1;}
    .sprinkle.s5 { left: 120px; bottom: 135px; background: #fcb1f5;}
    .sprinkle.s6 { left: 60px; bottom: 140px; background: #ffc97b;}
    /* Mumlar */
    .candles {
      position: absolute;
      bottom: 176px;
      left: 50%;
      transform: translateX(-50%);
      width: 70px;
      height: 34px;
      display: flex;
      justify-content: space-between;
      z-index: 10;
      opacity: 0;
      transition: opacity 0.8s;
    }
    .candle {
      width: 12px;
      height: 34px;
      background: linear-gradient(180deg, #ffe082 60%, #ffd700 100%);
      border-radius: 5px;
      position: relative;
      margin: 0 3px;
      box-shadow: 0 1px 2px #ffefc1;
    }
    .candle:before {
      content: "";
      display: block;
      position: absolute;
      left: 2px; top: 0px;
      width: 8px; height: 8px;
      border-radius: 50%;
      background: #ffab91;
      box-shadow: 0 2px 8px #ffab91;
      opacity: .4;
    }
    .flame {
      width: 14px;
      height: 16px;
      background: radial-gradient(circle, #fff700 70%, #ffa500 100%, transparent 100%);
      border-radius: 50%;
      position: absolute;
      top: -18px; left: -1px;
      animation: flame 1.1s infinite alternate;
      opacity: 0;
      transition: opacity 0.7s;
    }
    @keyframes flame {
      0% { transform: scaleY(1) scaleX(1);}
      100% { transform: scaleY(1.15) scaleX(0.7);}
    }

    /* Başlık */
    h1 {
      color: #b22234;
      font-size: 2.2em;
      margin-bottom: 0.1em;
      margin-top: 12px;
      letter-spacing: 2px;
      text-shadow: 2px 2px #fff, 4px 4px #ffb347;
      opacity: 0;
      transform: scale(0.93);
      text-align: center;
      animation: textFadeIn 1.1s 3.6s forwards, textPop 2s 5.2s infinite alternate;
      z-index: 30;
    }
    @media (max-width: 480px) {
      h1 { font-size: 1.2em; }
    }
    @keyframes textFadeIn {
      to {
        opacity: 1;
        transform: scale(1);
      }
    }
    @keyframes textPop {
      from {transform: scale(1);}
      to {transform: scale(1.07);}
    }

    /* Müzik butonu */
    .music-control {
      margin-top: 18px;
      z-index: 8;
      display: flex;
      gap: 12px;
      justify-content: center;
    }
    .music-control button {
      font-size: 1em;
      padding: 10px 22px;
      border: none;
      background: #ffb347;
      color: #fff;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.2s;
      outline: none;
      font-family: inherit;
    }
    .music-control button:hover, .music-control button:focus {
      background: #d2691e;
    }

    /* Konfeti */
    .confetti {
      position: fixed;
      top: 0;
      left: 0;
      pointer-events: none;
      width: 100vw;
      height: 100vh;
      z-index: 15;
      overflow: hidden;
    }
  </style>
</head>
<body>
  <div class="main-area">
    <canvas class="confetti"></canvas>
    <div id="cake-area">
      <div class="cake-part cake-base1"></div>
      <div class="cake-part cake-base2"></div>
      <div class="cake-part cake-icing1"></div>
      <div class="cake-part cake-mid"></div>
      <div class="cake-part cake-icing2"></div>
      <div class="cake-part cake-top"></div>
      <div class="cake-part cake-icing3"></div>
      <div class="sprinkle s1"></div>
      <div class="sprinkle s2"></div>
      <div class="sprinkle s3"></div>
      <div class="sprinkle s4"></div>
      <div class="sprinkle s5"></div>
      <div class="sprinkle s6"></div>
      <div class="candles">
        <div class="candle"><div class="flame"></div></div>
        <div class="candle"><div class="flame"></div></div>
        <div class="candle"><div class="flame"></div></div>
        <div class="candle"><div class="flame"></div></div>
      </div>
    </div>
    <h1>İyi ki Doğdun İrem</h1>
    <div class="music-control">
      <button onclick="playMusic()">Şarkıyı Çal</button>
      <button onclick="pauseMusic()">Durdur</button>
    </div>
    <audio id="birthdayAudio" loop>
      <source src="https://d313.d2mefast.net/tb/5/63/iyi_ki_dogdun_irem_isme_ozel_dogum_gunu_sarkisi_mp3_67918.mp3?play" type="audio/mp3">
        Tarayıcınız audio elementini desteklemiyor.
        <source src="https://d313.d2mefast.net/tb/5/63/iyi_ki_dogdun_irem_isme_ozel_dogum_gunu_sarkisi_mp3_67918.mp3?play" type="audio/mp3">
    </audio>
  </div>
  <script>
    // Pasta oluşum animasyonu
    const cakeParts = document.querySelectorAll('.cake-part');
    const sprinkles = document.querySelectorAll('.sprinkle');
    const candles = document.querySelector('.candles');
    const flames = document.querySelectorAll('.flame');
    const h1 = document.querySelector('h1');

    let delay = 500;
    cakeParts.forEach((part, idx) => {
      setTimeout(() => { part.style.opacity = 1; }, delay + idx * 400);
    });
    setTimeout(() => { 
      sprinkles.forEach((s, i) => setTimeout(() => { s.style.opacity = 1; }, i * 150));
    }, delay + cakeParts.length * 400 + 100);
    setTimeout(() => { candles.style.opacity = 1; }, delay + cakeParts.length * 400 + 1100);
    setTimeout(() => { flames.forEach(f => f.style.opacity = 1); }, delay + cakeParts.length * 400 + 1700);

    // Konfeti animasyonu
    const confettiColors = ['#e57373', '#f06292', '#ba68c8', '#64b5f6', '#ffd54f', '#ffb347', '#aed581', '#ff8a65', '#fff700'];
    const confettiCanvas = document.querySelector('.confetti');
    const ctx = confettiCanvas.getContext('2d');
    let confettiPieces = [];
    function resizeConfetti() {
      confettiCanvas.width = window.innerWidth;
      confettiCanvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resizeConfetti);
    function createConfettiPiece() {
      return {
        x: Math.random() * confettiCanvas.width,
        y: -20,
        w: 10 + Math.random() * 8,
        h: 16 + Math.random() * 10,
        color: confettiColors[Math.floor(Math.random() * confettiColors.length)],
        speed: 2 + Math.random() * 3,
        angle: Math.random() * 2 * Math.PI,
        swing: Math.random() * 100,
        rotate: Math.random() * 360,
        rotateSpeed: Math.random() * 6 - 3,
      };
    }
    function drawConfetti() {
      ctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
      for (let piece of confettiPieces) {
        ctx.save();
        ctx.translate(piece.x + Math.sin(piece.y / 30) * piece.swing, piece.y);
        ctx.rotate((piece.rotate * Math.PI) / 180);
        ctx.fillStyle = piece.color;
        ctx.globalAlpha = 0.92;
        ctx.fillRect(-piece.w/2, -piece.h/2, piece.w, piece.h);
        ctx.restore();
        piece.y += piece.speed;
        piece.rotate += piece.rotateSpeed;
      }
      confettiPieces = confettiPieces.filter(p => p.y < confettiCanvas.height + 30);
      requestAnimationFrame(drawConfetti);
    }
    function startConfetti() {
      resizeConfetti();
      setInterval(() => {
        for (let i = 0; i < 7; i++) confettiPieces.push(createConfettiPiece());
      }, 170);
      drawConfetti();
    }
    setTimeout(startConfetti, 2000);

    // Müzik kontrolleri
    const audio = document.getElementById('birthdayAudio');
    function playMusic() {
      audio.play();
    }
    function pauseMusic() {
      audio.pause();
    }
  </script>
</body>
</html>
