<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Windows 10 Style</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }

        body {
            font-family: 'Segoe UI', 'Microsoft YaHei', '微软雅黑', Tahoma, Geneva, Verdana, sans-serif;
            height: 100vh;
            overflow: hidden;
            background: url('https://images.unsplash.com/photo-1506905925346-21bda4d32df4?q=80&w=2070') center/cover no-repeat;
        }

        /* Рабочий стол */
        .desktop {
            height: calc(100% - 40px);
            padding: 20px;
            display: flex;
            flex-wrap: wrap;
            align-content: flex-start;
            gap: 20px;
        }

        /* Иконки на рабочем столе */
        .desktop-icon {
            width: 80px;
            text-align: center;
            cursor: pointer;
            padding: 8px;
            transition: background 0.2s;
            border-radius: 5px;
        }

        .desktop-icon:hover {
            background: rgba(255,255,255,0.2);
        }

        .desktop-icon img {
            width: 48px;
            height: 48px;
            display: block;
            margin: 0 auto 8px;
        }

        .desktop-icon span {
            color: white;
            font-size: 12px;
            text-shadow: 0 0 5px black;
            display: block;
        }

        /* Панель задач */
        .taskbar {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            height: 40px;
            background: rgba(32,32,32,0.95);
            backdrop-filter: blur(10px);
            display: flex;
            align-items: center;
            padding: 0 10px;
            gap: 10px;
            z-index: 1000;
        }

        .start-btn {
            background: #1a1a1a;
            color: white;
            border: none;
            padding: 0 20px;
            height: 32px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 14px;
        }

        .start-btn:hover {
            background: #2a2a2a;
        }

        .taskbar-icons {
            display: flex;
            gap: 5px;
            flex: 1;
        }

        .taskbar-app {
            width: 48px;
            height: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.2s;
        }

        .taskbar-app:hover {
            background: rgba(255,255,255,0.1);
        }

        .taskbar-app img {
            width: 24px;
            height: 24px;
        }

        .time {
            color: white;
            font-size: 12px;
            background: rgba(0,0,0,0.3);
            padding: 0 10px;
            border-radius: 5px;
            line-height: 32px;
        }

        /* Окно */
        .window {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 500px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.3);
            display: none;
            z-index: 2000;
            animation: fadeIn 0.2s;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translate(-50%, -48%); }
            to { opacity: 1; transform: translate(-50%, -50%); }
        }

        .window-header {
            background: #e5e5e5;
            padding: 12px 15px;
            border-radius: 8px 8px 0 0;
            display: flex;
            justify-content: space-between;
            cursor: move;
        }

        .window-title {
            font-weight: bold;
            font-size: 14px;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 18px;
            cursor: pointer;
            width: 28px;
            border-radius: 5px;
        }

        .close-btn:hover {
            background: rgba(0,0,0,0.1);
        }

        .window-content {
            padding: 20px;
            min-height: 200px;
        }

        /* Начальное меню */
        .start-menu {
            position: fixed;
            bottom: 45px;
            left: 10px;
            width: 400px;
            background: rgba(20,20,20,0.95);
            backdrop-filter: blur(20px);
            border-radius: 8px;
            display: none;
            z-index: 2000;
            color: white;
            padding: 15px;
        }

        .start-menu-header {
            display: flex;
            align-items: center;
            gap: 15px;
            padding-bottom: 15px;
            border-bottom: 1px solid #444;
        }

        .start-menu-apps {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-top: 15px;
        }

        .start-app {
            padding: 10px;
            border-radius: 5px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .start-app:hover {
            background: rgba(255,255,255,0.1);
        }

        .start-app img {
            width: 24px;
        }
    </style>
</head>
<body>

<div class="desktop">
    <div class="desktop-icon" onclick="openWindow('pcWindow')">
        <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'%3E%3Cpath d='M4 6h16v10H4V6zm2 2v6h12V8H6zm14-4H4c-1.1 0-2 .9-2 2v10c0 1.1.9 2 2 2h6v2H8v2h8v-2h-2v-2h6c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2z'/%3E%3C/svg%3E" alt="PC">
        <span>Этот компьютер</span>
    </div>
    <div class="desktop-icon" onclick="openWindow('browserWindow')">
        <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'%3E%3Cpath d='M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 14H9V8h2v8zm4 0h-2V8h2v8z'/%3E%3C/svg%3E" alt="Browser">
        <span>Microsoft Edge</span>
    </div>
</div>

<div class="taskbar">
    <button class="start-btn" onclick="toggleStartMenu()">🏁 Пуск</button>
    <div class="taskbar-icons">
        <div class="taskbar-app" onclick="openWindow('pcWindow')">
            <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'%3E%3Cpath d='M4 6h16v10H4V6zm2 2v6h12V8H6zm14-4H4c-1.1 0-2 .9-2 2v10c0 1.1.9 2 2 2h6v2H8v2h8v-2h-2v-2h6c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2z'/%3E%3C/svg%3E" alt="PC">
        </div>
        <div class="taskbar-app" onclick="openWindow('browserWindow')">
            <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'%3E%3Cpath d='M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 14H9V8h2v8zm4 0h-2V8h2v8z'/%3E%3C/svg%3E" alt="Edge">
        </div>
    </div>
    <div class="time" id="clock"></div>
</div>

<div class="start-menu" id="startMenu">
    <div class="start-menu-header">
        <div>👤</div>
        <div><strong>Пользователь</strong><br><span style="font-size:12px">Windows 10</span></div>
    </div>
    <div class="start-menu-apps">
        <div class="start-app" onclick="openWindow('pcWindow'); closeStartMenu()">
            <span>🖥️</span> Этот компьютер
        </div>
        <div class="start-app" onclick="openWindow('browserWindow'); closeStartMenu()">
            <span>🌐</span> Microsoft Edge
        </div>
    </div>
</div>

<div class="window" id="pcWindow">
    <div class="window-header" onmousedown="startDrag(event, 'pcWindow')">
        <span class="window-title">Этот компьютер</span>
        <button class="close-btn" onclick="closeWindow('pcWindow')">✕</button>
    </div>
    <div class="window-content">
        <p>📁 Локальный диск (C:)</p>
        <p>📁 Документы</p>
        <p>📁 Загрузки</p>
        <hr style="margin:15px 0">
        <p style="font-size:12px; color:#666">Ваш сайт работает в стиле Windows 10!</p>
    </div>
</div>

<div class="window" id="browserWindow">
    <div class="window-header" onmousedown="startDrag(event, 'browserWindow')">
        <span class="window-title">Microsoft Edge</span>
        <button class="close-btn" onclick="closeWindow('browserWindow')">✕</button>
    </div>
    <div class="window-content">
        <p>🌐 Добро пожаловать в интернет!</p>
        <p style="margin-top:10px">Этот сайт сделан в стиле Windows 10.</p>
        <p style="margin-top:10px; font-size:12px">Вы можете перемещать окна и открывать их с рабочего стола или панели задач.</p>
    </div>
</div>

<script>
    // Часы
    function updateClock() {
        const now = new Date();
        const timeStr = now.toLocaleTimeString('ru-RU', { hour: '2-digit', minute:'2-digit' });
        document.getElementById('clock').innerText = timeStr;
    }
    setInterval(updateClock, 1000);
    updateClock();

    // Окна
    function openWindow(id) {
        document.getElementById(id).style.display = 'block';
    }
    function closeWindow(id) {
        document.getElementById(id).style.display = 'none';
    }

    // Start Menu
    function toggleStartMenu() {
        const menu = document.getElementById('startMenu');
        menu.style.display = menu.style.display === 'block' ? 'none' : 'block';
    }
    function closeStartMenu() {
        document.getElementById('startMenu').style.display = 'none';
    }

    // Перетаскивание окон
    let dragActive = false;
    let dragElement = null;
    let dragOffsetX = 0, dragOffsetY = 0;

    function startDrag(e, winId) {
        const win = document.getElementById(winId);
        if (!win) return;
        dragActive = true;
        dragElement = win;
        const rect = win.getBoundingClientRect();
        dragOffsetX = e.clientX - rect.left;
        dragOffsetY = e.clientY - rect.top;
        win.style.top = rect.top + 'px';
        win.style.left = rect.left + 'px';
        win.style.transform = 'none';
        document.addEventListener('mousemove', onDragMove);
        document.addEventListener('mouseup', onDragEnd);
        e.preventDefault();
    }

    function onDragMove(e) {
        if (!dragActive || !dragElement) return;
        const newLeft = e.clientX - dragOffsetX;
        const newTop = e.clientY - dragOffsetY;
        dragElement.style.left = Math.max(0, newLeft) + 'px';
        dragElement.style.top = Math.max(0, newTop) + 'px';
    }

    function onDragEnd() {
        dragActive = false;
        dragElement = null;
        document.removeEventListener('mousemove', onDragMove);
        document.removeEventListener('mouseup', onDragEnd);
    }

    // Закрыть меню при клике вне его
    document.addEventListener('click', function(e) {
        const menu = document.getElementById('startMenu');
        const startBtn = document.querySelector('.start-btn');
        if (menu.style.display === 'block' && !menu.contains(e.target) && !startBtn.contains(e.target)) {
            menu.style.display = 'none';
        }
    });
</script>
</body>
</html>
