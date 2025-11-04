<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Just For Fun - Games</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            background: #232946;
            color: #fffffe;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            min-height: 100vh;
        }
        .container {
            max-width: 600px;
            margin: 24px auto;
            background: #393d4a;
            border-radius: 12px;
            box-shadow: 0 0 16px #0008;
            padding: 30px 22px;
            text-align: center;
        }
        h1 {
            margin-top: 0;
            color: #f4d35e;
            text-shadow: 1px 2px #2228;
        }
        .site-url {
            margin-bottom: 12px;
            color: #eebbc3;
            font-size: 1.05em;
        }
        .game-section {
            margin: 40px 0;
            background: #232946;
            padding: 24px 14px 14px;
            border-radius: 10px;
        }
        .nav-btn {
            margin: 6px;
            padding: 6px 16px;
            font-size: 1em;
            border-radius: 6px;
            border: none;
            background: #eebbc3;
            cursor: pointer;
            color: #232946;
            font-weight: bold;
            transition: background 0.2s, color 0.2s;
        }
        .nav-btn.active {
            background: #f4d35e;
            color: #232946;
        }
        /* Tic Tac Toe styles */
        .board {display:grid;grid-template-columns:repeat(3,80px);grid-template-rows:repeat(3,80px);gap:8px;justify-content:center;margin:0 auto 20px auto;}
        .cell {width:80px;height:80px;background:#eebbc3;color:#232946;font-size:2.5rem;display:flex;align-items:center;justify-content:center;cursor:pointer;border-radius:5px;user-select:none;transition:background 0.2s;}
        .cell:hover {background: #f4d35e;}
        .status {min-height: 1.2em; color: #f4d35e; font-weight: bold; margin-bottom: 10px;}
        .restart-btn { background: #f4d35e; color: #232946; border: none; padding: 10px 24px; font-size: 1em; border-radius: 6px; cursor:pointer;}
        .restart-btn:hover { background: #eebbc3; color: #393d4a;}
        /* RPS styles */
        .rps-controls {margin: 16px 0;}
        .rps-btn { margin: 0 8px; font-size: 1.2em; padding: 8px 20px; border-radius: 6px; border: none; background: #eebbc3; color: #232946; cursor: pointer;}
        .rps-btn:hover { background: #f4d35e; }
        .rps-result { margin: 12px 0 0; font-weight: bold; color: #f4d35e; min-height: 28px;}
        /* Memory styles */
        .memory-board { display: grid; grid-template-columns: repeat(4, 60px); gap: 10px; justify-content: center; margin: 16px auto; }
        .memory-card { width: 60px; height: 60px; background: #eebbc3; color: #232946; border-radius: 6px; display: flex; align-items: center; justify-content: center; font-size: 2rem; cursor: pointer; user-select:none;}
        .memory-card.flipped, .memory-card.matched {background: #f4d35e;}
        .memory-status { min-height: 28px; font-weight: bold; margin-bottom: 10px; color: #f4d35e;}
        @media (max-width: 650px){
            .container {max-width:98vw;}
            .board, .memory-board{transform: scale(0.9);}
        }
        footer {margin:30px 0 0; color: #eebbc3;}
    </style>
</head>
<body>
<div class="container">
    <h1>Just For Fun</h1>
    <div class="site-url">
        Play online at:<br>
        <a href="https://ayan419.github.io/your-repo-name/" target="_blank">https://ayan419.github.io/your-repo-name/</a>
    </div>
    <p>Enjoy a variety of games - works fully offline!</p>
    <div>
        <button class="nav-btn active" id="show-ttt">Tic-Tac-Toe</button>
        <button class="nav-btn" id="show-rps">Rock Paper Scissors</button>
        <button class="nav-btn" id="show-memory">Memory</button>
    </div>
    <!-- Tic Tac Toe -->
    <div class="game-section" id="tic-tac-toe-section">
        <h2>Tic-Tac-Toe</h2>
        <div class="status" id="tic-tac-toe-status">Player X's turn</div>
        <div class="board" id="tic-tac-toe-board"></div>
        <button class="restart-btn" onclick="ticTacToe.restart()">Restart</button>
    </div>
    <!-- Rock Paper Scissors -->
    <div class="game-section" id="rps-section" style="display:none;">
        <h2>Rock Paper Scissors</h2>
        <div>Choose your move:</div>
        <div class="rps-controls">
            <button class="rps-btn" onclick="rps.play('rock')">🪨 Rock</button>
            <button class="rps-btn" onclick="rps.play('paper')">📄 Paper</button>
            <button class="rps-btn" onclick="rps.play('scissors')">✂️ Scissors</button>
        </div>
        <div id="rps-user-move"></div>
        <div id="rps-comp-move"></div>
        <div class="rps-result" id="rps-result"></div>
        <button class="restart-btn" onclick="rps.reset()">Reset Score</button>
        <div style="margin-top:14px;">
            Score: <span id="rps-score">0</span>
        </div>
    </div>
    <!-- Memory Game -->
    <div class="game-section" id="memory-section" style="display:none;">
        <h2>Memory Game</h2>
        <div class="memory-status" id="memory-status">Match all pairs!</div>
        <div class="memory-board" id="memory-board"></div>
        <button class="restart-btn" onclick="memoryGame.restart()">Restart</button>
        <div style="margin-top:14px;">
            Moves: <span id="memory-moves">0</span>
        </div>
    </div>
</div>
<footer>
    &copy; 2025 Just For Fun · Made by ayandip sana
</footer>
<script>
/* --- Game Navigation Logic --- */
const sections = {
    'show-ttt': 'tic-tac-toe-section',
    'show-rps': 'rps-section',
    'show-memory': 'memory-section'
};
Object.keys(sections).forEach(btnId => {
    document.getElementById(btnId).onclick = function(){
        Object.keys(sections).forEach(hideBtnId=>{
            document.getElementById(sections[hideBtnId]).style.display='none';
            document.getElementById(hideBtnId).classList.remove('active');
        });
        document.getElementById(sections[btnId]).style.display = 'block';
        this.classList.add('active');
    };
});
/* --- Tic Tac Toe --- */
const ticTacToe = {
    board: Array(9).fill(''),
    currentPlayer: 'X',
    gameActive: true,
    boardDiv: null,
    statusDiv: null,
    winCombos: [
        [0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]
    ],
    init: function() {
        this.boardDiv = document.getElementById('tic-tac-toe-board');
        this.statusDiv = document.getElementById('tic-tac-toe-status');
        this.drawBoard();
        this.showStatus("Player " + this.currentPlayer + "'s turn");
    },
    drawBoard: function() {
        this.boardDiv.innerHTML = '';
        this.board.forEach((cell,idx)=>{
            const cellDiv = document.createElement('div');
            cellDiv.className='cell';
            cellDiv.dataset.index=idx;
            cellDiv.textContent=cell;
            cellDiv.addEventListener('click',()=>this.handleMove(idx));
            this.boardDiv.appendChild(cellDiv);
        });
    },
    handleMove: function(idx){
        if(!this.gameActive || this.board[idx])return;
        this.board[idx]=this.currentPlayer;
        this.drawBoard();
        if(this.checkWin(this.currentPlayer)){
            this.showStatus('🎉 Player '+this.currentPlayer+' wins!');
            this.gameActive=false;
            return;
        }
        if(this.board.every(c=>c)){
            this.showStatus("😲 It's a draw!");
            this.gameActive=false;
            return;
        }
        this.currentPlayer=this.currentPlayer==='X'?'O':'X';
        this.showStatus("Player "+this.currentPlayer+"'s turn");
    },
    checkWin: function(player){
        return this.winCombos.some(combo=>combo.every(idx=>this.board[idx]===player));
    },
    showStatus: function(msg){this.statusDiv.textContent=msg;},
    restart: function(){
        this.board=Array(9).fill('');
        this.currentPlayer='X';
        this.gameActive=true;
        this.drawBoard();
        this.showStatus("Player "+this.currentPlayer+"'s turn");
    }
};
window.onload = function() { ticTacToe.init(); memoryGame.init(); rps.reset(); };
/* --- Rock Paper Scissors --- */
const rps = {
    score: 0,
    moves: ['rock', 'paper', 'scissors'],
    emojis: {rock:'🪨',paper:'📄',scissors:'✂️'},
    play: function(userMove){
        const compMove = this.moves[Math.floor(Math.random()*3)];
        document.getElementById('rps-user-move').textContent = "You picked: " + this.emojis[userMove];
        document.getElementById('rps-comp-move').textContent = "Computer picked: " + this.emojis[compMove];
        let msg = '';
        if(userMove === compMove){
            msg = "It's a tie!";
        } else if(
            (userMove==="rock"&&compMove==="scissors") ||
            (userMove==="scissors"&&compMove==="paper") ||
            (userMove==="paper"&&compMove==="rock")
        ){
            msg = "You win! 🎉";
            this.score++;
        } else {
            msg = "Computer wins!";
            this.score--;
        }
        document.getElementById('rps-result').textContent = msg;
        document.getElementById('rps-score').textContent = this.score;
    },
    reset: function(){
        this.score = 0;
        document.getElementById('rps-user-move').textContent = "";
        document.getElementById('rps-comp-move').textContent = "";
        document.getElementById('rps-result').textContent = "";
        document.getElementById('rps-score').textContent = this.score;
    }
};
/* --- Memory Game --- */
const memoryGame = {
    symbols: ['🍎','🍌','🍓','🍒','🍇','🥝','🍊','🍍'],
    cards: [],
    boardDiv: null,
    statusDiv: null,
    movesDiv: null,
    moves: 0,
    flipped: [],
    matched: [],
    waiting: false,
    init: function(){
        this.boardDiv=document.getElementById('memory-board');
        this.statusDiv=document.getElementById('memory-status');
        this.movesDiv=document.getElementById('memory-moves');
        this.restart();
    },
    restart: function(){
        this.cards=[];
        this.moves=0;
        this.flipped=[];
        this.matched=[];
        this.waiting=false;
        let symbols = this.symbols.concat(this.symbols);
        for(let i=symbols.length-1; i>0; i--){
            let j=Math.floor(Math.random()*(i+1)),tmp=symbols[i];symbols[i]=symbols[j];symbols[j]=tmp;
        }
        this.cards = symbols.map(sym=>({symbol:sym,flipped:false,matched:false}));
        this.render();
        this.updateStatus("Match all pairs!");
        this.movesDiv.textContent = this.moves;
    },
    render: function(){
        this.boardDiv.innerHTML='';
        this.cards.forEach((card,idx)=>{
            const cardDiv=document.createElement('div');
            cardDiv.className='memory-card'+(card.flipped||card.matched?' flipped':'');
            if(card.matched)cardDiv.classList.add('matched');
            cardDiv.textContent=(card.flipped||card.matched)?card.symbol:'';
            cardDiv.addEventListener('click',()=>this.flip(idx));
            this.boardDiv.appendChild(cardDiv);
        });
    },
    flip: function(idx){
        if(this.waiting) return;
        if(this.cards[idx].flipped||this.cards[idx].matched) return;
        this.cards[idx].flipped=true;
        this.flipped.push(idx);
        this.render();
        if(this.flipped.length===2){
            this.moves++;
            this.movesDiv.textContent = this.moves;
            let [i1,i2]=this.flipped;
            if(this.cards[i1].symbol===this.cards[i2].symbol){
                this.cards[i1].matched=this.cards[i2].matched=true;
                this.flipped=[];
                if(this.cards.every(c=>c.matched)){
                    this.updateStatus('🎉 You win in '+this.moves+' moves!');
                }else{
                    this.updateStatus('Match!');
                }
                this.render();
            } else {
                this.waiting=true;
                this.updateStatus('Not a match.');
                setTimeout(()=>{
                    this.cards[i1].flipped=this.cards[i2].flipped=false;
                    this.flipped=[];
                    this.waiting=false;
                    this.render();
                    this.updateStatus('Try again!');
                }, 850);
            }
        }
    },
    updateStatus: function(msg){
        this.statusDiv.textContent = msg;
    }
};
</script>
</body>
</html>
