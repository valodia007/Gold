<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Дорама Кликер</title>
    <script src="https://telegram.org"></script>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: var(--tg-theme-bg-color, #1a1a2e);
            color: var(--tg-theme-text-color, #ffffff);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
            height: 100vh;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
            text-align: center;
        }
        .header {
            margin-top: 10px;
        }
        .progress-text {
            font-size: 18px;
            margin-bottom: 10px;
        }
        .progress-bar-bg {
            width: 260px;
            height: 12px;
            background: #333;
            border-radius: 10px;
            overflow: hidden;
            margin: 0 auto;
        }
        .progress-bar-fill {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #ff4b2b, #ff416c);
            transition: width 0.2s;
        }
        #click-btn {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            border: none;
            background: radial-gradient(circle, #ff416c, #ff4b2b);
            color: white;
            font-size: 22px;
            font-weight: bold;
            box-shadow: 0 10px 25px rgba(255, 65, 108, 0.5);
            cursor: pointer;
            transition: transform 0.1s;
            user-select: none;
        }
        #click-btn:active {
            transform: scale(0.92);
        }
        #watch-btn {
            display: none;
            background-color: #2ecc71;
            color: white;
            border: none;
            padding: 16px 32px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 12px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(46, 204, 113, 0.4);
            animation: pulse 1.5s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        .ad-container {
            width: 100%;
            max-width: 320px;
            padding: 12px;
            background: rgba(255, 255, 255, 0.08);
            border: 1px dashed rgba(255, 255, 255, 0.3);
            border-radius: 8px;
            font-size: 12px;
            color: #aaa;
        }
    </style>
</head>
<body>

    <div class="header">
        <h2>Смотри дорамы бесплатно 🎬</h2>
        <div class="progress-text">Сделай клики: <span id="count">0</span> / 20</div>
        <div class="progress-bar-bg">
            <div class="progress-bar-fill" id="progress"></div>
        </div>
    </div>

    <button id="click-btn">ЖМИ СЮДА ❤️</button>

    <button id="watch-btn" onclick="openDorama()">СМОТРЕТЬ ВСЕ СЕРИИ ▶️</button>

    <div class="ad-container" id="ad-box">
        Рекламный блок (вставьте сюда скрипт от Adsgram или RichAds)
    </div>

    <script>
        const tg = window.Telegram.WebApp;
        tg.expand();

        const TARGET_CLICKS = 20;
        const DORAMA_URL = "https://t.me";

        let clicks = 0;
        const countEl = document.getElementById('count');
        const progressEl = document.getElementById('progress');
        const clickBtn = document.getElementById('click-btn');
        const watchBtn = document.getElementById('watch-btn');

        clickBtn.addEventListener('click', () => {
            if (clicks < TARGET_CLICKS) {
                clicks++;
                countEl.textContent = clicks;
                progressEl.style.width = (clicks / TARGET_CLICKS * 100) + '%';

                if (tg.HapticFeedback) {
                    tg.HapticFeedback.impactOccurred('light');
                }

                if (clicks === TARGET_CLICKS) {
                    clickBtn.style.display = 'none';
                    watchBtn.style.display = 'block';
                    if (tg.HapticFeedback) {
                        tg.HapticFeedback.notificationOccurred('success');
                    }
                }
            }
        });

        function openDorama() {
            tg.openLink(DORAMA_URL);
        }
    </script>
</body>
</html>
