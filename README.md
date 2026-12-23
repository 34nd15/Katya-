<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Проверка доступа</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');

        :root {
            --bg-color: #0d0d11;
            --card-bg: #16161d;
            --accent: #e63946;
            --accent-hover: #ff4d5a;
            --ok: #2ecc71;
            --text-main: #f1f1f5;
            --text-muted: #8b8b9e;
            --border: #2a2a36;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            overflow-x: hidden;
        }

        #confetti-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 100;
        }

        .container {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 36px 28px;
            max-width: 520px;
            width: 100%;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
            text-align: center;
            position: relative;
            z-index: 10;
        }

        .progress-bar {
            width: 100%;
            height: 6px;
            background: #23232e;
            border-radius: 10px;
            margin-bottom: 28px;
            overflow: hidden;
            display: none;
        }

        .progress-fill {
            height: 100%;
            width: 0%;
            background: var(--accent);
            border-radius: 10px;
            transition: width 0.4s ease;
        }

        .badge {
            display: inline-block;
            background: rgba(230, 57, 70, 0.15);
            color: var(--accent);
            font-size: 12px;
            font-weight: 600;
            letter-spacing: 1px;
            text-transform: uppercase;
            padding: 6px 14px;
            border-radius: 50px;
            margin-bottom: 16px;
        }

        h1 {
            font-size: 26px;
            font-weight: 800;
            margin-bottom: 12px;
            line-height: 1.25;
        }

        p {
            color: var(--text-muted);
            font-size: 15px;
            line-height: 1.6;
            margin-bottom: 24px;
        }

        .question-text {
            color: var(--text-main);
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 24px;
            line-height: 1.5;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .btn {
            background: var(--accent);
            color: #fff;
            border: none;
            border-radius: 12px;
            padding: 14px 24px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
            width: 100%;
        }

        .btn:hover {
            background: var(--accent-hover);
            transform: translateY(-2px);
        }

        .btn-option {
            background: #20202a;
            border: 1px solid var(--border);
            text-align: left;
            padding: 14px 18px;
            font-size: 15px;
            font-weight: 500;
        }

        .btn-option:hover {
            background: #2a2a38;
            border-color: var(--accent);
        }

        .btn-option.correct {
            background: rgba(46, 204, 113, 0.2);
            border-color: var(--ok);
        }

        .btn-option.wrong {
            background: rgba(230, 57, 70, 0.28);
            border-color: var(--accent);
            animation: shake 0.35s ease;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-6px); }
            75% { transform: translateX(6px); }
        }

        .hint {
            font-size: 13px;
            color: var(--accent);
            margin-top: 14px;
            min-height: 20px;
            font-weight: 500;
        }

        .screen {
            display: none;
        }

        .screen.active {
            display: block;
            animation: fadeIn 0.4s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .final-emoji {
            font-size: 52px;
            margin-bottom: 14px;
        }

        .final-message {
            color: var(--text-main);
            font-size: 15px;
            line-height: 1.72;
            text-align: left;
            background: #1c1c24;
            padding: 22px;
            border-radius: 14px;
            border: 1px solid var(--border);
            margin-bottom: 24px;
        }

        .final-message p {
            color: var(--text-main);
            margin-bottom: 14px;
        }

        .final-message p:last-child {
            margin-bottom: 0;
        }

        .signature {
            text-align: right;
            font-weight: 700;
            color: var(--accent);
            margin-top: 14px;
        }
    </style>
</head>
<body>

<canvas id="confetti-canvas"></canvas>

<div class="container">
    <div class="progress-bar" id="progress-bar">
        <div class="progress-fill" id="progress-fill"></div>
    </div>

    <div class="screen active" id="start-screen">
        <div class="badge">Access Check</div>
        <h1>Проверка перед открытием</h1>
        <p>Ответь на 4 вопроса, чтобы разблокировать секретное послание.</p>
        <button class="btn" onclick="startQuiz()">Начать проверку</button>
    </div>

    <div class="screen" id="quiz-screen">
        <div class="badge" id="q-counter">Вопрос 1 из 4</div>
        <div class="question-text" id="question-text"></div>
        <div class="options" id="options-container"></div>
        <div class="hint" id="hint-text"></div>
    </div>

    <div class="screen" id="final-screen">
        <div class="final-emoji">🎂</div>
        <div class="badge">Доступ открыт</div>
        <h1>Катюша, сестрёнка, с днём рождения!</h1>
        <div class="final-message">
            <p>Хочется сказать тебе сегодня самые простые, но важные вещи. Я очень рад, что ты у меня есть, и ценю то, что мы с тобой всегда можем поговорить по душам, посмеяться или просто помолчать и понять друг друга без слов. Спасибо тебе за твою доброту, за то, что всегда готова выслушать и поддержать в нужный момент.</p>
            <p>От всей души желаю тебе обычного человеческого счастья и внутреннего спокойствия. Пусть здоровье никогда не подводит, на работе всё спорится и приносит хороший доход, а дома всегда будет тепло, уютно и спокойно. Желаю, чтобы у тебя хватало времени и сил на себя, на отдых и на то, что тебе по-настоящему нравится. Пусть рядом будут только хорошие, надёжные люди, а любые трудности решаются легко и быстро.</p>
            <p>Будь счастлива, береги себя и знай, что я всегда на твоей стороне и готов помочь. Крепко обнимаю!</p>
            <div class="signature">Твой Женя.</div>
        </div>
        <button class="btn" onclick="launchConfetti()">Ещё конфетти</button>
    </div>
</div>

<script>
    const questions = [
        {
            q: "Как зовут твою дочь?",
            options: ["Алиса", "София", "Милана", "Варвара"],
            answer: 1,
            hint: "Подсказка: имя греческого происхождения, означает «мудрость»."
        },
        {
            q: "Было две матери и две дочки, разделили между собой три апельсина так, что каждому досталось по целому. Как это возможно?",
            options: [
                "Один апельсин разрезали на четвертинки",
                "Их было всего трое: бабушка, мама и дочь",
                "Четвёртый апельсин был в запасе у мамы"
            ],
            answer: 1,
            hint: "Подсказка: не спеши считать людей по отдельности — кто-то совмещает две роли."
        },
        {
            q: "Сколько лет тебе было вчера?",
            options: ["24", "25", "26", "Зависит от дня рождения"],
            answer: 1,
            hint: "Подсказка: точный ответ уже зашит в условии проверки."
        },
        {
            q: "Через сколько месяцев Жене будет 16 лет?",
            options: ["3", "5", "7", "12"],
            answer: 1,
            hint: "Подсказка: меньше полугода."
        }
    ];

    let currentQuestion = 0;

    function startQuiz() {
        currentQuestion = 0;
        document.getElementById('start-screen').classList.remove('active');
        document.getElementById('quiz-screen').classList.add('active');
        document.getElementById('progress-bar').style.display = 'block';
        showQuestion();
    }

    function showQuestion() {
        const q = questions[currentQuestion];
        document.getElementById('q-counter').textContent = `Вопрос ${currentQuestion + 1} из ${questions.length}`;
        document.getElementById('question-text').textContent = q.q;
        document.getElementById('hint-text').textContent = '';

        const progress = (currentQuestion / questions.length) * 100;
        document.getElementById('progress-fill').style.width = progress + '%';

        const container = document.getElementById('options-container');
        container.innerHTML = '';

        q.options.forEach((opt, idx) => {
            const btn = document.createElement('button');
            btn.className = 'btn btn-option';
            btn.textContent = opt;
            btn.onclick = () => checkAnswer(idx, btn);
            container.appendChild(btn);
        });
    }

    function checkAnswer(selectedIdx, btn) {
        const q = questions[currentQuestion];
        const allBtns = document.querySelectorAll('.btn-option');

        if (selectedIdx === q.answer) {
            btn.classList.add('correct');
            allBtns.forEach(b => b.disabled = true);
            document.getElementById('hint-text').style.color = '#2ecc71';
            document.getElementById('hint-text').textContent = 'Принято! Идём дальше...';

            setTimeout(() => {
                currentQuestion++;
                if (currentQuestion < questions.length) {
                    showQuestion();
                } else {
                    finishQuiz();
                }
            }, 700);
        } else {
            btn.classList.add('wrong');
            document.getElementById('hint-text').style.color = '#e63946';
            document.getElementById('hint-text').textContent = q.hint;
            setTimeout(() => btn.classList.remove('wrong'), 400);
        }
    }

    function finishQuiz() {
        document.getElementById('progress-fill').style.width = '100%';
        document.getElementById('quiz-screen').classList.remove('active');
        document.getElementById('final-screen').classList.add('active');
        launchConfetti();
    }

    const canvas = document.getElementById('confetti-canvas');
    const ctx = canvas.getContext('2d');
    let confetti = [];
    let animationId = null;

    function resizeCanvas() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();

    function launchConfetti() {
        const colors = ['#e63946', '#ff758f', '#ffb3c1', '#ffd166', '#ffffff', '#2ecc71'];
        for (let i = 0; i < 120; i++) {
            confetti.push({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height - canvas.height,
                w: Math.random() * 10 + 5,
                h: Math.random() * 6 + 3,
                color: colors[Math.floor(Math.random() * colors.length)],
                speedY: Math.random() * 3 + 2,
                speedX: Math.random() * 2 - 1,
                angle: Math.random() * 360,
                spin: Math.random() * 8 - 4
            });
        }
        if (!animationId) updateConfetti();
    }

    function updateConfetti() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        confetti.forEach((p, idx) => {
            p.y += p.speedY;
            p.x += p.speedX;
            p.angle += p.spin;

            ctx.save();
            ctx.translate(p.x, p.y);
            ctx.rotate((p.angle * Math.PI) / 180);
            ctx.fillStyle = p.color;
            ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
            ctx.restore();

            if (p.y > canvas.height) confetti.splice(idx, 1);
        });

        if (confetti.length > 0) {
            animationId = requestAnimationFrame(updateConfetti);
        } else {
            animationId = null;
        }
    }
</script>
</body>
</html>
