<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <!-- 防止手機縮放與雙擊延遲 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>療癒俄羅斯方塊</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@600;700&family=Zen+Maru+Gothic:wght@500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-gradient: linear-gradient(145deg, #f7f3ee 0%, #edf3f7 50%, #f4eff6 100%);
      --card-bg: rgba(255, 255, 255, 0.78);
      --card-border: rgba(255, 255, 255, 0.9);
      --text-main: #334155;
      --text-muted: #798a9d;
      --accent-deep: #476882;
      --accent-soft: #eaf1f7;
      --btn-active: #dce7f0;
      --gold-accent: #d9a05b;
      --danger-soft: #f9ebeb;
      --danger-text: #c26464;
      --shadow-soft: 0 12px 30px rgba(118, 137, 161, 0.12);
    }

    /* 修正全域選擇器，並保留 input 可選取文字 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Zen Maru Gothic', 'Plus Jakarta Sans', sans-serif;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
    }

    input, textarea {
      user-select: text !important;
      -webkit-user-select: text !important;
    }

    body {
      background: var(--bg-gradient);
      color: var(--text-main);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      min-height: 100dvh;
      overflow-x: hidden;
      touch-action: manipulation;
    }

    .app-container {
      width: 100%;
      max-width: 820px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }

    /* 頂部標題 */
    header {
      text-align: center;
    }

    header h1 {
      font-size: 1.5rem;
      letter-spacing: 2px;
      color: #273849;
    }

    header p {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-top: 4px;
    }

    /* 遊戲主區塊卡片 */
    .game-board-card {
      background: var(--card-bg);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid var(--card-border);
      box-shadow: var(--shadow-soft);
      border-radius: 24px;
      padding: 18px;
      display: flex;
      gap: 20px;
      align-items: center;
      justify-content: center;
      width: 100%;
      max-width: 580px;
    }

    .canvas-wrapper {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #tetris {
      background: #fdfefe;
      border: 3px solid #ffffff;
      border-radius: 18px;
      box-shadow: inset 0 2px 10px rgba(0,0,0,0.02), 0 8px 20px rgba(118, 137, 161, 0.12);
      display: block;
      max-width: 100%;
      height: auto;
    }

    /* 側邊資訊欄 */
    .side-info {
      display: flex;
      flex-direction: column;
      gap: 10px;
      width: 145px;
    }

    .score-pair {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .info-box {
      background: rgba(255, 255, 255, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.85);
      border-radius: 16px;
      padding: 10px 12px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.015);
    }

    .info-box.best-box {
      background: linear-gradient(180deg, rgba(255,253,248,0.8) 0%, rgba(255,255,255,0.65) 100%);
      border-color: rgba(236, 201, 123, 0.45);
    }

    .info-label {
      font-size: 0.75rem;
      font-weight: 700;
      color: var(--text-muted);
      letter-spacing: 1px;
    }

    .info-value {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--accent-deep);
      margin-top: 2px;
    }

    .best-box .info-value {
      color: #b5843d;
      font-size: 1.35rem;
    }

    #next {
      display: block;
      margin: 4px auto 0;
      border-radius: 10px;
    }

    .aux-controls {
      display: flex;
      flex-direction: column;
      gap: 7px;
    }

    .aux-btn {
      background: #ffffff;
      border: 1px solid rgba(215, 225, 235, 0.8);
      color: var(--text-main);
      border-radius: 12px;
      padding: 8px 10px;
      font-size: 0.82rem;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      transition: all 0.15s ease;
      box-shadow: 0 2px 4px rgba(0,0,0,0.02);
    }

    .aux-btn:hover {
      background: #f8fbfd;
    }

    .aux-btn:active {
      transform: scale(0.96);
      background: var(--btn-active);
    }

    .aux-btn.active {
      background: var(--accent-deep);
      color: #fff;
    }

    .aux-btn.rank-btn {
      background: linear-gradient(135deg, #fffdf9 0%, #f7f1e6 100%);
      border-color: rgba(224, 192, 138, 0.6);
      color: #7c5c2b;
    }

    /* 手機虛擬手把 */
    .mobile-controls {
      display: grid;
      grid-template-columns: repeat(3, 1fr) 1.2fr;
      gap: 8px;
      width: 100%;
      max-width: 440px;
      padding: 4px;
    }

    .d-pad {
      grid-column: span 3;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }

    .act-pad {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .touch-btn {
      background: #ffffff;
      border: 1px solid rgba(220, 230, 240, 0.9);
      border-radius: 16px;
      height: 52px;
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--accent-deep);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(118, 137, 161, 0.08);
      touch-action: manipulation;
    }

    .touch-btn:active {
      background: var(--accent-soft);
      transform: scale(0.94);
    }

    .touch-btn.primary {
      background: #88a4bc;
      color: #ffffff;
      border-color: #88a4bc;
    }

    .touch-btn.primary:active {
      background: var(--accent-deep);
    }

    .key-hints-desktop {
      font-size: 0.8rem;
      color: var(--text-muted);
      text-align: center;
    }

    /* 玻璃擬態彈窗 (Modal) */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(51, 65, 85, 0.28);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.22s ease;
    }

    .modal-overlay.show {
      opacity: 1;
      pointer-events: auto;
    }

    .modal-card {
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(24px);
      -webkit-backdrop-filter: blur(24px);
      border: 1px solid #ffffff;
      border-radius: 26px;
      padding: 24px 20px;
      width: 100%;
      max-width: 390px;
      box-shadow: 0 20px 45px rgba(71, 104, 130, 0.18);
      transform: translateY(10px) scale(0.98);
      transition: transform 0.22s ease;
      text-align: center;
    }

    .modal-overlay.show .modal-card {
      transform: translateY(0) scale(1);
    }

    .modal-icon {
      font-size: 2.2rem;
      margin-bottom: 6px;
    }

    .modal-title {
      font-size: 1.25rem;
      font-weight: 700;
      color: #273849;
      letter-spacing: 1px;
    }

    .modal-subtitle {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-top: 4px;
      line-height: 1.5;
    }

    /* 結算分數展示 */
    .final-score-badge {
      background: var(--accent-soft);
      border-radius: 18px;
      padding: 14px;
      margin: 14px 0;
    }

    .final-score-label {
      font-size: 0.78rem;
      color: var(--text-muted);
      font-weight: 700;
    }

    .final-score-num {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 2.1rem;
      font-weight: 700;
      color: var(--accent-deep);
      margin-top: 2px;
    }

    .nickname-group {
      margin: 12px 0 16px;
      text-align: left;
    }

    .nickname-group label {
      display: block;
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--text-main);
      margin-bottom: 6px;
      padding-left: 4px;
    }

    .nickname-input {
      width: 100%;
      padding: 11px 14px;
      border-radius: 14px;
      border: 1.5px solid #d8e3ed;
      background: #ffffff;
      font-size: 0.95rem;
      color: var(--text-main);
      outline: none;
      transition: border-color 0.2s;
    }

    .nickname-input:focus {
      border-color: #88a4bc;
    }

    /* 排行榜清單 */
    .leaderboard-list {
      margin: 14px 0;
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 290px;
      overflow-y: auto;
    }

    .rank-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(247, 250, 252, 0.9);
      border: 1px solid rgba(226, 236, 245, 0.9);
      border-radius: 14px;
      padding: 10px 12px;
      text-align: left;
    }

    .rank-item.top-1 {
      background: linear-gradient(135deg, #fffcf5 0%, #fbf3e4 100%);
      border-color: rgba(236, 201, 123, 0.65);
    }

    .rank-left {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .rank-badge {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      background: #e6eef5;
      color: var(--accent-deep);
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-weight: 700;
      font-size: 0.85rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .top-1 .rank-badge {
      background: #ecc97b;
      color: #5c4318;
    }

    .rank-info {
      min-width: 0;
    }

    .rank-name {
      font-size: 0.92rem;
      font-weight: 700;
      color: var(--text-main);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .rank-date {
      font-size: 0.72rem;
      color: var(--text-muted);
      margin-top: 1px;
    }

    .rank-score {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--accent-deep);
      margin-left: 8px;
      flex-shrink: 0;
    }

    .empty-rank {
      padding: 26px 12px;
      color: var(--text-muted);
      font-size: 0.88rem;
      background: rgba(248, 250, 252, 0.7);
      border-radius: 16px;
    }

    /* 彈窗按鈕群 */
    .modal-actions {
      display: flex;
      gap: 10px;
      margin-top: 16px;
    }

    .modal-btn {
      flex: 1;
      padding: 11px 14px;
      border-radius: 14px;
      border: 1px solid #d8e3ed;
      background: #ffffff;
      color: var(--text-main);
      font-size: 0.9rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .modal-btn:active {
      transform: scale(0.97);
    }

    .modal-btn.primary {
      background: #6d8fa9;
      border-color: #6d8fa9;
      color: #ffffff;
    }

    .modal-btn.primary:hover {
      background: var(--accent-deep);
    }

    .modal-btn.danger {
      background: var(--danger-soft);
      border-color: #f0d4d4;
      color: var(--danger-text);
    }

    /* 二次確認橫幅 (取代 confirm()) */
    .confirm-bar {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 14px;
      background: var(--danger-soft);
      border: 1px solid #f0d4d4;
      display: none;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 0.8rem;
      color: var(--danger-text);
    }

    .confirm-bar.show {
      display: flex;
    }

    .confirm-mini-btns {
      display: flex;
      gap: 6px;
    }

    .mini-btn {
      padding: 5px 10px;
      border-radius: 10px;
      border: none;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
    }

    .mini-btn.yes {
      background: #c26464;
      color: #ffffff;
    }

    .mini-btn.no {
      background: #ffffff;
      color: var(--text-main);
    }

    /* 手機畫面適配 */
    @media (max-width: 480px) {
      .game-board-card {
        padding: 12px;
        gap: 12px;
        border-radius: 20px;
      }

      #tetris {
        width: 180px;
        height: 300px;
      }

      .side-info {
        width: 106px;
        gap: 7px;
      }

      .info-box {
        padding: 7px 8px;
        border-radius: 14px;
      }

      .info-value {
        font-size: 1.25rem;
      }

      .best-box .info-value {
        font-size: 1.15rem;
      }

      .aux-btn {
        padding: 7px 6px;
        font-size: 0.78rem;
      }

      .key-hints-desktop {
        display: none;
      }
    }
  </style>
</head>
<body>

<div class="app-container">
  <header>
    <h1>🌱 療癒俄羅斯方塊</h1>
    <p>深呼吸 · 安放每一份平靜</p>
  </header>

  <div class="game-board-card">
    <div class="canvas-wrapper">
      <canvas id="tetris" width="240" height="400"></canvas>
    </div>

    <div class="side-info">
      <div class="score-pair">
        <div class="info-box">
          <div class="info-label">目前分數</div>
          <div id="score" class="info-value">0</div>
        </div>
        <div class="info-box best-box">
          <div class="info-label">✨ 最高分</div>
          <div id="best-score" class="info-value">0</div>
        </div>
      </div>

      <div class="info-box">
        <div class="info-label">下一塊</div>
        <canvas id="next" width="66" height="66"></canvas>
      </div>

      <div class="aux-controls">
        <button id="btn-rank" class="aux-btn rank-btn">🏆 排行榜</button>
        <button id="btn-undo" class="aux-btn">↩ 倒退</button>
        <button id="btn-freeze" class="aux-btn">☁️ 懸浮</button>
        <button id="btn-pause" class="aux-btn">⏸ 暫停</button>
      </div>
    </div>
  </div>

  <!-- 手機虛擬按鍵 -->
  <div class="mobile-controls">
    <div class="d-pad">
      <div></div>
      <button class="touch-btn" id="ctrl-up">↑</button>
      <div></div>
      <button class="touch-btn" id="ctrl-left">←</button>
      <button class="touch-btn" id="ctrl-down">↓</button>
      <button class="touch-btn" id="ctrl-right">→</button>
    </div>
    <div class="act-pad">
      <button class="touch-btn primary" id="ctrl-drop">落底</button>
      <button class="touch-btn" id="ctrl-rotate">旋轉</button>
    </div>
  </div>

  <div class="key-hints-desktop">
    鍵盤操作：← → 移動 ｜ ↑ 旋轉 ｜ ↓ 加速 ｜ Space 落底 ｜ Z 回上一步
  </div>
</div>

<!-- 排行榜彈窗 -->
<div id="leaderboard-modal" class="modal-overlay" aria-hidden="true">
  <div class="modal-card">
    <div class="modal-icon">🏆</div>
    <div class="modal-title">靜心時光排行榜</div>
    <div class="modal-subtitle">記錄每一次專注與平靜的足跡（前 5 名）</div>

    <div id="leaderboard-list" class="leaderboard-list"></div>

    <!-- 溫和的二次確認列 -->
    <div id="clear-confirm-bar" class="confirm-bar">
      <span>確定要清空所有紀錄嗎？</span>
      <div class="confirm-mini-btns">
        <button id="btn-confirm-clear-yes" class="mini-btn yes">確定</button>
        <button id="btn-confirm-clear-no" class="mini-btn no">取消</button>
      </div>
    </div>

    <div class="modal-actions">
      <button id="btn-clear-rank" class="modal-btn danger">清除紀錄</button>
      <button id="btn-close-rank" class="modal-btn primary">返回遊戲</button>
    </div>
  </div>
</div>

<!-- 遊戲結束 / 新紀錄結算彈窗 -->
<div id="gameover-modal" class="modal-overlay" aria-hidden="true">
  <div class="modal-card">
    <div id="go-icon" class="modal-icon">🍵</div>
    <div id="go-title" class="modal-title">辛苦了，歇口氣吧</div>
    <div id="go-subtitle" class="modal-subtitle">方塊已堆疊至頂端，感謝這段專注的時光</div>

    <div class="final-score-badge">
      <div class="final-score-label">本次累積分數</div>
      <div id="go-score" class="final-score-num">0</div>
    </div>

    <!-- 進榜時顯示暱稱輸入框 -->
    <div id="new-record-section" class="nickname-group" style="display: none;">
      <label for="player-nickname">🌿 恭喜進入前 5 名！留下你的稱呼：</label>
      <input type="text" id="player-nickname" class="nickname-input" maxlength="12" placeholder="旅人" value="旅人">
    </div>

    <div class="modal-actions">
      <button id="btn-go-secondary" class="modal-btn">查看榜單</button>
      <button id="btn-go-primary" class="modal-btn primary">再來一局</button>
    </div>
  </div>
</div>

<script>
  const canvas = document.getElementById('tetris');
  const context = canvas.getContext('2d');
  const nextCanvas = document.getElementById('next');
  const nextContext = nextCanvas.getContext('2d');

  context.scale(20, 20);
  nextContext.scale(13.2, 13.2);

  // 本地儲存鍵值
  const STORAGE_KEYS = {
    BEST_SCORE: 'healing_tetris_best_score_v1',
    LEADERBOARD: 'healing_tetris_leaderboard_v1',
    LAST_NICKNAME: 'healing_tetris_last_nickname_v1'
  };

  const MAX_LEADERBOARD_ITEMS = 5;

  const PALETTE = [
    null,
    { main: '#8ca9be', light: '#b9d2e3' }, // I
    { main: '#9bbcd1', light: '#cae2f0' }, // J
    { main: '#d5b29c', light: '#efd5c5' }, // L
    { main: '#ecc97b', light: '#f7e3ad' }, // O
    { main: '#8ec5a6', light: '#c0e5d0' }, // S
    { main: '#bfa7d5', light: '#e1d2f0' }, // T
    { main: '#dea0a0', light: '#f3c7c7' }, // Z
  ];

  function createMatrix(w, h) {
    const matrix = [];
    while (h--) matrix.push(new Array(w).fill(0));
    return matrix;
  }

  function createPiece(type) {
    if (type === 'I') return [[0,1,0,0],[0,1,0,0],[0,1,0,0],[0,1,0,0]];
    if (type === 'L') return [[0,2,0],[0,2,0],[0,2,2]];
    if (type === 'J') return [[0,3,0],[0,3,0],[3,3,0]];
    if (type === 'O') return [[4,4],[4,4]];
    if (type === 'Z') return [[5,5,0],[0,5,5],[0,0,0]];
    if (type === 'S') return [[0,6,6],[6,6,0],[0,0,0]];
    if (type === 'T') return [[0,7,0],[7,7,7],[0,0,0]];
  }

  const arena = createMatrix(12, 20);
  const player = {
    pos: { x: 0, y: 0 },
    matrix: null,
    next: null,
    score: 0,
  };

  let bestScore = 0;
  let isPaused = false;
  let isFrozen = false;
  let isModalOpen = false;
  let wasPausedBeforeModal = false;
  let currentSessionQualified = false;
  let dropInterval = 850;
  let dropCounter = 0;
  let lastTime = 0;
  let historyStack = [];

  // --- 本地資料讀寫工具 ---
  function loadBestScore() {
    try {
      const saved = parseInt(localStorage.getItem(STORAGE_KEYS.BEST_SCORE), 10);
      bestScore = isNaN(saved) ? 0 : saved;
    } catch (e) {
      bestScore = 0;
    }
    updateScoreUI();
  }

  function saveBestScore(newScore) {
    if (newScore > bestScore) {
      bestScore = newScore;
      try {
        localStorage.setItem(STORAGE_KEYS.BEST_SCORE, String(bestScore));
      } catch (e) {}
      updateScoreUI();
    }
  }

  function getLeaderboard() {
    try {
      const raw = localStorage.getItem(STORAGE_KEYS.LEADERBOARD);
      const list = raw ? JSON.parse(raw) : [];
      return Array.isArray(list) ? list : [];
    } catch (e) {
      return [];
    }
  }

  function saveLeaderboard(list) {
    try {
      localStorage.setItem(STORAGE_KEYS.LEADERBOARD, JSON.stringify(list));
    } catch (e) {}
  }

  function isScoreQualified(score) {
    if (score <= 0) return false;
    const list = getLeaderboard();
    if (list.length < MAX_LEADERBOARD_ITEMS) return true;
    const lowestTopScore = list[list.length - 1].score;
    return score > lowestTopScore;
  }

  function formatDateTime(dateObj) {
    const y = dateObj.getFullYear();
    const m = String(dateObj.getMonth() + 1).padStart(2, '0');
    const d = String(dateObj.getDate()).padStart(2, '0');
    const hh = String(dateObj.getHours()).padStart(2, '0');
    const mm = String(dateObj.getMinutes()).padStart(2, '0');
    return `${y}/${m}/${d} ${hh}:${mm}`;
  }

  function addLeaderboardEntry(nickname, score) {
    const cleanName = (nickname || '').trim() || '旅人';
    try {
      localStorage.setItem(STORAGE_KEYS.LAST_NICKNAME, cleanName);
    } catch (e) {}

    const list = getLeaderboard();
    list.push({
      name: cleanName,
      score: score,
      date: formatDateTime(new Date())
    });

    // 依分數由高到低排序，同分時新紀錄排前
    list.sort((a, b) => b.score - a.score);
    const trimmed = list.slice(0, MAX_LEADERBOARD_ITEMS);
    saveLeaderboard(trimmed);

    if (trimmed.length > 0 && trimmed[0].score > bestScore) {
      saveBestScore(trimmed[0].score);
    }
  }

  function updateScoreUI() {
    document.getElementById('score').innerText = player.score;
    document.getElementById('best-score').innerText = bestScore;
  }

  // --- 遊戲核心邏輯 ---
  function saveState() {
    historyStack.push(JSON.stringify({
      arena: arena.map(row => [...row]),
      playerPos: { ...player.pos },
      playerMatrix: player.matrix ? player.matrix.map(row => [...row]) : null,
      playerNext: player.next,
      score: player.score
    }));
    if (historyStack.length > 25) historyStack.shift();
  }

  function undo() {
    if (isModalOpen || !historyStack.length) return;
    const prev = JSON.parse(historyStack.pop());
    for (let y = 0; y < arena.length; ++y) {
      for (let x = 0; x < arena[y].length; ++x) {
        arena[y][x] = prev.arena[y][x];
      }
    }
    player.pos = prev.playerPos;
    player.matrix = prev.playerMatrix;
    player.next = prev.playerNext;
    player.score = prev.score;
    updateScoreUI();
    drawNext();
  }

  function collide(arena, player) {
    const [m, o] = [player.matrix, player.pos];
    for (let y = 0; y < m.length; ++y) {
      for (let x = 0; x < m[y].length; ++x) {
        if (m[y][x] !== 0 && (arena[y + o.y] && arena[y + o.y][x + o.x]) !== 0) {
          return true;
        }
      }
    }
    return false;
  }

  function arenaSweep() {
    let rowCount = 1;
    outer: for (let y = arena.length - 1; y >= 0; --y) {
      for (let x = 0; x < arena[y].length; ++x) {
        if (arena[y][x] === 0) continue outer;
      }
      const row = arena.splice(y, 1)[0].fill(0);
      arena.unshift(row);
      ++y;
      player.score += rowCount * 10;
      rowCount *= 2;
    }
    updateScoreUI();
    if (player.score > bestScore) {
      saveBestScore(player.score);
    }
  }

  function merge(arena, player) {
    player.matrix.forEach((row, y) => {
      row.forEach((value, x) => {
        if (value !== 0) arena[y + player.pos.y][x + player.pos.x] = value;
      });
    });
  }

  function drawRoundedBlock(ctx, x, y, colorIdx, isGhost = false) {
    const p = PALETTE[colorIdx];
    const pad = 0.08;
    const size = 1 - pad * 2;
    const radius = 0.22;

    ctx.save();
    ctx.translate(x + pad, y + pad);
    ctx.beginPath();
    ctx.roundRect(0, 0, size, size, radius);

    if (isGhost) {
      ctx.strokeStyle = p.main;
      ctx.lineWidth = 0.08;
      ctx.setLineDash([0.15, 0.1]);
      ctx.stroke();
      ctx.fillStyle = p.light + '28';
      ctx.fill();
      ctx.restore();
      return;
    }

    ctx.fillStyle = p.main;
    ctx.fill();

    ctx.beginPath();
    ctx.roundRect(0.06, 0.06, size - 0.12, (size - 0.12) * 0.45, [radius * 0.7, radius * 0.7, 0, 0]);
    ctx.fillStyle = 'rgba(255, 255, 255, 0.4)';
    ctx.fill();

    ctx.restore();
  }

  function getGhostY() {
    if (!player.matrix) return player.pos.y;
    const ghost = { pos: { x: player.pos.x, y: player.pos.y }, matrix: player.matrix };
    while (!collide(arena, ghost)) ghost.pos.y++;
    return ghost.pos.y - 1;
  }

  function draw() {
    context.fillStyle = '#fbfcff';
    context.fillRect(0, 0, canvas.width, canvas.height);

    context.strokeStyle = 'rgba(210, 225, 235, 0.35)';
    context.lineWidth = 0.03;
    for (let x = 0; x <= 12; x++) {
      context.beginPath(); context.moveTo(x, 0); context.lineTo(x, 20); context.stroke();
    }
    for (let y = 0; y <= 20; y++) {
      context.beginPath(); context.moveTo(0, y); context.lineTo(12, y); context.stroke();
    }

    arena.forEach((row, y) => {
      row.forEach((value, x) => {
        if (value !== 0) drawRoundedBlock(context, x, y, value);
      });
    });

    if (player.matrix) {
      const ghostY = getGhostY();
      if (ghostY !== player.pos.y) {
        player.matrix.forEach((row, y) => {
          row.forEach((val, x) => {
            if (val !== 0) drawRoundedBlock(context, x + player.pos.x, y + ghostY, val, true);
          });
        });
      }

      player.matrix.forEach((row, y) => {
        row.forEach((value, x) => {
          if (value !== 0) drawRoundedBlock(context, x + player.pos.x, y + player.pos.y, value);
        });
      });
    }
  }

  function drawNext() {
    nextContext.clearRect(0, 0, nextCanvas.width, nextCanvas.height);
    if (!player.next) return;
    const piece = createPiece(player.next);
    const offsetX = (5 - piece[0].length) / 2;
    const offsetY = (5 - piece.length) / 2;
    piece.forEach((row, y) => {
      row.forEach((val, x) => {
        if (val !== 0) drawRoundedBlock(nextContext, x + offsetX, y + offsetY, val);
      });
    });
  }

  function playerDrop() {
    if (isPaused || isModalOpen) return;
    saveState();
    player.pos.y++;
    if (collide(arena, player)) {
      player.pos.y--;
      merge(arena, player);
      arenaSweep();
      playerReset();
    }
    dropCounter = 0;
  }

  function playerHardDrop() {
    if (isPaused || isModalOpen) return;
    saveState();
    player.pos.y = getGhostY();
    merge(arena, player);
    arenaSweep();
    playerReset();
    dropCounter = 0;
  }

  function playerMove(dir) {
    if (isPaused || isModalOpen) return;
    saveState();
    player.pos.x += dir;
    if (collide(arena, player)) player.pos.x -= dir;
  }

  function playerRotate(dir = 1) {
    if (isPaused || isModalOpen) return;
    saveState();
    const pos = player.pos.x;
    let offset = 1;
    rotate(player.matrix, dir);
    while (collide(arena, player)) {
      player.pos.x += offset;
      offset = -(offset + (offset > 0 ? 1 : -1));
      if (offset > player.matrix[0].length) {
        rotate(player.matrix, -dir);
        player.pos.x = pos;
        return;
      }
    }
  }

  function rotate(matrix, dir) {
    for (let y = 0; y < matrix.length; ++y) {
      for (let x = 0; x < y; ++x) {
        [matrix[x][y], matrix[y][x]] = [matrix[y][x], matrix[x][y]];
      }
    }
    if (dir > 0) matrix.forEach(row => row.reverse());
    else matrix.reverse();
  }

  function resetArenaAndScore() {
    arena.forEach(row => row.fill(0));
    historyStack = [];
    player.score = 0;
    updateScoreUI();
  }

  function playerReset() {
    const pieces = 'ILJOTSZ';
    if (!player.next) player.next = pieces[pieces.length * Math.random() | 0];
    player.matrix = createPiece(player.next);
    player.next = pieces[pieces.length * Math.random() | 0];
    player.pos.y = 0;
    player.pos.x = (arena[0].length / 2 | 0) - (player.matrix[0].length / 2 | 0);
    drawNext();

    // 觸頂遊戲結束
    if (collide(arena, player)) {
      const finishedScore = player.score;
      saveBestScore(finishedScore);
      openGameOverModal(finishedScore);
    }
  }

  function update(time = 0) {
    const deltaTime = time - lastTime;
    lastTime = time;

    if (!isPaused && !isFrozen && !isModalOpen) {
      dropCounter += deltaTime;
      if (dropCounter > dropInterval) playerDrop();
    }
    draw();
    requestAnimationFrame(update);
  }

  // --- 彈窗與排行榜互動控制 ---
  const leaderboardModal = document.getElementById('leaderboard-modal');
  const gameoverModal = document.getElementById('gameover-modal');
  const clearConfirmBar = document.getElementById('clear-confirm-bar');
  const nicknameInput = document.getElementById('player-nickname');

  function setModalPauseState(open) {
    if (open && !isModalOpen) {
      wasPausedBeforeModal = isPaused;
      isPaused = true;
      isModalOpen = true;
    } else if (!open && isModalOpen) {
      isModalOpen = false;
      isPaused = wasPausedBeforeModal;
      pauseBtn.classList.toggle('active', isPaused);
      pauseBtn.innerText = isPaused ? '▶ 繼續' : '⏸ 暫停';
    }
  }

  function renderLeaderboardList() {
    const container = document.getElementById('leaderboard-list');
    const list = getLeaderboard();
    clearConfirmBar.classList.remove('show');

    if (list.length === 0) {
      container.innerHTML = `<div class="empty-rank">🌱 目前還沒有紀錄喔<br>放輕鬆玩一局，留下你的第一道足跡吧！</div>`;
      return;
    }

    container.innerHTML = list.map((item, idx) => {
      const rankNum = idx + 1;
      const medal = rankNum === 1 ? '👑' : rankNum;
      return `
        <div class="rank-item ${rankNum === 1 ? 'top-1' : ''}">
          <div class="rank-left">
            <div class="rank-badge">${medal}</div>
            <div class="rank-info">
              <div class="rank-name">${escapeHtml(item.name)}</div>
              <div class="rank-date">${escapeHtml(item.date)}</div>
            </div>
          </div>
          <div class="rank-score">${item.score}</div>
        </div>
      `;
    }).join('');
  }

  function escapeHtml(str) {
    return String(str)
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;');
  }

  function openLeaderboardModal() {
    gameoverModal.classList.remove('show');
    renderLeaderboardList();
    setModalPauseState(true);
    leaderboardModal.classList.add('show');
  }

  function closeLeaderboardModal() {
    leaderboardModal.classList.remove('show');
    clearConfirmBar.classList.remove('show');
    setModalPauseState(false);
  }

  function openGameOverModal(finalScore) {
    setModalPauseState(true);
    currentSessionQualified = isScoreQualified(finalScore);

    document.getElementById('go-score').innerText = finalScore;
    const recordSection = document.getElementById('new-record-section');
    const goIcon = document.getElementById('go-icon');
    const goTitle = document.getElementById('go-title');
    const goSubtitle = document.getElementById('go-subtitle');
    const primaryBtn = document.getElementById('btn-go-primary');
    const secondaryBtn = document.getElementById('btn-go-secondary');

    if (currentSessionQualified) {
      goIcon.innerText = '✨';
      goTitle.innerText = '太棒了！寫下新紀錄';
      goSubtitle.innerText = '你的平靜與專注登上了排行榜前 5 名';
      recordSection.style.display = 'block';
      try {
        const lastNick = localStorage.getItem(STORAGE_KEYS.LAST_NICKNAME);
        nicknameInput.value = lastNick || '旅人';
      } catch (e) {
        nicknameInput.value = '旅人';
      }
      primaryBtn.innerText = '儲存並查看榜單';
      secondaryBtn.innerText = '略過並重玩';
    } else {
      goIcon.innerText = '🍵';
      goTitle.innerText = '辛苦了，歇口氣吧';
      goSubtitle.innerText = '方塊已堆疊至頂端，感謝這段專注的時光';
      recordSection.style.display = 'none';
      primaryBtn.innerText = '再來一局';
      secondaryBtn.innerText = '查看排行榜';
    }

    gameoverModal.classList.add('show');
    if (currentSessionQualified) {
      setTimeout(() => nicknameInput.focus(), 120);
    }
  }

  function startNewRoundFromGameOver() {
    gameoverModal.classList.remove('show');
    resetArenaAndScore();
    wasPausedBeforeModal = false;
    setModalPauseState(false);
    playerReset();
  }

  // 結算視窗按鈕事件
  document.getElementById('btn-go-primary').addEventListener('click', () => {
    if (currentSessionQualified) {
      const scoreToSave = player.score;
      addLeaderboardEntry(nicknameInput.value, scoreToSave);
      resetArenaAndScore();
      wasPausedBeforeModal = false;
      playerReset();
      openLeaderboardModal();
    } else {
      startNewRoundFromGameOver();
    }
  });

  document.getElementById('btn-go-secondary').addEventListener('click', () => {
    if (currentSessionQualified) {
      // 略過儲存直接重玩
      startNewRoundFromGameOver();
    } else {
      // 未進榜時點擊查看排行榜，先重置盤面以便關閉榜單後可繼續新局
      resetArenaAndScore();
      wasPausedBeforeModal = false;
      playerReset();
      openLeaderboardModal();
    }
  });

  // 支援在暱稱輸入框按 Enter 直接儲存
  nicknameInput.addEventListener('keydown', (e) => {
    e.stopPropagation();
    if (e.key === 'Enter') {
      document.getElementById('btn-go-primary').click();
    }
  });

  // 排行榜清除與關閉事件
  document.getElementById('btn-clear-rank').addEventListener('click', () => {
    if (getLeaderboard().length === 0) return;
    clearConfirmBar.classList.add('show');
  });

  document.getElementById('btn-confirm-clear-no').addEventListener('click', () => {
    clearConfirmBar.classList.remove('show');
  });

  document.getElementById('btn-confirm-clear-yes').addEventListener('click', () => {
    saveLeaderboard([]);
    bestScore = 0;
    try {
      localStorage.removeItem(STORAGE_KEYS.BEST_SCORE);
    } catch (e) {}
    updateScoreUI();
    renderLeaderboardList();
  });

  document.getElementById('btn-close-rank').addEventListener('click', closeLeaderboardModal);

  // 點擊遮罩關閉排行榜（結算視窗不允許誤觸背景關閉）
  leaderboardModal.addEventListener('click', (e) => {
    if (e.target === leaderboardModal) closeLeaderboardModal();
  });

  // 鍵盤操作（彈窗開啟時停用遊戲熱鍵）
  document.addEventListener('keydown', e => {
    if (isModalOpen) {
      if (e.key === 'Escape' && leaderboardModal.classList.contains('show')) {
        closeLeaderboardModal();
      }
      return;
    }

    if (e.keyCode === 37) playerMove(-1);
    else if (e.keyCode === 39) playerMove(1);
    else if (e.keyCode === 40) playerDrop();
    else if (e.keyCode === 38) playerRotate(1);
    else if (e.keyCode === 32) { e.preventDefault(); playerHardDrop(); }
    else if (e.keyCode === 90 || e.keyCode === 122) undo();
    else if (e.keyCode === 80 || e.keyCode === 112) togglePause();
    else if (e.keyCode === 70 || e.keyCode === 102) toggleFreeze();
  });

  function bindTouch(elementId, action) {
    const el = document.getElementById(elementId);
    let isTouch = false;
    el.addEventListener('touchstart', e => {
      e.preventDefault();
      isTouch = true;
      action();
    }, { passive: false });
    el.addEventListener('click', () => {
      if (!isTouch) action();
      isTouch = false;
    });
  }

  bindTouch('ctrl-left', () => playerMove(-1));
  bindTouch('ctrl-right', () => playerMove(1));
  bindTouch('ctrl-up', () => playerRotate(1));
  bindTouch('ctrl-rotate', () => playerRotate(1));
  bindTouch('ctrl-down', () => playerDrop());
  bindTouch('ctrl-drop', () => playerHardDrop());

  const pauseBtn = document.getElementById('btn-pause');
  const freezeBtn = document.getElementById('btn-freeze');

  function togglePause() {
    if (isModalOpen) return;
    isPaused = !isPaused;
    pauseBtn.classList.toggle('active', isPaused);
    pauseBtn.innerText = isPaused ? '▶ 繼續' : '⏸ 暫停';
  }

  function toggleFreeze() {
    if (isModalOpen) return;
    isFrozen = !isFrozen;
    freezeBtn.classList.toggle('active', isFrozen);
  }

  bindTouch('btn-rank', openLeaderboardModal);
  bindTouch('btn-pause', togglePause);
  bindTouch('btn-freeze', toggleFreeze);
  bindTouch('btn-undo', undo);

  // 初始化載入與啟動遊戲
  loadBestScore();
  playerReset();
  update();
</script>
</body>
</html>
