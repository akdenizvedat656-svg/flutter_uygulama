<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trivia Trigger - Bilgi Yarışması Shooter</title>
    <style>
        body { margin: 0; background: #111; color: #fff; font-family: Arial; display: flex; justify-content: center; align-items: center; height: 100vh; }
        canvas { border: 2px solid #444; background: linear-gradient(180deg, #87CEEB 0%, #98D8C8 100%); box-shadow: 0 0 20px rgba(0,255,0,0.5); }
        #ui { position: absolute; top: 10px; left: 10px; font-size: 24px; font-weight: bold; text-shadow: 2px 2px 4px #000; }
    </style>
</head>
<body>
    <div id="ui">
        <div>Puan: <span id="score">0</span></div>
        <div>Seviye: <span id="level">1</span></div>
        <div id="lives">Can: 3</div>
    </div>
    <canvas id="canvas" width="800" height="600"></canvas>
    <script>
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');
        const scoreEl = document.getElementById('score');
        const levelEl = document.getElementById('level');
        const livesEl = document.getElementById('lives');

        // Oyun Durumları
        let state = 'question'; // 'question', 'shooting', 'gameover'
        let score = 0;
        let level = 1;
        let lives = 3;
        let currentQ = 0;
        let shootTime = 0;
        let enemy = null;
        let bullets = [];
        let particles = [];

        // Sorular (Genel Kültür - Kaynak: Web trivia)
        const questions = [
            { q: "Türk adının geçtiği ilk Türkçe metin?", options: ["Moğol Yazıtları", "Çin Kitabeleri", "Orhun Yazıtları", "Göktürk Yazıtları"], ans: 2 },
            { q: "Sivas Kongresi'nde Atatürk'ün kurduğu gazete?", options: ["Hürriyet", "İrade-i Milliye", "Minber", "Vatan"], ans: 1 },
            { q: "Osmanlı'da ilk nüfus sayımı ne zaman?", options: ["1831", "1881-1893", "1900", "1927"], ans: 1 },
            { q: "Türkiye'nin başkenti?", options: ["İstanbul", "Ankara", "İzmir", "Bursa"], ans: 1 },
            { q: "Atatürk'ün doğduğu şehir?", options: ["Selanik", "Thessaloniki", "İstanbul", "Trabzon"], ans: 1 },
            { q: "Pi sayısı yaklaşık?", options: ["3.14", "2.71", "1.61", "4.00"], ans: 0 },
            { q: "Dünyanın en büyük okyanusu?", options: ["Atlantik", "Hint", "Pasifik", "Arktik"], ans: 2 },
            { q: "Türkiye'nin en yüksek dağı?", options: ["Ağrı", "Erciyes", "Uludağ", "Toros"], ans: 0 },
            { q: "Kurtuluş Savaşı'nda ilk zafer?", options: ["Sakarya", "İnönü", "Dumlupınar", "Çanakkale"], ans: 1 },
            { q: "DNA'nın harfleri?", options: ["ACTG", "ATCG", "AGCT", "CATG"], ans: 1 }
        ];

        // Puanlı Düşmanlar
        const enemyValues = [500, 1000, 5000];
        function spawnEnemy() {
            const val = enemyValues[(level - 1) % 3];
            enemy = { x: 800, y: Math.random() * 400 + 100, vx: -3 - level * 0.5, hp: val / 100, maxHp: val / 100, value: val, size: 20 + val / 500 };
        }

        // Mermi
        class Bullet {
            constructor(x, y, vx, vy) { this.x = x; this.y = y; this.vx = vx; this.vy = vy; this.life = 100; }
            update() { this.x += this.vx; this.y += this.vy; this.life--; }
            draw() { ctx.fillStyle = '#ff0'; ctx.beginPath(); ctx.arc(this.x, this.y, 4, 0, Math.PI*2); ctx.fill(); }
        }

        // Parçacık (Pro efekt)
        class Particle {
            constructor(x, y) { this.x = x; this.y = y; this.vx = (Math.random()-0.5)*10; this.vy = (Math.random()-0.5)*10; this.life = 30; this.color = `hsl(${Math.random()*60 + 20}, 100%, 50%)`; }
            update() { this.x += this.vx; this.y += this.vy; this.vy += 0.2; this.life--; }
            draw() { ctx.globalAlpha = this.life / 30; ctx.fillStyle = this.color; ctx.fillRect(this.x, this.y, 4, 4); ctx.globalAlpha = 1; }
        }

        // Input
        let mouse = { x: 0, y: 0 };
        canvas.addEventListener('mousemove', e => {
            const rect = canvas.getBoundingClientRect();
            mouse.x = e.clientX - rect.left;
            mouse.y = e.clientY - rect.top;
        });
        canvas.addEventListener('click', () => {
            if (state === 'shooting') {
                const dx = mouse.x - 200; // Player pos
                const dy = mouse.y - 500;
                const dist = Math.sqrt(dx*dx + dy*dy);
                bullets.push(new Bullet(200, 500, dx/dist * 15, dy/dist * 15));
                shootTime = 10; // Spin anim
            }
        });

        // UI Buttons for answers
        function drawButtons() {
            const q = questions[currentQ];
            const bw = 180, bh = 50, bx = 300;
            for (let i = 0; i < 4; i++) {
                ctx.fillStyle = '#4a90e2';
                ctx.fillRect(bx, 200 + i*60, bw, bh);
                ctx.fillStyle = '#fff';
                ctx.font = '20px Arial';
                ctx.textAlign = 'center';
                ctx.fillText(q.options[i], bx + bw/2, 230 + i*60);
                ctx.strokeStyle = '#fff';
                ctx.lineWidth = 2;
                ctx.strokeRect(bx, 200 + i*60, bw, bh);
            }
        }

        canvas.addEventListener('click', e => {
            if (state !== 'question') return;
            const rect = canvas.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const y = e.clientY - rect.top;
            const q = questions[currentQ];
            const bw = 180, bh = 50, bx = 300;
            for (let i = 0; i < 4; i++) {
                if (x > bx && x < bx + bw && y > 200 + i*60 && y < 250 + i*60) {
                    if (i === q.ans) {
                        // Doğru! Düşman spawn
                        spawnEnemy();
                        state = 'shooting';
                    } else {
                        lives--;
                        livesEl.textContent = `Can: ${lives}`;
                        if (lives <= 0) state = 'gameover';
                        else nextQuestion();
                    }
                    return;
                }
            }
        });

        function nextQuestion() {
            currentQ = (currentQ + 1) % questions.length;
            level = Math.floor(currentQ / 3) + 1;
            levelEl.textContent = level;
        }

        function update() {
            if (state === 'shooting') {
                // Enemy update
                if (enemy) {
                    enemy.x += enemy.vx;
                    enemy.y += Math.sin(Date.now() * 0.01) * 2; // Wiggle
                    if (enemy.x < -50) { lives--; livesEl.textContent = `Can: ${lives}`; state = lives > 0 ? 'question' : 'gameover'; nextQuestion(); }
                }

                // Bullets
                bullets = bullets.filter(b => {
                    b.update();
                    return b.life > 0 && b.x > 0 && b.x < 800 && b.y > 0 && b.y < 600;
                });

                // Collision
                bullets.forEach((b, bi) => {
                    if (enemy && Math.hypot(b.x - enemy.x, b.y - enemy.y) < enemy.size) {
                        enemy.hp--;
                        bullets.splice(bi, 1);
                        for (let i = 0; i < 5; i++) particles.push(new Particle(b.x, b.y));
                        if (enemy.hp <= 0) {
                            score += enemy.value;
                            scoreEl.textContent = score;
                            for (let i = 0; i < 20; i++) particles.push(new Particle(enemy.x, enemy.y));
                            nextQuestion();
                            state = 'question';
                            enemy = null;
                        }
                    }
                });

                // Particles
                particles = particles.filter(p => {
                    p.update();
                    return p.life > 0;
                });

                shootTime = Math.max(0, shootTime - 1);
            }
        }

        function draw() {
            ctx.clearRect(0, 0, 800, 600);

            // Background scroll (Johnny style)
            const bgOff = (Date.now() * 0.5) % 800;
            ctx.fillStyle = '#87CEEB'; ctx.fillRect(0, 0, 800, 600);
            ctx.fillStyle = '#228B22'; ctx.fillRect(0, 550, 800, 50); // Ground

            if (state === 'question') {
                const q = questions[currentQ];
                ctx.fillStyle = 'rgba(0,0,0,0.7)';
                ctx.fillRect(100, 50, 600, 450);
                ctx.fillStyle = '#fff';
                ctx.font = 'bold 28px Arial';
                ctx.textAlign = 'center';
                ctx.fillText(q.q, 400, 120);
                drawButtons();
            } else if (state === 'shooting') {
                // Player (Johnny style - center bottom, spin on shoot)
                ctx.save();
                ctx.translate(200, 500);
                if (shootTime > 0) {
                    ctx.rotate(shootTime * 0.3);
                    ctx.globalAlpha = 0.8;
                }
                ctx.fillStyle = '#ff4400';
                ctx.fillRect(-15, -15, 30, 30); // Body
                ctx.fillStyle = '#000';
                ctx.fillRect(-20, -25, 40, 10); // Gun
                ctx.restore();

                // Aim line
                ctx.strokeStyle = '#f00';
                ctx.lineWidth = 3;
                ctx.beginPath();
                ctx.moveTo(200, 500);
                ctx.lineTo(mouse.x, mouse.y);
                ctx.stroke();

                // Enemy
                if (enemy) {
                    ctx.fillStyle = `hsl(${120 - enemy.hp / enemy.maxHp * 120}, 100%, 50%)`;
                    ctx.beginPath();
                    ctx.arc(enemy.x, enemy.y, enemy.size, 0, Math.PI*2);
                    ctx.fill();
                    // HP bar
                    ctx.fillStyle = '#000';
                    ctx.fillRect(enemy.x - 25, enemy.y - 40, 50, 8);
                    ctx.fillStyle = '#f00';
                    ctx.fillRect(enemy.x - 25, enemy.y - 40, 50 * (enemy.hp / enemy.maxHp), 8);
                }

                // Bullets & Particles
                bullets.forEach(b => b.draw());
                particles.forEach(p => p.draw());
            } else if (state === 'gameover') {
                ctx.fillStyle = 'rgba(0,0,0,0.8)';
                ctx.fillRect(0, 0, 800, 600);
                ctx.fillStyle = '#fff';
                ctx.font = 'bold 48px Arial';
                ctx.textAlign = 'center';
                ctx.fillText('Oyun Bitti!', 400, 300);
                ctx.font = '32px Arial';
                ctx.fillText(`Puan: ${score}`, 400, 360);
                ctx.fillText('Yeniden Başlat: F5', 400, 420);
            }
        }

        function loop() {
            update();
            draw();
            requestAnimationFrame(loop);
        }

        // Başlat
        nextQuestion();
        loop();
    </script>
</body>
</html>
