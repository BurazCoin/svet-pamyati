<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Tap & Spin</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    :root {
      --bg: #0f1117;
      --card: #181b24;
      --accent: #5b8cff;
      --accent-2: #ffb84d;
      --text: #f3f5f8;
      --muted: #8e96a8;
    }
    * { box-sizing: border-box; user-select: none; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }
    .app {
      width: 100%;
      max-width: 440px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }
    .panel {
      background: var(--card);
      border-radius: 16px;
      padding: 14px 16px;
      border: 1px solid rgba(255,255,255,0.06);
    }
    .balance {
      font-size: 32px;
      font-weight: 800;
      text-align: center;
      letter-spacing: -0.5px;
    }
    .sub {
      text-align: center;
      color: var(--muted);
      font-size: 13px;
      margin-top: 4px;
    }
    .offline-box {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px solid rgba(255,255,255,0.06);
      font-size: 13px;
    }
    .btn {
      border: none;
      border-radius: 12px;
      padding: 10px 14px;
      font-weight: 700;
      cursor: pointer;
      color: #fff;
      background: var(--accent);
      transition: transform 0.08s ease, opacity 0.15s ease;
    }
    .btn:active { transform: scale(0.97); }
    .btn:disabled { opacity: 0.4; cursor: not-allowed; }
    .btn-gold { background: linear-gradient(135deg, #ff9f1c, #ff6b00); }

    .tap-area {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      padding: 10px 0;
    }
    .tap-btn {
      width: 176px;
      height: 176px;
      border-radius: 50%;
      border: 4px solid rgba(91, 140, 255, 0.35);
      background: radial-gradient(circle at 30% 30%, #7aa2ff, #365fd6 70%, #1d357e);
      box-shadow: 0 12px 35px rgba(91, 140, 255, 0.35);
      color: #fff;
      font-size: 20px;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.07s ease;
    }
    .tap-btn:active { transform: scale(0.93); }

    .meter-wrap { width: 100%; }
    .meter-label {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 6px;
    }
    .meter-bar {
      width: 100%;
      height: 10px;
      background: rgba(255,255,255,0.08);
      border-radius: 999px;
      overflow: hidden;
    }
    .meter-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      transition: width 0.12s ease;
    }

    .upgrades { display: flex; flex-direction: column; gap: 10px; }
    .upg-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(255,255,255,0.03);
      padding: 10px 12px;
      border-radius: 12px;
    }
    .upg-title { font-weight: 700; font-size: 14px; }
    .upg-desc { font-size: 12px; color: var(--muted); }
    .toast {
      text-align: center;
      font-size: 13px;
      color: var(--accent-2);
      min-height: 18px;
      font-weight: 600;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="panel">
      <div class="balance" id="balance">0</div>
      <div class="sub">
        За тап: <span id="perTap">1</span> · Пассив: <span id="perSec">0</span>/сек
        <span id="boostBadge"></span>
      </div>
      <div class="offline-box">
        <div>Офлайн-копилка (макс. 3ч): <strong id="offlineAmount">0</strong></div>
        <button class="btn" id="claimOfflineBtn">Забрать</button>
      </div>
    </div>

    <div class="panel tap-area">
      <button class="tap-btn" id="tapBtn">ТАП</button>
      <div class="meter-wrap">
        <div class="meter-label">
          <span>Шкала Кристалла / Рулетки</span>
          <span id="spinProgressText">0 / 25</span>
        </div>
        <div class="meter-bar">
          <div class="meter-fill" id="spinFill"></div>
        </div>
      </div>
      <div style="display:flex; gap:8px; width:100%;">
        <button class="btn btn-gold" id="spinBtn" style="flex:1;" disabled>Крутить (0)</button>
        <button class="btn" id="buySpinBtn">+1 Спин (15 ★)</button>
      </div>
      <div class="toast" id="toast"></div>
    </div>

    <div class="panel">
      <div style="font-weight:700; margin-bottom:10px;">Прокачка пассивного дохода</div>
      <div class="upgrades" id="upgradesList"></div>
    </div>
  </div>

  <script>
    const tg = window.Telegram?.WebApp;
    if (tg) {
      tg.ready();
      tg.expand();
    }

    const MAX_OFFLINE_SEC = 3 * 3600; // 3 часа
    const SPIN_THRESHOLD = 25;

    const UPGRADE_DEFS = [
      { id: 'miner', title: 'Мини-генератор', desc: '+1 монета/сек', baseCost: 25, gainSec: 1 },
      { id: 'core', title: 'Ядро энергии', desc: '+5 монет/сек', baseCost: 120, gainSec: 5 },
      { id: 'rig', title: 'Квантовый узел', desc: '+25 монет/сек', baseCost: 600, gainSec: 25 }
    ];

    const defaultState = () => ({
      coins: 0,
      tapPower: 1,
      levels: { miner: 0, core: 0, rig: 0 },
      lastSeen: Math.floor(Date.now() / 1000),
      offlineStored: 0,
      tapCharge: 0,
      freeSpins: 0,
      boostUntil: 0
    });

    function loadState() {
      try {
        const raw = localStorage.getItem('tap_spin_state_v1');
        if (!raw) return defaultState();
        const s = { ...defaultState(), ...JSON.parse(raw) };
        const now = Math.floor(Date.now() / 1000);
        const elapsed = Math.max(0, Math.min(MAX_OFFLINE_SEC, now - (s.lastSeen || now)));
        const pSec = calcPerSec(s, now);
        s.offlineStored = Math.min(
          Math.floor(pSec * MAX_OFFLINE_SEC),
          (s.offlineStored || 0) + Math.floor(pSec * elapsed)
        );
        s.lastSeen = now;
        return s;
      } catch {
        return defaultState();
      }
    }

    function saveState() {
      state.lastSeen = Math.floor(Date.now() / 1000);
      localStorage.setItem('tap_spin_state_v1', JSON.stringify(state));
    }

    function calcPerSec(s, nowSec = Math.floor(Date.now() / 1000)) {
      let base = 0;
      for (const u of UPGRADE_DEFS) {
        base += (s.levels[u.id] || 0) * u.gainSec;
      }
      const mult = (s.boostUntil && nowSec < s.boostUntil) ? 2 : 1;
      return base * mult;
    }

    function getUpgradeCost(def, lvl) {
      return Math.floor(def.baseCost * Math.pow(1.45, lvl));
    }

    let state = loadState();

    const elBalance = document.getElementById('balance');
    const elPerTap = document.getElementById('perTap');
    const elPerSec = document.getElementById('perSec');
    const elBoostBadge = document.getElementById('boostBadge');
    const elOfflineAmount = document.getElementById('offlineAmount');
    const elClaimOfflineBtn = document.getElementById('claimOfflineBtn');
    const elTapBtn = document.getElementById('tapBtn');
    const elSpinText = document.getElementById('spinProgressText');
    const elSpinFill = document.getElementById('spinFill');
    const elSpinBtn = document.getElementById('spinBtn');
    const elBuySpinBtn = document.getElementById('buySpinBtn');
    const elUpgradesList = document.getElementById('upgradesList');
    const elToast = document.getElementById('toast');

    function showToast(msg) {
      elToast.textContent = msg;
    }

    function haptic(style = 'light') {
      tg?.HapticFeedback?.impactOccurred?.(style);
    }

    function render() {
      const now = Math.floor(Date.now() / 1000);
      const pSec = calcPerSec(state, now);
      const hasBoost = state.boostUntil && now < state.boostUntil;

      elBalance.textContent = Math.floor(state.coins).toLocaleString('ru-RU');
      elPerTap.textContent = state.tapPower;
      elPerSec.textContent = pSec;
      elBoostBadge.innerHTML = hasBoost
        ? ` <strong style="color:#ffb84d;">(x2 буст: ${state.boostUntil - now}с)</strong>`
        : '';

      elOfflineAmount.textContent = Math.floor(state.offlineStored).toLocaleString('ru-RU');
      elClaimOfflineBtn.disabled = state.offlineStored <= 0;

      const pct = Math.min(100, (state.tapCharge / SPIN_THRESHOLD) * 100);
      elSpinFill.style.width = pct + '%';
      elSpinText.textContent = `${state.tapCharge} / ${SPIN_THRESHOLD}`;

      elSpinBtn.disabled = state.freeSpins <= 0;
      elSpinBtn.textContent = state.freeSpins > 0
        ? `Крутить (${state.freeSpins})`
        : 'Набей шкалу';

      elUpgradesList.innerHTML = '';
      for (const u of UPGRADE_DEFS) {
        const lvl = state.levels[u.id] || 0;
        const cost = getUpgradeCost(u, lvl);
        const row = document.createElement('div');
        row.className = 'upg-item';
        row.innerHTML = `
          <div>
            <div class="upg-title">${u.title} <span style="color:#8e96a8;">ур. ${lvl}</span></div>
            <div class="upg-desc">${u.desc}</div>
          </div>
          <button class="btn" ${state.coins < cost ? 'disabled' : ''}>${cost}</button>
        `;
        row.querySelector('button').addEventListener('click', () => {
          if (state.coins < cost) return;
          state.coins -= cost;
          state.levels[u.id] = lvl + 1;
          haptic('medium');
          showToast(`Прокачано: ${u.title} до ур. ${lvl + 1}`);
          saveState();
          render();
        });
        elUpgradesList.appendChild(row);
      }
    }

    elTapBtn.addEventListener('click', () => {
      state.coins += state.tapPower;
      state.tapCharge += 1;
      haptic('light');

      if (state.tapCharge >= SPIN_THRESHOLD) {
        state.tapCharge -= SPIN_THRESHOLD;
        state.freeSpins += 1;
        haptic('heavy');
        showToast('Шкала заполнена! +1 бесплатный спин!');
      }
      saveState();
      render();
    });

    elClaimOfflineBtn.addEventListener('click', () => {
      if (state.offlineStored <= 0) return;
      state.coins += state.offlineStored;
      showToast(`Собрано из копилки: +${Math.floor(state.offlineStored)}`);
      state.offlineStored = 0;
      haptic('medium');
      saveState();
      render();
    });

    elSpinBtn.addEventListener('click', () => {
      if (state.freeSpins <= 0) return;
      state.freeSpins -= 1;
      haptic('medium');

      const roll = Math.random();
      const pSec = Math.max(5, calcPerSec(state));
      if (roll < 0.45) {
        const bonus = pSec * 30 + 50;
        state.coins += bonus;
        showToast(`Выпало: +${bonus} монет!`);
      } else if (roll < 0.8) {
        const now = Math.floor(Date.now() / 1000);
        state.boostUntil = Math.max(now, state.boostUntil) + 120;
        showToast('Выпало: x2 к пассивному доходу на 2 мин!');
      } else {
        state.tapPower += 1;
        showToast('Редкий кристалл: +1 к силе тапа навсегда!');
      }
      saveState();
      render();
    });

    // Заглушка под Stars: здесь подключается createInvoiceLink через твой Cloudflare Worker
    elBuySpinBtn.addEventListener('click', () => {
      showToast('Подключи createInvoiceLink в Worker для оплаты 15 ★');
    });

    // Пассивный доход каждую секунду, пока открыт экран
    setInterval(() => {
      const now = Math.floor(Date.now() / 1000);
      const pSec = calcPerSec(state, now);
      if (pSec > 0) {
        state.coins += pSec;
      }
      state.lastSeen = now;
      saveState();
      render();
    }, 1000);

    render();
  </script>
</body>
</html>
