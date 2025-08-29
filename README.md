# football-poisson-<!DOCTYPE html>
<html dir="rtl">
<head>
    <meta charset="utf-8">
    <title>پیش‌بینی فوتبال - مدل پواسون</title>
    <style>
        body {
            font-family: Tahoma, Arial, sans-serif;
            line-height: 1.6;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f5f8fa;
            color: #333;
        }
        
        .container {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }
        
        h1 {
            color: #2c3e50;
            text-align: center;
            margin-bottom: 25px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        
        input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            box-sizing: border-box;
        }
        
        button {
            background: #27ae60;
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 5px;
            cursor: pointer;
            width: 100%;
            font-size: 16px;
            margin-top: 15px;
        }
        
        button:hover {
            background: #219653;
        }
        
        .result-box {
            margin-top: 25px;
            padding: 15px;
            background: #e8f5e9;
            border-radius: 5px;
            border-right: 4px solid #27ae60;
        }
        
        .score-table {
            width: 100%;
            border-collapse: collapse;
            margin: 15px 0;
        }
        
        .score-table th, .score-table td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: center;
        }
        
        .score-table th {
            background-color: #2c3e50;
            color: white;
        }
        
        .score-table tr:nth-child(even) {
            background-color: #f2f2f2;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>⚽ پیش‌بینی نتیجه فوتبال با مدل پواسون</h1>
        
        <div class="form-group">
            <label for="home_scored">میانگین گل زده میزبان در خانه</label>
            <input type="number" id="home_scored" step="0.1" value="1.8">
        </div>
        
        <div class="form-group">
            <label for="home_conceded">میانگین گل خورده میزبان در خانه</label>
            <input type="number" id="home_conceded" step="0.1" value="0.9">
        </div>
        
        <div class="form-group">
            <label for="away_scored">میانگین گل زده مهمان در بیرون</label>
            <input type="number" id="away_scored" step="0.1" value="1.2">
        </div>
        
        <div class="form-group">
            <label for="away_conceded">میانگین گل خورده مهمان در بیرون</label>
            <input type="number" id="away_conceded" step="0.1" value="1.5">
        </div>
        
        <button onclick="calculatePoisson()">محاسبه پیش‌بینی</button>
        
        <div id="results" class="result-box" style="display: none;">
            <h2>نتایج پیش‌بینی</h2>
            <div id="goal_expectancy"></div>
            <div id="outcome_probability"></div>
            <div id="score_probabilities"></div>
        </div>
    </div>

    <script>
        function factorial(n) {
            if (n === 0 || n === 1) return 1;
            let result = 1;
            for (let i = 2; i <= n; i++) {
                result *= i;
            }
            return result;
        }
        
        function poissonProbability(mean, k) {
            return (Math.pow(mean, k) * Math.exp(-mean)) / factorial(k);
        }
        
        function calculatePoisson() {
            // دریافت مقادیر از کاربر
            const homeScored = parseFloat(document.getElementById('home_scored').value);
            const homeConceded = parseFloat(document.getElementById('home_conceded').value);
            const awayScored = parseFloat(document.getElementById('away_scored').value);
            const awayConceded = parseFloat(document.getElementById('away_conceded').value);
            
            // محاسبه میانگین گل‌های مورد انتظار
            const homeGoalExpectancy = homeScored * awayConceded;
            const awayGoalExpectancy = awayScored * homeConceded;
            
            // نمایش میانگین گل‌های مورد انتظار
            document.getElementById('goal_expectancy').innerHTML = `
                <h3>میانگین گل‌های مورد انتظار:</h3>
                <p>میزبان: <strong>${homeGoalExpectancy.toFixed(2)}</strong></p>
                <p>مهمان: <strong>${awayGoalExpectancy.toFixed(2)}</strong></p>
            `;
            
            // محاسبه احتمالات نتایج
            let homeWinProb = 0;
            let drawProb = 0;
            let awayWinProb = 0;
            let maxGoals = 5;
            
            let scoreTableHTML = `
                <h3>احتمال نتایج مختلف:</h3>
                <table class="score-table">
                    <tr>
                        <th>نتیجه</th>
                        <th>احتمال</th>
                    </tr>
            `;
            
            for (let i = 0; i <= maxGoals; i++) {
                for (let j = 0; j <= maxGoals; j++) {
                    const prob = poissonProbability(homeGoalExpectancy, i) * 
                                 poissonProbability(awayGoalExpectancy, j);
                    
                    if (prob >= 0.0001) { // فقط نمایش احتمالات بالای 0.01%
                        scoreTableHTML += `
                            <tr>
                                <td>${i}-${j}</td>
                                <td>${(prob * 100).toFixed(2)}%</td>
                            </tr>
                        `;
                    }
                    
                    if (i > j) homeWinProb += prob;
                    else if (i === j) drawProb += prob;
                    else awayWinProb += prob;
                }
            }
            
            scoreTableHTML += '</table>';
            document.getElementById('score_probabilities').innerHTML = scoreTableHTML;
            
            // نمایش احتمال کلی نتایج
            document.getElementById('outcome_probability').innerHTML = `
                <h3>احتمال کلی نتایج:</h3>
                <p>برد میزبان: <strong>${(homeWinProb * 100).toFixed(2)}%</strong></p>
                <p>تساوی: <strong>${(drawProb * 100).toFixed(2)}%</strong></p>
                <p>برد مهمان: <strong>${(awayWinProb * 100).toFixed(2)}%</strong></p>
            `;
            
            // نمایش بخش نتایج
            document.getElementById('results').style.display = 'block';
        }
        
        // محاسبه خودکار هنگام بارگذاری صفحه با مقادیر پیش‌فرض
        window.onload = calculatePoisson;
    </script>
</body>
</html>
