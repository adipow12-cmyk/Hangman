<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple Hangman Game</title>

  <style>
    /* Basic page styling */
    body {
      font-family: Arial, sans-serif;
      background-color: #1e293b;
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }

    /* Main game box */
    .container {
      background-color: #0f172a;
      border: 2px solid #38bdf8;
      border-radius: 15px;
      padding: 25px;
      width: 90%;
      max-width: 750px;
      text-align: center;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
    }

    h1 {
      color: #38bdf8;
      margin-bottom: 5px;
      letter-spacing: 2px;
    }

    .subtitle {
      color: #94a3b8;
      font-size: 14px;
      margin-bottom: 20px;
    }

    /* Layout for Hangman drawing and Game area */
    .game-box {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      align-items: center;
      gap: 30px;
    }

    /* Gallows drawing box */
    .drawing-box {
      background-color: #1e293b;
      border: 1px solid #475569;
      border-radius: 10px;
      padding: 15px;
      width: 220px;
    }

    .gallows {
      stroke: #cbd5e1;
      stroke-width: 5;
      stroke-linecap: round;
    }

    .rope {
      stroke: #f59e0b;
      stroke-width: 4;
    }

    /* Body parts are hidden by default */
    .body-part {
      stroke: white;
      stroke-width: 4;
      fill: none;
      display: none;
    }

    /* Play area */
    .play-area {
      flex: 1;
      min-width: 280px;
    }

    #status {
      font-size: 18px;
      font-weight: bold;
      margin-bottom: 10px;
      color: #e2e8f0;
    }

    #hint-text {
      color: #fcd34d;
      font-size: 14px;
      margin-bottom: 15px;
      min-height: 20px;
    }

    /* Word blanks */
    #word-display {
      font-size: 32px;
      font-weight: bold;
      letter-spacing: 10px;
      margin: 20px 0;
      color: #38bdf8;
    }

    /* Keyboard buttons */
    #keyboard {
      margin-top: 15px;
    }

    .key-btn {
      background-color: #334155;
      color: white;
      border: none;
      border-radius: 6px;
      width: 38px;
      height: 38px;
      margin: 4px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }

    .key-btn:hover {
      background-color: #38bdf8;
      color: #0f172a;
    }

    .key-btn:disabled {
      cursor: not-allowed;
      opacity: 0.6;
    }

    /* Green for correct, Red for wrong */
    .correct {
      background-color: #22c55e !important;
      color: white !important;
    }

    .wrong {
      background-color: #ef4444 !important;
      color: white !important;
    }

    /* Action buttons */
    .action-btn {
      margin-top: 20px;
      padding: 10px 18px;
      font-size: 14px;
      font-weight: bold;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin-right: 8px;
    }

    .btn-hint {
      background-color: #f59e0b;
      color: #0f172a;
    }

    .btn-reset {
      background-color: #38bdf8;
      color: #0f172a;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>HANGMAN</h1>
    <p class="subtitle">Guess the secret word before you run out of 6 chances!</p>

    <div class="game-box">
      <!-- Left Side: SVG Hangman Drawing -->
      <div class="drawing-box">
        <p>Chances Left: <b id="chances">6</b></p>
        <svg width="180" height="210" viewBox="0 0 200 230">
          <!-- Stand -->
          <line class="gallows" x1="20" y1="210" x2="120" y2="210" />
          <line class="gallows" x1="50" y1="210" x2="50" y2="20" />
          <line class="gallows" x1="50" y1="20" x2="140" y2="20" />
          <line class="rope" x1="140" y1="20" x2="140" y2="50" />

          <!-- 6 Body Parts (shown one by one on wrong guess) -->
          <circle id="part1" class="body-part" cx="140" cy="70" r="20" />          <!-- Head -->
          <line id="part2" class="body-part" x1="140" y1="90" x2="140" y2="145" /> <!-- Body -->
          <line id="part3" class="body-part" x1="140" y1="105" x2="110" y2="130" /><!-- Left Arm -->
          <line id="part4" class="body-part" x1="140" y1="105" x2="170" y2="130" /><!-- Right Arm -->
          <line id="part5" class="body-part" x1="140" y1="145" x2="115" y2="190" /><!-- Left Leg -->
          <line id="part6" class="body-part" x1="140" y1="145" x2="165" y2="190" /><!-- Right Leg -->
        </svg>
      </div>

      <!-- Right Side: Word, Keyboard & Buttons -->
      <div class="play-area">
        <div id="status">Pick a letter to start!</div>
        <div id="hint-text"></div>

        <!-- Blanks for the secret word -->
        <div id="word-display">_ _ _ _ _</div>

        <!-- A-Z Buttons will be placed here -->
        <div id="keyboard"></div>

        <!-- Hint and New Game buttons -->
        <div>
          <button class="action-btn btn-hint" onclick="showHint()">Show Hint</button>
          <button class="action-btn btn-reset" onclick="startGame()">New Word</button>
        </div>
      </div>
    </div>
  </div>

  <!-- Minimal JavaScript to make the game playable -->
  <script>
    // List of words and hints
    var words = [
      { word: "JAVASCRIPT", hint: "Language used to make web pages interactive" },
      { word: "ALGORITHM", hint: "Step-by-step procedure to solve a problem" },
      { word: "BENGALURU", hint: "IT hub city of India" },
      { word: "ELEPHANT", hint: "Largest land animal" },
      { word: "BIRYANI", hint: "Popular spiced rice dish" },
      { word: "SAMOSA", hint: "Crispy triangular snack" },
      { word: "PENGUIN", hint: "A bird that cannot fly but swims well" }
    ];

    var secretWord = "";
    var currentHint = "";
    var guessedLetters = [];
    var wrongCount = 0;

    // Function to start or reset the game
    function startGame() {
      // Pick a random word
      var randomIndex = Math.floor(Math.random() * words.length);
      secretWord = words[randomIndex].word;
      currentHint = words[randomIndex].hint;

      // Reset variables
      guessedLetters = [];
      wrongCount = 0;

      // Reset UI text
      document.getElementById("chances").innerHTML = 6;
      document.getElementById("status").innerHTML = "Pick a letter to start!";
      document.getElementById("status").style.color = "#e2e8f0";
      document.getElementById("hint-text").innerHTML = "";

      // Hide all 6 body parts
      for (var i = 1; i <= 6; i++) {
        document.getElementById("part" + i).style.display = "none";
      }

      displayWord();
      createKeyboard();
    }

    // Show blanks and guessed letters
    function displayWord() {
      var output = "";
      for (var i = 0; i < secretWord.length; i++) {
        var letter = secretWord[i];
        if (guessedLetters.indexOf(letter) !== -1) {
          output += letter + " ";
        } else {
          output += "_ ";
        }
      }
      document.getElementById("word-display").innerHTML = output;
    }

    // Create A to Z buttons
    function createKeyboard() {
      var keyboard = document.getElementById("keyboard");
      keyboard.innerHTML = "";
      var alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";

      for (var i = 0; i < alphabet.length; i++) {
        var ch = alphabet[i];
        var btn = document.createElement("button");
        btn.innerHTML = ch;
        btn.className = "key-btn";
        btn.onclick = function () {
          checkGuess(this, this.innerHTML);
        };
        keyboard.appendChild(btn);
      }
    }

    // Check if the clicked letter is right or wrong
    function checkGuess(button, letter) {
      button.disabled = true; // Disable clicked button

      if (secretWord.indexOf(letter) !== -1) {
        // Correct guess
        button.className = "key-btn correct";
        guessedLetters.push(letter);
        displayWord();
        checkWin();
      } else {
        // Wrong guess
        button.className = "key-btn wrong";
        wrongCount++;
        document.getElementById("chances").innerHTML = 6 - wrongCount;

        // Show next body part
        document.getElementById("part" + wrongCount).style.display = "block";

        if (wrongCount === 6) {
          document.getElementById("status").innerHTML = "Game Over! Word was: " + secretWord;
          document.getElementById("status").style.color = "#ef4444";
          disableAllButtons();
        }
      }
    }

    // Check if all letters are guessed
    function checkWin() {
      var wordText = document.getElementById("word-display").innerHTML;
      if (wordText.indexOf("_") === -1) {
        document.getElementById("status").innerHTML = "Congratulations! You Won!";
        document.getElementById("status").style.color = "#22c55e";
        disableAllButtons();
      }
    }

    // Disable keyboard when game ends
    function disableAllButtons() {
      var buttons = document.getElementsByClassName("key-btn");
      for (var i = 0; i < buttons.length; i++) {
        buttons[i].disabled = true;
      }
    }

    // Show hint when button is clicked
    function showHint() {
      document.getElementById("hint-text").innerHTML = "Hint: " + currentHint;
    }

    // Start the game when page loads
    startGame();
  </script>

</body>
</html>
