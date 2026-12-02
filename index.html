Here is the complete HTML Jeopardy game for Chapter 6: The Muscular System,
built directly from your PowerPoint notes using the exact format, styling, and
interactive mechanics of your attached template (with complex graphs and tables
omitted so every question is clean and easy to read).

Save the code below as an .html file (for example,
HP_ch_6_Jeopardy_Muscular_System.html) and open it in any web browser to play.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Human Physiology: Muscular System Mastery</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #1a1a2e;
            color: #ffffff;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            overflow-x: hidden;
        }
        .game-title {
            color: #ffd700;
            font-size: 3em;
            text-align: center;
            margin-bottom: 10px;
            text-shadow: 2px 2px #000;
        }
        .score-display {
            font-size: 2em;
            color: #ffd700;
            margin-bottom: 20px;
            font-weight: bold;
        }
        .game-board {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 15px;
            width: 95vw;
            max-width: 1400px;
        }
        .category {
            color: white;
            padding: 15px;
            text-align: center;
            font-weight: bold;
            font-size: 1.1em;
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 70px;
            text-transform: uppercase;
            border: 3px solid;
        }
        .cat-0 { background-color: #2d5a27; border-color: #a2ffb3; } 
        .cat-1 { background-color: #1b4d3e; border-color: #a2ffb3; } 
        .cat-2 { background-color: #0f4c81; border-color: #a2ffb3; } 
        .cat-3 { background-color: #6a206a; border-color: #a2ffb3; } 
        .cat-4 { background-color: #7a6d00; border-color: #a2ffb3; } 
        .question-cell {
            background-color: #2a2a4a; 
            color: #ffffff;
            font-size: 2.5em;
            font-weight: bold;
            text-align: center;
            cursor: pointer;
            border: 2px solid #1a3d1a;
            border-radius: 15px;
            height: 100px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background 0.3s;
        }
        .question-cell:hover { background-color: #1a3d1a; }
        .question-cell.answered {
            background-color: #0a1a0a;
            color: #2a4a2a;
            cursor: not-allowed;
            border-color: #111;
            outline: none;
        }
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: #1a1a2e;
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        .modal-content {
            background-color: #0f250f; 
            padding: 40px;
            border-radius: 30px;
            width: 80vw; 
            height: 85vh;
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            border: 4px solid #a2ffb3;
            overflow-y: auto;
        }
        #questionText {
            font-size: 1.8vw; 
            font-weight: bold;
            margin-bottom: 40px; 
            line-height: 1.4;
            color: white;
            text-shadow: 2px 2px #000;
        }
        .eoc-figure {
            background-color: #e0f2f1;
            color: #333;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 50px; 
            font-family: 'Courier New', Courier, monospace;
            font-size: 1.1vw;
            text-align: left;
            border: 2px solid #a2ffb3;
            max-width: 90%;
        }
        .fig-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
            background: white;
        }
        .fig-table td, .fig-table th {
            border: 1px solid #333;
            padding: 8px;
            text-align: center;
        }
        .fig-table th { background: #ccc; }
        .options-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            width: 90%;
            justify-items: center;
            margin-top: 20px;
        }
        .option-btn {
            background-color: #2a2a4a; 
            color: #ffffff;
            border: 3px solid #ffd700;
            padding: 15px;
            font-size: 1.4vw;
            font-weight: bold;
            cursor: pointer;
            border-radius: 20px;
            transition: 0.2s;
            width: 100%;
            text-align: left;
        }
        #closeModal {
            margin-top: 30px;
            background-color: #660000;
            color: white;
            padding: 15px 30px;
            border: 3px solid white;
            cursor: pointer;
            font-size: 1.2em;
            font-weight: bold;
            border-radius: 15px;
            display: none;
        }
        #feedbackText {
            font-size: 2vw;
            font-weight: bold;
            margin-top: 15px;
            height: 40px; 
            text-transform: uppercase;
        }
        .final-btn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #a2ffb3;
            color: #000;
            padding: 15px 25px;
            font-weight: bold;
            font-size: 1.2em;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            box-shadow: 0 0 15px #a2ffb3;
        }
        .final-nav-container { display: flex; gap: 20px; margin-top: 30px; }
        .nav-btn { background-color: #a2ffb3; color: #000; padding: 10px 20px; font-weight: bold; border: none; border-radius: 5px; cursor: pointer; }
        .wager-input-group { display: flex; flex-direction: column; gap: 10px; align-items: center; margin-bottom: 20px; }
        .wager-input { padding: 10px; font-size: 1.2em; width: 120px; text-align: center; border-radius: 5px; border: 2px solid #a2ffb3; background-color: #0a1a0a; color: white; }
        .wager-input.error { border-color: red; background-color: #400; }
        .wager-prompt { font-size: 1.5em; font-weight: bold; margin-bottom: 10px; color: #a2ffb3; }
        .wager-limit { font-size: 1em; margin-bottom: 20px; font-style: italic; color: #ccc; }
    </style>
</head>
<body>
    <h1 class="game-title">Human Physiology: Muscular System Mastery</h1>
    <div class="score-display">Score: $<span id="score">0</span></div>
    
    <div class="game-board" id="gameBoard"></div>
    <button class="final-btn" onclick="startFinalSequence()">Final Jeopardy</button>
    <div class="modal" id="questionModal">
        <div class="modal-content">
            <div id="questionText"></div>
            <div id="figureArea"></div>
            <div class="options-grid" id="optionsGrid"></div>
            <button id="closeModal" onclick="closeModal()">RETURN TO BOARD</button>
            <div id="feedbackText"></div>
        </div>
    </div>
    <script>
        let currentScore = 0;
        const gameData = [
            {
                category: "Muscle Types & Wrappings 💪",
                questions: [
                    { v: 100, q: "Which muscle prefixes both mean 'muscle', and which prefix means 'flesh'?", figure: "", options: [{t:"myo and mys = muscle; sarco = flesh", c:true}, {t:"sarco and mys = muscle; myo = flesh", c:false}, {t:"endo and peri = muscle; epi = flesh", c:false}, {t:"myo and epi = muscle; sarco = bone", c:false}] },
                    { v: 200, q: "Which type of muscle has spindle-shaped cells, a single nucleus, no striations, and is found mainly in the walls of hollow organs?", figure: "", options: [{t:"Smooth muscle", c:true}, {t:"Skeletal muscle", c:false}, {t:"Cardiac muscle", c:false}, {t:"Voluntary muscle", c:false}] },
                    { v: 300, q: "Cardiac muscle cells are striated, involuntary, found only in the heart, and are joined to one another at what specialized structure?", figure: "", options: [{t:"Intercalated disc", c:true}, {t:"Synaptic cleft", c:false}, {t:"Aponeurosis", c:false}, {t:"Motor unit", c:false}] },
                    { v: 400, q: "Which connective tissue wrapping surrounds a fascicle (a bundle of muscle fibers), and which covers the entire skeletal muscle?", figure: "", options: [{t:"Perimysium (fascicle); Epimysium (entire muscle)", c:true}, {t:"Endomysium (fascicle); Fascia (entire muscle)", c:false}, {t:"Epimysium (fascicle); Perimysium (entire muscle)", c:false}, {t:"Fascia (fascicle); Endomysium (entire muscle)", c:false}] },
                    { v: 500, q: "When epimysium blends into a connective tissue attachment, what do we call a cord-like attachment versus a sheet-like attachment?", figure: "", options: [{t:"Tendon (cord-like); Aponeurosis (sheet-like)", c:true}, {t:"Ligament (cord-like); Fascia (sheet-like)", c:false}, {t:"Aponeurosis (cord-like); Tendon (sheet-like)", c:false}, {t:"Fascia (cord-like); Endomysium (sheet-like)", c:false}] }
                ]
            },
            {
                category: "Microscopic Anatomy 🔬",
                questions: [
                    { v: 100, q: "What is the specialized plasma membrane of a muscle fiber (muscle cell) called?", figure: "", options: [{t:"Sarcolemma", c:true}, {t:"Sarcoplasmic reticulum", c:false}, {t:"Myofibril", c:false}, {t:"Endomysium", c:false}] },
                    { v: 200, q: "What is the basic contractile unit of a skeletal muscle fiber?", figure: "", options: [{t:"Sarcomere", c:true}, {t:"Fascicle", c:false}, {t:"Cross bridge", c:false}, {t:"Sarcolemma", c:false}] },
                    { v: 300, q: "Aligned myofibrils give skeletal muscle distinct banding patterns. Which band is the light band, and which is the dark band?", figure: "", options: [{t:"I band = light; A band = dark", c:true}, {t:"A band = light; I band = dark", c:false}, {t:"Z band = light; M band = dark", c:false}, {t:"H band = light; I band = dark", c:false}] },
                    { v: 400, q: "In the sarcomere, thick filaments are composed of which protein (which also has ATPase enzymes), and thin filaments are composed of which protein?", figure: "", options: [{t:"Thick = myosin; Thin = actin", c:true}, {t:"Thick = actin; Thin = myosin", c:false}, {t:"Thick = collagen; Thin = elastin", c:false}, {t:"Thick = creatine; Thin = acetylcholine", c:false}] },
                    { v: 500, q: "Where are the multiple nuclei located inside a skeletal muscle fiber, and what are the extensions on myosin filaments called?", figure: "", options: [{t:"Just beneath the sarcolemma; heads (cross bridges)", c:true}, {t:"In the center of the sarcomere; I bands", c:false}, {t:"Inside the sarcoplasmic reticulum; myofibrils", c:false}, {t:"Outside the endomysium; synaptic clefts", c:false}] }
                ]
            },
            {
                category: "Nerves & Contraction ⚡",
                questions: [
                    { v: 100, q: "Which two special properties of skeletal muscle cells refer to the ability to receive/respond to a stimulus and the ability to shorten?", figure: "", options: [{t:"Irritability and contractility", c:true}, {t:"Elasticity and tone", c:false}, {t:"Excitability and fatigue", c:false}, {t:"Flexion and extension", c:false}] },
                    { v: 200, q: "What is a 'motor unit', and what fills the gap (synaptic cleft) at the neuromuscular junction?", figure: "", options: [{t:"One neuron + the muscle cells it stimulates; interstitial fluid", c:true}, {t:"One muscle fiber + two bones; synovial fluid", c:false}, {t:"All fibers in a muscle; blood plasma", c:false}, {t:"A tendon and ligament; lactic acid", c:false}] },
                    { v: 300, q: "Which neurotransmitter stimulates skeletal muscle, and which ion rushes into the cell to generate an action potential?", figure: "", options: [{t:"Acetylcholine; Sodium (Na+)", c:true}, {t:"Dopamine; Potassium (K+)", c:false}, {t:"Adrenaline; Iron (Fe2+)", c:false}, {t:"Serotonin; Chloride (Cl-)", c:false}] },
                    { v: 400, q: "According to the Sliding Filament Theory, what happens after a nerve activates the muscle fiber?", figure: "", options: [{t:"Myosin heads attach to binding sites on actin and slide past it, shortening the muscle", c:true}, {t:"Actin filaments dissolve so myosin filaments can stretch longer", c:false}, {t:"The sarcolemma shrinks while filaments stay completely still", c:false}, {t:"Sodium pushes myosin heads away from the thin filaments", c:false}] },
                    { v: 500, q: "Individual muscle fiber contraction is 'all or none.' How does a whole skeletal muscle produce greater force or reach tetanus?", figure: "", options: [{t:"By stimulating more muscle fibers for greater tension, and rapid stimuli for constant contraction (tetanus)", c:true}, {t:"By making individual fibers contract halfway during weak tasks", c:false}, {t:"By switching skeletal muscle into smooth muscle mode", c:false}, {t:"By releasing less acetylcholine for stronger contractions", c:false}] }
                ]
            },
            {
                category: "Energy, Fatigue & Movement 🏃",
                questions: [
                    { v: 100, q: "Stored ATP in muscles only lasts 4–6 seconds. What high-energy molecule transfers energy to ADP to regenerate ATP for about 20 seconds?", figure: "", options: [{t:"Creatine phosphate (CP)", c:true}, {t:"Lactic acid", c:false}, {t:"Pyruvic acid", c:false}, {t:"Acetylcholine", c:false}] },
                    { v: 200, q: "Which energy pathway breaks down glucose WITHOUT oxygen, runs fast, requires huge amounts of glucose, and produces lactic acid?", figure: "", options: [{t:"Anaerobic glycolysis", c:true}, {t:"Aerobic respiration", c:false}, {t:"Direct phosphorylation", c:false}, {t:"Isometric contraction", c:false}] },
                    { v: 300, q: "What is the common cause of muscle fatigue, and why must oxygen be 'repaid' to the tissue afterward?", figure: "", options: [{t:"Oxygen debt; oxygen is required to get rid of accumulated lactic acid", c:true}, {t:"Too much ATP; oxygen breaks down excess myosin", c:false}, {t:"Excess sodium; oxygen flushes out muscle tone", c:false}, {t:"Aerobic respiration; oxygen creates more lactic acid", c:false}] },
                    { v: 400, q: "What is the difference between an isotonic contraction and an isometric contraction?", figure: "", options: [{t:"Isotonic: myofilaments slide and muscle shortens; Isometric: tension increases but muscle cannot shorten", c:true}, {t:"Isotonic: muscle cannot shorten; Isometric: muscle shortens rapidly", c:false}, {t:"Isotonic: requires no ATP; Isometric: happens only in smooth muscle", c:false}, {t:"Isotonic: occurs only during sleep; Isometric: occurs only during running", c:false}] },
                    { v: 500, q: "Moving a leg away from the midline is called abduction. What do we call moving it toward the midline, and what is a cone-shaped movement where the distal end moves in a circle?", figure: "", options: [{t:"Adduction and circumduction", c:true}, {t:"Flexion and extension", c:false}, {t:"Rotation and flexion", c:false}, {t:"Extension and rotation", c:false}] }
                ]
            },
            {
                category: "Roles, Naming & Disorders 🩺",
                questions: [
                    { v: 100, q: "In body movement, what do we call the muscle with major responsibility for a movement versus the muscle that opposes or reverses it?", figure: "", options: [{t:"Prime mover and antagonist", c:true}, {t:"Synergist and origin", c:false}, {t:"Antagonist and insertion", c:false}, {t:"Origin and synergist", c:false}] },
                    { v: 200, q: "Skeletal muscles are often named by direction, size, or shape. What do the terms 'rectus', 'maximus', and 'deltoid' tell you?", figure: "", options: [{t:"Straight fibers, largest size, and triangular shape", c:true}, {t:"Curved fibers, smallest size, and circular shape", c:false}, {t:"Three heads, attached to sternum, and flexes a bone", c:false}, {t:"Located on temple, fast action, and smooth texture", c:false}] },
                    { v: 300, q: "Why is the 'triceps' muscle named triceps, and how is a 'flexor' or 'extensor' muscle named?", figure: "", options: [{t:"Triceps = three origins (heads); flexor/extensor = named for its action", c:true}, {t:"Triceps = triangular shape; flexor/extensor = named for its bone location", c:false}, {t:"Triceps = three insertions; flexor/extensor = named for fiber direction", c:false}, {t:"Triceps = third largest; flexor/extensor = named for relative size", c:false}] },
                    { v: 400, q: "In inherited Muscular Dystrophy (like Duchenne MD), muscles appear enlarged due to fat and connective tissue while fibers atrophy. What is specifically lacking in Duchenne MD?", figure: "", options: [{t:"A protein needed to maintain the sarcolemma", c:true}, {t:"Acetylcholine receptors at the neuromuscular junction", c:false}, {t:"Myosin heads inside the sarcomere", c:false}, {t:"Creatine phosphate in the mitochondria", c:false}] },
                    { v: 500, q: "Which muscular disorder causes progressive muscle weakness due to a shortage of acetylcholine receptors?", figure: "", options: [{t:"Myasthenia Gravis", c:true}, {t:"Duchenne Muscular Dystrophy", c:false}, {t:"Tetanus", c:false}, {t:"Oxygen debt", c:false}] }
                ]
            }
        ];

        function initBoard() {
            const board = document.getElementById('gameBoard');
            if (!board) return;
            
            board.innerHTML = ''; // Clear board
            // Create Category Headers
            gameData.forEach((cat, index) => {
                const div = document.createElement('div');
                div.className = `category cat-${index}`;
                div.textContent = cat.category;
                board.appendChild(div);
            });
            // Create Question Cells
            for (let i = 0; i < 5; i++) {
                gameData.forEach((cat) => {
                    const qData = cat.questions[i];
                    const div = document.createElement('div');
                    div.className = 'question-cell';
                    div.textContent = `$${qData.v}`;
                    div.onclick = () => openQuestion(qData, div);
                    board.appendChild(div);
                });
            }
        }

        function openQuestion(data, element) {
            if (element.classList.contains('answered')) return;
            document.getElementById('questionText').textContent = data.q;
            document.getElementById('feedbackText').textContent = ""; 
            document.getElementById('figureArea').innerHTML = data.figure;
            const grid = document.getElementById('optionsGrid');
            grid.innerHTML = '';
            
            const shuffled = [...data.options].sort(() => Math.random() - 0.5);
            shuffled.forEach(optObj => {
                const btn = document.createElement('button');
                btn.className = 'option-btn';
                btn.textContent = optObj.t;
                btn.isCorrect = optObj.c; 
                btn.onclick = () => {
                    const allBtns = document.querySelectorAll('.option-btn');
                    allBtns.forEach(b => b.style.pointerEvents = 'none');
                    allBtns.forEach(b => {
                        if (b.isCorrect === true) {
                            b.style.backgroundColor = "#006400"; 
                            b.style.borderColor = "#00FF00";
                            b.style.color = "white";
                            b.style.boxShadow = "0 0 30px #00FF00";
                        }
                    });
                    const feedback = document.getElementById('feedbackText');
                    if (btn.isCorrect === true) {
                        currentScore += data.v;
                        feedback.textContent = `Correct! +$${data.v}`;
                        feedback.style.color = "#00FF00";
                    } else {
                        btn.style.backgroundColor = "#8B0000";
                        btn.style.borderColor = "#FF0000";
                        btn.style.color = "white";
                        currentScore -= data.v;
                        feedback.textContent = `Incorrect! -$${data.v}`;
                        feedback.style.color = "#FF0000";
                    }
                    document.getElementById('score').textContent = currentScore;
                    element.classList.add('answered');
                    document.getElementById('closeModal').style.display = 'block';
                };
                grid.appendChild(btn);
            });
            document.getElementById('questionModal').style.display = 'flex';
            document.getElementById('closeModal').style.display = 'none';
        }

        function closeModal() { document.getElementById('questionModal').style.display = 'none'; }

        let finalStep = 1;
        function startFinalSequence() { finalStep = 1; showFinalPage(); }

        function showFinalPage() {
            const modal = document.getElementById('questionModal');
            const text = document.getElementById('questionText');
            const grid = document.getElementById('optionsGrid');
            const feedback = document.getElementById('feedbackText');
            const figArea = document.getElementById('figureArea');
            
            modal.style.display = 'flex';
            grid.innerHTML = '';
            figArea.innerHTML = '';
            feedback.textContent = '';
            document.getElementById('closeModal').style.display = 'none';

            if (finalStep === 1) {
                let maxWager = Math.max(0, currentScore);
                text.textContent = "FINAL JEOPARDY: WAGER PHASE";
                grid.innerHTML = `
                    <div class="wager-prompt">How much do you want to wager?</div>
                    <div class="wager-limit">Max allowed: $${maxWager} (Current Score: $${currentScore})</div>
                    <div class="wager-input-group">
                        <label>Team 1 Wager:</label>
                        <input type="number" id="wager1" class="wager-input" value="0" oninput="validateWager(this)">
                        <label>Team 2 Wager:</label>
                        <input type="number" id="wager2" class="wager-input" value="0" oninput="validateWager(this)">
                    </div>
                    <div class="final-nav-container">
                        <button class="nav-btn" onclick="closeModal()">BACK TO BOARD</button>
                        <button class="nav-btn" onclick="nextFinalStep()">VIEW QUESTION ></button>
                    </div>
                `;
            } else if (finalStep === 2) {
                text.textContent = "FINAL QUESTION: Explain the four steps/pathways skeletal muscles use to get energy during intense exercise (from the first few seconds to prolonged activity), why muscle fatigue happens, and four benefits of regular exercise on skeletal muscles.";
                grid.innerHTML = `<div class="final-nav-container"><button class="nav-btn" onclick="prevFinalStep()">< PREVIOUS</button><button class="nav-btn" onclick="nextFinalStep()">REVEAL ANALYSIS ></button></div>`;
            } else if (finalStep === 3) {
                text.textContent = "FINAL ANALYSIS";
                grid.innerHTML = `<div style="font-size: 1.4vw; color: #a2ffb3; margin-bottom: 20px; text-align: left; line-height: 1.6;"><b style="color: white;">Analysis:</b> Muscles first use stored ATP (4–6 seconds), then direct phosphorylation from creatine phosphate (about 20 seconds), followed by fast anaerobic glycolysis (producing lactic acid without oxygen), and finally aerobic respiration in the mitochondria using continuous oxygen. Muscle fatigue occurs mainly from oxygen debt—accumulated lactic acid increasing acidity plus a lack of ATP—requiring oxygen afterward to clear the lactic acid. Regular exercise increases muscle size, strength, efficiency, and fatigue resistance.</div><div class="final-nav-container"><button class="nav-btn" onclick="prevFinalStep()">< PREVIOUS</button><button class="nav-btn" onclick="closeModal()">EXIT GAME</button></div>`;
            }
        }

        function validateWager(input) { 
            let maxWager = Math.max(0, currentScore);
            let val = parseInt(input.value);
            if (isNaN(val) || val < 0 || val > maxWager) input.classList.add('error'); else input.classList.remove('error'); 
        }

        function nextFinalStep() {
            if (finalStep === 1) {
                let maxWager = Math.max(0, currentScore);
                const w1 = document.getElementById('wager1');
                const w2 = document.getElementById('wager2');
                let v1 = parseInt(w1.value);
                let v2 = parseInt(w2.value);
                if (isNaN(v1) || isNaN(v2) || v1 < 0 || v2 < 0 || v1 > maxWager || v2 > maxWager) { 
                    alert("Wagers must be between $0 and $" + maxWager + "!"); 
                    return; 
                }
            }
            if (finalStep < 3) { finalStep++; showFinalPage(); } 
        }

        function prevFinalStep() { if (finalStep > 1) { finalStep--; showFinalPage(); } }

        // Initialize the board on load
        window.onload = initBoard;
    </script>
</body>
</html>

What's Included:

  - 5 Categories ($100–$500 each, 25 questions total):
    1.  Muscle Types & Wrappings (prefixes, smooth vs. cardiac vs. skeletal,
        endomysium/perimysium/epimysium, tendons vs. aponeuroses)
    2.  Microscopic Anatomy (sarcolemma, sarcomere, A/I bands, actin & myosin,
        cross bridges & nuclei)
    3.  Nerves & Contraction (irritability/contractility, motor units,
        acetylcholine & Na+, Sliding Filament Theory, all-or-none vs. tetanus)
    4.  Energy, Fatigue & Movement (ATP, creatine phosphate, anaerobic
        glycolysis, oxygen debt, isotonic vs. isometric, body movements)
    5.  Roles, Naming & Disorders (prime mover/antagonist, muscle naming rules,
        Muscular Dystrophy / Duchenne MD, Myasthenia Gravis)
  - Final Jeopardy: Wager phase, open-ended synthesis question on muscle energy
    pathways/fatigue/exercise benefits, and a full answer analysis screen.
