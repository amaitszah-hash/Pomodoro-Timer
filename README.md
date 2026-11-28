# Pomodoro-Timer
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Whimsy Apple Pomodoro</title>
    <!-- Mengambil font gaya retro pixel art dari Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
    <style>
        :root {
            /* Color Palette Whimsy Apple */
            --bg-cream: #fdf8d5;
            --bg-grid: #f4eab3;
            --apple-red: #e83b5c;
            --apple-red-dark: #b52440;
            --apple-flesh: #fff7cf;
            --apple-flesh-shadow: #f5df96;
            --leaf-green: #8ac926;
            --leaf-green-dark: #5c9110;
            --stem-brown: #7a3e2e;
            --pink-accent: #ff9ebb;
            --text-dark: #5e2c35;
        }

        * {
            box-sizing: border-box;
            user-select: none;
        }

        body {
            margin: 0;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-family: 'Press Start 2P', monospace;
            color: var(--text-dark);
            background-color: var(--bg-cream);
            background-image: 
                linear-gradient(to right, var(--bg-grid) 2px, transparent 2px),
                linear-gradient(to bottom, var(--bg-grid) 2px, transparent 2px);
            background-size: 32px 32px;
            position: relative;
            overflow-x: hidden;
        }

        /* Dekorasi Pixel Melayang */
        .deco {
            position: absolute;
            pointer-events: none;
            z-index: 0;
            animation: float 3s ease-in-out infinite;
        }
        .deco-1 { top: 10%; left: 10%; width: 32px; animation-delay: 0s; }
        .deco-2 { top: 18%; right: 12%; width: 36px; animation-delay: 1s; }
        .deco-3 { bottom: 12%; left: 15%; width: 36px; animation-delay: 0.5s; }
        .deco-4 { bottom: 15%; right: 10%; width: 32px; animation-delay: 1.5s; }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-8px); }
        }

        .container {
            position: relative;
            z-index: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            max-width: 550px;
            width: 100%;
        }

        /* JUDUL UTAMA */
        h1 {
            font-size: 1.4rem;
            color: var(--apple-red);
            text-shadow: 3px 3px 0px #ffffff, 5px 5px 0px var(--pink-accent);
            margin-bottom: 24px;
            text-align: center;
            line-height: 1.4;
        }

        /* TOMBOL MODE */
        .mode-buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn-pixel {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.65rem;
            padding: 10px 14px;
            border: 4px solid var(--text-dark);
            background-color: #ffffff;
            color: var(--text-dark);
            cursor: pointer;
            box-shadow: 4px 4px 0px var(--text-dark);
            transition: transform 0.1s, box-shadow 0.1s;
        }

        .btn-pixel:active {
            transform: translate(3px, 3px);
            box-shadow: 1px 1px 0px var(--text-dark);
        }

        .mode-btn.active {
            background-color: var(--leaf-green);
            color: #ffffff;
            text-shadow: 2px 2px 0px var(--leaf-green-dark);
        }

        /* BAGIAN TENGAH: POTONGAN APEL PIXELATED */
        .apple-stage {
            position: relative;
            width: 340px;
            height: 340px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 5px 0 15px 0;
        }

        .pixel-apple-svg {
            width: 100%;
            height: 100%;
            image-rendering: pixelated;
            filter: drop-shadow(6px 6px 0px rgba(94, 44, 53, 0.15));
        }

        /* ANGKA TIMER DI DALAM POTONGAN APEL */
        .timer-display {
            position: absolute;
            top: 56%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 2.3rem;
            color: var(--text-dark);
            text-shadow: 3px 3px 0px #ffffff;
            letter-spacing: 2px;
        }

        /* TOMBOL KONTROL */
        .control-buttons {
            display: flex;
            gap: 14px;
            margin-bottom: 36px;
        }

        .btn-start {
            background-color: var(--apple-red);
            color: #ffffff;
            text-shadow: 2px 2px 0px var(--apple-red-dark);
        }
        .btn-pause {
            background-color: #ffd166;
            color: var(--text-dark);
        }
        .btn-reset {
            background-color: var(--pink-accent);
            color: var(--text-dark);
        }

        /* PROGRESS BAR */
        .progress-wrapper {
            width: 100%;
            max-width: 460px;
            margin-top: 8px;
            position: relative;
        }

        .progress-bar-container {
            width: 100%;
            height: 56px;
            border: 4px solid var(--text-dark);
            box-shadow: 4px 4px 0px var(--text-dark);
            /* Background awal: Garis diagonal pastel */
            background: repeating-linear-gradient(
                45deg,
                #fff7cf,
                #fff7cf 12px,
                #ffe3ec 12px,
                #ffe3ec 24px
            );
            position: relative;
            overflow: visible;
        }

        /* Bagian bar yang terisi (membawa pemandangan hutan sore) */
        .progress-fill {
            height: 100%;
            width: 0%;
            position: absolute;
            top: 0;
            left: 0;
            overflow: hidden;
            border-right: 4px solid var(--text-dark);
            transition: width 0.4s linear;
            z-index: 2;
        }

        /* SVG Pemandangan Hutan Sore */
        .forest-scenery {
            position: absolute;
            top: 0;
            left: 0;
            width: 452px; 
            height: 100%;
            display: block;
            image-rendering: pixelated;
        }

        /* KARAKTER APEL BERJALAN DI UJUNG PROGRESS BAR */
        .walking-apple {
            position: absolute;
            /* Mulai persis di kiri (0%) pada awal timer */
            left: 0%; 
            top: -28px;
            width: 42px;
            height: 42px;
            image-rendering: pixelated;
            pointer-events: none;
            z-index: 3;
            transition: left 0.4s linear; /* Bergerak mulus mengikuti waktu */
            filter: drop-shadow(2px 2px 0px rgba(94, 44, 53, 0.25));
            transform: translateX(-50%); /* Agar pas berada di tengah garis ujung progress */
        }

        .walking-apple.is-walking {
            animation: appleWalk 0.4s steps(2) infinite;
        }

        @keyframes appleWalk {
            0% { transform: translateX(-50%) translateY(0px) rotate(-6deg); }
            50% { transform: translateX(-50%) translateY(-4px) rotate(6deg); }
            100% { transform: translateX(-50%) translateY(0px) rotate(-6deg); }
        }

        @media (max-width: 450px) {
            h1 { font-size: 1.1rem; }
            .apple-stage { width: 280px; height: 280px; }
            .timer-display { font-size: 1.8rem; }
            .btn-pixel { font-size: 0.55rem; padding: 8px 10px; }
            .progress-bar-container { height: 48px; }
        }
    </style>
</head>
<body>

    <!-- Dekorasi Pixel Art di Latar Belakang -->
    <svg class="deco deco-1" viewBox="0 0 11 11" shape-rendering="crispEdges">
        <path fill="#8ac926" d="M5 0h1v2h1v2h2v1h2v1H9v1H7v2H6v2H5V9H4V7H2V6H0V5h2V4h2V2h1V0z"/>
        <path fill="#fdf8d5" d="M5 3h1v2h2v1H6v2H5V6H3V5h2V3z"/>
    </svg>
    <svg class="deco deco-2" viewBox="0 0 11 10" shape-rendering="crispEdges">
        <path fill="#ff9ebb" d="M2 0h2v1h1v1h1V1h1V0h2v1h1v1h1v3h-1v1H9v1H8v1H7v1H6v1H5V9H4V8H3V7H2V6H1V5H0V2h1V1h1V0z"/>
        <path fill="#ffffff" d="M2 2h1v1H2V2z"/>
    </svg>
    <svg class="deco deco-3" viewBox="0 0 11 11" shape-rendering="crispEdges">
        <path fill="#ffffff" d="M4 0h3v3h4v3H7v4H4V6H0V3h4V0z"/>
        <path fill="#ffd166" d="M4 4h3v3H4V4z"/>
    </svg>
    <svg class="deco deco-4" viewBox="0 0 11 11" shape-rendering="crispEdges">
        <path fill="#e83b5c" d="M5 0h1v2h1v2h2v1h2v1H9v1H7v2H6v2H5V9H4V7H2V6H0V5h2V4h2V2h1V0z"/>
        <path fill="#ffffff" d="M5 4h1v3H5V4zM4 5h3v1H4V5z"/>
    </svg>

    <div class="container">
        <!-- 1. JUDUL -->
        <h1>POMODORO TIMER</h1>

        <!-- 2. TOMBOL MODE -->
        <div class="mode-buttons">
            <button class="btn-pixel mode-btn active" onclick="setMode('pomodoro', this)">Pomodoro</button>
            <button class="btn-pixel mode-btn" onclick="setMode('short', this)">Short Break</button>
            <button class="btn-pixel mode-btn" onclick="setMode('long', this)">Long Break</button>
        </div>

        <!-- 3. POTONGAN APEL PIXEL ART DI TENGAH & ANGKA TIMER -->
        <div class="apple-stage">
            <svg class="pixel-apple-svg" viewBox="0 0 24 24" shape-rendering="crispEdges">
                <!-- Outline -->
                <path fill="#5e2c35" d="
                    M11 2h2v3h-2V2z
                    M5 2h4v1h2v1H9v1H5V4H4V3h1V2z
                    M4 6h4v1h2v1h4V7h2V6h4v1h2v2h1v7h-1v3h-1v2h-2v1h-3v1h-2v-1h-2v1H8v-1H5v-1H3v-2H2v-3H1V9h1V7h2V6z
                "/>
                <!-- Batang Apel -->
                <path fill="#7a3e2e" d="M11 2h2v4h-2V2z"/>
                <!-- Daun Hijau -->
                <path fill="#8ac926" d="M5 3h4v1h1v1H5V4H4V3h1z"/>
                <path fill="#b5e454" d="M6 3h2v1H6V3z"/>

                <!-- Kulit Merah Apel -->
                <path fill="#e83b5c" d="
                    M4 7h4v1h2v1h4V8h2V7h4v2h1v7h-1v3h-2v2h-3v1h-2v-1h-2v1H8v-1H5v-2H3v-3H2V9h1V7h1z
                "/>
                <!-- Kilau Pink -->
                <path fill="#ff9ebb" d="M3 9h1v3H3V9z"/>

                <!-- Daging Buah Apel -->
                <path fill="#fff7cf" d="
                    M5 8h3v1h2v1h4V9h2V8h3v1h1v7h-1v2h-2v2h-3v1h-1v-1h-2v1H9v-1H6v-2H4v-2H3V9h1V8h1z
                "/>
                <!-- Bayangan Daging Buah Apel -->
                <path fill="#f5df96" d="
                    M5 17h1v2h3v1h2v-1h2v1h3v-1h2v-2h1v1h-2v2h-3v1h-1v-1h-2v1H9v-1H6v-2H5v-1z
                "/>
            </svg>

            <!-- Angka Timer di dalam potongan apel -->
            <div class="timer-display" id="timer">25:00</div>
        </div>

        <!-- 4. TOMBOL START, PAUSE, RESET -->
        <div class="control-buttons">
            <button class="btn-pixel btn-start" onclick="startTimer()">Start</button>
            <button class="btn-pixel btn-pause" onclick="pauseTimer()">Pause</button>
            <button class="btn-pixel btn-reset" onclick="resetTimer()">Reset</button>
        </div>

        <!-- 5. PROGRESS BAR -->
        <div class="progress-wrapper">
            <div class="progress-bar-container">
                
                <!-- Area yang terisi (Hutan Sore) -->
                <div class="progress-fill" id="progress-fill">
                    <svg class="forest-scenery" viewBox="0 0 96 14" preserveAspectRatio="none" shape-rendering="crispEdges">
                        <rect x="0" y="0" width="96" height="3" fill="#ff9ebb"/>
                        <rect x="0" y="3" width="96" height="3" fill="#ffd166"/>
                        <rect x="0" y="6" width="96" height="4" fill="#fff7cf"/>
                        <path fill="#ffe3ec" d="M22 2h8v1h-8V2zm36 1h10v1H58V3zm18-1h7v1h-7V2z"/>
                        <path fill="#d49aa6" d="
                            M18 3h2v8h-2V3zm26 2h2v6h-2V5zm19-2h2v8h-2V3zm21 1h2v7h-2V4z
                        "/>
                        <path fill="#b5e454" d="
                            M0 8h16v3H0V8zm14-1h14v4H14V7zm16 1h18v3H30V8zm20-1h16v4H50V7zm18 1h28v3H68V8z
                        "/>
                        <path fill="#8ac926" d="
                            M0 9h22v3H0V9zm25-1h15v4H25V8zm22 1h20v3H47V9zm23-1h26v4H70V8z
                        "/>
                        <path fill="#5e2c35" d="M6 0h5v11H6V0zM5 9h7v2H5V9zM4 10h9v1H4v-1z"/>
                        <path fill="#7a3e2e" d="M7 0h2v11H7V0z"/>
                        <path fill="#5e2c35" d="M74 0h4v11h-4V0zM73 10h6v1h-6v-1z"/>
                        <path fill="#7a3e2e" d="M75 0h2v11h-2V0z"/>
                        <path fill="#5e2c35" d="M90 0h4v11h-4V0z"/>
                        <path fill="#5c9110" d="
                            M0 0h18v3h-4v1H4V3H0V0z
                            M34 0h16v2h-3v1H37V2h-3V0z
                            M66 0h30v3h-5v1H71V3h-5V0z
                        "/>
                        <path fill="#8ac926" d="
                            M0 0h15v2H0V0z
                            M36 0h12v2H36V0z
                            M69 0h27v2H69V0z
                        "/>
                        <path fill="#fff7cf" d="
                            M4 3h10v1H4V3zm33-1h10v1H37V2zm34 1h20v1H71V3z
                        "/>
                        <rect x="0" y="11" width="96" height="3" fill="#8ac926"/>
                        <rect x="0" y="12" width="96" height="2" fill="#5c9110"/>
                        <rect x="16" y="10" width="2" height="1" fill="#ffffff"/>
                        <rect x="17" y="10" width="1" height="1" fill="#ffd166"/>
                        <rect x="33" y="11" width="2" height="1" fill="#ff9ebb"/>
                        <rect x="54" y="10" width="2" height="1" fill="#ffffff"/>
                        <rect x="55" y="10" width="1" height="1" fill="#e83b5c"/>
                        <rect x="65" y="11" width="2" height="1" fill="#ffd166"/>
                        <rect x="83" y="10" width="2" height="1" fill="#ffffff"/>
                    </svg>
                </div>

                <!-- Karakter Apel Berjalan (Dipisah dari progress-fill agar posisinya akurat) -->
                <svg class="walking-apple" id="walking-apple" viewBox="0 0 14 15" shape-rendering="crispEdges">
                    <path fill="#5e2c35" d="
                        M6 0h2v2H6V0z
                        M8 1h3v2H8V1z
                        M3 3h8v1h1v1h1v5h-1v2h-2v1H4v-1H2v-2H1V5h1V4h1V3z
                        M4 13h2v2H4v-2zm4 0h2v2H8v-2z
                    "/>
                    <path fill="#7a3e2e" d="M6 1h1v2H6V1z"/>
                    <path fill="#8ac926" d="M8 1h2v1H8V1z"/>
                    <path fill="#e83b5c" d="M3 4h8v1h1v5h-1v2H3v-2H2V5h1V4z"/>
                    <path fill="#ffffff" d="M3 5h1v2H3V5z"/>
                    <path fill="#5e2c35" d="M5 7h1v2H5V7zm4 0h1v2H9V7z"/>
                    <path fill="#ff9ebb" d="M4 9h1v1H4V9zm6 0h1v1h-1V9z"/>
                    <path fill="#7a3e2e" d="M4 13h1v1H4v-1zm5 0h1v1H9v-1z"/>
                </svg>
            </div>
        </div>
    </div>

    <script>
        const MODES = {
            pomodoro: 25 * 60,
            short: 5 * 60,
            long: 15 * 60
        };

        let currentMode = 'pomodoro';
        let totalTime = MODES[currentMode];
        let timeLeft = totalTime;
        let timerInterval = null;
        let isRunning = false;

        const timerDisplay = document.getElementById('timer');
        const progressFill = document.getElementById('progress-fill');
        const walkingApple = document.getElementById('walking-apple');
        const modeButtons = document.querySelectorAll('.mode-btn');

        function playBeepSound() {
            const AudioContext = window.AudioContext || window.webkitAudioContext;
            const audioCtx = new AudioContext();

            const notes = [523.25, 659.25, 783.99, 1046.50];
            notes.forEach((freq, index) => {
                const oscillator = audioCtx.createOscillator();
                const gainNode = audioCtx.createGain();

                oscillator.type = 'square';
                oscillator.frequency.setValueAtTime(freq, audioCtx.currentTime + index * 0.18);

                gainNode.gain.setValueAtTime(0.1, audioCtx.currentTime + index * 0.18);
                gainNode.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + index * 0.18 + 0.15);

                oscillator.connect(gainNode);
                gainNode.connect(audioCtx.destination);

                oscillator.start(audioCtx.currentTime + index * 0.18);
                oscillator.stop(audioCtx.currentTime + index * 0.18 + 0.16);
            });
        }

        function updateUI() {
            const minutes = Math.floor(timeLeft / 60);
            const seconds = timeLeft % 60;
            timerDisplay.textContent = `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;

            const elapsed = totalTime - timeLeft;
            const percentage = (elapsed / totalTime) * 100;
            
            // Lebar progress bar dan posisi karakter apel bergerak bersamaan
            progressFill.style.width = `${percentage}%`;
            walkingApple.style.left = `${percentage}%`;
        }

        function setMode(mode, btnElement) {
            pauseTimer();
            currentMode = mode;
            totalTime = MODES[mode];
            timeLeft = totalTime;

            modeButtons.forEach(btn => btn.classList.remove('active'));
            btnElement.classList.add('active');

            updateUI();
        }

        function startTimer() {
            if (isRunning) return;
            if (timeLeft <= 0) {
                timeLeft = totalTime;
            }

            isRunning = true;
            walkingApple.classList.add('is-walking');

            timerInterval = setInterval(() => {
                if (timeLeft > 0) {
                    timeLeft--;
                    updateUI();
                } else {
                    pauseTimer();
                    playBeepSound();
                }
            }, 1000);
        }

        function pauseTimer() {
            clearInterval(timerInterval);
            isRunning = false;
            walkingApple.classList.remove('is-walking');
        }

        function resetTimer() {
            pauseTimer();
            timeLeft = totalTime;
            updateUI();
        }

        updateUI();
    </script>
</body>
</html>
