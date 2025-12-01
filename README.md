<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FutbolQuizManía</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #0d1117;
            color: white;
        }
        header {
            background: #1f6feb;
            padding: 20px;
            text-align: center;
        }
        .container {
            max-width: 800px;
            margin: 30px auto;
            background: #161b22;
            padding: 20px;
            border-radius: 10px;
        }
        .quiz-card {
            background: #21262d;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 10px;
            cursor: pointer;
            transition: 0.3s;
        }
        .quiz-card:hover {
            background: #30363d;
        }
        button {
            padding: 10px 20px;
            background: #1f6feb;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            margin-top: 10px;
        }
        button:hover {
            background: #3b82f6;
        }
        .question {
            margin-bottom: 20px;
        }
        .option {
            background: #21262d;
            padding: 10px;
            border-radius: 8px;
            margin: 8px 0;
            cursor: pointer;
        }
        .option:hover {
            background: #30363d;
        }
        #result {
            font-size: 20px;
            margin-top: 20px;
            text-align: center;
        }
    </style>
</head>
<body>

<header>
    <h1>⚽ FutbolQuizManía</h1>
    <p>Pon a prueba tus conocimientos de fútbol</p>
</header>

<div class="container" id="main">
    <h2>Elige un Quiz</h2>

    <div class="quiz-card" onclick="startQuiz('champions')">
        🏆 Quiz sobre la Champions League
    </div>

    <div class="quiz-card" onclick="startQuiz('mundial')">
        🌍 Quiz de la Copa del Mundo
    </div>

    <div class="quiz-card" onclick="startQuiz('jugadores')">
        👟 Quiz sobre jugadores famosos
    </div>
</div>

<div class="container" id="quiz" style="display:none;">
    <h2 id="quiz-title"></h2>
    <div id="questions"></div>
    <button onclick="finishQuiz()">Finalizar</button>
    <div id="result"></div>
</div>

<script>
const quizzes = {
    champions: {
        title: "Quiz: Champions League",
        questions: [
            { q: "¿Qué equipo ha ganado más Champions?", options: ["Real Madrid", "Barcelona", "Liverpool", "Milan"], answer: 0 },
            { q: "¿En qué año se jugó la primera Champions?", options: ["1955", "1960", "1948", "1972"], answer: 0 }
        ]
    },
    mundial: {
        title: "Quiz: Copa del Mundo",
        questions: [
            { q: "¿Qué selección tiene más Mundiales?", options: ["Alemania", "Italia", "Brasil", "Argentina"], answer: 2 },
            { q: "¿Dónde se jugó el Mundial 2010?", options: ["Alemania", "Sudáfrica", "Brasil", "Corea-Japón"], answer: 1 }
        ]
    },
    jugadores: {
        title: "Quiz: Jugadores Famosos",
        questions: [
            { q: "¿Quién ganó el Balón de Oro en 2021?", options: ["Messi", "Lewandowski", "Modric", "Cristiano Ronaldo"], answer: 0 },
            { q: "¿Qué dorsal usa Mbappé en Francia?", options: ["7", "9", "10", "11"], answer: 2 }
        ]
    }
};

let currentQuiz = null;
let score = 0;

function startQuiz(id) {
    currentQuiz = quizzes[id];
    score = 0;

    document.getElementById("main").style.display = "none";
    document.getElementById("quiz").style.display = "block";

    document.getElementById("quiz-title").innerText = currentQuiz.title;

    const questionsDiv = document.getElementById("questions");
    questionsDiv.innerHTML = "";

    currentQuiz.questions.forEach((q, index) => {
        const div = document.createElement("div");
        div.classList.add("question");
        div.innerHTML = `<h3>${q.q}</h3>`;

        q.options.forEach((opt, i) => {
            const optDiv = document.createElement("div");
            optDiv.classList.add("option");
            optDiv.innerText = opt;
            optDiv.onclick = () => {
                if (i === q.answer) score++;
                optDiv.style.background = "#1f6feb";
            };

            div.appendChild(optDiv);
        });

        questionsDiv.appendChild(div);
    });
}

function finishQuiz() {
    const total = currentQuiz.questions.length;
    document.getElementById("result").innerText =
        `Tu puntuación: ${score} / ${total}`;
}
</script>

</body>
</html>
