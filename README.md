# Basket-Random
<!DOCTYPE html>
<html>
<head>
    <title>Basket Random</title>
    <style>
        body { margin: 0; overflow: hidden; background: #a2d2ff; font-family: 'Courier New', Courier, monospace; }
        canvas { display: block; background: #fdf0d5; margin: 20px auto; border: 8px solid #333; box-shadow: 0 10px 0 #666; }
        .ui { text-align: center; color: #333; }
        h1 { margin-bottom: 5px; text-transform: uppercase; letter-spacing: 2px; }
    </style>
</head>
<body>
    <div class="ui">
        <h1>BASKET RANDOM</h1>
        <p><b>UP ARROW</b>: Player 1 (Blue) | <b>W KEY</b>: Player 2/AI (Red)</p>
    </div>
    <canvas id="gameCanvas"></canvas>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
canvas.width = 800;
canvas.height = 450;

const gravity = 0.3;
const friction = 0.98;

class Ragdoll {
    constructor(x, color, isPlayer) {
        this.startX = x;
        this.x = x;
        this.y = 350;
        this.color = color;
        this.angle = 0;
        this.rotVel = 0;
        this.velX = 0;
        this.velY = 0;
        this.width = 25;
        this.height = 65;
        this.score = 0;
    }

    jump() {
        if (this.y > 380) { // Only jump if on/near ground
            this.velY = -9 - Math.random() * 3;
            this.velX = (Math.random() - 0.5) * 12;
            this.rotVel = (Math.random() - 0.5) * 0.8; 
        }
    }

    update() {
        this.velY += gravity;
        this.y += this.velY;
        this.x += this.velX;
        this.angle += this.rotVel;
        
        this.velX *= friction;
        this.rotVel *= 0.96;

        // Floor collision
        if (this.y > 385) {
            this.y = 385;
            this.velY = 0;
            this.velX *= 0.7;
            this.angle *= 0.6; // Try to stand back up
        }
        // Wall bounds
        if (this.x < 20 || this.x > canvas.width - 20) this.velX *= -1;
    }

    draw() {
        ctx.save();
        ctx.translate(this.x, this.y);
        ctx.rotate(this.angle);
        ctx.fillStyle = this.color;
        ctx.fillRect(-this.width/2, -this.height/2, this.width, this.height);
        // "Arm"
        ctx.fillStyle = "#333";
        ctx.fillRect(0, -15, 35, 8); 
        ctx.restore();
    }
}

const p1 = new Ragdoll(150, "#3a86ff");
const p2 = new Ragdoll(650, "#ef233c");
let ball = { x: 400, y: 100, vx: 2, vy: 0, r: 12 };

// Controls
window.addEventListener('keydown', (e) => {
    if(e.code === 'ArrowUp') p1.jump();
    if(e.code === 'KeyW') p2.jump();
});

function resetBall() {
    ball.x = 400; ball.y = 100;
    ball.vx = (Math.random() - 0.5) * 10;
    ball.vy = 0;
}

function update() {
    p1.update();
    p2.update();

    // AI Logic for Player 2 (If you aren't pressing 'W')
    if (ball.x > 400 && Math.random() < 0.02) p2.jump();

    // Ball Physics
    ball.vy += gravity;
    ball.x += ball.vx;
    ball.y += ball.vy;

    if (ball.y > canvas.height - ball.r) { ball.y = canvas.height - ball.r; ball.vy *= -0.8; }
    if (ball.x < 0 || ball.x > canvas.width) ball.vx *= -1;

    // Collisions
    [p1, p2].forEach(p => {
        let dx = p.x - ball.x;
        let dy = p.y - ball.y;
        if (Math.sqrt(dx*dx + dy*dy) < 45) {
            ball.vy = -8;
            ball.vx = (ball.x - p.x) * 0.3;
            p.rotVel += 0.2; // Impact makes them spin
        }
    });

    // Scoring
    if (ball.x < 35 && ball.y > 150 && ball.y < 230) { p2.score++; resetBall(); }
    if (ball.x > 765 && ball.y > 150 && ball.y < 230) { p1.score++; resetBall(); }
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Court Floor
    ctx.fillStyle = "#6d6875";
    ctx.fillRect(0, 420, canvas.width, 30);

    // Hoops
    ctx.lineWidth = 5;
    ctx.strokeStyle = "#333";
    // Left Hoop
    ctx.strokeRect(0, 180, 40, 5); 
    // Right Hoop
    ctx.strokeRect(760, 180, 40, 5);

    p1.draw();
    p2.draw();

    // Ball
    ctx.beginPath();
    ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI*2);
    ctx.fillStyle = "#ffb703";
    ctx.fill();
    ctx.stroke();

    // Scoreboard
    ctx.fillStyle = "#333";
    ctx.font = "bold 30px Courier New";
    ctx.fillText(`${p1.score} - ${p2.score}`, canvas.width/2 - 40, 50);
}

function loop() {
    update();
    draw();
    requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
