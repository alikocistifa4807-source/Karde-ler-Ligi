<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kardeşler Ligi</title>
  <style>
    body {
      font-family: "Segoe UI", sans-serif;
      background: #000; /* siyah arka plan */
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      gap: 20px;
      text-align: center;
    }

    .scoreboard {
      display: flex;
      justify-content: center;
      align-items: flex-start;
      gap: 40px;
      background: rgba(255, 255, 255, 0.05);
      padding: 30px 60px;
      border-radius: 15px;
      box-shadow: 0 0 20px rgba(255,255,255,0.1);
    }

    .team {
      font-size: 2em;
      font-weight: bold;
      padding: 5px 10px;
      border-radius: 5px;
      transition: background 0.2s;
    }

    .team:hover {
      background: rgba(255, 255, 255, 0.1);
    }

    .score {
      font-size: 3em;
      margin: 10px 0;
    }

    .fouls {
      font-size: 1.3em;
      margin-top: 5px;
    }

    .foul-warning {
      color: red;
      font-weight: bold;
    }

    .time {
      font-size: 2.5em;
      background: #111;
      padding: 15px 30px;
      border-radius: 10px;
      margin-top: 5px;
    }

    .controls {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    button {
      background: #00ff99;
      border: none;
      color: #000;
      font-size: 1.1em;
      font-weight: bold;
      padding: 10px 20px;
      border-radius: 8px;
      cursor: pointer;
      transition: 0.3s;
      margin: 5px;
    }

    button:hover {
      background: #00cc7a;
    }

    input, select {
      padding: 5px;
      border-radius: 5px;
      border: none;
      text-align: center;
      font-size: 1em;
    }

    .half-label {
      font-size: 1.2em;
      margin-bottom: 5px;
    }

    .countdown {
      background: #111;
      padding: 10px 20px;
      border-radius: 10px;
      margin-top: 10px;
    }

    .countdown-time {
      font-size: 1.8em;
    }
  </style>
</head>
<body>
  <h1>⚽ Kardeşler Ligi</h1>

  <div class="scoreboard">
    <div>
      <div class="team" id="homeTeam" contenteditable="true">Künefespor</div>
      <div class="score" id="homeScore">0</div>
      <button onclick="changeScore('home', 1)">+1</button>
      <button onclick="changeScore('home', -1)">-1</button>

      <div class="fouls">Fauller: <span id="homeFouls">0</span></div>
      <button onclick="changeFoul('home', 1)">+1</button>
      <button onclick="changeFoul('home', -1)">-1</button>
    </div>

    <div class="controls">
      <div class="half-label">Devre:
        <select id="halfSelect">
          <option value="1">1. Devre</option>
          <option value="2">2. Devre</option>
          <option value="UZ1">Uzatma 1</option>
          <option value="UZ2">Uzatma 2</option>
        </select>
      </div>

      <div class="time" id="gameTime">00:00</div>
      <div>
        <label>Süre (dk): </label>
        <input type="number" id="setMinutes" value="10" min="1" max="120">
      </div>
      <div>
        <button id="startBtn">▶ Başlat</button>
        <button id="stopBtn">⏸ Durdur</button>
        <button id="resetBtn">🔄 Süreyi Sıfırla</button>
      </div>
      <button id="newMatchBtn">🆕 Yeni Maç</button>

      <div class="countdown">
        <div>⏳ Geriye Sayım (dk): <input type="number" id="countdownSet" value="5" min="1" max="60"></div>
        <div class="countdown-time" id="countdownDisplay">05:00</div>
        <div>
          <button id="countdownStart">▶ Başlat</button>
          <button id="countdownStop">⏸ Durdur</button>
          <button id="countdownReset">🔄 Sıfırla</button>
        </div>
      </div>
    </div>

    <div>
      <div class="team" id="awayTeam" contenteditable="true">Aslanlargücü</div>
      <div class="score" id="awayScore">0</div>
      <button onclick="changeScore('away', 1)">+1</button>
      <button onclick="changeScore('away', -1)">-1</button>

      <div class="fouls">Fauller: <span id="awayFouls">0</span></div>
      <button onclick="changeFoul('away', 1)">+1</button>
      <button onclick="changeFoul('away', -1)">-1</button>
    </div>
  </div>

  <audio id="endSound" preload="auto">
    <source src="https://actions.google.com/sounds/v1/alarms/beep_short.ogg" type="audio/ogg">
  </audio>

  <audio id="foulSound" preload="auto">
    <source src="https://actions.google.com/sounds/v1/alarms/digital_watch_alarm_long.ogg" type="audio/ogg">
  </audio>

  <script>
    let homeScore = 0, awayScore = 0;
    let homeFouls = 0, awayFouls = 0;
    let gameSeconds = 0, timer = null, isRunning = false;
    let targetMinutes = 10;
    const FOUL_LIMIT = 5;

    let countdownSeconds = 0, countdownTimer = null, countdownRunning = false, countdownTarget = 5;

    const gameTimeEl = document.getElementById("gameTime");
    const homeScoreEl = document.getElementById("homeScore");
    const awayScoreEl = document.getElementById("awayScore");
    const homeFoulsEl = document.getElementById("homeFouls");
    const awayFoulsEl = document.getElementById("awayFouls");
    const endSound = document.getElementById("endSound");
    const foulSound = document.getElementById("foulSound");
    const setMinutesInput = document.getElementById("setMinutes");
    const countdownDisplay = document.getElementById("countdownDisplay");
    const countdownSetInput = document.getElementById("countdownSet");

    function formatTime(seconds) {
      let m = Math.floor(seconds / 60);
      let s = seconds % 60;
      return `${m < 10 ? "0" : ""}${m}:${s < 10 ? "0" : ""}${s}`;
    }

    function updateDisplay() {
      gameTimeEl.textContent = formatTime(gameSeconds);
      homeScoreEl.textContent = homeScore;
      awayScoreEl.textContent = awayScore;
      homeFoulsEl.textContent = homeFouls;
      awayFoulsEl.textContent = awayFouls;
      checkFoulLimit(homeFoulsEl, homeFouls);
      checkFoulLimit(awayFoulsEl, awayFouls);
    }

    function checkFoulLimit(el, fouls) {
      if (fouls >= FOUL_LIMIT) {
        el.classList.add("foul-warning");
        foulSound.currentTime = 0;
        foulSound.play().catch(()=>{});
      } else {
        el.classList.remove("foul-warning");
      }
    }

    function changeScore(team, amount) {
      if (team === "home") homeScore = Math.max(0, homeScore + amount);
      else awayScore = Math.max(0, awayScore + amount);
      updateDisplay();
    }

    function changeFoul(team, amount) {
      if (team === "home") homeFouls = Math.max(0, homeFouls + amount);
      else awayFouls = Math.max(0, awayFouls + amount);
      updateDisplay();
    }

    function startTimer() {
      if (isRunning) return;
      isRunning = true;
      targetMinutes = parseInt(setMinutesInput.value) || 10;
      timer = setInterval(() => {
        gameSeconds++;
        updateDisplay();
        if (gameSeconds >= targetMinutes * 60) {
          stopTimer();
          endSound.currentTime = 0;
          endSound.play().catch(()=>{});
        }
      }, 1000);
    }

    function stopTimer() {
      clearInterval(timer);
      isRunning = false;
    }

    function resetTimer() {
      stopTimer();
      gameSeconds = 0;
      homeFouls = 0;
      awayFouls = 0;
      updateDisplay();
    }

    function newMatch() {
      stopTimer();
      stopCountdown();
      homeScore = awayScore = 0;
      homeFouls = awayFouls = 0;
      gameSeconds = 0;
      countdownSeconds = 0;
      updateDisplay();
      updateCountdownDisplay();
    }

    function updateCountdownDisplay() {
      countdownDisplay.textContent = formatTime(countdownSeconds);
    }

    function startCountdown() {
      if (countdownRunning) return;
      countdownRunning = true;
      countdownTarget = parseInt(countdownSetInput.value) || 5;
      if (countdownSeconds === 0) countdownSeconds = countdownTarget * 60;

      countdownTimer = setInterval(() => {
        countdownSeconds--;
        updateCountdownDisplay();
        if (countdownSeconds <= 0) {
          stopCountdown();
          endSound.currentTime = 0;
          endSound.play().catch(()=>{});
          countdownSeconds = 0;
          updateCountdownDisplay();
        }
      }, 1000);
    }

    function stopCountdown() {
      clearInterval(countdownTimer);
      countdownRunning = false;
    }

    function resetCountdown() {
      stopCountdown();
      countdownSeconds = 0;
      updateCountdownDisplay();
    }

    document.getElementById("startBtn").addEventListener("click", startTimer);
    document.getElementById("stopBtn").addEventListener("click", stopTimer);
    document.getElementById("resetBtn").addEventListener("click", resetTimer);
    document.getElementById("newMatchBtn").addEventListener("click", newMatch);

    document.getElementById("countdownStart").addEventListener("click", startCountdown);
    document.getElementById("countdownStop").addEventListener("click", stopCountdown);
    document.getElementById("countdownReset").addEventListener("click", resetCountdown);

    updateDisplay();
    updateCountdownDisplay();
  </script>
</body>
</html>
