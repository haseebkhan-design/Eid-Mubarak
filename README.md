<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
  <title>Haseeb Khan Style Eid Mubarak | Special Greeting</title>
  <!-- Google Fonts for elegant Urdu & English text -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700&family=Noto+Nastaliq+Urdu&display=swap" rel="stylesheet">
  <!-- Font Awesome 6 (Free Icons) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      user-select: none; /* subtle, keeps elegance */
    }

    body {
      min-height: 100vh;
      background: linear-gradient(145deg, #0a2f1f 0%, #0c3b2a 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Inter', sans-serif;
      padding: 1.5rem;
      position: relative;
      overflow-x: hidden;
    }

    /* sparkling stars / floating glitter background */
    body::before {
      content: '';
      position: absolute;
      width: 100%;
      height: 100%;
      background-image: radial-gradient(2px 2px at 20px 30px, #ffd966, rgba(0,0,0,0)),
                        radial-gradient(2px 2px at 70px 120px, #fff5c4, rgba(0,0,0,0)),
                        radial-gradient(3px 3px at 150px 60px, #f7d44a, rgba(0,0,0,0));
      background-size: 200px 200px;
      background-repeat: repeat;
      opacity: 0.2;
      pointer-events: none;
    }

    /* main card container */
    .eid-card {
      max-width: 600px;
      width: 100%;
      background: rgba(255, 248, 225, 0.96);
      backdrop-filter: blur(2px);
      border-radius: 68px 68px 80px 80px;
      box-shadow: 0 35px 60px rgba(0, 0, 0, 0.4), 0 0 0 12px rgba(255, 215, 140, 0.3), inset 0 1px 4px rgba(255,255,200,0.8);
      overflow: hidden;
      transition: transform 0.4s ease;
      animation: cardGlow 3s infinite alternate;
    }

    .eid-card:hover {
      transform: scale(1.01);
    }

    @keyframes cardGlow {
      0% { box-shadow: 0 35px 60px rgba(0, 0, 0, 0.4), 0 0 0 12px rgba(255, 215, 140, 0.3); }
      100% { box-shadow: 0 40px 70px rgba(0, 0, 0, 0.5), 0 0 0 18px rgba(255, 200, 100, 0.6); }
    }

    /* header moon and star */
    .eid-header {
      background: linear-gradient(135deg, #1e4d2e, #0f3b22);
      padding: 1.8rem 1rem 1.5rem;
      text-align: center;
      position: relative;
      clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%);
    }

    .moon-star {
      display: flex;
      justify-content: center;
      gap: 12px;
      align-items: center;
      font-size: 3.3rem;
      color: #ffefb9;
      text-shadow: 0 4px 12px #c97e2a;
    }

    .moon-star i {
      filter: drop-shadow(0 6px 8px rgba(0,0,0,0.3));
    }

    .eid-header h2 {
      font-family: 'Noto Nastaliq Urdu', cursive;
      font-size: 2.2rem;
      letter-spacing: 2px;
      color: #ffe9b6;
      margin-top: 12px;
      font-weight: 500;
      text-shadow: 2px 2px 0 #7a4316;
    }

    /* main content */
    .eid-content {
      padding: 2rem 2rem 1.8rem;
      text-align: center;
    }

    .greeting-text {
      font-size: 3.2rem;
      font-weight: 800;
      background: linear-gradient(125deg, #c7802d, #b6641a, #e9b35f);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
      text-shadow: 3px 3px 12px rgba(212, 128, 28, 0.2);
      margin-bottom: 0.5rem;
      letter-spacing: -0.5px;
      display: inline-block;
      transition: all 0.2s;
      animation: subtleRise 1s ease-out;
    }

    /* special "Haseeb Khan tarab" style: dynamic elegant name + vibe */
    .signature-style {
      font-family: 'Inter', sans-serif;
      font-size: 1.4rem;
      font-weight: 600;
      background: #f1e5cf;
      display: inline-block;
      padding: 0.3rem 1.2rem;
      border-radius: 60px;
      color: #aa6f2c;
      box-shadow: inset 0 -1px 0 #e2cfaa, 0 6px 14px rgba(0,0,0,0.08);
      margin-top: 8px;
      backdrop-filter: blur(4px);
    }

    .signature-style i {
      margin: 0 6px;
      color: #e5a443;
    }

    .eid-message {
      font-size: 1.2rem;
      font-weight: 500;
      color: #2f3e2e;
      background: #fff5e6;
      padding: 1rem;
      border-radius: 60px;
      margin: 1.5rem 0;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
      box-shadow: 0 4px 8px rgba(0,0,0,0.05);
    }

    .eid-message span {
      font-size: 1.6rem;
    }

    .dua {
      background: #fbe6c2;
      border-radius: 48px;
      padding: 1rem 0.8rem;
      font-family: 'Noto Nastaliq Urdu', cursive;
      font-size: 1.2rem;
      color: #2d542f;
      border-right: 5px solid #e2a139;
      border-left: 5px solid #e2a139;
      margin: 1rem 0 0.5rem;
    }

    /* animation section: floating lanterns / gifts */
    .eid-animation {
      display: flex;
      justify-content: center;
      gap: 24px;
      margin: 20px 0 12px;
      flex-wrap: wrap;
    }

    .lantern {
      font-size: 2.4rem;
      animation: float 3s ease-in-out infinite;
      display: inline-block;
      filter: drop-shadow(0 5px 6px rgba(0,0,0,0.2));
    }

    .lantern:nth-child(2) { animation-delay: 0.4s; font-size: 2.8rem; }
    .lantern:nth-child(3) { animation-delay: 0.8s; }

    @keyframes float {
      0% { transform: translateY(0px); }
      50% { transform: translateY(-12px); }
      100% { transform: translateY(0px); }
    }

    /* confetti canvas container */
    #confetti-canvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1000;
    }

    /* cta button */
    .celebrate-btn {
      background: linear-gradient(95deg, #f3bc5c, #ea9c2c);
      border: none;
      color: #2c221b;
      font-weight: bold;
      padding: 14px 28px;
      font-size: 1.3rem;
      border-radius: 50px;
      cursor: pointer;
      margin-top: 20px;
      margin-bottom: 12px;
      width: 80%;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      transition: 0.2s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      font-family: 'Inter', sans-serif;
      font-weight: 700;
    }

    .celebrate-btn:active {
      transform: scale(0.97);
      box-shadow: 0 3px 8px black;
    }

    .footer-note {
      font-size: 0.85rem;
      color: #a97d48;
      border-top: 1px dashed #f3d9b5;
      padding-top: 1rem;
      margin-top: 0.5rem;
      text-align: center;
    }

    /* responsive touch */
    @media (max-width: 520px) {
      .greeting-text { font-size: 2.3rem; }
      .eid-content { padding: 1.5rem; }
      .eid-message { font-size: 1rem; }
      .celebrate-btn { font-size: 1.1rem; padding: 12px 18px; }
      .moon-star { font-size: 2.5rem; }
    }

    /* Twinkling effect for gold sparkle */
    .spark {
      position: absolute;
      background: radial-gradient(circle, #ffd966, transparent);
      border-radius: 50%;
      pointer-events: none;
      animation: sparkleFade 1s ease-out forwards;
      z-index: 999;
    }

    @keyframes sparkleFade {
      0% { opacity: 1; transform: scale(0.2); }
      100% { opacity: 0; transform: scale(1.5); }
    }
  </style>
</head>
<body>

<canvas id="confetti-canvas"></canvas>

<div class="eid-card">
  <div class="eid-header">
    <div class="moon-star">
      <i class="fas fa-moon"></i>
      <i class="fas fa-star-of-life"></i>
      <i class="fas fa-star-and-crescent"></i>
    </div>
    <h2>عید الفطر مبارک</h2>
  </div>
  
  <div class="eid-content">
    <!-- Central Eid Mubarak like Haseeb Khan's signature style - wow effect -->
    <div class="greeting-text">
      ✨ Eid Mubarak ✨
    </div>
    <div class="signature-style">
      <i class="fas fa-pen-fancy"></i> ~ Haseeb Khan ~ <i class="fas fa-crown"></i>
    </div>
    
    <div class="eid-message">
      <span>🌙</span> May Allah grant all your wishes <span>⭐</span>
    </div>
    
    <div class="dua">
      🤲 اللهم اجعل هذا العيد فرحة وسلام ورحمة 🤲
    </div>
    
    <div class="eid-animation">
      <div class="lantern">🏮</div>
      <div class="lantern">🕌✨</div>
      <div class="lantern">🧕🌙</div>
    </div>
    
    <!-- interactive button : triggers celebration & personalized message for friend/relative -->
    <button class="celebrate-btn" id="celebrateBtn">
      <i class="fas fa-gift"></i> Special Eid Wishes <i class="fas fa-heart"></i>
    </button>
    
    <div class="footer-note">
      🌟 For my beloved friend & family 🌟 <br>
      Har Khushi ho aap ke saath, Eid Mubarak!
    </div>
  </div>
</div>

<script>
  (function() {
    // Confetti system — simple but dazzling modern effect
    const canvas = document.getElementById('confetti-canvas');
    const ctx = canvas.getContext('2d');
    let width = window.innerWidth;
    let height = window.innerHeight;
    let animationId = null;
    let particles = [];
    let active = false;

    function resizeCanvas() {
      width = window.innerWidth;
      height = window.innerHeight;
      canvas.width = width;
      canvas.height = height;
    }
    window.addEventListener('resize', () => {
      resizeCanvas();
      if (!active) {
        // if not active, just clear and resize but do not draw particles
        if (!active) ctx.clearRect(0, 0, width, height);
      }
    });

    class ConfettiParticle {
      constructor(x, y, size, color, speedX, speedY, rotation, rotationSpeed) {
        this.x = x;
        this.y = y;
        this.size = size;
        this.color = color;
        this.speedX = speedX;
        this.speedY = speedY;
        this.rotation = rotation;
        this.rotationSpeed = rotationSpeed;
        this.opacity = 1;
      }
      draw() {
        ctx.save();
        ctx.translate(this.x, this.y);
        ctx.rotate(this.rotation);
        ctx.globalAlpha = this.opacity;
        ctx.fillStyle = this.color;
        ctx.fillRect(-this.size/2, -this.size/2, this.size, this.size);
        ctx.restore();
      }
      update() {
        this.x += this.speedX;
        this.y += this.speedY;
        this.speedY += 0.15; // gravity
        this.rotation += this.rotationSpeed;
        this.opacity -= 0.008;
        return this.y > height + 50 || this.opacity <= 0 || this.x < -50 || this.x > width + 50;
      }
    }

    function createFireworkExplosion(centerX, centerY) {
      const colors = ['#FFD966', '#FFB347', '#F3A683', '#F7DC6F', '#E67E22', '#F4D03F', '#D4AC0D', '#F9E79F', '#FFC300'];
      const count = 70 + Math.floor(Math.random() * 50);
      for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = 2 + Math.random() * 6;
        const velX = Math.cos(angle) * speed * (Math.random() * 1.2);
        const velY = Math.sin(angle) * speed * (Math.random() * 1.2);
        const size = 6 + Math.random() * 10;
        const color = colors[Math.floor(Math.random() * colors.length)];
        const rotSpeed = (Math.random() - 0.5) * 0.2;
        particles.push(new ConfettiParticle(centerX, centerY, size, color, velX, velY, Math.random() * Math.PI * 2, rotSpeed));
      }
      // extra sparkly little dots
      for (let i = 0; i < 40; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = 1.5 + Math.random() * 5;
        const velX = Math.cos(angle) * speed;
        const velY = Math.sin(angle) * speed;
        particles.push(new ConfettiParticle(centerX, centerY, 4, '#FFF0B5', velX, velY, 0, 0));
      }
    }

    function animateConfetti() {
      if (!active) return;
      ctx.clearRect(0, 0, width, height);
      let anyAlive = false;
      for (let i = particles.length-1; i >= 0; i--) {
        const isDead = particles[i].update();
        if (!isDead) {
          particles[i].draw();
          anyAlive = true;
        } else {
          particles.splice(i,1);
        }
      }
      if (!anyAlive && particles.length === 0) {
        active = false;
        cancelAnimationFrame(animationId);
        animationId = null;
        ctx.clearRect(0, 0, width, height);
      } else {
        animationId = requestAnimationFrame(animateConfetti);
      }
    }

    function launchConfettiWave() {
      if (active) {
        // if already active, just add more explosions for double the fun
        for (let i = 0; i < 3; i++) {
          const randX = Math.random() * width;
          const randY = Math.random() * height * 0.7;
          createFireworkExplosion(randX, randY);
        }
        return;
      }
      active = true;
      particles = [];
      // multiple bursts across card center + random spread
      const rect = document.querySelector('.eid-card').getBoundingClientRect();
      const centerX = rect.left + rect.width/2;
      const centerY = rect.top + rect.height/3;
      createFireworkExplosion(centerX, centerY);
      // two more side bursts
      createFireworkExplosion(centerX - 70, centerY + 30);
      createFireworkExplosion(centerX + 70, centerY + 20);
      // plus random around screen
      for (let i = 0; i < 5; i++) {
        setTimeout(() => {
          if (active) {
            const randomX = Math.random() * width;
            const randomY = Math.random() * height * 0.6;
            createFireworkExplosion(randomX, randomY);
          }
        }, i * 100);
      }
      resizeCanvas();
      if (animationId) cancelAnimationFrame(animationId);
      animationId = requestAnimationFrame(animateConfetti);
    }

    // create interactive sparkles on card click/tap (additional wow factor)
    function createSparkleAt(e) {
      const rect = document.querySelector('.eid-card').getBoundingClientRect();
      let clientX, clientY;
      if (e.touches) {
        clientX = e.touches[0].clientX;
        clientY = e.touches[0].clientY;
      } else {
        clientX = e.clientX;
        clientY = e.clientY;
      }
      // check if inside card region for extra charm
      if (clientX >= rect.left && clientX <= rect.right && clientY >= rect.top && clientY <= rect.bottom) {
        for (let i=0;i<12;i++) {
          const sparkDiv = document.createElement('div');
          sparkDiv.classList.add('spark');
          const size = 8 + Math.random() * 18;
          sparkDiv.style.width = size + 'px';
          sparkDiv.style.height = size + 'px';
          sparkDiv.style.left = (clientX - size/2) + 'px';
          sparkDiv.style.top = (clientY - size/2) + 'px';
          sparkDiv.style.position = 'fixed';
          sparkDiv.style.background = `radial-gradient(circle, #ffdd99, #ffb347)`;
          document.body.appendChild(sparkDiv);
          setTimeout(() => { if(sparkDiv && sparkDiv.remove) sparkDiv.remove(); }, 800);
        }
      }
    }

    // Button Celebration effect: fireworks + show a personalized sweet message alert (subtle modal like)
    const btn = document.getElementById('celebrateBtn');
    btn.addEventListener('click', (e) => {
      e.stopPropagation();
      launchConfettiWave();
      
      // show classy temporary toast / sweet message for friend/relative
      const toastMsg = document.createElement('div');
      toastMsg.innerText = '💖✨ عید مبارک ہو! ✨💖\nAllah aapko khush rakhe! (For my precious friend & relative)';
      toastMsg.style.position = 'fixed';
      toastMsg.style.bottom = '20%';
      toastMsg.style.left = '50%';
      toastMsg.style.transform = 'translateX(-50%)';
      toastMsg.style.backgroundColor = '#2c2e1ecc';
      toastMsg.style.backdropFilter = 'blur(12px)';
      toastMsg.style.color = '#ffefb9';
      toastMsg.style.padding = '14px 26px';
      toastMsg.style.borderRadius = '60px';
      toastMsg.style.fontWeight = 'bold';
      toastMsg.style.fontSize = '1.2rem';
      toastMsg.style.fontFamily = "'Inter', 'Noto Nastaliq Urdu', sans-serif";
      toastMsg.style.textAlign = 'center';
      toastMsg.style.zIndex = '2000';
      toastMsg.style.border = '1px solid #f9c270';
      toastMsg.style.boxShadow = '0 10px 25px rgba(0,0,0,0.2)';
      toastMsg.style.letterSpacing = '0.5px';
      document.body.appendChild(toastMsg);
      setTimeout(() => {
        toastMsg.style.opacity = '0';
        toastMsg.style.transition = 'opacity 0.5s';
        setTimeout(() => { if(toastMsg.remove) toastMsg.remove(); }, 600);
      }, 2800);
      
      // add haptic-like subtle pulse to card
      const card = document.querySelector('.eid-card');
      card.style.transform = 'scale(1.02)';
      setTimeout(() => { card.style.transform = ''; }, 250);
      
      // Also add few floating glitter manually
      for (let i=0;i<30;i++) {
        const randX = Math.random() * window.innerWidth;
        const randY = Math.random() * window.innerHeight;
        const glitter = document.createElement('div');
        glitter.style.position = 'fixed';
        glitter.style.width = '6px';
        glitter.style.height = '6px';
        glitter.style.background = '#ffd966';
        glitter.style.borderRadius = '50%';
        glitter.style.left = randX + 'px';
        glitter.style.top = randY + 'px';
        glitter.style.pointerEvents = 'none';
        glitter.style.zIndex = '1001';
        glitter.style.opacity = '0.9';
        glitter.style.animation = 'sparkleFade 1s ease-out forwards';
        document.body.appendChild(glitter);
        setTimeout(() => glitter.remove(), 1000);
      }
    });
    
    // double tap or click on card for small sparkle delight
    const cardDiv = document.querySelector('.eid-card');
    cardDiv.addEventListener('click', (e) => {
      createSparkleAt(e);
    });
    cardDiv.addEventListener('touchstart', (e) => {
      createSparkleAt(e);
      e.preventDefault(); // minimal prevent to avoid zoom but ok
    }, { passive: false });
    
    // auto launch mini confetti when page loads? nice subtle welcoming surprise - just gentle 
    window.addEventListener('load', () => {
      resizeCanvas();
      // small gentle pop for first impression, but not intrusive (short burst)
      setTimeout(() => {
        const rect = document.querySelector('.eid-card').getBoundingClientRect();
        if (rect) {
          const centerX = rect.left + rect.width/2;
          const centerY = rect.top + rect.height/4;
          for (let i=0; i<2; i++) {
            setTimeout(() => {
              if (!active) {
                for (let p=0; p<35; p++) {
                  const angle = Math.random() * Math.PI * 2;
                  const velX = Math.cos(angle) * (1+Math.random()*3);
                  const velY = Math.sin(angle) * (1+Math.random()*3);
                  const colors = ['#FFD966','#FFB347','#F7DC6F'];
                  particles.push(new ConfettiParticle(centerX, centerY, 6, colors[Math.floor(Math.random()*colors.length)], velX, velY, 0, (Math.random()-0.5)*0.1));
                }
                active = true;
                if (animationId) cancelAnimationFrame(animationId);
                animationId = requestAnimationFrame(animateConfetti);
                setTimeout(() => { active = false; }, 1300);
                setTimeout(() => { if(animationId) cancelAnimationFrame(animationId); animationId=null; ctx.clearRect(0,0,width,height); active=false; }, 1800);
              }
            }, i*300);
          }
        }
      }, 400);
    });
  })();
</script>
</body>
</html>
