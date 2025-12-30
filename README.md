<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chess with Bot</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: #f0f0f0;
            font-family: Arial, sans-serif;
        }
        #chess-container {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        #board {
            width: 480px;
            height: 480px;
            display: grid;
            grid-template-columns: repeat(8, 1fr);
            grid-template-rows: repeat(8, 1fr);
            border: 2px solid #333;
            box-shadow: 0 0 10px rgba(0,0,0,0.5);
        }
        .square {
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 40px;
            cursor: pointer;
            user-select: none;
            position: relative;
        }
        .light { background-color: #f0d9b5; }
        .dark { background-color: #b58863; }
        .highlight { background-color: rgba(255, 255, 0, 0.6); }
        .check { background-color: rgba(255, 0, 0, 0.5); }
        .possible-move::after {
            content: "";
            position: absolute;
            width: 20px;
            height: 20px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 50%;
        }
        .possible-capture {
            position: relative;
        }
        .possible-capture::before {
            content: "";
            position: absolute;
            width: 100%;
            height: 100%;
            border: 3px solid rgba(255, 0, 0, 0.5);
            border-radius: 5px;
            box-sizing: border-box;
        }
        #status {
            margin-top: 15px;
            font-size: 18px;
            font-weight: bold;
            height: 25px;
        }
        #promotion-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.7);
            justify-content: center;
            align-items: center;
            z-index: 100;
        }
        #promotion-options {
            display: flex;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }
        .promotion-piece {
            font-size: 50px;
            margin: 0 10px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <div id="chess-container">
        <div id="board"></div>
        <div id="status">White's turn</div>
    </div>

    <div id="promotion-modal">
        <div id="promotion-options">
            <div class="promotion-piece" data-piece="q">♛</div>
            <div class="promotion-piece" data-piece="r">♜</div>
            <div class="promotion-piece" data-piece="b">♝</div>
            <div class="promotion-piece" data-piece="n">♞</div>
        </div>
    </div>

    <script>
        class ChessGame {
            constructor() {
                this.board = this.createInitialBoard();
                this.currentPlayer = 'white';
                this.selectedPiece = null;
                this.validMoves = [];
                this.kingPositions = { white: [7, 4], black: [0, 4] };
                this.inCheck = false;
                this.checkmate = false;
                this.promotionPending = null;
                this.initBoard();
                this.updateStatus();
            }

            createInitialBoard() {
                return [
                    ['r', 'n', 'b', 'q', 'k', 'b', 'n', 'r'],
                    ['p', 'p', 'p', 'p', 'p', 'p', 'p', 'p'],
                    ['', '', '', '', '', '', '', ''],
                    ['', '', '', '', '', '', '', ''],
                    ['', '', '', '', '', '', '', ''],
                    ['', '', '', '', '', '', '', ''],
                    ['P', 'P', 'P', 'P', 'P', 'P', 'P', 'P'],
                    ['R', 'N', 'B', 'Q', 'K', 'B', 'N', 'R']
                ];
            }

            initBoard() {
                const boardElement = document.getElementById('board');
                boardElement.innerHTML = '';
                for (let row = 0; row < 8; row++) {
                    for (let col = 0; col < 8; col++) {
                        const square = document.createElement('div');
                        square.className = `square ${(row + col) % 2 === 0 ? 'light' : 'dark'}`;
                        square.dataset.row = row;
                        square.dataset.col = col;
                        square.textContent = this.getPieceSymbol(this.board[row][col]);
                        square.addEventListener('click', () => this.handleSquareClick(row, col));
                        boardElement.appendChild(square);
                    }
                }
            }

            getPieceSymbol(piece) {
                const symbols = {
                    'K': '♔', 'Q': '♕', 'R': '♖', 'B': '♗', 'N': '♘', 'P': '♙',
                    'k': '♚', 'q': '♛', 'r': '♜', 'b': '♝', 'n': '♞', 'p': '♟'
                };
                return symbols[piece] || '';
            }

            getPieceColor(piece) {
                if (!piece) return null;
                return piece === piece.toLowerCase() ? 'black' : 'white';
            }

            handleSquareClick(row, col) {
                if (this.checkmate) return;
                if (this.promotionPending) return;

                const clickedPiece = this.board[row][col];
                const clickedColor = this.getPieceColor(clickedPiece);

                if (this.selectedPiece) {
                    const [selectedRow, selectedCol] = this.selectedPiece;
                    const moveIndex = this.validMoves.findIndex(m => m[0] === row && m[1] === col);
                    
                    if (moveIndex !== -1) {
                        this.makeMove(selectedRow, selectedCol, row, col);
                        this.selectedPiece = null;
                        this.validMoves = [];
                        this.clearHighlights();
                        
                        if (this.isPromotion(row, col)) {
                            this.promotionPending = { row, col, color: this.currentPlayer };
                            this.showPromotionModal();
                            return;
                        }

                        this.currentPlayer = this.currentPlayer === 'white' ? 'black' : 'white';
                        this.updateStatus();
                        this.updateBoardUI();
                        
                        if (this.currentPlayer === 'black' && !this.checkmate) {
                            setTimeout(() => this.botMove(), 300);
                        }
                        return;
                    }

                    if (selectedRow === row && selectedCol === col) {
                        this.selectedPiece = null;
                        this.validMoves = [];
                        this.clearHighlights();
                        return;
                    }

                    if (clickedColor === this.currentPlayer) {
                        this.selectPiece(row, col);
                        return;
                    }

                    this.selectedPiece = null;
                    this.validMoves = [];
                    this.clearHighlights();
                    return;
                }

                if (clickedColor === this.currentPlayer) {
                    this.selectPiece(row, col);
                }
            }

            selectPiece(row, col) {
                this.selectedPiece = [row, col];
                this.validMoves = this.getValidMoves(row, col);
                this.highlightSquare(row, col, 'highlight');
                this.validMoves.forEach(([r, c]) => {
                    const square = this.getSquareElement(r, c);
                    if (this.board[r][c]) {
                        square.classList.add('possible-capture');
                    } else {
                        square.classList.add('possible-move');
                    }
                });
            }

            clearHighlights() {
                document.querySelectorAll('.highlight, .possible-move, .possible-capture, .check').forEach(el => {
                    el.classList.remove('highlight', 'possible-move', 'possible-capture', 'check');
                    if ((parseInt(el.dataset.row) + parseInt(el.dataset.col)) % 2 === 0) {
                        el.classList.add('light');
                    } else {
                        el.classList.add('dark');
                    }
                });
            }

            highlightSquare(row, col, className) {
                const square = this.getSquareElement(row, col);
                square.classList.remove('light', 'dark');
                square.classList.add(className);
            }

            getSquareElement(row, col) {
                return document.querySelector(`.square[data-row="${row}"][data-col="${col}"]`);
            }

            getValidMoves(row, col) {
                const piece = this.board[row][col];
                if (!piece) return [];
                
                const moves = this.generatePieceMoves(row, col, piece);
                return moves.filter(([r, c]) => {
                    const testBoard = this.copyBoard();
                    testBoard[r][c] = testBoard[row][col];
                    testBoard[row][col] = '';
                    const kingColor = this.getPieceColor(piece);
                    let testKingPos = this.kingPositions[kingColor];
                    if (piece.toLowerCase() === 'k') {
                        testKingPos = [r, c];
                    }
                    return !this.isSquareAttacked(testBoard, testKingPos[0], testKingPos[1], kingColor);
                });
            }

            copyBoard() {
                return this.board.map(row => [...row]);
            }

            generatePieceMoves(row, col, piece) {
                const moves = [];
                const color = this.getPieceColor(piece);
                const isWhite = color === 'white';
                const direction = isWhite ? -1 : 1;
                const startRank = isWhite ? 6 : 1;

                const addMove = (r, c, mustCapture = false) => {
                    if (r < 0 || r >= 8 || c < 0 || c >= 8) return false;
                    const target = this.board[r][c];
                    
                    if (mustCapture) {
                        if (target && this.getPieceColor(target) !== color) {
                            moves.push([r, c]);
                        }
                        return false;
                    }
                    
                    if (!target) {
                        moves.push([r, c]);
                        return true;
                    } else if (this.getPieceColor(target) !== color) {
                        moves.push([r, c]);
                        return false;
                    }
                    return false;
                };

                const pieceType = piece.toLowerCase();

                if (pieceType === 'p') {
                    // Forward move (non-capturing)
                    addMove(row + direction, col);
                    // Double move from start
                    if (row === startRank) {
                        if (this.board[row + direction][col] === '') {
                            addMove(row + 2 * direction, col);
                        }
                    }
                    // Captures (only diagonally)
                    [-1, 1].forEach(dc => {
                        addMove(row + direction, col + dc, true);
                    });
                } 
                else if (pieceType === 'r') {
                    for (let d of [[0,1],[1,0],[0,-1],[-1,0]]) {
                        for (let i = 1; i < 8; i++) {
                            if (!addMove(row + d[0]*i, col + d[1]*i)) break;
                        }
                    }
                }
                else if (pieceType === 'b') {
                    for (let d of [[1,1],[1,-1],[-1,1],[-1,-1]]) {
                        for (let i = 1; i < 8; i++) {
                            if (!addMove(row + d[0]*i, col + d[1]*i)) break;
                        }
                    }
                }
                else if (pieceType === 'q') {
                    for (let d of [[0,1],[1,0],[0,-1],[-1,0],[1,1],[1,-1],[-1,1],[-1,-1]]) {
                        for (let i = 1; i < 8; i++) {
                            if (!addMove(row + d[0]*i, col + d[1]*i)) break;
                        }
                    }
                }
                else if (pieceType === 'k') {
                    for (let dr = -1; dr <= 1; dr++) {
                        for (let dc = -1; dc <= 1; dc++) {
                            if (dr === 0 && dc === 0) continue;
                            addMove(row + dr, col + dc);
                        }
                    }
                }
                else if (pieceType === 'n') {
                    const knightMoves = [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
                    knightMoves.forEach(([dr, dc]) => {
                        addMove(row + dr, col + dc);
                    });
                }

                return moves;
            }

            isSquareAttacked(board, row, col, kingColor) {
                const opponentColor = kingColor === 'white' ? 'black' : 'white';
                
                // Check pawns
                const pawnDir = kingColor === 'white' ? 1 : -1;
                for (let dc of [-1, 1]) {
                    const r = row + pawnDir;
                    const c = col + dc;
                    if (r >= 0 && r < 8 && c >= 0 && c < 8) {
                        const piece = board[r][c];
                        if (piece && this.getPieceColor(piece) === opponentColor && piece.toLowerCase() === 'p') {
                            return true;
                        }
                    }
                }
                
                // Check knights
                const knightMoves = [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
                for (let [dr, dc] of knightMoves) {
                    const r = row + dr;
                    const c = col + dc;
                    if (r >= 0 && r < 8 && c >= 0 && c < 8) {
                        const piece = board[r][c];
                        if (piece && this.getPieceColor(piece) === opponentColor && piece.toLowerCase() === 'n') {
                            return true;
                        }
                    }
                }
                
                // Check slides (rook, bishop, queen)
                const directions = [
                    [0,1],[1,0],[0,-1],[-1,0],
                    [1,1],[1,-1],[-1,1],[-1,-1]
                ];
                
                for (let [dr, dc] of directions) {
                    for (let i = 1; i < 8; i++) {
                        const r = row + dr * i;
                        const c = col + dc * i;
                        if (r < 0 || r >= 8 || c < 0 || c >= 8) break;
                        
                        const piece = board[r][c];
                        if (piece) {
                            if (this.getPieceColor(piece) === opponentColor) {
                                const type = piece.toLowerCase();
                                if ((dr === 0 || dc === 0) && (type === 'r' || type === 'q')) return true;
                                if (dr !== 0 && dc !== 0 && (type === 'b' || type === 'q')) return true;
                            }
                            break;
                        }
                    }
                }
                
                // Check king
                for (let dr = -1; dr <= 1; dr++) {
                    for (let dc = -1; dc <= 1; dc++) {
                        if (dr === 0 && dc === 0) continue;
                        const r = row + dr;
                        const c = col + dc;
                        if (r >= 0 && r < 8 && c >= 0 && c < 8) {
                            const piece = board[r][c];
                            if (piece && this.getPieceColor(piece) === opponentColor && piece.toLowerCase() === 'k') {
                                return true;
                            }
                        }
                    }
                }
                
                return false;
            }

            makeMove(fromRow, fromCol, toRow, toCol) {
                const piece = this.board[fromRow][fromCol];
                const color = this.getPieceColor(piece);

                if (piece.toLowerCase() === 'k') {
                    this.kingPositions[color] = [toRow, toCol];
                }

                this.board[toRow][toCol] = piece;
                this.board[fromRow][fromCol] = '';

                const kingPos = this.kingPositions[color];
                this.inCheck = this.isSquareAttacked(this.board, kingPos[0], kingPos[1], color);
                
                if (this.inCheck) {
                    this.highlightSquare(kingPos[0], kingPos[1], 'check');
                }
            }

            isPromotion(row, col) {
                const piece = this.board[row][col];
                if (!piece || piece.toLowerCase() !== 'p') return false;
                const color = this.getPieceColor(piece);
                return (color === 'white' && row === 0) || (color === 'black' && row === 7);
            }

            showPromotionModal() {
                document.getElementById('promotion-modal').style.display = 'flex';
            }

            hidePromotionModal() {
                document.getElementById('promotion-modal').style.display = 'none';
            }

            handlePromotion(pieceType) {
                const { row, col, color } = this.promotionPending;
                const symbol = color === 'white' ? pieceType.toUpperCase() : pieceType.toLowerCase();
                this.board[row][col] = symbol;
                this.promotionPending = null;
                this.hidePromotionModal();
                
                this.currentPlayer = 'black';
                this.updateStatus();
                this.updateBoardUI();
                
                if (!this.checkmate) {
                    setTimeout(() => this.botMove(), 300);
                }
            }

            updateBoardUI() {
                for (let row = 0; row < 8; row++) {
                    for (let col = 0; col < 8; col++) {
                        const square = this.getSquareElement(row, col);
                        square.textContent = this.getPieceSymbol(this.board[row][col]);
                    }
                }
                this.clearHighlights();
                if (this.inCheck) {
                    const kingPos = this.kingPositions[this.currentPlayer === 'white' ? 'black' : 'white'];
                    this.highlightSquare(kingPos[0], kingPos[1], 'check');
                }
            }

            updateStatus() {
                if (this.checkmate) {
                    document.getElementById('status').textContent = "Checkmate! " + (this.currentPlayer === 'white' ? 'Black' : 'White') + " wins!";
                    return;
                }
                
                const player = this.currentPlayer === 'white' ? 'White' : 'Black';
                document.getElementById('status').textContent = 
                    (this.inCheck ? 'Check! ' : '') + player + "'s turn";
            }

            getAllValidMoves(color) {
                const moves = [];
                for (let row = 0; row < 8; row++) {
                    for (let col = 0; col < 8; col++) {
                        const piece = this.board[row][col];
                        if (this.getPieceColor(piece) === color) {
                            const pieceMoves = this.getValidMoves(row, col);
                            pieceMoves.forEach(move => {
                                moves.push({ from: [row, col], to: move });
                            });
                        }
                    }
                }
                return moves;
            }

            isCheckmate(color) {
                return this.getAllValidMoves(color).length === 0;
            }

            botMove() {
                if (this.checkmate) return;
                
                let captureMoves = [];
                let allMoves = [];
                
                for (let row = 0; row < 8; row++) {
                    for (let col = 0; col < 8; col++) {
                        const piece = this.board[row][col];
                        if (this.getPieceColor(piece) === 'black') {
                            const moves = this.getValidMoves(row, col);
                            moves.forEach(([toRow, toCol]) => {
                                const target = this.board[toRow][toCol];
                                if (target) {
                                    captureMoves.push({ from: [row, col], to: [toRow, toCol] });
                                }
                                allMoves.push({ from: [row, col], to: [toRow, toCol] });
                            });
                        }
                    }
                }
                
                let selectedMove = null;
                if (captureMoves.length > 0) {
                    // Prefer captures
                    selectedMove = captureMoves[Math.floor(Math.random() * captureMoves.length)];
                } else if (allMoves.length > 0) {
                    selectedMove = allMoves[Math.floor(Math.random() * allMoves.length)];
                }
                
                if (selectedMove) {
                    const { from, to } = selectedMove;
                    this.makeMove(from[0], from[1], to[0], to[1]);
                    this.updateBoardUI();
                    
                    if (this.isPromotion(to[0], to[1])) {
                        this.promotionPending = { row: to[0], col: to[1], color: 'black' };
                        setTimeout(() => {
                            this.board[to[0]][to[1]] = 'q';
                            this.promotionPending = null;
                            this.currentPlayer = 'white';
                            this.updateStatus();
                            this.updateBoardUI();
                            
                            if (this.isCheckmate('white')) {
                                this.checkmate = true;
                                this.updateStatus();
                            }
                        }, 300);
                        return;
                    }
                    
                    if (this.isCheckmate('white')) {
                        this.checkmate = true;
                    }
                    
                    this.currentPlayer = 'white';
                    this.updateStatus();
                } else {
                    this.checkmate = true;
                    this.updateStatus();
                }
            }
        }

        const game = new ChessGame();
        
        document.querySelectorAll('.promotion-piece').forEach(piece => {
            piece.addEventListener('click', () => {
                game.handlePromotion(piece.dataset.piece);
            });
        });
    </script>
</body>
</html>

