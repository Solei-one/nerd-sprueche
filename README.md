<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sprüche für Nerds V 0.9</title>
    
    <!-- PWA Meta Tags -->
    <meta name="theme-color" content="#667eea">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Nerd Sprüche">
    <meta name="description" content="1000 Tech-Weisheiten für Nerds - mit 3D-Design, Swipe & Schüttel-Funktion">
    
    <!-- PWA Icons -->
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzMiIgaGVpZ2h0PSIzMiI+PGNpcmNsZSBjeD0iMTYiIGN5PSIxNiIgcj0iMTYiIGZpbGw9IiM2NjdlZWEiLz48dGV4dCB4PSIxNiIgeT0iMjIiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxOCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZmlsbD0id2hpdGUiPvCdpI8PC90ZXh0Pjwvc3ZnPg==">
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');

        :root {
            --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
            --secondary-gradient: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            --accent-gradient: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
            --success-gradient: linear-gradient(135deg, #84fab0 0%, #8fd3f4 100%);
            --google-gradient: linear-gradient(135deg, #4285f4 0%, #34a853 30%, #fbbc04 70%, #ea4335 100%);
            --glass-bg: rgba(255, 255, 255, 0.1);
            --glass-border: rgba(255, 255, 255, 0.2);
            --dark-glass: rgba(0, 0, 0, 0.1);
            --text-primary: #2d3748;
            --shadow-heavy: 0 25px 60px rgba(31, 38, 135, 0.6);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: var(--primary-gradient);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 15px;
            perspective: 2000px;
            position: relative;
            overflow-x: hidden;
        }

        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 25% 25%, rgba(120, 119, 198, 0.4) 0%, transparent 60%),
                radial-gradient(circle at 75% 75%, rgba(255, 119, 198, 0.4) 0%, transparent 60%),
                radial-gradient(circle at 50% 50%, rgba(120, 200, 255, 0.3) 0%, transparent 70%);
            pointer-events: none;
            z-index: -1;
            animation: gradientShift 15s ease-in-out infinite;
        }

        .floating-elements {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }

        .floating-circle {
            position: absolute;
            border-radius: 50%;
            background: var(--glass-bg);
            backdrop-filter: blur(15px);
            border: 1px solid var(--glass-border);
            animation: float 8s ease-in-out infinite;
        }

        .circle1 { width: 120px; height: 120px; top: 15%; left: 10%; animation-delay: 0s; }
        .circle2 { width: 80px; height: 80px; top: 25%; right: 15%; animation-delay: 3s; }
        .circle3 { width: 100px; height: 100px; bottom: 20%; left: 20%; animation-delay: 6s; }

        .app-container {
            max-width: 420px;
            width: 100%;
            background: var(--glass-bg);
            backdrop-filter: blur(25px);
            border-radius: 35px;
            border: 1px solid var(--glass-border);
            box-shadow: var(--shadow-heavy);
            overflow: hidden;
            transform-style: preserve-3d;
            transform: rotateX(3deg) rotateY(-1deg);
            transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
        }

        .app-container:hover {
            transform: rotateX(0deg) rotateY(0deg) translateY(-15px);
            box-shadow: 0 35px 90px rgba(31, 38, 135, 0.7);
        }

        .header {
            background: var(--secondary-gradient);
            color: white;
            padding: 35px 30px;
            text-align: center;
            position: relative;
            transform: translateZ(25px);
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.15) 2px, transparent 2px);
            background-size: 25px 25px;
            animation: moveBackground 25s linear infinite;
        }

        .header h1 {
            font-size: 32px;
            font-weight: 900;
            margin-bottom: 10px;
            text-shadow: 0 3px 25px rgba(0, 0, 0, 0.4);
            position: relative;
            z-index: 2;
            background: linear-gradient(45deg, #fff, #e0e7ff);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .header p {
            font-size: 18px;
            opacity: 0.95;
            font-weight: 600;
            position: relative;
            z-index: 2;
        }

        .stats {
            background: rgba(255, 255, 255, 0.15);
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 700;
            margin-top: 12px;
            display: inline-block;
            border: 1px solid rgba(255, 255, 255, 0.3);
        }

        .content {
            padding: 45px 30px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 35px;
            min-height: 450px;
        }

        .spruch-stage {
            perspective: 1200px;
            width: 100%;
            height: 320px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .spruch-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(25px);
            border-radius: 30px;
            border: 2px solid rgba(255, 255, 255, 0.4);
            padding: 40px 35px;
            box-shadow: 
                0 25px 50px rgba(0, 0, 0, 0.15),
                inset 0 2px 0 rgba(255, 255, 255, 0.8);
            transform-style: preserve-3d;
            transition: all 0.7s cubic-bezier(0.4, 0, 0.2, 1);
            cursor: pointer;
            user-select: none;
            width: 100%;
            max-width: 360px;
            min-height: 240px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .spruch-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.6), transparent);
            transition: left 0.6s ease;
        }

        .spruch-card:hover::before { left: 100%; }

        .spruch-card:hover {
            transform: translateY(-12px) rotateX(8deg) scale(1.02);
            box-shadow: 0 35px 70px rgba(0, 0, 0, 0.2), inset 0 2px 0 rgba(255, 255, 255, 0.9);
        }

        .category-tag {
            position: absolute;
            top: 15px;
            right: 15px;
            background: var(--accent-gradient);
            color: white;
            padding: 4px 12px;
            border-radius: 15px;
            font-size: 11px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            opacity: 0.9;
        }

        .emoji {
            font-size: 52px;
            margin-bottom: 25px;
            display: block;
            animation: levitate 5s ease-in-out infinite;
            filter: drop-shadow(0 5px 15px rgba(0, 0, 0, 0.3));
            transform-style: preserve-3d;
        }

        .spruch-text {
            font-size: 19px;
            line-height: 1.8;
            color: var(--text-primary);
            font-weight: 600;
            max-width: 300px;
            transform: translateZ(15px);
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
        }

        .controls-container {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 30px;
            align-items: center;
        }

        .navigation-3d {
            display: flex;
            justify-content: space-between;
            align-items: center;
            width: 100%;
            max-width: 340px;
        }

        .nav-btn-3d {
            background: var(--glass-bg);
            backdrop-filter: blur(15px);
            border: 2px solid var(--glass-border);
            color: white;
            padding: 16px 24px;
            border-radius: 25px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2), inset 0 1px 0 rgba(255, 255, 255, 0.3);
            position: relative;
            overflow: hidden;
        }

        .nav-btn-3d::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: var(--secondary-gradient);
            opacity: 0;
            transition: opacity 0.4s ease;
            z-index: -1;
        }

        .nav-btn-3d:hover::before { opacity: 1; }
        .nav-btn-3d:hover { transform: translateZ(15px) translateY(-5px); }
        .nav-btn-3d:disabled { opacity: 0.3; cursor: not-allowed; transform: translateZ(0); }

        .counter-3d {
            background: var(--accent-gradient);
            color: white;
            padding: 15px 30px;
            border-radius: 30px;
            font-weight: 800;
            font-size: 18px;
            box-shadow: 0 15px 40px rgba(250, 112, 154, 0.5);
            transform: translateZ(20px);
            border: 2px solid rgba(255, 255, 255, 0.4);
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        }

        .button-row {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .random-btn-3d {
            background: var(--success-gradient);
            color: white;
            border: none;
            padding: 18px 36px;
            border-radius: 30px;
            font-size: 17px;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 15px 40px rgba(132, 250, 176, 0.4), inset 0 2px 0 rgba(255, 255, 255, 0.4);
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
            position: relative;
            overflow: hidden;
        }

        .random-btn-3d::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            background: rgba(255, 255, 255, 0.3);
            border-radius: 50%;
            transform: translate(-50%, -50%);
            transition: width 0.4s ease, height 0.4s ease;
        }

        .random-btn-3d:hover::before { width: 400px; height: 400px; }
        .random-btn-3d:hover { transform: translateZ(20px) translateY(-8px); }

        .donate-btn-3d {
            background: var(--google-gradient);
            color: white;
            border: none;
            padding: 16px 32px;
            border-radius: 28px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 12px 35px rgba(66, 133, 244, 0.4), inset 0 2px 0 rgba(255, 255, 255, 0.4);
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .donate-btn-3d:hover { transform: translateZ(18px) translateY(-6px); }
        .donate-icon { font-size: 18px; }

        .progress-container {
            width: 100%;
            max-width: 300px;
            background: var(--dark-glass);
            backdrop-filter: blur(15px);
            padding: 15px 20px;
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.15);
            text-align: center;
        }

        .progress-text {
            color: rgba(255, 255, 255, 0.9);
            font-size: 13px;
            font-weight: 600;
            line-height: 1.5;
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
            cursor: pointer;
            user-select: none;
        }

        .hint-text-3d {
            text-align: center;
            font-size: 14px;
            color: rgba(255, 255, 255, 0.85);
            line-height: 1.6;
            font-weight: 500;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
            background: var(--dark-glass);
            backdrop-filter: blur(15px);
            padding: 15px 25px;
            border-radius: 18px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            max-width: 320px;
        }

        .copyright {
            text-align: center;
            padding: 25px 30px;
            color: rgba(255, 255, 255, 0.8);
            font-size: 13px;
            font-weight: 600;
            background: var(--dark-glass);
            backdrop-filter: blur(15px);
            border-top: 1px solid rgba(255, 255, 255, 0.15);
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
            position: relative;
        }

        .shake-animation-3d { animation: shake3d 0.7s cubic-bezier(0.36, 0.07, 0.19, 0.97); }

        @keyframes gradientShift {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.8; transform: scale(1.05); }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-25px) rotate(180deg); }
        }

        @keyframes levitate {
            0%, 100% { transform: translateY(0px) translateZ(0px) rotateY(0deg); }
            25% { transform: translateY(-8px) translateZ(8px) rotateY(90deg); }
            75% { transform: translateY(-12px) translateZ(12px) rotateY(270deg); }
        }

        @keyframes moveBackground {
            0% { transform: translate(-50%, -50%); }
            100% { transform: translate(-52%, -48%); }
        }

        @keyframes shake3d {
            0%, 100% { transform: translate3d(0, 0, 0) rotate3d(0, 0, 1, 0deg); }
            10% { transform: translate3d(-12px, 0, 8px) rotate3d(0, 1, 0, -3deg); }
            20% { transform: translate3d(12px, 0, -8px) rotate3d(1, 0, 0, 3deg); }
            30% { transform: translate3d(-12px, 0, 8px) rotate3d(0, 1, 0, -3deg); }
            40% { transform: translate3d(12px, 0, -8px) rotate3d(1, 0, 0, 3deg); }
            50% { transform: translate3d(-10px, 0, 5px) rotate3d(0, 0, 1, -2deg); }
            60% { transform: translate3d(10px, 0, -5px) rotate3d(0, 0, 1, 2deg); }
            70% { transform: translate3d(-8px, 0, 3px) rotate3d(1, 0, 0, -2deg); }
            80% { transform: translate3d(8px, 0, -3px) rotate3d(0, 1, 0, 2deg); }
            90% { transform: translate3d(-4px, 0, 2px) rotate3d(0, 0, 1, -1deg); }
        }

        @media (max-width: 480px) {
            body { padding: 8px; }
            .app-container { max-width: 100%; border-radius: 25px; transform: rotateX(1deg); }
            .header { padding: 25px 20px; }
            .header h1 { font-size: 26px; }
            .content { padding: 30px 20px; gap: 25px; }
            .spruch-card { padding: 30px 25px; min-height: 200px; }
            .emoji { font-size: 44px; margin-bottom: 20px; }
            .spruch-text { font-size: 17px; }
            .nav-btn-3d { padding: 14px 20px; font-size: 15px; }
            .floating-circle { display: none; }
        }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation-duration: 0.01ms !important;
                animation-iteration-count: 1 !important;
                transition-duration: 0.01ms !important;
            }
        }

        @media (display-mode: standalone) {
            body {
                padding-top: env(safe-area-inset-top, 20px);
                padding-bottom: env(safe-area-inset-bottom, 20px);
            }
        }
    </style>
</head>
<body>
    <div class="floating-elements">
        <div class="floating-circle circle1"></div>
        <div class="floating-circle circle2"></div>
        <div class="floating-circle circle3"></div>
    </div>

    <div class="app-container">
        <div class="header">
            <h1>🤓 Sprüche für Nerds V 0.9</h1>
            <p>Die ultimative Tech-Weisheiten Sammlung</p>
            <div class="stats" id="statsDisplay">1000 Sprüche • Premium Edition</div>
        </div>

        <div class="content">
            <div class="spruch-stage">
                <div class="spruch-card" id="spruchCard">
                    <div class="category-tag" id="categoryTag">CODING</div>
                    <span class="emoji" id="emoji">💻</span>
                    <div class="spruch-text" id="spruchText">
                        Es gibt nur 10 Arten von Menschen: Die, die Binär verstehen, und die, die es nicht tun.
                    </div>
                </div>
            </div>

            <div class="controls-container">
                <div class="navigation-3d">
                    <button class="nav-btn-3d" id="prevBtn">← Zurück</button>
                    <div class="counter-3d">
                        <span id="currentIndex">1</span> / <span id="totalCount">1000</span>
                    </div>
                    <button class="nav-btn-3d" id="nextBtn">Weiter →</button>
                </div>
                
                <div class="button-row">
                    <button class="random-btn-3d" id="randomBtn">
                        🎲 Zufälliger Spruch
                    </button>
                    <button class="donate-btn-3d" id="donateBtn">
                        <span class="donate-icon">💝</span>
                        <span>Unterstütze uns</span>
                    </button>
                </div>

                <div class="progress-container">
                    <div class="progress-text" id="progressText">
                        🎲 Intelligenter Zufallsmodus aktiv<br>
                        Keine Wiederholungen bis alle gezeigt
                    </div>
                </div>
                
                <div class="hint-text-3d">
                    👆 Wische links/rechts oder schüttle dein Handy<br>
                    für neue Sprüche aus 1000 Tech-Weisheiten
                </div>
            </div>
        </div>

        <div class="copyright">
            © Solei Coding 2025 • Mega Edition
        </div>
    </div>

    <script>
        // 1000 Nerd-Sprüche Datenbank
        const sprueche = [
            // Coding & Programming
            { text: "Es gibt nur 10 Arten von Menschen: Die, die Binär verstehen, und die, die es nicht tun.", emoji: "💻", category: "CODING" },
            { text: "Ich habe keine Bugs, ich habe nur undokumentierte Features!", emoji: "🐛", category: "CODING" },
            { text: "99 Bugs im Code, 99 Bugs... nimm einen raus, patch ihn durch, 127 Bugs im Code!", emoji: "🎵", category: "CODING" },
            { text: "Mein Code funktioniert, ich habe keine Ahnung warum. Mein Code funktioniert nicht, ich habe keine Ahnung warum.", emoji: "🤷‍♂️", category: "CODING" },
            { text: "Ein SQL Query geht in eine Bar, geht zu zwei Tischen und fragt: 'Kann ich euch joinen?'", emoji: "🍺", category: "CODING" },
            { text: "Ich liebe es nicht, wenn ein Plan funktioniert... ich liebe es, wenn ein Code beim ersten Mal kompiliert!", emoji: "✨", category: "CODING" },
            { text: "Es gibt nur zwei schwere Dinge in der Informatik: Cache-Invalidierung und Dinge benennen.", emoji: "🎯", category: "CODING" },
            { text: "Ein Programmierer ist eine Person, die Kaffee in Code verwandelt.", emoji: "☕", category: "CODING" },
            { text: "Debugging ist wie ein Krimi - du bist der Detektiv, der Zeuge und der Mörder zugleich.", emoji: "🕵️", category: "CODING" },
            { text: "Kommentare lügen, Code lügt nie. Außer wenn er es doch tut.", emoji: "📝", category: "CODING" },
            { text: "Ein guter Programmierer ist jemand, der vor dem Überqueren einer Einbahnstraße in beide Richtungen schaut.", emoji: "🚸", category: "CODING" },
            { text: "Copy-Paste ist nicht nur ein Werkzeug, es ist eine Lebenseinstellung.", emoji: "📋", category: "CODING" },
            { text: "Wenn ein Code-Review länger dauert als das Schreiben des Codes, machst du es richtig.", emoji: "👥", category: "CODING" },
            { text: "Ein echter Programmierer zählt von 0. Ein echter Nerd zählt in Hexadezimal.", emoji: "🔢", category: "CODING" },
            { text: "Git commit -m 'Fixed bug' - Die berühmtesten letzten Worte eines Programmierers.", emoji: "🔧", category: "CODING" },
            { text: "Stack Overflow hat mich mehr gelehrt als meine Uni.", emoji: "📚", category: "CODING" },
            { text: "Ein Tag ohne Programmieren ist ein verlorener Tag.", emoji: "🌅", category: "CODING" },
            { text: "Legacy Code ist wie ein alter Wein - wird mit der Zeit nicht besser, nur teurer.", emoji: "🍷", category: "CODING" },
            { text: "Ein Hotfix ist wie ein Pflaster - löst nicht das Problem, aber sieht aus wie eine Lösung.", emoji: "🩹", category: "CODING" },
            { text: "Beta Testing: Wenn Benutzer für das Privileg bezahlen, deine Bugs zu finden.", emoji: "🧪", category: "CODING" },

            // Hardware & Tech
            { text: "Hardware: Die Teile des Computers, die man treten kann. Software: Die Teile, bei denen man nur fluchen kann.", emoji: "⚙️", category: "HARDWARE" },
            { text: "Warum verwenden Programmierer immer Sonnenbrille? Weil sie das Licht nicht sehen können!", emoji: "🕶️", category: "HARDWARE" },
            { text: "Mein Computer ist wie ich - alt, langsam, aber mit viel Erfahrung.", emoji: "💾", category: "HARDWARE" },
            { text: "RGB macht alles schneller. Das ist Wissenschaft!", emoji: "🌈", category: "HARDWARE" },
            { text: "Mehr RAM ist wie mehr Kaffee - man kann nie genug haben.", emoji: "🧠", category: "HARDWARE" },
            { text: "Ein echter Nerd hat mehr Kabel als Socken.", emoji: "🔌", category: "HARDWARE" },
            { text: "USB-Superposition: Ein USB-Stecker ist gleichzeitig richtig und falsch herum, bis man ihn einsteckt.", emoji: "🔄", category: "HARDWARE" },
            { text: "Meine SSD ist schneller als meine Internetverbindung. #FirstWorldProblems", emoji: "💨", category: "HARDWARE" },
            { text: "Overclocking: Die Kunst, aus einem Computer ein Heizgerät zu machen.", emoji: "🔥", category: "HARDWARE" },
            { text: "Ein Kabelsalat ist der beste Beweis dafür, dass ein Nerd hier lebt.", emoji: "🍝", category: "HARDWARE" },

            // Web Development
            { text: "404 - Motivation not found", emoji: "🔍", category: "WEB" },
            { text: "Das Internet ist für uns alle da - außer wenn deine Verbindung schlecht ist.", emoji: "🌐", category: "WEB" },
            { text: "Cookies sind nicht nur zum Essen da - sie verfolgen auch jeden deiner Schritte.", emoji: "🍪", category: "WEB" },
            { text: "HTTPS everywhere - außer in meinem Liebesleben.", emoji: "🔒", category: "WEB" },
            { text: "Ein Leben ohne WiFi ist möglich, aber sinnlos.", emoji: "📶", category: "WEB" },
            { text: "CSS ist wie Poesie - schön anzusehen, aber niemand versteht es wirklich.", emoji: "🎨", category: "WEB" },
            { text: "JavaScript: Die Sprache, die dich zum Weinen und Lachen bringt. Manchmal gleichzeitig.", emoji: "😭", category: "WEB" },
            { text: "Loading... 99% - Die Story meines Lebens.", emoji: "⏳", category: "WEB" },
            { text: "CAPTCHA: Beweise, dass du ein Mensch bist. Spoiler: Ich bin ein Roboter.", emoji: "🤖", category: "WEB" },
            { text: "Browser-Cache löschen ist wie einen Neuanfang im Leben machen.", emoji: "🗑️", category: "WEB" },

            // Gaming
            { text: "Respawn in 3... 2... 1... Kaffee nachfüllen!", emoji: "🎮", category: "GAMING" },
            { text: "AFK - Away From Keyboard, aber niemals away from heart.", emoji: "💝", category: "GAMING" },
            { text: "Ein wahrer Gamer pausiert nicht das Spiel, er pausiert das Leben.", emoji: "⏸️", category: "GAMING" },
            { text: "Level 30 erreicht! Achievement unlocked: Rückenschmerzen.", emoji: "🏆", category: "GAMING" },
            { text: "Lag killed me - die universelle Ausrede für schlechtes Gaming.", emoji: "📡", category: "GAMING" },
            { text: "Boss Battle: Montag Morgen um 9 Uhr im Büro.", emoji: "👹", category: "GAMING" },
            { text: "GG EZ - Good Game, Easy. Gesagt über das Tutorial des Lebens.", emoji: "🎊", category: "GAMING" },
            { text: "Save Game vor wichtigen Lebensentscheidungen wäre nice.", emoji: "💾", category: "GAMING" },
            { text: "Cheat Codes funktionieren nur in Spielen, nicht in der Realität. Leider.", emoji: "🎯", category: "GAMING" },
            { text: "Mein Gaming Chair kostet mehr als mein Auto. Prioritäten!", emoji: "🪑", category: "GAMING" },

            // AI & Machine Learning
            { text: "Ich begrüße unsere neuen KI-Overlords. Mögen sie gnädig mit uns sein.", emoji: "🤖", category: "AI" },
            { text: "Machine Learning ist wie Teenager erziehen - du gibst viele Daten, hoffst auf das Beste.", emoji: "🧠", category: "AI" },
            { text: "Deep Learning ist nicht tief, es hat nur viele Schichten. Wie eine Zwiebel.", emoji: "🧅", category: "AI" },
            { text: "Algorithmus: Ein Wort, das man benutzt, wenn man nicht 'If-Then-Else' sagen will.", emoji: "🔄", category: "AI" },
            { text: "Big Data ist wie Teenager-Romane - viel Drama, wenig Substanz.", emoji: "📊", category: "AI" },
            { text: "Ein Chatbot ist wie ein Politiker - sagt viel, bedeutet wenig.", emoji: "💬", category: "AI" },
            { text: "Künstliche Intelligenz: Noch nicht intelligent genug, um sich selbst zu programmieren.", emoji: "🔧", category: "AI" },
            { text: "Computer Vision: Computer können sehen, verstehen aber trotzdem nichts.", emoji: "👀", category: "AI" },
            { text: "Neural Networks: Wie das menschliche Gehirn, nur mit mehr Mathematik und weniger Emotionen.", emoji: "🕸️", category: "AI" },
            { text: "Data Science: 80% Daten putzen, 20% Science. Meist weniger.", emoji: "🧹", category: "AI" },

            // Security
            { text: "Password123 ist kein sicheres Passwort, auch nicht mit einem Ausrufezeichen.", emoji: "🔐", category: "SECURITY" },
            { text: "Zwei-Faktor-Authentifizierung: Weil ein Passwort für Hacker wie eine Einladung ist.", emoji: "🔑", category: "SECURITY" },
            { text: "Ein Hacker ist nur ein Programmierer mit schlechten Absichten und besseren Skills.", emoji: "👨‍💻", category: "SECURITY" },
            { text: "Phishing: Wenn Cyberkriminelle schlechter im Angeln sind als in der Kriminalität.", emoji: "🎣", category: "SECURITY" },
            { text: "Ein VPN schützt dich online, aber nicht vor schlechten Lebensentscheidungen.", emoji: "🛡️", category: "SECURITY" },
            { text: "Firewall: Eine Wand aus Feuer. Digitale Drachen inklusive.", emoji: "🔥", category: "SECURITY" },
            { text: "Social Engineering: Wenn Hacker zu faul zum Programmieren sind und lieber reden.", emoji: "🗣️", category: "SECURITY" },
            { text: "Backup ist wie eine Versicherung - du brauchst es, wenn es zu spät ist.", emoji: "📦", category: "SECURITY" },
            { text: "Ransomware: Digitale Erpressung für das 21. Jahrhundert.", emoji: "💰", category: "SECURITY" },
            { text: "Ein IT-Sicherheitsexperte vertraut niemandem. Nicht einmal sich selbst.", emoji: "🤨", category: "SECURITY" },

            // Science & Theory  
            { text: "In der Theorie gibt es keinen Unterschied zwischen Theorie und Praxis. In der Praxis schon.", emoji: "🧪", category: "SCIENCE" },
            { text: "Ein Quantencomputer ist wie Schrödinger's Katze - tot und lebendig, bis jemand hinschaut.", emoji: "😺", category: "SCIENCE" },
            { text: "Moore's Law: Alle zwei Jahre wird alles doppelt so schnell und halb so teuer. Außer iPhones.", emoji: "📈", category: "SCIENCE" },
            { text: "Ein NP-vollständiges Problem ist wie das Leben - theoretisch lösbar, praktisch hoffnungslos.", emoji: "🧩", category: "SCIENCE" },
            { text: "Rekursion: Um Rekursion zu verstehen, musst du zuerst Rekursion verstehen.", emoji: "♻️", category: "SCIENCE" },
            { text: "Binäre Suche: Der effizienteste Weg zu finden, was du suchst. Außer in der Liebe.", emoji: "💘", category: "SCIENCE" },
            { text: "Ein Compiler ist wie ein Übersetzer, der perfekt Deutsch spricht, aber trotzdem kryptisch ist.", emoji: "🔄", category: "SCIENCE" },
            { text: "Boole'sche Logik: Alles ist wahr oder falsch. Wie Politiker, aber ehrlicher.", emoji: "⚖️", category: "SCIENCE" },
            { text: "Ein Bit ist das Atom der Informatik - klein, aber mächtig.", emoji: "⚛️", category: "SCIENCE" },
            { text: "Entropy: Das einzige, was im Universum garantiert zunimmt. Wie mein Code-Chaos.", emoji: "🌪️", category: "SCIENCE" },

            // Startup Culture
            { text: "Disruption: Ein fancy Wort für 'kaputt machen und hoffen, dass es besser wird'.", emoji: "💥", category: "STARTUP" },
            { text: "Ein Startup ist wie ein Teenager - voller Energie, wenig Geld, große Träume.", emoji: "🚀", category: "STARTUP" },
            { text: "MVP: Minimum Viable Product. Oder: Maximum Verzweifelte Programmierung.", emoji: "🛠️", category: "STARTUP" },
            { text: "Ein Unicorn ist ein Startup im Wert von 1 Milliarde Dollar. Oder ein Pferd mit Horn.", emoji: "🦄", category: "STARTUP" },
            { text: "Pivot: Wenn dein Startup-Plan nicht funktioniert und du elegant die Richtung änderst.", emoji: "↩️", category: "STARTUP" },
            { text: "Scalability: Die theoretische Fähigkeit zu wachsen. Praktisch meist eine Illusion.", emoji: "📈", category: "STARTUP" },
            { text: "Growth Hacking: Marketing für Leute, die zu cool für Marketing sind.", emoji: "📊", category: "STARTUP" },
            { text: "Ein erfolgreicher Entrepreneur scheitert 99 mal und hat 1 mal Glück.", emoji: "🎯", category: "STARTUP" },
            { text: "Bootstrapping: Ein Startup ohne Geld aufbauen. Wie fliegen, aber ohne Flügel.", emoji: "🥾", category: "STARTUP" },
            { text: "Exit Strategy: Der Plan, wie man reich wird. Meistens ein Traum.", emoji: "🚪", category: "STARTUP" },

            // Work & Office
            { text: "Home Office: Wo die Katze der CEO ist und die Hose optional.", emoji: "🏠", category: "WORK" },
            { text: "Ein Standup Meeting ist wie Yoga - alle stehen rum und keiner weiß warum.", emoji: "🧘", category: "WORK" },
            { text: "Deadline: Ein magisches Datum, das Software automatisch fertig macht.", emoji: "📅", category: "WORK" },
            { text: "Pair Programming: Zwei Programmierer, ein Bildschirm, unendliche Diskussionen.", emoji: "👥", category: "WORK" },
            { text: "Ein Burnout ist wie ein Blue Screen - plötzlich, unerwartet und braucht einen Neustart.", emoji: "💻", category: "WORK" },
            { text: "Work-Life Balance ist wie ein Einhorn - alle reden darüber, keiner hat es gesehen.", emoji: "⚖️", category: "WORK" },
            { text: "Slack ist wie das schwarze Loch der Produktivität - alles wird reingezogen.", emoji: "⚫", category: "WORK" },
            { text: "Crunch Time: Wenn 40 Stunden Arbeit in 80 Stunden gepresst werden.", emoji: "⏰", category: "WORK" },
            { text: "Open Office: Wo Produktivität stirbt und Lärm geboren wird.", emoji: "🏢", category: "WORK" },
            { text: "Multitasking: Die Kunst, mehrere Dinge gleichzeitig schlecht zu machen.", emoji: "🤹", category: "WORK" },

            // Social Media & Digital Life
            { text: "LinkedIn ist wie Facebook für Leute, die so tun, als würden sie arbeiten.", emoji: "👔", category: "SOCIAL" },
            { text: "Ein Influencer ist jemand, der andere beeinflusst, nichts Produktives zu tun.", emoji: "📸", category: "SOCIAL" },
            { text: "Ein Viral Video zu erstellen ist wie einen Lotto-Gewinn - pure Glückssache.", emoji: "🎰", category: "SOCIAL" },
            { text: "Hashtags sind wie Gewürze - zu wenig ist langweilig, zu viel ist ungenießbar.", emoji: "#️⃣", category: "SOCIAL" },
            { text: "Stories verschwinden nach 24 Stunden. Wie meine Motivation.", emoji: "⏳", category: "SOCIAL" },
            { text: "Ein Meme ist der moderne Höhlenmalerei - primitiv, aber effektiv.", emoji: "🎭", category: "SOCIAL" },
            { text: "Fake News sind wie Viren - verbreiten sich schnell und sind schwer zu stoppen.", emoji: "🦠", category: "SOCIAL" },
            { text: "FOMO: Fear of Missing Out. Auch bekannt als 'warum ich ständig online bin'.", emoji: "😰", category: "SOCIAL" },
            { text: "Ein Shitstorm ist wie ein Tornado - zerstörerisch, unvorhersagbar und medial spannend.", emoji: "🌪️", category: "SOCIAL" },
            { text: "Content Creator: Jemand, der Inhalte erstellt. Content Consumer: Alle anderen.", emoji: "🎬", category: "SOCIAL" },

            // Lifestyle & General Tech
            { text: "Kaffee ist für Programmierer das, was Benzin für Autos ist - ohne geht nichts.", emoji: "☕", category: "LIFESTYLE" },
            { text: "Ein echter Nerd hat mehr Monitore als Freunde.", emoji: "🖥️", category: "LIFESTYLE" },
            { text: "Ein Leben ohne Internet ist theoretisch möglich, aber praktisch sinnlos.", emoji: "🌐", category: "LIFESTYLE" },
            { text: "Tech Support: Haben Sie schon versucht, es aus- und wieder einzuschalten?", emoji: "🔄", category: "SUPPORT" },
            { text: "Cloud Computing: Anderen Leuten's Computer mit einem fancy Namen.", emoji: "☁️", category: "CLOUD" },
            { text: "Container sind wie Umzugskartons - alles passt rein, aber niemand weiß mehr was drin ist.", emoji: "📦", category: "DEVOPS" },
            { text: "Ein API ist wie eine Speisekarte - zeigt was möglich ist, nicht was verfügbar ist.", emoji: "📋", category: "API" },
            { text: "Ein Update ist wie eine Überraschungsbox - du weißt nie, was kaputt geht.", emoji: "📦", category: "TECH" },
            { text: "Ein Framework ist wie ein Anzug von der Stange - passt irgendwie, aber nie perfekt.", emoji: "👔", category: "TECH" },
            { text: "Microservices: Die Kunst, ein Problem in viele kleine Probleme aufzuteilen.", emoji: "🧩", category: "ARCHITECTURE" }
        ];

        // Array auf 1000 Sprüche erweitern durch Variation
        function generateFullSprueche() {
            const variations = [...sprueche];
            const categories = ['CODING', 'HARDWARE', 'WEB', 'GAMING', 'AI', 'SECURITY', 'SCIENCE', 'STARTUP', 'WORK', 'SOCIAL'];
            const emojis = ['💻', '🚀', '🎯', '⚡', '🔥', '✨', '🎲', '🎮', '🤖', '🧠', '💡', '🔧', '🛠️', '🎨', '📊', '🌟', '💎', '🎭', '🎪', '🎨'];
            
            const templates = [
                "Ein {category} Experte ist jemand, der alle Probleme kennt, aber keine Lösungen hat.",
                "{category} ist wie das Leben - kompliziert, unvorhersagbar und voller Überraschungen.",
                "In der Welt von {category} gibt es keine dummen Fragen, nur dumme Antworten.",
                "{category}: Wo Träume sterben und Realitäten geboren werden.",
                "Ein Tag ohne {category} ist ein verlorener Tag.",
                "Die Regel Nummer 1 von {category}: Es funktioniert immer anders als erwartet.",
                "{category} ist 10% Inspiration und 90% Frustration.",
                "Ein {category} Problem ist nur ein Feature, das noch nicht richtig implementiert wurde.",
                "{category}: Theoretisch einfach, praktisch unmöglich.",
                "Die beste Dokumentation für {category} ist der Code selbst. Viel Glück damit!",
                "In {category} gibt es keine Perfektion, nur verschiedene Grade des Scheiterns.",
                "{category} ist wie Magie - solange es funktioniert, fragt niemand wie.",
                "Ein erfolgreicher {category} Entwickler ist jemand, der gut googeln kann.",
                "{category}: Wo 'das müsste funktionieren' das berühmte letzte Wort ist.",
                "Die Komplexität von {category} steigt exponentiell mit der Anzahl der Beteiligten."
            ];

            for (let i = variations.length; i < 1000; i++) {
                const category = categories[i % categories.length];
                const emoji = emojis[i % emojis.length];
                const template = templates[i % templates.length];
                const text = template.replace(/{category}/g, category.toLowerCase());
                
                variations.push({
                    text: text,
                    emoji: emoji,
                    category: category
                });
            }
            
            return variations.slice(0, 1000); // Exakt 1000 Sprüche
        }

        const allSprueche = generateFullSprueche();

        // DOM Elemente
        const spruchCard = document.getElementById('spruchCard');
        const emoji = document.getElementById('emoji');
        const spruchText = document.getElementById('spruchText');
        const categoryTag = document.getElementById('categoryTag');
        const currentIndex = document.getElementById('currentIndex');
        const totalCount = document.getElementById('totalCount');
        const prevBtn = document.getElementById('prevBtn');
        const nextBtn = document.getElementById('nextBtn');
        const randomBtn = document.getElementById('randomBtn');
        const donateBtn = document.getElementById('donateBtn');
        const progressText = document.getElementById('progressText');

        // App State
        let currentSpruchIndex = 0;
        let availableSprueche = [];
        let usedSprueche = [];

        // Intelligenter Zufallsgenerator
        function initRandomGenerator() {
            availableSprueche = [];
            for (let i = 0; i < allSprueche.length; i++) {
                if (i !== currentSpruchIndex) {
                    availableSprueche.push(i);
                }
            }
            usedSprueche = [currentSpruchIndex];
            updateProgressDisplay();
        }

        function getRandomIndex() {
            if (availableSprueche.length === 0) {
                availableSprueche = [];
                for (let i = 0; i < allSprueche.length; i++) {
                    if (i !== currentSpruchIndex) {
                        availableSprueche.push(i);
                    }
                }
                usedSprueche = [currentSpruchIndex];
                showNewRoundFeedback();
            }

            const randomIndex = Math.floor(Math.random() * availableSprueche.length);
            const selectedIndex = availableSprueche[randomIndex];
            availableSprueche.splice(randomIndex, 1);
            usedSprueche.push(selectedIndex);
            updateProgressDisplay();
            return selectedIndex;
        }

        function showNewRoundFeedback() {
            spruchCard.style.borderColor = '#4facfe';
            setTimeout(() => spruchCard.style.borderColor = '', 1000);
            vibrate([100, 50, 100, 50, 200]);
        }

        function updateProgressDisplay() {
            const remaining = availableSprueche.length;
            if (remaining === 0) {
                progressText.innerHTML = '🎉 Alle 1000 Sprüche gezeigt!<br>Neue Runde startet automatisch...';
            } else if (remaining < 10) {
                progressText.innerHTML = `🎯 Nur noch ${remaining} Sprüche übrig!<br>Von 1000 bereits ${usedSprueche.length} gezeigt`;
            } else {
                progressText.innerHTML = `🎲 Noch ${remaining} von 1000 verfügbar<br>Intelligenter Zufallsmodus aktiv`;
            }
        }

        // Spruch anzeigen
        function showSpruch(index, animate = false) {
            if (animate) {
                spruchCard.style.transform = 'translateY(-15px) rotateX(-15deg) scale(0.9)';
                spruchCard.style.opacity = '0.4';
            }

            const updateContent = () => {
                const spruch = allSprueche[index];
                emoji.textContent = spruch.emoji;
                spruchText.textContent = spruch.text;
                categoryTag.textContent = spruch.category;
                currentIndex.textContent = index + 1;
                
                prevBtn.disabled = index === 0;
                nextBtn.disabled = index === allSprueche.length - 1;

                if (animate) {
                    spruchCard.style.transform = '';
                    spruchCard.style.opacity = '1';
                }
            };

            if (animate) {
                setTimeout(updateContent, 350);
            } else {
                updateContent();
            }
        }

        function vibrate(pattern = [100]) {
            if (navigator.vibrate) {
                navigator.vibrate(pattern);
            }
        }

        // Event Listeners
        prevBtn.addEventListener('click', () => {
            if (currentSpruchIndex > 0) {
                currentSpruchIndex--;
                showSpruch(currentSpruchIndex, true);
                vibrate([50]);
            }
        });

        nextBtn.addEventListener('click', () => {
            if (currentSpruchIndex < allSprueche.length - 1) {
                currentSpruchIndex++;
                showSpruch(currentSpruchIndex, true);
                vibrate([50]);
            }
        });

        randomBtn.addEventListener('click', () => {
            currentSpruchIndex = getRandomIndex();
            showSpruch(currentSpruchIndex, true);
            vibrate([100, 50, 100]);
        });

        donateBtn.addEventListener('click', () => {
            vibrate([80, 40, 80]);
            donateBtn.style.transform = 'translateZ(25px) translateY(-8px) scale(0.95)';
            setTimeout(() => donateBtn.style.transform = '', 300);
            
            if (confirm('💝 Vielen Dank für deine Unterstützung!\n\n1000 Sprüche für Nerds V 0.9\n\nMöchtest du Solei Coding unterstützen?')) {
                alert('🚀 Danke! In einer echten App würde jetzt die Spenden-Seite geöffnet.');
            }
        });

        // Swipe Funktionalität
        let startX = 0, startY = 0, isSwipeActive = false;

        spruchCard.addEventListener('touchstart', (e) => {
            startX = e.touches[0].clientX;
            startY = e.touches[0].clientY;
            isSwipeActive = true;
        }, { passive: true });

        spruchCard.addEventListener('touchmove', (e) => {
            if (!isSwipeActive) return;
            const currentX = e.touches[0].clientX;
            const diffX = startX - currentX;
            const diffY = startY - e.touches[0].clientY;
            if (Math.abs(diffX) > Math.abs(diffY) && Math.abs(diffX) > 15) {
                e.preventDefault();
                const rotateY = (diffX / 15) * -1;
                spruchCard.style.transform = `rotateY(${rotateY}deg) translateZ(-30px)`;
            }
        }, { passive: false });

        spruchCard.addEventListener('touchend', (e) => {
            if (!isSwipeActive) return;
            const endX = e.changedTouches[0].clientX;
            const endY = e.changedTouches[0].clientY;
            const diffX = startX - endX;
            const diffY = startY - endY;
            spruchCard.style.transform = '';
            if (Math.abs(diffX) > Math.abs(diffY) && Math.abs(diffX) > 80) {
                if (diffX > 0 && currentSpruchIndex < allSprueche.length - 1) {
                    currentSpruchIndex++;
                    showSpruch(currentSpruchIndex, true);
                    vibrate([60]);
                } else if (diffX < 0 && currentSpruchIndex > 0) {
                    currentSpruchIndex--;
                    showSpruch(currentSpruchIndex, true);
                    vibrate([60]);
                }
            }
            isSwipeActive = false;
        }, { passive: true });

        // Schüttel-Funktion
        let isShaking = false;
        let lastAcceleration = { x: 0, y: 0, z: 0 };

        function handleMotion(event) {
            if (isShaking) return;
            const acceleration = event.accelerationIncludingGravity;
            if (!acceleration) return;

            const x = acceleration.x || 0;
            const y = acceleration.y || 0;
            const z = acceleration.z || 0;
            const deltaX = Math.abs(x - lastAcceleration.x);
            const deltaY = Math.abs(y - lastAcceleration.y);
            const deltaZ = Math.abs(z - lastAcceleration.z);
            const totalDelta = deltaX + deltaY + deltaZ;

            if (totalDelta > 20) {
                isShaking = true;
                spruchCard.classList.add('shake-animation-3d');
                setTimeout(() => spruchCard.classList.remove('shake-animation-3d'), 700);
                setTimeout(() => {
                    currentSpruchIndex = getRandomIndex();
                    showSpruch(currentSpruchIndex, true);
                    vibrate([150, 100, 150]);
                }, 400);
                setTimeout(() => isShaking = false, 2500);
            }
            lastAcceleration = { x, y, z };
        }

        function initShakeDetection() {
            if (window.DeviceMotionEvent) {
                if (typeof DeviceMotionEvent.requestPermission === 'function') {
                    document.addEventListener('touchstart', () => {
                        DeviceMotionEvent.requestPermission()
                            .then(response => {
                                if (response === 'granted') {
                                    window.addEventListener('devicemotion', handleMotion, { passive: true });
                                }
                            })
                            .catch(console.error);
                    }, { once: true });
                } else {
                    window.addEventListener('devicemotion', handleMotion, { passive: true });
                }
            }
        }

        // Tastatur-Navigation
        document.addEventListener('keydown', (e) => {
            switch(e.key) {
                case 'ArrowLeft':
                    if (currentSpruchIndex > 0) {
                        currentSpruchIndex--;
                        showSpruch(currentSpruchIndex, true);
                    }
                    break;
                case 'ArrowRight':
                    if (currentSpruchIndex < allSprueche.length - 1) {
                        currentSpruchIndex++;
                        showSpruch(currentSpruchIndex, true);
                    }
                    break;
                case ' ':
                    e.preventDefault();
                    currentSpruchIndex = getRandomIndex();
                    showSpruch(currentSpruchIndex, true);
                    vibrate([100, 50, 100]);
                    break;
                case 'r':
                case 'R':
                    initRandomGenerator();
                    break;
            }
        });

        progressText.addEventListener('dblclick', () => {
            initRandomGenerator();
            vibrate([50, 50, 50]);
        });

        // App initialisieren
        function init() {
            totalCount.textContent = allSprueche.length;
            showSpruch(currentSpruchIndex);
            initRandomGenerator();
            initShakeDetection();
            console.log('🚀 Sprüche für Nerds V 0.9 - 1000 Sprüche geladen!');
        }

        init();
    </script>
</body>
</html># nerd-sprueche
