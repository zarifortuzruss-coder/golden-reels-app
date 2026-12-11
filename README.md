[golden_reels_telegram_mini_app.html](https://github.com/user-attachments/files/36242624/golden_reels_telegram_mini_app.html)
OCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"<!D />
  <title>Golden Reels — Phoenix & 777 (Telegram Mini App)</title>
  <!-- Подключение Telegram WebApp SDK -->
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <!-- Шрифт Montserrat & Cinzel для премиального стиля казино -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700;900&family=Montserrat:wght@600;700;800;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #120624;
      --bg-royal: #260d4a;
      --panel-dark: #190933;
      --gold-light: #fff0a6;
      --gold-main: #f6b93b;
      --gold-dark: #b87414;
      --purple-glow: #9b4dff;
      --green-start: #2ef27d;
      --green-end: #059642;
      --text-muted: #c8b6e6;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background:
        radial-gradient(circle at 50% 0%, #4b188c 0%, #210942 48%, #0e041c 100%);
      color: #ffffff;
      font-family: 'Montserrat', sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 10px;
      overflow-x: hidden;
    }

    /* Декоративные световые лучи на фоне */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background:
        radial-gradient(circle at 15% 20%, rgba(246, 185, 59, 0.12), transparent 35%),
        radial-gradient(circle at 85% 75%, rgba(155, 77, 255, 0.18), transparent 40%);
      pointer-events: none;
      z-index: 0;
    }

    .app-shell {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 440px;
      background: linear-gradient(180deg, rgba(35, 13, 68, 0.96) 0%, rgba(18, 6, 36, 0.98) 100%);
      border: 2px solid var(--gold-main);
      border-radius: 26px;
      padding: 14px;
      box-shadow:
        0 0 0 3px rgba(184, 116, 20, 0.35),
        0 20px 50px rgba(0, 0, 0, 0.75),
        inset 0 1px 1px rgba(255, 240, 166, 0.4);
    }

    /* Верхняя панель: Баланс, Звук, Пополнение */
    .top-bar {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
    }

    .balance-card {
      flex: 1;
      background: linear-gradient(180deg, #130626, #220c42);
      border: 1.5px solid rgba(246, 185, 59, 0.65);
      border-radius: 16px;
      padding: 8px 12px;
      box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.6);
    }

    .balance-label {
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 0.7px;
      text-transform: uppercase;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .balance-value {
      font-size: 20px;
      font-weight: 900;
      color: var(--gold-light);
      text-shadow: 0 2px 10px rgba(246, 185, 59, 0.5);
      margin-top: 2px;
    }

    .icon-btn {
      width: 44px;
      height: 44px;
      border-radius: 14px;
      border: 1.5px solid rgba(246, 185, 59, 0.55);
      background: linear-gradient(180deg, #321561, #1d0a3b);
      color: var(--gold-light);
      font-size: 18px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: transform 0.12s ease, box-shadow 0.12s ease;
    }

    .icon-btn:active {
      transform: scale(0.94);
    }

    .btn-deposit {
      background: linear-gradient(180deg, #35c9ff 0%, #0077ff 100%);
      border: 1.5px solid #9be4ff;
      border-radius: 16px;
      color: #ffffff;
      font-weight: 800;
      font-size: 12px;
      padding: 10px 12px;
      line-height: 1.15;
      cursor: pointer;
      box-shadow: 0 4px 15px rgba(0, 119, 255, 0.45);
      transition: transform 0.12s ease, filter 0.12s ease;
      text-align: center;
    }

    .btn-deposit:active {
      transform: scale(0.95);
    }

    /* Кнопка вывода средств и профиль Telegram */
    .user-strip {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      background: rgba(16, 5, 33, 0.78);
      border: 1px solid rgba(155, 77, 255, 0.35);
      border-radius: 14px;
      padding: 6px 10px;
      margin-bottom: 10px;
    }

    .tg-user-info {
      display: flex;
      align-items: center;
      gap: 8px;
      min-width: 0;
    }

    .tg-avatar {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      background: linear-gradient(135deg, #f6b93b, #9b4dff);
      color: #120624;
      font-weight: 900;
      font-size: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      overflow: hidden;
      border: 1px solid var(--gold-light);
    }

    .tg-avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .tg-user-meta {
      min-width: 0;
    }

    .tg-user-name {
      font-size: 12px;
      font-weight: 800;
      color: #ffffff;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .tg-user-id {
      font-size: 10px;
      color: var(--text-muted);
    }

    .btn-withdraw {
      background: linear-gradient(180deg, #ffbe3b 0%, #d48206 100%);
      border: 1px solid #fff0a6;
      border-radius: 10px;
      color: #1f0c00;
      font-size: 11px;
      font-weight: 900;
      padding: 6px 10px;
      cursor: pointer;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .btn-withdraw:active {
      transform: scale(0.95);
    }

    /* Поля формы вывода средств */
    .form-group {
      margin-bottom: 10px;
    }

    .form-group label {
      display: block;
      font-size: 11px;
      font-weight: 700;
      color: var(--text-muted);
      margin-bottom: 4px;
    }

    .form-input {
      width: 100%;
      background: #120524;
      border: 1.5px solid rgba(155, 77, 255, 0.5);
      border-radius: 12px;
      padding: 10px 12px;
      color: #ffffff;
      font-family: 'Montserrat', sans-serif;
      font-size: 13px;
      font-weight: 700;
      outline: none;
    }

    .form-input:focus {
      border-color: var(--gold-main);
    }

    .withdraw-summary {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(246, 185, 59, 0.12);
      border: 1px solid rgba(246, 185, 59, 0.35);
      border-radius: 12px;
      padding: 8px 12px;
      font-size: 12px;
      margin-bottom: 12px;
    }

    .withdraw-summary strong {
      color: #4ef58e;
      font-size: 14px;
    }

    .btn-submit-wd {
      width: 100%;
      padding: 12px;
      border-radius: 14px;
      border: 1.5px solid #b8ffd2;
      background: linear-gradient(180deg, var(--green-start) 0%, var(--green-end) 100%);
      color: #052611;
      font-size: 14px;
      font-weight: 900;
      cursor: pointer;
    }

    .wd-history {
      margin-top: 12px;
      max-height: 110px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .wd-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #120524;
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 10px;
      padding: 6px 10px;
      font-size: 11px;
    }

    /* Баннер / Заголовок автомата */
    .header-banner {
      position: relative;
      text-align: center;
      padding: 8px 10px 10px;
      margin-bottom: 10px;
      background: linear-gradient(90deg, rgba(184, 116, 20, 0.15), rgba(246, 185, 59, 0.25), rgba(184, 116, 20, 0.15));
      border-top: 1px solid rgba(246, 185, 59, 0.45);
      border-bottom: 1px solid rgba(246, 185, 59, 0.45);
      border-radius: 14px;
    }

    .jackpot-strip {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      margin-bottom: 6px;
    }

    .jp-pill {
      background: rgba(16, 5, 33, 0.85);
      border: 1px solid rgba(246, 185, 59, 0.5);
      border-radius: 10px;
      padding: 4px 4px;
    }

    .jp-pill span {
      display: block;
      font-size: 9px;
      font-weight: 800;
      letter-spacing: 0.6px;
      color: #ff9ef5;
    }

    .jp-pill.grand {
      border-color: #ffd700;
      box-shadow: 0 0 12px rgba(255, 215, 0, 0.25);
    }

    .jp-pill.grand span {
      color: #ffd700;
    }

    .jp-pill strong {
      font-size: 11px;
      font-weight: 900;
      color: #fff;
    }

    .slot-title {
      font-family: 'Cinzel', serif;
      font-size: 20px;
      font-weight: 900;
      letter-spacing: 1px;
      background: linear-gradient(180deg, #fff7c2 0%, #f6b93b 55%, #c7790e 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 2px 6px rgba(0, 0, 0, 0.7));
      margin: 0;
    }

    /* Рамка барабанов 5x3 */
    .reels-frame {
      position: relative;
      background: linear-gradient(180deg, #f6b93b 0%, #9e5c08 50%, #f6b93b 100%);
      padding: 4px;
      border-radius: 20px;
      box-shadow:
        0 10px 28px rgba(0, 0, 0, 0.75),
        0 0 22px rgba(246, 185, 59, 0.28);
      margin-bottom: 10px;
    }

    .reels-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 5px;
      background: #100422;
      padding: 7px;
      border-radius: 17px;
      position: relative;
      overflow: hidden;
    }

    /* Индикатор центральной выигрышной линии */
    .payline-marker {
      position: absolute;
      left: 0;
      right: 0;
      top: 50%;
      height: 2px;
      background: linear-gradient(90deg, transparent, rgba(255, 215, 0, 0.35), transparent);
      transform: translateY(-50%);
      pointer-events: none;
      z-index: 2;
    }

    .reel-col {
      display: flex;
      flex-direction: column;
      gap: 5px;
      background: linear-gradient(180deg, #1c0938 0%, #2b0f54 50%, #1c0938 100%);
      border-radius: 12px;
      padding: 4px;
      border: 1px solid rgba(155, 77, 255, 0.35);
      box-shadow: inset 0 0 12px rgba(0, 0, 0, 0.65);
    }

    .symbol-cell {
      aspect-ratio: 1 / 1.05;
      background: radial-gradient(circle at 50% 35%, rgba(255, 255, 255, 0.08), rgba(14, 4, 31, 0.75));
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 30px;
      position: relative;
      border: 1px solid rgba(255, 255, 255, 0.06);
      transition: transform 0.15s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }

    .symbol-cell .sym-inner {
      display: flex;
      align-items: center;
      justify-content: center;
      filter: drop-shadow(0 3px 5px rgba(0, 0, 0, 0.65));
      transition: transform 0.15s ease;
    }

    .reel-col.spinning .symbol-cell .sym-inner {
      animation: reelBlur 0.11s infinite alternate ease-in-out;
      filter: blur(1px) drop-shadow(0 0 8px rgba(246, 185, 59, 0.6));
    }

    @keyframes reelBlur {
      from { transform: translateY(-5px) scaleY(1.15); }
      to { transform: translateY(5px) scaleY(1.15); }
    }

    .symbol-cell.win {
      border: 2px solid #ffd700;
      background: radial-gradient(circle, rgba(255, 215, 0, 0.35) 0%, rgba(155, 77, 255, 0.35) 100%);
      box-shadow: 0 0 16px rgba(255, 215, 0, 0.8), inset 0 0 10px rgba(255, 240, 166, 0.6);
      animation: winPulse 0.65s infinite alternate;
      z-index: 3;
    }

    @keyframes winPulse {
      from { transform: scale(0.97); }
      to { transform: scale(1.05); }
    }

    /* Статусная строка и последний выигрыш */
    .status-panel {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      background: #140629;
      border: 1px solid rgba(246, 185, 59, 0.4);
      border-radius: 14px;
      padding: 8px 12px;
      margin-bottom: 10px;
    }

    .status-text {
      font-size: 12px;
      font-weight: 700;
      color: #e6d9ff;
      flex: 1;
      line-height: 1.3;
    }

    .status-text.highlight {
      color: #ffdf6b;
    }

    .last-win-box {
      text-align: right;
      min-width: 82px;
      padding-left: 8px;
      border-left: 1px solid rgba(255, 255, 255, 0.12);
    }

    .last-win-box span {
      display: block;
      font-size: 9px;
      text-transform: uppercase;
      color: var(--text-muted);
      font-weight: 700;
    }

    .last-win-box strong {
      font-size: 15px;
      font-weight: 900;
      color: #4ef58e;
    }

    /* Нижняя панель управления ставкой и спином */
    .controls-row {
      display: grid;
      grid-template-columns: 1.25fr 0.85fr;
      gap: 8px;
      margin-bottom: 10px;
    }

    .bet-control {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #1b0938;
      border: 1.5px solid rgba(155, 77, 255, 0.55);
      border-radius: 16px;
      padding: 6px 8px;
    }

    .step-btn {
      width: 36px;
      height: 36px;
      border-radius: 11px;
      border: 1px solid rgba(246, 185, 59, 0.6);
      background: linear-gradient(180deg, #3b1970, #230d47);
      color: #fff;
      font-size: 18px;
      font-weight: 900;
      cursor: pointer;
    }

    .step-btn:active {
      transform: scale(0.92);
    }

    .bet-info {
      text-align: center;
    }

    .bet-info span {
      display: block;
      font-size: 9px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .bet-info strong {
      font-size: 16px;
      font-weight: 900;
      color: var(--gold-light);
    }

    .btn-max {
      background: linear-gradient(180deg, #ff9f1c 0%, #c96a00 100%);
      border: 1.5px solid #ffe08a;
      border-radius: 16px;
      color: #240f00;
      font-weight: 900;
      font-size: 13px;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(255, 159, 28, 0.35);
    }

    .btn-max:active {
      transform: scale(0.95);
    }

    .spin-row {
      display: grid;
      grid-template-columns: 1.5fr 0.7fr;
      gap: 8px;
    }

    .btn-spin {
      background: linear-gradient(180deg, var(--green-start) 0%, var(--green-end) 100%);
      border: 2px solid #b8ffd2;
      border-radius: 18px;
      padding: 14px 12px;
      color: #052611;
      font-size: 19px;
      font-weight: 900;
      letter-spacing: 1px;
      cursor: pointer;
      box-shadow:
        0 6px 20px rgba(46, 242, 125, 0.4),
        inset 0 2px 2px rgba(255, 255, 255, 0.65);
      transition: transform 0.12s ease, opacity 0.15s ease;
    }

    .btn-spin:active:not(:disabled) {
      transform: scale(0.97);
    }

    .btn-spin:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      box-shadow: none;
    }

    .btn-auto {
      background: linear-gradient(180deg, #4b218c 0%, #2a1054 100%);
      border: 1.5px solid var(--gold-main);
      border-radius: 18px;
      color: var(--gold-light);
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      line-height: 1.2;
    }

    .btn-auto.active {
      background: linear-gradient(180deg, #ff4d6d 0%, #a4133c 100%);
      border-color: #ffb3c1;
      color: #fff;
    }

    /* Модальные окна (Пополнение криптой и Таблица выплат) */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(8, 2, 18, 0.82);
      backdrop-filter: blur(5px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 390px;
      background: linear-gradient(180deg, #270f4d 0%, #16072e 100%);
      border: 2px solid var(--gold-main);
      border-radius: 24px;
      padding: 18px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.85);
      animation: modalPop 0.2s ease-out;
    }

    @keyframes modalPop {
      from { transform: scale(0.92); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }

    .modal-header h3 {
      margin: 0;
      font-size: 17px;
      font-weight: 900;
      color: var(--gold-light);
    }

    .modal-close {
      background: rgba(255, 255, 255, 0.1);
      border: none;
      color: #fff;
      width: 32px;
      height: 32px;
      border-radius: 10px;
      font-size: 16px;
      cursor: pointer;
    }

    /* TON Connect блок в модалке */
    .ton-connect-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: rgba(0, 136, 204, 0.16);
      border: 1px solid rgba(53, 201, 255, 0.45);
      border-radius: 14px;
      padding: 10px 12px;
      margin-bottom: 12px;
    }

    .wallet-status {
      font-size: 12px;
      color: #bceeff;
      font-weight: 600;
    }

    .btn-wallet {
      background: #0098ea;
      border: none;
      border-radius: 10px;
      color: #fff;
      font-weight: 800;
      font-size: 11px;
      padding: 8px 10px;
      cursor: pointer;
      white-space: nowrap;
    }

    .btn-wallet.connected {
      background: #16a34a;
    }

    /* Переключатель сети/валюты TON / USDT */
    .currency-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 12px;
    }

    .curr-tab {
      padding: 9px;
      border-radius: 12px;
      border: 1.5px solid rgba(255, 255, 255, 0.15);
      background: #140629;
      color: #cbbbe6;
      font-weight: 800;
      font-size: 12px;
      cursor: pointer;
    }

    .curr-tab.active {
      border-color: #35c9ff;
      background: rgba(0, 152, 234, 0.25);
      color: #ffffff;
    }

    /* Пакеты пополнения */
    .packages-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }

    .pkg-btn {
      background: linear-gradient(180deg, #331663, #1e0b3d);
      border: 1.5px solid var(--gold-main);
      border-radius: 14px;
      padding: 12px 6px;
      color: #fff;
      cursor: pointer;
      text-align: center;
      transition: transform 0.12s ease, background 0.15s ease;
    }

    .pkg-btn:active {
      transform: scale(0.95);
    }

    .pkg-price {
      display: block;
      font-size: 13px;
      font-weight: 900;
      color: #5ce1e6;
      margin-bottom: 4px;
    }

    .pkg-credits {
      display: block;
      font-size: 14px;
      font-weight: 900;
      color: var(--gold-light);
    }

    .pkg-sub {
      display: block;
      font-size: 10px;
      color: var(--text-muted);
    }

    .tx-loader {
      display: none;
      text-align: center;
      padding: 10px;
      background: rgba(246, 185, 59, 0.14);
      border: 1px dashed var(--gold-main);
      border-radius: 12px;
      font-size: 12px;
      font-weight: 700;
      color: var(--gold-light);
      margin-bottom: 10px;
    }

    /* Таблица выплат */
    .paytable-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 300px;
      overflow-y: auto;
      padding-right: 4px;
    }

    .pt-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #140629;
      border: 1px solid rgba(246, 185, 59, 0.3);
      border-radius: 12px;
      padding: 8px 12px;
      font-size: 13px;
    }

    .pt-sym {
      font-size: 22px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .pt-mult {
      font-weight: 800;
      color: var(--gold-light);
      text-align: right;
      font-size: 12px;
    }

    .rules-note {
      margin-top: 10px;
      font-size: 11px;
      color: var(--text-muted);
      line-height: 1.4;
    }

    /* Всплывающий тост-уведомление */
    .toast {
      position: fixed;
      top: 16px;
      left: 50%;
      transform: translateX(-50%) translateY(-80px);
      background: linear-gradient(135deg, #1b0b38, #2f145e);
      border: 1.5px solid var(--gold-main);
      color: var(--gold-light);
      padding: 10px 16px;
      border-radius: 14px;
      font-size: 13px;
      font-weight: 800;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.7);
      z-index: 100;
      transition: transform 0.25s ease;
      white-space: nowrap;
    }

    .toast.show {
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>

  <div class="toast" id="toast">Уведомление</div>

  <main class="app-shell">
    <!-- Верхняя панель -->
    <header class="top-bar">
      <div class="balance-card">
        <div class="balance-label">💰 Баланс кредитов</div>
        <div class="balance-value" id="balanceDisplay">0</div>
      </div>

      <button class="icon-btn" id="soundToggle" title="Звук" onclick="toggleSound()">🔊</button>
      <button class="icon-btn" title="Правила и выплаты" onclick="openModal('paytableModal')">🏆</button>
      <button class="btn-deposit" onclick="openModal('depositModal')">+ Пополнить<br>криптой</button>
    </header>

    <!-- Авторизованный профиль Telegram и кнопка вывода -->
    <section class="user-strip">
      <div class="tg-user-info">
        <div class="tg-avatar" id="tgAvatar">TG</div>
        <div class="tg-user-meta">
          <div class="tg-user-name" id="tgUserName">Регистрация Telegram...</div>
          <div class="tg-user-id" id="tgUserId">ID: проверка сессии</div>
        </div>
      </div>
      <button class="btn-withdraw" onclick="openWithdrawModal()">💸 Вывод</button>
    </section>

    <!-- Шапка автомата с джекпотами -->
    <section class="header-banner">
      <div class="jackpot-strip">
        <div class="jp-pill">
          <span>MINOR</span>
          <strong id="jpMinor">2 500</strong>
        </div>
        <div class="jp-pill grand">
          <span>GRAND JACKPOT</span>
          <strong id="jpGrand">50 000</strong>
        </div>
        <div class="jp-pill">
          <span>MAJOR</span>
          <strong id="jpMajor">10 000</strong>
        </div>
      </div>
      <h1 class="slot-title">GOLDEN REELS 777</h1>
    </section>

    <!-- Игровое поле 5x3 -->
    <section class="reels-frame">
      <div class="reels-grid" id="reelsGrid">
        <div class="payline-marker"></div>
        <!-- 5 колонок по 3 ячейки генерируются скриптом -->
      </div>
    </section>

    <!-- Статус и последний выигрыш -->
    <section class="status-panel">
      <div class="status-text" id="statusText">
        Нажмите «+ Пополнить криптой», чтобы зачислить кредиты и начать игру
      </div>
      <div class="last-win-box">
        <span>Выигрыш</span>
        <strong id="lastWinDisplay">0</strong>
      </div>
    </section>

    <!-- Управление ставкой -->
    <section class="controls-row">
      <div class="bet-control">
        <button class="step-btn" onclick="changeBet(-1)" aria-label="Уменьшить ставку">−</button>
        <div class="bet-info">
          <span>Ставка (5 линий)</span>
          <strong id="betDisplay">50</strong>
        </div>
        <button class="step-btn" onclick="changeBet(1)" aria-label="Увеличить ставку">+</button>
      </div>
      <button class="btn-max" onclick="setMaxBet()">MAX BET</button>
    </section>

    <!-- Кнопки SPIN и AUTO -->
    <section class="spin-row">
      <button class="btn-spin" id="spinBtn" onclick="startSpin()">SPIN</button>
      <button class="btn-auto" id="autoBtn" onclick="toggleAutoSpin()">AUTO<br>SPIN</button>
    </section>
  </main>

  <!-- Модальное окно: Пополнение криптовалютой -->
  <div class="modal-overlay" id="depositModal" onclick="backdropClose(event, 'depositModal')">
    <div class="modal-card">
      <div class="modal-header">
        <h3>💎 Пополнение криптовалютой</h3>
        <button class="modal-close" onclick="closeModal('depositModal')">✕</button>
      </div>

      <!-- Статус кошелька TON Connect -->
      <div class="ton-connect-bar">
        <div class="wallet-status" id="walletStatus">Кошелёк TON не подключён</div>
        <button class="btn-wallet" id="walletBtn" onclick="toggleWalletConnect()">TON Connect</button>
      </div>

      <!-- Выбор валюты -->
      <div class="currency-tabs">
        <button class="curr-tab active" id="tabUSDT" onclick="selectCurrency('USDT')">USDT (TON Network)</button>
        <button class="curr-tab" id="tabTON" onclick="selectCurrency('TON')">TON (Toncoin)</button>
      </div>

      <div class="tx-loader" id="txLoader">
        ⏳ Ожидание подтверждения транзакции в сети TON...
      </div>

      <!-- Пакеты пополнения -->
      <div class="packages-grid" id="packagesGrid">
        <button class="pkg-btn" onclick="processCryptoDeposit(5, 250)">
          <span class="pkg-price" data-usdt="5 USDT" data-ton="1.0 TON">5 USDT</span>
          <span class="pkg-credits">+250</span>
          <span class="pkg-sub">кредитов</span>
        </button>
        <button class="pkg-btn" onclick="processCryptoDeposit(10, 600)">
          <span class="pkg-price" data-usdt="10 USDT" data-ton="2.0 TON">10 USDT</span>
          <span class="pkg-credits">+600</span>
          <span class="pkg-sub">+20% бонус</span>
        </button>
        <button class="pkg-btn" onclick="processCryptoDeposit(25, 1500)">
          <span class="pkg-price" data-usdt="25 USDT" data-ton="5.0 TON">25 USDT</span>
          <span class="pkg-credits">+1500</span>
          <span class="pkg-sub">VIP пакет</span>
        </button>
      </div>

      <div class="rules-note">
        * Демо-прототип: при выборе пакета симулируется отправка транзакции через Telegram Wallet / TON Connect и мгновенное зачисление кредитов.
      </div>
    </div>
  </div>

  <!-- Модальное окно: Правила и таблица выплат -->
  <div class="modal-overlay" id="paytableModal" onclick="backdropClose(event, 'paytableModal')">
    <div class="modal-card">
      <div class="modal-header">
        <h3>🏆 Таблица выплат (5 линий)</h3>
        <button class="modal-close" onclick="closeModal('paytableModal')">✕</button>
      </div>

      <div class="paytable-list" id="paytableList"></div>

      <div class="rules-note">
        Совпадения засчитываются слева направо по 3 горизонтальным линиям и 2 диагоналям (V и Λ). Выигрыш = Ставка × Коэффициент.
      </div>
    </div>
  </div>

  <!-- Модальное окно: Вывод средств в криптовалюте -->
  <div class="modal-overlay" id="withdrawModal" onclick="backdropClose(event, 'withdrawModal')">
    <div class="modal-card">
      <div class="modal-header">
        <h3>💸 Вывод средств (Крипта)</h3>
        <button class="modal-close" onclick="closeModal('withdrawModal')">✕</button>
      </div>

      <div class="currency-tabs">
        <button class="curr-tab active" id="wdTabUSDT" onclick="selectWdCurrency('USDT')">USDT (TON)</button>
        <button class="curr-tab" id="wdTabTON" onclick="selectWdCurrency('TON')">TON (Toncoin)</button>
      </div>

      <div class="form-group">
        <label for="wdAddressInput">Адрес криптокошелька (TON / USDT)</label>
        <input class="form-input" id="wdAddressInput" type="text" placeholder="UQD... или EQD..." />
      </div>

      <div class="form-group">
        <label for="wdCreditsInput">Сумма кредитов для вывода (мин. 500)</label>
        <input class="form-input" id="wdCreditsInput" type="number" min="500" step="50" value="500" oninput="recalcWithdraw()" />
      </div>

      <div class="withdraw-summary">
        <span>К получению (курс 50 кр. = 1 USDT):</span>
        <strong id="wdPayoutPreview">10.00 USDT</strong>
      </div>

      <button class="btn-submit-wd" onclick="submitWithdraw()">Создать заявку на вывод</button>

      <div class="wd-history" id="wdHistoryList"></div>

      <div class="rules-note">
        * В реальном проекте заявка отправляется на бэкенд с подписью Telegram initData, проверяется баланс игрока и выполняется выплата через TON API / CryptoBot.
      </div>
    </div>
  </div>

  <script>
    // Инициализация Telegram WebApp SDK
    const tg = window.Telegram && window.Telegram.WebApp;
    if (tg) {
      tg.ready();
      tg.expand();
      if (tg.setHeaderColor) tg.setHeaderColor('#120624');
      if (tg.setBackgroundColor) tg.setBackgroundColor('#120624');
    }

    // Автоматическая регистрация / авторизация через аккаунт Telegram
    let currentUser = {
      id: null,
      firstName: 'Игрок',
      username: '',
      photoUrl: '',
      isTelegramAuth: false
    };

    function initTelegramAuth() {
      const tgUser = tg && tg.initDataUnsafe && tg.initDataUnsafe.user;
      if (tgUser && tgUser.id) {
        currentUser = {
          id: String(tgUser.id),
          firstName: [tgUser.first_name, tgUser.last_name].filter(Boolean).join(' ') || 'Telegram User',
          username: tgUser.username ? `@${tgUser.username}` : '',
          photoUrl: tgUser.photo_url || '',
          isTelegramAuth: true
        };
      } else {
        // Локальный гостевой профиль при открытии вне Telegram (например, в браузере)
        let savedGuestId = localStorage.getItem('gr_guest_id');
        if (!savedGuestId) {
          savedGuestId = String(Math.floor(100000000 + Math.random() * 900000000));
          localStorage.setItem('gr_guest_id', savedGuestId);
        }
        currentUser = {
          id: savedGuestId,
          firstName: 'Гость (Preview)',
          username: '@demo_player',
          photoUrl: '',
          isTelegramAuth: false
        };
      }

      // Загрузка сохранённого баланса и истории выводов для конкретного пользователя
      const storageKey = `gr_user_state_${currentUser.id}`;
      try {
        const savedState = JSON.parse(localStorage.getItem(storageKey) || 'null');
        if (savedState && typeof savedState.balance === 'number') {
          balance = savedState.balance;
          withdrawHistory = Array.isArray(savedState.withdrawHistory) ? savedState.withdrawHistory : [];
        }
      } catch (e) {}

      // Отображение профиля в шапке
      const nameEl = document.getElementById('tgUserName');
      const idEl = document.getElementById('tgUserId');
      const avatarEl = document.getElementById('tgAvatar');

      nameEl.textContent = currentUser.username
        ? `${currentUser.firstName} (${currentUser.username})`
        : currentUser.firstName;
      idEl.textContent = currentUser.isTelegramAuth
        ? `TG ID: ${currentUser.id} • Авторизован`
        : `ID: ${currentUser.id} • Тест-режим`;

      if (currentUser.photoUrl) {
        avatarEl.innerHTML = `<img src="${currentUser.photoUrl}" alt="avatar" />`;
      } else {
        avatarEl.textContent = currentUser.firstName.slice(0, 2).toUpperCase();
      }
    }

    function persistUserState() {
      if (!currentUser.id) return;
      const storageKey = `gr_user_state_${currentUser.id}`;
      try {
        localStorage.setItem(storageKey, JSON.stringify({
          balance,
          withdrawHistory,
          updatedAt: Date.now()
        }));
      } catch (e) {}
    }

    // Конфигурация символов и множителей выплат (для 3, 4 и 5 в ряд)
    const SYMBOLS = [
      { id: 'seven',  icon: '7️⃣', name: 'Семёрка 777', weight: 2, mult: { 3: 5,  4: 15, 5: 50 } },
      { id: 'crown',  icon: '👑', name: 'Корона',      weight: 3, mult: { 3: 4,  4: 10, 5: 30 } },
      { id: 'gem',    icon: '💎', name: 'Бриллиант',   weight: 4, mult: { 3: 3,  4: 8,  5: 20 } },
      { id: 'bell',   icon: '🔔', name: 'Колокол',     weight: 5, mult: { 3: 2,  4: 5,  5: 12 } },
      { id: 'clover', icon: '🍀', name: 'Клевер',      weight: 6, mult: { 3: 1.5,4: 4,  5: 10 } },
      { id: 'cherry', icon: '🍒', name: 'Вишня',       weight: 7, mult: { 3: 1,  4: 3,  5: 8  } },
      { id: 'lemon',  icon: '🍋', name: 'Лимон',       weight: 7, mult: { 3: 1,  4: 2.5,5: 6  } }
    ];

    // 5 выигрышных линий для сетки [col][row] (5 колонок, 3 ряда)
    const PAYLINES = [
      [1, 1, 1, 1, 1], // Центральная горизонталь
      [0, 0, 0, 0, 0], // Верхняя горизонталь
      [2, 2, 2, 2, 2], // Нижняя горизонталь
      [0, 1, 2, 1, 0], // V-образная линия
      [2, 1, 0, 1, 2]  // Λ-образная линия
    ];

    const BET_STEPS = [10, 25, 50, 100, 250, 500];

    // Состояние игры
    let balance = 0;
    let betIndex = 2; // 50 по умолчанию
    let isSpinning = false;
    let isAutoSpin = false;
    let autoSpinTimer = null;
    let soundEnabled = true;
    let walletConnected = false;
    let selectedCurrency = 'USDT';
    let wdCurrency = 'USDT';
    let txInProgress = false;
    let withdrawHistory = [];

    // Текущая матрица 5x3 [col][row]
    let gridState = Array.from({ length: 5 }, () => Array(3).fill(SYMBOLS[0]));

    // Web Audio API синтезатор звуков (без внешних файлов)
    let audioCtx = null;
    function getAudioCtx() {
      if (!audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        if (AudioContext) audioCtx = new AudioContext();
      }
      if (audioCtx && audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
      return audioCtx;
    }

    function playTone(freq, type = 'sine', duration = 0.08, volume = 0.12, delay = 0) {
      if (!soundEnabled) return;
      try {
        const ctx = getAudioCtx();
        if (!ctx) return;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
        gain.gain.setValueAtTime(volume, ctx.currentTime + delay);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(ctx.currentTime + delay);
        osc.stop(ctx.currentTime + delay + duration);
      } catch (e) {}
    }

    function playReelStopSound(colIndex) {
      playTone(180 + colIndex * 35, 'triangle', 0.09, 0.14);
    }

    function playWinSound(bigWin = false) {
      const notes = bigWin ? [523.25, 659.25, 783.99, 1046.5, 1318.5] : [523.25, 659.25, 783.99];
      notes.forEach((n, idx) => playTone(n, 'sine', 0.22, 0.16, idx * 0.09));
    }

    function playCoinSound() {
      playTone(987.77, 'sine', 0.1, 0.15, 0);
      playTone(1318.51, 'sine', 0.25, 0.15, 0.08);
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      document.getElementById('soundToggle').textContent = soundEnabled ? '🔊' : '🔇';
      if (soundEnabled) playTone(600, 'sine', 0.07, 0.1);
    }

    // Взвешенный случайный выбор символа
    function getRandomSymbol() {
      const totalWeight = SYMBOLS.reduce((acc, s) => acc + s.weight, 0);
      let r = Math.random() * totalWeight;
      for (const sym of SYMBOLS) {
        if (r < sym.weight) return sym;
        r -= sym.weight;
      }
      return SYMBOLS[SYMBOLS.length - 1];
    }

    // Построение DOM-сетки барабанов 5x3
    function initReelsDOM() {
      const gridEl = document.getElementById('reelsGrid');
      for (let c = 0; c < 5; c++) {
        const colEl = document.createElement('div');
        colEl.className = 'reel-col';
        colEl.id = `col-${c}`;
        for (let r = 0; r < 3; r++) {
          const sym = getRandomSymbol();
          gridState[c][r] = sym;
          const cellEl = document.createElement('div');
          cellEl.className = 'symbol-cell';
          cellEl.id = `cell-${c}-${r}`;
          cellEl.innerHTML = `<span class="sym-inner">${sym.icon}</span>`;
          colEl.appendChild(cellEl);
        }
        gridEl.appendChild(colEl);
      }
    }

    // Заполнение таблицы выплат
    function initPaytableDOM() {
      const list = document.getElementById('paytableList');
      list.innerHTML = SYMBOLS.map(s => `
        <div class="pt-row">
          <div class="pt-sym">
            <span>${s.icon}</span>
            <span style="font-size:13px;font-weight:700;">${s.name}</span>
          </div>
          <div class="pt-mult">
            5× = x${s.mult[5]}<br>
            4× = x${s.mult[4]} &nbsp;|&nbsp; 3× = x${s.mult[3]}
          </div>
        </div>
      `).join('');
    }

    // Всплывающее уведомление
    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.remove('show'), 2600);
    }

    // Обновление UI
    function updateUI() {
      const currentBet = BET_STEPS[betIndex];
      document.getElementById('balanceDisplay').textContent = balance.toLocaleString('ru-RU');
      document.getElementById('betDisplay').textContent = currentBet;
      document.getElementById('spinBtn').disabled = isSpinning || balance < currentBet;

      // Динамический прогрессивный джекпот на экране
      document.getElementById('jpMinor').textContent = (currentBet * 50).toLocaleString('ru-RU');
      document.getElementById('jpMajor').textContent = (currentBet * 200).toLocaleString('ru-RU');
      document.getElementById('jpGrand').textContent = (currentBet * 1000).toLocaleString('ru-RU');
      persistUserState();
    }

    function changeBet(delta) {
      if (isSpinning) return;
      betIndex = Math.max(0, Math.min(BET_STEPS.length - 1, betIndex + delta));
      playTone(420, 'sine', 0.05, 0.08);
      updateUI();
    }

    function setMaxBet() {
      if (isSpinning) return;
      betIndex = BET_STEPS.length - 1;
      playTone(580, 'triangle', 0.08, 0.1);
      showToast(`Максимальная ставка: ${BET_STEPS[betIndex]}`);
      updateUI();
    }

    // Модальные окна
    function openModal(id) {
      document.getElementById(id).classList.add('open');
    }

    function closeModal(id) {
      if (txInProgress && id === 'depositModal') return;
      document.getElementById(id).classList.remove('open');
    }

    function backdropClose(event, id) {
      if (event.target.id === id) closeModal(id);
    }

    // Симуляция подключения TON Connect
    function toggleWalletConnect() {
      walletConnected = !walletConnected;
      const btn = document.getElementById('walletBtn');
      const status = document.getElementById('walletStatus');
      if (walletConnected) {
        btn.textContent = 'UQD8...9xK4';
        btn.classList.add('connected');
        status.textContent = 'Подключён: Tonkeeper (TON)';
        showToast('Кошелёк TON успешно подключён');
        playCoinSound();
      } else {
        btn.textContent = 'TON Connect';
        btn.classList.remove('connected');
        status.textContent = 'Кошелёк TON не подключён';
      }
    }

    // Выбор валюты пополнения (USDT / TON)
    function selectCurrency(curr) {
      selectedCurrency = curr;
      document.getElementById('tabUSDT').classList.toggle('active', curr === 'USDT');
      document.getElementById('tabTON').classList.toggle('active', curr === 'TON');
      document.querySelectorAll('.pkg-price').forEach(el => {
        el.textContent = curr === 'USDT' ? el.dataset.usdt : el.dataset.ton;
      });
    }

    // Логика окна вывода средств
    function openWithdrawModal() {
      if (walletConnected && !document.getElementById('wdAddressInput').value) {
        document.getElementById('wdAddressInput').value = 'UQD8vN7pL2mX9qR4tW8yZ3cF6hJ1kM5nP9xK4';
      }
      recalcWithdraw();
      renderWithdrawHistory();
      openModal('withdrawModal');
    }

    function selectWdCurrency(curr) {
      wdCurrency = curr;
      document.getElementById('wdTabUSDT').classList.toggle('active', curr === 'USDT');
      document.getElementById('wdTabTON').classList.toggle('active', curr === 'TON');
      recalcWithdraw();
    }

    function recalcWithdraw() {
      const credits = Number(document.getElementById('wdCreditsInput').value) || 0;
      const usdtVal = credits / 50; // 250 кредитов = 5 USDT -> 50 кредитов = 1 USDT
      const previewEl = document.getElementById('wdPayoutPreview');
      if (wdCurrency === 'USDT') {
        previewEl.textContent = `${usdtVal.toFixed(2)} USDT`;
      } else {
        previewEl.textContent = `${(usdtVal * 0.2).toFixed(2)} TON`;
      }
    }

    function submitWithdraw() {
      const address = document.getElementById('wdAddressInput').value.trim();
      const credits = Math.floor(Number(document.getElementById('wdCreditsInput').value) || 0);

      if (credits < 500) {
        showToast('Минимальная сумма вывода — 500 кредитов');
        return;
      }
      if (credits > balance) {
        showToast('Недостаточно кредитов на балансе');
        return;
      }
      if (address.length < 10) {
        showToast('Введите корректный адрес криптокошелька');
        return;
      }

      const usdtVal = credits / 50;
      const payoutLabel = wdCurrency === 'USDT'
        ? `${usdtVal.toFixed(2)} USDT`
        : `${(usdtVal * 0.2).toFixed(2)} TON`;

      balance -= credits;
      withdrawHistory.unshift({
        id: Math.floor(10000 + Math.random() * 90000),
        payout: payoutLabel,
        address: `${address.slice(0, 6)}...${address.slice(-4)}`,
        status: 'В обработке'
      });

      playCoinSound();
      if (tg && tg.HapticFeedback) {
        tg.HapticFeedback.notificationOccurred('success');
      }

      renderWithdrawHistory();
      updateUI();
      showToast(`Заявка на ${payoutLabel} создана!`);
    }

    function renderWithdrawHistory() {
      const listEl = document.getElementById('wdHistoryList');
      if (!withdrawHistory.length) {
        listEl.innerHTML = '<div class="rules-note" style="text-align:center;">История заявок на вывод пуста</div>';
        return;
      }
      listEl.innerHTML = withdrawHistory.slice(0, 5).map(item => `
        <div class="wd-item">
          <span>#${item.id} • <strong>${item.payout}</strong> (${item.address})</span>
          <span style="color:#ffd700;font-weight:700;">${item.status}</span>
        </div>
      `).join('');
    }

    // Пополнение баланса криптовалютой (демо-транзакция)
    function processCryptoDeposit(usdtAmount, creditsToAdd) {
      if (txInProgress) return;
      txInProgress = true;

      if (!walletConnected) {
        toggleWalletConnect();
      }

      const loader = document.getElementById('txLoader');
      loader.style.display = 'block';
      const label = selectedCurrency === 'USDT' ? `${usdtAmount} USDT` : `${(usdtAmount * 0.2).toFixed(1)} TON`;
      loader.textContent = `⏳ Подтверждение перевода ${label} в сети TON...`;

      setTimeout(() => {
        txInProgress = false;
        loader.style.display = 'none';
        balance += creditsToAdd;
        closeModal('depositModal');
        playCoinSound();

        if (tg && tg.HapticFeedback) {
          tg.HapticFeedback.notificationOccurred('success');
        }

        const statusEl = document.getElementById('statusText');
        statusEl.textContent = `Зачислено +${creditsToAdd} кредитов (${label}). Удачи в игре!`;
        statusEl.classList.add('highlight');
        showToast(`+${creditsToAdd} кредитов зачислено!`);
        updateUI();
      }, 950);
    }

    // Сброс подсветки выигрышных ячеек
    function clearWinHighlights() {
      document.querySelectorAll('.symbol-cell.win').forEach(el => el.classList.remove('win'));
    }

    // Проверка выигрышных линий после остановки барабанов
    function evaluateWins(bet) {
      let totalWin = 0;
      const winningCells = new Set();

      PAYLINES.forEach(line => {
        const firstSym = gridState[0][line[0]];
        let matchCount = 1;
        for (let c = 1; c < 5; c++) {
          if (gridState[c][line[c]].id === firstSym.id) {
            matchCount++;
          } else {
            break;
          }
        }

        if (matchCount >= 3) {
          const lineWin = Math.round(bet * firstSym.mult[matchCount]);
          totalWin += lineWin;
          for (let c = 0; c < matchCount; c++) {
            winningCells.add(`cell-${c}-${line[c]}`);
          }
        }
      });

      winningCells.forEach(cellId => {
        const el = document.getElementById(cellId);
        if (el) el.classList.add('win');
      });

      return totalWin;
    }

    // Запуск вращения барабанов
    function startSpin() {
      const currentBet = BET_STEPS[betIndex];
      if (isSpinning) return;

      if (balance < currentBet) {
        stopAutoSpin();
        showToast('Недостаточно кредитов — пополните баланс');
        openModal('depositModal');
        return;
      }

      isSpinning = true;
      balance -= currentBet;
      clearWinHighlights();
      document.getElementById('lastWinDisplay').textContent = '0';

      const statusEl = document.getElementById('statusText');
      statusEl.textContent = 'Барабаны вращаются...';
      statusEl.classList.remove('highlight');
      updateUI();

      if (tg && tg.HapticFeedback) {
        tg.HapticFeedback.impactOccurred('medium');
      }

      // Генерируем финальный результат заранее
      const finalMatrix = Array.from({ length: 5 }, () =>
        Array.from({ length: 3 }, () => getRandomSymbol())
      );

      // Запускаем анимацию прокрутки каждой колонки с поочерёдной остановкой
      for (let c = 0; c < 5; c++) {
        const colEl = document.getElementById(`col-${c}`);
        colEl.classList.add('spinning');

        const spinInterval = setInterval(() => {
          for (let r = 0; r < 3; r++) {
            const randSym = SYMBOLS[Math.floor(Math.random() * SYMBOLS.length)];
            document.getElementById(`cell-${c}-${r}`).innerHTML =
              `<span class="sym-inner">${randSym.icon}</span>`;
          }
        }, 70);

        // Поочерёдная остановка колонок слева направо
        setTimeout(() => {
          clearInterval(spinInterval);
          colEl.classList.remove('spinning');
          for (let r = 0; r < 3; r++) {
            gridState[c][r] = finalMatrix[c][r];
            document.getElementById(`cell-${c}-${r}`).innerHTML =
              `<span class="sym-inner">${finalMatrix[c][r].icon}</span>`;
          }
          playReelStopSound(c);

          // Когда остановилась последняя 5-я колонка
          if (c === 4) {
            finishSpin(currentBet);
          }
        }, 650 + c * 220);
      }
    }

    function finishSpin(bet) {
      const winAmount = evaluateWins(bet);
      isSpinning = false;

      const statusEl = document.getElementById('statusText');
      if (winAmount > 0) {
        balance += winAmount;
        document.getElementById('lastWinDisplay').textContent = `+${winAmount}`;
        statusEl.textContent = winAmount >= bet * 10
          ? `🔥 МЕГА ВЫИГРЫШ! +${winAmount} кредитов!`
          : `🎉 Выигрышная комбинация: +${winAmount} кредитов!`;
        statusEl.classList.add('highlight');
        playWinSound(winAmount >= bet * 10);

        if (tg && tg.HapticFeedback) {
          tg.HapticFeedback.notificationOccurred('success');
        }
      } else {
        statusEl.textContent = balance >= BET_STEPS[betIndex]
          ? 'Попробуйте ещё раз — удача рядом!'
          : 'Баланс исчерпан. Пополните счёт криптой!';
      }

      updateUI();

      // Продолжение авто-игры, если включена
      if (isAutoSpin) {
        if (balance >= BET_STEPS[betIndex]) {
          autoSpinTimer = setTimeout(() => {
            if (isAutoSpin) startSpin();
          }, winAmount > 0 ? 1200 : 650);
        } else {
          stopAutoSpin();
          showToast('Авто-игра остановлена: пополните баланс');
        }
      }
    }

    function toggleAutoSpin() {
      if (isAutoSpin) {
        stopAutoSpin();
      } else {
        const currentBet = BET_STEPS[betIndex];
        if (balance < currentBet) {
          openModal('depositModal');
          return;
        }
        isAutoSpin = true;
        const btn = document.getElementById('autoBtn');
        btn.classList.add('active');
        btn.innerHTML = 'STOP<br>AUTO';
        if (!isSpinning) startSpin();
      }
    }

    function stopAutoSpin() {
      isAutoSpin = false;
      clearTimeout(autoSpinTimer);
      const btn = document.getElementById('autoBtn');
      btn.classList.remove('active');
      btn.innerHTML = 'AUTO<br>SPIN';
    }

    // Инициализация при загрузке
    window.addEventListener('DOMContentLoaded', () => {
      initTelegramAuth();
      initReelsDOM();
      initPaytableDOM();
      updateUI();
    });
  </script>
</body>
</html>
