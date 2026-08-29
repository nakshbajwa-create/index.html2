index_html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Number Click Game</title>

<style>
* {
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    margin: 0;
    background: linear-gradient(135deg, #141e30, #243b55);
    color: white;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    width: 95%;
    max-width: 500px;
    text-align: center;
}

.card {
    background: rgba(255,255,255,0.1);
    backdrop-filter: blur(15px);
    padding: 30px;
    border-radius: 25px;
    box-shadow: 0 10px 40px rgba(0,0,0,0.4);
}

h1 {
    margin-top: 0;
}

input {
    width: 100%;
    padding: 15px;
    border: none;
    border-radius: 12px;
    font-size: 18px;
    text-align: center;
    margin: 10px 0;
}

button {
    border: none;
    border-radius: 14px;
    padding: 15px 25px;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
    margin: 8px;
}

.loginBtn {
    background: #00e676;
}

.clickBtn {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    background: #ff4081;
    color: white;
    font-size: 25px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.4);
}

.clickBtn:active {
    transform: scale(0.95);
}

.logoutBtn {
    background: #ff5252;
    color: white;
}

.score {
    font-size: 50px;
    font-weight: bold;
    margin: 20px;
}

.hidden {
    display: none;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
}

th, td {
    padding: 10px;
    border-bottom: 1px solid rgba(255,255,255,0.2);
}

th {
    color: #00e676;
}

.small {
    opacity: 0.7;
    font-size: 13px;
}
</style>
</head>

<body>

<div class="container">

    <!-- LOGIN -->
    <div id="loginScreen" class="card">
        <h1>🎮 Click Game</h1>

        <p>Enter any 2-digit number</p>

        <input
            id="numberInput"
            type="number"
            min="10"
            max="99"
            placeholder="10 - 99"
        >

        <button class="loginBtn" onclick="login()">
            Login
        </button>

        <p class="small">
            Your score is saved separately for your number.
        </p>
    </div>


    <!-- GAME -->
    <div id="gameScreen" class="card hidden">

        <h1>🔥 Click Game</h1>

        <p>Player Number: <b id="playerNumber"></b></p>

        <div class="score" id="score">0</div>

        <button class="clickBtn" onclick="addPoint()">
            CLICK!
        </button>

        <br>

        <button class="logoutBtn" onclick="logout()">
            Logout
        </button>

        <h2>🏆 Scoreboard</h2>

        <table>
            <thead>
                <tr>
                    <th>Number</th>
                    <th>Score</th>
                </tr>
            </thead>

            <tbody id="scoreboard"></tbody>
        </table>

    </div>

</div>


<script>

let currentNumber = null;
let score = 0;


// LOGIN
function login() {

    let number = document.getElementById("numberInput").value;

    number = Number(number);

    if (!Number.isInteger(number) || number < 10 || number > 99) {
        alert("Please enter a 2-digit number (10-99).");
        return;
    }

    currentNumber = number;

    // Load old score
    score = Number(localStorage.getItem("player_" + number)) || 0;

    document.getElementById("loginScreen").classList.add("hidden");
    document.getElementById("gameScreen").classList.remove("hidden");

    document.getElementById("playerNumber").textContent = number;

    updateScore();
    updateScoreboard();
}


// ADD POINT
function addPoint() {

    score++;

    // Save score for this number
    localStorage.setItem("player_" + currentNumber, score);

    updateScore();
    updateScoreboard();
}


// UPDATE SCORE
function updateScore() {

    document.getElementById("score").textContent = score;
}


// SCOREBOARD
function updateScoreboard() {

    let scoreboard = document.getElementById("scoreboard");

    scoreboard.innerHTML = "";

    let players = [];

    for (let i = 10; i <= 99; i++) {

        let savedScore = localStorage.getItem("player_" + i);

        if (savedScore !== null) {

            players.push({
                number: i,
                score: Number(savedScore)
            });

        }
    }

    // Highest score first
    players.sort((a, b) => b.score - a.score);

    players.forEach(player => {

        let row = document.createElement("tr");

        row.innerHTML = `
            <td>${player.number}</td>
            <td>${player.score}</td>
        `;

        scoreboard.appendChild(row);
    });
}


// LOGOUT
function logout() {

    currentNumber = null;
    score = 0;

    document.getElementById("gameScreen").classList.add("hidden");
    document.getElementById("loginScreen").classList.remove("hidden");

    document.getElementById("numberInput").value = "";
}

</script>

</body>
</html>
