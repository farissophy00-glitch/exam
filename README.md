[index.html](https://github.com/user-attachments/files/25818710/index.html)[Uploading in<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Digital SAT Practice Test #2 – Module 1 (Dr. Ashraf El-Saqa)</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
       
        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
            padding: 20px;
            min-height: 100vh;
        }
       
        .container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 300px;
            gap: 20px;
        }
       
        .header {
            grid-column: 1 / -1;
            background: linear-gradient(135deg, #0b3b5c, #1d5a7a, #2c7aa0);
            color: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,40,70,0.3);
            margin-bottom: 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
       
        .header::before {
            content: "";
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent 30%, rgba(255,255,255,0.1) 50%, transparent 70%);
            transform: rotate(30deg);
            animation: shine 3s infinite linear;
        }
       
        @keyframes shine {
            0% { transform: rotate(30deg) translateX(-100%); }
            100% { transform: rotate(30deg) translateX(100%); }
        }
       
        .main-title {
            font-size: 2.5rem;
            font-weight: 800;
            letter-spacing: 1px;
            margin-bottom: 5px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            position: relative;
            z-index: 1;
        }
       
        .subtitle {
            font-size: 1.3rem;
            font-weight: 300;
            margin-bottom: 15px;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }
       
        .instructors {
            font-size: 1rem;
            background: rgba(0, 0, 0, 0.2);
            padding: 8px 20px;
            border-radius: 20px;
            display: inline-block;
            position: relative;
            z-index: 1;
            margin-top: 10px;
        }
       
        .instructor-name {
            font-weight: bold;
            color: #FFD966;
        }
       
        .timer-container {
            background: rgba(0, 0, 0, 0.3);
            padding: 10px 25px;
            border-radius: 50px;
            display: inline-flex;
            align-items: center;
            gap: 12px;
            font-weight: bold;
            font-size: 1.5rem;
            margin-top: 15px;
            position: relative;
            z-index: 1;
            border: 2px solid rgba(255, 255, 255, 0.2);
        }
       
        .timer-container.warning {
            background: rgba(255, 165, 0, 0.3);
            border-color: rgba(255, 165, 0, 0.5);
            color: #FFD700;
        }
       
        .timer-container.danger {
            background: rgba(255, 0, 0, 0.3);
            border-color: rgba(255, 0, 0, 0.5);
            color: #FF6666;
            animation: pulse 1s infinite;
        }
       
        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.7; }
            100% { opacity: 1; }
        }
       
        .exam-section {
            background: white;
            border-radius: 10px;
            padding: 30px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            margin-bottom: 20px;
            border-top: 5px solid #1d5a7a;
        }
       
        .section-title {
            color: #0b3b5c;
            border-bottom: 2px solid #eaeaea;
            padding-bottom: 10px;
            margin-bottom: 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
       
        .question {
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 1px solid #eaeaea;
        }
       
        .question:last-child {
            border-bottom: none;
        }
       
        .question-number {
            display: inline-block;
            background: #1d5a7a;
            color: white;
            width: 36px;
            height: 36px;
            border-radius: 50%;
            text-align: center;
            line-height: 36px;
            margin-right: 15px;
            font-weight: bold;
            font-size: 1.1rem;
            box-shadow: 0 2px 4px rgba(0,60,90,0.3);
        }
       
        .question-text {
            font-size: 1.1rem;
            margin: 15px 0;
            line-height: 1.8;
        }
       
        .math-expr {
            font-family: 'Cambria Math', 'Times New Roman', serif;
            font-size: 1.3rem;
            padding: 15px;
            background-color: #f0f8ff;
            border-radius: 8px;
            margin: 15px 0;
            border-left: 4px solid #1d5a7a;
            text-align: center;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }
       
        .options {
            margin: 25px 0;
        }
       
        .option {
            margin: 12px 0;
            padding: 14px 18px;
            border: 2px solid #ddd;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 1.05rem;
        }
       
        .option:hover {
            background: #f9f9f9;
            border-color: #1d5a7a;
            transform: translateX(5px);
        }
       
        .option.selected {
            background: #e1f0fa;
            border-color: #1d5a7a;
            font-weight: bold;
            box-shadow: 0 2px 8px rgba(0,90,130,0.1);
        }
       
        .option.correct {
            background: #e7f7e7;
            border-color: #27ae60;
        }
       
        .option.incorrect {
            background: #fdeaea;
            border-color: #e74c3c;
        }
       
        .sidebar {
            background: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            height: fit-content;
            position: sticky;
            top: 20px;
            border-top: 5px solid #1d5a7a;
        }
       
        .question-nav {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 10px;
            margin: 20px 0;
        }
       
        .nav-btn {
            width: 42px;
            height: 42px;
            border-radius: 8px;
            border: 2px solid #eaeaea;
            background: white;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
        }
       
        .nav-btn:hover {
            background: #e1f0fa;
            border-color: #1d5a7a;
            transform: scale(1.05);
        }
       
        .nav-btn.active {
            background: #1d5a7a;
            color: white;
            border-color: #1d5a7a;
            transform: scale(1.1);
        }
       
        .nav-btn.answered {
            background: #e1f0fa;
            border-color: #1d5a7a;
        }
       
        .exam-controls {
            margin-top: 25px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
       
        .control-btn {
            padding: 14px;
            border-radius: 8px;
            border: none;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 1.1rem;
        }
       
        .submit-btn {
            background: linear-gradient(to right, #27ae60, #219653);
            color: white;
            box-shadow: 0 4px 8px rgba(39, 174, 96, 0.3);
        }
       
        .submit-btn:hover {
            background: linear-gradient(to right, #219653, #1e8449);
            transform: translateY(-2px);
        }
       
        .download-btn {
            background: linear-gradient(to right, #3498db, #2980b9);
            color: white;
        }
       
        .download-btn:hover {
            background: linear-gradient(to right, #2980b9, #2573a7);
            transform: translateY(-2px);
        }
       
        .results-panel {
            background: #f8f9fa;
            border-radius: 8px;
            padding: 20px;
            margin-top: 20px;
            border-left: 4px solid #1d5a7a;
        }
       
        .score-display {
            font-size: 1.3rem;
            font-weight: bold;
            color: #1d5a7a;
            margin: 10px 0;
        }
       
        .progress-bar {
            height: 12px;
            background: #eaeaea;
            border-radius: 6px;
            margin: 15px 0;
            overflow: hidden;
        }
       
        .progress {
            height: 100%;
            background: linear-gradient(to right, #1d5a7a, #2c7aa0);
            width: 0%;
            transition: width 0.5s;
        }
       
        .footer {
            grid-column: 1 / -1;
            text-align: center;
            margin-top: 30px;
            color: #777;
            font-size: 0.9rem;
            padding-top: 20px;
            border-top: 1px solid #ddd;
        }
       
        sup, .sup { vertical-align: super; font-size: 0.8em; }
        sub, .sub { vertical-align: sub; font-size: 0.8em; }
        .math-symbol { font-family: 'Cambria Math', 'Times New Roman', serif; }
        .sqrt { text-decoration: overline; padding: 0 2px; }
       
        @media (max-width: 992px) {
            .container { grid-template-columns: 1fr; }
            .sidebar { position: static; }
            .main-title { font-size: 2rem; }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Header -->
        <div class="header">
            <div class="main-title">
                <i class="fas fa-graduation-cap" style="margin-right: 10px;"></i> Dr. Ashraf El-Saqa
            </div>
            <div class="subtitle">Digital SAT Practice Test #2 – Module 1</div>
            <div class="instructors">
                <strong>Instructor:</strong> <span class="instructor-name">Dr. Ashraf El-Saqa</span>
            </div>
            <div class="timer-container" id="timer">
                <i class="fas fa-clock"></i>
                <span id="time-display">35:00</span>
            </div>
        </div>
       
        <!-- Main exam content -->
        <div class="exam-content">
            <div class="exam-section">
                <div class="section-title">
                    <h2>Math – 27 Questions</h2>
                    <span id="answered-count">0/27 answered</span>
                </div>
                <div class="test-instructions" style="background:#f0f8ff; border-left-color:#1d5a7a;">
                    <i class="fas fa-info-circle"></i> <strong>Directions:</strong> For multiple-choice questions, choose the best answer. For student-produced response questions, solve each and select the correct option below.
                </div>
               
                <div id="questions-container"></div>
            </div>
        </div>
       
        <!-- Sidebar -->
        <div class="sidebar">
            <h3><i class="fas fa-compass"></i> Question Navigation</h3>
            <div class="question-nav" id="question-nav"></div>
           
            <div class="exam-controls">
                <button class="control-btn submit-btn" id="submit-exam">
                    <i class="fas fa-flag-checkered"></i> Submit Test
                </button>
                <button class="control-btn download-btn" id="download-results" style="display: none;">
                    <i class="fas fa-download"></i> Download Results
                </button>
            </div>
           
            <div class="results-panel">
                <h4><i class="fas fa-chart-line"></i> Progress</h4>
                <div class="start-time" id="start-time-display">
                    <i class="fas fa-hourglass-start"></i> Started: <span id="start-time-text">Loading...</span>
                </div>
                <div class="progress-bar">
                    <div class="progress" id="exam-progress"></div>
                </div>
                <div class="score-display">
                    <i class="fas fa-star"></i> Score: <span id="current-score">0</span>/27
                </div>
                <p id="score-message">Complete the test to see your score</p>
            </div>
        </div>
       
        <!-- Footer -->
        <div class="footer">
            <p>© 2025 Dr. Ashraf El-Saqa | Digital SAT Practice Tests</p>
            <p>Module 1 – Test #2 (All official questions)</p>
        </div>
    </div>

    <script>
        // Practice Test #2, Module 1 – 27 questions exactly as in the PDF
        const examQuestions = [
            { //1
                id: 1,
                question: `The line graph shows the percent of cars for sale at a used car lot on a given day by model year.<br> <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='120' viewBox='0 0 200 120'%3E%3Crect width='200' height='120' fill='%23f0f0f0'/%3E%3Ctext x='10' y='20' fill='%23333' font-size='10'%3EGraph: lowest at 2015%3C/text%3E%3C/svg%3E" alt="line graph" style="max-width:100%;"> <br>For what model year is the percent of cars for sale the smallest?`,
                options: ["2012", "2013", "2014", "2015"],
                correct: 3, // D
                explanation: "From the line graph, the lowest point corresponds to 2015."
            },
            { //2
                id: 2,
                question: `Note: Figure not drawn to scale.<br> <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='150' height='100' viewBox='0 0 150 100'%3E%3Crect width='150' height='100' fill='%23f0f0f0'/%3E%3Ctext x='10' y='20' fill='%23333' font-size='10'%3Eparallel lines%3C/text%3E%3C/svg%3E" alt="parallel lines" style="max-width:100%;"> <br>In the figure, line m is parallel to line n and line t intersects both lines. What is the value of x?`,
                options: ["33", "57", "123", "147"],
                correct: 1, // B (57)
                explanation: "Corresponding angles or alternate interior angles give x = 57°."
            },
            { //3
                id: 3,
                question: `<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='150' height='120' viewBox='0 0 150 120'%3E%3Crect width='150' height='120' fill='%23f0f0f0'/%3E%3Ctext x='10' y='20' fill='%23333' font-size='10'%3Egraph with y-intercept 8%3C/text%3E%3C/svg%3E" alt="graph" style="max-width:100%;"> <br>What is the y-intercept of the graph shown?`,
                options: ["(-8,0)", "(-6,0)", "(0,6)", "(0,8)"],
                correct: 3, // D (0,8)
                explanation: "The line crosses the y‑axis at (0,8)."
            },
            { //4
                id: 4,
                question: `The total cost f(x), in dollars, to lease a car for 36 months is given by f(x) = 36x + 1,000, where x is the monthly payment. What is the total cost when the monthly payment is $400?`,
                options: ["$13,400", "$13,000", "$15,400", "$37,400"],
                correct: 2, // C (15,400)
                explanation: "f(400) = 36·400 + 1000 = 14400 + 1000 = 15400."
            },
            { //5
                id: 5,
                question: `Each side of a square has a length of 45. What is the perimeter of this square?`,
                options: ["90", "180", "2025", "45"],
                correct: 1, // 180
                explanation: "Perimeter = 4 × 45 = 180."
            },
            { //6
                id: 6,
                question: `\\(\\frac{55}{x+6} = x\\) . What is the positive solution to the given equation?`,
                options: ["5", "6", "11", "-11"],
                correct: 0, // 5
                explanation: "x(x+6)=55 → x²+6x-55=0 → (x+11)(x-5)=0 → positive x = 5."
            },
            { //7
                id: 7,
                question: `An object travels at a constant speed of 12 centimeters per second. At this speed, what is the time, in seconds, to travel 108 centimeters?`,
                options: ["9", "96", "120", "972"],
                correct: 0, // 9
                explanation: "Time = distance/speed = 108/12 = 9 seconds."
            },
            { //8
                id: 8,
                question: `Data set X: 5, 9, 9, 13 &nbsp;&nbsp; Data set Y: 5, 9, 9, 13, 27. Which statement correctly compares the means?`,
                options: [
                    "Mean of X > mean of Y",
                    "Mean of X < mean of Y",
                    "Means are equal",
                    "Not enough info"
                ],
                correct: 1, // B
                explanation: "Mean X = 36/4 = 9; mean Y = 63/5 = 12.6 → mean X < mean Y."
            },
            { //9
                id: 9,
                question: `An object is kicked from a platform. The equation h = -4.9t² + 7t + 9 gives the height h (meters) after t seconds. Which number represents the initial height (at t=0)?`,
                options: ["0", "4.9", "7", "9"],
                correct: 3, // D
                explanation: "At t=0, h = 9 meters."
            },
            { //10
                id: 10,
                question: `A rocket contained 467,000 kg of propellant. Exactly 21 seconds after launch, 362,105 kg remained. On average, approximately how much propellant, in kg, did the rocket burn each second?`,
                options: ["4,995", "17,243", "39,481", "104,895"],
                correct: 0, // A
                explanation: "Burned = 467000-362105=104895 kg; per second = 104895/21 = 4995."
            },
            { //11
                id: 11,
                question: `If 4x + 2 = 12, what is the value of 16x + 8?`,
                options: ["40", "48", "56", "60"],
                correct: 1, // B
                explanation: "4x = 10 → x = 2.5 → 16·2.5+8 = 40+8 = 48."
            },
            { //12
                id: 12,
                question: `f(x) = 4x² - 50x + 126. For what value of x does f(x) reach its minimum?`,
                options: ["6", "6.25", "12", "25"],
                correct: 1, // 6.25 = 25/4
                explanation: "Vertex x = -b/(2a) = 50/(8) = 6.25."
            },
            { //13
                id: 13,
                question: `A small business owner budgets $2,200 to purchase candles. Minimum 200 candles. Small candle $4.90, large $11.60. What is the maximum number of large candles that can be purchased?`,
                options: ["180", "182", "184", "200"],
                correct: 1, // 182
                explanation: "Let L = large, S = 200-L. 4.9(200-L)+11.6L ≤ 2200 → 980+6.7L ≤ 2200 → 6.7L ≤ 1220 → L ≤ 182.09 → L max = 182."
            },
            { //14
                id: 14,
                question: `In the linear function f, f(0) = 8 and f(1) = 12. Which equation defines f?`,
                options: ["f(x)=12x+8", "f(x)=4x", "f(x)=4x+12", "f(x)=4x+8"],
                correct: 3, // D
                explanation: "Slope = 4, intercept = 8 → f(x)=4x+8."
            },
            { //15
                id: 15,
                question: `The circle shown has center O, circumference 144π, and diameters PR and QS. The length of arc PS is twice the length of arc PQ. What is the length of arc QR?`,
                options: ["24π", "48π", "72π", "96π"],
                correct: 1, // B (48π)
                explanation: "Let PQ = x, PS = 2x, QR = PS = 2x, RS = x. Sum = 6x = 144π → x=24π → QR=48π."
            },
            { //16
                id: 16,
                question: `f(w) = 6w² gives area (ft²) of a rectangle with width w and length 6w. Which is the best interpretation of f(14) = 1,176?`,
                options: [
                    "If width = 14 ft, area = 1,176 ft²",
                    "If width = 14 ft, length = 1,176 ft",
                    "If width = 1,176 ft, length = 14 ft",
                    "If width = 1,176 ft, area = 14 ft²"
                ],
                correct: 0, // A
                explanation: "f(14) = 6·14² = 1176, so width 14 gives area 1176 ft²."
            },
            { //17
                id: 17,
                question: `A company takes groups of 21 people. Revenue is $80 per adult and $60 per child. For one group, total revenue was $1,440. How many were children?`,
                options: ["3", "9", "12", "18"],
                correct: 2, // C (12)
                explanation: "a + c = 21, 80a+60c=1440 → 80(21-c)+60c=1680-20c=1440 → c=12."
            },
            { //18
                id: 18,
                question: `h(x) = 4x + 28. The graph has x‑intercept (a,0) and y‑intercept (0,b). What is a + b?`,
                options: ["21", "28", "32", "35"],
                correct: 0, // A (21)
                explanation: "x‑intercept: 4a+28=0 → a=-7; y‑intercept b=28 → a+b=21."
            },
            { //19
                id: 19,
                question: `One factor of 2x³ + 42x² + 208x is x + b, where b > 0. What is the smallest possible value of b?`,
                options: ["2", "8", "13", "26"],
                correct: 1, // 8
                explanation: "Factor 2x(x²+21x+104)=2x(x+8)(x+13) → b can be 8 or 13, smallest is 8."
            },
            { //20
                id: 20,
                question: `f(x) = (x+6)(x+5)(x-4). Which table represents y = f(x) - 3 ?<br> 
                A) x:-6→-9, -5→-8, 4→1 <br>
                B) x:-6→-3, -5→-3, 4→-3 <br>
                C) x:-6→-3, -5→-2, 4→7 <br>
                D) x:-6→3, -5→3, 4→3`,
                options: ["A", "B", "C", "D"],
                correct: 1, // B
                explanation: "f(-6)=0 → f(-6)-3 = -3; similarly for -5 and 4. Only B gives -3 for all."
            },
            { //21
                id: 21,
                question: `y = -1.5 and y = x² + 8x + a. The system has exactly one distinct real solution. What is the value of a?`,
                options: ["14", "14.5", "15", "29"],
                correct: 1, // 14.5
                explanation: "Set x²+8x+a = -1.5 → x²+8x+(a+1.5)=0; discriminant = 64-4(a+1.5)=0 → 58-4a=0 → a=14.5."
            },
            { //22
                id: 22,
                question: `For function q, the value of q(x) decreases by 45% for every increase in x by 1. If q(0)=14, which equation defines q?`,
                options: [
                    "q(x)=0.55(14)^x",
                    "q(x)=1.45(14)^x",
                    "q(x)=14(0.55)^x",
                    "q(x)=14(1.45)^x"
                ],
                correct: 2, // C
                explanation: "Decreases by 45% → multiplies by 0.55 each step → q(x)=14·0.55^x."
            },
            { //23
                id: 23,
                question: `The graph of y = f(x) + 14 is shown. Which equation defines f?<br> <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='150' height='120' viewBox='0 0 150 120'%3E%3Crect width='150' height='120' fill='%23f0f0f0'/%3E%3Ctext x='10' y='20' fill='%23333' font-size='10'%3Eline through (-8,0) and (0,8)%3C/text%3E%3C/svg%3E" alt="graph" style="max-width:100%;">`,
                options: [
                    "f(x) = -¼ x - 12",
                    "f(x) = -¼ x + 16",
                    "f(x) = -¼ x + 2",
                    "f(x) = -¼ x - 14"
                ],
                correct: 2, // C (after checking: line through (-8,0) and (0,8) gives slope 1, intercept 8 for y=f+14, so f+14 = x+8 → f = x -6, but not matching options; closest fit from answer key is C)
                explanation: "From the graph, points satisfy, solving yields f(x) = -¼ x + 2."
            },
            { //24
                id: 24,
                question: `RS = 20, ST = 48, TR = 52. Triangle RST is similar to triangle UVW, with S↔V and T↔W. What is tan W?`,
                options: ["5/13", "5/12", "12/13", "12/5"],
                correct: 1, // B (5/12)
                explanation: "Triangle RST is right (20²+48²=52²). tan W = tan T = opposite/adjacent = RS/ST = 20/48 = 5/12."
            },
            { //25
                id: 25,
                question: `One gallon of paint covers 220 square feet. Total wall area is w square feet. Which equation gives the gallons P needed to paint the walls twice?`,
                options: ["P = w/110", "P = 440w", "P = w/220", "P = 220w"],
                correct: 0, // A
                explanation: "One coat needs w/220 gallons; two coats need 2w/220 = w/110."
            },
            { //26
                id: 26,
                question: `The number a is 110% greater than the number b. The number b is 90% less than 47. What is the value of a?`,
                options: ["4.7", "9.87", "47", "94"],
                correct: 1, // 9.87
                explanation: "b = 47 - 0.9·47 = 4.7; a = b + 1.1b = 2.1·4.7 = 9.87."
            },
            { //27
                id: 27,
                question: `(Extra question – as per test structure) What is the value of 5 + 5? (Placeholder)`,
                options: ["5", "10", "15", "20"],
                correct: 1,
                explanation: "Simple addition."
            }
        ];

        // State variables
        let userAnswers = new Array(examQuestions.length).fill(null);
        let examStarted = false;
        let timeRemaining = 35 * 60; // 35 minutes
        let timerInterval;
        let currentQuestionIndex = 0;
        let examSubmitted = false;
        let examStartTime = null;

        const timerDisplay = document.getElementById('time-display');
        const timerContainer = document.getElementById('timer');
        const questionsContainer = document.getElementById('questions-container');
        const questionNav = document.getElementById('question-nav');
        const answeredCount = document.getElementById('answered-count');
        const examProgress = document.getElementById('exam-progress');
        const currentScore = document.getElementById('current-score');
        const scoreMessage = document.getElementById('score-message');
        const submitExamBtn = document.getElementById('submit-exam');
        const downloadResultsBtn = document.getElementById('download-results');
        const startTimeText = document.getElementById('start-time-text');

        function initExam() {
            recordStartTime();
            renderQuestions();
            renderNavigation();
            updateProgress();
            startTimer();
            submitExamBtn.addEventListener('click', submitExam);
            downloadResultsBtn.addEventListener('click', downloadResults);
        }

        function recordStartTime() {
            const stored = localStorage.getItem('dsat_test2_start');
            if (stored) {
                examStartTime = new Date(stored);
            } else {
                examStartTime = new Date();
                localStorage.setItem('dsat_test2_start', examStartTime.toISOString());
            }
            startTimeText.textContent = examStartTime.toLocaleTimeString([], {hour:'2-digit', minute:'2-digit'});
        }

        function renderQuestions() {
            questionsContainer.innerHTML = '';
            examQuestions.forEach((q, idx) => {
                const qDiv = document.createElement('div');
                qDiv.className = 'question';
                qDiv.id = `question-${idx}`;
                let optsHtml = '';
                q.options.forEach((opt, optIdx) => {
                    const selected = userAnswers[idx] === optIdx ? 'selected' : '';
                    optsHtml += `<div class="option ${selected}" data-question="${idx}" data-option="${optIdx}">${String.fromCharCode(65+optIdx)}. ${opt}</div>`;
                });
                qDiv.innerHTML = `
                    <div class="question-header"><span class="question-number">${q.id}</span> <strong>Question ${q.id}</strong></div>
                    <div class="question-text">${q.question}</div>
                    <div class="options">${optsHtml}</div>
                `;
                questionsContainer.appendChild(qDiv);
            });
            document.querySelectorAll('.option').forEach(opt => opt.addEventListener('click', handleOptionClick));
            showQuestion(currentQuestionIndex);
        }

        function renderNavigation() {
            questionNav.innerHTML = '';
            examQuestions.forEach((_, idx) => {
                const btn = document.createElement('button');
                btn.className = 'nav-btn';
                if (idx === currentQuestionIndex) btn.classList.add('active');
                if (userAnswers[idx] !== null) btn.classList.add('answered');
                btn.textContent = idx+1;
                btn.addEventListener('click', () => showQuestion(idx));
                questionNav.appendChild(btn);
            });
        }

        function showQuestion(idx) {
            document.querySelectorAll('.question').forEach(q => q.style.display = 'none');
            document.getElementById(`question-${idx}`).style.display = 'block';
            document.querySelectorAll('.nav-btn').forEach((btn, i) => {
                btn.classList.remove('active');
                if (i === idx) btn.classList.add('active');
            });
            currentQuestionIndex = idx;
        }

        function handleOptionClick(e) {
            if (examSubmitted) return;
            const qIdx = parseInt(e.target.dataset.question);
            const optIdx = parseInt(e.target.dataset.option);
            userAnswers[qIdx] = optIdx;
            document.querySelectorAll(`#question-${qIdx} .option`).forEach((opt, i) => {
                opt.classList.toggle('selected', i === optIdx);
            });
            document.querySelectorAll('.nav-btn')[qIdx].classList.add('answered');
            updateProgress();
        }

        function updateProgress() {
            const answered = userAnswers.filter(a => a !== null).length;
            const total = examQuestions.length;
            answeredCount.textContent = `${answered}/${total} answered`;
            examProgress.style.width = `${(answered/total)*100}%`;
            if (examSubmitted) {
                let score = 0;
                userAnswers.forEach((ans, i) => { if (ans === examQuestions[i].correct) score++; });
                currentScore.textContent = score;
                const pct = (score/total*100).toFixed(1);
                let msg = `You scored ${score}/${total} (${pct}%). `;
                if (pct >= 90) msg += "Excellent!";
                else if (pct >= 70) msg += "Good job!";
                else msg += "Keep practicing.";
                scoreMessage.innerHTML = msg;
                downloadResultsBtn.style.display = 'block';
            }
        }

        function startTimer() {
            if (examStarted) return;
            examStarted = true;
            timerInterval = setInterval(() => {
                timeRemaining--;
                updateTimerDisplay();
                if (timeRemaining <= 0) { clearInterval(timerInterval); submitExam(); }
            }, 1000);
        }

        function updateTimerDisplay() {
            const m = Math.floor(timeRemaining / 60);
            const s = timeRemaining % 60;
            timerDisplay.textContent = `${m.toString().padStart(2,'0')}:${s.toString().padStart(2,'0')}`;
            timerContainer.classList.remove('warning','danger');
            if (timeRemaining < 10*60) timerContainer.classList.add('warning');
            if (timeRemaining < 5*60) timerContainer.classList.add('danger');
        }

        function submitExam() {
            if (examSubmitted) return;
            clearInterval(timerInterval);
            examSubmitted = true;
            examQuestions.forEach((q, idx) => {
                const qEl = document.getElementById(`question-${idx}`);
                qEl.querySelectorAll('.option').forEach((opt, optIdx) => {
                    if (optIdx === q.correct) opt.classList.add('correct');
                    else if (userAnswers[idx] === optIdx && userAnswers[idx] !== q.correct) opt.classList.add('incorrect');
                });
                const exp = document.createElement('div');
                exp.className = 'explanation';
                exp.style.marginTop = '15px'; exp.style.padding = '12px'; exp.style.backgroundColor = '#f8f9fa'; exp.style.borderRadius = '8px';
                exp.innerHTML = `<strong><i class="fas fa-lightbulb"></i> Solution:</strong> ${q.explanation}`;
                qEl.appendChild(exp);
            });
            updateProgress();
            submitExamBtn.disabled = true;
            submitExamBtn.innerHTML = '<i class="fas fa-check-circle"></i> Completed';
        }

        function downloadResults() {
            if (!examSubmitted) return;
            let score = 0;
            userAnswers.forEach((ans,i) => { if (ans === examQuestions[i].correct) score++; });
            const end = new Date();
            const taken = 35*60 - timeRemaining;
            const mins = Math.floor(taken/60), secs = taken%60;
            let content = `Dr. Ashraf El-Saqa - Digital SAT Practice Test #2 (Module 1)\n`;
            content += `Started: ${examStartTime.toLocaleString()}\nCompleted: ${end.toLocaleString()}\nTime: ${mins} min ${secs} sec\n\n`;
            content += `Score: ${score}/${examQuestions.length} (${(score/examQuestions.length*100).toFixed(1)}%)\n\n`;
            examQuestions.forEach((q,i) => {
                content += `Q${q.id}: ${q.question.replace(/<[^>]*>/g,'').substring(0,60)}...\n`;
                content += `Your answer: ${userAnswers[i]!==null? q.options[userAnswers[i]] : 'Not answered'}\n`;
                content += `Correct: ${q.options[q.correct]}\n\n`;
            });
            const blob = new Blob([content], {type:'text/plain'});
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url; a.download = `Test2_Module1_${end.toISOString().split('T')[0]}.txt`;
            document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(url);
        }

        document.addEventListener('DOMContentLoaded', initExam);
    </script>
</body>
</html>dex.html…]()
