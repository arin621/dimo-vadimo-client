# dimo-vadimo-client
[deepseek_html_20260505_9d6eff.html](https://github.com/user-attachments/files/27391897/deepseek_html_20260505_9d6eff.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>DIMOVADIMO | MEGA ПОРТАЛ | АДМИН ПАНЕЛЬ</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background: #0a0a0f;
            font-family: 'Poppins', 'Inter', system-ui, sans-serif;
            color: #fff;
            overflow-x: hidden;
        }
        .bg-mega {
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: radial-gradient(circle at 20% 30%, #1a0a2e, #0a0a0f);
            z-index: -2;
        }
        .bg-mega::after {
            content: '';
            position: absolute;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: repeating-linear-gradient(45deg, rgba(255,68,204,0.03) 0px, rgba(255,68,204,0.03) 2px, transparent 2px, transparent 10px);
            pointer-events: none;
        }
        .wrapper { max-width: 1400px; margin: 0 auto; padding: 0 24px; position: relative; z-index: 2; }
        .glass-card {
            background: rgba(20, 20, 50, 0.6);
            backdrop-filter: blur(12px);
            border-radius: 28px;
            border: 1px solid rgba(255, 68, 204, 0.3);
            transition: 0.3s;
        }
        .glass-card:hover { transform: translateY(-5px); border-color: #ff44cc; }
        .btn-glow {
            background: linear-gradient(95deg, #ff44cc, #ff9900);
            border: none;
            padding: 10px 24px;
            border-radius: 60px;
            font-weight: 700;
            cursor: pointer;
            color: white;
        }
        .btn-outline {
            background: transparent;
            border: 1px solid #ff44cc;
            padding: 8px 20px;
            border-radius: 60px;
            color: #ff44cc;
            cursor: pointer;
        }
        .btn-gold {
            background: linear-gradient(135deg, #ffd700, #ff8c00);
            color: #1a1a2e;
            border: none;
            padding: 10px 24px;
            border-radius: 60px;
            font-weight: bold;
            cursor: pointer;
        }
        .nav-mega {
            display: flex;
            gap: 8px;
            justify-content: center;
            flex-wrap: wrap;
            background: rgba(0,0,0,0.4);
            backdrop-filter: blur(16px);
            border-radius: 60px;
            padding: 8px;
            margin: 20px 0;
        }
        .nav-item {
            padding: 8px 18px;
            border-radius: 60px;
            cursor: pointer;
            font-weight: 500;
            color: #aaa;
        }
        .nav-item.active { background: linear-gradient(95deg, #ff44cc, #ff9900); color: white; }
        .page { display: none; animation: fade 0.3s; }
        .page.active-page { display: block; }
        @keyframes fade { from { opacity: 0; transform: translateY(15px); } to { opacity: 1; } }
        .toast {
            position: fixed; bottom: 20px; right: 20px;
            background: #1a1a2e; border-left: 4px solid #ff44cc;
            padding: 12px 20px; border-radius: 16px; z-index: 9999;
        }
        .admin-badge { background: #ff0000; color: white; padding: 2px 10px; border-radius: 60px; font-size: 0.7rem; margin-left: 8px; }
        .config-card, .skin-card { cursor: pointer; }
        .selected { border: 2px solid #ff44cc; box-shadow: 0 0 20px #ff44cc; transform: scale(1.02); }
        .pass-track { background: rgba(0,0,0,0.5); border-radius: 60px; height: 60px; overflow: hidden; }
        .pass-fill { background: linear-gradient(90deg, #ffd700, #ff8c00); height: 100%; width: 0%; display: flex; align-items: center; justify-content: flex-end; padding-right: 20px; font-weight: bold; }
        .tier-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(100px, 1fr)); gap: 10px; max-height: 450px; overflow-y: auto; }
        .tier-item { background: rgba(0,0,0,0.6); border-radius: 16px; padding: 8px; text-align: center; position: relative; }
        .tier-item.claimed { background: linear-gradient(135deg, #ffd70020, #ff8c0020); border: 1px solid #ffd700; }
        .tier-level { position: absolute; top: -6px; left: -6px; background: #ffd700; color: #1a1a2e; border-radius: 60px; width: 22px; height: 22px; font-size: 10px; display: flex; align-items: center; justify-content: center; font-weight: bold; }
        input, textarea, select { background: rgba(0,0,0,0.5); border: 1px solid #ff44cc; border-radius: 16px; padding: 10px; color: white; }
    </style>
</head>
<body>
<div class="bg-mega"></div>
<div class="wrapper">
    <!-- ШАПКА -->
    <div class="flex flex-wrap justify-between items-center py-5 gap-3">
        <div class="flex items-center gap-2">
            <div class="text-3xl animate-pulse">⚡🌀</div>
            <div><span class="text-2xl font-black">DIMO<span style="color:#ff44cc;">VADIMO</span></span><div class="text-[9px] text-gray-400">MEGA | PASS | АДМИН</div></div>
        </div>
        <div class="flex gap-3 items-center flex-wrap">
            <div class="glass-card px-4 py-1 rounded-full text-sm">⭐ <span id="globalDV">0</span> DV</div>
            <div class="glass-card px-4 py-1 rounded-full text-sm">🎫 <span id="passLevelSpan">ур.1</span></div>
            <button id="openLoginBtn" class="btn-outline" style="padding: 6px 16px;">🔐 ВХОД</button>
            <span id="userNameDisplay" class="text-sm text-pink-300 hidden"></span>
            <button id="logoutBtn" class="btn-outline hidden" style="border-color:#ff4466;">🚪 ВЫЙТИ</button>
        </div>
    </div>

    <!-- НАВИГАЦИЯ (ВСЕ РАЗДЕЛЫ) -->
    <div class="nav-mega">
        <div class="nav-item active" data-page="home">🏠 ГЛАВНАЯ</div>
        <div class="nav-item" data-page="configs">⚙️ КОНФИГИ</div>
        <div class="nav-item" data-page="pass">⭐ DV PASS</div>
        <div class="nav-item" data-page="skins">🎨 СКИНЫ</div>
        <div class="nav-item" data-page="shop">🛒 МАГАЗИН</div>
        <div class="nav-item" data-page="profile">👤 ПРОФИЛЬ</div>
        <div class="nav-item" id="adminNavBtn" style="display:none;" data-page="admin">👑 АДМИН ПАНЕЛЬ</div>
    </div>

    <!-- ========== ГЛАВНАЯ ========== -->
    <div id="homePage" class="page active-page">
        <div class="grid lg:grid-cols-2 gap-8 py-8">
            <div class="glass-card p-8"><h1 class="text-5xl font-bold">ЧИТ НА <span style="color:#ff44cc;">РЕАЛЬНОСТЬ</span></h1><p class="my-4">Конфиги Димы и Вадима, DV Pass 30 уровней, эксклюзивные скины и админ панель!</p><button id="mainPassBtn" class="btn-glow">💎 К DV PASS</button></div>
            <div class="glass-card p-8 text-center"><div class="text-6xl">🎲</div><p class="mt-3">УНИКАЛЬНАЯ ФИЧА: <span id="uniqueFeature" class="text-pink-300 font-bold">? ? ?</span></p><button id="refreshFeature" class="btn-outline mt-3 text-sm">🔄 ДРУГАЯ ФИЧА</button></div>
        </div>
        <div class="glass-card p-6 text-center"><p class="text-gray-300">🔥 УНИКАЛЬНО: Каждый день новая случайная способность! Админ может выдавать всё что угодно.</p></div>
    </div>

    <!-- ========== КОНФИГИ (20+ штук) ========== -->
    <div id="configsPage" class="page">
        <h2 class="text-3xl font-bold text-center mb-6">⚡ ВСЕ КОНФИГИ (20+)</h2>
        <div id="configsGrid" class="grid md:grid-cols-3 lg:grid-cols-4 gap-4"></div>
        <div class="glass-card p-4 mt-6 text-center"><p>✨ АКТИВНЫЙ КОНФИГ: <span id="activeConfigSpan" class="text-pink-300">не выбран</span></p></div>
        <div class="glass-card p-6 mt-6"><h3 class="text-xl mb-3">🛠️ СОЗДАТЬ СВОЙ КОНФИГ</h3><input type="text" id="newConfigName" placeholder="Название" class="w-full mb-2"><input type="text" id="newConfigBonus" placeholder="Бонусы" class="w-full mb-2"><button id="createConfigBtn" class="btn-glow w-full">СОЗДАТЬ</button></div>
        <div id="customConfigsList" class="grid md:grid-cols-2 gap-4 mt-6"></div>
    </div>

    <!-- ========== DV PASS (30 УРОВНЕЙ) ========== -->
    <div id="passPage" class="page">
        <div class="glass-card p-6 text-center mb-6">
            <h1 class="text-3xl font-bold">⭐ DV PASS: 30 УРОВНЕЙ ⭐</h1>
            <div class="pass-track mt-4"><div class="pass-fill" id="passFillBar">УРОВЕНЬ 1 / 30</div></div>
            <button id="buyPassBtn" class="btn-gold mt-4">🔥 КУПИТЬ PASS — 490 DV</button>
        </div>
        <div class="tier-grid" id="tiersGrid"></div>
        <button id="getExpBtn" class="btn-outline w-full mt-4">📋 ЗАДАНИЯ ДЛЯ ОПЫТА</button>
    </div>

    <!-- ========== СКИНЫ (ЭКСКЛЮЗИВ) ========== -->
    <div id="skinsPage" class="page">
        <h2 class="text-3xl font-bold text-center mb-6">🎨 ЭКСКЛЮЗИВНЫЕ СКИНЫ</h2>
        <div id="skinsGrid" class="grid md:grid-cols-3 gap-4"></div>
        <div class="glass-card p-4 mt-6 text-center"><p>✨ ЭКИПИРОВАННЫЙ СКИН: <span id="activeSkinSpan" class="text-pink-300">не выбран</span></p></div>
    </div>

    <!-- ========== МАГАЗИН ========== -->
    <div id="shopPage" class="page">
        <div class="glass-card p-6 text-center"><h2 class="text-2xl mb-4">🛒 МАГАЗИН DV</h2><div class="grid md:grid-cols-3 gap-4"><div class="glass-card p-3"><div class="text-3xl">💎</div><p>100 DV</p><button class="btn-outline buyDV" data-amount="100">199₽</button></div><div class="glass-card p-3"><div class="text-3xl">💎💎💎</div><p>500 DV</p><button class="btn-outline buyDV" data-amount="500">899₽</button></div><div class="glass-card p-3"><div class="text-3xl">💎💎💎💎💎</div><p>1000 DV</p><button class="btn-outline buyDV" data-amount="1000">1599₽</button></div></div></div>
    </div>

    <!-- ========== ПРОФИЛЬ ========== -->
    <div id="profilePage" class="page">
        <div class="glass-card p-6 max-w-md mx-auto text-center"><h3 class="text-2xl mb-3">👤 ПРОФИЛЬ</h3><p>Ник: <span id="profileNick">Гость</span></p><p>⭐ DV: <span id="profileDV">0</span></p><p>🎭 Конфиг: <span id="profileConfig">—</span></p><p>🎨 Скин: <span id="profileSkin">—</span></p><p>🏆 Роль: <span id="profileRole">user</span></p><p>📊 Уровень Pass: <span id="profilePassLevel">1</span></p><button id="dailyBonusBtn" class="btn-glow mt-4">🎁 ЕЖЕДНЕВНЫЙ БОНУС (+5 DV)</button></div>
        <div class="glass-card p-6 mt-6"><h3>📜 ПОЛУЧЕННЫЕ НАГРАДЫ PASS</h3><div id="profileRewardsList" class="text-sm text-gray-400 mt-2"></div></div>
    </div>

    <!-- ========== АДМИН ПАНЕЛЬ (МОЩНАЯ) ========== -->
    <div id="adminPage" class="page">
        <div class="glass-card p-8">
            <h2 class="text-3xl font-bold mb-2">👑 АДМИН ПАНЕЛЬ</h2>
            <p class="text-red-400 mb-6">⚠️ ТОЛЬКО ДЛЯ АДМИНИСТРАТОРА</p>
            
            <div class="grid lg:grid-cols-2 gap-6">
                <!-- Управление пользователями -->
                <div class="glass-card p-4"><h3 class="text-xl mb-3">👥 ВСЕ ПОЛЬЗОВАТЕЛИ</h3><div id="adminUsersList" class="max-h-60 overflow-y-auto space-y-2"></div></div>
                
                <!-- Выдача валюты -->
                <div class="glass-card p-4"><h3 class="text-xl mb-3">💰 ВЫДАТЬ DV</h3><select id="adminUserSelect" class="w-full mb-2"></select><input type="number" id="adminDvAmount" placeholder="Количество DV" class="w-full mb-2"><button id="adminGiveDvBtn" class="btn-glow w-full">ВЫДАТЬ DV</button></div>
                
                <!-- Выдача конфигов -->
                <div class="glass-card p-4"><h3 class="text-xl mb-3">⚙️ ВЫДАТЬ КОНФИГ</h3><select id="adminUserConfigSelect" class="w-full mb-2"></select><select id="adminConfigSelect" class="w-full mb-2"><option value="🧊 КОНФИГ ДИМЫ">Конфиг Димы</option><option value="🔥 КОНФИГ ВАДИМА">Конфиг Вадима</option><option value="🌙 НОЧНОЙ ВОЛК">Ночной Волк</option><option value="☀️ СОЛНЕЧНЫЙ">Солнечный</option><option value="⚡ ГРОЗОВОЙ">Грозовой</option><option value="❄️ ЛЕДЯНОЙ ДРАКОН">Ледяной Дракон</option><option value="🔥 ОГНЕННЫЙ ФЕНИКС">Огненный Феникс</option><option value="💀 ПРИЗРАК">Призрак</option><option value="👑 БОЖЕСТВЕННЫЙ">Божественный</option><option value="🌪️ ВИХРЬ">Вихрь</option><option value="🛡️ НЕПОБЕДИМЫЙ">Непобедимый</option></select><button id="adminGiveConfigBtn" class="btn-glow w-full">ВЫДАТЬ КОНФИГ</button></div>
                
                <!-- Выдача скинов -->
                <div class="glass-card p-4"><h3 class="text-xl mb-3">🎨 ВЫДАТЬ СКИН</h3><select id="adminUserSkinSelect" class="w-full mb-2"></select><select id="adminSkinSelect" class="w-full mb-2"><option value="✨ ЗОЛОТОЙ СКИН">Золотой скин</option><option value="🌈 НЕОНОВЫЙ СКИН">Неоновый скин</option><option value="🤖 КИБЕРПАНК СКИН">Киберпанк скин</option><option value="🐉 ДРАКОНИЙ СКИН">Драконий скин</option><option value="👼 АНГЕЛЬСКИЙ СКИН">Ангельский скин</option><option value="💀 ДЕМОНИЧЕСКИЙ СКИН">Демонический скин</option></select><button id="adminGiveSkinBtn" class="btn-glow w-full">ВЫДАТЬ СКИН</button></div>
                
                <!-- Выдача ролей -->
                <div class="glass-card p-4"><h3 class="text-xl mb-3">🏆 ВЫДАТЬ РОЛЬ</h3><select id="adminUserRoleSelect" class="w-full mb-2"></select><select id="adminRoleSelect" class="w-full mb-2"><option value="user">👤 USER</option><option value="admin">👑 АДМИН</option><option value="vip">💎 VIP</option><option value="legend">🌟 ЛЕГЕНДА</option><option value="moder">🛡️ МОДЕРАТОР</option></select><button id="adminGiveRoleBtn" class="btn-glow w-full">ВЫДАТЬ РОЛЬ</button></div>
                
                <!-- Управление Pass'ом -->
                <div class="glass-card p-4"><h3 class="text-xl mb-3">🎫 УПРАВЛЕНИЕ PASS'ОМ</h3><select id="adminUserPassSelect" class="w-full mb-2"></select><input type="number" id="adminPassLevel" placeholder="Уровень Pass (1-30)" class="w-full mb-2"><button id="adminSetPassLevelBtn" class="btn-glow w-full">УСТАНОВИТЬ УРОВЕНЬ</button><button id="adminGivePassBtn" class="btn-outline w-full mt-2">ВЫДАТЬ DV PASS</button></div>
                
                <!-- Глобальные настройки -->
                <div class="glass-card p-4"><h3 class="text-xl mb-3">🌍 ГЛОБАЛЬНЫЕ</h3><button id="adminResetAllBtn" class="btn-outline w-full mb-2" style="border-color:#ff4466;">⚠️ СБРОСИТЬ ВСЕХ</button><button id="adminGiveAllBtn" class="btn-outline w-full">🎁 ВЫДАТЬ ВСЕМ 100 DV</button></div>
            </div>
        </div>
    </div>
</div>

<!-- МОДАЛКА ЗАДАНИЙ -->
<div id="questsModal" style="display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.9); backdrop-filter:blur(10px); z-index:10000; justify-content:center; align-items:center;">
    <div class="glass-card p-6 w-96"><h3 class="text-xl mb-3">📋 ЗАДАНИЯ (+ опыт для Pass)</h3><div id="questListModal"></div><button id="closeQuestsModal" class="btn-outline w-full mt-4">ЗАКРЫТЬ</button></div>
</div>

<!-- МОДАЛКА ВХОДА -->
<div id="authModal" style="display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.8); backdrop-filter:blur(10px); z-index:10000; justify-content:center; align-items:center;">
    <div class="glass-card p-6 w-96 text-center"><h3>🔐 ВХОД</h3><input id="loginInput" placeholder="Никнейм" class="w-full p-2 rounded bg-black/50 my-3"><button id="doLogin" class="btn-glow w-full">ВОЙТИ</button><button id="closeAuth" class="btn-outline w-full mt-3">ЗАКРЫТЬ</button></div>
</div>

<script>
    // ========== MEGA СИСТЕМА ==========
    let currentUser = localStorage.getItem("dv_mega_user") || null;
    let users = JSON.parse(localStorage.getItem("dv_mega_db")) || {};
    const ADMIN_NAME = "admin"; // ТОЛЬКО ТЫ АДМИН! Войди под ником "admin"

    // УНИКАЛЬНЫЕ ФИЧИ
    const uniqueFeatures = ["🎲 +20% к удаче сегодня", "⚡ +30% скорости", "💪 +50% силы", "🍀 Находки x2", "😎 +100% харизма", "🛡️ Защита +40%", "💰 +30% денег", "🎨 +1 к скину", "🧠 +25% IQ", "🔥 Криты x1.5"];
    function updateUniqueFeature() { let f = uniqueFeatures[Math.floor(Math.random()*uniqueFeatures.length)]; document.getElementById("uniqueFeature").innerText = f; localStorage.setItem("dailyFeature", f); }
    document.getElementById("refreshFeature")?.addEventListener("click", updateUniqueFeature);
    if(localStorage.getItem("dailyFeature")) document.getElementById("uniqueFeature").innerText = localStorage.getItem("dailyFeature");
    else updateUniqueFeature();

    // КОНФИГИ (20+ штук)
    const allConfigs = [
        { name: "🧊 КОНФИГ ДИМЫ", bonus: "+50% интеллект, +30% защита", emoji: "🧊" },
        { name: "🔥 КОНФИГ ВАДИМА", bonus: "+50% сила, +40% удача", emoji: "🔥" },
        { name: "🌙 НОЧНОЙ ВОЛК", bonus: "+30% скорость, +20% скрытность", emoji: "🌙" },
        { name: "☀️ СОЛНЕЧНЫЙ", bonus: "+40% энергия, +20% харизма", emoji: "☀️" },
        { name: "⚡ ГРОЗОВОЙ", bonus: "+50% крит урон, +25% молнии", emoji: "⚡" },
        { name: "❄️ ЛЕДЯНОЙ ДРАКОН", bonus: "+60% контроль, +30% замедление", emoji: "❄️" },
        { name: "🔥 ОГНЕННЫЙ ФЕНИКС", bonus: "+70% сила, +30% возрождение", emoji: "🔥" },
        { name: "💀 ПРИЗРАК", bonus: "+50% невидимость, +30% вампиризм", emoji: "💀" },
        { name: "👑 БОЖЕСТВЕННЫЙ", bonus: "+100% ко всему", emoji: "👑" },
        { name: "🌪️ ВИХРЬ", bonus: "+80% скорость, +20% уклонение", emoji: "🌪️" },
        { name: "🛡️ НЕПОБЕДИМЫЙ", bonus: "+90% защита, +30% отражение", emoji: "🛡️" }
    ];

    const allSkins = [
        { name: "✨ ЗОЛОТОЙ СКИН", emoji: "✨" }, { name: "🌈 НЕОНОВЫЙ СКИН", emoji: "🌈" },
        { name: "🤖 КИБЕРПАНК СКИН", emoji: "🤖" }, { name: "🐉 ДРАКОНИЙ СКИН", emoji: "🐉" },
        { name: "👼 АНГЕЛЬСКИЙ СКИН", emoji: "👼" }, { name: "💀 ДЕМОНИЧЕСКИЙ СКИН", emoji: "💀" }
    ];

    // НАГРАДЫ PASS (30 уровней)
    const tierRewards = [];
    for(let i=1;i<=30;i++){
        if(i%5===0) tierRewards.push({ level:i, icon:"🎨", name:`Скин ${i/5}`, type:"skin", skin:allSkins[(i/5)-1]?.name });
        else if(i%3===0) tierRewards.push({ level:i, icon:"⚙️", name:`Конфиг ${Math.floor(i/3)}`, type:"config", config:allConfigs[(i/3)-1]?.name });
        else tierRewards.push({ level:i, icon:"💎", name:`${i*3} DV`, type:"gems", amount:i*3 });
    }
    tierRewards[29] = { level:30, icon:"🏆", name:"ЛЕГЕНДАРНЫЙ КОМБО", type:"legendary", skin:"DV БОГ СКИН", config:"АБСОЛЮТ КОНФИГ" };

    function showToast(msg) { let t=document.createElement("div"); t.className="toast"; t.innerText=msg; document.body.appendChild(t); setTimeout(()=>t.remove(),2500); }
    function saveUsers() { localStorage.setItem("dv_mega_db", JSON.stringify(users)); }
    
    function updateUI() {
        if(currentUser && users[currentUser]){
            document.getElementById("openLoginBtn").style.display="none";
            document.getElementById("userNameDisplay").style.display="inline-block";
            document.getElementById("userNameDisplay").innerHTML=`👤 ${currentUser}`;
            document.getElementById("logoutBtn").style.display="inline-block";
            document.getElementById("globalDV").innerText = users[currentUser].dv || 0;
            document.getElementById("profileDV").innerText = users[currentUser].dv || 0;
            document.getElementById("profileNick").innerText = currentUser;
            document.getElementById("profileConfig").innerText = users[currentUser].activeConfig || "—";
            document.getElementById("profileSkin").innerText = users[currentUser].activeSkin || "—";
            document.getElementById("profileRole").innerText = users[currentUser].role || "user";
            let passLvl = users[currentUser].passLevel || 1;
            document.getElementById("profilePassLevel").innerText = passLvl;
            document.getElementById("passLevelSpan").innerHTML = `ур.${passLvl}`;
            document.getElementById("activeConfigSpan").innerText = users[currentUser].activeConfig || "не выбран";
            document.getElementById("activeSkinSpan").innerText = users[currentUser].activeSkin || "не выбран";
            if(currentUser === ADMIN_NAME || users[currentUser]?.role === "admin") document.getElementById("adminNavBtn").style.display="inline-block";
            else document.getElementById("adminNavBtn").style.display="none";
            renderConfigs();
            renderSkins();
            renderTiers();
            renderProfileRewards();
            if(users[currentUser].role === "admin") renderAdminPanel();
        } else {
            document.getElementById("openLoginBtn").style.display="inline-block";
            document.getElementById("userNameDisplay").style.display="none";
            document.getElementById("logoutBtn").style.display="none";
            document.getElementById("passLevelSpan").innerHTML = "ур.1";
        }
    }

    function renderConfigs(){
        let container = document.getElementById("configsGrid");
        if(!container) return;
        let user = users[currentUser] || {};
        let active = user.activeConfig;
        container.innerHTML = "";
        allConfigs.forEach(cfg => {
            container.innerHTML += `<div class="glass-card p-3 text-center config-card ${active===cfg.name ? 'selected' : ''}" data-name="${cfg.name}"><div class="text-4xl">${cfg.emoji}</div><div class="font-bold text-sm">${cfg.name}</div><div class="text-xs text-gray-300">${cfg.bonus}</div><button class="btn-outline text-sm mt-2 equipConfigBtn">ЭКИПИРОВАТЬ</button></div>`;
        });
        document.querySelectorAll(".equipConfigBtn").forEach(btn=>{
            btn.addEventListener("click",(e)=>{
                if(!currentUser){ showToast("Войдите"); return; }
                let card = btn.closest(".config-card");
                let name = card.dataset.name;
                users[currentUser].activeConfig = name;
                saveUsers(); updateUI(); showToast(`⚙️ Конфиг "${name}" экипирован!`);
            });
        });
        let customContainer = document.getElementById("customConfigsList");
        if(customContainer && currentUser && users[currentUser].customConfigs){
            let custom = users[currentUser].customConfigs || [];
            customContainer.innerHTML = "";
            custom.forEach((cfg,idx)=>{
                customContainer.innerHTML += `<div class="glass-card p-3 text-center"><div class="text-3xl">🛠️</div><div class="font-bold">${cfg.name}</div><div class="text-xs">${cfg.bonus}</div><button class="btn-outline text-sm mt-2 equipCustomBtn" data-idx="${idx}">ЭКИПИРОВАТЬ</button><button class="btn-outline text-sm mt-2 deleteCustomBtn" data-idx="${idx}" style="border-color:#ff4466;">УДАЛИТЬ</button></div>`;
            });
            document.querySelectorAll(".equipCustomBtn").forEach(btn=>{ btn.addEventListener("click",()=>{ let idx=parseInt(btn.dataset.idx); users[currentUser].activeConfig = users[currentUser].customConfigs[idx].name; saveUsers(); updateUI(); showToast("Конфиг экипирован!"); }); });
            document.querySelectorAll(".deleteCustomBtn").forEach(btn=>{ btn.addEventListener("click",()=>{ let idx=parseInt(btn.dataset.idx); users[currentUser].customConfigs.splice(idx,1); saveUsers(); renderConfigs(); showToast("Удалено"); }); });
        }
    }

    function renderSkins(){
        let container = document.getElementById("skinsGrid");
        if(!container) return;
        let user = users[currentUser] || {};
        let active = user.activeSkin;
        container.innerHTML = "";
        allSkins.forEach(skin => {
            let owned = user.skins?.includes(skin.name) || (currentUser===ADMIN_NAME);
            container.innerHTML += `<div class="glass-card p-3 text-center skin-card ${active===skin.name ? 'selected' : ''}" data-name="${skin.name}"><div class="text-5xl">${skin.emoji}</div><div class="font-bold text-sm">${skin.name}</div>${owned ? `<button class="btn-outline text-sm mt-2 equipSkinBtn">ЭКИПИРОВАТЬ</button>` : `<button class="btn-outline text-sm mt-2 buySkinBtn" data-skin="${skin.name}" data-price="100">КУПИТЬ (100 DV)</button>`}</div>`;
        });
        document.querySelectorAll(".equipSkinBtn").forEach(btn=>{ btn.addEventListener("click",()=>{ let card=btn.closest(".skin-card"); users[currentUser].activeSkin=card.dataset.name; saveUsers(); updateUI(); showToast("Скин экипирован!"); }); });
        document.querySelectorAll(".buySkinBtn").forEach(btn=>{ btn.addEventListener("click",()=>{ if(!currentUser){ showToast("Войдите"); return; } let skin=btn.dataset.skin, price=100; if((users[currentUser].dv||0)>=price){ users[currentUser].dv-=price; if(!users[currentUser].skins) users[currentUser].skins=[]; users[currentUser].skins.push(skin); saveUsers(); updateUI(); showToast(`🎨 Куплен скин: ${skin}!`); } else showToast("Не хватает DV"); }); });
    }

    // DV PASS
    function renderTiers(){
        let container = document.getElementById("tiersGrid");
        if(!container || !currentUser) return;
        let user = users[currentUser];
        let lvl = user.passLevel || 1;
        let hasPass = user.hasPass || false;
        let claimed = user.claimedRewards || [];
        container.innerHTML = "";
        for(let i=0;i<tierRewards.length;i++){
            let r = tierRewards[i];
            let levelNum = i+1;
            let canClaim = (hasPass || levelNum<=10) && levelNum<=lvl && !claimed.includes(levelNum);
            container.innerHTML += `<div class="tier-item ${claimed.includes(levelNum)?'claimed':''}"><div class="tier-level">${levelNum}</div><div class="text-2xl">${r.icon}</div><div class="text-xs font-bold">${r.name}</div>${canClaim ? `<button class="btn-outline text-xs mt-1 claimTierBtn" data-level="${levelNum}">ЗАБРАТЬ</button>` : claimed.includes(levelNum) ? `<span class="text-green-400 text-xs">✅</span>` : `<span class="text-gray-500 text-xs">🔒</span>`}</div>`;
        }
        let percent = (lvl/30)*100;
        document.getElementById("passFillBar").style.width = `${percent}%`;
        document.getElementById("passFillBar").innerHTML = `УРОВЕНЬ ${lvl} / 30`;
        document.querySelectorAll(".claimTierBtn").forEach(btn=>btn.addEventListener("click",()=>claimReward(parseInt(btn.dataset.level))));
    }

    function claimReward(level){
        let user = users[currentUser];
        let hasPass = user.hasPass;
        if(level>10 && !hasPass){ showToast("Купи DV Pass!"); return; }
        let reward = tierRewards[level-1];
        if(reward.type === "gems"){ user.dv = (user.dv||0)+reward.amount; showToast(`💎 +${reward.amount} DV`); }
        if(reward.type === "skin"){ if(!user.skins) user.skins=[]; user.skins.push(reward.skin); showToast(`🎨 Скин: ${reward.skin}`); }
        if(reward.type === "config"){ if(!user.passConfigs) user.passConfigs=[]; user.passConfigs.push(reward.config); showToast(`⚙️ Конфиг: ${reward.config}`); }
        if(reward.type === "legendary"){ user.dv = (user.dv||0)+150; if(!user.skins) user.skins=[]; user.skins.push(reward.skin); if(!user.passConfigs) user.passConfigs=[]; user.passConfigs.push(reward.config); showToast(`🏆 ЛЕГЕНДАРНО! +150 DV, ${reward.skin}, ${reward.config}`); }
        if(!user.claimedRewards) user.claimedRewards=[];
        user.claimedRewards.push(level);
        saveUsers();
        renderTiers();
        renderProfileRewards();
        updateUI();
    }

    function renderProfileRewards(){
        let container = document.getElementById("profileRewardsList");
        if(!container || !currentUser) return;
        let claimed = users[currentUser].claimedRewards || [];
        if(claimed.length===0){ container.innerHTML="Нет полученных наград"; return; }
        container.innerHTML = claimed.sort((a,b)=>a-b).map(l=>`🎁 Уровень ${l}: ${tierRewards[l-1].name}`).join("<br>");
    }

    // ЗАДАНИЯ НА ОПЫТ
    const passQuests = [{id:0,text:"🏃‍♂️ 3000 шагов",xp:1},{id:1,text:"😊 5 улыбок",xp:1},{id:2,text:"📚 15 стр",xp:2},{id:3,text:"💪 15 отжиманий",xp:2},{id:4,text:"🎮 поиграть 30мин",xp:1}];
    function openQuests(){
        let modal = document.getElementById("questsModal");
        let container = document.getElementById("questListModal");
        let user = users[currentUser];
        let completed = user.completedQuests || [];
        let today = new Date().toDateString();
        if(user.lastQuestDate !== today){ user.completedQuests=[]; user.lastQuestDate=today; saveUsers(); completed=[]; }
        container.innerHTML = "";
        passQuests.forEach(q=>{
            let done = completed.includes(q.id);
            container.innerHTML += `<div class="flex justify-between items-center my-2"><span>${q.text} (+${q.xp} XP уровень)</span>${!done?`<button class="btn-outline text-sm doQuestBtn" data-id="${q.id}" data-xp="${q.xp}">✅</button>`:`<span class="text-green-400">✔️</span>`}</div>`;
        });
        modal.style.display="flex";
        document.querySelectorAll(".doQuestBtn").forEach(btn=>{
            btn.addEventListener("click",()=>{
                let qid=parseInt(btn.dataset.id), xp=parseInt(btn.dataset.xp);
                if(!user.completedQuests.includes(qid)){
                    user.completedQuests.push(qid);
                    let lvl=user.passLevel||1, prog=(user.passProgress||0)+xp, add=0;
                    while(prog>=10){ prog-=10; add++; }
                    user.passLevel = Math.min(lvl+add,30);
                    user.passProgress = prog;
                    saveUsers();
                    showToast(`✅ +${xp} XP! Уровень ${user.passLevel}`);
                    renderTiers(); updateUI();
                    openQuests();
                }
            });
        });
    }
    document.getElementById("getExpBtn")?.addEventListener("click",openQuests);
    document.getElementById("closeQuestsModal")?.addEventListener("click",()=>document.getElementById("questsModal").style.display="none");
    document.getElementById("buyPassBtn")?.addEventListener("click",()=>{ if(users[currentUser]?.dv>=490){ users[currentUser].dv-=490; users[currentUser].hasPass=true; saveUsers(); updateUI(); showToast("🎉 DV Pass активирован!"); } else showToast("Не хватает DV"); });
    document.getElementById("mainPassBtn")?.addEventListener("click",()=>document.querySelector("[data-page='pass']").click());
    document.querySelectorAll(".buyDV").forEach(btn=>btn.addEventListener("click",()=>{ if(currentUser){ users[currentUser].dv=(users[currentUser].dv||0)+parseInt(btn.dataset.amount); saveUsers(); updateUI(); showToast(`💎 +${btn.dataset.amount} DV`); } else showToast("Войдите"); }));
    document.getElementById("dailyBonusBtn")?.addEventListener("click",()=>{ let today=new Date().toDateString(); if(users[currentUser]?.lastDaily!==today){ users[currentUser].dv=(users[currentUser].dv||0)+5; users[currentUser].lastDaily=today; saveUsers(); updateUI(); showToast("🎁 +5 DV"); } else showToast("Уже получали"); });
    document.getElementById("createConfigBtn")?.addEventListener("click",()=>{ let name=document.getElementById("newConfigName").value.trim(), bonus=document.getElementById("newConfigBonus").value.trim(); if(name&&bonus){ if(!users[currentUser].customConfigs) users[currentUser].customConfigs=[]; users[currentUser].customConfigs.push({name,bonus}); saveUsers(); renderConfigs(); showToast(`✨ Конфиг "${name}" создан!`); } else showToast("Введите всё"); });

    // АДМИН ПАНЕЛЬ (МОЩНАЯ)
    function renderAdminPanel(){
        if(!currentUser || (currentUser !== ADMIN_NAME && users[currentUser]?.role !== "admin")) return;
        let userList = Object.keys(users);
        let container = document.getElementById("adminUsersList");
        let selects = ["adminUserSelect","adminUserConfigSelect","adminUserSkinSelect","adminUserRoleSelect","adminUserPassSelect"];
        selects.forEach(id=>{ let sel=document.getElementById(id); if(sel){ sel.innerHTML=""; userList.forEach(u=>{ sel.innerHTML+=`<option value="${u}">${u} (${users[u].role||"user"})</option>`; }); } });
        if(container) container.innerHTML = userList.map(u=>`<div class="glass-card p-2 flex justify-between"><span>${u}</span><span class="text-pink-300">${users[u].dv||0} DV | ур.${users[u].passLevel||1} | ${users[u].role||"user"}</span></div>`).join("");
    }

    document.getElementById("adminGiveDvBtn")?.addEventListener("click",()=>{ let user=document.getElementById("adminUserSelect").value, amount=parseInt(document.getElementById("adminDvAmount").value); if(user && users[user]){ users[user].dv=(users[user].dv||0)+amount; saveUsers(); renderAdminPanel(); updateUI(); showToast(`✅ Выдано ${amount} DV пользователю ${user}`); } });
    document.getElementById("adminGiveConfigBtn")?.addEventListener("click",()=>{ let user=document.getElementById("adminUserConfigSelect").value, config=document.getElementById("adminConfigSelect").value; if(user && users[user]){ if(!users[user].passConfigs) users[user].passConfigs=[]; users[user].passConfigs.push(config); saveUsers(); showToast(`✅ Конфиг "${config}" выдан ${user}`); } });
    document.getElementById("adminGiveSkinBtn")?.addEventListener("click",()=>{ let user=document.getElementById("adminUserSkinSelect").value, skin=document.getElementById("adminSkinSelect").value; if(user && users[user]){ if(!users[user].skins) users[user].skins=[]; users[user].skins.push(skin); saveUsers(); showToast(`✅ Скин "${skin}" выдан ${user}`); } });
    document.getElementById("adminGiveRoleBtn")?.addEventListener("click",()=>{ let user=document.getElementById("adminUserRoleSelect").value, role=document.getElementById("adminRoleSelect").value; if(user && users[user]){ users[user].role=role; saveUsers(); renderAdminPanel(); updateUI(); showToast(`✅ Роль "${role}" выдана ${user}`); } });
    document.getElementById("adminSetPassLevelBtn")?.addEventListener("click",()=>{ let user=document.getElementById("adminUserPassSelect").value, level=parseInt(document.getElementById("adminPassLevel").value); if(user && users[user] && level>=1 && level<=30){ users[user].passLevel=level; saveUsers(); updateUI(); showToast(`✅ Уровень Pass ${level} установлен ${user}`); } });
    document.getElementById("adminGivePassBtn")?.addEventListener("click",()=>{ let user=document.getElementById("adminUserPassSelect").value; if(user && users[user]){ users[user].hasPass=true; saveUsers(); updateUI(); showToast(`✅ DV Pass выдан ${user}`); } });
    document.getElementById("adminGiveAllBtn")?.addEventListener("click",()=>{ Object.keys(users).forEach(u=>{ users[u].dv=(users[u].dv||0)+100; }); saveUsers(); renderAdminPanel(); updateUI(); showToast("✅ Всем выдано 100 DV"); });
    document.getElementById("adminResetAllBtn")?.addEventListener("click",()=>{ if(confirm("ВСЕ ДАННЫЕ БУДУТ УДАЛЕНЫ!")){ localStorage.clear(); location.reload(); } });

    // АВТОРИЗАЦИЯ
    const authModal = document.getElementById("authModal");
    document.getElementById("openLoginBtn")?.addEventListener("click",()=>authModal.style.display="flex");
    document.getElementById("closeAuth")?.addEventListener("click",()=>authModal.style.display="none");
    document.getElementById("doLogin")?.addEventListener("click",()=>{
        let name = document.getElementById("loginInput").value.trim();
        if(!name){ showToast("Введи ник"); return; }
        if(!users[name]) users[name]={ dv:100, role: (name===ADMIN_NAME ? "admin" : "user"), activeConfig:null, activeSkin:null, skins:[], passLevel:1, passProgress:0, hasPass:false, claimedRewards:[], customConfigs:[], completedQuests:[], passConfigs:[] };
        currentUser=name;
        localStorage.setItem("dv_mega_user",currentUser);
        saveUsers();
        authModal.style.display="none";
        updateUI();
        showToast(`Добро пожаловать, ${name}! ${name===ADMIN_NAME ? "Ты АДМИН!" : ""}`);
    });
    document.getElementById("logoutBtn")?.addEventListener("click",()=>{ currentUser=null; localStorage.removeItem("dv_mega_user"); updateUI(); showToast("Вы вышли"); });

    // НАВИГАЦИЯ
    document.querySelectorAll(".nav-item").forEach(item=>{
        item.addEventListener("click",()=>{
            let page = item.dataset.page+"Page";
            document.querySelectorAll(".page").forEach(p=>p.classList.remove("active-page"));
            document.getElementById(page).classList.add("active-page");
            document.querySelectorAll(".nav-item").forEach(n=>n.classList.remove("active"));
            item.classList.add("active");
            if(page === "adminPage" && currentUser !== ADMIN_NAME && users[currentUser]?.role !== "admin") showToast("Доступ только у админа!");
            if(page === "adminPage" && (currentUser === ADMIN_NAME || users[currentUser]?.role === "admin")) renderAdminPanel();
        });
    });

    updateUI();
</script>
</body>
</html>
