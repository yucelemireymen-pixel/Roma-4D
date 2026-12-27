```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#2b1d12">
    <title>Antik Roma 4D Arena</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Orbitron:wght@600;800&display=swap" rel="stylesheet">
    <style>
        * {
            user-select: none;
            -webkit-user-select: none;
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            width: 100vw;
            height: 100dvh;
            background-color: #2b1d12;
            font-family: 'Fredoka', sans-serif;
            color: #fef3c7;
            touch-action: none;
        }

        .font-orbitron {
            font-family: 'Orbitron', sans-serif;
        }

        #canvas-container {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100dvh;
            z-index: 1;
        }

        /* Ağır Çekim (4D Zaman) Efekti */
        #time-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 5;
            box-shadow: inset 0 0 120px rgba(56, 189, 248, 0);
            transition: box-shadow 0.25s ease, background-color 0.25s ease;
        }

        #time-overlay.active {
            background-color: rgba(14, 165, 233, 0.08);
            box-shadow: inset 0 0 140px rgba(56, 189, 248, 0.55);
        }

        .hud-card {
            background: rgba(28, 19, 12, 0.55);
            backdrop-filter: blur(6px);
            border: 1px solid rgba(245, 158, 11, 0.35);
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
        }

        .arcade-btn {
            background: linear-gradient(135deg, #d97706 0%, #991b1b 100%);
            box-shadow: 0 6px 0 #450a0a, 0 12px 24px rgba(217, 119, 6, 0.45);
            transition: all 0.12s ease;
        }

        .arcade-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 0 #450a0a, 0 16px 30px rgba(217, 119, 6, 0.6);
        }

        .arcade-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #450a0a, 0 4px 12px rgba(217, 119, 6, 0.35);
        }

        #crosshair {
            position: fixed;
            top: 50%;
            left: 50%;
            width: 32px;
            height: 32px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 20;
            transition: transform 0.08s ease;
        }

        #crosshair.recoil {
            transform: translate(-50%, -50%) scale(1.35);
        }

        /* Dokunmatik Hareket Joystick'i */
        #joystick-zone {
            position: fixed;
            left: 18px;
            bottom: 72px;
            width: 112px;
            height: 112px;
            border-radius: 9999px;
            background: rgba(28, 19, 12, 0.45);
            border: 1.5px solid rgba(245, 158, 11, 0.45);
            backdrop-filter: blur(5px);
            z-index: 35;
            touch-action: none;
        }

        #joystick-knob {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 44px;
            height: 44px;
            margin-left: -22px;
            margin-top: -22px;
            border-radius: 9999px;
            background: radial-gradient(circle at 30% 30%, #fbbf24, #b45309);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
            pointer-events: none;
            transition: transform 0.05s linear;
        }

        /* Dikey ekranda yatay mod uyarısı kapalı varsayılır; istenirse açılır */
        #rotate-prompt {
            display: none;
        }
    </style>
</head>
<body>

    <!-- Dikey Ekranda Yatay Mod Uyarısı -->
    <div id="rotate-prompt" class="fixed inset-0 z-50 flex-col items-center justify-center p-6 text-center bg-stone-950/90 backdrop-blur-md">
        <div class="text-4xl mb-2">🔄</div>
        <p class="text-amber-100 text-sm mb-4">Yatay ekran önerilir</p>
        <button id="continue-portrait-btn" class="hud-card rounded-xl px-5 py-2 text-xs font-orbitron font-bold text-amber-300">
            DEVAM
        </button>
    </div>

    <!-- 3D Sahne Konteyneri -->
    <div id="canvas-container"></div>

    <!-- 4D Zaman Yavaşlatma Ekran Efekti -->
    <div id="time-overlay"></div>

    <!-- Nişangah -->
    <div id="crosshair">
        <svg viewBox="0 0 100 100" width="100%" height="100%">
            <circle cx="50" cy="50" r="30" fill="none" stroke="#fef3c7" stroke-width="3.5" stroke-dasharray="14 10" opacity="0.85"/>
            <circle cx="50" cy="50" r="4.5" fill="#facc15"/>
        </svg>
    </div>

    <!-- Sadece Can ve 4D Zaman Göstergesi (Üst Çubuk/Buton Yok) -->
    <div class="fixed top-3 left-3 right-3 z-30 flex items-center justify-between gap-3 pointer-events-none">
        <div class="hud-card rounded-full px-3 py-1.5 flex items-center gap-2">
            <div class="w-20 sm:w-32 h-2.5 bg-stone-950/90 rounded-full overflow-hidden">
                <div id="hp-bar" class="h-full bg-gradient-to-r from-red-600 to-amber-400 transition-all duration-150" style="width: 100%"></div>
            </div>
        </div>
        <div class="hud-card rounded-full px-3 py-1.5 flex items-center gap-2">
            <div class="w-20 sm:w-32 h-2.5 bg-stone-950/90 rounded-full overflow-hidden">
                <div id="time-bar" class="h-full bg-gradient-to-r from-sky-400 to-indigo-400 transition-all duration-100" style="width: 100%"></div>
            </div>
        </div>
    </div>

    <!-- Gizli Skor/Dalga Referansları (UI'da Kalabalık Yapmaz) -->
    <span id="score-el" class="hidden">0</span>
    <span id="wave-el" class="hidden">1</span>

    <!-- Bölüm Geçiş Bildirimi (Kısa ve Sade) -->
    <div id="level-banner" class="fixed top-14 left-1/2 -translate-x-1/2 z-30 hidden pointer-events-none">
        <div class="hud-card rounded-2xl px-5 py-2 text-center">
            <div id="level-title-el" class="font-orbitron text-sm sm:text-base font-extrabold text-amber-300 tracking-wider">BÖLÜM 1 / 20</div>
            <div id="level-sub-el" class="text-[11px] sm:text-xs text-amber-100/85">Çaylak Arenası</div>
        </div>
    </div>

    <!-- Alt Aksiyon Butonları (Sadece Oyun İçi) -->
    <div id="ingame-controls" class="fixed bottom-3 left-0 right-0 z-30 px-3 hidden items-center justify-between pointer-events-none">
        <button id="time-btn" class="pointer-events-auto hud-card rounded-2xl px-4 py-2.5 text-xs sm:text-sm font-orbitron font-bold text-sky-300 border-sky-400/50 active:scale-95 transition">
            4D ZAMAN
        </button>

        <button id="fire-btn" class="pointer-events-auto hud-card rounded-2xl px-5 py-2.5 text-sm font-orbitron font-bold text-amber-300 border-amber-400/50 active:scale-95 transition">
            ATEŞ
        </button>
    </div>

    <!-- Dokunmatik Hareket Joystick'i (Sadece Oyun İçi) -->
    <div id="joystick-zone" class="hidden">
        <div id="joystick-knob"></div>
    </div>

    <!-- Sade Başlangıç Butonu (Sahne Tam Görünür) -->
    <div id="start-screen" class="fixed inset-0 z-40 flex items-end justify-center pb-14 sm:pb-16 pointer-events-none">
        <div class="text-center pointer-events-auto px-4">
            <h1 class="font-orbitron text-3xl sm:text-5xl font-extrabold text-amber-100 drop-shadow-[0_4px_18px_rgba(0,0,0,0.85)] tracking-wide mb-5">
                ROMA 4D
            </h1>
            <button id="start-btn" class="arcade-btn px-10 py-4 rounded-2xl font-orbitron text-lg sm:text-xl font-bold text-white tracking-wider cursor-pointer">
                OYNA
            </button>
        </div>
    </div>

    <!-- Sade Oyun Sonu Katmanı -->
    <div id="gameover-screen" class="fixed inset-0 z-40 hidden items-center justify-center p-4 bg-stone-950/65 backdrop-blur-sm">
        <div class="hud-card max-w-xs w-full rounded-3xl p-6 text-center">
            <h2 class="font-orbitron text-2xl font-extrabold text-amber-200 mb-4">YENİLGİ</h2>
            <div class="grid grid-cols-2 gap-3 mb-5">
                <div class="bg-stone-950/70 rounded-2xl p-3">
                    <div class="text-[11px] text-amber-200/70 uppercase">Skor</div>
                    <div id="final-score" class="font-orbitron text-xl font-bold text-amber-300 mt-0.5">0</div>
                </div>
                <div class="bg-stone-950/70 rounded-2xl p-3">
                    <div class="text-[11px] text-amber-200/70 uppercase">Dalga</div>
                    <div id="final-wave" class="font-orbitron text-xl font-bold text-sky-300 mt-0.5">1</div>
                </div>
            </div>
            <button id="restart-btn" class="arcade-btn w-full py-3.5 rounded-2xl font-orbitron text-base font-bold text-white tracking-wider cursor-pointer">
                TEKRAR
            </button>
        </div>
    </div>

    <script>
        // --- Arayüz ve Oyun Durumu Değişkenleri ---
        const container = document.getElementById('canvas-container');
        const scoreEl = document.getElementById('score-el');
        const waveEl = document.getElementById('wave-el');
        const levelBanner = document.getElementById('level-banner');
        const levelTitleEl = document.getElementById('level-title-el');
        const levelSubEl = document.getElementById('level-sub-el');
        const hpBar = document.getElementById('hp-bar');
        const timeBar = document.getElementById('time-bar');
        const timeOverlay = document.getElementById('time-overlay');
        const crosshair = document.getElementById('crosshair');
        const ingameControls = document.getElementById('ingame-controls');
        const startScreen = document.getElementById('start-screen');
        const gameoverScreen = document.getElementById('gameover-screen');
        const finalScoreEl = document.getElementById('final-score');
        const finalWaveEl = document.getElementById('final-wave');
        const startBtn = document.getElementById('start-btn');
        const restartBtn = document.getElementById('restart-btn');
        const timeBtn = document.getElementById('time-btn');
        const fireBtn = document.getElementById('fire-btn');
        const joystickZone = document.getElementById('joystick-zone');
        const joystickKnob = document.getElementById('joystick-knob');
        const rotatePrompt = document.getElementById('rotate-prompt');
        const continuePortraitBtn = document.getElementById('continue-portrait-btn');

        // Oyun durumu ve kontrol değişkenleri
        let score = 0;
        let wave = 1;
        const maxLevels = 20;
        let hp = 200;
        let maxHp = 200;
        let timeEnergy = 100;
        let isPlaying = false;
        let isSlowMotion = false;
        let enemiesToSpawn = 5;
        let giantsToSpawn = 1;
        let spawnTimer = 0;
        let lastTime = performance.now();

        // 20 Farklı Zorlukta Bölüm Tanımları
        const levelPresets = [
            { name: 'Çaylak Arenası', enemies: 4, giants: 0, enemyHp: 2, giantHp: 6, speedMult: 0.85, spawnRate: 1.7, heal: 0 },
            { name: 'Bronz Kalkanlar', enemies: 5, giants: 1, enemyHp: 2, giantHp: 7, speedMult: 0.90, spawnRate: 1.6, heal: 25 },
            { name: 'Kum Fırtınası', enemies: 7, giants: 1, enemyHp: 2, giantHp: 8, speedMult: 0.96, spawnRate: 1.5, heal: 25 },
            { name: 'Demir Lejyon', enemies: 8, giants: 1, enemyHp: 3, giantHp: 9, speedMult: 1.02, spawnRate: 1.42, heal: 30 },
            { name: 'Devlerin Uyanışı', enemies: 7, giants: 2, enemyHp: 3, giantHp: 11, speedMult: 1.06, spawnRate: 1.38, heal: 35 },
            { name: 'Kızıl Gladyatörler', enemies: 10, giants: 1, enemyHp: 3, giantHp: 11, speedMult: 1.12, spawnRate: 1.30, heal: 30 },
            { name: 'Sütunlar Arasında', enemies: 11, giants: 2, enemyHp: 3, giantHp: 12, speedMult: 1.16, spawnRate: 1.24, heal: 35 },
            { name: 'Ağır Zırhlılar', enemies: 10, giants: 2, enemyHp: 4, giantHp: 14, speedMult: 1.20, spawnRate: 1.20, heal: 35 },
            { name: 'Kanlı Tribün', enemies: 13, giants: 2, enemyHp: 4, giantHp: 15, speedMult: 1.25, spawnRate: 1.14, heal: 40 },
            { name: 'İmparatorun Sınavı', enemies: 12, giants: 3, enemyHp: 4, giantHp: 17, speedMult: 1.30, spawnRate: 1.10, heal: 45 },
            { name: 'Zaman Bükücü', enemies: 14, giants: 2, enemyHp: 5, giantHp: 18, speedMult: 1.34, spawnRate: 1.05, heal: 35 },
            { name: 'Titan Yürüyüşü', enemies: 12, giants: 4, enemyHp: 5, giantHp: 20, speedMult: 1.38, spawnRate: 1.02, heal: 40 },
            { name: 'Fırtına Mızrakları', enemies: 16, giants: 3, enemyHp: 5, giantHp: 21, speedMult: 1.42, spawnRate: 0.96, heal: 40 },
            { name: 'Tunç Cehennemi', enemies: 17, giants: 3, enemyHp: 6, giantHp: 23, speedMult: 1.46, spawnRate: 0.92, heal: 45 },
            { name: 'Devler Birliği', enemies: 15, giants: 5, enemyHp: 6, giantHp: 25, speedMult: 1.50, spawnRate: 0.88, heal: 50 },
            { name: 'Karanlık Kolezyum', enemies: 19, giants: 4, enemyHp: 6, giantHp: 27, speedMult: 1.55, spawnRate: 0.84, heal: 45 },
            { name: 'Ölümsüz Muhafızlar', enemies: 21, giants: 4, enemyHp: 7, giantHp: 29, speedMult: 1.60, spawnRate: 0.80, heal: 50 },
            { name: 'Kıyamet Devleri', enemies: 18, giants: 6, enemyHp: 7, giantHp: 32, speedMult: 1.65, spawnRate: 0.76, heal: 55 },
            { name: 'Son Gladyatörler', enemies: 24, giants: 5, enemyHp: 8, giantHp: 35, speedMult: 1.72, spawnRate: 0.70, heal: 60 },
            { name: 'Roma 4D Efsanesi', enemies: 26, giants: 7, enemyHp: 9, giantHp: 40, speedMult: 1.80, spawnRate: 0.65, heal: 75 }
        ];

        function getLevelConfig(lvl) {
            const idx = Math.max(0, Math.min(levelPresets.length - 1, lvl - 1));
            return levelPresets[idx];
        }

        function showLevelBanner(lvl) {
            if (!levelBanner || !levelTitleEl || !levelSubEl) return;
            const cfg = getLevelConfig(lvl);
            levelTitleEl.textContent = `BÖLÜM ${lvl} / ${maxLevels}`;
            levelSubEl.textContent = `${cfg.name} • Hız x${cfg.speedMult.toFixed(2)}`;
            levelBanner.classList.remove('hidden');
            clearTimeout(showLevelBanner._timer);
            showLevelBanner._timer = setTimeout(() => {
                levelBanner.classList.add('hidden');
            }, 2200);
        }

        function createSandTexture() {
            const c = document.createElement('canvas');
            c.width = 512;
            c.height = 512;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#d4a36a';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 6500; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,195,0.14)' : 'rgba(90,55,25,0.14)';
                ctx.fillRect(x, y, 2, 2);
            }
            ctx.strokeStyle = 'rgba(130, 88, 42, 0.14)';
            ctx.lineWidth = 2;
            for (let y = 0; y < 512; y += 16) {
                ctx.beginPath();
                for (let x = 0; x <= 512; x += 16) {
                    const wy = y + Math.sin(x * 0.03 + y * 0.05) * 3;
                    if (x === 0) ctx.moveTo(x, wy);
                    else ctx.lineTo(x, wy);
                }
                ctx.stroke();
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(14, 14);
            return tex;
        }

        function createStoneTexture() {
            const c = document.createElement('canvas');
            c.width = 512;
            c.height = 512;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#d6bc98';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 6000; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,250,240,0.12)' : 'rgba(70,55,40,0.14)';
                ctx.fillRect(x, y, 3, 2);
            }
            ctx.strokeStyle = 'rgba(85, 65, 45, 0.28)';
            ctx.lineWidth = 2;
            for (let y = 0; y < 512; y += 64) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(512, y);
                ctx.stroke();
                const offset = (y / 64) % 2 === 0 ? 0 : 64;
                for (let x = offset; x < 512; x += 128) {
                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.lineTo(x, y + 64);
                    ctx.stroke();
                }
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(4, 2);
            return tex;
        }

        function createArmorTexture() {
            const c = document.createElement('canvas');
            c.width = 256;
            c.height = 256;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#8c3314';
            ctx.fillRect(0, 0, 256, 256);
            ctx.strokeStyle = 'rgba(255, 210, 140, 0.22)';
            ctx.lineWidth = 3;
            for (let y = 16; y < 256; y += 32) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(256, y);
                ctx.stroke();
            }
            for (let i = 0; i < 2500; i++) {
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,220,170,0.08)' : 'rgba(20,10,5,0.16)';
                ctx.fillRect(Math.random() * 256, Math.random() * 256, 2, 2);
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            return tex;
        }

        // Gerçekçi yüz dokusu (gözler, kaşlar, burun gölgesi, ağız ve ten gözenekleri)
        function createFaceTexture(baseHex = '#d49a72', hasBeard = false) {
            const c = document.createElement('canvas');
            c.width = 256;
            c.height = 256;
            const ctx = c.getContext('2d');

            ctx.fillStyle = baseHex;
            ctx.fillRect(0, 0, 256, 256);

            // Ten gözenekleri ve hafif ton farkları
            for (let i = 0; i < 2200; i++) {
                const x = Math.random() * 256;
                const y = Math.random() * 256;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,215,0.06)' : 'rgba(65,30,15,0.07)';
                ctx.fillRect(x, y, 2, 2);
            }

            // Ön yüz (x=128 civarı) için gözler, kaşlar, burun ve ağız
            const eyeY = 116;
            const leftEyeX = 96;
            const rightEyeX = 160;

            // Kaşlar
            ctx.strokeStyle = '#3b2314';
            ctx.lineWidth = 5;
            ctx.lineCap = 'round';
            ctx.beginPath();
            ctx.moveTo(leftEyeX - 16, eyeY - 14);
            ctx.lineTo(leftEyeX + 14, eyeY - 10);
            ctx.moveTo(rightEyeX - 14, eyeY - 10);
            ctx.lineTo(rightEyeX + 16, eyeY - 14);
            ctx.stroke();

            // Göz akları ve irisler
            [leftEyeX, rightEyeX].forEach((ex) => {
                ctx.fillStyle = '#f8fafc';
                ctx.beginPath();
                ctx.ellipse(ex, eyeY, 11, 6.5, 0, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#3b2416';
                ctx.beginPath();
                ctx.arc(ex, eyeY, 4.5, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#09090b';
                ctx.beg```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#2b1d12">
    <title>Antik Roma 4D Arena</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Orbitron:wght@600;800&display=swap" rel="stylesheet">
    <style>
        * {
            user-select: none;
            -webkit-user-select: none;
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            width: 100vw;
            height: 100dvh;
            background-color: #2b1d12;
            font-family: 'Fredoka', sans-serif;
            color: #fef3c7;
            touch-action: none;
        }

        .font-orbitron {
            font-family: 'Orbitron', sans-serif;
        }

        #canvas-container {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100dvh;
            z-index: 1;
        }

        /* Ağır Çekim (4D Zaman) Efekti */
        #time-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 5;
            box-shadow: inset 0 0 120px rgba(56, 189, 248, 0);
            transition: box-shadow 0.25s ease, background-color 0.25s ease;
        }

        #time-overlay.active {
            background-color: rgba(14, 165, 233, 0.08);
            box-shadow: inset 0 0 140px rgba(56, 189, 248, 0.55);
        }

        .hud-card {
            background: rgba(28, 19, 12, 0.55);
            backdrop-filter: blur(6px);
            border: 1px solid rgba(245, 158, 11, 0.35);
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
        }

        .arcade-btn {
            background: linear-gradient(135deg, #d97706 0%, #991b1b 100%);
            box-shadow: 0 6px 0 #450a0a, 0 12px 24px rgba(217, 119, 6, 0.45);
            transition: all 0.12s ease;
        }

        .arcade-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 0 #450a0a, 0 16px 30px rgba(217, 119, 6, 0.6);
        }

        .arcade-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #450a0a, 0 4px 12px rgba(217, 119, 6, 0.35);
        }

        #crosshair {
            position: fixed;
            top: 50%;
            left: 50%;
            width: 32px;
            height: 32px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 20;
            transition: transform 0.08s ease;
        }

        #crosshair.recoil {
            transform: translate(-50%, -50%) scale(1.35);
        }

        /* Dokunmatik Hareket Joystick'i */
        #joystick-zone {
            position: fixed;
            left: 18px;
            bottom: 72px;
            width: 112px;
            height: 112px;
            border-radius: 9999px;
            background: rgba(28, 19, 12, 0.45);
            border: 1.5px solid rgba(245, 158, 11, 0.45);
            backdrop-filter: blur(5px);
            z-index: 35;
            touch-action: none;
        }

        #joystick-knob {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 44px;
            height: 44px;
            margin-left: -22px;
            margin-top: -22px;
            border-radius: 9999px;
            background: radial-gradient(circle at 30% 30%, #fbbf24, #b45309);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
            pointer-events: none;
            transition: transform 0.05s linear;
        }

        /* Dikey ekranda yatay mod uyarısı kapalı varsayılır; istenirse açılır */
        #rotate-prompt {
            display: none;
        }
    </style>
</head>
<body>

    <!-- Dikey Ekranda Yatay Mod Uyarısı -->
    <div id="rotate-prompt" class="fixed inset-0 z-50 flex-col items-center justify-center p-6 text-center bg-stone-950/90 backdrop-blur-md">
        <div class="text-4xl mb-2">🔄</div>
        <p class="text-amber-100 text-sm mb-4">Yatay ekran önerilir</p>
        <button id="continue-portrait-btn" class="hud-card rounded-xl px-5 py-2 text-xs font-orbitron font-bold text-amber-300">
            DEVAM
        </button>
    </div>

    <!-- 3D Sahne Konteyneri -->
    <div id="canvas-container"></div>

    <!-- 4D Zaman Yavaşlatma Ekran Efekti -->
    <div id="time-overlay"></div>

    <!-- Nişangah -->
    <div id="crosshair">
        <svg viewBox="0 0 100 100" width="100%" height="100%">
            <circle cx="50" cy="50" r="30" fill="none" stroke="#fef3c7" stroke-width="3.5" stroke-dasharray="14 10" opacity="0.85"/>
            <circle cx="50" cy="50" r="4.5" fill="#facc15"/>
        </svg>
    </div>

    <!-- Sadece Can ve 4D Zaman Göstergesi (Üst Çubuk/Buton Yok) -->
    <div class="fixed top-3 left-3 right-3 z-30 flex items-center justify-between gap-3 pointer-events-none">
        <div class="hud-card rounded-full px-3 py-1.5 flex items-center gap-2">
            <div class="w-20 sm:w-32 h-2.5 bg-stone-950/90 rounded-full overflow-hidden">
                <div id="hp-bar" class="h-full bg-gradient-to-r from-red-600 to-amber-400 transition-all duration-150" style="width: 100%"></div>
            </div>
        </div>
        <div class="hud-card rounded-full px-3 py-1.5 flex items-center gap-2">
            <div class="w-20 sm:w-32 h-2.5 bg-stone-950/90 rounded-full overflow-hidden">
                <div id="time-bar" class="h-full bg-gradient-to-r from-sky-400 to-indigo-400 transition-all duration-100" style="width: 100%"></div>
            </div>
        </div>
    </div>

    <!-- Gizli Skor/Dalga Referansları (UI'da Kalabalık Yapmaz) -->
    <span id="score-el" class="hidden">0</span>
    <span id="wave-el" class="hidden">1</span>

    <!-- Bölüm Geçiş Bildirimi (Kısa ve Sade) -->
    <div id="level-banner" class="fixed top-14 left-1/2 -translate-x-1/2 z-30 hidden pointer-events-none">
        <div class="hud-card rounded-2xl px-5 py-2 text-center">
            <div id="level-title-el" class="font-orbitron text-sm sm:text-base font-extrabold text-amber-300 tracking-wider">BÖLÜM 1 / 20</div>
            <div id="level-sub-el" class="text-[11px] sm:text-xs text-amber-100/85">Çaylak Arenası</div>
        </div>
    </div>

    <!-- Alt Aksiyon Butonları (Sadece Oyun İçi) -->
    <div id="ingame-controls" class="fixed bottom-3 left-0 right-0 z-30 px-3 hidden items-center justify-between pointer-events-none">
        <button id="time-btn" class="pointer-events-auto hud-card rounded-2xl px-4 py-2.5 text-xs sm:text-sm font-orbitron font-bold text-sky-300 border-sky-400/50 active:scale-95 transition">
            4D ZAMAN
        </button>

        <button id="fire-btn" class="pointer-events-auto hud-card rounded-2xl px-5 py-2.5 text-sm font-orbitron font-bold text-amber-300 border-amber-400/50 active:scale-95 transition">
            ATEŞ
        </button>
    </div>

    <!-- Dokunmatik Hareket Joystick'i (Sadece Oyun İçi) -->
    <div id="joystick-zone" class="hidden">
        <div id="joystick-knob"></div>
    </div>

    <!-- Sade Başlangıç Butonu (Sahne Tam Görünür) -->
    <div id="start-screen" class="fixed inset-0 z-40 flex items-end justify-center pb-14 sm:pb-16 pointer-events-none">
        <div class="text-center pointer-events-auto px-4">
            <h1 class="font-orbitron text-3xl sm:text-5xl font-extrabold text-amber-100 drop-shadow-[0_4px_18px_rgba(0,0,0,0.85)] tracking-wide mb-5">
                ROMA 4D
            </h1>
            <button id="start-btn" class="arcade-btn px-10 py-4 rounded-2xl font-orbitron text-lg sm:text-xl font-bold text-white tracking-wider cursor-pointer">
                OYNA
            </button>
        </div>
    </div>

    <!-- Sade Oyun Sonu Katmanı -->
    <div id="gameover-screen" class="fixed inset-0 z-40 hidden items-center justify-center p-4 bg-stone-950/65 backdrop-blur-sm">
        <div class="hud-card max-w-xs w-full rounded-3xl p-6 text-center">
            <h2 class="font-orbitron text-2xl font-extrabold text-amber-200 mb-4">YENİLGİ</h2>
            <div class="grid grid-cols-2 gap-3 mb-5">
                <div class="bg-stone-950/70 rounded-2xl p-3">
                    <div class="text-[11px] text-amber-200/70 uppercase">Skor</div>
                    <div id="final-score" class="font-orbitron text-xl font-bold text-amber-300 mt-0.5">0</div>
                </div>
                <div class="bg-stone-950/70 rounded-2xl p-3">
                    <div class="text-[11px] text-amber-200/70 uppercase">Dalga</div>
                    <div id="final-wave" class="font-orbitron text-xl font-bold text-sky-300 mt-0.5">1</div>
                </div>
            </div>
            <button id="restart-btn" class="arcade-btn w-full py-3.5 rounded-2xl font-orbitron text-base font-bold text-white tracking-wider cursor-pointer">
                TEKRAR
            </button>
        </div>
    </div>

    <script>
        // --- Arayüz ve Oyun Durumu Değişkenleri ---
        const container = document.getElementById('canvas-container');
        const scoreEl = document.getElementById('score-el');
        const waveEl = document.getElementById('wave-el');
        const levelBanner = document.getElementById('level-banner');
        const levelTitleEl = document.getElementById('level-title-el');
        const levelSubEl = document.getElementById('level-sub-el');
        const hpBar = document.getElementById('hp-bar');
        const timeBar = document.getElementById('time-bar');
        const timeOverlay = document.getElementById('time-overlay');
        const crosshair = document.getElementById('crosshair');
        const ingameControls = document.getElementById('ingame-controls');
        const startScreen = document.getElementById('start-screen');
        const gameoverScreen = document.getElementById('gameover-screen');
        const finalScoreEl = document.getElementById('final-score');
        const finalWaveEl = document.getElementById('final-wave');
        const startBtn = document.getElementById('start-btn');
        const restartBtn = document.getElementById('restart-btn');
        const timeBtn = document.getElementById('time-btn');
        const fireBtn = document.getElementById('fire-btn');
        const joystickZone = document.getElementById('joystick-zone');
        const joystickKnob = document.getElementById('joystick-knob');
        const rotatePrompt = document.getElementById('rotate-prompt');
        const continuePortraitBtn = document.getElementById('continue-portrait-btn');

        // Oyun durumu ve kontrol değişkenleri
        let score = 0;
        let wave = 1;
        const maxLevels = 20;
        let hp = 200;
        let maxHp = 200;
        let timeEnergy = 100;
        let isPlaying = false;
        let isSlowMotion = false;
        let enemiesToSpawn = 5;
        let giantsToSpawn = 1;
        let spawnTimer = 0;
        let lastTime = performance.now();

        // 20 Farklı Zorlukta Bölüm Tanımları
        const levelPresets = [
            { name: 'Çaylak Arenası', enemies: 4, giants: 0, enemyHp: 2, giantHp: 6, speedMult: 0.85, spawnRate: 1.7, heal: 0 },
            { name: 'Bronz Kalkanlar', enemies: 5, giants: 1, enemyHp: 2, giantHp: 7, speedMult: 0.90, spawnRate: 1.6, heal: 25 },
            { name: 'Kum Fırtınası', enemies: 7, giants: 1, enemyHp: 2, giantHp: 8, speedMult: 0.96, spawnRate: 1.5, heal: 25 },
            { name: 'Demir Lejyon', enemies: 8, giants: 1, enemyHp: 3, giantHp: 9, speedMult: 1.02, spawnRate: 1.42, heal: 30 },
            { name: 'Devlerin Uyanışı', enemies: 7, giants: 2, enemyHp: 3, giantHp: 11, speedMult: 1.06, spawnRate: 1.38, heal: 35 },
            { name: 'Kızıl Gladyatörler', enemies: 10, giants: 1, enemyHp: 3, giantHp: 11, speedMult: 1.12, spawnRate: 1.30, heal: 30 },
            { name: 'Sütunlar Arasında', enemies: 11, giants: 2, enemyHp: 3, giantHp: 12, speedMult: 1.16, spawnRate: 1.24, heal: 35 },
            { name: 'Ağır Zırhlılar', enemies: 10, giants: 2, enemyHp: 4, giantHp: 14, speedMult: 1.20, spawnRate: 1.20, heal: 35 },
            { name: 'Kanlı Tribün', enemies: 13, giants: 2, enemyHp: 4, giantHp: 15, speedMult: 1.25, spawnRate: 1.14, heal: 40 },
            { name: 'İmparatorun Sınavı', enemies: 12, giants: 3, enemyHp: 4, giantHp: 17, speedMult: 1.30, spawnRate: 1.10, heal: 45 },
            { name: 'Zaman Bükücü', enemies: 14, giants: 2, enemyHp: 5, giantHp: 18, speedMult: 1.34, spawnRate: 1.05, heal: 35 },
            { name: 'Titan Yürüyüşü', enemies: 12, giants: 4, enemyHp: 5, giantHp: 20, speedMult: 1.38, spawnRate: 1.02, heal: 40 },
            { name: 'Fırtına Mızrakları', enemies: 16, giants: 3, enemyHp: 5, giantHp: 21, speedMult: 1.42, spawnRate: 0.96, heal: 40 },
            { name: 'Tunç Cehennemi', enemies: 17, giants: 3, enemyHp: 6, giantHp: 23, speedMult: 1.46, spawnRate: 0.92, heal: 45 },
            { name: 'Devler Birliği', enemies: 15, giants: 5, enemyHp: 6, giantHp: 25, speedMult: 1.50, spawnRate: 0.88, heal: 50 },
            { name: 'Karanlık Kolezyum', enemies: 19, giants: 4, enemyHp: 6, giantHp: 27, speedMult: 1.55, spawnRate: 0.84, heal: 45 },
            { name: 'Ölümsüz Muhafızlar', enemies: 21, giants: 4, enemyHp: 7, giantHp: 29, speedMult: 1.60, spawnRate: 0.80, heal: 50 },
            { name: 'Kıyamet Devleri', enemies: 18, giants: 6, enemyHp: 7, giantHp: 32, speedMult: 1.65, spawnRate: 0.76, heal: 55 },
            { name: 'Son Gladyatörler', enemies: 24, giants: 5, enemyHp: 8, giantHp: 35, speedMult: 1.72, spawnRate: 0.70, heal: 60 },
            { name: 'Roma 4D Efsanesi', enemies: 26, giants: 7, enemyHp: 9, giantHp: 40, speedMult: 1.80, spawnRate: 0.65, heal: 75 }
        ];

        function getLevelConfig(lvl) {
            const idx = Math.max(0, Math.min(levelPresets.length - 1, lvl - 1));
            return levelPresets[idx];
        }

        function showLevelBanner(lvl) {
            if (!levelBanner || !levelTitleEl || !levelSubEl) return;
            const cfg = getLevelConfig(lvl);
            levelTitleEl.textContent = `BÖLÜM ${lvl} / ${maxLevels}`;
            levelSubEl.textContent = `${cfg.name} • Hız x${cfg.speedMult.toFixed(2)}`;
            levelBanner.classList.remove('hidden');
            clearTimeout(showLevelBanner._timer);
            showLevelBanner._timer = setTimeout(() => {
                levelBanner.classList.add('hidden');
            }, 2200);
        }

        function createSandTexture() {
            const c = document.createElement('canvas');
            c.width = 512;
            c.height = 512;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#d4a36a';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 6500; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,195,0.14)' : 'rgba(90,55,25,0.14)';
                ctx.fillRect(x, y, 2, 2);
            }
            ctx.strokeStyle = 'rgba(130, 88, 42, 0.14)';
            ctx.lineWidth = 2;
            for (let y = 0; y < 512; y += 16) {
                ctx.beginPath();
                for (let x = 0; x <= 512; x += 16) {
                    const wy = y + Math.sin(x * 0.03 + y * 0.05) * 3;
                    if (x === 0) ctx.moveTo(x, wy);
                    else ctx.lineTo(x, wy);
                }
                ctx.stroke();
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(14, 14);
            return tex;
        }

        function createStoneTexture() {
            const c = document.createElement('canvas');
            c.width = 512;
            c.height = 512;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#d6bc98';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 6000; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,250,240,0.12)' : 'rgba(70,55,40,0.14)';
                ctx.fillRect(x, y, 3, 2);
            }
            ctx.strokeStyle = 'rgba(85, 65, 45, 0.28)';
            ctx.lineWidth = 2;
            for (let y = 0; y < 512; y += 64) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(512, y);
                ctx.stroke();
                const offset = (y / 64) % 2 === 0 ? 0 : 64;
                for (let x = offset; x < 512; x += 128) {
                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.lineTo(x, y + 64);
                    ctx.stroke();
                }
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(4, 2);
            return tex;
        }

        function createArmorTexture() {
            const c = document.createElement('canvas');
            c.width = 256;
            c.height = 256;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#8c3314';
            ctx.fillRect(0, 0, 256, 256);
            ctx.strokeStyle = 'rgba(255, 210, 140, 0.22)';
            ctx.lineWidth = 3;
            for (let y = 16; y < 256; y += 32) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(256, y);
                ctx.stroke();
            }
            for (let i = 0; i < 2500; i++) {
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,220,170,0.08)' : 'rgba(20,10,5,0.16)';
                ctx.fillRect(Math.random() * 256, Math.random() * 256, 2, 2);
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            return tex;
        }

        // Gerçekçi yüz dokusu (gözler, kaşlar, burun gölgesi, ağız ve ten gözenekleri)
        function createFaceTexture(baseHex = '#d49a72', hasBeard = false) {
            const c = document.createElement('canvas');
            c.width = 256;
            c.height = 256;
            const ctx = c.getContext('2d');

            ctx.fillStyle = baseHex;
            ctx.fillRect(0, 0, 256, 256);

            // Ten gözenekleri ve hafif ton farkları
            for (let i = 0; i < 2200; i++) {
                const x = Math.random() * 256;
                const y = Math.random() * 256;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,215,0.06)' : 'rgba(65,30,15,0.07)';
                ctx.fillRect(x, y, 2, 2);
            }

            // Ön yüz (x=128 civarı) için gözler, kaşlar, burun ve ağız
            const eyeY = 116;
            const leftEyeX = 96;
            const rightEyeX = 160;

            // Kaşlar
            ctx.strokeStyle = '#3b2314';
            ctx.lineWidth = 5;
            ctx.lineCap = 'round';
            ctx.beginPath();
            ctx.moveTo(leftEyeX - 16, eyeY - 14);
            ctx.lineTo(leftEyeX + 14, eyeY - 10);
            ctx.moveTo(rightEyeX - 14, eyeY - 10);
            ctx.lineTo(rightEyeX + 16, eyeY - 14);
            ctx.stroke();

            // Göz akları ve irisler
            [leftEyeX, rightEyeX].forEach((ex) => {
                ctx.fillStyle = '#f8fafc';
                ctx.beginPath();
                ctx.ellipse(ex, eyeY, 11, 6.5, 0, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#3b2416';
                ctx.beginPath();
                ctx.arc(ex, eyeY, 4.5, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#09090b';
                ctx.beg```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#2b1d12">
    <title>Antik Roma 4D Arena</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Orbitron:wght@600;800&display=swap" rel="stylesheet">
    <style>
        * {
            user-select: none;
            -webkit-user-select: none;
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            width: 100vw;
            height: 100dvh;
            background-color: #2b1d12;
            font-family: 'Fredoka', sans-serif;
            color: #fef3c7;
            touch-action: none;
        }

        .font-orbitron {
            font-family: 'Orbitron', sans-serif;
        }

        #canvas-container {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100dvh;
            z-index: 1;
        }

        /* Ağır Çekim (4D Zaman) Efekti */
        #time-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 5;
            box-shadow: inset 0 0 120px rgba(56, 189, 248, 0);
            transition: box-shadow 0.25s ease, background-color 0.25s ease;
        }

        #time-overlay.active {
            background-color: rgba(14, 165, 233, 0.08);
            box-shadow: inset 0 0 140px rgba(56, 189, 248, 0.55);
        }

        .hud-card {
            background: rgba(28, 19, 12, 0.55);
            backdrop-filter: blur(6px);
            border: 1px solid rgba(245, 158, 11, 0.35);
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
        }

        .arcade-btn {
            background: linear-gradient(135deg, #d97706 0%, #991b1b 100%);
            box-shadow: 0 6px 0 #450a0a, 0 12px 24px rgba(217, 119, 6, 0.45);
            transition: all 0.12s ease;
        }

        .arcade-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 0 #450a0a, 0 16px 30px rgba(217, 119, 6, 0.6);
        }

        .arcade-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #450a0a, 0 4px 12px rgba(217, 119, 6, 0.35);
        }

        #crosshair {
            position: fixed;
            top: 50%;
            left: 50%;
            width: 32px;
            height: 32px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 20;
            transition: transform 0.08s ease;
        }

        #crosshair.recoil {
            transform: translate(-50%, -50%) scale(1.35);
        }

        /* Dokunmatik Hareket Joystick'i */
        #joystick-zone {
            position: fixed;
            left: 18px;
            bottom: 72px;
            width: 112px;
            height: 112px;
            border-radius: 9999px;
            background: rgba(28, 19, 12, 0.45);
            border: 1.5px solid rgba(245, 158, 11, 0.45);
            backdrop-filter: blur(5px);
            z-index: 35;
            touch-action: none;
        }

        #joystick-knob {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 44px;
            height: 44px;
            margin-left: -22px;
            margin-top: -22px;
            border-radius: 9999px;
            background: radial-gradient(circle at 30% 30%, #fbbf24, #b45309);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
            pointer-events: none;
            transition: transform 0.05s linear;
        }

        /* Dikey ekranda yatay mod uyarısı kapalı varsayılır; istenirse açılır */
        #rotate-prompt {
            display: none;
        }
    </style>
</head>
<body>

    <!-- Dikey Ekranda Yatay Mod Uyarısı -->
    <div id="rotate-prompt" class="fixed inset-0 z-50 flex-col items-center justify-center p-6 text-center bg-stone-950/90 backdrop-blur-md">
        <div class="text-4xl mb-2">🔄</div>
        <p class="text-amber-100 text-sm mb-4">Yatay ekran önerilir</p>
        <button id="continue-portrait-btn" class="hud-card rounded-xl px-5 py-2 text-xs font-orbitron font-bold text-amber-300">
            DEVAM
        </button>
    </div>

    <!-- 3D Sahne Konteyneri -->
    <div id="canvas-container"></div>

    <!-- 4D Zaman Yavaşlatma Ekran Efekti -->
    <div id="time-overlay"></div>

    <!-- Nişangah -->
    <div id="crosshair">
        <svg viewBox="0 0 100 100" width="100%" height="100%">
            <circle cx="50" cy="50" r="30" fill="none" stroke="#fef3c7" stroke-width="3.5" stroke-dasharray="14 10" opacity="0.85"/>
            <circle cx="50" cy="50" r="4.5" fill="#facc15"/>
        </svg>
    </div>

    <!-- Sadece Can ve 4D Zaman Göstergesi (Üst Çubuk/Buton Yok) -->
    <div class="fixed top-3 left-3 right-3 z-30 flex items-center justify-between gap-3 pointer-events-none">
        <div class="hud-card rounded-full px-3 py-1.5 flex items-center gap-2">
            <div class="w-20 sm:w-32 h-2.5 bg-stone-950/90 rounded-full overflow-hidden">
                <div id="hp-bar" class="h-full bg-gradient-to-r from-red-600 to-amber-400 transition-all duration-150" style="width: 100%"></div>
            </div>
        </div>
        <div class="hud-card rounded-full px-3 py-1.5 flex items-center gap-2">
            <div class="w-20 sm:w-32 h-2.5 bg-stone-950/90 rounded-full overflow-hidden">
                <div id="time-bar" class="h-full bg-gradient-to-r from-sky-400 to-indigo-400 transition-all duration-100" style="width: 100%"></div>
            </div>
        </div>
    </div>

    <!-- Gizli Skor/Dalga Referansları (UI'da Kalabalık Yapmaz) -->
    <span id="score-el" class="hidden">0</span>
    <span id="wave-el" class="hidden">1</span>

    <!-- Bölüm Geçiş Bildirimi (Kısa ve Sade) -->
    <div id="level-banner" class="fixed top-14 left-1/2 -translate-x-1/2 z-30 hidden pointer-events-none">
        <div class="hud-card rounded-2xl px-5 py-2 text-center">
            <div id="level-title-el" class="font-orbitron text-sm sm:text-base font-extrabold text-amber-300 tracking-wider">BÖLÜM 1 / 20</div>
            <div id="level-sub-el" class="text-[11px] sm:text-xs text-amber-100/85">Çaylak Arenası</div>
        </div>
    </div>

    <!-- Alt Aksiyon Butonları (Sadece Oyun İçi) -->
    <div id="ingame-controls" class="fixed bottom-3 left-0 right-0 z-30 px-3 hidden items-center justify-between pointer-events-none">
        <button id="time-btn" class="pointer-events-auto hud-card rounded-2xl px-4 py-2.5 text-xs sm:text-sm font-orbitron font-bold text-sky-300 border-sky-400/50 active:scale-95 transition">
            4D ZAMAN
        </button>

        <button id="fire-btn" class="pointer-events-auto hud-card rounded-2xl px-5 py-2.5 text-sm font-orbitron font-bold text-amber-300 border-amber-400/50 active:scale-95 transition">
            ATEŞ
        </button>
    </div>

    <!-- Dokunmatik Hareket Joystick'i (Sadece Oyun İçi) -->
    <div id="joystick-zone" class="hidden">
        <div id="joystick-knob"></div>
    </div>

    <!-- Sade Başlangıç Butonu (Sahne Tam Görünür) -->
    <div id="start-screen" class="fixed inset-0 z-40 flex items-end justify-center pb-14 sm:pb-16 pointer-events-none">
        <div class="text-center pointer-events-auto px-4">
            <h1 class="font-orbitron text-3xl sm:text-5xl font-extrabold text-amber-100 drop-shadow-[0_4px_18px_rgba(0,0,0,0.85)] tracking-wide mb-5">
                ROMA 4D
            </h1>
            <button id="start-btn" class="arcade-btn px-10 py-4 rounded-2xl font-orbitron text-lg sm:text-xl font-bold text-white tracking-wider cursor-pointer">
                OYNA
            </button>
        </div>
    </div>

    <!-- Sade Oyun Sonu Katmanı -->
    <div id="gameover-screen" class="fixed inset-0 z-40 hidden items-center justify-center p-4 bg-stone-950/65 backdrop-blur-sm">
        <div class="hud-card max-w-xs w-full rounded-3xl p-6 text-center">
            <h2 class="font-orbitron text-2xl font-extrabold text-amber-200 mb-4">YENİLGİ</h2>
            <div class="grid grid-cols-2 gap-3 mb-5">
                <div class="bg-stone-950/70 rounded-2xl p-3">
                    <div class="text-[11px] text-amber-200/70 uppercase">Skor</div>
                    <div id="final-score" class="font-orbitron text-xl font-bold text-amber-300 mt-0.5">0</div>
                </div>
                <div class="bg-stone-950/70 rounded-2xl p-3">
                    <div class="text-[11px] text-amber-200/70 uppercase">Dalga</div>
                    <div id="final-wave" class="font-orbitron text-xl font-bold text-sky-300 mt-0.5">1</div>
                </div>
            </div>
            <button id="restart-btn" class="arcade-btn w-full py-3.5 rounded-2xl font-orbitron text-base font-bold text-white tracking-wider cursor-pointer">
                TEKRAR
            </button>
        </div>
    </div>

    <script>
        // --- Arayüz ve Oyun Durumu Değişkenleri ---
        const container = document.getElementById('canvas-container');
        const scoreEl = document.getElementById('score-el');
        const waveEl = document.getElementById('wave-el');
        const levelBanner = document.getElementById('level-banner');
        const levelTitleEl = document.getElementById('level-title-el');
        const levelSubEl = document.getElementById('level-sub-el');
        const hpBar = document.getElementById('hp-bar');
        const timeBar = document.getElementById('time-bar');
        const timeOverlay = document.getElementById('time-overlay');
        const crosshair = document.getElementById('crosshair');
        const ingameControls = document.getElementById('ingame-controls');
        const startScreen = document.getElementById('start-screen');
        const gameoverScreen = document.getElementById('gameover-screen');
        const finalScoreEl = document.getElementById('final-score');
        const finalWaveEl = document.getElementById('final-wave');
        const startBtn = document.getElementById('start-btn');
        const restartBtn = document.getElementById('restart-btn');
        const timeBtn = document.getElementById('time-btn');
        const fireBtn = document.getElementById('fire-btn');
        const joystickZone = document.getElementById('joystick-zone');
        const joystickKnob = document.getElementById('joystick-knob');
        const rotatePrompt = document.getElementById('rotate-prompt');
        const continuePortraitBtn = document.getElementById('continue-portrait-btn');

        // Oyun durumu ve kontrol değişkenleri
        let score = 0;
        let wave = 1;
        const maxLevels = 20;
        let hp = 200;
        let maxHp = 200;
        let timeEnergy = 100;
        let isPlaying = false;
        let isSlowMotion = false;
        let enemiesToSpawn = 5;
        let giantsToSpawn = 1;
        let spawnTimer = 0;
        let lastTime = performance.now();

        // 20 Farklı Zorlukta Bölüm Tanımları
        const levelPresets = [
            { name: 'Çaylak Arenası', enemies: 4, giants: 0, enemyHp: 2, giantHp: 6, speedMult: 0.85, spawnRate: 1.7, heal: 0 },
            { name: 'Bronz Kalkanlar', enemies: 5, giants: 1, enemyHp: 2, giantHp: 7, speedMult: 0.90, spawnRate: 1.6, heal: 25 },
            { name: 'Kum Fırtınası', enemies: 7, giants: 1, enemyHp: 2, giantHp: 8, speedMult: 0.96, spawnRate: 1.5, heal: 25 },
            { name: 'Demir Lejyon', enemies: 8, giants: 1, enemyHp: 3, giantHp: 9, speedMult: 1.02, spawnRate: 1.42, heal: 30 },
            { name: 'Devlerin Uyanışı', enemies: 7, giants: 2, enemyHp: 3, giantHp: 11, speedMult: 1.06, spawnRate: 1.38, heal: 35 },
            { name: 'Kızıl Gladyatörler', enemies: 10, giants: 1, enemyHp: 3, giantHp: 11, speedMult: 1.12, spawnRate: 1.30, heal: 30 },
            { name: 'Sütunlar Arasında', enemies: 11, giants: 2, enemyHp: 3, giantHp: 12, speedMult: 1.16, spawnRate: 1.24, heal: 35 },
            { name: 'Ağır Zırhlılar', enemies: 10, giants: 2, enemyHp: 4, giantHp: 14, speedMult: 1.20, spawnRate: 1.20, heal: 35 },
            { name: 'Kanlı Tribün', enemies: 13, giants: 2, enemyHp: 4, giantHp: 15, speedMult: 1.25, spawnRate: 1.14, heal: 40 },
            { name: 'İmparatorun Sınavı', enemies: 12, giants: 3, enemyHp: 4, giantHp: 17, speedMult: 1.30, spawnRate: 1.10, heal: 45 },
            { name: 'Zaman Bükücü', enemies: 14, giants: 2, enemyHp: 5, giantHp: 18, speedMult: 1.34, spawnRate: 1.05, heal: 35 },
            { name: 'Titan Yürüyüşü', enemies: 12, giants: 4, enemyHp: 5, giantHp: 20, speedMult: 1.38, spawnRate: 1.02, heal: 40 },
            { name: 'Fırtına Mızrakları', enemies: 16, giants: 3, enemyHp: 5, giantHp: 21, speedMult: 1.42, spawnRate: 0.96, heal: 40 },
            { name: 'Tunç Cehennemi', enemies: 17, giants: 3, enemyHp: 6, giantHp: 23, speedMult: 1.46, spawnRate: 0.92, heal: 45 },
            { name: 'Devler Birliği', enemies: 15, giants: 5, enemyHp: 6, giantHp: 25, speedMult: 1.50, spawnRate: 0.88, heal: 50 },
            { name: 'Karanlık Kolezyum', enemies: 19, giants: 4, enemyHp: 6, giantHp: 27, speedMult: 1.55, spawnRate: 0.84, heal: 45 },
            { name: 'Ölümsüz Muhafızlar', enemies: 21, giants: 4, enemyHp: 7, giantHp: 29, speedMult: 1.60, spawnRate: 0.80, heal: 50 },
            { name: 'Kıyamet Devleri', enemies: 18, giants: 6, enemyHp: 7, giantHp: 32, speedMult: 1.65, spawnRate: 0.76, heal: 55 },
            { name: 'Son Gladyatörler', enemies: 24, giants: 5, enemyHp: 8, giantHp: 35, speedMult: 1.72, spawnRate: 0.70, heal: 60 },
            { name: 'Roma 4D Efsanesi', enemies: 26, giants: 7, enemyHp: 9, giantHp: 40, speedMult: 1.80, spawnRate: 0.65, heal: 75 }
        ];

        function getLevelConfig(lvl) {
            const idx = Math.max(0, Math.min(levelPresets.length - 1, lvl - 1));
            return levelPresets[idx];
        }

        function showLevelBanner(lvl) {
            if (!levelBanner || !levelTitleEl || !levelSubEl) return;
            const cfg = getLevelConfig(lvl);
            levelTitleEl.textContent = `BÖLÜM ${lvl} / ${maxLevels}`;
            levelSubEl.textContent = `${cfg.name} • Hız x${cfg.speedMult.toFixed(2)}`;
            levelBanner.classList.remove('hidden');
            clearTimeout(showLevelBanner._timer);
            showLevelBanner._timer = setTimeout(() => {
                levelBanner.classList.add('hidden');
            }, 2200);
        }

        function createSandTexture() {
            const c = document.createElement('canvas');
            c.width = 512;
            c.height = 512;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#d4a36a';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 6500; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,195,0.14)' : 'rgba(90,55,25,0.14)';
                ctx.fillRect(x, y, 2, 2);
            }
            ctx.strokeStyle = 'rgba(130, 88, 42, 0.14)';
            ctx.lineWidth = 2;
            for (let y = 0; y < 512; y += 16) {
                ctx.beginPath();
                for (let x = 0; x <= 512; x += 16) {
                    const wy = y + Math.sin(x * 0.03 + y * 0.05) * 3;
                    if (x === 0) ctx.moveTo(x, wy);
                    else ctx.lineTo(x, wy);
                }
                ctx.stroke();
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(14, 14);
            return tex;
        }

        function createStoneTexture() {
            const c = document.createElement('canvas');
            c.width = 512;
            c.height = 512;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#d6bc98';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 6000; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,250,240,0.12)' : 'rgba(70,55,40,0.14)';
                ctx.fillRect(x, y, 3, 2);
            }
            ctx.strokeStyle = 'rgba(85, 65, 45, 0.28)';
            ctx.lineWidth = 2;
            for (let y = 0; y < 512; y += 64) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(512, y);
                ctx.stroke();
                const offset = (y / 64) % 2 === 0 ? 0 : 64;
                for (let x = offset; x < 512; x += 128) {
                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.lineTo(x, y + 64);
                    ctx.stroke();
                }
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(4, 2);
            return tex;
        }

        function createArmorTexture() {
            const c = document.createElement('canvas');
            c.width = 256;
            c.height = 256;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#8c3314';
            ctx.fillRect(0, 0, 256, 256);
            ctx.strokeStyle = 'rgba(255, 210, 140, 0.22)';
            ctx.lineWidth = 3;
            for (let y = 16; y < 256; y += 32) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(256, y);
                ctx.stroke();
            }
            for (let i = 0; i < 2500; i++) {
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,220,170,0.08)' : 'rgba(20,10,5,0.16)';
                ctx.fillRect(Math.random() * 256, Math.random() * 256, 2, 2);
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            return tex;
        }

        // Gerçekçi yüz dokusu (gözler, kaşlar, burun gölgesi, ağız ve ten gözenekleri)
        function createFaceTexture(baseHex = '#d49a72', hasBeard = false) {
            const c = document.createElement('canvas');
            c.width = 256;
            c.height = 256;
            const ctx = c.getContext('2d');

            ctx.fillStyle = baseHex;
            ctx.fillRect(0, 0, 256, 256);

            // Ten gözenekleri ve hafif ton farkları
            for (let i = 0; i < 2200; i++) {
                const x = Math.random() * 256;
                const y = Math.random() * 256;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,215,0.06)' : 'rgba(65,30,15,0.07)';
                ctx.fillRect(x, y, 2, 2);
            }

            // Ön yüz (x=128 civarı) için gözler, kaşlar, burun ve ağız
            const eyeY = 116;
            const leftEyeX = 96;
            const rightEyeX = 160;

            // Kaşlar
            ctx.strokeStyle = '#3b2314';
            ctx.lineWidth = 5;
            ctx.lineCap = 'round';
            ctx.beginPath();
            ctx.moveTo(leftEyeX - 16, eyeY - 14);
            ctx.lineTo(leftEyeX + 14, eyeY - 10);
            ctx.moveTo(rightEyeX - 14, eyeY - 10);
            ctx.lineTo(rightEyeX + 16, eyeY - 14);
            ctx.stroke();

            // Göz akları ve irisler
            [leftEyeX, rightEyeX].forEach((ex) => {
                ctx.fillStyle = '#f8fafc';
                ctx.beginPath();
                ctx.ellipse(ex, eyeY, 11, 6.5, 0, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#3b2416';
                ctx.beginPath();
                ctx.arc(ex, eyeY, 4.5, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#09090b';
                ctx.beg```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#2b1d12">
    <title>Antik Roma 4D Arena</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Orbitron:wght@600;800&display=swap" rel="stylesheet">
    <style>
        * {
            user-select: none;
            -webkit-user-select: none;
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            width: 100vw;
            height: 100dvh;
            background-color: #2b1d12;
            font-family: 'Fredoka', sans-serif;
            color: #fef3c7;
            touch-action: none;
        }

        .font-orbitron {
            font-family: 'Orbitron', sans-serif;
        }

        #canvas-container {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100dvh;
            z-index: 1;
        }

        /* Ağır Çekim (4D Zaman) Efekti */
        #time-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 5;
            box-shadow: inset 0 0 120px rgba(56, 189, 248, 0);
            transition: box-shadow 0.25s ease, background-color 0.25s ease;
        }

        #time-overlay.active {
            background-color: rgba(14, 165, 233, 0.08);
            box-shadow: inset 0 0 140px rgba(56, 189, 248, 0.55);
        }

        .hud-card {
            background: rgba(28, 19, 12, 0.55);
            backdrop-filter: blur(6px);
            border: 1px solid rgba(245, 158, 11, 0.35);
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
        }

        .arcade-btn {
            background: linear-gradient(135deg, #d97706 0%, #991b1b 100%);
            box-shadow: 0 6px 0 #450a0a, 0 12px 24px rgba(217, 119, 6, 0.45);
            transition: all 0.12s ease;
        }

        .arcade-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 0 #450a0a, 0 16px 30px rgba(217, 119, 6, 0.6);
        }

        .arcade-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #450a0a, 0 4px 12px rgba(217, 119, 6, 0.35);
        }

        #crosshair {
            position: fixed;
            top: 50%;
            left: 50%;
            width: 32px;
            height: 32px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 20;
            transition: transform 0.08s ease;
        }

        #crosshair.recoil {
            transform: translate(-50%, -50%) scale(1.35);
        }

        /* Dokunmatik Hareket Joystick'i */
        #joystick-zone {
            position: fixed;
            left: 18px;
            bottom: 72px;
            width: 112px;
            height: 112px;
            border-radius: 9999px;
            background: rgba(28, 19, 12, 0.45);
            border: 1.5px solid rgba(245, 158, 11, 0.45);
            backdrop-filter: blur(5px);
            z-index: 35;
            touch-action: none;
        }

        #joystick-knob {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 44px;
            height: 44px;
            margin-left: -22px;
            margin-top: -22px;
            border-radius: 9999px;
            background: radial-gradient(circle at 30% 30%, #fbbf24, #b45309);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
            pointer-events: none;
            transition: transform 0.05s linear;
        }

        /* Dikey ekranda yatay mod uyarısı kapalı varsayılır; istenirse açılır */
        #rotate-prompt {
            display: none;
        }
    </style>
</head>
<body>

    <!-- Dikey Ekranda Yatay Mod Uyarısı -->
    <div id="rotate-prompt" class="fixed inset-0 z-50 flex-col items-center justify-center p-6 text-center bg-stone-950/90 backdrop-blur-md">
        <div class="text-4xl mb-2">🔄</div>
        <p class="text-amber-100 text-sm mb-4">Yatay ekran önerilir</p>
        <button id="continue-portrait-btn" class="hud-card rounded-xl px-5 py-2 text-xs font-orbitron font-bold text-amber-300">
            DEVAM
        </button>
    </div>

    <!-- 3D Sahne Konteyneri -->
    <div id="canvas-container"></div>

    <!-- 4D Zaman Yavaşlatma Ekran Efekti -->
    <div id="time-overlay"></div>

    <!-- Nişangah -->
    <div id="crosshair">
        <svg viewBox="0 0 100 100" width="100%" height="100%">
            <circle cx="50" cy="50" r="30" fill="none" stroke="#fef3c7" stroke-width="3.5" stroke-dasharray="14 10" opacity="0.85"/>
            <circle cx="50" cy="50" r="4.5" fill="#facc15"/>
        </svg>
    </div>

    <!-- Sadece Can ve 4D Zaman Göstergesi (Üst Çubuk/Buton Yok) -->
    <div class="fixed top-3 left-3 right-3 z-30 flex items-center justify-between gap-3 pointer-events-none">
        <div class="hud-card rounded-full px-3 py-1.5 flex items-center gap-2">
            <div class="w-20 sm:w-32 h-2.5 bg-stone-950/90 rounded-full overflow-hidden">
                <div id="hp-bar" class="h-full bg-gradient-to-r from-red-600 to-amber-400 transition-all duration-150" style="width: 100%"></div>
            </div>
        </div>
        <div class="hud-card rounded-full px-3 py-1.5 flex items-center gap-2">
            <div class="w-20 sm:w-32 h-2.5 bg-stone-950/90 rounded-full overflow-hidden">
                <div id="time-bar" class="h-full bg-gradient-to-r from-sky-400 to-indigo-400 transition-all duration-100" style="width: 100%"></div>
            </div>
        </div>
    </div>

    <!-- Gizli Skor/Dalga Referansları (UI'da Kalabalık Yapmaz) -->
    <span id="score-el" class="hidden">0</span>
    <span id="wave-el" class="hidden">1</span>

    <!-- Bölüm Geçiş Bildirimi (Kısa ve Sade) -->
    <div id="level-banner" class="fixed top-14 left-1/2 -translate-x-1/2 z-30 hidden pointer-events-none">
        <div class="hud-card rounded-2xl px-5 py-2 text-center">
            <div id="level-title-el" class="font-orbitron text-sm sm:text-base font-extrabold text-amber-300 tracking-wider">BÖLÜM 1 / 20</div>
            <div id="level-sub-el" class="text-[11px] sm:text-xs text-amber-100/85">Çaylak Arenası</div>
        </div>
    </div>

    <!-- Alt Aksiyon Butonları (Sadece Oyun İçi) -->
    <div id="ingame-controls" class="fixed bottom-3 left-0 right-0 z-30 px-3 hidden items-center justify-between pointer-events-none">
        <button id="time-btn" class="pointer-events-auto hud-card rounded-2xl px-4 py-2.5 text-xs sm:text-sm font-orbitron font-bold text-sky-300 border-sky-400/50 active:scale-95 transition">
            4D ZAMAN
        </button>

        <button id="fire-btn" class="pointer-events-auto hud-card rounded-2xl px-5 py-2.5 text-sm font-orbitron font-bold text-amber-300 border-amber-400/50 active:scale-95 transition">
            ATEŞ
        </button>
    </div>

    <!-- Dokunmatik Hareket Joystick'i (Sadece Oyun İçi) -->
    <div id="joystick-zone" class="hidden">
        <div id="joystick-knob"></div>
    </div>

    <!-- Sade Başlangıç Butonu (Sahne Tam Görünür) -->
    <div id="start-screen" class="fixed inset-0 z-40 flex items-end justify-center pb-14 sm:pb-16 pointer-events-none">
        <div class="text-center pointer-events-auto px-4">
            <h1 class="font-orbitron text-3xl sm:text-5xl font-extrabold text-amber-100 drop-shadow-[0_4px_18px_rgba(0,0,0,0.85)] tracking-wide mb-5">
                ROMA 4D
            </h1>
            <button id="start-btn" class="arcade-btn px-10 py-4 rounded-2xl font-orbitron text-lg sm:text-xl font-bold text-white tracking-wider cursor-pointer">
                OYNA
            </button>
        </div>
    </div>

    <!-- Sade Oyun Sonu Katmanı -->
    <div id="gameover-screen" class="fixed inset-0 z-40 hidden items-center justify-center p-4 bg-stone-950/65 backdrop-blur-sm">
        <div class="hud-card max-w-xs w-full rounded-3xl p-6 text-center">
            <h2 class="font-orbitron text-2xl font-extrabold text-amber-200 mb-4">YENİLGİ</h2>
            <div class="grid grid-cols-2 gap-3 mb-5">
                <div class="bg-stone-950/70 rounded-2xl p-3">
                    <div class="text-[11px] text-amber-200/70 uppercase">Skor</div>
                    <div id="final-score" class="font-orbitron text-xl font-bold text-amber-300 mt-0.5">0</div>
                </div>
                <div class="bg-stone-950/70 rounded-2xl p-3">
                    <div class="text-[11px] text-amber-200/70 uppercase">Dalga</div>
                    <div id="final-wave" class="font-orbitron text-xl font-bold text-sky-300 mt-0.5">1</div>
                </div>
            </div>
            <button id="restart-btn" class="arcade-btn w-full py-3.5 rounded-2xl font-orbitron text-base font-bold text-white tracking-wider cursor-pointer">
                TEKRAR
            </button>
        </div>
    </div>

    <script>
        // --- Arayüz ve Oyun Durumu Değişkenleri ---
        const container = document.getElementById('canvas-container');
        const scoreEl = document.getElementById('score-el');
        const waveEl = document.getElementById('wave-el');
        const levelBanner = document.getElementById('level-banner');
        const levelTitleEl = document.getElementById('level-title-el');
        const levelSubEl = document.getElementById('level-sub-el');
        const hpBar = document.getElementById('hp-bar');
        const timeBar = document.getElementById('time-bar');
        const timeOverlay = document.getElementById('time-overlay');
        const crosshair = document.getElementById('crosshair');
        const ingameControls = document.getElementById('ingame-controls');
        const startScreen = document.getElementById('start-screen');
        const gameoverScreen = document.getElementById('gameover-screen');
        const finalScoreEl = document.getElementById('final-score');
        const finalWaveEl = document.getElementById('final-wave');
        const startBtn = document.getElementById('start-btn');
        const restartBtn = document.getElementById('restart-btn');
        const timeBtn = document.getElementById('time-btn');
        const fireBtn = document.getElementById('fire-btn');
        const joystickZone = document.getElementById('joystick-zone');
        const joystickKnob = document.getElementById('joystick-knob');
        const rotatePrompt = document.getElementById('rotate-prompt');
        const continuePortraitBtn = document.getElementById('continue-portrait-btn');

        // Oyun durumu ve kontrol değişkenleri
        let score = 0;
        let wave = 1;
        const maxLevels = 20;
        let hp = 200;
        let maxHp = 200;
        let timeEnergy = 100;
        let isPlaying = false;
        let isSlowMotion = false;
        let enemiesToSpawn = 5;
        let giantsToSpawn = 1;
        let spawnTimer = 0;
        let lastTime = performance.now();

        // 20 Farklı Zorlukta Bölüm Tanımları
        const levelPresets = [
            { name: 'Çaylak Arenası', enemies: 4, giants: 0, enemyHp: 2, giantHp: 6, speedMult: 0.85, spawnRate: 1.7, heal: 0 },
            { name: 'Bronz Kalkanlar', enemies: 5, giants: 1, enemyHp: 2, giantHp: 7, speedMult: 0.90, spawnRate: 1.6, heal: 25 },
            { name: 'Kum Fırtınası', enemies: 7, giants: 1, enemyHp: 2, giantHp: 8, speedMult: 0.96, spawnRate: 1.5, heal: 25 },
            { name: 'Demir Lejyon', enemies: 8, giants: 1, enemyHp: 3, giantHp: 9, speedMult: 1.02, spawnRate: 1.42, heal: 30 },
            { name: 'Devlerin Uyanışı', enemies: 7, giants: 2, enemyHp: 3, giantHp: 11, speedMult: 1.06, spawnRate: 1.38, heal: 35 },
            { name: 'Kızıl Gladyatörler', enemies: 10, giants: 1, enemyHp: 3, giantHp: 11, speedMult: 1.12, spawnRate: 1.30, heal: 30 },
            { name: 'Sütunlar Arasında', enemies: 11, giants: 2, enemyHp: 3, giantHp: 12, speedMult: 1.16, spawnRate: 1.24, heal: 35 },
            { name: 'Ağır Zırhlılar', enemies: 10, giants: 2, enemyHp: 4, giantHp: 14, speedMult: 1.20, spawnRate: 1.20, heal: 35 },
            { name: 'Kanlı Tribün', enemies: 13, giants: 2, enemyHp: 4, giantHp: 15, speedMult: 1.25, spawnRate: 1.14, heal: 40 },
            { name: 'İmparatorun Sınavı', enemies: 12, giants: 3, enemyHp: 4, giantHp: 17, speedMult: 1.30, spawnRate: 1.10, heal: 45 },
            { name: 'Zaman Bükücü', enemies: 14, giants: 2, enemyHp: 5, giantHp: 18, speedMult: 1.34, spawnRate: 1.05, heal: 35 },
            { name: 'Titan Yürüyüşü', enemies: 12, giants: 4, enemyHp: 5, giantHp: 20, speedMult: 1.38, spawnRate: 1.02, heal: 40 },
            { name: 'Fırtına Mızrakları', enemies: 16, giants: 3, enemyHp: 5, giantHp: 21, speedMult: 1.42, spawnRate: 0.96, heal: 40 },
            { name: 'Tunç Cehennemi', enemies: 17, giants: 3, enemyHp: 6, giantHp: 23, speedMult: 1.46, spawnRate: 0.92, heal: 45 },
            { name: 'Devler Birliği', enemies: 15, giants: 5, enemyHp: 6, giantHp: 25, speedMult: 1.50, spawnRate: 0.88, heal: 50 },
            { name: 'Karanlık Kolezyum', enemies: 19, giants: 4, enemyHp: 6, giantHp: 27, speedMult: 1.55, spawnRate: 0.84, heal: 45 },
            { name: 'Ölümsüz Muhafızlar', enemies: 21, giants: 4, enemyHp: 7, giantHp: 29, speedMult: 1.60, spawnRate: 0.80, heal: 50 },
            { name: 'Kıyamet Devleri', enemies: 18, giants: 6, enemyHp: 7, giantHp: 32, speedMult: 1.65, spawnRate: 0.76, heal: 55 },
            { name: 'Son Gladyatörler', enemies: 24, giants: 5, enemyHp: 8, giantHp: 35, speedMult: 1.72, spawnRate: 0.70, heal: 60 },
            { name: 'Roma 4D Efsanesi', enemies: 26, giants: 7, enemyHp: 9, giantHp: 40, speedMult: 1.80, spawnRate: 0.65, heal: 75 }
        ];

        function getLevelConfig(lvl) {
            const idx = Math.max(0, Math.min(levelPresets.length - 1, lvl - 1));
            return levelPresets[idx];
        }

        function showLevelBanner(lvl) {
            if (!levelBanner || !levelTitleEl || !levelSubEl) return;
            const cfg = getLevelConfig(lvl);
            levelTitleEl.textContent = `BÖLÜM ${lvl} / ${maxLevels}`;
            levelSubEl.textContent = `${cfg.name} • Hız x${cfg.speedMult.toFixed(2)}`;
            levelBanner.classList.remove('hidden');
            clearTimeout(showLevelBanner._timer);
            showLevelBanner._timer = setTimeout(() => {
                levelBanner.classList.add('hidden');
            }, 2200);
        }

        function createSandTexture() {
            const c = document.createElement('canvas');
            c.width = 512;
            c.height = 512;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#d4a36a';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 6500; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,195,0.14)' : 'rgba(90,55,25,0.14)';
                ctx.fillRect(x, y, 2, 2);
            }
            ctx.strokeStyle = 'rgba(130, 88, 42, 0.14)';
            ctx.lineWidth = 2;
            for (let y = 0; y < 512; y += 16) {
                ctx.beginPath();
                for (let x = 0; x <= 512; x += 16) {
                    const wy = y + Math.sin(x * 0.03 + y * 0.05) * 3;
                    if (x === 0) ctx.moveTo(x, wy);
                    else ctx.lineTo(x, wy);
                }
                ctx.stroke();
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(14, 14);
            return tex;
        }

        function createStoneTexture() {
            const c = document.createElement('canvas');
            c.width = 512;
            c.height = 512;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#d6bc98';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 6000; i++) {
                const x = Math.random() * 512;
                const y = Math.random() * 512;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,250,240,0.12)' : 'rgba(70,55,40,0.14)';
                ctx.fillRect(x, y, 3, 2);
            }
            ctx.strokeStyle = 'rgba(85, 65, 45, 0.28)';
            ctx.lineWidth = 2;
            for (let y = 0; y < 512; y += 64) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(512, y);
                ctx.stroke();
                const offset = (y / 64) % 2 === 0 ? 0 : 64;
                for (let x = offset; x < 512; x += 128) {
                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.lineTo(x, y + 64);
                    ctx.stroke();
                }
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(4, 2);
            return tex;
        }

        function createArmorTexture() {
            const c = document.createElement('canvas');
            c.width = 256;
            c.height = 256;
            const ctx = c.getContext('2d');
            ctx.fillStyle = '#8c3314';
            ctx.fillRect(0, 0, 256, 256);
            ctx.strokeStyle = 'rgba(255, 210, 140, 0.22)';
            ctx.lineWidth = 3;
            for (let y = 16; y < 256; y += 32) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(256, y);
                ctx.stroke();
            }
            for (let i = 0; i < 2500; i++) {
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,220,170,0.08)' : 'rgba(20,10,5,0.16)';
                ctx.fillRect(Math.random() * 256, Math.random() * 256, 2, 2);
            }
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            return tex;
        }

        // Gerçekçi yüz dokusu (gözler, kaşlar, burun gölgesi, ağız ve ten gözenekleri)
        function createFaceTexture(baseHex = '#d49a72', hasBeard = false) {
            const c = document.createElement('canvas');
            c.width = 256;
            c.height = 256;
            const ctx = c.getContext('2d');

            ctx.fillStyle = baseHex;
            ctx.fillRect(0, 0, 256, 256);

            // Ten gözenekleri ve hafif ton farkları
            for (let i = 0; i < 2200; i++) {
                const x = Math.random() * 256;
                const y = Math.random() * 256;
                ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,215,0.06)' : 'rgba(65,30,15,0.07)';
                ctx.fillRect(x, y, 2, 2);
            }

            // Ön yüz (x=128 civarı) için gözler, kaşlar, burun ve ağız
            const eyeY = 116;
            const leftEyeX = 96;
            const rightEyeX = 160;

            // Kaşlar
            ctx.strokeStyle = '#3b2314';
            ctx.lineWidth = 5;
            ctx.lineCap = 'round';
            ctx.beginPath();
            ctx.moveTo(leftEyeX - 16, eyeY - 14);
            ctx.lineTo(leftEyeX + 14, eyeY - 10);
            ctx.moveTo(rightEyeX - 14, eyeY - 10);
            ctx.lineTo(rightEyeX + 16, eyeY - 14);
            ctx.stroke();

            // Göz akları ve irisler
            [leftEyeX, rightEyeX].forEach((ex) => {
                ctx.fillStyle = '#f8fafc';
                ctx.beginPath();
                ctx.ellipse(ex, eyeY, 11, 6.5, 0, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#3b2416';
                ctx.beginPath();
                ctx.arc(ex, eyeY, 4.5, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#09090b';
                ctx.beg
