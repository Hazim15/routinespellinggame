<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Routine Quest - Spelling Game</title>
    <style>
        :root {
            --primary-blue: #1e3c72;
            --secondary-blue: #2a5298;
            --accent-gold: #f1c40f;
            --danger-red: #e74c3c;
            --success-green: #2ecc71;
            --bg-color: #0f2027;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(to right, #203a43, #0f2027);
            color: white;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .game-container {
            width: 100%;
            max-width: 800px;
            height: 600px;
            background: rgba(0, 0, 0, 0.85);
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            position: relative;
            border: 3px solid var(--accent-gold);
        }

        .screen {
            padding: 30px;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: url('images/Game background.png') no-repeat center center/cover;
        }

        h1 {
            color: var(--accent-gold);
            margin-bottom: 20px;
            font-size: 3rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
        }

        p {
            font-size: 1.3rem;
            margin-bottom: 25px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.8);
        }

        input {
            padding: 15px;
            font-size: 1.2rem;
            border-radius: 6px;
            border: 2px solid var(--accent-gold);
            width: 60%;
            max-width: 350px;
            margin-bottom: 25px;
            text-align: center;
            background: rgba(0, 0, 0, 0.7);
            color: #fff;
        }

        .menu-btn {
            background-color: var(--accent-gold);
            color: #333;
            padding: 15px 30px;
            font-size: 1.3rem;
            font-weight: bold;
            border-radius: 8px;
            border: none;
            cursor: pointer;
            margin: 10px;
            min-width: 220px;
            transition: all 0.2s ease;
        }

        .menu-btn:hover {
            background-color: #d4ac0d;
            transform: scale(1.05);
        }

        .game-header {
            display: flex;
            justify-content: space-between;
            padding: 10px 15px;
            background-color: rgba(0,0,0,0.6);
            font-weight: bold;
            border-bottom: 2px solid var(--accent-gold);
        }

        .hud-item {
            background: rgba(0,0,0,0.4);
            padding: 4px 10px;
            border-radius: 4px;
            display: flex;
            align-items: center;
            font-size: 1.1rem;
        }

        .game-stage-area {
            flex: 1;
            position: relative;
            background: url('images/Game background.png') no-repeat center center/cover;
            overflow: hidden;
        }

        #ship {
            width: 180px;
            height: 130px;
            position: absolute;
            left: 80px;
            top: 200px;
            transition: top 0.08s ease;
            z-index: 5;
        }

        #ship img {
            width: 180px;
            height: 130px;
            object-fit: contain;
        }

        .letter-obj {
            width: 65px;
            height: 65px;
            background-color: var(--accent-gold);
            color: #000;
            font-weight: bold;
            font-size: 1.8rem;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            position: absolute;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
            animation: appear 0.3s ease-out;
            z-index: 4;
        }

        .octo-obj {
            width: 65px;
            height: 65px;
            position: absolute;
            animation: appear 0.3s ease-out;
            z-index: 4;
        }

        .octo-obj img {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        @keyframes appear {
            from { opacity: 0; transform: scale(0.5); }
            to { opacity: 1; transform: scale(1); }
        }

        .word-slots {
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: center;
            justify-content: center;
            margin-top: 5px;
            background: rgba(0,0,0,0.7);
            padding: 12px;
            border-radius: 6px;
            min-height: 100px;
        }

        .letters-row {
            display: flex;
            gap: 12px;
            justify-content: center;
        }

        .slot {
            width: 45px;
            height: 50px;
            border-bottom: 3px solid var(--accent-gold);
            font-size: 2.2rem;
            font-weight: bold;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--success-green);
            transition: all 0.3s ease;
        }

        .game-controls-overlay {
            position: absolute;
            bottom: 15px;
            left: 20px;
            display: flex;
            gap: 15px;
            z-index: 5;
        }

        .control-btn {
            background: rgba(0,0,0,0.7);
            color: white;
            font-size: 2.2rem;
            width: 70px;
            height: 70px;
            border-radius: 50%;
            border: 2px solid var(--accent-gold);
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            font-weight: bold;
        }

        .control-btn:active {
            background: rgba(255,255,255,0.3);
        }

        #leaderboard-list {
            list-style: none;
            padding: 0;
            width: 80%;
            max-width: 400px;
            margin: 0 auto 20px;
        }

        #leaderboard-list li {
            background: rgba(0,0,0,0.6);
            margin: 5px 0;
            padding: 10px;
            border-radius: 4px;
            display: flex;
            justify-content: space-between;
            border-left: 4px solid var(--accent-gold);
        }

        .stage-image-container {
            position: absolute;
            top: 5px;
            width: 100%;
            text-align: center;
            font-size: 1.1rem;
            font-weight: bold;
            color: var(--accent-gold);
            z-index: 2;
        }
        
        .stage-img-hud {
            width: 140px;
            height: auto;
            vertical-align: middle;
        }

        .routine-display-img {
            width: 120px;
            height: auto;
            border-radius: 8px;
            border: 3px solid var(--accent-gold);
            padding: 3px;
            background: white;
            margin-top: 3px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.5);
        }
    </style>
</head>
<body>
    <audio id="bg-music" src="audio/pirate.mp3" loop></audio>

    <div class="game-container">
        <div id="start-screen" class="screen">
            <h1>THE ROUTINE QUEST</h1>
            <p>Welcome to the Daily Routines Spelling Game!</p>
            <input type="text" id="player-name" placeholder="Enter your name to start">
            <br>
            <button class="menu-btn" onclick="startGame()">START GAME</button>
            <br>
            <button class="menu-btn" onclick="showLeaderboard()">LEADERBOARD</button>
        </div>

        <div id="leaderboard-screen" class="screen" style="display: none;">
            <h1>LEADERBOARD</h1>
            <p id="game-over-msg" style="color: var(--accent-gold); font-weight: bold; font-size: 1.4rem;"></p>
            <ul id="leaderboard-list"></ul>
            <button onclick="goHome()">BACK TO HOME</button>
        </div>

        <div id="game-screen" style="display: none; height: 100%; flex-direction: column;">
            <div class="game-header">
                <button class="hud-item" onclick="toggleMusic()" id="music-indicator">🔊 Music: On</button>
                <div class="hud-item">Round: <span id="round-count">1</span>/6</div>
                <div class="hud-item">Score: <span id="score-val">0000</span></div>
                <div class="hud-item">HP: <span id="hp-val" style="color:var(--success-green);"><img src="images/5 heart.png" id="hp-img" style="width: 140px; height: 35px; vertical-align: middle;"></span></div>
                <div class="hud-item">Time: <span id="time-val" style="color:var(--accent-gold);">60</span>s</div>
            </div>

            <div class="game-stage-area">
                <div class="stage-image-container">
                    Routine: <img id="stage-mini-img" class="stage-img-hud" src="images/wash face picture.png" alt="Routine">
                </div>
                
                <div id="ship"><img src="images/Player avatar.png" alt="Ship"></div>
                <div id="letters-container"></div>

                <div class="game-controls-overlay">
                    <div class="control-btn" onclick="moveShip('up')">▲</div>
                    <div class="control-btn" onclick="moveShip('down')">▼</div>
                </div>
            </div>

            <div class="word-slots" id="slots-container">
                <div class="letters-row" id="letters-row-container"></div>
                <img id="round-routine-img" class="routine-display-img" src="" alt="Routine task" style="display: none;">
            </div>
        </div>

        <div id="game-over-screen" class="screen" style="display: none;">
            <h1>GAME OVER</h1>
            <p>Final Score: <span id="final-score">0</span></p>
            <p id="game-message"></p>
            <button onclick="goHome()">PLAY AGAIN</button>
        </div>
    </div>

    <script>
        let playerName = "";
        let currentRound = 1;
        let score = 0;
        let hp = 5;
        let timeRemaining = 60;
        let timerInterval;
        let gameLoopInterval;
        let spawnLetterInterval;
        let wordToSpell = "";
        let collectedLetters = [];
        let spawnedLetters = [];
        let isMusicPlaying = false;
        let leaderboard = [{ name: "Hazim", score: 350 }, { name: "Ali", score: 200 }];

        const stages = [
            { word: "WASH FACE", category: "Morning Routine", image: "images/wash face picture.png", blank: "images/wash face blank box.png" },
            { word: "PLAY FOOTBALL", category: "Afternoon Routine", image: "images/play football picture.png", blank: "images/play football blank box.png" },
            { word: "HAVE A SHOWER", category: "Bathroom Routine", image: "images/have a shower picture.png", blank: "images/have a shower blank box.png" },
            { word: "SING", category: "Routine", image: "images/Sing picture.png", blank: "images/sing blank box.png" },
            { word: "SWIM", category: "Routine", image: "images/Swim picture.png", blank: "images/swim blank box.png" },
            { word: "BRUSH TEETH", category: "Morning Routine", image: "images/brush teeth picture.png", blank: "images/brush teeth blank box.png" }
        ];

        // Integrate keyboard controls
        document.addEventListener('keydown', function(event) {
            if (event.key === 'w' || event.key === 'W') {
                moveShip('up');
            } else if (event.key === 's' || event.key === 'S') {
                moveShip('down');
            }
        });

        function showScreen(screenId) {
            ['start-screen', 'leaderboard-screen', 'game-screen', 'game-over-screen'].forEach(s => {
                let el = document.getElementById(s);
                if (el) el.style.display = 'none';
            });
            let el = document.getElementById(screenId);
            if (el) el.style.display = 'flex';
        }

        function toggleMusic() {
            let bgMusic = document.getElementById('bg-music');
            let indicator = document.getElementById('music-indicator');
            if (isMusicPlaying) {
                bgMusic.pause();
                indicator.innerText = "🔇 Music: Off";
            } else {
                bgMusic.play().catch(e => console.log("Audio play blocked."));
                indicator.innerText = "🔊 Music: On";
            }
            isMusicPlaying = !isMusicPlaying;
        }

        function startGame() {
            let nameInput = document.getElementById('player-name').value;
            if (!nameInput.trim()) {
                alert("Please enter a name first.");
                return;
            }
            playerName = nameInput;
            currentRound = 1;
            score = 0;
            hp = 5;
            
            showScreen('game-screen');
            startRound();
            
            // Try to start the music if not yet playing
            if (!isMusicPlaying) {
                toggleMusic();
            }
        }

        function showLeaderboard() {
            showScreen('leaderboard-screen');
            let list = document.getElementById('leaderboard-list');
            list.innerHTML = "";
            leaderboard.sort((a,b) => b.score - a.score);
            leaderboard.forEach(item => {
                let li = document.createElement('li');
                li.innerHTML = `<span>${item.name}</span><span>${item.score} pts</span>`;
                list.appendChild(li);
            });
            document.getElementById('game-over-msg').innerText = "";
        }

        function goHome() {
            showScreen('start-screen');
        }

        function startRound() {
            if (currentRound > 6) {
                endGame("Well done completing the quest!");
                return;
            }

            clearInterval(timerInterval);
            clearInterval(gameLoopInterval);
            clearInterval(spawnLetterInterval);
            document.querySelectorAll('.letter-obj').forEach(e => e.remove());
            document.querySelectorAll('.octo-obj').forEach(e => e.remove());
            document.getElementById('round-routine-img').style.display = 'none';

            timeRemaining = 60;
            document.getElementById('round-count').innerText = currentRound;
            document.getElementById('score-val').innerText = score.toString().padStart(4, '0');
            document.getElementById('time-val').innerText = timeRemaining;

            wordToSpell = stages[currentRound - 1].word.toUpperCase();
            collectedLetters = [];
            spawnedLetters = [];
            renderSlots();

            document.getElementById('stage-mini-img').src = stages[currentRound - 1].image;
            document.getElementById('hp-img').src = `images/${hp} heart.png`;
            document.querySelector('#ship img').src = 'images/Player avatar.png';

            // Each round is 60 seconds
            timerInterval = setInterval(() => {
                timeRemaining--;
                document.getElementById('time-val').innerText = timeRemaining;
                if (timeRemaining <= 0) {
                    hp--;
                    updateHpDisplay();
                    alert("Time's up for this round!");
                    if (hp <= 0) {
                        endGame("You ran out of lives!");
                    } else {
                        currentRound++;
                        startRound();
                    }
                }
            }, 1000);

            // Ship positioning to maximize space at the bottom (moved up)
            document.getElementById('ship').style.top = "160px";

            spawnLetterInterval = setInterval(spawnOrHazard, 4000);
            spawnOrHazard();

            gameLoopInterval = setInterval(updateGameLoop, 20);
        }

        function spawnOrHazard() {
            if (spawnedLetters.length >= 3) return;
            // Introduce the octo hazard on stage 3 through 6
            if (currentRound >= 3 && Math.random() < 0.3) {
                spawnOctopus();
            } else {
                spawnLetter();
            }
        }

        function spawnLetter() {
            const container = document.querySelector('.game-stage-area');
            const containerHeight = container.clientHeight;
            const containerWidth = container.clientWidth;
            const letterObj = document.createElement('div');
            letterObj.className = 'letter-obj';

            let charToUse;
            if (Math.random() < 0.6) {
                const uncollected = wordToSpell.split('').filter(c => c !== ' ' && !collectedLetters.includes(c));
                if (uncollected.length > 0) {
                    charToUse = uncollected[Math.floor(Math.random() * uncollected.length)];
                } else {
                    charToUse = String.fromCharCode(65 + Math.floor(Math.random() * 26));
                }
            } else {
                charToUse = String.fromCharCode(65 + Math.floor(Math.random() * 26));
            }

            letterObj.innerText = charToUse;

            // Restrict X spawn to the right side of the screen
            let minX = 500;
            let maxX = containerWidth - 80;
            let minY = 160;
            let maxY = containerHeight - 200;

            let posX = Math.floor(Math.random() * (maxX - minX)) + minX;
            let posY = Math.floor(Math.random() * (maxY - minY)) + minY;

            letterObj.style.left = posX + "px";
            letterObj.style.top = posY + "px";

            container.appendChild(letterObj);
            spawnedLetters.push({
                element: letterObj,
                x: posX,
                y: posY,
                char: charToUse,
                type: 'letter'
            });
        }

        function spawnOctopus() {
            const container = document.querySelector('.game-stage-area');
            const containerHeight = container.clientHeight;
            const containerWidth = container.clientWidth;
            const octoObj = document.createElement('div');
            octoObj.className = 'octo-obj';
            
            const img = document.createElement('img');
            img.src = 'images/octo.png';
            octoObj.appendChild(img);

            let minX = 500;
            let maxX = containerWidth - 100;
            let minY = 160;
            let maxY = containerHeight - 220;

            let posX = Math.floor(Math.random() * (maxX - minX)) + minX;
            let posY = Math.floor(Math.random() * (maxY - minY)) + minY;

            octoObj.style.left = posX + "px";
            octoObj.style.top = posY + "px";

            container.appendChild(octoObj);
            spawnedLetters.push({
                element: octoObj,
                x: posX,
                y: posY,
                type: 'hazard'
            });
        }

        function updateGameLoop() {
            for (let i = spawnedLetters.length - 1; i >= 0; i--) {
                let item = spawnedLetters[i];
                item.x -= 3;
                item.element.style.left = item.x + "px";

                if (item.x < -75) {
                    item.element.remove();
                    spawnedLetters.splice(i, 1);
                    continue;
                }

                let shipElem = document.getElementById('ship');
                let shipRect = shipElem.getBoundingClientRect();
                let itemRect = item.element.getBoundingClientRect();

                if (shipRect.left < itemRect.right &&
                    shipRect.right > itemRect.left &&
                    shipRect.top < itemRect.bottom &&
                    shipRect.bottom > itemRect.top) {

                    if (item.type === 'hazard') {
                        hp--;
                        updateHpDisplay();
                        item.element.remove();
                        spawnedLetters.splice(i, 1);
                        if (hp <= 0) {
                            endGame("Out of HP!");
                        }
                    } else {
                        handleLetterCatch(item);
                        item.element.remove();
                        spawnedLetters.splice(i, 1);
                    }
                }
            }
        }

        function renderSlots() {
            const container = document.getElementById('slots-container');
            
            Array.from(container.children).forEach(child => {
                if (child.id !== 'round-routine-img') child.remove();
            });

            let lettersRow = document.createElement('div');
            lettersRow.className = 'letters-row';
            
            for (let char of wordToSpell) {
                const slot = document.createElement('div');
                slot.className = 'slot';
                if (char === " ") {
                    slot.style.border = "none";
                } else {
                    slot.innerText = collectedLetters.includes(char) ? char : "_";
                }
                lettersRow.appendChild(slot);
            }
            container.insertBefore(lettersRow, document.getElementById('round-routine-img'));
        }

        function handleLetterCatch(letter) {
            if (wordToSpell.includes(letter.char)) {
                if (!collectedLetters.includes(letter.char)) {
                    collectedLetters.push(letter.char);
                    score += 20;
                    document.getElementById('score-val').innerText = score.toString().padStart(4, '0');
                    renderSlots();

                    let uniqueTarget = new Set(wordToSpell.replace(/\s/g, ""));
                    if (collectedLetters.length === uniqueTarget.size) {
                        clearInterval(timerInterval);
                        clearInterval(gameLoopInterval);
                        clearInterval(spawnLetterInterval);

                        const routineImg = document.getElementById('round-routine-img');
                        routineImg.src = stages[currentRound - 1].blank;
                        routineImg.style.display = 'block';

                        alert("Round Complete! You spelled the word.");
                        currentRound++;
                        setTimeout(startRound, 2000);
                    }
                }
            } else {
                hp--;
                updateHpDisplay();
                if (hp <= 0) {
                    endGame("Out of HP!");
                }
            }
        }

        function updateHpDisplay() {
            document.getElementById('hp-img').src = `images/${hp} heart.png`;
        }

        function moveShip(direction) {
            let ship = document.getElementById('ship');
            let currentTop = parseInt(ship.style.top) || 180;

            // Give more space at the bottom, restricting boundaries
            if (direction === 'up' && currentTop > 80) {
                ship.style.top = (currentTop - 50) + "px";
            } else if (direction === 'down' && currentTop < 450) { 
                ship.style.top = (currentTop + 50) + "px";
            }
        }

        function endGame(msg) {
            clearInterval(timerInterval);
            clearInterval(gameLoopInterval);
            clearInterval(spawnLetterInterval);

            leaderboard.push({ name: playerName, score: score });

            showScreen('leaderboard-screen');
            document.getElementById('game-over-msg').innerText = `${msg} Final Score: ${score}`;

            let list = document.getElementById('leaderboard-list');
            list.innerHTML = "";
            leaderboard.sort((a,b) => b.score - a.score);
            leaderboard.forEach(item => {
                let li = document.createElement('li');
                li.innerHTML = `<span>${item.name}</span><span>${item.score} pts</span>`;
                list.appendChild(li);
            });
        }
    </script>
</body>
</html>
