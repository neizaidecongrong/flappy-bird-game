
<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>Flappy Bird 小游戏</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #f0f8ff;
            font-family: Arial, sans-serif;
        }
        #game-container {
            position: relative;
            width: 320px;
            height: 480px;
            overflow: hidden;
            border: 2px solid #333;
            border-radius: 10px;
            background-image: linear-gradient(#70c3ff, #a8e6cf);
        }
        #game-canvas {
            display: block;
        }
        #start-screen, #game-over-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background-color: rgba(0, 0, 0, 0.5);
            color: white;
            z-index: 10;
        }
        button {
            margin-top: 20px;
            padding: 10px 20px;
            font-size: 18px;
            background-color: #ffcc00;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            box-shadow: 0 4px 6px rgba(0,0,0,0.2);
        }
        button:hover {
            background-color: #e6b800;
        }
        #score-display {
            position: absolute;
            top: 10px;
            left: 10px;
            font-size: 24px;
            font-weight: bold;
            color: white;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            z-index: 5;
        }
    </style>
</head>
<body>
    <div id="game-container">
        <canvas id="game-canvas" width="320" height="480"></canvas>
        <div id="score-display">得分: 0</div>

        <!-- 开始界面 -->
        <div id="start-screen">
            <h2>Flappy Bird</h2>
            <p>点击屏幕或按空格键跳跃</p>
            <button id="start-button">开始游戏</button>
        </div>

        <!-- 游戏结束界面 -->
        <div id="game-over-screen" style="display: none;">
            <h2>游戏结束</h2>
            <p id="final-score">得分: 0</p>
            <button id="restart-button">重新开始</button>
        </div>
    </div>

    <script>
        // 获取元素
        const canvas = document.getElementById('game-canvas');
        const ctx = canvas.getContext('2d');
        const startScreen = document.getElementById('start-screen');
        const gameOverScreen = document.getElementById('game-over-screen');
        const startButton = document.getElementById('start-button');
        const restartButton = document.getElementById('restart-button');
        const scoreDisplay = document.getElementById('score-display');
        const finalScore = document.getElementById('final-score');

        // 游戏变量
        let birdY = canvas.height / 2;
        let birdVelocity = 0;
        let gravity = 0.5;
        let jumpStrength = -8;
        let pipes = [];
        let score = 0;
        let gameActive = false;
        let frameCount = 0;

        // 鸟的属性
        const birdWidth = 34;
        const birdHeight = 24;
        const birdX = 50;

        // 管道属性
        const pipeWidth = 52;
        const pipeGap = 150;
        const pipeSpeed = 2;

        // 图片资源（使用占位图）
        const birdImg = new Image();
        birdImg.src = 'https://bailian-bmp-pre.oss-cn-hangzhou.aliyuncs.com/public/system_agent/PlaceHolder.png';

        const pipeTopImg = new Image();
        pipeTopImg.src = 'https://bailian-bmp-pre.oss-cn-hangzhou.aliyuncs.com/public/system_agent/PlaceHolder.png';

        const pipeBottomImg = new Image();
        pipeBottomImg.src = 'https://bailian-bmp-pre.oss-cn-hangzhou.aliyuncs.com/public/system_agent/PlaceHolder.png';

        // 绘制鸟
        function drawBird() {
            ctx.fillStyle = '#FFCC00';
            ctx.beginPath();
            ctx.ellipse(birdX, birdY, birdWidth / 2, birdHeight / 2, 0, 0, Math.PI * 2);
            ctx.fill();

            // 眼睛
            ctx.fillStyle = 'white';
            ctx.beginPath();
            ctx.arc(birdX + 10, birdY - 5, 5, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillStyle = 'black';
            ctx.beginPath();
            ctx.arc(birdX + 12, birdY - 5, 2, 0, Math.PI * 2);
            ctx.fill();

            // 嘴巴
            ctx.fillStyle = 'orange';
            ctx.beginPath();
            ctx.moveTo(birdX + 17, birdY);
            ctx.lineTo(birdX + 25, birdY);
            ctx.lineTo(birdX + 17, birdY + 5);
            ctx.closePath();
            ctx.fill();
        }

        // 生成管道
        function spawnPipe() {
            const minHeight = 50;
            const maxHeight = canvas.height - pipeGap - minHeight;
            const topHeight = Math.floor(Math.random() * (maxHeight - minHeight + 1)) + minHeight;
            pipes.push({
                x: canvas.width,
                topHeight: topHeight,
                bottomY: topHeight + pipeGap,
                passed: false
            });
        }

        // 绘制管道
        function drawPipes() {
            ctx.fillStyle = '#3CB371';
            pipes.forEach(pipe => {
                // 上管道
                ctx.fillRect(pipe.x, 0, pipeWidth, pipe.topHeight);
                // 下管道
                ctx.fillRect(pipe.x, pipe.bottomY, pipeWidth, canvas.height - pipe.bottomY);

                // 添加绿色边框装饰
                ctx.strokeStyle = '#2E8B57';
                ctx.lineWidth = 2;
                ctx.strokeRect(pipe.x, 0, pipeWidth, pipe.topHeight);
                ctx.strokeRect(pipe.x, pipe.bottomY, pipeWidth, canvas.height - pipe.bottomY);
            });
        }

        // 更新游戏状态
        function updateGame() {
            if (!gameActive) return;

            // 更新鸟的位置
            birdVelocity += gravity;
            birdY += birdVelocity;

            // 更新管道
            pipes.forEach(pipe => {
                pipe.x -= pipeSpeed;
                if (!pipe.passed && pipe.x + pipeWidth < birdX) {
                    score++;
                    scoreDisplay.textContent = `得分: ${score}`;
                    pipe.passed = true;
                }
            });

            // 移除屏幕外的管道
            if (pipes.length > 0 && pipes[0].x < -pipeWidth) {
                pipes.shift();
            }

            // 每隔一段时间生成新管道
            if (frameCount % 90 === 0) {
                spawnPipe();
            }

            // 碰撞检测
            if (
                birdY < 0 ||
                birdY > canvas.height ||
                pipes.some(pipe => {
                    return (
                        birdX + birdWidth / 2 > pipe.x &&
                        birdX - birdWidth / 2 < pipe.x + pipeWidth &&
                        (birdY - birdHeight / 2 < pipe.topHeight ||
                         birdY + birdHeight / 2 > pipe.bottomY)
                    );
                })
            ) {
                endGame();
            }

            frameCount++;
        }

        // 绘制所有内容
        function render() {
            // 清空画布
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // 绘制地面线条（简单模拟）
            ctx.fillStyle = '#8B4513';
            ctx.fillRect(0, canvas.height - 10, canvas.width, 10);

            // 绘制草地纹路
            ctx.fillStyle = '#228B22';
            for (let i = 0; i < canvas.width; i += 20) {
                ctx.beginPath();
                ctx.moveTo(i, canvas.height - 10);
                ctx.lineTo(i + 10, canvas.height - 15);
                ctx.lineTo(i + 20, canvas.height - 10);
                ctx.fill();
            }

            drawPipes();
            drawBird();
        }

        // 游戏循环
        function gameLoop() {
            updateGame();
            render();
            if (gameActive) {
                requestAnimationFrame(gameLoop);
            }
        }

        // 跳跃操作
        function jump() {
            if (gameActive) {
                birdVelocity = jumpStrength;
            }
        }

        // 开始游戏
        function startGame() {
            birdY = canvas.height / 2;
            birdVelocity = 0;
            pipes = [];
            score = 0;
            frameCount = 0;
            gameActive = true;
            scoreDisplay.textContent = `得分: ${score}`;
            startScreen.style.display = 'none';
            gameOverScreen.style.display = 'none';
            gameLoop();
        }

        // 结束游戏
        function endGame() {
            gameActive = false;
            finalScore.textContent = `得分: ${score}`;
            gameOverScreen.style.display = 'flex';
        }

        // 事件监听
        startButton.addEventListener('click', startGame);
        restartButton.addEventListener('click', startGame);
        document.addEventListener('keydown', e => {
            if (e.code === 'Space') {
                e.preventDefault();
                if (!gameActive && startScreen.style.display !== 'none') {
                    startGame();
                } else if (gameActive) {
                    jump();
                }
            }
        });
        canvas.addEventListener('click', () => {
            if (gameActive) {
                jump();
            }
        });

        // 初始渲染
        render();
    </script>
</body>
</html>
