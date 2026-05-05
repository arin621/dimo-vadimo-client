<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>DIMOVADIMO | DV PASS | КОНФИГИ | ИГРЫ | РАНГИ</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background: radial-gradient(circle at 20% 30%, #1a0a2e, #0a0a0f);
            font-family: 'Poppins', 'Inter', system-ui, sans-serif;
            color: #fff;
            min-height: 100vh;
        }
        .wrapper { max-width: 1400px; margin: 0 auto; padding: 0 24px; }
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
            padding: 10px 20px;
            border-radius: 60px;
            font-weight: bold;
            cursor: pointer;
            color: white;
        }
        .btn-outline {
            background: transparent;
            border: 1px solid #ff44cc;
            padding: 8px 16px;
            border-radius: 60px;
            color: #ff44cc;
            cursor: pointer;
        }
        .btn-gold {
            background: linear-gradient(135deg, #ffd700, #ff8c00);
            color: #1a1a2e;
            border: none;
            padding: 10px 20px;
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
        .pass-track {
            background: rgba(0,0,0,0.5);
            border-radius: 60px;
            height: 60px;
            overflow: hidden;
        }
        .pass-fill {
            background: linear-gradient(90deg, #ffd700, #ff8c00);
            height: 100%;
            width: 0%;
            display: flex;
            align-items: center;
            justify-content: flex-end;
            padding-right: 20px;
            font-weight: bold;
        }
        .rank-badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 60px;
            font-size: 0.7rem;
            font-weight: bold;
        }
        .rank-iron { background: #6c6c6c; color: white; }
        .rank-bronze { background: #cd7f32; color: white; }
        .rank-silver { background: #c0c0c0; color: black; }
        .rank-gold { background: #ffd700; color: black; }
        .rank-platinum { background: #00bfff; color: white; }
        .rank-diamond { background: #b9f2ff; color: black; }
        .rank-legend { background: linear-gradient(95deg, #ff44cc, #ff9900); color: white; }
        .game-card { cursor: pointer; transition: 0.2s; }
        .game-card:hover { transform: scale(1.02); box-shadow: 0 0 20px #ff44cc; }
        input, select { background: rgba(0,0,0,0.5); border: 1px solid #ff44cc; border-radius: 16px; padding: 10px; color: white; }
        .clicker-btn { font-size: 2rem; padding: 20px; width: 100%; cursor: pointer; transition: 0.1s; }
        .clicker-btn:active { transform: scale(0.95); }
    </style>
</head>
<body>
<div class="wrapper">
    <!-- ШАПКА -->
    <div class="flex flex-wrap justify-between items-center py-5 gap-3">
        <div class="flex items-center gap-2">
            <div class="text-3xl">⚡🌀</div>
            <div><span class="text-2xl font-black">DIMO<span style="color:#ff44cc;">VADIMO</span></span><div class="text-[9px] text-gray-400">PASS | КОНФИГИ | ИГРЫ</div></div>
        </div>
        <div class="flex gap-3 items-center flex-wrap">
            <div class="glass-card px-4 py-1 rounded-full">⭐ <span id="globalDV">0</span> DV</div>
            <div class="glass-card px-4 py-1 rounded-full">🎫 <span id="passLevel">ур.1</span></div>
            <button id="openLoginBtn" class="btn-outline" style="padding: 6px 16px;">🔐 ВХОД</button>
            <span id="userNameDisplay" class="text-sm text-pink-300 hidden"></span>
            <button id="logoutBtn" class="btn-outline hidden" style="border-color:#ff4466;">🚪 ВЫЙТИ</button>
        </div>
    </div>

    <!-- НАВИГАЦИЯ -->
    <div class="nav-mega">
        <div class="nav-item active" data-page="home">🏠 ГЛАВНАЯ</div>
        <div class="nav-item" data-page="configs">⚙️ КОНФИГИ</div>
        <div class="nav-item" data-page="pass">🎫 DV PASS</div>
        <div class="nav-item" data-page="games">🎮 ИГРЫ</div>
        <div class="nav-item" data-page="profile">👤 ПРОФИЛЬ</div>
        <div class="nav-item" data-page="admin" id="adminNavBtn" style="display:none;">👑 АДМИН</div>
    </div>

    <!-- ГЛАВНАЯ -->
    <div id="homePage" class="page active-page">
        <div class="grid lg:grid-cols-2 gap-8 py-8">
            <div class="glass-card p-8"><h1 class="text-5xl font-bold">ЧИТ НА <span style="color:#ff44cc;">РЕАЛЬНОСТЬ</span></h1><p class="my-4">Повышай DV Pass, открывай конфиги, играй в игры и становись легендой!</p><button class="btn-glow" id="toPassBtn">🎫 К DV PASS</button></div>
            <div class="glass-card p-8 text-center"><div class="text-6xl">🏆</div><p class="mt-3">ТВОЙ РАНГ:</p><div id="rankDisplay" class="rank-badge rank-iron mt-2">ЖЕЛЕЗО</div></div>
        </div>
    </div>

    <!-- КОНФИГИ (20+ штук) -->
    <div id="configsPage" class="page">
        <h2 class="text-3xl font-bold text-center mb-6">⚙️ ВСЕ КОНФИГИ</h2>
        <div id="configsGrid" class="grid md:grid-cols-3 lg:grid-cols-4 gap-4"></div>
        <div class="glass-card p-4 mt-6 text-center"><p>✨ АКТИВНЫЙ КОНФИГ: <span id="activeConfigSpan" class="text-pink-300">не выбран</span></p></div>
    </div>

    <!-- DV PASS (30 уровней с прохождением) -->
    <div id="passPage" class="page">
        <div class="glass-card p-6 text-center mb-6">
            <h1 class="text-3xl font-bold">⭐ DV PASS: 30 УРОВНЕЙ ⭐</h1>
            <div class="pass-track mt-4"><div class="pass-fill" id="passFillBar">УРОВЕНЬ 1 / 30</div></div>
            <div class="flex justify-between items-center mt-4">
                <span>🏆 РАНГ: <span id="rankNamePass" class="rank-badge rank-iron">ЖЕЛЕЗО</span></span>
                <button id="buyPassBtn" class="btn-gold">🔥 КУПИТЬ PASS (490 DV)</button>
            </div>
        </div>
        <div class="tier-grid" id="tiersGrid" style="display:grid; grid-template-columns:repeat(auto-fill, minmax(100px,1fr)); gap:10px; max-height:450px; overflow-y:auto;"></div>
        <button id="getExpBtn" class="btn-outline w-full mt-4">📋 ЗАДАНИЯ ДЛЯ ОПЫТА</button>
    </div>

    <!-- МИНИ-ИГРЫ (3 штуки) -->
    <div id="gamesPage" class="page">
        <h2 class="text-3xl font-bold text-center mb-6">🎮 МИНИ-ИГРЫ</h2>
        <div class="grid md:grid-cols-3 gap-6">
            <!-- ИГРА 1: УГАДАЙ ЧИСЛО -->
            <div class="glass-card p-6 text-center game-card">
                <div class="text-6xl">🎲</div>
                <h3 class="text-xl mt-2">УГАДАЙ ЧИСЛО</h3>
                <p class="text-sm text-gray-400">Угадай число от 1 до 10 (ставка 10 DV)</p>
                <input type="number" id="guessNumber" placeholder="1-10" class="w-full mt-3 text-center">
                <button id="playGuessBtn" class="btn-glow mt-3 w-full">ИГРАТЬ</button>
                <div id="guessResult" class="mt-2 text-sm"></div>
            </div>
            <!-- ИГРА 2: КЛИКЕР (ИСПРАВЛЕН) -->
            <div class="glass-card p-6 text-center game-card">
                <div class="text-6xl">🖱️</div>
                <h3 class="text-xl mt-2">КЛИКЕР</h3>
                <p class="text-sm text-gray-400">Нажми как можно быстрее за 10 секунд!</p>
                <div id="clickerScore" class="text-4xl font-bold text-pink-300">0</div>
                <button id="playClickerBtn" class="btn-glow mt-3 w-full">НАЧАТЬ (10 сек)</button>
                <div id="clickerTimer" class="text-sm text-yellow-300 mt-2"></div>
                <div id="clickerResult" class="mt-2 text-sm"></div>
            </div>
            <!-- ИГРА 3: КАМЕНЬ-НОЖНИЦЫ-БУМАГА -->
            <div class="glass-card p-6 text-center game-card">
                <div class="text-6xl">✊✌️✋</div>
                <h3 class="text-xl mt-2">КНБ</h3>
                <div class="flex gap-2 justify-center mt-3">
                    <button class="btn-outline rpsBtn" data-choice="rock">✊ КАМЕНЬ</button>
                    <button class="btn-outline rpsBtn" data-choice="paper">✋ БУМАГА</button>
                    <button class="btn-outline rpsBtn" data-choice="scissors">✌️ НОЖНИЦЫ</button>
                </div>
                <div id="rpsResult" class="mt-3 text-sm"></div>
            </div>
        </div>
        <div class="glass-card p-4 mt-6 text-center"><p>💡 За победу в играх даются DV и опыт для Pass'а!</p></div>
    </div>

    <!-- ПРОФИЛЬ -->
    <div id="profilePage" class="page">
        <div class="glass-card p-6 max-w-lg mx-auto text-center">
            <h3 class="text-2xl mb-3">👤 ПРОФИЛЬ</h3>
            <p>Ник: <span id="profileNick">Гость</span></p>
            <p>⭐ DV: <span id="profileDV">0</span></p>
            <p>🎫 Уровень Pass: <span id="profilePassLvl">1</span></p>
            <p>🏆 Ранг: <span id="profileRank" class="rank-badge rank-iron">ЖЕЛЕЗО</span></p>
            <p>⚙️ Активный конфиг: <span id="profileConfig">—</span></p>
            <p>🎮 Побед в играх: <span id="profileWins">0</span></p>
            <button id="dailyBonusBtn" class="btn-glow mt-4">🎁 ЕЖЕДНЕВНЫЙ БОНУС (+10 DV)</button>
        </div>
    </div>

    <!-- АДМИН ПАНЕЛЬ -->
    <div id="adminPage" class="page">
        <div class="glass-card p-8">
            <h2 class="text-3xl font-bold mb-4">👑 АДМИН ПАНЕЛЬ</h2>
            <div class="grid md:grid-cols-2 gap-6">
                <div class="glass-card p-4"><h3 class="text-xl mb-3">👥 ПОЛЬЗОВАТЕЛИ</h3><div id="adminUsersList" class="max-h-60 overflow-y-auto space-y-2"></div></div>
                <div class="glass-card p-4"><h3 class="text-xl mb-3">💎 ВЫДАТЬ DV</h3><select id="adminUserSelect" class="w-full mb-2"></select><input type="number" id="adminDvAmount" placeholder="DV" class="w-full mb-2"><button id="adminGiveDvBtn" class="btn-glow w-full">ВЫДАТЬ</button></div>
                <div class="glass-card p-4"><h3 class="text-xl mb-3">🎫 ВЫДАТЬ УРОВЕНЬ PASS</h3><select id="adminUserPassSelect" class="w-full mb-2"></select><input type="number" id="adminPassLevel" placeholder="Уровень 1-30" class="w-full mb-2"><button id="adminSetPassBtn" class="btn-glow w-full">УСТАНОВИТЬ</button></div>
                <div class="glass-card p-4"><h3 class="text-xl mb-3">🎁 ВЫДАТЬ DV PASS</h3><select id="adminUserGivePassSelect" class="w-full mb-2"></select><button id="adminGivePassBtn" class="btn-glow w-full">ВЫДАТЬ PASS</button></div>
                <div class="glass-card p-4"><h3 class="text-xl mb-3">⚙️ ВЫДАТЬ КОНФИГ</h3><select id="adminUserConfigSelect" class="w-full mb-2"></select><select id="adminConfigSelect" class="w-full mb-2"></select><button id="adminGiveConfigBtn" class="btn-glow w-full">ВЫДАТЬ</button></div>
                <div class="glass-card p-4"><h3 class="text-xl mb-3">🗑️ ОБЩИЕ</h3><button id="adminResetAllBtn" class="btn-outline w-full" style="border-color:#ff4466;">СБРОС ВСЕХ</button></div>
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
    <div class="glass-card p-6 w-96 text-center"><h3 class="text-2xl mb-3">🔐 ВХОД</h3><input id="loginInput" placeholder="Никнейм" class="w-full p-2 rounded bg-black/50 mb-3"><button id="doLogin" class="btn-glow w-full">ВОЙТИ</button><button id="closeAuth" class="btn-outline w-full mt-3">ЗАКРЫТЬ</button></div>
</div>

<script>
    // ========== ГЛОБАЛЬНЫЕ ДАННЫЕ ==========
    let currentUser = localStorage.getItem("dv_user") || null;
    let users = JSON.parse(localStorage.getItem("dv_users")) || {};
    const ADMIN_NAME = "admin";

    // КОНФИГИ (20 штук)
    const allConfigs = [
        { name: "🧊 КОНФИГ ДИМЫ", bonus: "+50% интеллект", emoji: "🧊" },
        { name: "🔥 КОНФИГ ВАДИМА", bonus: "+50% сила", emoji: "🔥" },
        { name: "🌙 НОЧНОЙ ВОЛК", bonus: "+30% скорость", emoji: "🌙" },
        { name: "☀️ СОЛНЕЧНЫЙ", bonus: "+40% энергия", emoji: "☀️" },
        { name: "⚡ ГРОЗОВОЙ", bonus: "+50% криты", emoji: "⚡" },
        { name: "❄️ ЛЕДЯНОЙ ДРАКОН", bonus: "+60% контроль", emoji: "❄️" },
        { name: "🔥 ОГНЕННЫЙ ФЕНИКС", bonus: "+70% сила", emoji: "🔥" },
        { name: "💀 ПРИЗРАК", bonus: "+50% невидимость", emoji: "💀" },
        { name: "👑 БОЖЕСТВЕННЫЙ", bonus: "+100% ко всему", emoji: "👑" },
        { name: "🌪️ ВИХРЬ", bonus: "+80% скорость", emoji: "🌪️" },
        { name: "🛡️ НЕПОБЕДИМЫЙ", bonus: "+90% защита", emoji: "🛡️" },
        { name: "💎 АЛМАЗНЫЙ", bonus: "+200% удача", emoji: "💎" }
    ];

    // НАГРАДЫ PASS (30 уровней)
    const tierRewards = [];
    for(let i=1;i<=30;i++){
        if(i===10) tierRewards.push({ level:10, icon:"🏆", name:"РАНГ БРОНЗА", type:"rank", rank:"bronze" });
        else if(i===15) tierRewards.push({ level:15, icon:"🏆", name:"РАНГ СЕРЕБРО", type:"rank", rank:"silver" });
        else if(i===20) tierRewards.push({ level:20, icon:"🏆", name:"РАНГ ЗОЛОТО", type:"rank", rank:"gold" });
        else if(i===25) tierRewards.push({ level:25, icon:"🏆", name:"РАНГ ПЛАТИНА", type:"rank", rank:"platinum" });
        else if(i===28) tierRewards.push({ level:28, icon:"🏆", name:"РАНГ ДИАМАНТ", type:"rank", rank:"diamond" });
        else if(i===30) tierRewards.push({ level:30, icon:"🏆", name:"РАНГ ЛЕГЕНДА", type:"rank", rank:"legend" });
        else if(i%3===0) tierRewards.push({ level:i, icon:"⚙️", name:`Конфиг ${Math.floor(i/3)}`, type:"config", config:allConfigs[(i/3)-1]?.name });
        else tierRewards.push({ level:i, icon:"💎", name:`${i*2} DV`, type:"gems", amount:i*2 });
    }

    function showToast(msg) { let t=document.createElement("div"); t.className="toast"; t.innerText=msg; document.body.appendChild(t); setTimeout(()=>t.remove(),2500); }
    function saveUsers() { localStorage.setItem("dv_users", JSON.stringify(users)); }

    function getRankName(level){
        if(level>=30) return { name:"ЛЕГЕНДА", class:"rank-legend" };
        if(level>=28) return { name:"ДИАМАНТ", class:"rank-diamond" };
        if(level>=25) return { name:"ПЛАТИНА", class:"rank-platinum" };
        if(level>=20) return { name:"ЗОЛОТО", class:"rank-gold" };
        if(level>=15) return { name:"СЕРЕБРО", class:"rank-silver" };
        if(level>=10) return { name:"БРОНЗА", class:"rank-bronze" };
        return { name:"ЖЕЛЕЗО", class:"rank-iron" };
    }

    function updateUI() {
        if(currentUser && users[currentUser]){
            document.getElementById("openLoginBtn").style.display="none";
            document.getElementById("userNameDisplay").style.display="inline-block";
            document.getElementById("userNameDisplay").innerHTML=`👤 ${currentUser}`;
            document.getElementById("logoutBtn").style.display="inline-block";
            document.getElementById("globalDV").innerText = users[currentUser].dv || 0;
            document.getElementById("profileDV").innerText = users[currentUser].dv || 0;
            document.getElementById("profileNick").innerText = currentUser;
            let passLvl = users[currentUser].passLevel || 1;
            document.getElementById("passLevel").innerHTML = `ур.${passLvl}`;
            document.getElementById("profilePassLvl").innerText = passLvl;
            document.getElementById("passLevelSpan") && (document.getElementById("passLevelSpan").innerText = passLvl);
            let rank = getRankName(passLvl);
            document.getElementById("rankDisplay").innerHTML = rank.name;
            document.getElementById("rankNamePass") && (document.getElementById("rankNamePass").innerHTML = rank.name);
            document.getElementById("rankNamePass") && (document.getElementById("rankNamePass").className = `rank-badge ${rank.class}`);
            document.getElementById("rankDisplay").className = `rank-badge ${rank.class}`;
            document.getElementById("profileRank").innerHTML = rank.name;
            document.getElementById("profileRank").className = `rank-badge ${rank.class}`;
            document.getElementById("profileConfig").innerText = users[currentUser].activeConfig || "—";
            document.getElementById("profileWins").innerText = users[currentUser].wins || 0;
            document.getElementById("activeConfigSpan").innerText = users[currentUser].activeConfig || "не выбран";
            if(currentUser === ADMIN_NAME || users[currentUser]?.role === "admin") document.getElementById("adminNavBtn").style.display="inline-block";
            else document.getElementById("adminNavBtn").style.display="none";
            renderConfigs();
            renderTiers();
            renderAdminPanel();
        } else {
            document.getElementById("openLoginBtn").style.display="inline-block";
            document.getElementById("userNameDisplay").style.display="none";
            document.getElementById("logoutBtn").style.display="none";
        }
    }

    function renderConfigs(){
        let container = document.getElementById("configsGrid");
        if(!container) return;
        let active = users[currentUser]?.activeConfig;
        container.innerHTML = "";
        allConfigs.forEach(cfg => {
            container.innerHTML += `<div class="glass-card p-3 text-center config-card" data-name="${cfg.name}"><div class="text-4xl">${cfg.emoji}</div><div class="font-bold text-sm">${cfg.name}</div><div class="text-xs text-gray-300">${cfg.bonus}</div><button class="btn-outline text-sm mt-2 equipConfigBtn">ЭКИПИРОВАТЬ</button></div>`;
        });
        document.querySelectorAll(".equipConfigBtn").forEach(btn => {
            btn.addEventListener("click", (e) => {
                if(!currentUser){ showToast("Войдите"); return; }
                let card = btn.closest(".config-card");
                let name = card.dataset.name;
                users[currentUser].activeConfig = name;
                saveUsers();
                updateUI();
                showToast(`⚙️ Конфиг "${name}" экипирован!`);
            });
        });
    }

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
            container.innerHTML += `<div class="glass-card p-2 text-center tier-item ${claimed.includes(levelNum)?'claimed':''}" style="padding:8px;"><div class="tier-level" style="position:relative; display:inline-block; background:#ffd700; border-radius:60px; width:24px; margin-bottom:5px;">${levelNum}</div><div class="text-2xl">${r.icon}</div><div class="text-xs font-bold">${r.name}</div>${canClaim ? `<button class="btn-outline text-xs mt-1 claimTierBtn" data-level="${levelNum}">ЗАБРАТЬ</button>` : claimed.includes(levelNum) ? `<span class="text-green-400 text-xs">✅</span>` : `<span class="text-gray-500 text-xs">🔒</span>`}</div>`;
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
        if(reward.type === "config"){ if(!user.passConfigs) user.passConfigs=[]; user.passConfigs.push(reward.config); showToast(`⚙️ Конфиг: ${reward.config}`); }
        if(reward.type === "rank"){ showToast(`🏆 Новый ранг!`); }
        if(!user.claimedRewards) user.claimedRewards=[];
        user.claimedRewards.push(level);
        saveUsers();
        renderTiers();
        updateUI();
    }

    // ЗАДАНИЯ ДЛЯ ОПЫТА PASS
    const passQuests = [{id:0,text:"🏃‍♂️ 3000 шагов",xp:1},{id:1,text:"😊 5 улыбок",xp:1},{id:2,text:"📚 15 стр",xp:2},{id:3,text:"💪 15 отжиманий",xp:2}];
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
            container.innerHTML += `<div class="flex justify-between items-center my-2"><span>${q.text} (+${q.xp} XP)</span>${!done?`<button class="btn-outline text-sm doQuestBtn" data-id="${q.id}" data-xp="${q.xp}">✅</button>`:`<span class="text-green-400">✔️</span>`}</div>`;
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
    document.getElementById("buyPassBtn")?.addEventListener("click",()=>{ if(users[currentUser]?.dv>=490){ users[currentUser].dv-=490; users[currentUser].hasPass=true; saveUsers(); updateUI(); showToast("🎉 DV Pass активирован!"); } else showToast("Не хватает DV (нужно 490)"); });
    document.getElementById("toPassBtn")?.addEventListener("click",()=>document.querySelector("[data-page='pass']").click());
    document.getElementById("dailyBonusBtn")?.addEventListener("click",()=>{ let today=new Date().toDateString(); if(users[currentUser]?.lastDaily!==today){ users[currentUser].dv=(users[currentUser].dv||0)+10; users[currentUser].lastDaily=today; saveUsers(); updateUI(); showToast("🎁 +10 DV"); } else showToast("Уже получали"); });

    // МИНИ-ИГРЫ
    // 1. Угадай число
    document.getElementById("playGuessBtn")?.addEventListener("click",()=>{
        if(!currentUser){ showToast("Войдите"); return; }
        let user = users[currentUser];
        let guess = parseInt(document.getElementById("guessNumber").value);
        if(isNaN(guess)||guess<1||guess>10){ showToast("Число 1-10"); return; }
        if((user.dv||0)<10){ showToast("Нужно 10 DV"); return; }
        user.dv -= 10;
        let rand = Math.floor(Math.random()*10)+1;
        if(guess===rand){
            let win=30;
            user.dv += win;
            user.wins = (user.wins||0)+1;
            document.getElementById("guessResult").innerHTML = `🎉 Угадал! +${win} DV`;
            showToast(`Победа! +${win} DV`);
        } else {
            document.getElementById("guessResult").innerHTML = `❌ Не угадал! Было ${rand}. -10 DV`;
            showToast(`Проигрыш, было ${rand}`);
        }
        saveUsers(); updateUI();
    });

    // 2. КЛИКЕР (ИСПРАВЛЕН — анти-автокликер)
    let clickerActive = false, clickCount = 0, clickerTimerInterval, clickerGameInterval;
    function startClicker() {
        if(clickerActive) return;
        if(!currentUser){ showToast("Войдите"); return; }
        clickCount = 0;
        document.getElementById("clickerScore").innerText = "0";
        document.getElementById("clickerResult").innerHTML = "";
        clickerActive = true;
        let timeLeft = 10;
        let timerDiv = document.getElementById("clickerTimer");
        let clickArea = document.createElement("button");
        clickArea.innerText = "🔴 КЛИКАЙ СЮДА! 🔴";
        clickArea.className = "clicker-btn btn-glow mt-3";
        clickArea.style.animation = "pulse 0.5s infinite";
        let parent = document.getElementById("clickerScore").parentElement;
        let oldBtn = document.getElementById("clickerGameBtn");
        if(oldBtn) oldBtn.remove();
        clickArea.id = "clickerGameBtn";
        parent.appendChild(clickArea);
        
        let clickHandler = () => { if(clickerActive) clickCount++; document.getElementById("clickerScore").innerText = clickCount; };
        clickArea.addEventListener("click", clickHandler);
        
        clickerTimerInterval = setInterval(() => {
            timeLeft--;
            timerDiv.innerText = `⏰ ${timeLeft} сек`;
            if(timeLeft <= 0){
                clearInterval(clickerTimerInterval);
                clearInterval(clickerGameInterval);
                clickerActive = false;
                let reward = Math.min(clickCount, 200);
                let user = users[currentUser];
                user.dv = (user.dv||0) + reward;
                user.wins = (user.wins||0)+1;
                saveUsers(); updateUI();
                document.getElementById("clickerResult").innerHTML = `📊 КЛИКОВ: ${clickCount} | +${reward} DV!`;
                timerDiv.innerText = "";
                clickArea.remove();
                showToast(`Кликер: ${clickCount} кликов, +${reward} DV`);
            }
        }, 1000);
    }
    document.getElementById("playClickerBtn")?.addEventListener("click", startClicker);

    // 3. Камень-ножницы-бумага
    document.querySelectorAll(".rpsBtn").forEach(btn => {
        btn.addEventListener("click", () => {
            if(!currentUser){ showToast("Войдите"); return; }
            let user = users[currentUser];
            let choices = { rock:"✊", paper:"✋", scissors:"✌️" };
            let userChoice = btn.dataset.choice;
            let botChoice = ["rock","paper","scissors"][Math.floor(Math.random()*3)];
            if(userChoice === botChoice) document.getElementById("rpsResult").innerHTML = `🤝 Ничья!`;
            else if((userChoice==="rock" && botChoice==="scissors") || (userChoice==="paper" && botChoice==="rock") || (userChoice==="scissors" && botChoice==="paper")){
                let win=15;
                user.dv = (user.dv||0)+win;
                user.wins = (user.wins||0)+1;
                saveUsers(); updateUI();
                document.getElementById("rpsResult").innerHTML = `🎉 Победа! +${win} DV!`;
                showToast(`Победа в КНБ! +${win} DV`);
            } else {
                document.getElementById("rpsResult").innerHTML = `💀 Поражение...`;
                showToast(`Поражение в КНБ`);
            }
        });
    });

    // АДМИН ПАНЕЛЬ
    function renderAdminPanel(){
        if(!currentUser || (currentUser !== ADMIN_NAME && users[currentUser]?.role !== "admin")) return;
        let userList = Object.keys(users);
        let container = document.getElementById("adminUsersList");
        let selects = ["adminUserSelect","adminUserPassSelect","adminUserGivePassSelect","adminUserConfigSelect"];
        selects.forEach(id=>{ let sel=document.getElementById(id); if(sel){ sel.innerHTML=""; userList.forEach(u=>{ sel.innerHTML+=`<option value="${u}">${u}</option>`; }); } });
        if(container) container.innerHTML = userList.map(u=>`<div class="glass-card p-2 flex justify-between"><span>${u}</span><span>${users[u].dv||0} DV | ур.${users[u].passLevel||1}</span></div>`).join("");
        let configSelect = document.getElementById("adminConfigSelect");
        if(configSelect){ configSelect.innerHTML=""; allConfigs.forEach(c=>{ configSelect.innerHTML+=`<option value="${c.name}">${c.name}</option>`; }); }
    }
    document.getElementById("adminGiveDvBtn")?.addEventListener("click",()=>{ let u=document.getElementById("adminUserSelect").value, am=parseInt(document.getElementById("adminDvAmount").value); if(users[u]){ users[u].dv=(users[u].dv||0)+am; saveUsers(); renderAdminPanel(); updateUI(); showToast(`Выдано ${am} DV ${u}`); } });
    document.getElementById("adminSetPassBtn")?.addEventListener("click",()=>{ let u=document.getElementById("adminUserPassSelect").value, lvl=parseInt(document.getElementById("adminPassLevel").value); if(users[u] && lvl>=1 && lvl<=30){ users[u].passLevel=lvl; saveUsers(); updateUI(); showToast(`Уровень Pass ${lvl} у ${u}`); } });
    document.getElementById("adminGivePassBtn")?.addEventListener("click",()=>{ let u=document.getElementById("adminUserGivePassSelect").value; if(users[u]){ users[u].hasPass=true; saveUsers(); updateUI(); showToast(`DV Pass выдан ${u}`); } });
    document.getElementById("adminGiveConfigBtn")?.addEventListener("click",()=>{ let u=document.getElementById("adminUserConfigSelect").value, cfg=document.getElementById("adminConfigSelect").value; if(users[u]){ if(!users[u].passConfigs) users[u].passConfigs=[]; users[u].passConfigs.push(cfg); saveUsers(); showToast(`Конфиг "${cfg}" выдан ${u}`); } });
    document.getElementById("adminResetAllBtn")?.addEventListener("click",()=>{ if(confirm("Сбросить всех?")){ localStorage.clear(); location.reload(); } });

    // АВТОРИЗАЦИЯ
    const authModal = document.getElementById("authModal");
    document.getElementById("openLoginBtn")?.addEventListener("click",()=>authModal.style.display="flex");
    document.getElementById("closeAuth")?.addEventListener("click",()=>authModal.style.display="none");
    document.getElementById("doLogin")?.addEventListener("click",()=>{
        let name = document.getElementById("loginInput").value.trim();
        if(!name){ showToast("Введи ник"); return; }
        if(!users[name]) users[name]={ dv:50, role: (name===ADMIN_NAME?"admin":"user"), passLevel:1, passProgress:0, hasPass:false, claimedRewards:[], wins:0, activeConfig:null, completedQuests:[] };
        currentUser=name;
        localStorage.setItem("dv_user",currentUser);
        saveUsers();
        authModal.style.display="none";
        updateUI();
        showToast(`Добро пожаловать, ${name}!${name===ADMIN_NAME?" Ты АДМИН!":""}`);
    });
    document.getElementById("logoutBtn")?.addEventListener("click",()=>{ currentUser=null; localStorage.removeItem("dv_user"); updateUI(); showToast("Вы вышли"); });

    document.querySelectorAll(".nav-item").forEach(item=>{
        item.addEventListener("click",()=>{
            let page=item.dataset.page+"Page";
            document.querySelectorAll(".page").forEach(p=>p.classList.remove("active-page"));
            document.getElementById(page).classList.add("active-page");
            document.querySelectorAll(".nav-item").forEach(n=>n.classList.remove("active"));
            item.classList.add("active");
            if(page==="adminPage" && currentUser!==ADMIN_NAME && users[currentUser]?.role!=="admin") showToast("Доступ только админу!");
            if(page==="adminPage") renderAdminPanel();
        });
    });
    if(users[ADMIN_NAME]) users[ADMIN_NAME].role="admin";
    saveUsers();
    updateUI();
</script>
</body>
</html>
